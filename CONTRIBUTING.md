# Contributing a threat pack

Packs are data, never code. A contribution is a new or updated pack YAML
plus its detection tests, with every fixed version traced to the vendor's own
advisory or changelog.

## Propose a threat

Ideas go in the
[threat pack ideas discussion](https://github.com/john-c-houser-tech/compromise-checker/discussions)
on the main repository, or open an issue here. A threat only gets a pack if
it is being exploited and leaves signs on a server that Compromise Checker
can see; a candidate that fails either test is turned down however serious it
is. See
[which threats get a pack](https://github.com/john-c-houser-tech/compromise-checker/blob/main/docs/packs.md#which-threats-get-a-pack).

## Submitting

1. Fork this repository.
2. Add `packs/<id>/PACK.yaml` (and its signature is added by the maintainer).
3. Check it locally: `checker packs check packs/<id>/PACK.yaml`.
4. Open a pull request describing the threat, its source URLs, and how you
   verified each fixed version.

## Review and signing

NouriLoop LLC checks every version and date against the vendor's own page,
reviews the detections against a throwaway server, and signs the release.
Signing is done by hand with a key kept offline, so there is a queue; no
SLA is given, but each PR gets a reply. Sponsors of a pack are credited in
the packs repository and in the release notes.

The drafter can do most of the mechanical work (versions, third-party builds,
detections scaffolding):
[compromise-checker-pack-drafter](https://github.com/john-c-houser-tech/compromise-checker-pack-drafter).