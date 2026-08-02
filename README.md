# CI Platform

Reusable GitHub Actions workflows for standardized container image builds.

The CI Platform centralizes container build automation, image publishing, registry authentication, OCI metadata generation, and BuildKit cache management so that consuming repositories can build images with minimal configuration.

---

## Features

- Reusable GitHub Actions workflow
- Infisical authentication using GitHub OIDC
- Centralized registry credential management
- Remote BuildKit support
- Multi-platform container builds
- Registry-backed BuildKit caching
- Automatic OCI metadata generation
- Automatic image tagging
- Standardized image outputs for downstream workflows

---

## Repository Layout

```text
.
├── .github/
│   └── workflows/
│       ├── build-container.yaml
│       └── test-platform.yaml
├── examples/
│   ├── build-example-complete.yaml
│   └── build-example-minimal.yaml
├── images/
│   └── test/
│       └── Dockerfile
└── README.md
```

---

## Quick Start

Build an image using the reusable workflow:

```yaml
name: Build Image

on:
  workflow_dispatch:

jobs:
  build:
    uses: your-org/ci-platform/.github/workflows/build-container.yaml@v1

    with:
      image_name: my-application
```

No registry credentials need to be provided by the consuming repository.

---

## How It Works

```text
Consumer Repository
        |
        v
build-container.yaml
        |
        +--> GitHub OIDC
        |
        v
Infisical
        |
        v
Registry Credentials
        |
        v
Remote BuildKit
        |
        v
OCI Registry
```

The reusable workflow:

1. Authenticates to Infisical using GitHub OIDC.
2. Retrieves registry configuration and credentials.
3. Creates a remote BuildKit builder.
4. Generates OCI metadata and tags.
5. Builds and pushes the image.
6. Publishes image references as workflow outputs.
7. Removes the temporary BuildKit builder.

---

## Workflow Inputs

| Input | Required | Default | Description |
|---------|----------|----------|-------------|
| image_name | Yes | — | Image path within the target registry namespace |
| registry_namespace | No | Infisical (`CI_REGISTRY_NAMESPACE`) | Registry namespace override for published images |
| runner | No | ci-build | Runner label |
| container_image | No | ghcr.io/actions/actions-runner:latest | Job container image |
| platforms | No | linux/amd64 | Target build platforms |
| dockerfile | No | Dockerfile | Dockerfile location |
| context | No | . | Build context |
| buildkit_host | No | tcp://buildkitd.buildkit.svc.cluster.local:1234 | Remote BuildKit endpoint |
| cache_namespace | No | ci-cache | Registry namespace for BuildKit cache |
| build_args | No | — | Docker build arguments |
| extra_tags | No | — | Additional docker/metadata-action tags |

---

## Workflow Outputs

| Output | Description |
|----------|-------------|
| image | Fully-qualified image name without a tag |
| reference | SHA-tagged immutable image reference |
| tags | Generated image tags |

Example:

```text
image:
harbor.example.com/applications/my-app

reference:
harbor.example.com/applications/my-app:sha-0123456
```

---

## Image Tags

The workflow automatically generates:

- Branch tags
- Pull request tags
- Commit SHA tags
- Semantic version tags
- `latest` on the default branch
- `latest` on version releases

Additional tags can be supplied:

```yaml
extra_tags: |
  type=raw,value=testing
```

---

## Build Cache

BuildKit cache is stored in the registry:

```text
<registry>/<cache_namespace>/<image>:buildcache-<platform>
```

Example:

```text
harbor.example.com/ci-cache/my-app:buildcache-linux-amd64
```

Benefits:

- Faster rebuilds
- Shared cache between runners
- Works with ephemeral ARC runners
- No dependency on local runner cache

---

## Security Model

The reusable workflow is the trust boundary.

Consumer repositories do not need to:

- Store registry credentials
- Authenticate to Infisical
- Manage registry passwords
- Pass credentials to the workflow

The workflow retrieves registry credentials directly from Infisical using GitHub OIDC.

By default, the registry namespace is also retrieved from Infisical (`CI_REGISTRY_NAMESPACE`). Callers may optionally override the namespace using the `registry_namespace` workflow input without changing the registry host or credentials.

Required Infisical variables:

| Variable | Description |
|-----------|-------------|
| CI_REGISTRY | Registry hostname |
| CI_REGISTRY_NAMESPACE | Registry namespace |
| CI_REGISTRY_USERNAME | Registry username |
| CI_REGISTRY_PASSWORD | Registry password |

The recommended trust model restricts the Infisical machine identity using the GitHub Actions `job_workflow_ref` claim.

---

## Examples

Minimal example:

```text
examples/build-example-minimal.yaml
```

Complete example:

```text
examples/build-example-complete.yaml
```

---

## Platform Testing

The repository includes:

```text
.github/workflows/test-platform.yaml
images/test/Dockerfile
```

The platform test workflow exercises the same reusable workflow used by consumers and validates:

- Infisical authentication
- Registry authentication
- Remote BuildKit connectivity
- Image building
- Image publishing
- OCI metadata generation
- BuildKit cache functionality

---

## Design Principles

### Centralize CI Infrastructure

Common build functionality belongs in reusable workflows rather than individual repositories.

### Keep Secrets Centralized

Registry credentials remain in Infisical and are not distributed to consumers.

### Use OIDC Authentication

GitHub OIDC provides short-lived identity for secure access to Infisical.

### Keep the Trust Boundary Narrow

Access should be granted to the reusable workflow rather than to every consuming repository.

### Prefer Application-Specific Testing

Runtime validation belongs in application repositories where application requirements are known.

### Optimize for Ephemeral Runners

Builds should not depend on local runner state. Remote BuildKit and registry-backed caching provide persistence where necessary.

### Minimize Workflow Complexity

The platform should standardize common functionality while avoiding unnecessary abstractions.