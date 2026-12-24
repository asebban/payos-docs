# PayOS build step by step and automated build

Created: 2026-06-08
Last updated: 2026-12-23
Version: v16 — supersedes v15: `merge` (section 6.2) now classifies its remote the same way `push-and-open-mr` does — by every one of `origin`'s push URLs, not just its fetch URL — so a repo mirrored to both GitHub and GitLab gets the remote approve/merge attempted on both; new `-Platform`/`--platform` restricts it to one, and `glab`/`gh` are now always called with an explicit `--repo <url>` (credentials stripped) rather than left to guess the project from local git remotes.
v15 — supersedes v14: `push-and-open-mr` now adds a short-lived extra git remote (pointing at a platform's own push URL) immediately before opening a request on a platform with no existing fetch-recognized remote, and removes it again afterward. Fixes `glab mr create`/`gh pr create` still refusing a request with "none of the git remotes configured for this repository point to a known GitLab host" even with `--repo` already passed (v14) and `glab auth login` already done, because both CLIs separately require some local remote's *fetch* URL (not just `--repo`) to be recognized as the target host before they'll proceed at all.
v14 — supersedes v13: `push-and-open-mr` now always calls `glab mr create`/`gh pr
create` with an explicit `--repo <url>` naming the exact push URL recognized for that platform
(credentials stripped), instead of letting the tool guess the repository from the local git
remotes. Fixes `glab` failing with "none of the git remotes configured for this repository point
to a known GitLab host" on a repo whose `origin` fetch URL is GitHub but which also pushes to
GitLab, even when correctly authenticated — `glab` only reads a remote's fetch URL to decide if it
knows the GitLab host, so it never considered the GitLab push URL at all. v13 — supersedes v12: `push-and-open-mr` gained `-Platform`/`--platform` (`github` or
`gitlab`), restricting merge/pull request creation to just that one platform on a repo recognized
as both — e.g. to run it as two separate passes, one per platform, each with its own
`-TargetBranch`. Never restricts the push itself. v12 — supersedes v11: `push-and-open-mr` now checks every one of a remote's push URLs,
not just its fetch URL, to tell GitLab from GitHub — a repo whose `origin` pushes to both a
GitHub mirror and a GitLab mirror (two push URLs on one remote) now gets both a pull request and
a merge request, instead of only whichever platform the fetch URL happened to point at. New
`-TargetBranch`/`--target-branch` overrides the default `dev`/`master` destination branch, for
every platform recognized on a repo. v11 — supersedes v10: `push-and-open-mr` now skips a branch with zero commits ahead
of the local release branch before pushing it (e.g. one `new-branch -All`/`--all` created on a
repository that had nothing to change), instead of pushing it and then having `gh`/`glab` fail
with "could not find any commits between ... and ...". That exact error, if it still occurs, is
now also recognized and treated as a skip rather than a hard error. v10 — supersedes v9: fixed a PowerShell-only bug in `push-and-open-mr` where
`gh pr create`/`glab mr create` ran with no working-directory context, so they could resolve
"which repository" from wherever the script's own process was running instead of the repository
actually being processed. v9 — supersedes v8: new script `pull`, fetching commits/tags/branch refs for every
repository and fast-forwarding every local branch with a same-named remote counterpart, not just
the checked-out one — see section 4.1c. v8 — supersedes v7: `push-and-open-mr` (section 6.1) no longer pushes
`dev`/`master`/`main` directly at all — they're protected on the remote in this workflow, and
including one in the same atomic push as a feature branch could get the whole push declined by
the remote's pre-receive hook, feature branch included; `new-branch` gained
`-All`/`--all` (also processes clean repositories, naming each from the diff between its last
two commits). v7 — supersedes v6: `update-payos-version`'s branch creation (section 4.5) now covers
every selected repository with any uncommitted change, not only the ones that run itself edited
— a repository already dirty before the run now also gets a branch, instead of being left
uncommitted on whatever branch it had checked out. v6 — every script's `-all` suffix is dropped (`only-build-all` →
`only-build`, `build-all` → `build`, `push-and-open-mr-all` → `push-and-open-mr`,
`tag-release-branch-all` → `tag-release-branch`, `tag-and-push-all` → `tag-and-push`,
`ai-commit-all` → `ai-commit`), and every script now takes a uniform `-Repo`/`--repo
NAME,...` option (comma-separated, default every repo), replacing whatever per-repo filter it
had before (`-Only`/`--only`, `-Repos`/`--repos`, or `merge`'s old single-name `-Repo`).
`update-payos-version` now pulls every selected repository from `-Remote`/`--remote` (default
`origin`) before reading or writing any POM, and stops the whole run immediately on a genuine
pull conflict — see section 4.1b. `merge` now also approves and merges the source branch's
GitLab merge request or GitHub pull request remotely (via `glab`/`gh`), independently of its
existing local `git merge` — see section 6.3; the script this replaced, `approve-and-merge-mr-all`,
never shipped as a separate script. v5 — `update-payos-version` now derives each repository's branch name
from that repository's own diff between HEAD and its current (uncommitted) working tree
(`git diff HEAD`) — the version bump this script just wrote, plus anything else already sitting
there uncommitted — instead of from that repository's latest commit subject, so the name reflects
the actual change rather than whatever the last commit happened to say. v4 — `update-payos-version`
now creates each repository's branch **after** writing the POM changes, not before, so the edits
land on whatever was checked out and the branch carries them along, rather than the branch being
created clean and edited afterward. v3 — `update-payos-version` no longer builds
(`--skip-build`/`--skip-tests` removed) and creates a branch per repository, named from that
repository's own latest commit via the `claude` CLI, falling back to a version-based name;
`tag-and-push-all` gains `--current-branch-only`; two new scripts, `push-and-open-mr-all` and
`tag-release-branch-all`, push branches and open merge/pull requests, then tag the release branch
once they're merged. v2 — one platform version for every PayOS artifact (first aligned version:
`2.11.0-RELEASE`); `update-payos-version` rewritten around two modes, `platform` and `client`;
`build-all` becomes its alias. v1 described per-artifact versions and the
`kernel`/`module`/`parent`/`new-module`/`release` modes, which no longer exist.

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
| `pull` | Fetches commits, tags and branch refs for every repository from its remote, then fast-forwards every local branch (not just the checked-out one) that has a same-named remote counterpart — never force, never loses local work. See section 4.1c. |
| `update-payos-version` | Pulls, then sets the platform version, or the version of a client-delivered artifact, in every POM concerned (section 4). Writes the edits, then creates a branch per affected repository; does not build — run `only-build` yourself afterward. |
| `only-build` | Builds every project of `payos.code-workspace` in dependency order, without touching any POM (`--skip-tests`, `--dry-run`, `--from ARTIFACT_ID`, `--repo NAME,...`). |
| `build` | Alias of `update-payos-version`: same modes (`platform`, `client`), same options, same output. Kept so that existing habits and pipelines keep working. Its v1 modes (`kernel`, `module`, `parent`, `new-module`, `release`) are refused. |
| `push-and-open-mr` | Pushes every non-trunk local branch of every repository to `origin`, then opens a merge request to `dev` (GitLab, via `glab`) or a pull request to `master` (GitHub, via `gh`) for each (section 6.1). |
| `merge` | Merges a branch into another locally (`git merge`), and — independently — approves and merges the same branch's GitLab merge request or GitHub pull request remotely, via `glab`/`gh` (section 6.2). |
| `tag-release-branch` | Tags `dev` (GitLab) or `master` (GitHub) with that branch's own `pom.xml` version, read straight from the remote (section 6.3). Run after `merge` (or a manually-approved request) has actually merged. |
| `tag-and-push`, `ai-commit`, `count-repo-stats`, `find-unbuilt-projects` | Repository housekeeping, unrelated to versions. |

