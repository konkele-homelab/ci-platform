# Container Image Tagging & Harbor Retention Strategy

## Goals

This strategy provides:

- Immutable images for reproducible deployments
- Git-driven release management
- Short-term rollback capability
- Automatic cleanup of development artifacts
- Permanent retention of released versions
- Minimal Harbor administration

---

# Tag Types

The reusable build workflow can generate several tag types. Most repositories only use a subset of these tags.

The recommended strategy uses:

- `dev`
- `main`
- `latest`
- `sha-*`
- Semantic version tags (`1.2.3`)

Additional branch and pull request tags can be enabled when needed.

| Tag | Mutable | Purpose | Recommended |
|------|----------|----------|----------|
| `sha-<commit>` | No | Immutable build artifact | ✅ |
| `main` | Yes | Latest build from the main branch | ✅ |
| `dev` | Yes | Latest build from the development branch | ✅ |
| `latest` | Yes | Convenience tag for main and release builds | ✅ |
| `<major>.<minor>.<patch>` | No | Immutable release version | ✅ |
| `<major>.<minor>` | Yes | Minor release compatibility tag | Optional |
| `<major>` | Yes | Major release compatibility tag | Optional |
| `<branch>` | Yes | Latest build for a branch | Optional |
| `pr-<number>` | Yes | Latest build for a pull request | Optional |

Examples:

```text
sha-a1b2c3d
main
dev
latest
1.4.2
1.4
1
feature-login
pr-42
```

---

# Development Workflow

Every build receives a unique immutable SHA tag.

Example:

```text
sha-a1b2c3d
```

A later build produces a new SHA image:

```text
sha-f8e19ab
```

Each SHA tag permanently identifies the exact source revision that produced the image.

Mutable tags such as `main`, `dev`, and `latest` move forward as new builds are published.

Example:

```text
main
dev
latest
sha-f8e19ab
```

Branch and pull request tags may also be published when enabled by the calling workflow:

```text
feature-login
pr-42
```

These tags provide convenient references to the newest build while immutable SHA tags remain the source of truth for reproducibility.

---

# Release Workflow

Releases are created from Git tags.

```bash
git tag v1.4.2
git push origin v1.4.2
```

The release workflow publishes:

```text
1.4.2
1.4
1
latest
sha-a1b2c3d
```

The full semantic version (`1.4.2`) is the immutable release identifier.

Short semantic version tags (`1.4` and `1`) are convenience tags that move forward as newer releases are published.

Release images should always be generated from Git tags and never manually rebuilt from other commits.

---

# Deployment Guidelines

## Development

Deploy immutable SHA tags:

```text
sha-f8e19ab
```

This guarantees the running workload exactly matches the image that was tested.

## Production

Deploy immutable release tags:

```text
1.4.2
```

Avoid deploying mutable tags:

```text
main
dev
latest
feature-login
pr-42
1.4
1
```

These tags move as new images are published.

---

# Recommended Workflow Triggers

For most repositories:

```yaml
on:
  workflow_dispatch:

  push:
    branches:
      - main
      - dev

    tags:
      - "v*.*.*"
```

This produces the following tags:

| Git Event | Published Tags |
|------------|----------------|
| Push to `dev` | `dev`, `sha-<commit>` |
| Push to `main` | `main`, `latest`, `sha-<commit>` |
| Push `v1.4.2` | `1.4.2`, `1.4`, `1`, `latest`, `sha-<commit>` |

Repositories with additional development workflows may also enable:

- Feature branches
- Release branches
- Hotfix branches
- Pull request builds

When enabled, additional tags are generated automatically using `docker/metadata-action`.

Examples:

```text
feature-login
release-2.0
hotfix-auth
pr-42
```

These tags are intended for temporary development workflows and generally do not require dedicated Harbor retention rules.

---

# Harbor Retention Strategy

Harbor retention rules identify which artifacts should be kept.

Artifacts that do not match any retention rule eventually become eligible for deletion.

## Permanent Retention

Retain all release versions.

| Setting | Value |
|----------|----------|
| Repository | `**` |
| Tags Matching | `*.*.*` |
| Retain | All |

Examples:

```text
1.0.0
1.4.2
2.5.1
```

> Harbor uses glob-style matching rather than regular expressions. The pattern `*.*.*` is used to identify semantic version tags.

## Persistent Operational Tags

Retain the current operational tags.

| Tags Matching |
|---------------|
| `main` |
| `dev` |
| `latest` |

These tags always point to the newest published image.

## Short-Term Build History

Retain recently used SHA images.

| Setting | Value |
|----------|----------|
| Repository | `**` |
| Tags Matching | `sha-*` |
| Retain | Retain artifacts according to SHA build retention policy |

This provides rollback capability while automatically removing stale development builds.

Branch and pull request tags are optional moving references. If enabled, they typically do not require dedicated retention rules.

Once those tags move or disappear, the associated artifacts are managed automatically through the `sha-*` retention policy.

---

# Harbor Configuration Summary

| Tag Pattern | Retention Policy |
|-------------|------------------|
| `*.*.*` | Retain permanently |
| `main` | Retain permanently |
| `dev` | Retain permanently |
| `latest` | Retain permanently |
| `sha-*` | Retain according to SHA build retention policy |

---

# Image Lifecycle

```text
Build
  │
  ▼
sha-a1b2c3d
  │
  ▼
Build
  │
  ▼
sha-f8e19ab
  │
  ├── main
  ├── dev
  └── latest
  │
  ▼
Git Tag
  │
  ▼
v1.4.2
  │
  ▼
1.4.2
1.4
1
```

Optional branch and pull request tags may also be generated throughout the development lifecycle.

Over time:

- `main` moves forward
- `dev` moves forward
- `latest` moves forward
- Optional branch and PR tags move forward
- Old SHA images expire automatically
- Release versions remain permanently available

---

# Tag Usage

| Tag | Purpose | Mutable | Deploy |
|------|----------|----------|----------|
| `sha-*` | Immutable build artifact | No | ✅ Development |
| `main` | Current main build | Yes | ❌ |
| `dev` | Current development build | Yes | ❌ |
| `latest` | Convenience tag | Yes | Rarely |
| `<branch>` | Current branch build | Yes | ❌ |
| `pr-*` | Current pull request build | Yes | ❌ |
| `1.2.3` | Released version | No | ✅ Production |
| `1.2` | Release compatibility tag | Yes | ❌ |
| `1` | Major release compatibility tag | Yes | ❌ |

---

# Design Principles

- Every build receives a unique immutable SHA tag.
- Mutable tags provide easy access to the newest build.
- Branch and pull request tags are optional conveniences for development workflows.
- Releases are created from Git tags.
- Full semantic versions are the immutable production release identifiers.
- Short semantic version tags provide compatibility references only.
- Production deployments use immutable release tags.
- Development deployments use immutable SHA tags.
- Harbor automatically removes stale build artifacts.
- Released versions remain permanently available.
- Git remains the source of truth for software releases.