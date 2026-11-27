# Renovate Workflow

## Overview

The Renovate workflow provides centralized dependency management through a reusable GitHub Actions workflow.

Consumer repositories invoke the platform workflow rather than maintaining individual Renovate execution environments.

The platform standardizes:

- Renovate execution
- GitHub authentication
- Infisical integration
- Runner configuration
- Shared Renovate configuration
- Dependency dashboards
- Dependency pull request generation

## Architecture

```text
Consumer Repository
        |
        v
Reusable renovate.yaml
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

## Workflow Usage

Create `.github/workflows/renovate.yaml`:

```yaml
name: Renovate

on:
  workflow_dispatch:

  schedule:
    - cron: "0 3 * * *"

jobs:
  renovate:
    name: Renovate

    permissions:
      contents: write
      pull-requests: write
      issues: write
      id-token: write

    uses: konkele-homelab/ci-platform/.github/workflows/renovate.yaml@main

    with:
      runner: ci-build
```

The reusable workflow automatically configures Renovate to operate against the calling repository.

For production usage, pin the reusable workflow to a reviewed release tag or commit SHA rather than relying indefinitely on `main`.

### Optional Infisical Overrides

The reusable workflow includes default Infisical configuration.

Repositories that use a different Infisical deployment or environment may override the defaults:

```yaml
jobs:
  renovate:
    uses: konkele-homelab/ci-platform/.github/workflows/renovate.yaml@main

    with:
      infisical_domain: https://infisical.example.com
      infisical_identity_id: 00000000-0000-0000-0000-000000000000
      infisical_project_slug: example-project
      infisical_env_slug: dev
```

## Workflow Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `runner` | No | `ci-build` | GitHub Actions runner label |
| `container_image` | No | `ghcr.io/renovatebot/renovate:latest` | Renovate container image |
| `infisical_domain` | No | `https://infisical.lab.konkel.us` | Infisical server endpoint |
| `infisical_identity_id` | No | `fb9fd2ab-f516-4af2-b934-b863c5b1d2c8` | Infisical machine identity |
| `infisical_project_slug` | No | `ci-platform-mo-y8` | Infisical project |
| `infisical_env_slug` | No | `prod` | Infisical environment |

## Required GitHub Permissions

The calling workflow must grant:

```yaml
permissions:
  contents: write
  pull-requests: write
  issues: write
  id-token: write
```

These permissions support:

- Reading and updating repository content
- Creating and updating dependency pull requests
- Managing the Dependency Dashboard issue
- Authenticating to Infisical through GitHub OIDC

The reusable workflow cannot elevate permissions beyond those granted by its caller.

## Infisical Configuration

The workflow retrieves the Renovate authentication token from Infisical.

| Variable | Required | Description |
| --- | --- | --- |
| `RENOVATE_TOKEN` | Yes | GitHub authentication token used by Renovate |

The reusable workflow provides default Infisical connection settings.

Consumer repositories may optionally override the Infisical domain, identity, project, and environment through workflow inputs.

The token must have sufficient GitHub permissions to perform the operations expected of Renovate.

The token is not an OIDC token. GitHub OIDC authenticates the workflow to Infisical, while `RENOVATE_TOKEN` authenticates Renovate to GitHub.

## Runtime Configuration

The reusable workflow configures:

| Variable | Value | Purpose |
| --- | --- | --- |
| `RENOVATE_PLATFORM` | `github` | GitHub platform integration |
| `RENOVATE_REPOSITORIES` | Calling repository | Restricts Renovate to the current repository |
| `LOG_LEVEL` | `info` | Renovate logging verbosity |

The workflow validates the required Renovate configuration before execution.

Renovate runs directly inside the configured Renovate container.

No repository checkout step is required by the reusable workflow.

## Shared Renovate Configuration

The platform provides a shared configuration at:

```text
renovate/renovate.json
```

Consumer repositories can inherit this configuration through their own `renovate.json`.

Example:

```json
{
  "extends": [
    "github>konkele-homelab/ci-platform//renovate/renovate.json"
  ]
}
```

This allows organization-wide Renovate behavior to be maintained centrally.

Repository-specific configuration can extend or customize the shared defaults.

## Default Configuration

The shared configuration extends:

```json
{
  "extends": [
    "config:recommended"
  ]
}
```

Additional platform defaults include:

| Setting | Behavior |
| --- | --- |
| `dependencyDashboard` | Enables the Dependency Dashboard |
| `labels` | Applies the `dependencies` label |
| `prConcurrentLimit` | Limits concurrent dependency PRs to 10 |
| GitHub Actions package rule | Enables automerge for matching updates |
| Major update package rule | Requires Dependency Dashboard approval |

## GitHub Actions Automerge

The shared configuration enables automerge for updates matching the `github-actions` manager.

This behavior is configured through:

```json
{
  "matchManagers": [
    "github-actions"
  ],
  "automerge": true
}
```

## Major Version Updates

Major updates require Dependency Dashboard approval:

```json
{
  "matchUpdateTypes": [
    "major"
  ],
  "dependencyDashboardApproval": true
}
```

These are Renovate configuration rules, not guarantees that every update will be merged or approved automatically.

## Repository-Specific Configuration

Repositories can extend the shared configuration with additional package rules.

Example:

```json
{
  "extends": [
    "github>konkele-homelab/ci-platform//renovate/renovate.json"
  ],

  "packageRules": [
    {
      "matchManagers": [
        "kustomize"
      ],
      "groupName": "actions-runner-controller"
    }
  ]
}
```

This example groups matching Kustomize updates under a common dependency group.

Repository-specific rules can customize:

- Dependency grouping
- Automerge behavior
- Version constraints
- Update schedules
- Package exclusions
- Approval requirements

## Dependency Dashboard

The Dependency Dashboard is enabled by default.

It provides visibility into:

- Outstanding dependency updates
- Pending pull requests
- Major version updates requiring approval
- Ignored dependencies
- Updates awaiting processing

The dashboard is maintained as a GitHub issue in the consumer repository.

## Execution Behavior

The reusable workflow:

- Runs on the configured runner
- Uses the configured Renovate container image
- Has a 30-minute timeout
- Uses a concurrency group scoped to the calling repository
- Does not cancel an existing matching execution when a new run starts

This prevents concurrent Renovate executions against the same repository.

## Recommended Practices

- Use the shared Renovate configuration.
- Keep repository-specific rules in the consumer repository.
- Review major version upgrades.
- Monitor the Dependency Dashboard.
- Use appropriately scoped GitHub credentials.
- Pin reusable workflow versions for production usage.
- Periodically review the shared Renovate configuration and authentication permissions.
