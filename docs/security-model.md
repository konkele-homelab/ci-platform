# Security Model

## Overview

The CI Platform uses reusable GitHub Actions workflows to centralize privileged CI/CD operations and credential retrieval.

Consumer repositories invoke platform workflows without directly maintaining registry credentials or Renovate authentication tokens.

GitHub Actions OIDC provides authentication to Infisical.

Infisical provides centralized storage and retrieval of the credentials required by each workflow.

## Authentication Architecture

```text
        Consumer Repository
                 |
                 v
          GitHub Actions
                 |
                 v
             OIDC Token
                 |
                 v
             Infisical
                 |
         +-------+-------+
         |               |
         v               v
   Registry Secrets  Renovate Token
         |               |
         v               v
    OCI Registry      GitHub API
```

## OIDC Authentication

GitHub Actions generates an OIDC identity token for the running workflow.

The Infisical secrets action uses this token to authenticate against the configured Infisical identity.

This avoids storing a static Infisical authentication credential in consumer repositories.

The OIDC token is short-lived and is used for authentication rather than as the registry or Renovate credential itself.

## Infisical Integration

The reusable workflows provide default Infisical connection settings.

| Setting | Purpose |
|----------|---------|
| INFISICAL_DOMAIN | Infisical server endpoint |
| INFISICAL_IDENTITY_ID | Machine identity used for authentication |
| INFISICAL_PROJECT_SLUG | Infisical project |
| INFISICAL_ENV_SLUG | Infisical environment |

By default, both reusable workflows use the same Infisical identity and project configuration.

This provides a consistent authentication model across platform workflows.

Consumers may override these settings through workflow inputs when operating in alternate environments or Infisical deployments.

## Build Workflow Credentials

The build workflow retrieves registry configuration from Infisical.

Required variables:

| Variable | Purpose |
|-----------|---------|
| CI_REGISTRY | OCI registry hostname |
| CI_REGISTRY_USERNAME | Registry authentication username |
| CI_REGISTRY_PASSWORD | Registry authentication password |

Optional variable:

| Variable | Purpose |
|-----------|---------|
| CI_REGISTRY_NAMESPACE | Default registry namespace |

The namespace can alternatively be provided through the registry_namespace workflow input.

### Credential Usage

The workflow uses registry credentials to:

- Authenticate to the OCI registry.
- Pull existing BuildKit cache artifacts.
- Publish updated BuildKit cache artifacts.
- Push newly built container images.

Registry credentials are retrieved at runtime and are not required as consumer repository secrets.

## Renovate Workflow Credentials

The Renovate workflow retrieves:

| Variable | Purpose |
|-----------|---------|
| RENOVATE_TOKEN | GitHub authentication token used by Renovate |

The token is stored centrally in Infisical and injected into the Renovate job environment.

Important distinction:

- GitHub OIDC authenticates GitHub Actions to Infisical.
- RENOVATE_TOKEN authenticates Renovate to GitHub.

The Renovate token is a stored credential, not a short-lived OIDC token. Its lifetime and rotation are managed independently.

The token should have only the GitHub permissions required for the repositories Renovate manages.

## GitHub Actions Permissions

The consumer repository must grant the permissions required by the reusable workflow.

### Build Workflow

```yaml
permissions:
  contents: read
  id-token: write
```

These permissions allow repository checkout and OIDC authentication.

### Renovate Workflow

```yaml
permissions:
  contents: write
  pull-requests: write
  issues: write
  id-token: write
```

These permissions allow Renovate to manage repository content, dependency pull requests, dashboard issues, and authenticate to Infisical.

GitHub reusable workflows cannot elevate permissions beyond those granted by the calling workflow.

Permissions should be explicitly configured rather than relying on repository defaults.

## Trust Boundaries

The platform has several distinct trust boundaries.

### Consumer Repository

Consumer repositories control:

- Workflow triggers.
- Workflow inputs.
- Requested GitHub permissions.
- Application source code.
- Dockerfiles and build arguments.
- Repository-specific Renovate configuration.
- Deployment decisions.

### Reusable Workflows

Reusable workflows control:

- Secret retrieval.
- Registry authentication.
- Build execution.
- Image publishing.
- Renovate execution.
- Runtime configuration.

### Infisical

Infisical controls:

- Centralized credential storage.
- Machine identity authentication.
- Environment-specific secret access.
- Credential rotation and lifecycle.

### External Services

The OCI registry and GitHub receive credentials or authenticated requests from their respective workflows.

Access to these services should be limited to the operations required by the platform.

## OIDC Identity Restrictions

Infisical machine identity policies should restrict which GitHub Actions workflows can authenticate.

Recommended GitHub OIDC claims to evaluate include:

| Claim | Purpose |
|---------|---------|
| repository | Restricts access to specific repositories |
| repository_owner | Restricts access to an organization |
| job_workflow_ref | Identifies the reusable workflow being executed |

Where supported by the Infisical identity configuration, use restrictive claim matching rather than broad organization-wide access.

The exact claim values should be verified against the tokens issued by the GitHub Actions execution environment before applying identity restrictions.

## Secret Management Principles

Secrets should remain centralized in Infisical.

Consumer repositories should not contain:

- Registry passwords.
- Renovate authentication tokens.
- Infisical authentication credentials.
- Long-lived service credentials.

Reusable workflows retrieve the credentials required for their execution.

Sensitive values should not be:

- Printed in workflow logs.
- Written to workflow outputs.
- Embedded in container images.
- Passed through Docker build arguments.
- Exposed to unrelated jobs.

Build arguments are intended for non-sensitive configuration, not secret distribution.

## Additional Security Recommendations

- Pin third-party GitHub Actions to reviewed versions or commit SHAs.
- Pin reusable workflow references to reviewed releases or commit SHAs.
- Scope Infisical identities to the required repositories and workflows.
- Use least-privilege registry accounts.
- Scope Renovate tokens to the repositories they manage.
- Rotate stored credentials periodically.
- Review GitHub Actions permissions.
- Protect the platform repository's default branch.
- Review changes to reusable workflows before publishing releases.
- Avoid exposing secrets to untrusted pull request execution contexts.

## Security Principles

- Centralize credential storage.
- Prefer OIDC over static Infisical authentication.
- Minimize credential distribution.
- Grant least-privilege permissions.
- Restrict machine identity access.
- Keep credentials out of source code and container images.
- Treat reusable workflows as privileged platform components.
- Maintain clear separation between platform and consumer responsibilities.