Every script above, and every other script in `payos-parent/scripts`, takes `-Repo`/`--repo
NAME,...` (a comma-separated list of repo directory names) to limit its run; omit it to run
across every repo in the workspace.

The Bash script needs `perl`, which ships with Git for Windows and every Linux distribution.
`update-payos-version` can use the `claude` CLI (`npm install -g @anthropic-ai/claude-code`) for
branch names, treating it as optional: a version-based name is used instead when it isn't on
PATH. `push-and-open-mr` and `merge` need `glab` and/or `gh` to actually open, approve or merge a
merge/pull request — also optional, per repository: without the right one, that repository's
branches are still pushed (for `push-and-open-mr`) or its local merge still attempted (for
`merge`), just without the remote action.

## 4. `update-payos-version`

### 4.1 Synopsis

```text
update-payos-version.(ps1|sh) platform --version VERSION [--repo NAME,...] [--remote NAME] [--dry-run]
update-payos-version.(ps1|sh) client --artifact ARTIFACT_ID --version VERSION [--repo NAME,...] [--remote NAME] [--dry-run]
update-payos-version.(ps1|sh) --help
```

| Option | Mode | Meaning |
|---|---|---|
| `--version VERSION` | both, required | The new version, for example `2.12.0-RELEASE`. |
| `--artifact ID` | `client`, required | `payos-connector-api` or `connector-sdk`. Refused in `platform` mode. |
| `--repo NAME,...` | both | Comma-separated project directory names to limit the run to. Omit to run across every project in the workspace. In `platform` mode this also narrows which platform projects get the version bump — the rest are then left out of sync with `--version` until a later run (with `--repo` covering them, or without `--repo`) catches them up; the script prints a loud warning when this happens, since it breaks the "one platform version everywhere" invariant for as long as it's true. |
| `--remote NAME` | both | Remote to pull from before making any change. Default `origin` (section 4.1b). |
| `--dry-run` | both | Prints every change (file, element, old → new); writes nothing, creates no branch, and skips the pull in section 4.1b entirely. |

