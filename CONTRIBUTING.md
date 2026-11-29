# List a pack

Thank you for sharing a pack. A listing is one small file; the pack itself stays where you host it. The full guide,
with the tiers and how cuilo loads a listed pack, is at [cuilo.dev/packs/directory](https://cuilo.dev/packs/directory/).

## Before you list

- The pack loads and builds: `cuilo pack build` passes, so every piece renders in every variant with example inputs.
- Every release is signed: build with `cuilo pack build --sign <key>`. The directory refuses unsigned versions, and
  cuilo pins your key in every project that adds the pack, so keep your secret key safe.
- `pack.toml` has a `description` and a `license`, an SPDX expression such as `MIT`.
- The pack's name is not taken by another listing, and is not `ui` or `backend`.
- Descriptions are plain text: at most 300 characters, and no `<` before a letter, `/`, `!` or `?`. This holds for the
  listing and for the descriptions in your `pack.toml` and `piece.toml` files.

## The easy way

```sh
cuilo pack publish --list
```

After it creates your GitHub Release, cuilo forks this repository if you have no fork yet, commits your listing to a
branch of it and opens the pull request, with `gh`. It shows the listing before it asks.

## By hand

Fork this repository and add `listings/<namespace>/<name>.toml`, where `<namespace>` is the GitHub user or
organization that publishes the pack, in lowercase, and `<name>` is the pack's `name` in `pack.toml`:

```toml
#:schema https://cuilo.dev/schemas/latest/listing.schema.json
schema_version = 1
namespace = "acme"
name = "acme-ui"
description = "Cards and forms for Svelte and React."
homepage = "https://github.com/acme/packs"
license = "MIT"
maintainers = ["acme-dev"]
signer = "RWR+JpQWOsDdh5jvVZ1TNX7cY4B1DD82g6Nzhk1Jlfw8/hXu6g40gZce"

[source]
github = "acme/packs"
```

| Field            | What to write                                                                                                                                          |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `namespace`      | Your GitHub user or organization, in lowercase; the owner of the source's repository.                                                                  |
| `name`           | The pack's `name` in `pack.toml`.                                                                                                                      |
| `description`    | One line about the pack.                                                                                                                               |
| `homepage`       | Optional; an `https://` URL.                                                                                                                           |
| `license`        | The same SPDX expression as `license` in `pack.toml`.                                                                                                  |
| `maintainers`    | 1 to 10 GitHub logins who may change the listing without a review.                                                                                     |
| `signer`         | Your minisign public key, the line starting with `RW` in the `.pub` file `cuilo pack keygen` wrote.                                                    |
| `source.github`  | `owner/repo`: every version tag gets the release tarball and `.minisig` `cuilo pack publish` uploads. Add `folder = "packs/ui"` for a pack in a folder. |
| `source.tarballs`| Instead of `github`: `https://` tarballs, one per version, each with its signature at the same URL plus `.minisig`.                                     |

The [listing reference](https://cuilo.dev/reference/directory-listing/) describes every field.

## What merges on its own

The **Check listings** workflow verifies every version a listing points to: its signature by `signer` and no other key,
its name and license, and that it loads and renders as a pack. Then:

- A **new listing** merges on its own when you are one of its `maintainers`, you are the GitHub owner of the source or
  a public member of that organization, and `namespace` is that owner. Make your organization membership public, or
  the maintainer reviews it.
- A **change** merges on its own when one of the maintainers the listing already names makes it and `signer` stays the
  same. Adding a tarball for a new release is such a change; a listing with a `github` source needs none, as the
  directory picks up new tags once a day.
- **Removing** your listing merges on its own when one of its maintainers does it.
- Anything else waits for the maintainer: a new key, a change by someone else, a source off GitHub, or a file outside
  `listings/`.
- Open the pull request from a branch of your own fork, as `cuilo pack publish --list` does. One from a branch in
  someone else's repository waits for the maintainer, since whoever controls that repository could push to it after
  the check.
- If `main` changes while the check runs, nothing merges on its own, since the check read an older `main`. Push to
  your branch again to run a new check; an empty commit will do.

A pack that merges on its own is **Signed, not reviewed**. To ask for **Reviewed**, open an issue after your listing
merges; the maintainer reviews the listing, its publisher and the pack, and adds it to `reviewed.toml`.

To see what the check will say, run `cuilo directory check listings/<namespace>/<name>.toml` in a checkout of your
fork.

## Changing your key

If your key leaked or you lost it, open a pull request that changes `signer` and explain why; the maintainer reviews
it. Projects that pinned the old key refuse versions signed by the new one until their owners agree to the change, and
a Reviewed pack is Signed until it is reviewed again. To stop a leaked key at once, also ask for it to be revoked.
