# Compromise Checker threat packs

Threat packs for [Compromise Checker](https://github.com/john-c-houser-tech/compromise-checker):
signed, dated files that teach the tool about one attack seen in the wild, so
it can judge whether a server was broken into that way. A pack says which
signs of the attack to look for, when a server was open to it (which package
versions are vulnerable on each Linux release, from the vendors' own
advisories), and which settings mitigate it. A pack is data, never code:
nothing in it is run.

Compromise Checker answers one question: has this server been broken into? It
isn't a vulnerability scanner or a patching tool. So since 2026-11-10 a threat
gets a pack only if it is being exploited and leaves signs on a server that
the tool can see ([which threats get a pack](https://github.com/john-c-houser-tech/compromise-checker/blob/main/docs/packs.md#which-threats-get-a-pack)).

Released by NouriLoop LLC under [CC BY 4.0](LICENSE).

## Getting them

```
checker packs pull
```

downloads the index and any newer packs from this repository over HTTPS,
and checks every signature before anything is kept. `checker analyze --all`
then applies them to the evidence already collected.

Air-gapped sites copy the files across and add them by hand:

```
checker packs keys add keys.yaml        # a newer key list, if there is one
checker packs add packs/<id>/PACK.yaml  # reads PACK.yaml.minisig beside it
```

## What is here

| File | What it is | Signed by |
|---|---|---|
| `keys.yaml` | the pack keys trusted now, and any revoked | the root key |
| `index.yaml` | each pack's current version and SHA-256 hash, and any withdrawn | a pack key |
| `packs/<id>/PACK.yaml` | one pack, its current version | a pack key |

Each file's signature is beside it, as `<file>.minisig`.

## Checking a signature yourself

The tool checks every signature itself. To check one by hand, use
[minisign](https://jedisct1.github.io/minisign/) with the public key that
signed it:

```
minisign -V -P <root public key> -m keys.yaml
minisign -V -P <pack public key> -m packs/<id>/PACK.yaml
```

- **The root public key** (key id `93AB05572B87296E`) ships inside the tool.
  It is also published at
  [nouriloop.com/keys/compromise-checker-root.pub](https://nouriloop.com/keys/compromise-checker-root.pub),
  so it can be checked from two independent places.
- **The pack public keys** are listed in `keys.yaml`.

## How releases work

- **Signing:** releases are signed by hand, offline. No key is held by CI
  or by any server.
- **The index:** `index.yaml` carries a serial number that only goes up,
  so an older index can't be swapped in. It is signed again at least once
  a month, even when nothing has changed. If `checker packs pull` reports
  an index more than 30 days old, the copy you are reading from may have
  stopped updating.
- **Replacing a pack:** a pack is replaced by a newer version, never
  changed in place.
- **Withdrawing a pack:** a pack that turns out to be wrong is listed
  under `withdrawn` in the index, and the next pull retires it.
- **Replacing a key:** a pack key that leaks or is lost is revoked by a
  new `keys.yaml`, without a new release of the tool.

## Packs currently published

Six signed packs ship in this repository. Each has its own directory under
`packs/`, with the signed `PACK.yaml` beside its `.minisig`. Most new packs
arrive through the
[compromise-checker-pack-drafter](https://github.com/john-c-houser-tech/compromise-checker-pack-drafter)
and are reviewed, checked against vendor advisories, and signed by hand.

| Pack | Version | This version released | What it covers |
|---|---|---|---|
| `apache-2024-07` | 2 | 2026-12-26 | Apache HTTP Server mod_rewrite flaw that can run or expose scripts (CVE-2024-38474) |
| `brotli-2026-10` | 3 | 2026-12-26 | Google Brotli decoder out-of-bounds write (CVE-2026-111497) |
| `ca-certificates-2026-10` | 4 | 2026-12-26 | Compromised eMudhra intermediate CAs trusted by the system CA store |
| `dotnet-2026-10` | 3 | 2026-12-26 | ASP.NET Core (Kestrel) HTTP request smuggling |
| `php2shell-2026-10` | 5 | 2026-12-26 | PHP2Shell remote code execution (CVE-2026-109618, CVE-2026-109619) |
| `redcap-2026-09` | 2 | 2026-12-12 | REDCap unauthenticated RCE through survey passthrough routing (CVE-2026-90817) |

The versions of 2026-12-26 also judge Arch's packages, and need Compromise
Checker 0.3.10 or later. Earlier checkers keep the versions they have.

Dates are UTC, when the version reached `main`. A pack's own `published` field
is when its first version came out.

See the live [index](index.yaml) for hashes and the current serial number.
`checker packs pull` is how a machine gets them.

## Contributing

Pull requests are welcome. NouriLoop LLC reviews each one, checks every
version and date against the vendor's own page, and signs the release.
Please give each fixed version's source (the vendor's advisory or
changelog) in the pack. A pack is checked exactly as the tool reads it:

```
checker packs check PACK.yaml
```
