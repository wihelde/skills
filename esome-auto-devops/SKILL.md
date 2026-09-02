---
name: esome-auto-devops
description: This project provides CI templates implementing Auto DevOps with esome-specific extensions. It is included in other projects' `.gitlab-ci.yml` files and provides build and deployment stages.
disable-model-invocation: false
---

# Auto DevOps Skills

## Overview

This project provides CI templates implementing Auto DevOps with esome-specific extensions. It is included in other projects' `.gitlab-ci.yml` files and provides build and deployment stages.

Source of truth: [DevOps/auto-devops](https://gitlab.esome.info/DevOps/auto-devops) — [README.md](https://gitlab.esome.info/DevOps/auto-devops/-/blob/master/README.md), [customization.md](https://gitlab.esome.info/DevOps/auto-devops/-/blob/master/customization.md), [gateway-migration.md](https://gitlab.esome.info/DevOps/auto-devops/-/blob/master/gateway-migration.md).

## Key Concepts

### Inclusion

Projects include Auto DevOps in `.gitlab-ci.yml`:

```yaml
include:
  - project: devops/auto-devops
    ref: <tag> # use a release tag, not master
    file: /auto-devops.yml
```

Available tags are listed on the [releases page](https://gitlab.esome.info/DevOps/auto-devops/-/releases). Latest at time of writing: `v2.32.1`.

Minimum viable `.gitlab/auto-deploy-values.yaml` (app built from `.docker/Dockerfile.app`, listening on port 80):

```yaml
containerName: app
memory: 128Mi
service:
  internalPort: 80
  name: app
```

### Stage Control Variables

| Variable                | Description                               | Default |
| ----------------------- | ----------------------------------------- | ------- |
| `CODE_QUALITY_DISABLED` | If non-empty, disable Code Quality stage. | `true`  |

---

## Build Stage

Builds Docker images from Dockerfiles in the `.docker/` directory. Dockerfiles must be named `Dockerfile.<name>` where `<name>` becomes the image/container name.

Images are published at `$CI_REGISTRY_IMAGE:<ci-pipeline-id>-<commit-sha>`.

### Build Args

**Naming convention:** `<IMAGE_NAME>_BUILD_ARG_<ARG_NAME>`

Example: To pass `FOO=quxbaz` to `.docker/Dockerfile.php`, set CI variable `PHP_BUILD_ARG_FOO=quxbaz`.

> ⚠️ Do NOT pass secrets via build args. Use build secrets instead.
> ⚠️ The old `<name>_BUILD_ARGS` style variables are deprecated.

### Build Secrets

**Naming convention:** `<IMAGE_NAME>_BUILD_SECRET_<SECRET_ID>`

- Variable name uses UPPERCASE for both image name and secret ID.
- The secret ID in the Dockerfile mount is **lowercased** from the variable suffix.
- The image name is determined by **lowercasing** the variable prefix.

Example: CI variable `NODE_BUILD_SECRET_TOKEN=quxbaz` → available in `Dockerfile.node` as secret id `token`.

Usage in Dockerfile:

```Dockerfile
RUN --mount=type=secret,id=token,target=/my-token.txt cat /my-token.txt
```

> Secret files are only available within the specific `RUN` directive. Never store secret values to files in the built image.

### Default Build Args and Secrets

**Args (always passed):**
- `VERSION` → value of `$VERSION` (if set)
- `CI_COMMIT_SHA` → value of `$CI_COMMIT_SHA`

**Secrets (always passed):**
- `gitlab_access_token` → value of `$GITLAB_ACCESS_TOKEN` (if set)
- `gitlab_npmrc` → value of `$GITLAB_NPMRC`

---

## Deployment Model

Default model:
- **Feature branches:** Review Apps
- **master branch:** Automatic deploy to staging, manual deploy to production

### Deployment Model Variables

| Variable          | Description                                                                                           | Default   |
| ----------------- | ----------------------------------------------------------------------------------------------------- | --------- |
| `STAGING_ENABLED` | If non-empty, enable staging + manual production. If empty, skip staging and auto-deploy to production. | `true`    |
| `REVIEW_DISABLED` | If non-empty, disable Review Apps.                                                                    | _(empty)_ |

---

## Customizing Deployment

### Helm Values Files

- **Standard:** `.gitlab/auto-deploy-values.yaml`
- **Environment-specific:** `.gitlab/auto-deploy-values.(review|staging|production).yaml`

Environment-specific values are merged with standard values, with environment-specific values taking precedence (controlled by `HELM_UPGRADE_VALUES_FILE_ENV_MERGE_ENABLED`, default `true`).

### CI Variables for Deployment

- [Official Auto DevOps variables](https://docs.gitlab.com/ee/topics/autodevops/customize.html#build-and-deployment)
- Project-specific variables documented in [customization.md](https://gitlab.esome.info/DevOps/auto-devops/-/blob/master/customization.md)
- Helm chart values documented in [auto-deploy-image chart repo](https://gitlab.esome.info/open-source/auto-deploy-image/-/tree/esome/assets/auto-deploy-app) and its [values.yaml](https://gitlab.esome.info/open-source/auto-deploy-image/-/blob/esome/assets/auto-deploy-app/values.yaml)

### Frequently Used CI Variables

| Variable | Description | Default |
| --- | --- | --- |
| `SERVICE_SCHEME` | `public` or `private` load balancer. | `private` |
| `REPLICAS` / `PRODUCTION_REPLICAS` | Service replica count (all envs / production). | `1` / _empty_ |
| `STAGING_WORKER_REPLICAS`, `REVIEW_WORKER_REPLICAS` | Cap worker replicas in non-production (`0` disables workers). | `1` |
| `PRODUCTION_WORKER_REPLICAS` | Leave empty so per-worker `replicaCount` from the values file applies. | _empty_ |
| `PRODUCTION_CRONJOBS_ENABLED` / `STAGING_` / `REVIEW_` | Enable cronjobs per environment. | `true` / `false` / `false` |
| `STAGING_POSTGRES_ENABLED`, `REVIEW_POSTGRES_ENABLED` | Deploy a bundled PostgreSQL (`POSTGRES_VERSION` default `16`). **Never enable in production** — use the shared database. | `false` |
| `<ENV>_EKS_IAM_ROLE_ARN` | IAM role ARN the workload assumes (IRSA). | _empty_ |
| `DB_INITIALIZE` / `DB_MIGRATE` | Commands for Helm-hook DB init/migration. | _empty_ |
| `VPA_ENABLED`, `<ENV>_VPA_UPDATE_MODE` | Vertical Pod Autoscaler control. | `true`, `Auto` (production: `Off`) |
| `AUTO_DEPLOY_IMAGE_VERSION` | Version of `auto-deploy-image`. | pinned per auto-devops release |

---

## Common Configuration Patterns

### Minimal Deployment

For a service behind the private load balancer with review/staging/manual production:

`.gitlab-ci.yml`:

```yaml
include:
  - project: devops/auto-devops
    ref: v2.32.1
    file: /auto-devops.yml

variables:
  PRODUCTION_REPLICAS: '2'
```

`.gitlab/auto-deploy-values.yaml`:

```yaml
containerName: nginx
livenessProbe:
  path: /
readinessProbe:
  path: /
memory: 16Mi
service:
  internalPort: 80
  name: nginx
```

A fuller, feature-covering reference project: [devops/test/auto-deploy-test](https://gitlab.esome.info/devops/test/auto-deploy-test).

### Database Migrations

**Option 1: Helm hooks** - Set `DB_INITIALIZE` and `DB_MIGRATE` in `.gitlab-ci.yml`, and `initializeContainerName`/`migrateContainerName` in values file.

```yaml
# .gitlab-ci.yml
variables:
  DB_MIGRATE: /migrate.sh
```

```yaml
# .gitlab/auto-deploy-values.yaml
migrateContainerName: php
```

**Option 2: CI job execution** - Use `.auto_runjob_$environment` (see Job Execution below).

### Job Execution (CronJobs and One-Off Jobs)

In `.gitlab/auto-deploy-values.yaml`:

```yaml
cronjobs:
  job1:
    type: job-template # singular execution, triggered from CI
    containerName: node
    containerArgs:
      - /do-something.sh
  job2:
    containerName: foo
    containerArgs:
      - /run-foo.sh
    schedule: '*/5 * * * *' # periodic cronjob
```

In `.gitlab-ci.yml`:

```yaml
# Auto-run in staging (last word = job name)
runjob staging job1:
  extends: .auto_runjob_staging

# Manual trigger in production
runjob production job1:
  extends: .runjob_production
```

#### Cronjobs on Spot Instances

Cronjobs may run on Spot instances by default. For long-running or non-interruptible jobs, pin to on-demand nodes:

```yaml
cronjobs:
  job3:
    containerName: long-runner
    containerArgs:
      - /process.sh
    schedule: '0 * * * *'
    nodeSelector:
      node-group: jobs
      eks.amazonaws.com/capacityType: ON_DEMAND
```

Both `node-group` and `eks.amazonaws.com/capacityType` labels are required.

### IAM Role Assignment (IRSA)

1. Have the IAM role created: ask in [#devops](https://esome.slack.com/archives/C0A9FBHF7CM), or open an MR against [project-infra-live/prd/generic-projects](https://gitlab.esome.info/terraform/project-infra/project-infra-live/-/blob/master/prd/generic-projects/terragrunt.hcl) (production) or [dev/generic-projects](https://gitlab.esome.info/terraform/project-infra/project-infra-live/-/blob/master/dev/generic-projects/terragrunt.hcl) (staging/review).
2. In `.gitlab/auto-deploy-values.yaml`: set `serviceAccount.create: true`.
3. In `.gitlab-ci.yml`: set `<ENV>_EKS_IAM_ROLE_ARN` (`PRODUCTION`, `STAGING`, or `REVIEW`) to the role ARN.

### Vertical Pod Autoscaler (VPA)

- Enabled by default.
- In review/staging: actively adjusts resources (may restart pods).
- In production: provides recommendations only (in `VerticalPodAutoscaler` status field `status.recommendations.containerRecommendations[].target`).
- **Do not** combine VPA with HPA on the same metrics.
- For Java workloads: set `MaxHeapFreeRatio=10`.
- VPA variables documented in [customization.md](https://gitlab.esome.info/DevOps/auto-devops/-/blob/master/customization.md).
- VPA Helm values documented in [auto-deploy-app README](https://gitlab.esome.info/open-source/auto-deploy-image/-/tree/esome/assets/auto-deploy-app#extensions-to-upstream-helm-chart).

---

## Exposing Services

Services are exposed outside the cluster by default and get a working HTTPS URL. Example URLs below assume project `foo` in group `/qux/baz` with id `123`, review environment `review/54-add-some-feature`.

| Environment | Scheme  | Template                                                     | Example                                          |
| ----------- | ------- | ------------------------------------------------------------ | ------------------------------------------------ |
| Production  | private | `https://<project-slug>.<group-slug>.private.esome.cloud`     | `https://foo.qux-baz.private.esome.cloud`         |
| Production  | public  | `https://<project-slug>.<group-slug>.public.esome.cloud`      | `https://foo.qux-baz.public.esome.cloud`          |
| Staging     | private | `https://<project-slug>.<group-slug>.stage.esome.cloud`       | `https://foo.qux-baz.stage.esome.cloud`           |
| Review      | private | `https://<project-id>-<environment-slug>.review.esome.cloud`  | `https://123-review-54-test-so-htjjvg.review.esome.cloud` |

The actual URL is also printed near the end of the deploy job log.

### Ingress vs. Gateway API

esome is migrating from the Ingress API (ingress-nginx, [retirement announced](https://www.kubernetes.dev/blog/2025/11/12/ingress-nginx-retirement/)) to the **Gateway API** with [Envoy Gateway](https://gateway.envoyproxy.io/). Gateway support landed in Auto DevOps [v2.29.0](https://gitlab.esome.info/DevOps/auto-devops/-/releases/v2.29.0).

**New projects and new configuration should use the `gateway:` values, not `ingress:` annotations.** See [Gateway Migration](https://gitlab.esome.info/DevOps/auto-devops/-/blob/master/gateway-migration.md) for the full migration procedure (DevOps-driven; certificate and DNS steps are handled by DevOps).

Enable Gateway API on a project (requires ≥ `v2.29.10`):

```yaml
# .gitlab-ci.yml
variables:
  KUBE_GATEWAY_API_ENABLED: 'true'
  # if the project uses review apps:
  REVIEW_KUBE_GATEWAY_BASE_DOMAIN: review.eg.esome.cloud
```

During migration, leave the existing ingress configuration intact until DevOps announces the switchover. Gateway classes default to `envoy-public` (production public) and `envoy-private` (everything else).

#### Ingress → Gateway conversion cheat sheet

| Ingress config | Gateway equivalent |
| --- | --- |
| `ingress.annotations."esome.com/probe-path"` | `gateway.route.annotations."esome.com/probe-path"` |
| `ingress.labels."esome.com/probe-status"` | `gateway.route.labels."esome.com/probe-status"` |
| `nginx.ingress.kubernetes.io/rewrite-target` + `ingress.extraPaths` | `gateway.route.managed.extraPaths[].{path,type,stripPrefix,port}` |
| `PRODUCTION_KUBE_INGRESS_CUSTOM_CONFIG_SNIPPETS: allow-coke,…,deny-all` | `PRODUCTION_KUBE_GATEWAY_ALLOWED_IP_TAGS: esome, coke, …` (no `deny-all`) |
| `nginx.ingress.kubernetes.io/enable-cors` & friends | `gateway.route.managed.cors.*` |
| `nginx.ingress.kubernetes.io/proxy-*-timeout: '600'` | `gateway.route.managed.timeouts.{request,backendRequest}: 600s` |
| `nginx.ingress.kubernetes.io/proxy-body-size` | not needed — no default body-size limit with Envoy Gateway |

Testing via the Gateway before DNS is switched (traffic still flows through Ingress):

```sh
curl --connect-to foo.bar.stage.esome.cloud:443:10.11.12.10:443 https://foo.bar.stage.esome.cloud
```

Gateway load balancer IPs: staging private `10.11.12.10`, production private `10.12.12.10`, production public `3.68.248.149`. There's a wrapper script [curl-via.sh](https://gitlab.esome.info/DevOps/utils/-/blob/master/misc/curl-via.sh) with aliases `dev` / `prd` / `prdpub`.

### Private vs. Public Services

Services are private (internal networks only) by default. To expose to the public internet:

```yaml
variables:
  SERVICE_SCHEME: public
```

### IP Filtering

Restrict access to tagged IP ranges. In `.gitlab/auto-deploy-values.yaml`:

```yaml
gateway:
  route:
    managed:
      extensions:
        envoyGateway:
          allowedIpTags:
            - tag1
            - tag2
```

Or as a CI variable in `.gitlab-ci.yml`:

```yaml
variables:
  PRODUCTION_KUBE_GATEWAY_ALLOWED_IP_TAGS: tag1, tag2
```

Tags are defined centrally in [eks-clusters-modules ip-tags.yaml](https://gitlab.esome.info/terraform/eks-clusters/eks-clusters-modules/-/blob/master/submodules/eks-bootstrap/files/envoy-gateway/ip-tags.yaml). To add or change tags, contact [#devops](https://esome.slack.com/archives/C0A9FBHF7CM) or open an MR against that file.

### Custom Domains in Production

Ensure the DNS entry exists first — ask in [#devops](https://esome.slack.com/archives/C0A9FBHF7CM) or add the domain to [project-infra-live prd/eks-service-aliases](https://gitlab.esome.info/terraform/project-infra/project-infra-live/-/blob/master/prd/eks-service-aliases/terragrunt.hcl) via MR. Then:

```yaml
variables:
  PRODUCTION_ADDITIONAL_HOSTS: foo.example.com
  PRODUCTION_CANONICAL_HOST: foo.example.com
```

Requests not matching `<ENV>_CANONICAL_HOST` are redirected to it.

### Large Requests / File Uploads

Supported by default — no upload size limit is imposed with Envoy Gateway. (The old nginx `proxy-body-size` annotation and its 1MB default no longer apply.)

### Long Requests / Timeouts

Default: 15 second absolute connection timeout (idle or busy). Change in `.gitlab/auto-deploy-values.yaml`:

```yaml
gateway:
  route:
    managed:
      timeouts:
        request: 60s
        backendRequest: 60s
```

`0s` disables the timeout. There's also a one-hour idle timeout; changing it requires [#devops](https://esome.slack.com/archives/C0A9FBHF7CM).

### OIDC Authentication at the Proxy

Adds authentication without application changes. **Staging and production only** — not supported for review apps (dynamic URLs). Redirect URL to register with the provider: `https://<your-domain>/oauth2/callback` (one per host, incl. custom domains). All routes require authentication; per-path exceptions are possible via [#devops](https://esome.slack.com/archives/C0A9FBHF7CM).

Keycloak (<https://sso.esome.com>) — realm defaults to `esome` if omitted:

```yaml
variables:
  PRODUCTION_KUBE_GATEWAY_OIDC_ISSUER: keycloak/<realm>
  STAGING_KUBE_GATEWAY_OIDC_ISSUER: keycloak/<realm>
  KUBE_GATEWAY_OIDC_CLIENT_ID: <client-id>
  # KUBE_GATEWAY_OIDC_CLIENT_SECRET — sensitive, set in CI/CD variables
```

MS Entra ID — tenant id defaults to esome's if omitted:

```yaml
variables:
  PRODUCTION_KUBE_GATEWAY_OIDC_ISSUER: entra/<tenant-id>
  STAGING_KUBE_GATEWAY_OIDC_ISSUER: entra/<tenant-id>
  KUBE_GATEWAY_OIDC_CLIENT_ID: <client-id>
```

Custom provider, in `.gitlab/auto-deploy-values.yaml`:

```yaml
gateway:
  route:
    managed:
      extensions:
        envoyGateway:
          oidc:
            enabled: true
            provider:
              issuer: <issuer-url>
              authorizationEndpoint: <authz-endpoint-url>
              tokenEndpoint: <token-endpoint-url>
              endSessionEndpoint: <end-session-endpoint-url>
            clientID: <client-id>
            # clientSecret via CI variable KUBE_GATEWAY_OIDC_CLIENT_SECRET
```

### CORS

In `.gitlab/auto-deploy-values.yaml`:

```yaml
gateway:
  route:
    managed:
      cors:
        enabled: true
        allowOrigins: [] # defaults to all hostnames of the service if empty
        allowCredentials: false
        allowMethods: []
        allowHeaders: []
        exposeHeaders: []
        maxAge: null # seconds, defaults to 5
```

---

## Observability

### Metrics

- Available at [Grafana (olly.esome.info)](https://olly.esome.info).
- Ingress metrics (error rate, latency, request rate) at the [Ingress Metrics dashboard](https://olly.esome.info/d/editiqotlmlmoe/ingress-nginx-metrics-by-namespace-ingress?orgId=1).

### Alerts

- Delivered to Slack. Default channel: `#dev-alerts-<top-level-gitlab-group>` (e.g., project `foo/bar/qux` → `#dev-alerts-foo`).
- Override per project in `.gitlab/auto-deploy-values.yaml`:

```yaml
alertSlackChannel: my-custom-slack-channel
```

- Silence unwanted alerts via Alertmanager: [eks01-dev](https://alertmanager.eks01-dev.esome.cloud) (review/staging), [eks01-prd](https://alertmanager.eks01-prd.esome.cloud) (production).
- Runbooks at [Kubernetes Runbooks](https://confluence.esome.com/pages/viewpage.action?pageId=91198596).

### Probes

The service's external URL is probed periodically and alerts when unavailable. Requires a readiness probe (enabled by default with path `/`); changing the readiness probe path changes the external probe path.

Disable probing in `.gitlab/auto-deploy-values.yaml`:

```yaml
ingress:
  labels:
    esome.com/probe-status: disabled
```

> Per the README this is still configured under `ingress` even when using the Gateway API; the migration guide lists `gateway.route.labels` as the Gateway equivalent. When in doubt, check with #devops.

Custom probe path: `esome.com/probe-path` annotation (on `ingress.annotations`, or `gateway.route.annotations` with Gateway API).

### Logs

Available at [olly.esome.info](https://olly.esome.info). Follow instructions on start page.

### Traces

Traces are stored for 7 days. View at [olly.esome.info](https://olly.esome.info) or directly in [Tempo](https://olly.esome.info/explore?orgId=1&left=%7B%22datasource%22:%22tempo%22%7D).

**Auto-instrumentation (Java, Node.js):**

```yaml
tracingDefaults:
  enabled: true
  samplerArg: 0.5 # 0 = none, 0.5 = 50%, 1 = all
tracingInject:
  platform: java # or nodejs
```

**Manual instrumentation:** See [OpenTelemetry docs](https://opentelemetry.io/docs/instrumentation/). Examples: [Go](https://gitlab.esome.info/devops/templates/tracing-go), [Java](https://gitlab.esome.info/devops/templates/tracing-java), [Node.js](https://gitlab.esome.info/devops/templates/tracing-js), [PHP](https://gitlab.esome.info/devops/templates/tracing-php).

**Full tracing config:**

```yaml
tracingDefaults:
  enabled: false
  attributes: {}
  propagators: [tracecontext, baggage]
  sampler: parentbased_traceidratio
  samplerArg: 0

tracingInject:
  platform: null # dotnet | java | nodejs | python
  containers: [] # empty = all containers

workers:
  foo:
    tracingInject:
      platform: null
      containers: []

cronjob:
  foo:
    tracingInject:
      platform: null
      containers: []
```

`samplerArg` must be >0 for tracing to actually work. Choose based on traffic volume - low traffic → higher value, high traffic → lower value.

---

## Architecture / Implementation Details

### Build Stage

- Fully replaces upstream buildpacks-based build.
- Uses [docker/auto-build-image](https://gitlab.esome.info/docker/auto-build-image).
- Supports multiple Docker images per project via `.docker/Dockerfile.<name>`.

### Deploy Stage

- Uses a forked [auto-deploy-image](https://gitlab.esome.info/open-source/auto-deploy-image) (branch `esome`) with customized Helm chart.
- Extensions over upstream: sidecar containers, workers, cronjobs, job-templates, migration output in pipeline logs.
- CI template: [jobs/Deploy.yml](https://gitlab.esome.info/DevOps/auto-devops/-/blob/master/jobs/Deploy.yml).
- Deploys via the GitLab Kubernetes agent (`DevOps/gitlab-agent`): `eks01-dev` for review/staging, `eks01-prd` for production.
- Namespace pattern: `${CI_PROJECT_NAME}-${CI_PROJECT_ID}-${CI_ENVIRONMENT_SLUG}`.
- Kubernetes clusters bootstrapped via [eks-clusters-live](https://gitlab.esome.info/terraform/eks-clusters/eks-clusters-live) (replaces Gitlab Managed Apps), providing Envoy Gateway / nginx-ingress, cert-manager, etc.

### Key Repositories

| Component         | Repository                                                                                        |
| ----------------- | ------------------------------------------------------------------------------------------------- |
| Auto DevOps CI    | `devops/auto-devops` (this project)                                                               |
| Auto Deploy Image | [open-source/auto-deploy-image](https://gitlab.esome.info/open-source/auto-deploy-image) (`esome` branch) |
| Auto Build Image  | [docker/auto-build-image](https://gitlab.esome.info/docker/auto-build-image)                      |
| EKS Clusters      | [terraform/eks-clusters/eks-clusters-live](https://gitlab.esome.info/terraform/eks-clusters/eks-clusters-live) |
| Project Infra     | [terraform/project-infra/project-infra-live](https://gitlab.esome.info/terraform/project-infra/project-infra-live) |
| Integration Tests | [devops/test/auto-deploy-test](https://gitlab.esome.info/devops/test/auto-deploy-test)            |