# dependency-track-deploy

Dependency-Track 5.2.3 on OpenShift or Kubernetes, for the SBOMs the
[gitlab-registry-mirror](https://github.com/djlongy/gitlab-registry-mirror) pipeline's `report` job
uploads. It keeps every mirrored image's components and re-checks them against new advisories daily.

It installs the project's official Helm chart (`dependency-track` 2.12.0) with the values here, plus two
small manifests the chart does not cover: an optional PostgreSQL and a job that sets the server up.

## Deploy

1. **Mirror the images and the chart.** Add these lines to the mirror project's `images.txt` and let
   `sync` copy them, or copy them once by hand:

   ```text
   ghcr.io/dependencytrack/helm-charts/dependency-track:2.12.0@sha256:a05ccb053159e963b24ea17e84fc258fd12526f66ea692e27eaf64a7104460ba mirror/dependencytrack--dependency-track
   docker.io/dependencytrack/apiserver:5.2.3@sha256:d676e488cd25b4d4fc20c0354521ae0a647778da2c8bb81482b8959c32474535 mirror/dependencytrack--apiserver
   docker.io/dependencytrack/frontend:5.2.3@sha256:14520c3742eecb1cb20d76824468264db56c40ead217445ac57a558c68b2d2a3 mirror/dependencytrack--frontend
   docker.io/library/postgres:17-alpine@sha256:69bacad2d537e24ac7f3e54cf875c3f0c2e8a985a40db3f63d27ab777748cd67 mirror/library--postgres
   docker.io/chainguard/python:latest@sha256:7eb1dd3d8c89dddc1d6076cd6e200ee8b25dcbc2e4090ba02845f70f0bb39c5a mirror/chainguard--python
   ```

2. **Edit** `values.yaml`: `image.registry` and `ingress.hostname`. In `postgres.yaml` and
   `configure-job.yaml`, replace `registry.example.com` with your registry.
3. **Create the namespace, the Secret and, behind a proxy, the proxy settings.** Read each value from
   your secret store into a file and pass the files, so no password lands in shell history:

   ```sh
   oc new-project dependency-track        # or: kubectl create namespace dependency-track
   kubectl -n dependency-track create secret generic dependency-track \
     --from-file=username=./db-username --from-file=password=./db-password \
     --from-file=admin_password=./admin-password
   kubectl -n dependency-track create configmap dependency-track-proxy \
     --from-literal=DT_HTTP_PROXY_HOST=proxy.example.com --from-literal=DT_HTTP_PROXY_PORT=3128 \
     --from-literal=DT_HTTP_PROXY_EXCLUSIONS=localhost,127.0.0.1,.svc,.cluster.local
   ```

   Optional Secret keys: `github_advisories_token` (a GitHub token with no scopes, adds GitHub
   Advisories) and `ossindex_token` (adds the OSS Index analyser).
4. **Database:** `kubectl -n dependency-track apply -f postgres.yaml`, or set `database.jdbcUrl` in
   `values.yaml` to your own PostgreSQL, whose user must own the database. On Kubernetes (not
   OpenShift, which assigns the user itself and refuses a fixed one), also run the image's postgres
   user (70), or the pod fails with `container has runAsNonRoot and image will run as root`:

   ```sh
   kubectl -n dependency-track patch deploy dependency-track-postgres --type merge \
     -p '{"spec":{"template":{"spec":{"securityContext":{"runAsUser":70,"runAsGroup":70,"fsGroup":70}}}}}'
   ```
5. **Install** (Kubernetes: leave out `-f values-openshift.yaml`):

   ```sh
   helm upgrade --install dependency-track oci://registry.example.com/mirror/dependencytrack--dependency-track \
     --version 2.12.0 -n dependency-track -f values.yaml -f values-openshift.yaml --wait --timeout 15m
   ```

6. **Configure:** `kubectl -n dependency-track apply -f configure-job.yaml`. Its log ends with
   `Dependency-Track configured.` Log in to the UI as `admin` with `admin_password`.
7. **Connect the pipeline.** In the UI, open Administration > Access Management > Teams > Mirror CI,
   add an API key, and set it in the mirror's GitLab project as `DTRACK_API_KEY` (masked). Set
   `DTRACK_URL` to `https://<ingress.hostname>`. The next pipeline that scans uploads each image as
   project `<repository>`, version `<tag>@<digest>`.

## Secrets

- Nothing secret is in a values file or a Helm value, so `helm get values` shows none.
- The chart mounts the database username and password as files under `/etc/dt/secrets/db/`, not as
  environment variables. Never pass `database.password` with `--set`.
- A Kubernetes Secret is base64, which is encoding, not encryption. Restrict who can read Secrets in the
  namespace, and turn on etcd encryption (OpenShift: `oc edit apiserver`, `spec.encryption.type: aescbc`).
- Keep the source values in a secret store. With External Secrets Operator, an ExternalSecret that
  writes the Secret `dependency-track` with the keys above replaces the `kubectl create secret` step.
  Sealed Secrets also work.

## Prerequisites nothing here checks

- A default StorageClass with ReadWriteOnce volumes: 10 GiB for the chart, 10 GiB for `postgres.yaml`.
- About 3 GiB of memory requests. The API server may use 4 GiB, its limit here.
- Outbound HTTPS from the API server, directly or through the proxy: `nvd.nist.gov` (NVD),
  `epss.empiricalsecurity.com` (EPSS), OSV's bucket on `storage.googleapis.com`, and `api.github.com`
  with a GitHub token. Without them it runs and reports no findings. The first NVD and OSV download takes
  an hour or more, so early projects show fewer findings than later ones.
- OpenShift: the default `restricted-v2` SCC is enough. The Ingress becomes Routes with edge TLS.

## What each file holds

| File | What |
|---|---|
| `values.yaml` | Chart values for any cluster: images by digest, the Secret, the proxy, one Ingress host |
| `values-openshift.yaml` | No fixed fsGroup, so restricted-v2 assigns the user and group; Route annotations |
| `postgres.yaml` | Optional PostgreSQL 17, outside the Helm release so `helm uninstall` keeps the data |
| `configure-job.yaml` | Admin password, vulnerability sources, EPSS, the Mirror CI team. Safe to run again |

## Not automated

- **Single sign-on.** Users are local until you set `DT_OIDC_*` through `apiServer.extraEnv`; see the
  Dependency-Track documentation.
- **Backups.** Back up the PostgreSQL volume, or your own database.
- **The API key.** The configure job creates the team but not its key, so no key sits in a pod log.
- **Upgrades.** Back up, mirror the new chart and images, change the version and both digests, and run
  step 5 again. The API server migrates its schema at start.

Re-run the configure job after changing a token: `kubectl -n dependency-track delete job
dependency-track-configure`, then step 6.

## Tested

2026/12/15 on an RKE2 cluster (Kubernetes 1.36) in a namespace at Pod Security `restricted`, with
`values.yaml`, `values-openshift.yaml` and every pod at user 1000870000 and group 0 as restricted-v2
assigns. The configure job ran clean. A real gitlab-registry-mirror pipeline scanned six images and its
`report` job uploaded all six; each became a project with its components and findings. Not yet run on
OpenShift itself.
