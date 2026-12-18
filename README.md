# gitops-flux2-kustomize-helm-mt

[![test](https://github.com/fluxcd/flux2-kustomize-helm-example/workflows/test/badge.svg)](https://github.com/fluxcd/flux2-kustomize-helm-example/actions)
[![e2e](https://github.com/fluxcd/flux2-kustomize-helm-example/workflows/e2e/badge.svg)](https://github.com/fluxcd/flux2-kustomize-helm-example/actions)
[![license](https://img.shields.io/github/license/fluxcd/flux2-kustomize-helm-example.svg)](https://github.com/fluxcd/flux2-kustomize-helm-example/blob/main/LICENSE)

This repo is a clone of the [fluxcd example repo](https://github.com/fluxcd/flux2-kustomize-helm-example) that has been updated to work with multi-tenancy. Azure GitOps enables Flux multi-tenancy by default, thus this example repo can be used for simple proof of concept following [this tutorial](https://docs.microsoft.com/azure/azure-arc/kubernetes/tutorial-use-gitops-flux2).

### Breaking Change Disclaimer ⚠️

This repo is a tutorial repository and does not come with any guarantees pertaining to breaking changes. Version upgrades may be performed to this repository that may cause breaks on upgrades. In cases where installation of helm charts or Kubernetes manifests upgrades fail, you may have to manually purge the releases from the cluster and allow the HelmRelease to re-reconcile the fresh install of the chart.

```bash
helm delete -n <namespace> <helm-chart-name>
flux reconcile helmrelease -n <helmrelease-namespace> <helmrelease-name>
```

Optionally, you may also re-create the fluxConfiguration to re-deploy all of the deployed manifests from start.

```bash
az k8s-configuration flux delete -g flux-demo-rg -c flux-demo-arc -n cluster-config --namespace cluster-config -t connectedClusters

az k8s-configuration flux create -g flux-demo-rg -c flux-demo-arc -n cluster-config --namespace cluster-config -t connectedClusters --scope cluster -u https://github.com/Azure/gitops-flux2-kustomize-helm-mt --branch main  --kustomization name=infra path=./infrastructure prune=true --kustomization name=apps path=./apps/staging prune=true dependsOn=["infra"]

az k8s-configuration flux kustomization update -g flux-demo-rg -c flux-demo-arc -n cluster-config -t connectedClusters --kustomization-name infra --disable-health-check false --timeout 12m
```

### Redhat Openshift Setup

[Redhat Openshift](https://www.redhat.com/en/technologies/cloud-computing/openshift) clusters impose [security context constraints](https://docs.openshift.com/container-platform/4.6/authentication/managing-security-context-constraints.html) on containers. This example has not been validated on OpenShift. The original Redis example used the following SCC; Envoy Gateway and the AKS Store workloads may have additional requirements.

```bash
oc adm policy add-scc-to-user nonroot system:serviceaccount:redis:default
```

## Original README

For this example we assume a scenario with two clusters: staging and production.
The end goal is to leverage Flux and Kustomize to manage both clusters while minimizing duplicated declarations.
Flux installs [AKS Store Demo](https://github.com/Azure-Samples/aks-store-demo) from its
upstream Helm chart using `GitRepository` and `HelmRelease` resources. Envoy Gateway
uses an `OCIRepository` and a `HelmRelease`.

The store includes a storefront, an admin UI, application services, RabbitMQ and
DocumentDB. Its default credentials and ephemeral backing services are for demos
only, not production use. Redis remains a separate infrastructure and secrets
example; the store does not use it.

## Prerequisites

You will need a Kubernetes cluster and kubectl compatible with the installed version of
Flux. Envoy Gateway v1.10 supports Kubernetes 1.34–1.37; check its
[compatibility matrix](https://gateway.envoyproxy.io/news/releases/matrix/) before upgrading.
For a quick local test, you can use [Kubernetes kind](https://kind.sigs.k8s.io/docs/user/quick-start/).
Other Kubernetes setups that meet these prerequisites can also be used.

The Envoy Gateway Helm chart installs Gateway API and Envoy Gateway CRDs. If the
cluster already manages Gateway API CRDs, do not overwrite them: first check
version and channel compatibility and follow the upstream
[provider-managed CRD installation guidance](https://gateway.envoyproxy.io/v1.10/install/install-helm/#clusters-with-compatible-provider-managed-gateway-api-crds).
The configuration in this repository assumes those CRDs are not provider-managed.

In order to follow the guide you'll need a GitHub account and a
[personal access token](https://help.github.com/en/github/authenticating-to-github/creating-a-personal-access-token-for-the-command-line)
that can create repositories (check all permissions under `repo`).

Install the Flux CLI on MacOS and Linux using Homebrew:

```sh
brew install fluxcd/tap/flux
```

Or install the CLI by downloading precompiled binaries using a Bash script:

```sh
curl -s https://fluxcd.io/install.sh | sudo bash
```

## Repository structure

The Git repository contains the following top directories:

- **apps** dir contains the store Helm release and Gateway API routes per cluster
- **infrastructure** dir contains Envoy Gateway, Redis and source definitions
- **clusters** dir contains the Flux configuration per cluster

```
├── apps
│   ├── base
│   ├── production 
│   └── staging
├── infrastructure
│   ├── envoy-gateway
│   ├── redis
│   └── sources
└── clusters
    ├── production
    └── staging
```

The apps configuration is structured into:

- **apps/base/** dir contains the namespace, Helm release, Gateway and routes
- **apps/production/** and **apps/staging/** set the route hosts for each cluster

```
./apps/
├── base
│   └── aks-store
│       ├── gateway.yaml
│       ├── kustomization.yaml
│       ├── namespace.yaml
│       ├── release.yaml
│       └── routes.yaml
├── production
│   └── kustomization.yaml
└── staging
    └── kustomization.yaml
```

The `HelmRelease` in **apps/base/aks-store/** deploys the upstream chart into
the `aks-store` namespace. The release and its source reside in `cluster-config`,
as required by the Azure GitOps multi-tenancy configuration. Both UI services
are internal; Envoy Gateway routes traffic to them using Gateway API HTTPRoutes.
The Gateway's EnvoyProxy configuration exposes a NodePort service, matching the
previous ingress exposure. Configure an external load balancer or other network
access separately if needed; this demo does not provision a public IP or TLS.

```yaml
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: aks-store
  namespace: cluster-config
spec:
  targetNamespace: aks-store
  releaseName: aks-store
  chart:
    spec:
      chart: ./charts/aks-store-demo
      sourceRef:
        kind: GitRepository
        name: aks-store-demo
        namespace: cluster-config
  interval: 5m
  values:
    storeFront:
      serviceType: ClusterIP
    storeAdmin:
      serviceType: ClusterIP
```

The staging hosts are `aks-store.staging` and `aks-store-admin.staging`;
production uses `aks-store.production` and `aks-store-admin.production`.
Configure DNS or use a host header to access them.

Infrastructure:

```
./infrastructure/
├── envoy-gateway
│   ├── kustomization.yaml
│   ├── namespace.yaml
│   └── release.yaml
├── redis
│   ├── kustomization.yaml
│   ├── namespace.yaml
│   └── release.yaml
└── sources
    ├── aks-store-demo.yaml
    ├── bitnami.yaml
    ├── envoy-gateway.yaml
    └── kustomization.yaml
```

In **infrastructure/sources/** the store chart source is pinned to an upstream
Git tag. Change this tag deliberately to upgrade the application:

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: aks-store-demo
spec:
  interval: 1h
  url: https://github.com/Azure-Samples/aks-store-demo
  ref:
    tag: 2.2.0
```

The other source definitions supply the Redis and Envoy Gateway Helm charts.
The Envoy chart is pinned to v1.10.1. Helm does not automatically upgrade CRDs
in a chart's `crds/` directory; follow the
[upstream CRD upgrade instructions](https://gateway.envoyproxy.io/v1.10/install/install-helm/#upgrading-from-the-previous-version)
before upgrading the chart.

When migrating from the previous configuration with pruning enabled, Flux
removes the ingress-nginx release and its namespace. The NodePort and service
name will change, and traffic can be interrupted; update any external load
balancer and firewall configuration. Back up any data you need first.

## Bootstrap staging and production

The clusters dir contains the Flux configuration:

```
./clusters/
├── production
│   ├── apps.yaml
│   └── infrastructure.yaml
└── staging
    ├── apps.yaml
    └── infrastructure.yaml
```

In **clusters/staging/** dir we have the Kustomization definitions:

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: apps
  namespace: flux-system
spec:
  interval: 10m0s
  dependsOn:
    - name: infrastructure
  sourceRef:
    kind: GitRepository
    name: flux-system
  path: ./apps/staging
  prune: true
  wait: true
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: infrastructure
  namespace: flux-system
spec:
  interval: 10m0s
  sourceRef:
    kind: GitRepository
    name: flux-system
  path: ./infrastructure
  prune: true
  wait: true
  timeout: 12m0s
```

Create the `cluster-config` namespace before bootstrapping plain Flux; Azure GitOps
creates its configuration namespace when the configuration is created.

Note that with `path: ./apps/staging` we configure Flux to sync the staging Kustomize overlay and
with `dependsOn` we tell Flux to wait for the infrastructure Helm releases before
applying the Gateway API resources. For Azure-managed Flux configurations, enable
the infrastructure Kustomization's health checks as shown above. The Bicep
examples set `wait: true` for the same reason.

Fork this repository on your personal GitHub account and export your GitHub access token, username and repo name:

```sh
export GITHUB_TOKEN=<your-token>
export GITHUB_USER=<your-username>
export GITHUB_REPO=<repository-name>
```

Verify that your staging cluster satisfies the prerequisites with:

```sh
flux check --pre
```

Set the kubectl context to your staging cluster, create the release namespace,
and bootstrap Flux:

```sh
kubectl --context=staging create namespace cluster-config
flux bootstrap github \
    --context=staging \
    --owner=${GITHUB_USER} \
    --repository=${GITHUB_REPO} \
    --branch=main \
    --personal \
    --path=clusters/staging
```

The bootstrap command commits the manifests for the Flux components in `clusters/staging/flux-system` dir
and creates a deploy key with read-only access on GitHub, so it can pull changes inside the cluster.

Watch for the Helm releases to become ready on staging:

```sh
watch flux get helmreleases --all-namespaces
```

Verify that both UIs can be accessed via the gateway (the NodePort service can
also be exposed using your cluster's networking configuration):

```sh
kubectl -n aks-store wait gateway/aks-store --for=condition=Programmed --timeout=5m
ENVOY_SERVICE=$(kubectl -n envoy-gateway-system get service \
  -l gateway.envoyproxy.io/owning-gateway-namespace=aks-store,gateway.envoyproxy.io/owning-gateway-name=aks-store \
  -o jsonpath='{.items[0].metadata.name}')
kubectl -n envoy-gateway-system port-forward "svc/$ENVOY_SERVICE" 8080:80
# In another terminal:
curl -H "Host: aks-store.staging" http://localhost:8080/
curl -H "Host: aks-store-admin.staging" http://localhost:8080/
```

Bootstrap Flux on production by setting the context and path to your production cluster:

```sh
kubectl --context=production create namespace cluster-config
flux bootstrap github \
    --context=production \
    --owner=${GITHUB_USER} \
    --repository=${GITHUB_REPO} \
    --branch=main \
    --personal \
    --path=clusters/production
```

Watch the production reconciliation:

```console
$ flux get kustomizations --watch
NAME          	REVISION                                        READY
apps          	main/797cd90cc8e81feb30cfe471a5186b86daf2758d	True
flux-system   	main/797cd90cc8e81feb30cfe471a5186b86daf2758d	True
infrastructure	main/797cd90cc8e81feb30cfe471a5186b86daf2758d	True
```

## Encrypt Kubernetes secrets

In order to store secrets safely in a Git repository,
you can use Mozilla's SOPS CLI to encrypt Kubernetes secrets with OpenPGP or KMS.

Install [gnupg](https://www.gnupg.org/) and [sops](https://github.com/mozilla/sops):

```sh
brew install gnupg sops
```

Generate a GPG key for Flux without specifying a passphrase and retrieve the GPG key ID:

```console
$ gpg --full-generate-key
Email address: fluxcdbot@users.noreply.github.com

$ gpg --list-secret-keys fluxcdbot@users.noreply.github.com
sec   rsa3072 2020-09-06 [SC]
      1F3D1CED2F865F5E59CA564553241F147E7C5FA4
```

Create a Kubernetes secret on your clusters with the private key:

```sh
gpg --export-secret-keys \
--armor 1F3D1CED2F865F5E59CA564553241F147E7C5FA4 |
kubectl create secret generic sops-gpg \
--namespace=flux-system \
--from-file=sops.asc=/dev/stdin
```

Generate a Kubernetes secret manifest and encrypt the secret's data field with sops:

```sh
kubectl -n redis create secret generic redis-auth \
--from-literal=password=change-me \
--dry-run=client \
-o yaml > infrastructure/redis/redis-auth.yaml

sops --encrypt \
--pgp=1F3D1CED2F865F5E59CA564553241F147E7C5FA4 \
--encrypted-regex '^(data|stringData)$' \
--in-place infrastructure/redis/redis-auth.yaml
```

Add the secret to `infrastructure/redis/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: redis
resources:
  - namespace.yaml
  - release.yaml
  - redis-auth.yaml
```

Enable decryption on your clusters by editing the `infrastructure.yaml` files:

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: infrastructure
  namespace: flux-system
spec:
  # content omitted for brevity
  decryption:
    provider: sops
    secretRef:
      name: sops-gpg
```

Export the public key so anyone with access to the repository can encrypt secrets but not decrypt them:

```sh
gpg --export -a fluxcdbot@users.noreply.github.com > public.key
```

Push the changes to the main branch:

```sh
git add -A && git commit -m "add encrypted secret" && git push
```

Verify that the secret has been created in the `redis` namespace on both clusters:

```sh
kubectl --context staging -n redis get secrets
kubectl --context production -n redis get secrets
```

You can use Kubernetes secrets to provide values for your Helm releases:

```yaml
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: redis
spec:
  # content omitted for brevity
  values:
    usePassword: true
  valuesFrom:
  - kind: Secret
    name: redis-auth
    valuesKey: password
    targetPath: password
```

Find out more about Helm releases values overrides in the
[docs](https://toolkit.fluxcd.io/components/helm/helmreleases/#values-overrides).


## Add clusters

If you want to add a cluster to your fleet, first clone your repo locally:

```sh
git clone https://github.com/${GITHUB_USER}/${GITHUB_REPO}.git
cd ${GITHUB_REPO}
```

Create a dir inside `clusters` with your cluster name:

```sh
mkdir -p clusters/dev
```

Copy the sync manifests from staging:

```sh
cp clusters/staging/infrastructure.yaml clusters/dev
cp clusters/staging/apps.yaml clusters/dev
```

You could create a dev overlay inside `apps`, make sure
to change the `spec.path` inside `clusters/dev/apps.yaml` to `path: ./apps/dev`. 

Push the changes to the main branch:

```sh
git add -A && git commit -m "add dev cluster" && git push
```

Set the kubectl context and path to your dev cluster and bootstrap Flux:

```sh
kubectl --context=dev create namespace cluster-config
flux bootstrap github \
    --context=dev \
    --owner=${GITHUB_USER} \
    --repository=${GITHUB_REPO} \
    --branch=main \
    --personal \
    --path=clusters/dev
```

## Identical environments

If you want to spin up an identical environment, you can bootstrap a cluster
e.g. `production-clone` and reuse the `production` definitions.

Bootstrap the `production-clone` cluster:

```sh
kubectl --context=production-clone create namespace cluster-config
flux bootstrap github \
    --context=production-clone \
    --owner=${GITHUB_USER} \
    --repository=${GITHUB_REPO} \
    --branch=main \
    --personal \
    --path=clusters/production-clone
```

Pull the changes locally:

```sh
git pull origin main
```

Create a `kustomization.yaml` inside the `clusters/production-clone` dir:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - flux-system
  - ../production/infrastructure.yaml
  - ../production/apps.yaml
```

Note that besides the `flux-system` kustomize overlay, we also include
the `infrastructure` and `apps` manifests from the production dir.

Push the changes to the main branch:

```sh
git add -A && git commit -m "add production clone" && git push
```

Tell Flux to deploy the production workloads on the `production-clone` cluster:

```sh
flux reconcile kustomization flux-system \
    --context=production-clone \
    --with-source 
```

## Testing

Any change to the Kubernetes manifests or to the repository structure should be validated in CI before
a pull requests is merged into the main branch and synced on the cluster.

This repository contains the following GitHub CI workflows:

* the [test](./.github/workflows/test.yaml) workflow validates the Kubernetes manifests and Kustomize overlays with [kubeconform](https://github.com/yannh/kubeconform)
* the [e2e](./.github/workflows/e2e.yaml) workflow starts a Kubernetes cluster in CI and tests the staging setup by running Flux in Kubernetes Kind