The script does not build: run `only-build` yourself once the POM edits look right.

The script can be run from anywhere: it finds the workspace from its own location (`payos-parent/scripts/../..`).

### 4.1b Pulling before any edit

Before reading or editing any POM — so the report in section 4.6 reflects fresh content, not a
stale local copy — every selected project that is a git repository is pulled from `--remote`
(default `origin`), on whatever branch it currently has checked out:

- No `--remote` configured there, a detached HEAD, or any other pull failure that isn't a genuine
  merge conflict is a warning; the run continues without it.
- A genuine merge conflict from the pull **stops the whole run immediately** — before any POM
  anywhere is read or edited, and before any other repository is even pulled. Resolve the
  conflict by hand in that repository (edit the conflicting files, `git add` them, then `git
  commit`, or `git merge --abort` to give up on the pull), then re-run the exact same command:
  there is no separate "resume" flag — repositories already pulled cleanly are simply no-ops the
  second time, the now-resolved repository pulls cleanly, and the run continues through the rest
  exactly as if nothing had stopped it.

Skipped entirely during `--dry-run`.

### 4.1c `pull` — the same idea, for every repository and every branch

`update-payos-version`'s own pull above only covers the platform/client project family (section
4.2), and only the branch currently checked out in each. `pull.ps1`/`pull.sh` is the standalone,
general-purpose version: for every repository in the workspace (or `-Repo`/`--repo`-selected
subset), it fetches commits, tags and branch refs from `-Remote`/`--remote` (default `origin`),
then fast-forwards **every** local branch that has a same-named remote counterpart — not just
the checked-out one — via `git merge --ff-only` for the current branch and a direct `git fetch
<remote> branch:branch` for every other one. A branch that has diverged (or whose working tree
would be overwritten) is skipped and reported, never forced — nothing is ever lost. The fetch
itself always runs for real, even without `-Execute`/`--execute`; only the branch-advancing step
is gated behind it. A remote branch with no local counterpart at all is reported, never created.
`-GitHubUsername`/`--github-username` (default `asebban`) pre-selects the cached GitHub identity
for the fetch itself, same as `push-and-open-mr` and `tag-and-push`, so Git Credential Manager
doesn't pop up an account-picker dialog per repository.

```powershell
.\scripts\pull.ps1 -Execute
```

