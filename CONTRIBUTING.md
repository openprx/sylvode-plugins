# Publishing to the Sylvode plugin index

Every change is a pull request that the repository owner reviews and merges. CI runs
`sv-index check` on each PR; it has no secrets and cannot change the repository.

## Tools

Build `sv-pack` and `sv-index` from the public Sylvode repository:

```bash
cargo install --git https://github.com/openprx/sylvode --locked sv-package   # provides sv-pack
cargo install --git https://github.com/openprx/sylvode --locked sv-index
```

Use the revision pinned in `.github/workflows/pr.yml` (`--rev <commit>`) if you want exactly what
CI runs.

## 1. Create a signing key (once per publisher)

```bash
sv-pack keygen publisher.key publisher.pub     # prints: key_id ed25519:<32 hex>
```

`publisher.key` is the private key. It stays with you: never commit it, never attach it to a PR or
an issue, keep a backup. `publisher.pub` is the public key (base64url) and is safe to publish. If
the private key leaks, ask for a revocation immediately (see below).

## 2. Register the publisher

Open a PR that adds `publishers/<id>.json`. `<id>` matches `^[a-z0-9][a-z0-9-]{0,38}$`; `sv` is
reserved.

```json
{"schema": "sv.plugin-index.publisher.v1", "id": "acme", "name": {"en": "Acme Labs"},
 "homepage": "https://acme.example", "maintainers": ["your-github-login"],
 "keys": [{"key_id": "ed25519:<32 hex>", "public_key": "<contents of publisher.pub>",
           "status": "active", "added_at": 1795000000}]}
```

- `maintainers` are the GitHub logins (1 to 10) allowed to open PRs for this publisher.
- `key_id` must be the id that `sv-pack keygen` printed for that public key.
- A key belongs to one publisher. A publisher has 1 to 8 keys.
- Then run `sv-index build .` and commit the updated `index.json`.

The owner checks that the publisher is who they claim to be. Expect questions.

## 3. Pack and host a version

```bash
sv-pack pack <package-dir> publisher.key acme-pricing-1.4.0.svpkg
```

Host the `.svpkg` at a stable `https` URL that you control: a GitHub release asset
(`https://github.com/<you>/<repo>/releases/download/v1.4.0/acme-pricing-1.4.0.svpkg`) fits. The
URL rules are: https, port 443, a DNS name (no IP address), no credentials, query or fragment, at
most 512 characters. Up to 3 redirects are followed, and each hop must obey the same rules. The
file is at most 32 MiB. Do not replace the bytes behind a published URL: the entry pins `size`
and `sha256`.

## 4. Add the plugin and version entry

```bash
sv-index entry acme-pricing-1.4.0.svpkg --url <https url of the file> > entry.json
```

Paste the printed object into `versions` of `plugins/<publisher>/<name>/plugin.json` (create the
file for a new plugin; the id is `<publisher>/<name>`). Then:

```bash
sv-index build .                         # regenerates index.json
sv-index check . --base-ref origin/main  # same validation CI runs, plus a download of new versions
```

Open the PR. Rules the check enforces:

- Versions are append-only and unique semver; `channels.latest` names a listed version.
- `sylvode` is a version range whose lowest version is not below the package's `sv.min`.
- `contents` is generated; do not edit it by hand. Real review reads the package itself.
- Category and labels must be declared in `index.json` `metadata`. To propose a new one, say so
  in the PR; the owner decides.
- Texts are i18n objects: `en` is required, at most 8 languages, NFC, trimmed, no control or
  bidirectional characters. Unknown members are refused, and so are duplicate member names.
- No symbolic links, no `.svpkg` or `.zip`, no file over 1 MiB.

### Image rules

- Paths are relative to the plugin directory. No URLs: every pixel must be in the reviewed PR.
- PNG, JPEG or WebP, detected by content and matching the file extension. No SVG.
- Icon: square, 64 to 512 px, at most 64 KiB.
- Screenshots: 0 to 8, each at most 1 MiB and 320 to 2560 px on each side, caption at most 140
  characters.

## 5. Later changes

Only the listed maintainers of a publisher may open PRs that touch that publisher's files. CI
decides this from the publisher file on the base branch, not from the PR's copy.

- **New version:** append it to `versions`, rebuild, PR.
- **Key rotation:** a PR adds a new `active` key to the publisher. It must come from a listed
  maintainer and is merged by the owner. Existing keys are never edited. Workspaces that pinned
  the old key see a "key change" prompt and the owner confirms the new fingerprint.
- **Key revocation:** a PR changes the key from `active` to `revoked` with `revoked_at` and
  `reason`. Sylvode servers that follow the index then make that key's packages not installable
  and disable their installations. This is final. Do it at once when a private key leaks, and say
  so in the PR; mention it to the owner out of band if you can. A listed version must not use a
  revoked key, so also move its status (below).
- **Yank:** set a version's `status` to `yanked` with a `status_reason`. It cannot be imported any
  more; copies already imported keep working, and the console shows a badge. Use it for a bad
  release, not a security problem.
- **Revoke a version:** set `status` to `revoked` with a `status_reason` for a security
  takedown. Imported copies become not installable and their installations are disabled.
- **Changing a URL:** allowed only when the bytes stay the same (`sha256` is re-checked).
- Nothing is ever deleted. A removal or a reordering of publishers, plugins or versions fails the
  check.

## Owner review

The owner reviews every PR and may ask for changes or refuse. Expect them to look at: who the
publisher is and whether the maintainer list is right; the texts and images for misleading
claims; the declared `contents` (requests, custom code, pages, layouts) against what the plugin
says it does; the package license and source repository; and whether the hosting URL is stable.
Keep PRs small: one publisher or one plugin version per PR.

## What CI does, and what it never does

`pr.yml` builds `sv-index` at a pinned Sylvode revision and runs `sv-index check` with the base
branch as the previous state and `--download changed`. It also checks that the PR author is a
maintainer of each publisher the PR touches. `nightly.yml` runs `--download all` and opens an
issue on a dead link or mismatch. The workflows never pass `--resolve` or `--ca-file` to
`sv-index` (they skip the public-address rule and add trust roots); do not suggest changes that
add them.
