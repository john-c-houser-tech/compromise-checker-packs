# AGENTS.md — Compromise Checker threat packs

Instructions for coding agents (OpenCode and others) working in this
repository. Read them before making changes.

## What this repository is

The signed threat packs Compromise Checker pulls (`checker packs pull`):
one directory per pack under `packs/<id>/`, each a `PACK.yaml` beside its
`.minisig`, plus `index.yaml` (each pack's current version and hash, and any
withdrawn) and `keys.yaml` (the pack keys trusted, and any revoked), each
signed. Packs are data, never code. CC BY 4.0.

**What is on `main` is published**: machines read the index and packs from
it. Merging into `main` is publishing.

## Where work goes

- A pack version gets its own branch from `dev`, `pack/<id>-v<N>`, with a pull
  request into `dev`; other changes use a descriptive branch name. The
  maintainer alone merges `dev` into `main`, which publishes. Never push to
  `main` or force-push.
- Stage files by name (`git add <path>`), never `git add -A` or `git add .`.
- If something is merged straight into `main`, merge `main` back into `dev`
  afterwards.
- Most packs are drafted with `compromise-checker-pack-drafter`, which writes
  a proposal into a clone of this repository. Its output is a draft for
  review, not a finished pack.

## Hard rules (do not break)

- **Only the maintainer signs.** Signing is by hand with keys kept offline.
  An agent never signs, never handles a key, and never writes or edits a
  `.minisig`, `index.yaml`'s signature or `keys.yaml`. An unsigned change to
  a signed file makes the file fail its check.
- **The scope rule.** A threat gets a pack only if it is being exploited and
  leaves signs on a server the checker can see (the checker's
  `docs/packs.md`, "Which threats get a pack"). A candidate that fails
  either test is turned down, however serious it is.
- **Every fixed version and date is traced** to the vendor's own advisory or
  changelog, with the source URL in the pack.
- **A pack is never changed in place.** A correction is a new version (the
  `version` field up by one), listed in a new index with a higher serial.
  A pack that turns out wrong is listed under `withdrawn`, never deleted.
- **The index's serial only goes up**, and the index is signed again at
  least once a month, even when nothing changed.
- **A pack needing a newer checker** (applications need 0.1.7 or later) is
  merged only after that checker release is out.

## Checking a pack

- There is no CI here. Validate every pack you add or change with the
  checker the pack is for: `checker packs check packs/<id>/PACK.yaml`.
- Detections are tried against a throwaway server before a pack is signed.
  Those runs cost money: only with the maintainer's approval, usually by the
  maintainer.
- When a pack is published, update the "Packs currently published" table in
  `README.md` (its version and the day it reached `main`, UTC).

## Decisions and reviews

- Whether a threat gets a pack, its bands and its wording are the
  maintainer's decisions. Ask, one question at a time, with a
  recommendation.
- Every pack pull request is reviewed before it's signed: each version and
  date against the vendor's page, and the detections against a server.
- A missed detection, or a way to hide from a pack, is reported privately
  through the checker's security advisories, never in a public issue or pull
  request.
