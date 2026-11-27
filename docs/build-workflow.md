# Build Container Workflow

## Overview

The Build Container workflow provides a reusable GitHub Actions workflow for building and publishing OCI container images.

It centralizes:

- Registry authentication
- Infisical integration
- Remote BuildKit configuration
- Image metadata generation
- Image tagging
- Registry-backed build caching
- Image publishing
- Workflow outputs

Consumer repositories invoke the reusable workflow and provide only application-specific build configuration.

---

## Architecture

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
 Resolve Namespace
        |
        v
 Registry Login
        |
        v
 Remote BuildKit
        |
        +--> Registry Cache
        |
        v
 Generate Image Metadata
        |
        v
 Build and Push
        |
        v
    OCI Registry
```

---

## Basic Usage

Create `.github/workflows/build-container.yaml` in the consumer repository:

```yaml
name: Build Container Image

on:
  workflow_dispatch:

  push:
    branches:
      - main

jobs:
  build:
    permissions:
      contents: read
      id-token: write

    uses: konkele-homelab/ci-platform/.github/workflows/build-container.yaml@main

    with:
      image_name: example-image
```

The `image_name` input is required.

All other inputs have defaults.

For production usage, pin the reusable workflow to a reviewed release tag or commit SHA rather than relying indefinitely on `main`.

### Optional Infisical Overrides

The reusable workflow includes default Infisical configuration.

Repositories that use a different Infisical deployment or environment may override the defaults:

```yaml
with:
  image_name: example-image

  infisical_domain: https://infisical.example.com
  infisical_identity_id: 00000000-0000-0000-0000-000000000000
  infisical_project_slug: example-project
  infisical_env_slug: dev
```

---

## Workflow Inputs

| Input | Required | Default | Description |
|---------|----------|----------|-------------|
| `image_name` | Yes | — | Image path inside the registry namespace |
| `runner` | No | `ci-build` | GitHub Actions runner label |
| `container_image` | No | `ghcr.io/actions/actions-runner:latest` | Container used by the job |
| `platforms` | No | `linux/amd64` | Target build platforms |
| `dockerfile` | No | `Dockerfile` | Dockerfile path |
| `context` | No | `.` | Build context directory |
| `buildkit_host` | No | `tcp://buildkitd.buildkit.svc.cluster.local:1234` | Remote BuildKit endpoint |
| `registry_namespace` | No | Empty | Optional registry namespace override |
| `cache_namespace` | No | `ci-cache` | Registry namespace used for BuildKit cache |
| `build_args` | No | Empty | Docker build arguments |
| `extra_tags` | No | Empty | Additional metadata-action tag definitions |
| `infisical_domain` | No | `https://infisical.lab.konkel.us` | Infisical server endpoint |
| `infisical_identity_id` | No | `fb9fd2ab-f516-4af2-b934-b863c5b1d2c8` | Infisical machine identity |
| `infisical_project_slug` | No | `ci-platform-mo-y8` | Infisical project |
| `infisical_env_slug` | No | `prod` | Infisical environment |

---

## Registry Namespace

The workflow resolves the registry namespace in this order:

1. The `registry_namespace` input, if provided.
2. The `CI_REGISTRY_NAMESPACE` variable retrieved from Infisical.

If neither is configured, the build fails.

---

## Build Arguments

Build arguments are provided one per line.

Example:

```yaml
with:
  image_name: example-image

  build_args: |
    APP_ENV=production
    BUILD_VERSION=${{ github.sha }}
```

Lines beginning with `#` and empty lines are ignored.

> Do not use Docker build arguments for secrets. Build arguments can become visible through build metadata, logs, or image history. Use appropriate BuildKit secret mounts for sensitive build-time values instead.

---

## Additional Tags

The `extra_tags` input accepts additional `docker/metadata-action` tag definitions.

Example:

```yaml
with:
  image_name: example-image

  extra_tags: |
    type=raw,value=stable
    type=raw,value=build-${{ github.run_number }}
```

---

## Required Infisical Variables

The build workflow retrieves the following variables:

