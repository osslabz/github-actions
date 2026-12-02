# github-actions

[![License](https://img.shields.io/github/license/osslabz/github-actions)](LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/osslabz/github-actions/test.yml?branch=main&label=build&logo=git)](https://github.com/osslabz/github-actions/actions/workflows/test.yml)

Shared CI for Maven projects across the owner's organisations: composite actions and reusable
workflows. Public because a private repository's actions and workflows cannot be used from
another organisation, nor from a public repository at all.

| | Kind | Used by |
| --- | --- | --- |
| [build.yml](#build) | reusable workflow | the project's `build-on-push.yml` |
| [snapshot-version](#snapshot-version) | composite action | `build.yml`, or a project's own build |
| [commit-subject-check](#commit-subject-check) | composite action | `build.yml`, or a project's own build |
| [package-prune](#package-prune) | composite action | `build.yml`, or a one-off cleanup from a checkout |
| [release.yml](#release) | reusable workflow | the project's `release.yml` |
| [dependabot-merge-on-build.yml](#dependabot-merge-on-build) | reusable workflow | the project's `dependabot-auto-merge.yml` |
| [dependabot-auto-merge.yml](#dependabot-auto-merge) | reusable workflow | the project's `dependabot-auto-merge.yml`, before v1.7.0 |

Callers use `@v1`, a tag that moves with the latest `v1.x` (see [Releasing](#releasing)).

## The project side

A project integrates on `dev`, its default branch, and releases from there; `main` only ever
fast-forwards to the latest release tag. It keeps four files:

- `.github/workflows/build-on-push.yml`, `.github/workflows/release.yml` and
  `.github/workflows/dependabot-auto-merge.yml`, a few lines each, calling the reusable
  workflows. build-on-push runs on `push` to every branch but `main` and on
  `workflow_dispatch`: the shared workflows find it by this file name, and the merge workflow
  by its `name:` `build-on-push`. A project whose build `build.yml` does not cover keeps a
  build-on-push of its own under that name and uses the composite actions directly.
- `.github/dependabot.yml`.

The pom carries maven-release-plugin with
[conventional-commits-version-policy](https://github.com/nielsbasjes/conventional-commits-maven-release),
`tagNameFormat` `@{project.version}`, and release commits with conventional subjects like
every other commit:

```xml
<!-- xml:space="preserve" keeps the trailing space Plexus would otherwise trim;
     ScmTagPhase concatenates this prefix straight into the tag message. -->
<scmCommentPrefix xml:space="preserve">chore(release): </scmCommentPrefix>
<scmReleaseCommitComment>@{prefix} set version to @{releaseLabel}</scmReleaseCommitComment>
<scmDevelopmentCommitComment>@{prefix} prepare next development iteration</scmDevelopmentCommitComment>
```

Third-party and GitHub-owned actions are pinned by commit SHA with the version as a comment,
here and in the projects, because a tag can be moved to other code. Dependabot keeps the pins
current in one grouped pull request a week, and offers a version only a week after its
release. Projects use this repository's own actions and workflows at `@v1`: same owner, and a
SHA would turn every change here into a pull request everywhere. `build.yml` names its three
actions by commit instead (see [Releasing](#releasing)).

### Quality gates

`build.yml` runs `verify`, or `deploy` where it publishes, and `release:prepare` runs
`clean verify` before it tags. A gate bound to `verify` holds back every merge, every snapshot
and every release. Bind these in the pom:

| Gate | Plugin | Goal | Phase |
| --- | --- | --- | --- |
| Formatting | `spotless-maven-plugin` | `check` | `verify` |
| Bug patterns | `spotbugs-maven-plugin` | `check` | `verify` |
| Complexity metrics | `maven-checkstyle-plugin` | `check` | `verify` |
| Code smells | `maven-pmd-plugin` | `check` | `verify` |
| Coverage floor | `jacoco-maven-plugin` | `prepare-agent`, `check` | `verify` for `check` |
| Dependency upper bounds | `maven-enforcer-plugin` | `enforce` with `requireUpperBoundDeps` | `validate` |

Pin every plugin and tool version in the pom. Keep each tool's config under `config/` and
reach it through `${maven.multiModuleProjectDirectory}`, so a module's build finds it too.
Checkstyle checks metrics only, as formatting belongs to Spotless. The coverage floors are
properties, so raising one is a one-line commit.

Spotless only checks on CI. A profile active while `env.CI` is unset runs `spotless:apply` at
`process-sources`, so a local build fixes the formatting before `verify` checks it. peekaboot's
[BUILD.md](https://github.com/peekaboot-org/peekaboot/blob/dev/BUILD.md#quality-gates) has
the full setup and the reasoning behind each exclusion.

## snapshot-version

Gives a branch's build a Maven version of its own, so every branch can publish a snapshot
without standing on another branch's coordinate. The integration branch keeps the plain
version out of the pom; every other branch folds its name in.

```
dev                          0.3.1-SNAPSHOT
feat/async-instrumentation   0.3.1-feat-async-instrumentation-SNAPSHOT
```

```yaml
- uses: osslabz/github-actions/snapshot-version@v1
  with:
    default-branch: dev
```

Run it after the step that sets the JDK up and before `deploy`. `actions/setup-java` keys its
Maven cache on the poms' contents, so rewriting them earlier misses that cache on every branch
but the default one. The action leaves the poms rewritten in the workspace; nothing commits them.
On the default branch it rewrites nothing, since the version stays what the pom says, and
Maven does not start.

The version is also an output:

```yaml
- uses: osslabz/github-actions/snapshot-version@v1
  id: snapshot
- run: echo "${{ steps.snapshot.outputs.version }}"
```

| Input | Default | |
| --- | --- | --- |
| `default-branch` | `dev` | The branch that keeps the plain version. |
| `pom` | `pom.xml` | The reactor's root pom, read for the version and rewritten with the new one. |
| `branch` | `github.ref_name` | The branch to derive from. |

It publishes nothing and knows no registry: the `deploy` step stays in the calling workflow,
because where to publish is the caller's choice.

### Installing a branch's snapshot locally

`snapshot-version/install-local.sh` applies the same rule to `mvn install`, so a branch build
cannot shadow the integration branch's coordinate in `~/.m2`.

```
cd ../codelabz-user-management
../osslabz/github-actions/snapshot-version/install-local.sh
```

On the integration branch that is a plain `mvn install`. On any other branch it rewrites the
poms, installs, and puts them back — unlike CI, this runs in a tree someone is working in, so
the revert is in a trap and survives a failed install or a interrupted run.

Without it, `mvn install` on a feature branch writes that build over `~/.m2`'s copy of the
integration branch's snapshot, and every project depending on it compiles against the feature
branch without saying so. `~/.m2` is per machine, so two machines sharing a checkout build
different code from the same commit with no diff to explain it. That cost hodlfolio-v2 a
morning in September 2026.

A consuming project points at a branch build by naming the version in a property:

```xml
<codelabz-user-management.version>0.1.0-SNAPSHOT</codelabz-user-management.version>
```

```
mvn -Dcodelabz-user-management.version="$(../osslabz/github-actions/snapshot-version/install-local.sh --print --directory ../codelabz-user-management)" test
```

| Option | Default | |
| --- | --- | --- |
| `--print` | | Print the version and stop. |
| `--dry-run` | | Print the Maven commands and stop. |
| `--directory` | `.` | The project to install. |
| `--default-branch` | `dev` | The branch that keeps the plain version. |
| `--pom` | `pom.xml` | The reactor's root pom. |

Anything after `--` is passed to the `install` invocation.

`versions-maven-plugin` is named in full, so no consuming repository has to pin it. The rewrite
passes `-DupdateBuildOutputTimestampPolicy=never`, without which the plugin replaces
`project.build.outputTimestamp` with the run's own clock and a reproducible build stops being
reproducible.

## commit-subject-check

Fails the build when a pushed commit subject is not a
[conventional commit](https://www.conventionalcommits.org/). The release reads its version from
these subjects, and a subject the version policy cannot parse counts as a patch, whatever it
changed. Put it first after the checkout, which needs the full history:

```yaml
- uses: actions/checkout@<sha> # v7.0.1
  with:
    fetch-depth: 0
- uses: osslabz/github-actions/commit-subject-check@v1
  with:
    default-branch: dev
```

A subject passes as `type(scope)!: description`, scope and `!` optional, with the type one of
`feat fix perf refactor docs test build ci chore style revert`. A scope, when given, is letters,
digits, `_` and `-` only: what `conventional-commits-version-policy` 1.0.9 parses by default. A
slash, a dot or a comma-separated list would pass a laxer check but not that policy, which would
then derive a patch from the subject regardless of what it changed. Merge commits are skipped,
and so are `[release] …` subjects, which the release plugin wrote before release commits became
conventional and which still follow the last tag in older repositories. `git revert` writes
`Revert "feat: …"`, which fails; reword it to `revert: …`.

Only what the push brought is checked, never older history:

| Push | Range checked |
| --- | --- |
| to an existing branch | `before..after` of the push |
| creating a branch | from where it left `origin/<default-branch>` |
| force-push, or `before` not an ancestor of `after` | nothing: the range is meaningless, so the step logs why and passes |
| `workflow_dispatch` and other events | nothing |

A rewrite (`git filter-repo`, a force-pushed rebase) leaves `before` unresolvable, or resolvable
but no longer an ancestor of `after`; either way there is no meaningful range, and widening it
to the default branch would walk into history the gate was never meant to audit. A force-push
is already a deliberate, logged admin act, so the step skips instead, logging why.

A shallow checkout fails the step: its range would end at the clone's depth and pass whatever
lies beyond. Dependabot's commits pass when `dependabot.yml` sets
`commit-message: {prefix: chore, include: scope}` for every ecosystem, which gives
`chore(deps): …` and `chore(deps-dev): …` whatever the repository's history looks like.

A push that queues behind a running build on `dev` can be replaced by a later push before it
starts. The replaced push's own commits are then never checked.

| Input | Default | |
| --- | --- | --- |
| `default-branch` | `dev` | The branch a new branch is compared against. |
| `before` | `github.event.before` | The branch's commit before the push. |
| `after` | `github.event.after` | The branch's commit after the push. |
| `forced` | `github.event.forced` | Whether the push was a force-push. |

## package-prune

Deletes the package versions a repository published to GitHub Packages once no build will ask
for them again. GitHub bills their storage, and a Maven snapshot version keeps every timestamped
build pushed to it.

| Version | Deleted when |
| --- | --- |
| `1.3.0-feat-x-SNAPSHOT` | no live branch slugs to `feat-x` the way [snapshot-version](#snapshot-version) slugs a branch name |
| `1.2.0-SNAPSHOT` | the package holds a release at or after `1.2.0` (`sort -V`) and it is not `current-version` |
| `1.2.0`, `current-version`, any other shape | never |
| a tagged image version | every tag is stale by the rows above, the image's own release tags being its releases; a plain snapshot tag before `current-version` (`sort -V`) is stale too |
| an image version without a tag | it was created over 7 days ago, no kept multi-arch index lists it, and a newer such version exists |
| an image version a kept index lists | never |

A slug cannot be turned back into a branch name: `feat/x` and `feat-x` share one, so a live
branch keeps every version its slug matches. When every version of a Maven package is stale the
package itself goes, since GitHub refuses to delete a package's last version; a version
published in between goes with it, restorable for 30 days.

No build pulls an old dev image, so an image's plain snapshot tags need no release to go. When
every tagged version of an image is stale, the newest stays: GitHub refuses to delete an image's
last tagged version, and an image without tags is never pruned again. The images a kept
multi-arch index lists come from the registry's manifest of each kept tagged version, read with
a pull token from the same classic token. The newest untagged version that would otherwise go
stays, so the image a build moved a tag away from can still be rolled back to. An image package
without any tag is left alone.

Nothing is deleted when the branch list lacks the default branch, or when more versions are
stale than the cap of 50. Only this repository's packages are touched. Every decision
is logged, the token's scopes too, and the delete list goes to the step summary.

```yaml
- uses: osslabz/github-actions/package-prune@v1
  with:
    current-version: ${{ steps.snapshot.outputs.version }}
    mode: delete
    token: ${{ secrets.PAT_ORG_ACCESS }}
```

The token must be a classic one with `read:packages` and `repo`, plus `delete:packages` for
`delete`. GitHub lists no Maven packages to any other token, a workflow's `GITHUB_TOKEN`
included: with one, a dry run warns and checks nothing, and `delete` fails the step.

`delete` fails before its first delete when something is stale and the token lacks
`delete:packages`; a run with nothing stale passes without it. A refused delete fails the step
with an error naming the scope.

For a one-off cleanup, the script runs from a checkout with the token in `GH_TOKEN`;
`--max-deletions <n>` raises the cap for that run:

```
GH_TOKEN=<classic token> package-prune/prune.sh --owner osslabz --repository <repo> \
    --default-branch dev --current-version <x.y.z-SNAPSHOT> --mode dry-run
```

| Input | Default | |
| --- | --- | --- |
| `current-version` | required | The version the default branch builds now, `x.y.z-SNAPSHOT`. Always kept. |
| `default-branch` | `dev` | The branch that publishes the plain snapshot. A branch list without it deletes nothing. |
| `mode` | `dry-run` | `dry-run` logs what would go; `delete` deletes it. |
| `token` | `github.token` | Reads packages and branches, and deletes in `delete` mode. A classic token, see above. |
| `owner` | `github.repository_owner` | The organisation or user that owns the packages. |
| `repository` | `github.event.repository.name` | The repository whose packages are pruned. |

## build

Builds a project on every push but to `main`: checks the pushed commit subjects, gives the
branch its snapshot version, runs Maven, and publishes the snapshot, and an application's
image, where the caller's policy says so. The caller, for a library on Central that publishes
from `dev` only:

```yaml
name: build-on-push

on:
  push:
    branches-ignore:
      - main
  # Pushes made with GITHUB_TOKEN start no run, so the release and the Dependabot merge
  # dispatch this workflow on dev to build and publish what they pushed.
  workflow_dispatch:

concurrency:
  group: build-on-push-${{ github.ref }}
  cancel-in-progress: ${{ github.ref_name != 'dev' }}

jobs:
  build-on-push:
    permissions:
      contents: read
    uses: osslabz/github-actions/.github/workflows/build.yml@v1
    with:
      publish-target: central
      publish-branches: dev
      maven-profiles: osslabz-publish
    secrets:
      central-username: ${{ secrets.OSSRH_USERNAME }}
      central-token: ${{ secrets.OSSRH_TOKEN }}
```

A library on GitHub Packages that publishes every branch, needs native libraries from the
runner and skips its tests:

```yaml
  build-on-push:
    permissions:
      contents: read
    uses: osslabz/github-actions/.github/workflows/build.yml@v1
    with:
      publish-target: github-packages
      publish-branches: all
      maven-arguments: -DskipTests
      system-packages: tesseract-ocr libtesseract-dev
    secrets:
      packages-token: ${{ secrets.PAT_ORG_ACCESS }}
```

A Spring Boot application whose image the same Maven run builds:

```yaml
  build-on-push:
    permissions:
      contents: read
      packages: write
    uses: osslabz/github-actions/.github/workflows/build.yml@v1
    with:
      publish-target: github-packages
      publish-branches: all
      maven-profiles: coverage
      image-build: spring-boot-goal
      image-names: my-app
    secrets:
      packages-token: ${{ secrets.PAT_ORG_ACCESS }}
```

Triggers and concurrency stay in the caller. A newer push cancels a running branch build; a
run on `dev` is never cancelled, so two deploys of one snapshot coordinate never overlap.

| Input | Default | |
| --- | --- | --- |
| `publish-target` | required | `central`: server `central`, Central's snapshot repository through the publishing profile. `github-packages`: server `github`, the repository's own package. |
| `publish-branches` | required | `dev`: only `dev` publishes, other branches verify, for Central's publishing limits. `all`: every branch publishes under its own snapshot version. Dependabot's runs never publish. |
| `maven-profiles` | empty | Active in the Maven run, e.g. the profile that carries the publishing plugin. |
| `maven-arguments` | empty | More arguments, split on spaces and passed as written, e.g. `-DskipTests` for tests that need live services. |
| `java-version` | `25` | The JDK the build runs on. |
| `system-packages` | empty | apt packages installed before the build, e.g. a native library a test loads. |
| `brew-packages` | empty | Homebrew formulae installed before the build, for a native library whose apt version is too old. Names as listed on formulae.brew.sh: the cache key reads each one from Homebrew's API, and an unknown name fails the build. Only the libraries are for the build, in `/home/linuxbrew/.linuxbrew/lib`, which the project points its loader at. The installed formulae are cached, see the `install-brew-packages` step. |
| `image-build` | `none` | `spring-boot-goal`: in a run that pushes images, the Maven run adds `spring-boot:build-image-no-fork` after its lifecycle phase. `pom-bound`: the pom binds the image build itself; bind it in a profile named in `image-maven-profiles`, or it runs in every build. |
| `image-names` | empty | The artifactIds whose images are pushed as `ghcr.io/<owner>/<artifactId>:<version>`. Required with an `image-build`. |
| `image-maven-profiles` | empty | Profiles, comma-separated, that bind a pom-bound image build. Active only in runs that push the image. |
| `prune-packages` | `delete` | What `dev`'s build does with the Maven versions and images on GitHub Packages that no build asks for again, see [package-prune](#package-prune). `delete` deletes them and needs `packages-token`, `dry-run` logs them, `off` skips the step. Only with `github-packages`. |
| `resolve-from-github-packages` | `true` | The build reads the owner's private packages from GitHub Packages, so Maven gets `packages-token` in every run. `false`: only in runs that publish. |
| `timeout-minutes` | `30` | The job's time limit. |

`maven-arguments`, `system-packages`, `brew-packages` and `image-names` split on whitespace,
spaces or newlines alike, so a YAML block scalar works the same as a single line.

| Secret | For | |
| --- | --- | --- |
| `central-username`, `central-token` | `central` | Central Portal user token. Maven gets it only in runs that publish. |
| `packages-token` | `github-packages` | A classic token with `read:packages`, plus `write:packages` where it publishes, plus `delete:packages` and `repo` with `prune-packages: delete`. Empty: the job's own token, which cannot prune, so `delete` fails the build. |

GitHub Packages resolves and deploys through one server, `github`. The job's own token deploys
to the repository's package but cannot read the owner's other private packages; a build that
depends on them passes `packages-token`.

Maven gets the token in runs that publish, and in every run while `resolve-from-github-packages`
is on. A build that resolves nothing from GitHub Packages turns it off, so Maven holds no token
that can publish in a run that only verifies, Dependabot's included.

Dependabot's runs see Dependabot secrets only: a Dependabot secret of the same name with
`read:packages` alone covers them, since they never publish.

The job declares no `permissions`. A called workflow can lower the caller's but never raise
them, so it holds what the caller grants: `contents: read`, plus `packages: write` where the
job's own token deploys or an image is pushed.

The steps, and why each is there:

| Step | Why |
| --- | --- |
| `check-inputs` | Fails a mistyped input before anything runs, decides whether Maven gets the packages token, and decides whether the run publishes: on `dev`, or on every branch with `all`, never for Dependabot, whose runs hold a read-only token. Compared in bash, because expression comparisons ignore case and a branch `Dev` is not `dev`. Publishing to Central without its secrets fails here rather than at the upload. |
| `checkout` | Full history for `check-commit-subjects` and for plugins that read git. No persisted token: nothing in the build pushes. |
| `check-commit-subjects` | [commit-subject-check](#commit-subject-check) on the pushed range. |
| `install-system-packages` | Only with `system-packages`. The names are checked first, so no option reaches `apt-get`. |
| `brew-cache-key` | Only with `brew-packages`. Reads each formula's version and revision from Homebrew's API and hashes them, behind the runner's `ImageOS`, into the cache key. A runner without `ImageOS` fails here. |
| `restore-brew-packages` | Only with `brew-packages`. Brings back `/home/linuxbrew/.linuxbrew` without brew's own code: the kegs' RPATHs point into `opt/`, so `Cellar/` alone would not load. A hit skips `install-brew-packages` and `save-brew-packages`. |
| `install-brew-packages` | Only with `brew-packages`. Homebrew comes with the runner at `/home/linuxbrew`, off `PATH`, and stays off it: the formulae's binaries would shadow the system's in the Maven run. Names are checked like the apt ones. The runner image sets `HOMEBREW_NO_AUTO_UPDATE`, which keeps the formula data the image was built with; the step clears it, so formula data comes from Homebrew's API on every install and the bottles are the latest. The installed prefix is cached (`brew-cache-key`, `restore-brew-packages`, `save-brew-packages`): pouring the formulae and their dependencies took three minutes, a restore takes seconds and skips brew. The key holds the requested formulae's versions from Homebrew's API and the runner's `ImageOS`, so a new version or a runner move installs once more. Dependabot branches restore but never save. |
| `save-brew-packages` | Only after a miss, and not on a Dependabot branch, whose entry would be readable from that branch only. Runs before the Maven build, so a red build still keeps the entry. |
| `setup-jdk` | JDK, Maven cache and the target's server. Dependabot branches read the cache but never save to it: their poms miss it, and the entry would be readable from that branch only. For Central, `central.sonatype.com` is declared as the server's origin. Maven 3.10 sends a server's credentials only to the origins of the repositories with its id, and `central` names Maven Central's download repository, so the upload would go without them and fail with 401. Maven 3.9 warns about the unknown element and carries on. |
| `set-snapshot-version` | [snapshot-version](#snapshot-version), after `setup-jdk`, whose cache key hashes the poms. |
| `maven-build` | `deploy` in a run that publishes, `verify` otherwise, with the project's `./mvnw` where there is one. `install` is skipped: nothing reads the local repository afterwards, and the project's own artifacts would otherwise fill the Maven cache. `-DdeployAtEnd=true` holds every module's upload until the last module is built, so a multi-module build whose tests fail publishes nothing; Central's publishing plugin already waits on its own. The image is built only in a run that pushes it, for `pom-bound` only when the pom binds it in an `image-maven-profiles` profile: building it elsewhere cost a minute or more per run, and a change that breaks the image first fails in a run that publishes. |
| `push-images` | Only in runs that publish. Spring Boot names each image `<artifactId>:<version>`; this tags it for `ghcr.io` and pushes it with the job's token. |
| `prune-packages` | Only on `dev` in a run that publishes to GitHub Packages, unless `prune-packages` is `off`. [package-prune](#package-prune) of Maven versions and images, with `packages-token` or the job's token, keeping the version this run published. Last, so it cannot hold a publish back. `delete` fails the build when the token is not a classic one, or lacks `delete:packages` while something is stale. A dry run never fails the build. |

## release

Releases the project from `dev`: `release:prepare` commits the release version, tags it and
commits the next development version; `release:perform` publishes the tag; `main` follows the
tag; a GitHub release gets generated notes; and `build-on-push` runs on `dev` for the next
snapshot. The caller, publishing to Central:

```yaml
name: release

on:
  workflow_dispatch:
    inputs:
      releaseVersion:
        description: Overrides the version the commit subjects imply (x.y.z). Empty keeps it.
        required: false
        type: string

jobs:
  release:
    # Covers every job of the shared workflow; each job takes only what it needs.
    permissions:
      contents: write
      actions: write
    uses: osslabz/github-actions/.github/workflows/release.yml@v1
    with:
      publish-target: central
      maven-profiles: osslabz-release,osslabz-publish
      release-version: ${{ inputs.releaseVersion }}
    secrets:
      central-username: ${{ secrets.OSSRH_USERNAME }}
      central-token: ${{ secrets.OSSRH_TOKEN }}
      gpg-private-key: ${{ secrets.OSSRH_GPG_SECRET_KEY }}
      gpg-passphrase: ${{ secrets.OSSRH_GPG_SECRET_KEY_PASSWORD }}
```

Publishing to GitHub Packages instead, with tests skipped in the release's builds:

```yaml
    with:
      publish-target: github-packages
      maven-profiles: release
      release-arguments: -DskipTests
      release-version: ${{ inputs.releaseVersion }}
    secrets:
      packages-token: ${{ secrets.PAT_ORG_ACCESS }}
```

Secrets are passed by name: `secrets: inherit` does not cross organisations, and naming them
hands the workflow no more than it uses. The caller's `permissions` must cover both jobs,
because a called workflow can only lower them.

| Input | Default | |
| --- | --- | --- |
| `publish-target` | required | `central`: server `central`, signed with the GPG key. `github-packages`: server `github`, no signature. |
| `maven-profiles` | required | Active in `release:prepare`'s build and in `release:perform`. List the profiles that sign and build javadoc here. |
| `release-arguments` | empty | Passed as `-Darguments`, which reaches the builds both goals fork, e.g. `-DskipTests` for tests that need live services. A pom that sets `<arguments>` itself wins over it. |
| `release-version` | empty | `x.y.z` to release instead of what the commit subjects imply, e.g. a deliberate 1.0.0 or a repository whose tags confuse the policy. |
| `java-version` | `25` | The JDK the release builds with. |
| `timeout-minutes` | `60` | The job's time limit. The default leaves room for `central-publishing-maven-plugin`, which waits up to 30 minutes for Central. |

| Secret | For | |
| --- | --- | --- |
| `central-username`, `central-token` | `central` | Central Portal user token. |
| `gpg-private-key`, `gpg-passphrase` | `central` | ASCII-armored signing key and its passphrase. |
| `packages-token` | `github-packages` | A classic token with `write:packages`, which also reads the owner's other packages. No `repo` scope: git and a pom's scm URL use the job's own token. |

The steps of the `release` job, and why each is there:

| Step | Why |
| --- | --- |
| `concurrency: release` | A second dispatch waits for the first instead of racing it to the push. It then checks out the SHA `dev` was at when it was dispatched, not the first run's result, so it is the preflight's dev-moved check, not this alone, that refuses it. |
| `guard-release-ref` | `workflow_dispatch` has no branch filter. A failing step, not a job `if`, which would report a mis-dispatch as a green skip. |
| `checkout` | Full history and tags for the version policy and the preflight. No `ref`: maven-scm pushes to the branch checked out, which is `dev`. |
| `preflight` | Refuses, before anything is tagged or published: `dev` at a different commit than this run checked out, which is what a second dispatch queued behind a completed one sees, since its checkout is pinned to its own dispatch time; a wrong `publish-target` or a missing secret; a malformed or taken `release-version`; nothing committed since the last tag but its next development version (a second dispatch would publish an identical patch release, which Central never deletes); a `main` that `dev` does not contain, or merge commits between them, which main's linear-history rule refuses. Such merges come from the old `--no-ff` flow; a repository admin fast-forwards `main` to `dev` once, past the rule, with the command the error prints. |
| `setup-jdk` | JDK, Maven cache, the server credentials and the signing key in an isolated keyring. For GitHub Packages the server's password is the packages token, under a variable of its own: `GITHUB_TOKEN` stays the job's token, which a pom's scm URL hands to `release:perform`'s clone of a private repository. Central's origin is declared as in [build](#build). |
| `configure-git-user` | The identity checkout documents for commits made with the built-in token. `git config` rather than an action: nothing third-party runs in the job that holds the keys and the token. |
| `release-prepare-perform` | The profiles go on the command line, so `release:prepare`'s own `clean verify` builds javadoc and signs before anything is pushed. There is no separate build step: that `clean verify` is it. The project's `./mvnw` runs where there is one. |
| `released-tag` | `release:prepare` leaves `HEAD` one commit after the tag; `git describe` names the tag this run made, not the newest one. |
| `fast-forward-main` | Pushes the tag's commit to `main` without `--force`, so git refuses anything but a fast-forward. Runs before the release notes, so their failure cannot leave `main` behind. |
| `create-github-release` | `gh release create --verify-tag --generate-notes`: fails rather than create a tag if the pushed one is missing. |

A second job, `build-next-snapshot`, dispatches `build-on-push.yml` on `dev` once the release
succeeded. The release pushed with `GITHUB_TOKEN`, and pushes made with it start no workflow,
so without this the next snapshot would wait for the next human push. It is a job of its own
so that the Maven build never holds `actions: write`.

When a release fails, what it left behind decides the way out. A re-run repeats the workflow at
the dispatched commit, so after the first push it can only fail at the push again.

| Failed in | State | Way out |
| --- | --- | --- |
| guard, preflight, setup, `release:prepare`'s build | nothing pushed | fix the cause, dispatch again |
| the push of the release commit (dev moved meanwhile) | nothing pushed | dispatch again |
| the tag push | `dev` has the release commit but no tag, and its pom carries no snapshot, which fails `build-on-push` | commit the next `-SNAPSHOT` on `dev`, then release with `releaseVersion` |
| `release:perform` | tag and `dev` commits public, artifacts not published | a cause outside the code (credentials, an outage): deploy the tag from a machine holding the key; a cause in the code: the version is burned, fix on `dev` and release the next one. Either way, this run never reached `fast-forward-main`: fast-forward `main` to the tag, create the GitHub release and dispatch `build-on-push` on `dev` by hand |
| `fast-forward-main` | published | repair `main`, then push the tag's commit to it. This run never reached `create-github-release` or `build-next-snapshot` either: create the GitHub release and dispatch `build-on-push` on `dev` by hand |
| `create-github-release` | published, `main` moved | run the step's command by hand |
| `build-next-snapshot` | released | dispatch `build-on-push` on `dev` by hand |

## dependabot-merge-on-build

Merges a Dependabot pull request into `dev` once its `build-on-push` run is green. The caller:

```yaml
name: dependabot-auto-merge

# Runs when a Dependabot branch's build-on-push run ends; the shared workflow merges the pull
# request if that build went green. Only fires from the default branch's copy of this file.
on:
  workflow_run:
    workflows:
      - build-on-push
    types:
      - completed
    branches:
      - 'dependabot/**'

jobs:
  dependabot-auto-merge:
    # Covers every job of the shared workflow; each job takes only what it needs.
    permissions:
      contents: write
      pull-requests: write
      actions: write
    uses: osslabz/github-actions/.github/workflows/dependabot-merge-on-build.yml@v1
```

`workflow_run` starts the workflow when the build ends, so no runner waits for it. GitHub runs
a `workflow_run` workflow from the default branch only: the merge runs from `dev`'s copy of the
caller, which a pull request cannot change, and fires only once it is on `dev`. The workflow
uses `GITHUB_TOKEN` with the caller's `permissions` and no secrets.

What merges, checked per dependency so a group merges only when every update in it would:
Maven and npm patch and minor updates, and every GitHub Actions update except a major of this
repository's own workflows, which waits for a human like a Maven major does. `build-on-push`
runs `build.yml` but never `release.yml` or this workflow, so a breaking major would still go
green. The list is positive: an update without readable metadata never merges, nor does any
other ecosystem.

| Job / step | Why |
| --- | --- |
| `check-update` | Read-only and runs nothing third-party, so the decision is made before any job holds `contents: write` or `pull-requests: write`. Finds the open pull request from the build's branch and leaves it unless Dependabot opened it into `dev`, its head and the last of its commits are still the commit the build covered, and every commit in it is Dependabot's and verified. A newer head waits for its own build. Reads the update metadata from the YAML block Dependabot writes into the commit message, since `fetch-metadata` needs a `pull_request` event. Leaving a pull request to a human ends green. |
| job `if` | Only a green `push` build of a `dependabot/` branch of this repository that Dependabot pushed. A human's push to the branch leaves the merge to a human. A re-run keeps the actor. |
| `merge` concurrency | Scoped to the head branch: a newer build's merge attempt replaces an older one instead of racing it. Job-level and left off `build-merged-dev`, so cancelling an attempt here never cancels the dispatch that follows one that already succeeded. |
| approve | After the green build, so a red pull request never shows as approved. The repository must allow Actions to approve pull requests. |
| merge | `--rebase` keeps history linear and Dependabot's conventional subject, which squash would replace with the title. `--match-head-commit` refuses a head the build did not cover. When another merge lands a moment earlier, GitHub refuses with "Base branch was modified"; that refusal alone is retried, three attempts ten seconds apart. |
| `build-merged-dev` | Dispatches `build-on-push.yml` on `dev` after a merge. The merge rebased the pull request onto whatever `dev` had become, a combination nobody built, and pushed it with `GITHUB_TOKEN`, which starts no workflow. A job of its own, so `actions: write` stays away from the jobs that read and merge the pull request. |

Re-running a red build re-runs the merge once the build turns green. A pull request whose
build finished before its repository switched to this caller needs `@dependabot rebase` for a
new build, or a merge by hand.

## dependabot-auto-merge

The `pull_request`-triggered predecessor, kept for callers that have not switched: its merge
job holds a runner for the whole build. The caller:

```yaml
name: dependabot-auto-merge

on:
  pull_request:
    branches:
      - dev

jobs:
  dependabot-auto-merge:
    # Covers every job of the shared workflow; each job takes only what it needs.
    permissions:
      contents: write
      pull-requests: write
      actions: write
    uses: osslabz/github-actions/.github/workflows/dependabot-auto-merge.yml@v1
```

A run Dependabot triggers gets a read-only token unless `permissions` raises it, as the caller
does, and no Actions secrets, which this workflow does not use.

| Input | Default | |
| --- | --- | --- |
| `timeout-minutes` | `40` | The merge job's time limit. It waits for the build, so a caller that raises the build's `timeout-minutes` raises this one above it. |

What merges: Maven patch and minor updates, and every GitHub Actions update, except a major of
this repository's own workflows, which waits for a human like a Maven major does:
`build-on-push` runs `build.yml` but never `release.yml` or `dependabot-auto-merge.yml`, so a
breaking major would still go green. The list is positive: an update whose metadata could not
be read has no ecosystem and never merges.

| Job / step | Why |
| --- | --- |
| `metadata` | Runs `fetch-metadata` in its own, read-only job, so the ecosystem and update type are known before the job that holds `contents: write` and `pull-requests: write` starts. |
| job `if` | Only pull requests opened and pushed by Dependabot. A human's push to one leaves the merge to a human. Repeated on `merge` rather than relied on through `needs`, so a mis-triggered run reads as a skip, not a failure. |
| `merge` concurrency | Scoped to the pull request: a Dependabot push that supersedes an in-progress merge attempt cancels it instead of racing it. Job-level and left off `build-merged-dev`, so cancelling an attempt here never cancels the dispatch that follows one that already succeeded. |
| wait for the build | Polls up to five minutes for the head commit's `build-on-push` run, which may not exist yet, then watches it. Not `gh pr checks --watch`, which counts this job as pending and would wait for itself. A red or cancelled build fails the job and the pull request stays open. |
| approve | After the green build, so a red pull request never shows as approved. The repository must allow Actions to approve pull requests. |
| merge | `--rebase` keeps history linear and Dependabot's conventional subject, which squash would replace with the title. `--match-head-commit` refuses a head the build did not cover. |

A third job, `build-merged-dev`, dispatches `build-on-push.yml` on `dev` after a merge. The
merge rebased the pull request onto whatever `dev` had become, a combination nobody built, and
pushed it with `GITHUB_TOKEN`, which starts no workflow. The dispatched build tests it and
publishes the snapshot.

Re-running a red build does not re-run this workflow. Re-running this workflow's own failed run
after the build is green does merge it, since it looks the build up again by head commit.
Otherwise, comment `@dependabot rebase` on the pull request, or merge it by hand.

## Releasing

Changes land on `main` by fast-forward, and `test.yml` must be green there first. A project
can try a change before any tag moves by using the commit's full SHA in place of `@v1`, for
the actions and the workflows alike.

Then tag the commit and move `v1` to it. Both tags are annotated, like the existing ones:

```
git tag -a v1.1.0 -m "v1.1.0" <sha>
git tag -f -a v1 -m "v1 at v1.1.0" <sha>
git push origin v1.1.0
git push --force origin v1
```

Moving `v1` changes every caller's next run at once. A change a caller has to adapt to goes to
`v2`. Dependabot's updates of the pins here reach callers the same way, with the next tag.

`build.yml` runs `commit-subject-check`, `snapshot-version` and `package-prune` at the commit
its `uses:` lines name, not at `@v1`: `uses:` takes no expression, so a reusable workflow
cannot name the commit it runs from. A change to any of them lands first; a second commit
points `build.yml` at it. `test/build-workflow.sh` fails while it lags behind, so the two
commits push together: `test.yml` runs on the pushed head, and a push that stops at the
action's commit alone leaves that head red until the pin-bumping commit joins it.

## Tests

`test.yml` runs on every push: the scripts' tests (`snapshot-version/test/run.sh`,
`commit-subject-check/test/run.sh`, bash and git only; `package-prune/test/run.sh`, against
stubs of `gh` and `curl`); `test/build-workflow.sh`, which runs `build.yml`'s shell steps
against stubs for `mvn`, `docker`, `sudo`, `brew` and `curl`, checks its pinned actions and
needs `yq`;
`test/dependabot-merge-workflow.sh`, which runs `dependabot-merge-on-build.yml`'s shell steps
against a stub `gh` and needs `yq`, which the runner provides; `snapshot-version` and
`commit-subject-check` run the way a caller runs them; `commit-subject-check` on this repository's own pushes;
actionlint over every workflow; and shellcheck over the scripts. Both linters are downloaded
and checked against their published checksums.
