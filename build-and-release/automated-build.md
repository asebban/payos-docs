# PayOS build step by step and automated build

Created: 2026-06-08
Last updated: 2026-12-14
Version: v2 — one platform version for every PayOS artifact (first aligned version: `2.11.0-RELEASE`); `update-payos-version` rewritten around two modes, `platform` and `client`; `build-all` becomes its alias. v1 described per-artifact versions and the `kernel`/`module`/`parent`/`new-module`/`release` modes, which no longer exist.

This page is the platform-maintainer copy of the runbook in `payos-parent/README.md`: the versioning scheme, the `update-payos-version` script and its options, and the build and release procedures. Paths are relative to the PayOS workspace root.

## 1. Versioning scheme

PayOS has a single **platform version**. Every Maven project whose parent is `payos-parent`, and `payos-parent` itself, carries that version: kernel, core BOM, foundation, runtime, servers, services, connectors, tools. A release of PayOS is one number, for example `2.11.0-RELEASE`.

Two artifacts are delivered to clients and keep their own version line, so that a platform release does not force a new version of the JARs clients build against:

| Client-delivered artifact | Folder | Version carried in `payos-parent` by |
|---|---|---|
| `payos-connector-api` | `payos-connector-api` | `payos.connector.api.version` |
| `connector-sdk` | `payos-connector-sdk` | `payos.connector.sdk.version` |

Their POMs are never touched by a platform release: they keep their version **and** their `<parent>` reference (for example `payos-parent` `2.1.8-RELEASE`), which stays available in the Maven repository. Changing only their parent reference would rebuild a different JAR under a version that has already been released.

Version format: `MAJOR.MINOR.PATCH` with an optional qualifier, for example `2.11.0-RELEASE`.

| Change | What to run |
|---|---|
| Any platform release (code change in one or more modules, kernel, parent policy, new module) | `platform --version NEW` |
| A new version of `payos-connector-api` or `connector-sdk` | `client --artifact ID --version NEW`, then a platform release (the `payos-parent` property changed) |

## 2. Artifact responsibilities

| Artifact | Responsibility |
|---|---|
| `payos-parent` | Shared Java/Maven conventions, plugin versions, third-party dependency versions, and the version properties of `payos-foundation`, `payos-notification-connector` and the two client-delivered artifacts. |
| `payos-core-bom` (`payos-bom`) | Owns `payos-kernel.version` and the kernel dependency policy. |
| `payos-kernel` (`payos`) | Core runtime API/behaviour contract consumed by internal modules. |
| Internal modules | Servers, services, adapters, connectors, tools (`payos-server-http`, `database-service`, `payos-hsm-payshield`, ...). |
| `payos-runtime` | Distribution assembler; pins the version of every embedded module. |
| `payos-connector-api`, `connector-sdk` | Client-delivered contracts, own version line (see 1). |

## 3. Scripts

Scripts are in `payos-parent/scripts`; each exists in PowerShell (`.ps1`) and Bash (`.sh`) with the same options and the same output.

| Script | Purpose |
|---|---|
| `update-payos-version` | Sets the platform version, or the version of a client-delivered artifact, in every POM concerned, then builds (section 4). |
| `only-build-all` | Builds every project of `payos.code-workspace` in dependency order, without touching any POM (`--skip-tests`, `--dry-run`, `--from ARTIFACT_ID`). |
| `build-all` | Alias of `update-payos-version`: same modes (`platform`, `client`), same options, same output. Kept so that existing habits and pipelines keep working. Its v1 modes (`kernel`, `module`, `parent`, `new-module`, `release`) are refused. |
| `tag-and-push-all`, `ai-commit-all`, `count-repo-stats`, `find-unbuilt-projects` | Repository housekeeping, unrelated to versions. |

The Bash script needs `perl`, which ships with Git for Windows and every Linux distribution.

## 4. `update-payos-version`

### 4.1 Synopsis

```text
update-payos-version.(ps1|sh) platform --version VERSION [--dry-run] [--skip-build] [--skip-tests]
update-payos-version.(ps1|sh) client --artifact ARTIFACT_ID --version VERSION [--dry-run] [--skip-build] [--skip-tests]
update-payos-version.(ps1|sh) --help
```

| Option | Mode | Meaning |
|---|---|---|
| `--version VERSION` | both, required | The new version, for example `2.12.0-RELEASE`. |
| `--artifact ID` | `client`, required | `payos-connector-api` or `connector-sdk`. Refused in `platform` mode. |
| `--dry-run` | both | Prints every change (file, element, old → new), writes nothing, builds nothing. |
| `--skip-build` | both | Updates the POMs only. |
| `--skip-tests` | both | Passes `-DskipTests` to Maven. |

The script can be run from anywhere: it finds the workspace from its own location (`payos-parent/scripts/../..`).

### 4.2 Which projects it sees

1. Every folder of `payos.code-workspace` that holds a `pom.xml`.
2. Every other folder of the workspace root whose `pom.xml` has `payos-parent` as parent (today `payos-notification-api` and `payos-secret-api`, which are not in the VS Code workspace).

Of these, the **platform projects** are `payos-parent` and every project whose parent is `payos-parent`, minus the client-delivered artifacts. Projects with another parent or none (`pdoc`, `demo`, `tcp`, `qwen-test`) are ignored. A new module is picked up as soon as its `pom.xml` declares `payos-parent` as parent.

