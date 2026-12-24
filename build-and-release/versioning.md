# Versioning & release

Created: 2026-06-05
Last updated: 2026-12-23
Version: v8 — supersedes v7: `push-and-open-mr` no longer pushes `dev`/`master`/`main` directly
at all — they're protected on the remote, and including one in the same atomic push as a feature
branch could get the whole push declined by the remote's pre-receive hook, feature branch
included — see [automated-build.md](automated-build.md) section 6.1. v7 — supersedes v6:
`update-payos-version`'s branch creation now covers every selected
repository with any uncommitted change, not only the ones that run itself edited — see
[automated-build.md](automated-build.md) section 4.5. v6 — every script's `-all` suffix is dropped (`push-and-open-mr-all` →
`push-and-open-mr`, `tag-release-branch-all` → `tag-release-branch`, `only-build-all` →
`only-build`, and others unrelated to this release flow); every script now takes a uniform
`-Repo`/`--repo NAME,...` option. `update-payos-version` pulls every selected repository from
`-Remote`/`--remote` before touching any POM, stopping the whole run on a genuine conflict.
`merge` now also approves and merges the branch's GitLab/GitHub request remotely, in addition to
its local `git merge` — see [automated-build.md](automated-build.md) section 6.2. v5 —
`update-payos-version` now derives each repository's branch name
from its diff against HEAD (`git diff HEAD`) — the version bump just written, plus anything
else already uncommitted — rather than from its latest commit subject. v4 —
`update-payos-version` creates each repository's branch **after** writing the POM changes, not
before (so the edits land first, then the branch carries them along). v3 — `update-payos-version`
no longer builds and creates a branch per repository (`--skip-build`/`--skip-tests` removed); the
release flow adds `push-and-open-mr-all` (push + open a merge/pull request per branch) and
`tag-release-branch-all` (tag `dev`/`master` with that branch's `pom.xml` version) after it. v2 —
one platform version (`2.11.0-RELEASE`) replaces the per-module versions listed in v1.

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
| `platform --version VERSION` | Every platform release: sets the version in all platform POMs (own versions, parent references, dependency pins, version properties). |
| `client --artifact ID --version VERSION` | A new version of `payos-connector-api` or `connector-sdk`; follow it with a platform release. |

It first pulls every selected repository from `--remote` (default `origin`), stopping the whole
run immediately on a genuine conflict, then writes the POM changes, then creates a branch in
every selected repository left with any uncommitted change — not only the ones it edited itself
— carrying those changes along — named from that repository's own diff
between HEAD and its working tree (`git diff HEAD`) via the `claude` CLI, falling back to a
version-based name. It does not build; run `only-build` yourself.
Options: `--repo NAME,...`, `--remote NAME`, `--dry-run`. Full description and procedures: [automated-build.md](automated-build.md).

## Release flow (typical)

1. `update-payos-version platform --version NEW --dry-run`, review the changes.
2. `update-payos-version platform --version NEW` (pulls, updates the POMs, then creates a branch per repository).
3. `only-build` (builds every project, `payos-runtime` last).
4. Update the JAR file names used outside the POMs (bundle start scripts, connector JARs copied into bundles).
5. Commit each repository, on the branch that `update-payos-version` created.
6. `push-and-open-mr` — push every non-trunk branch and open a merge request to `dev` (GitLab) or a pull request to `master` (GitHub) for each.
7. `merge` — merge each branch locally and, independently, approve + merge its remote request.
8. Once merged, `tag-release-branch` — tag `dev`/`master` with that branch's own `pom.xml` version.

## Next

- [automated-build.md](automated-build.md)
- [module-map.md](module-map.md)
- [build-conventions.md](build-conventions.md)
