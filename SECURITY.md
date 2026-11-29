# Security

## Report a vulnerability

Report a vulnerability in a listed pack, a listing or these workflows privately through
[GitHub's private vulnerability reporting](https://github.com/TuentyFaiv/cuilo-directory/security/advisories/new), not
in a public issue. A vulnerability in cuilo itself goes to [TuentyFaiv/cuilo](https://github.com/TuentyFaiv/cuilo/security).

## Threat model

### What is at stake

- **Users' projects and agents.** cuilo writes code from a listed pack into projects, and agents load Reviewed packs
  without asking. A malicious listing that loads, or one that rises to Reviewed, puts that code in front of them.
- **cuilo.dev.** The site renders every listing's text. A listing that could inject HTML or script would run in
  every visitor's browser.
- **This repository.** Write access merges listings and rewrites the index everyone reads.
- **The deploy hook.** Anyone with its URL can start cuilo.dev builds.

### Who could attack

- A pack author who lists a malicious pack, or a malicious version of a good one.
- Someone who lists another publisher's pack under their name, squats a name or a namespace, or changes a listing
  they do not maintain.
- A pull request that changes the workflows, or that tries to steer a privileged job with its files, branch name or
  artifacts.
- Someone who steals a publisher's signing key, or takes over a release, a tarball host or a GitHub account.
- An attacker on the network between CI, GitHub, tarball hosts, cuilo.dev and users.

### What stops them

**Every version is signed by the listed key, and by no other.** The check and the index fetch every version a listing
points to and verify its minisign signature by `signer` alone, with cuilo's built-in revocations. Users' cuilo then
loads only the tarball the index verified, pinned to its digest, and trusts the listed key for that pack only. A
compromised host can serve a different tarball, but not one that verifies.

**Keys change only with a review.** A pull request that changes `signer` always waits for the maintainer, and
`reviewed.toml` records the key each Reviewed pack was reviewed with, so a new key drops a pack to Signed. Projects
that added the pack also pin the key in `cuilo.lock` and refuse a version signed by another.

**Only maintainers change a listing on their own.** For a change, the PR author must be one of the maintainers the
**base branch** names, so a pull request cannot add its author and approve itself. A new listing must come from one of
its maintainers who is the GitHub owner of the source, or a public member of that organization, and its namespace must
be that owner. Pack names are unique across the directory, and the official names are reserved. Everything else waits
for the maintainer.

**Only branches their authors control merge on their own.** The check runs on the commit a pull request is at, under the
name of the person who opened it, but anyone who can push to its branch can move it on afterwards and get a fresh
check under that same name. So a pull request merges on its own only from a branch in this repository or in a
repository its author owns, such as their fork; one from a branch in anyone else's repository waits for the
maintainer. `cuilo directory check --head-repo` and the Merge workflow both check this, the workflow with GitHub's
answer rather than the artifact's.

**Derived data comes from the packs.** Pieces, stacks, kinds and versions are read from verified packs, never from the
listing, so a listing cannot claim what its pack does not hold.

**No markup reaches anyone.** Listings and pack descriptions must be plain text of bounded length, with no control or
invisible characters and no `<` that could open a tag; URLs must be `https://` without logins or quotes. cuilo refuses
an index that breaks these rules when it builds it and when it reads it, and cuilo.dev validates the index against its
schema again at build time, renders it through Astro, which escapes text, and pins the commit it read.

**No pull request code runs with write access.**

- **Check listings** runs on `pull_request`, with a read-only token and `persist-credentials: false`. It executes only
  a cuilo release: the install script is fetched from the release tag and pinned by SHA-256, and it refuses a binary
  whose minisign signature by cuilo's release key does not verify (`CUILO_REQUIRE_SIGNATURE=1`). The pull request's
  files are only read as data.
- A pull request runs its own copy of `check.yml`, so it could fake a verdict by changing the workflow. That is why the
  verdict alone never merges anything: **Merge checked listings** asks GitHub, not the artifact, which files the pull
  request changes, and merges only when they are all under `listings/`, so the check that ran was `main`'s. CODEOWNERS
  and branch protection make any change outside `listings/`, workflows included, wait for the maintainer anyway.
- **Merge checked listings** uses `workflow_run`, which zizmor flags as a dangerous trigger. It is safe here because it
  runs `main`'s copy of the workflow, checks out nothing, runs no code from the pull request or the artifact, and reads
  only three things from the artifact as data: the pull request number, which must be digits, the verdict field,
  through `jq`, and the commit of `main` the check read, which must be 40 hex digits. It requires the run to come from
  `.github/workflows/check.yml` on a `pull_request` event and to have succeeded, and merges with
  `--match-head-commit`, so a commit pushed after the check is never merged. It does not use GitHub's native
  auto-merge, which anyone with write access could leave enabled on a pull request.
- **A verdict is only as fresh as the `main` it read.** A slow check could approve a change after `main` removed its
  author from a listing's maintainers, or changed `reviewed.toml`. So the Merge workflow asks GitHub where `main` is
  now, and merges nothing when it moved past the commit the check read. It does not re-run the check, which would read
  the same commit again: the pull request waits for its next check, which runs when its author pushes to it, or for
  the maintainer.
- **Build the index** runs only on `main`, after merges, by hand or on a schedule. The job that writes the `index`
  branch never runs cuilo or any downloaded code; it only commits the artifact through the GitHub API.
- Every action is pinned by commit SHA, every job asks for the least permissions it needs, and the deploy hook lives in
  the `cuilo-dev` environment, available only to `main` and only to the job that calls it.

**An outage cannot empty the directory.** `cuilo directory index` writes nothing when a download failed in a way that
may pass later, so the last good index stays published.

### What remains

- **Reviewed is not an audit of every version.** The maintainer reviews a listing and its publisher; later versions
  signed by the same key keep the tier. A publisher who turns malicious, or whose key leaks, can ship a bad version
  until the listing is removed or the key revoked. Removing a listing is how the directory revokes it: users' cuilo
  stops verifying the pack with that key once it reads the new index, within an hour, or a week when offline.
- **Signed means checked, not safe.** A pack that merges on its own passed automatic checks only. That is why agents and
  scripts get Reviewed packs unless they ask.
- **Ownership checks trust GitHub.** A taken-over GitHub account or organization can list or change packs in its
  namespace, within the key rules above.
- **Races.** Two pull requests that add the same name at the same time can both pass their checks; the index then
  leaves both out until the maintainer resolves it. The Merge workflow compares `main` with the checked commit just
  before it merges, but GitHub's merge API pins only the head commit, so a change to `main` in the seconds between that
  comparison and the merge is not caught.
- **Everything rests on cuilo's release key, GitHub and the maintainer's account.** Protect the maintainer account with
  a hardware security key, and review every change to the workflows, CODEOWNERS and `reviewed.toml` closely.
