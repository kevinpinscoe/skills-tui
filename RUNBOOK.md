---
title: RUNBOOK.md — skills-tui
tags: [runbook, operations]
vault_link: runbooks/home-kinscoe-projects-public-skills-tui.md
source_path: /home/kinscoe/Projects/public/skills-tui/RUNBOOK.md
---

> 📓 Indexed in the PKM knowledge vault at `runbooks/home-kinscoe-projects-public-skills-tui.md` (symlink → this file).

# RUNBOOK.md — skills-tui

## Metadata

| Field | Value |
| --- | --- |
| **Owner** | Kevin Inscoe |
| **Last Updated** | 2026-12-08 |
| **Last Tested** | 2026-12-08 — v4.0.1 on the FLDW (APP-104) |
| **Expected Duration** | 10 minutes for the release; about 5 minutes per host install |
| **Risk Level** | Low |
| **Repo** | <https://github.com/kevinpinscoe/skills-tui> |

---

## Purpose

The maintainer's procedure after a pull request is merged into `main`: clean up the branch,
tag and publish a release, verify the published assets, and install the release on each host
that uses `skills`.

End-user installation instructions are in [README.md](README.md#installation). This runbook
replaces the "Install the release locally" step that the repository's `CLAUDE.md` used to
describe. That step downloaded a `.tar.gz`, but releases ship plain binaries and packages,
so it no longer works.

---

## When to Use This Runbook

- **Use when:** a pull request has been merged into `main` and the change should ship.
- **Do NOT use when:** the merged change is CI-only or documentation-only and no release is
  wanted. Do the cleanup in Step 1 only.

---

## Prerequisites

- [ ] `gh` is authenticated to github.com: `gh auth status`
- [ ] `cosign` is installed: `cosign version`
- [ ] Push access to tags on `origin`
- [ ] If `mise.toml` is present in the repo: run `mise install && mise doctor` before proceeding
- [ ] For each host install: shell access to that host, and `sudo` where the host installs a
      system package

---

## Stack

| Component | Details |
| --- | --- |
| **Language / Runtime** | Go (version from `go.mod`); GoReleaser v2 |
| **External Services** | GitHub Actions `release.yml`, triggered by a `vX.Y.Z` tag. It also dispatches to the `kevinpinscoe/apt` and `kevinpinscoe/rpm` package repositories and updates the Homebrew tap |
| **Databases / File Stores** | GitHub Releases |
| **Credentials / Secrets** | None locally beyond `gh` auth. Signing is keyless (Sigstore OIDC) inside the workflow |

Release assets for tag `vX.Y.Z`:

| Asset | Use |
| --- | --- |
| `skills-linux-amd64` | Linux x86-64 binary |
| `skills-linux-arm64` | Linux arm64 binary |
| `skills-darwin-arm64` | macOS Apple Silicon binary |
| `skills-tui_X.Y.Z_linux_{amd64,arm64}.rpm` | Fedora/RHEL package (`/usr/bin/skills`) |
| `skills-tui_X.Y.Z_linux_{amd64,arm64}.deb` | Debian package (`/usr/bin/skills`) |
| `checksums.txt`, `checksums.txt.sigstore.json` | SHA-256 list and its cosign bundle |
| `skills_X.Y.Z_<os>_<arch>.sbom.json` | SPDX SBOMs |

There is no tarball. Download asset names exactly as listed.

---

## Step-by-Step Procedure

### Step 1 — Update `main` and delete the feature branch

**Why:** releases are tagged only from an up-to-date `main`, and a merged branch has nothing
left to give.

```bash
git checkout main
git pull --ff-only
git branch -d <branch-name>
git push origin --delete <branch-name>   # skip if GitHub already deleted it
```

**If this fails:** `git branch -d` refuses an unmerged branch. Confirm on GitHub that the PR is
merged before going further. Never switch to `-D`.

---

### Step 2 — Tag the release from `main`

**Why:** the `release.yml` workflow runs only on a `vX.Y.Z` tag push.

```bash
git tag --sort=-v:refname | head -1          # current latest tag
git tag -a vX.Y.Z -m "vX.Y.Z"                # patch for fixes and dependency bumps, minor for features, major for breaking changes
git push origin vX.Y.Z
```

**If this fails:** a tag that already exists on the remote is never moved. Pick the next
version.

---

### Step 3 — Confirm the release workflow succeeded

```bash
gh run list --workflow release.yml --limit 1
gh run watch <run-id> --exit-status
gh release view vX.Y.Z --json assets --jq '.assets[].name'
```

**Expected output:** the run concludes `success`, and the asset list matches the table under
*Stack*.

**If this fails:** read the log with `gh run view <run-id> --log-failed`. A failure caused by
the software's own code is fixed in a new PR and released as the next version. The failed tag
is not reused.

---

### Step 4 — Download and verify the assets for a host

**Why:** this checks that the asset was built by this repository's release workflow and has not
been altered.

```bash
mkdir -p ~/tmp/skills-vX.Y.Z && cd ~/tmp/skills-vX.Y.Z
gh release download vX.Y.Z -R kevinpinscoe/skills-tui \
  --pattern '<asset-name>' --pattern 'checksums.txt' --pattern 'checksums.txt.sigstore.json'

cosign verify-blob --bundle checksums.txt.sigstore.json \
  --certificate-identity "https://github.com/kevinpinscoe/skills-tui/.github/workflows/release.yml@refs/tags/vX.Y.Z" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  checksums.txt

sha256sum -c --ignore-missing checksums.txt          # macOS: shasum -a 256 -c --ignore-missing checksums.txt
```

**Expected output:**

```text
Verified OK
<asset-name>: OK
```

**If this fails:** do not install. A cosign failure means the checksum file was not produced by
this repository's workflow for this tag. A sha256 mismatch means the download is corrupt or has
been altered.

On a host that installs through a configured package repository (Step 5), the package manager
checks its own signatures. Step 4 is still the way to verify the GitHub release itself.

---

### Step 5 — Install on each host

Upgrade each host the same way the current version was installed. Check how before changing
anything:

```bash
command -v skills && skills --version
rpm -qf "$(command -v skills)"      # Fedora: from a package?
dpkg -S "$(command -v skills)"      # Debian: from a package?
```

| Host | Install method |
| --- | --- |
| FLDW (Fedora, x86-64) | RPM, with `/etc/yum.repos.d/kevinpinscoe.repo` configured. `sudo dnf upgrade --refresh skills-tui`. If the repo has not picked up the release yet, install the verified asset: `sudo dnf install ./skills-tui_X.Y.Z_linux_amd64.rpm` |
| Mac (`work-macbook`, Apple Silicon) | Loose binary at `~/.local/bin/skills`; the Homebrew cask is not installed there and is not used (`brew list --cask skills-tui` fails). Back up the current binary, then copy the verified asset over it: `cp ~/.local/bin/skills ~/tmp/skills-vX.Y.Z/skills.prev.bak && cp skills-darwin-arm64 ~/.local/bin/skills`. Copying onto the existing file keeps its mode and owner; use `install -m 0755 skills-darwin-arm64 ~/.local/bin/skills` only for a first install. The ad-hoc-signed v4.0.1 asset ran without a Gatekeeper prompt; if Gatekeeper blocks it, see [README.md](README.md#macos-gatekeeper) |
| `mac-container` (Fedora, aarch64) | Same as the FLDW, with the `linux_arm64` RPM, or the `skills-linux-arm64` binary if it is not package-installed. Confirm with `uname -m` first |
| `core` (Debian Trixie, arm64) | If the `kevinpinscoe` apt source is configured: `sudo apt update && sudo apt install --only-upgrade skills-tui`. Otherwise `sudo apt install ./skills-tui_X.Y.Z_linux_arm64.deb`, or the `skills-linux-arm64` binary if it is not package-installed |

The FLDW row has been run end to end (v4.0.1, APP-104), and so has the Mac row (v4.0.1,
APP-105, 2026-12-08). The `mac-container` and `core` rows are confirmed by APP-106 and APP-107.
Update this table from what those issues find.

---

## Verification

Run on each host after installing:

```bash
skills --version
skills --list > /dev/null && echo "list ok"
rpm -q skills-tui    # or: dpkg -s skills-tui | grep Version ; skip for a loose binary
```

**Expected output:**

```text
skills X.Y.Z
list ok
```

**Success criteria:** the version matches the tag, `skills --list` exits 0 and reads the skills
directory, and the package (where there is one) reports the new version.

---

## Rollback Procedure

1. Fedora: `sudo dnf downgrade skills-tui-<previous>` from the repository, or
   `sudo dnf install ./skills-tui_<previous>_linux_<arch>.rpm` from that version's release.
2. Debian: `sudo apt install ./skills-tui_<previous>_linux_arm64.deb` from that version's release.
3. Loose binary or Mac: download and verify the previous release's binary (Step 4 with that tag),
   then install it over the current one.
4. Run *Verification* and expect the previous version.

Releases are never deleted or re-tagged to roll back. A bad release is superseded by the next
version.

---

## Escalation

| Condition | Contact | How |
| --- | --- | --- |
| Release workflow fails on infrastructure, not on code | Kevin Inscoe | GitHub Actions log; YouTrack issue |
| Package repositories do not pick up the release | Kevin Inscoe | Check the `kevinpinscoe/apt` / `kevinpinscoe/rpm` dispatch runs |
