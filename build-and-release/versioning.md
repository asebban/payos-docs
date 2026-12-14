# Versioning & release

Created: 2026-06-05
Last updated: 2026-12-14
Version: v2 — one platform version (`2.11.0-RELEASE`) replaces the per-module versions listed in v1.

## The scheme

PayOS has a single **platform version**: `payos-parent`, `payos-core-bom` (`payos-bom`), `payos-kernel`, `payos-foundation`, `payos-runtime` and every module whose parent is `payos-parent` carry the same version. The current platform version is `2.11.0-RELEASE` (aligned on 2026-12-14).

Two client-delivered artifacts keep their own version line and are not touched by a platform release:

| Artifact | Version | Carried in `payos-parent` by |
| --- | --- | --- |
| `payos-connector-api` | `1.1.3-RELEASE` | `payos.connector.api.version` |
| `connector-sdk` | `1.2.10-RELEASE` | `payos.connector.sdk.version` |

Consumers still import the BOM (`payos-core-bom`, scope `import`), whose `payos-kernel.version` follows the platform version.

## Where versions live

| Concern | Owner |
| --- | --- |
| Java version, plugin and third-party dependency versions | `payos-parent` |
| `payos-foundation`, `payos-notification-connector` and client-artifact versions | properties of `payos-parent` |
| Kernel version for consumers | `payos-kernel.version` in `payos-bom` |
| Embedded module versions | `payos-runtime/pom.xml` |

All of them are set by one command.

## Release helper script

`payos-parent/scripts/update-payos-version.{ps1,sh}`:

| Mode | Use |
| --- | --- |
| `platform --version VERSION` | Every platform release: sets the version in all platform POMs (own versions, parent references, dependency pins, version properties), then builds everything in dependency order. |
| `client --artifact ID --version VERSION` | A new version of `payos-connector-api` or `connector-sdk`; follow it with a platform release. |

Options: `--dry-run`, `--skip-build`, `--skip-tests`. Full description and procedures: [automated-build.md](automated-build.md).

## Release flow (typical)

1. `update-payos-version platform --version NEW --dry-run`, review the changes.
2. `update-payos-version platform --version NEW` (updates the POMs, builds every project, `payos-runtime` last).
3. Update the JAR file names used outside the POMs (bundle start scripts, connector JARs copied into bundles).
4. Commit and tag every repository (`tag-and-push-all`).

## Next

- [automated-build.md](automated-build.md)
- [module-map.md](module-map.md)
- [build-conventions.md](build-conventions.md)
