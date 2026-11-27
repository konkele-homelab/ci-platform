# Architecture

## Overview

The CI Platform centralizes reusable CI/CD functionality into GitHub Actions workflows.

Consumer repositories invoke platform workflows rather than implementing their own build infrastructure, registry authentication, or dependency automation.

The platform currently provides two reusable workflows:

| Workflow | Purpose |
|-----------|----------|
| `build-container.yaml` | Builds and publishes OCI container images |
| `renovate.yaml` | Runs Renovate for automated dependency management |

Both workflows integrate with Infisical using GitHub Actions OIDC authentication.

---

## Platform Architecture

```text
             Consumer Repositories
                      |
          +-----------+-----------+
          |                       |
          v                       v
   Build Container              Renovate
      Workflow                  Workflow
          |                       |
          +-----------+-----------+
                      |
                      v
                 GitHub OIDC
                      |
                      v
                  Infisical
                      |
          +-----------+-----------+
          |                       |
          v                       v
    Registry Credentials     RENOVATE_TOKEN
          |                       |
          v                       v
     OCI Registry              Renovate
          |                       |
          v                       v
    Remote BuildKit           GitHub API
          |
          v
    Published Images
```

---

## Build Workflow Architecture

The build workflow provides a standardized container image build and publishing process.

### Execution Flow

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
 Resolve Registry Namespace
        |
        v
  OCI Registry Login
        |
        v
 Remote BuildKit Builder
        |
        +--> Registry Build Cache
        |
        v
 Generate OCI Metadata
        |
        v
 Build and Push Image
        |
        v
    OCI Registry
        |
        v
 Workflow Outputs
```

### Responsibilities

#### Platform Responsibilities

- Authenticate to Infisical using GitHub OIDC.
- Retrieve registry credentials.
- Validate registry configuration.
- Resolve the registry namespace.
- Authenticate to the OCI registry.
- Configure a remote BuildKit builder.
- Generate OCI metadata and image tags.
- Build and publish container images.
- Import and export registry-backed BuildKit cache.
- Expose image references as reusable workflow outputs.
- Clean up the BuildKit builder.

#### Consumer Repository Responsibilities

- Maintain application source code.
- Maintain Dockerfiles.
- Define build context.
- Supply build-specific inputs.
- Configure workflow triggers.
- Grant required GitHub Actions permissions.
- Decide which image references to deploy.

### Image Outputs

The reusable workflow exposes three outputs:

| Output | Description |
|----------|-------------|
| `image` | Fully qualified image name without a tag |
| `reference` | Immutable SHA-tagged image reference |
| `tags` | Published image tags |

These outputs allow downstream deployment workflows to consume the image produced by the build.

---

## Renovate Architecture

The Renovate workflow provides centralized dependency automation.

### Execution Flow

```text
Consumer Repository
        |
        v
   renovate.yaml
        |
        +--> GitHub OIDC
        |
        v
     Infisical
        |
        v
   RENOVATE_TOKEN
        |
        v
      Renovate
        |
        v
     GitHub API
        |
        +--> Dependency Dashboard
        |
        +--> Pull Requests
        |
        +--> Dependency Updates
```

### Responsibilities

#### Platform Responsibilities

- Authenticate to Infisical using GitHub OIDC.
- Retrieve the Renovate authentication token.
- Configure the GitHub Renovate platform.
- Restrict execution to the calling repository.
- Validate required configuration.
- Execute Renovate.
- Apply repository-provided Renovate configuration.

#### Consumer Repository Responsibilities

- Configure Renovate workflow triggers.
- Grant required GitHub Actions permissions.
- Extend the shared Renovate configuration.
- Define repository-specific package rules.
- Review dependency updates.
- Approve major dependency upgrades when required.
- Merge validated pull requests.

---

## Shared Platform Components

### GitHub Actions

Provides:

- Reusable workflow execution.
- Workflow inputs and outputs.
- Repository permissions.
- OIDC identity tokens.
- Scheduled and event-driven execution.

### Infisical

Provides centralized storage and retrieval of platform credentials.

The platform uses Infisical for:

- OCI registry credentials.
- Registry namespace configuration.
- Renovate authentication.

### OCI Registry

Stores:

- Published container images.
- Immutable SHA-tagged images.
- Mutable image tags.
- Registry-backed BuildKit cache artifacts.

### Remote BuildKit

Performs container image builds using a shared remote BuildKit endpoint.

### Renovate

Automates dependency discovery, version updates, dependency dashboards, and pull request generation.

---

## Design Principles

### Centralize Platform Logic

Common CI/CD functionality belongs in reusable workflows.

Consumer repositories should contain application-specific configuration rather than duplicated platform infrastructure.

### Centralize Secret Management

Credentials are maintained in Infisical rather than individual consumer repository secrets.

### Prefer OIDC Authentication

GitHub Actions uses OIDC to authenticate to Infisical without requiring a static Infisical credential in the consumer repository.

### Optimize for Ephemeral Runners

Workflows should function correctly on disposable runner infrastructure.

### Separate Platform and Application Responsibilities

The platform owns shared execution logic.

Consumer repositories own application configuration, dependency decisions, and deployment policies.

### Standardize Delivery Processes

Container builds and dependency management should behave consistently across repositories.