| Variable | Required | Description |
|------------|----------|-------------|
| `CI_REGISTRY` | Yes | OCI registry hostname |
| `CI_REGISTRY_USERNAME` | Yes | Registry authentication username |
| `CI_REGISTRY_PASSWORD` | Yes | Registry authentication password |
| `CI_REGISTRY_NAMESPACE` | Conditional | Default registry namespace |

`CI_REGISTRY_NAMESPACE` is only required when no `registry_namespace` input is supplied.

The reusable workflow provides default Infisical connection settings.

Consumer repositories may optionally override the Infisical domain, identity, project, and environment through workflow inputs when using alternate Infisical deployments or environments.

---

## Image Naming

Published images use the following naming structure:

```text
<registry>/<namespace>/<image_name>:<tag>
```

Example:

```text
registry.example.com/example-project/example-image:main
```

The registry namespace can be overridden per repository through the `registry_namespace` input.

---

## Image Tag Generation

The workflow uses `docker/metadata-action@v5`.

Built-in tag definitions include:

| Tag Definition | Purpose |
|----------------|---------|
| Branch reference | Branch builds |
| PR reference | Pull request builds |
| SHA | Immutable commit reference |
| Semantic version | Full release version |
| Major version | Major compatibility tag |
| Major/minor version | Minor compatibility tag |
| `latest` | Main branch and version-tag builds |

Examples of generated tags:

```text
main
dev
pr-42
sha-a1b2c3d
1.4.2
1
1.4
latest
```

Actual tags depend on the Git event that triggered the workflow.

### Latest Tag

The `latest` tag is enabled for:

- Pushes to `main`
- Version tags beginning with `v`

### Branch and Pull Request Tags

Branch and pull request tags are generated automatically by `docker/metadata-action`.

Additional tags can be supplied through `extra_tags`.

---

## BuildKit Cache

The workflow uses registry-backed BuildKit caching.

Default cache structure:

```text
<registry>/<cache_namespace>/<image_name>:buildcache-<platform>
```

Example:

```text
registry.example.com/ci-cache/example-image:buildcache-linux-amd64
```

Cache imports and exports use:

```text
--cache-from type=registry
--cache-to type=registry,mode=max
```

The platform suffix separates caches for different target platform combinations.

The cache namespace can be changed using `cache_namespace`.

---

## Workflow Outputs

The workflow exposes three outputs:

| Output | Description |
|---------|-------------|
| `image` | Fully qualified image name without a tag |
| `reference` | Immutable SHA-tagged image reference |
| `tags` | All generated image tags |

### Consuming Outputs

A downstream job can consume the build outputs:

```yaml
jobs:
  build:
    permissions:
      contents: read
      id-token: write

    uses: konkele-homelab/ci-platform/.github/workflows/build-container.yaml@main

    with:
      image_name: example-image

  deploy:
    needs: build
    runs-on: ubuntu-latest

    steps:
      - name: Display image reference
        env:
          IMAGE: ${{ needs.build.outputs.reference }}
        run: echo "${IMAGE}"
```

The `reference` output is intended for deployments that require an immutable image reference.

---

## GitHub Permissions

The calling workflow must grant the permissions required by the reusable workflow.

Recommended permissions:

```yaml
permissions:
  contents: read
  id-token: write
```

The reusable workflow uses OIDC to authenticate to Infisical and read repository source code.

GitHub does not allow a reusable workflow to elevate permissions beyond those granted by its caller.

---

## Execution Behavior

The build job:

- Has a 60-minute timeout.
- Uses the configured runner.
- Runs inside the configured container image.
- Uses a concurrency group scoped to repository, image, and Git reference.
- Cancels an existing matching build when a newer matching build starts.
- Removes its BuildKit builder after execution, including failed executions.

---

## Recommended Workflow Triggers

A typical consumer workflow:

```yaml
name: Build Container Image

on:
  workflow_dispatch:

  push:
    branches:
      - main
      - dev

    tags:
      - "v*.*.*"

jobs:
  build:
    permissions:
      contents: read
      id-token: write

    uses: konkele-homelab/ci-platform/.github/workflows/build-container.yaml@main

    with:
      image_name: example-image
```

This supports:

- Development builds
- Main branch builds
- Manual builds
- Semantic version releases
