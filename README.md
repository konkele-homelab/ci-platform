# CI Platform

Reusable GitHub Actions workflows for standardized software delivery.

The CI Platform centralizes common CI/CD capabilities including container image builds, dependency management, registry authentication, BuildKit integration, and secret retrieval through Infisical.

## Available Workflows

### Build Container Image

Build and publish OCI container images using:

- GitHub OIDC authentication
- Infisical secret management
- Remote BuildKit builders
- Registry-backed cache
- Automatic OCI metadata
- Standardized image outputs

Workflow:

```yaml
uses: konkele-homelab/ci-platform/.github/workflows/build-container.yaml@main
```

Documentation:

- [Build Workflow](docs/build-workflow.md)
- [Image Lifecycle](docs/image-lifecycle.md)

### Renovate

Self-hosted Renovate automation using:

- GitHub OIDC authentication
- Infisical-managed credentials
- Centralized Renovate configuration
- Dependency dashboards
- Automated dependency updates

Workflow:

```yaml
uses: konkele-homelab/ci-platform/.github/workflows/renovate.yaml@main
```

Documentation:

- [Renovate Workflow](docs/renovate-workflow.md)

## Repository Layout

```text
.
├── .github/workflows
├── docs
├── examples
├── renovate
└── images/test
```

## Architecture

The CI Platform uses reusable workflows as the trust boundary.

```text
Repository
    |
    v
Reusable Workflow
    |
    +--> GitHub OIDC
    |
    v
Infisical
    |
    v
Registry / GitHub APIs
```

Additional documentation:

- [Architecture](docs/architecture.md)
- [Security Model](docs/security-model.md)

## Examples

Build workflow examples:

- examples/build-example-minimal.yaml
- examples/build-example-complete.yaml

Renovate examples:

- examples/renovate-example.yaml
- examples/renovate-config-example.json

## License

MIT