```bash
./scripts/pull.sh --execute
```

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

Since the property lives in `payos-parent`, a client release changes the content of `payos-parent`: release it with the next platform version, normally by running `client` then `platform` (section 5.2).

### 4.5 Branch creation

Only when not `--dry-run`: the script writes the POM changes first, on whatever branch is
currently checked out, then — for every selected repository with **any** uncommitted change, not
only the ones this run itself edited — creates a new branch and checks it out, carrying those
uncommitted changes along with it. A repository this run never touched (for example, in `client`
mode, one that doesn't depend on the artifact and defines none of its version properties) still
gets a branch if it was already dirty from unrelated local work, so it isn't left stranded,
uncommitted, on a protected default branch:

1. The script reads that repository's own diff between HEAD and its current (now dirty) working
   tree (`git diff HEAD`) — the version bump this script just wrote, if any, plus anything else
   that was already sitting there uncommitted before this run — truncated at 20,000 characters, and asks
   the `claude` CLI for a short (2–5 word), lowercase, hyphen-separated slug summarizing it, e.g.
   a diff that adds retry-backoff logic produces a branch like `feat-retry-backoff-logic`. Each
   repository gets its own name this way, from its own diff — they are not forced to share one,
   and a misleading or generic last commit message (for example "wip") no longer affects the name.
2. If `claude` isn't on PATH, the repository's diff against HEAD is empty, or the call fails or
   returns nothing usable, that repository falls back to a version-based name instead:
   `feat-bump-version-<version>` in
   `platform` mode (for example `feat-bump-version-2-14-0-release`), or
   `feat-bump-<artifact>-version-<version>` in `client` mode (for example
   `feat-bump-connector-sdk-version-1-2-11-release`).
3. If the branch already exists in a repository (for example re-running after a partial failure,
   or a second `update-payos-version` call in the same release — section 5.2), it's checked out
   as-is rather than recreated, carrying the uncommitted edit over to it.

Editing before branching means the edit always lands correctly even if branch creation fails or
is skipped for a repository (it's just left on whatever was checked out, with the change
uncommitted) — but it also means switching to an *already-existing* branch, at that point, is a
plain `git checkout`, which can fail if that branch's own committed content actually conflicts
with the uncommitted edit (rare: it only happens if the branch's history diverged from the
current one since it was created). Once a repository's edits are committed, push and open a
merge/pull request with `push-and-open-mr` (section 6.1).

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
.\scripts\update-payos-version.ps1 platform --version 2.12.0-RELEASE             # pull + edit + branch
.\scripts\only-build.ps1                                                         # build
```

Bash:

```bash
cd payos-parent
./scripts/update-payos-version.sh platform --version 2.12.0-RELEASE --dry-run
./scripts/update-payos-version.sh platform --version 2.12.0-RELEASE
./scripts/only-build.sh
```

Then, outside the POMs:

1. Update what refers to JAR file names: bundle start scripts (`payos-runtime-<version>.jar`), connector JARs copied into bundle `connectors/` folders (for example `payos-hsm-payshield-<version>.jar` in `hsm-bundle`), deployment scripts.
2. Commit each repository (`ai-commit`, or by hand) on the branch that `update-payos-version` created.
3. Push the branches and open the merge/pull requests (`push-and-open-mr`, section 6.1).
4. Merge them, locally and remotely, with `merge` (section 6.2) — or approve and merge by hand.
5. Once merged into `dev`/`master`, tag that branch (`tag-release-branch`, section 6.3).

### 5.2 Client-delivered artifact release

```powershell
.\scripts\update-payos-version.ps1 client --artifact connector-sdk --version 1.2.11-RELEASE
.\scripts\update-payos-version.ps1 platform --version 2.12.0-RELEASE
.\scripts\only-build.ps1
```

The property that carries `connector-sdk`'s version lives in `payos-parent`, so both commands
touch it — each on its own repository-specific branch, named from its own diff as usual — and
the platform build (not run by either `update-payos-version` call) picks up the new
`connector-sdk` once both are applied.

### 5.3 New module

1. Create the module with `payos-parent` as `<parent>` (any version), the `payos-core-bom` import if it uses the kernel, and add its folder to `payos.code-workspace`.
2. If the runtime embeds it, add the dependency to `payos-runtime/pom.xml`.
3. Run `platform` with the next version: the module, its parent reference, its BOM import and the runtime dependency are all set to that version.

### 5.4 Build without changing versions

```powershell
.\scripts\only-build.ps1 --skip-tests
.\scripts\only-build.ps1 --skip-tests --from payos-kernel   # resume
```

## 6. Push, merge, and tagging the release branch

Three scripts, run after `update-payos-version` (or any other change), get the commits onto the platform's `dev`/`master` branches and tag them. All three exist in PowerShell and Bash with the same options and output, and all three default to a dry run (pass `--execute`/`-Execute` to act).

All three tell GitLab from GitHub the same way: a push URL containing `gitlab` is GitLab (release branch `dev` by default); one containing `github.com` is GitHub (release branch `master` by default); anything else is skipped for the remote action. `-TargetBranch`/`--target-branch` (`push-and-open-mr` only) overrides the default release branch for every platform a run attempts on a repo; `-Platform`/`--platform` (also `push-and-open-mr` only) restricts which platform(s) a
run attempts requests for.

### 6.1 `push-and-open-mr`

For every repository with a remote named `--remote`/`-Remote` (default `origin`):

1. Classifies the remote by every one of its **push** URLs, not just its fetch URL — a remote can
   have more than one push URL (`git remote set-url --add --push`), e.g. one `origin` pushing to
   both a GitHub mirror and a GitLab mirror from a single `git push`. A repo can be recognized as
   both platforms at once, in which case both a merge request and a pull request are attempted
   for it, independently — unless `-Platform`/`--platform` restricts the run to just one, letting
   such a repo be run as two separate passes (e.g. one per platform, each with its own
   `-TargetBranch`).
2. Of the local branches except `dev`, `master` and `main`, drops any with zero commits ahead of
   **every** recognized release branch that exists locally (e.g. one `new-branch -All`/`--all`
   created on a repository that had nothing to change) — there's nothing to push or review for it
   against any platform. A branch that's a no-op for one platform's release branch but genuinely
   ahead of another's is still pushed; only that one platform's request is skipped for it.
3. Pushes everything that's left to that remote in one call — `dev`/`master`/`main` are never
   pushed directly, since they're protected on the remote in this workflow and including one in
   the same atomic push as a feature branch can get the whole push declined by the remote's
   pre-receive hook, feature branch included.
4. For every pushed branch except a release branch itself, opens, for each platform recognized in step 1, a merge request to `dev` with the `glab` CLI (`glab mr create --repo URL --fill --yes`), or a pull request to `master` with the `gh` CLI (`gh pr create --repo URL --fill`) — title and description filled in by `glab`/`gh` from the branch's own commits, not drafted by the script. `--repo URL` is always that platform's own push URL (credentials stripped) — explicit, rather than leaving `glab`/`gh` to guess the project from local git remotes, which otherwise fails on a repo whose `origin` fetch URL doesn't match the platform being requested (`glab` reads only a remote's fetch URL to decide if it knows the GitLab host). `--repo` alone is not enough, though: both CLIs separately require some local remote's *fetch* URL to be recognized as the target host before they'll proceed at all — when a platform is only reachable through a secondary push URL, the script adds a short-lived remote of its own just to satisfy that check, fetches the target branch through it (so `--fill` can resolve it), then removes it again once that platform's requests are done. A request that already exists for that branch and target is left alone, never duplicated.

`glab` and `gh` are each optional, independently: a repository whose platform's CLI is missing still gets its branches pushed, just with a warning instead of a request. A self-hosted GitLab host still needs its own `glab auth login --hostname <that host>` — `--repo` only tells `glab` which project to target, not which host it's authenticated against, and not the local fetch-recognition check described above either (which the script's short-lived remote handles automatically).

```powershell
.\scripts\push-and-open-mr.ps1                 # review (dry run, the default)
.\scripts\push-and-open-mr.ps1 -Execute         # push + open requests
```

```bash
./scripts/push-and-open-mr.sh                 # review
./scripts/push-and-open-mr.sh --execute        # push + open requests
```

### 6.2 `merge`

For every selected repository, two independent actions are attempted per branch:

1. **Local** (`git merge`): resolves the source branch (`-Source`/`--source`, default each
   repository's own currently checked-out branch), skips with a warning on a detached HEAD, a
   merge already in progress, a missing branch, or a dirty working tree, then `git checkout
   -Dest` + `git merge -Source --no-edit`. A conflict is reported and left exactly where git
   leaves it — mid-merge — for manual resolution; the script moves on to the next repository
   either way.
2. **Remote**, independently of how the local action went: the platform(s) are detected from every one of `origin`'s push URLs, not just its fetch URL (same as `push-and-open-mr`), so a repo mirrored to both GitHub and GitLab gets the remote action attempted on both, independently, unless `-Platform`/`--platform` restricts the run to one. Unless `-SkipApprove`/`--skip-approve`, approves the source branch's open merge/pull request on each (`glab mr approve --repo URL` / `gh pr review --approve --repo URL`, `--repo URL` always that platform's own push URL, credentials stripped) — already approved, or forbidden because the project doesn't let the author approve their own request, is reported and doesn't stop the script, since the merge below can still succeed without it — then merges it (`glab mr merge --yes --repo URL` / `gh pr merge --merge --yes --repo URL`). No open request is a skip, not an error.

Without `-Execute`/`--execute`, this is a dry run: nothing is checked out, merged, approved, or
remotely merged, only printed. This is the one script in this section that actually changes
`dev`/`master`'s content — review its dry-run output closely before passing `-Execute`.

```powershell
.\scripts\merge.ps1 -Dest dev                   # review (dry run, the default)
.\scripts\merge.ps1 -Dest dev -Execute           # local merge + remote approve/merge
.\scripts\merge.ps1 -Dest master -Platform github -Execute  # a repo mirrored to both: two separate passes
.\scripts\merge.ps1 -Dest dev -Platform gitlab -Execute
```

```bash
./scripts/merge.sh --dest dev                 # review
./scripts/merge.sh --dest dev --execute        # local merge + remote approve/merge
./scripts/merge.sh --dest master --platform github --execute # a repo mirrored to both: two separate passes
./scripts/merge.sh --dest dev --platform gitlab --execute
```

Where a project genuinely requires a second human reviewer, no script substitutes for that: get a
human to approve it, then re-run with `-SkipApprove`/`--skip-approve` to just merge.

### 6.3 `tag-release-branch`

For every repository with a remote named `--remote`/`-Remote` (default `origin`):

1. Fetches the release branch (`dev` or `master`) from the remote — always, even during a dry
   run, since it's needed to read the version; this never touches the working tree or whatever
   is checked out locally.
2. Reads the project's own version from the `pom.xml` **as it exists at that branch's tip on the
   remote** (`git show`, no checkout).
3. Creates an annotated tag named after that version, pointing at the release branch's tip,
   unless a tag with that name already exists locally or on the remote (never moved or
   recreated), then pushes it.

Run it after `merge` (section 6.2), or a manually-approved request, has actually merged into
`dev`/`master`.

```powershell
.\scripts\tag-release-branch.ps1                # review (dry run, the default)
.\scripts\tag-release-branch.ps1 -Execute        # tag + push
```

```bash
./scripts/tag-release-branch.sh                 # review
./scripts/tag-release-branch.sh --execute        # tag + push
```

## 7. History

| Date | Change |
|---|---|
| 2026-12-23 | `merge` now classifies its remote by every push URL of `origin` (not just its fetch URL), so a repo mirrored to both GitHub and GitLab gets the remote approve/merge attempted on both; new `-Platform`/`--platform` restricts it to one, and `glab`/`gh` are now called with an explicit `--repo <url>` (section 6.2). |
| 2026-12-23 | `push-and-open-mr` now adds a short-lived extra git remote (pointing at a platform's own push URL) immediately before opening a request on a platform with no existing fetch-recognized remote, and removes it again afterward — fixes `glab`/`gh` still refusing a request even with `--repo` already passed, because both CLIs separately require a local remote's fetch URL (not just `--repo`) to recognize the target host (section 6.1). |
| 2026-12-23 | `push-and-open-mr` now calls `glab`/`gh` with an explicit `--repo <url>` for the platform being requested, instead of letting the tool guess from local git remotes — fixes `glab` failing with "none of the git remotes configured for this repository point to a known GitLab host" on a repo mirrored to both GitHub and GitLab (section 6.1). |
| 2026-12-23 | `push-and-open-mr` gained `-Platform`/`--platform` (`github` or `gitlab`), restricting merge/pull request creation to one platform on a repo recognized as both — e.g. to run it as two separate passes, one per platform (section 6.1). |
| 2026-12-23 | `push-and-open-mr` now checks every push URL of a remote (not just its fetch URL), so a repo mirrored to both GitHub and GitLab gets both a pull request and a merge request; new `-TargetBranch`/`--target-branch` overrides the default `dev`/`master` destination branch (section 6.1). |
| 2026-12-23 | `push-and-open-mr` now skips a branch with zero commits ahead of the local release branch before pushing it, instead of pushing it and then having `gh`/`glab` fail with "could not find any commits between ... and ..." — e.g. for a branch `new-branch -All` created on a repository that had nothing to change (section 6.1). |
| 2026-12-23 | Fixed a PowerShell-only bug in `push-and-open-mr` where `gh`/`glab` ran with no working-directory context, risking every request in a run silently targeting the same wrong repository (section 6.1). |
| 2026-12-23 | New script `pull`: fetches commits/tags/branch refs for every repository and fast-forwards every local branch with a same-named remote counterpart, not just the checked-out one (section 4.1c). `push-and-open-mr` no longer pushes `dev`/`master`/`main` directly (section 6.1). `new-branch` gained `-All`/`--all` to also process clean repositories. |
| 2026-12-23 | `update-payos-version`'s branch creation now covers every selected repository with any uncommitted change, not only the ones that run itself edited (section 4.5). |
| 2026-12-23 | Every script's `-all` suffix dropped (`only-build-all` → `only-build`, `build-all` → `build`, `push-and-open-mr-all` → `push-and-open-mr`, `tag-release-branch-all` → `tag-release-branch`, `tag-and-push-all` → `tag-and-push`, `ai-commit-all` → `ai-commit`), and every script given a uniform `-Repo`/`--repo NAME,...` option. `update-payos-version` now pulls every selected repository from `-Remote`/`--remote` before touching any POM, stopping the whole run on a genuine conflict (section 4.1b). `merge` now also approves and merges the branch's GitLab/GitHub request remotely, independently of its local `git merge` (section 6.2). |
| 2026-12-23 | `update-payos-version` now names each repository's branch from that repository's own diff between HEAD and its working tree (`git diff HEAD`), via the `claude` CLI, instead of from its latest commit subject (version-based fallback unchanged). |
| 2026-12-22 | `update-payos-version` drops `--skip-build`/`--skip-tests` and no longer builds; it now writes the POM edits first, then creates a branch per repository, named via the `claude` CLI from that repository's own latest commit (version-based fallback). `tag-and-push-all` gains `--current-branch-only`. New scripts `push-and-open-mr-all` (push + open merge/pull requests) and `tag-release-branch-all` (tag `dev`/`master` with that branch's own `pom.xml` version). |
| 2026-12-14 | First aligned platform version `2.11.0-RELEASE` (37 POMs). Before it: parent `2.1.8`, kernel and runtime `2.10.0`, foundation and BOM `2.8.0`, modules between `1.0.0` and `2.3.9`. `payos.notification.connector.version` (was `1.2.9`, one behind the module's `1.2.10`) is aligned too. Client-delivered artifacts stay at `payos-connector-api` `1.1.3-RELEASE` and `connector-sdk` `1.2.10-RELEASE`, parent `2.1.8-RELEASE`. |
