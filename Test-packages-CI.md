GitHub Actions pipeline that builds and tests the Linux packages, and optionally publishes them as a test pre-release.

## Structure

```
.github/workflows/
  linux-packages.yml      # triggers, release job
  deb-packages.yml        # called: debs
  rpm-packages.yml        # planned

utils/ci/
  build-ebpf.sh           # eBPF modules
  build-daemon-deb.sh     # daemon deb
  build-ui-deb.sh         # UI deb
  pkg-version.sh          # test build version
  smoke-daemon.sh         # daemon checks
  smoke-ui.sh             # UI checks
  test-release-notes.sh   # release notes
```

```mermaid
flowchart TD
  T["push / nightly / manual run"] --> L["linux-packages.yml"]
  L --> D["deb-packages.yml"]
  L -.-> RPM["rpm-packages.yml (planned)"]
  D --> E["build-ebpf"] --> BD["build-daemon"] --> TD["test-daemon<br/>per distribution"]
  D --> BU["build-ui"] --> TU["test-ui<br/>per distribution"]
  TD --> R{"release?<br/>TEST_RELEASES + publish"}
  TU --> R
  R -- yes --> P["pre-release test-ciN"]
```

- Only `linux-packages.yml` has triggers (push, nightly, manual). Each package format is a reusable workflow called by it, so one run gives one version for all formats.
- The logic is in the scripts, not in the YAML: they run the same in CI, in a container or locally, and build from a `git archive` export of `HEAD`.
- Packages are built once, on the oldest supported base (glibc 2.34), and the same files are tested on each distribution.
- The daemon is built in Go module mode (dependencies from `go.mod`).

## Tests

On each distribution, in a fresh container:

1. fresh install;
2. upgrade from the previous official release;
3. switch back to it and forth again (`apt install --reinstall --allow-downgrades`).

After each step the smoke tests run:

- daemon: `opensnitchd -version` works; the eBPF modules and the systemd unit are installed;
- UI: starts with a plugin that imports `requests` enabled and is still running after 10 s, without a traceback (temporary HOME).

## Version convention

```
<version>~ci<run number>.g<commit>-<revision>      e.g. 1.9.0~ci2.g6268e28-1
```

- `<version>-<revision>` comes from the packaging changelog.
- `~` sorts the build below `<version>-<revision>` in dpkg and rpm: the official release replaces it, and it upgrades the previous release.
- The run number of `linux-packages.yml` orders builds of one repository; renaming that file restarts it at 1.
- The commit keeps different builds from sharing a version.
- Between builds of different repositories the order is not defined; the switch command above installs any version over any other. Files under `/etc/opensnitchd` are configuration files and are kept.
- Without `PKG_SNAPSHOT` the scripts keep the changelog version: `PKG_SNAPSHOT=ci7 utils/ci/build-ui-deb.sh dist`.

## Publishing

Never automatic. The release job runs only if all hold:

1. repository variable `TEST_RELEASES` is `true`;
2. manual run with **publish** ticked;
3. all tests passed;
4. the `test-release` environment's protection rules (e.g. required reviewers) allow it.

Result: pre-release `test-ci<run number>` with the packages, `SHA256SUMS` and notes listing the commits not in upstream master. GitHub replaces `~` with `.` in uploaded file names, so the job renames the files first; the version inside the package keeps the `~`.

Manual runs (`gh workflow run linux-packages.yml --ref <branch> -f publish=true`) require the workflow on the default branch.

## Local runs

```
act push -W .github/workflows/linux-packages.yml -P ubuntu-latest=catthehacker/ubuntu:act-latest \
    --artifact-server-path /tmp/act-artifacts
```

With `workflow_dispatch --input publish=true --var TEST_RELEASES=true` the release job runs too, but does not publish under act.

## Adding a package format

1. `<format>-packages.yml` with `on: workflow_call` and a `snapshot` input.
2. Build scripts take the version from `snapshot_version` in `pkg-version.sh`; tests install with the native package manager, then call `smoke-*.sh`.
3. Call it from `linux-packages.yml` and add it to the release job's `needs` and artifact download.

## Note: building it yourself

Upstream master does not build and pass yet. The UI package needs the open PR [#1685](https://github.com/evilsocket/opensnitch/pull/1685) (build dependencies, `python3-requests`). The other PRs needed for an official 1.9.0 are [#1680](https://github.com/evilsocket/opensnitch/pull/1680), [#1684](https://github.com/evilsocket/opensnitch/pull/1684) and [#1682](https://github.com/evilsocket/opensnitch/pull/1682). Until they are merged, merge them into your branch first, or fork this repository and use its `ci-packages` branch, which already includes #1685.
