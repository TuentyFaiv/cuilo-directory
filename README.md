# cuilo directory

The community directory of [cuilo](https://cuilo.dev) packs. It lists packs that their authors host themselves, usually
as the GitHub Releases `cuilo pack publish` creates; it never hosts their code. [cuilo.dev/directory](https://cuilo.dev/directory/)
shows them next to the official packs, and cuilo loads them by name:

```sh
cuilo pack search svelte card
cuilo pack add acme/acme-ui
```

To list your pack, see [CONTRIBUTING.md](CONTRIBUTING.md). How the workflows keep this repository safe is in
[SECURITY.md](SECURITY.md).

## What is here

| Path                                 | What it holds                                                                                                   |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| `listings/<namespace>/<name>.toml`   | One listing per pack, written by its author: its source, its signing key, its maintainers, and a description.   |
| `reviewed.toml`                      | The packs the maintainer reviewed, each with the key it was reviewed with. Only the maintainer changes it.        |
| `.github/workflows/check.yml`        | Checks every pull request with `cuilo directory check`, read-only.                                              |
| `.github/workflows/merge.yml`        | Merges a pull request the check found ready to merge on its own.                                                |
| `.github/workflows/index.yml`        | Builds `index.json` with `cuilo directory index`, commits it to the `index` branch, and rebuilds cuilo.dev.      |
| `index` branch                       | Only `index.json`, written by the Build the index workflow. cuilo and cuilo.dev read it.                        |

Derived data, such as each pack's pieces, stacks and versions, is computed from the packs themselves by CI and never
taken from a listing.

## Tiers

- **Reviewed**: the maintainer reviewed the listing, its publisher and the pack, and named it in `reviewed.toml` with
  the key it has. cuilo's agents, scripts and the MCP tool `add_pack` load only these unless asked otherwise, and a
  team policy with `packs.reviewed_only` allows only these.
- **Signed, not reviewed**: every version is signed by the key its listing pins, and the listing passed every
  automatic check, so the Merge workflow merged it on its own. `cuilo pack add <id> --tier signed` loads these; in a
  terminal, cuilo asks first.

Reviewed is not an audit of every version: later versions signed by the same key keep the tier. A listing whose key
changes is Signed until `reviewed.toml` names the new key.

## How a pull request merges

1. **Check listings** runs on every pull request to `main`, with a read-only token. It checks out the pull request
   merged into `main` and `main` itself, installs a pinned cuilo release with its install script, whose SHA-256 the
   workflow pins and which checks the binary's minisign signature, and runs `cuilo directory check`. That command
   fetches every version a changed listing points to, verifies its signature by the listed key, loads it as a pack,
   checks names and the rules on who may change what, and writes a verdict: `merge`, `review` or `reject`. A `reject`
   fails the check. The verdict is kept as an artifact, with the commit of `main` it read.
2. **Merge checked listings** runs from `main` when the check finishes, with write access. It reads only the
   verdict's pull request number, verdict and commit of `main`, asks GitHub for the pull request's state, head commit,
   branch repository and changed files and for where `main` is, and merges with
   `gh pr merge --squash --match-head-commit` only when the check passed, the verdict is `merge`, the pull request
   changes nothing outside `listings/`, comes from a branch in this repository or in one its author owns, is still at
   the commit that was checked, and `main` is still at the commit the check read. When `main` moved, it merges nothing,
   and the pull request waits for its next check.
3. **Build the index** runs after every merge, by hand and once a day, and builds `index.json`. A run where a download
   failed in a way that may pass later writes nothing, so an outage never empties the directory. When the index
   changed, it is committed to the `index` branch, and the `cuilo-dev` environment's deploy hook rebuilds cuilo.dev,
   which reads `index.json` at that branch's commit and shows the commit.

Everything else, such as a new signing key, a pull request from someone other than a listing's maintainers or from a
branch in a repository its author does not own, a source off GitHub, or a change outside `listings/`, waits for the
maintainer's review.

## Set up the repository

These steps are for the maintainer, once.

1. **Create** `TuentyFaiv/cuilo-directory`, public, and push this folder to `main`.
2. **Pin cuilo.** `CUILO_VERSION` in `check.yml` and `index.yml` names a release that has `cuilo directory`
   (2.0.0-alpha.2 or later). When you change it, set `INSTALL_SH_SHA256` to the SHA-256 of `install/install.sh` at that
   tag: `curl -fsSL https://raw.githubusercontent.com/TuentyFaiv/cuilo/v<version>/install/install.sh | shasum -a 256`.
3. **Actions settings** (Settings → Actions → General):
   - Workflow permissions: **Read repository contents and packages permissions**. Each job asks for what it needs.
   - Leave **Allow GitHub Actions to create and approve pull requests** off; the Merge workflow merges, it never
     approves.
   - Fork pull request workflows: require approval for **first-time contributors who are new to GitHub**, or for all
     first-time contributors if spam becomes a problem; the check is read-only either way.
4. **Ruleset for `main`** (Settings → Rules → Rulesets), with you as its only bypass, **for pull requests only**. As
   the sole code owner you cannot approve your own pull requests, so the bypass lets you merge them; pushes straight to
   `main` stay blocked for everyone:
   - Require a pull request before merging, with **0** required approvals and **Require review from Code Owners** on.
     CODEOWNERS owns everything except `listings/`, so any change outside it needs your review.
   - Require status checks to pass: **Check listings**.
   - Block force pushes and restrict deletions; require linear history; allow squash merging only.
5. **Ruleset for `index`**: restrict deletions and block force pushes. Only collaborators with write access, that is
   you and the workflows, can push to it.
6. **Environment `cuilo-dev`** (Settings → Environments), limited to the `main` branch, with the secret
   `CUILO_DEV_DEPLOY_HOOK`: the deploy hook URL of the cuilo.dev Worker in Cloudflare Workers Builds (Workers → the
   docs Worker → Settings → Build → Deploy Hooks). Treat it as a secret: anyone with it can start a build.
7. **Cloudflare build**: set `CUILO_DIRECTORY_STRICT=1` in the production build's environment, so a production build
   fails instead of showing no community packs when it cannot read the index. Optionally set `GITHUB_TOKEN` there to a
   fine-grained token with no permissions, for a higher GitHub API rate limit.
8. **First index**: run **Build the index** by hand once. It creates the `index` branch.
9. **Scheduled runs**: GitHub turns off the daily run after 60 days without activity in a public repository;
   re-enable it in the Actions tab if that happens.

## Check a listing locally

With cuilo installed, in a checkout of this repository or your fork:

```sh
cuilo directory check listings/acme/acme-ui.toml
cuilo directory check --base ../cuilo-directory-main --author your-login --head-repo your-login/cuilo-directory
cuilo directory index --out index.json
```

`cuilo directory` is hidden from `cuilo --help`, as it is meant for this repository's CI.