### 4.3 `platform` mode

In the POM of every platform project, and only there, the script sets `VERSION` on:

1. the project's own `<version>`;
2. its `<parent>` reference, when the parent is `payos-parent`;
3. every `<dependency>` on a platform project written with a literal version, wherever it is: `<dependencies>`, `<dependencyManagement>`, BOM imports (`payos-core-bom`), plugin dependencies. This covers, for example, all the embedded module versions of `payos-runtime`;
4. every property used as the version of a platform project, where a platform POM defines it: `payos.foundation.version` and `payos.notification.connector.version` in `payos-parent`, `payos-kernel.version` in `payos-bom`. A dependency written `${...}` keeps its placeholder; only the property changes.

Dependencies on the client-delivered artifacts (for example `connector-sdk` in `payos-runtime`, `payos-connector-api` in `payos-job-scheduler`) are not changed.

### 4.4 `client` mode

For the artifact given by `--artifact`, in every POM of the workspace (platform and client), the script sets `VERSION` on the artifact's own `<version>`, on every literal dependency on it, and on the property that carries its version (`payos.connector.api.version` or `payos.connector.sdk.version` in `payos-parent`). Parent references are not changed.

Since the property lives in `payos-parent`, a client release changes the content of `payos-parent`: release it with the next platform version, normally by running `client` with `--skip-build`, then `platform`.

### 4.5 Build

Without `--dry-run` or `--skip-build`, after the POM edits the script:

1. runs `only-build-all` (with `--skip-tests` if given): every project of `payos.code-workspace`, in the dependency order read from the POMs, `mvn clean install`, and `payos-runtime` last with `mvn clean package`. A failure on a locked file is retried 3 times; any other failure stops the build and prints the `--from` to resume with;
2. installs, with `mvn clean install`, the platform projects that are not in `payos.code-workspace`.

To resume after a failure, fix it, then run `only-build-all --from ARTIFACT_ID` (the POMs are already updated; do not run `update-payos-version` again).

### 4.6 Output and checks

The script prints each changed POM with one line per change, for example:

```text
payos-runtime/pom.xml
  parent payos-parent                           2.1.8-RELEASE -> 2.11.0-RELEASE
  project version                               2.10.0-RELEASE -> 2.11.0-RELEASE
  dependency payos-server-http                  2.0.10-RELEASE -> 2.11.0-RELEASE
```

It warns, without stopping, when:

- a project version would go backwards (for example `2.8.0-RELEASE -> 2.1.0-RELEASE`);
- a project has no own `<version>`, or a version written as a property;
- a property used as a target version is defined in no edited POM.

Running it twice with the same version changes nothing (`Nothing to change: already at VERSION.`). XML comments are ignored, and only the version text is replaced: formatting and line endings are kept.

## 5. Procedures

### 5.1 Platform release

PowerShell:

```powershell
cd C:\Projets\DTS\MedTech@Work\Innovation\PayOS\payos-parent
.\scripts\update-payos-version.ps1 platform --version 2.12.0-RELEASE --dry-run   # review
.\scripts\update-payos-version.ps1 platform --version 2.12.0-RELEASE             # apply and build
```

Bash:

```bash
cd payos-parent
./scripts/update-payos-version.sh platform --version 2.12.0-RELEASE --dry-run
./scripts/update-payos-version.sh platform --version 2.12.0-RELEASE
```

Then, outside the POMs:

1. Update what refers to JAR file names: bundle start scripts (`payos-runtime-<version>.jar`), connector JARs copied into bundle `connectors/` folders (for example `payos-hsm-payshield-<version>.jar` in `hsm-bundle`), deployment scripts.
2. Commit each repository, then tag them (`tag-and-push-all`).

### 5.2 Client-delivered artifact release

```powershell
.\scripts\update-payos-version.ps1 client --artifact connector-sdk --version 1.2.11-RELEASE --skip-build
.\scripts\update-payos-version.ps1 platform --version 2.12.0-RELEASE
```

The `platform` run builds everything, `connector-sdk` included, and the runtime embeds the new `connector-sdk`.

### 5.3 New module

1. Create the module with `payos-parent` as `<parent>` (any version), the `payos-core-bom` import if it uses the kernel, and add its folder to `payos.code-workspace`.
2. If the runtime embeds it, add the dependency to `payos-runtime/pom.xml`.
3. Run `platform` with the next version: the module, its parent reference, its BOM import and the runtime dependency are all set to that version.

### 5.4 Build without changing versions

```powershell
.\scripts\only-build-all.ps1 --skip-tests
.\scripts\only-build-all.ps1 --skip-tests --from payos-kernel   # resume
```

## 6. History

| Date | Change |
|---|---|
| 2026-12-14 | First aligned platform version `2.11.0-RELEASE` (37 POMs). Before it: parent `2.1.8`, kernel and runtime `2.10.0`, foundation and BOM `2.8.0`, modules between `1.0.0` and `2.3.9`. `payos.notification.connector.version` (was `1.2.9`, one behind the module's `1.2.10`) is aligned too. Client-delivered artifacts stay at `payos-connector-api` `1.1.3-RELEASE` and `connector-sdk` `1.2.10-RELEASE`, parent `2.1.8-RELEASE`. |
