# Site Enhancements

## Introduction

An open format and reference toolkit for independent site enhancements and Enhanced Ad Filters. Any browser, extension, or other host can implement the format. Publishers can distribute either kind alone or both together.

This repository is a reusable starting point. Its published catalog intentionally contains no active site packages. Runnable examples live under `examples/source/` and are excluded from that catalog.

## Idea

A publisher keeps per-site packages in a Git repository, signs a catalog of their hashes with a P-256 key, and publishes it over raw HTTPS. A host pins the publisher's key, downloads and verifies every file, and only then runs the packages.

- **Enhancements:** page scripts for a site (`enhancements/<site>/enhancement.json`).
- **Enhanced Ad Filters:** filter scripts or lists for a site (`ad-filters/<site>/filter.json`).
- **Relationships:** optional `requires` / `suppresses` rules between the two kinds, local to one source and one site.

## Role

- **Use cases:** publish site fixes or ad filters for chosen sites; let a host offer per-site switches for them; remove all packages with an empty revision.
- **Owns:** the source format, package validation, relationship resolution, catalog building, signing and verification.
- **Does not own:** page injection, the filter engine, user controls, persistence or storage. Hosts supply these.

## Connections

The format does not depend on a particular application or service.

| Party | Contract |
| --- | --- |
| Publisher | Keeps `source.json` (name, increasing revision), packages, `mapping.json`, the generated `manifest.json`, detached `manifest.sig` and `public-key.txt`. Keeps the private key outside the repository. |
| Host | Pins the publisher key from a trusted channel, reads the source folder over HTTPS, verifies `manifest.sig` and every file hash, and commits a snapshot atomically. An unsigned or damaged update leaves the last verified snapshot usable. |

Implementing a host:

```js
import { loadSource, httpsReader } from './lib/loader.mjs';
const snapshot = await loadSource({
  read: httpsReader('https://raw.githubusercontent.com/OWNER/REPOSITORY/main/'),
  publicKey: pinnedPublisherKey,
  previous: savedRevisionAndDigest
});
// Atomically commit snapshot only after every file and relationship passes validation.
```

A valid empty revision removes old packages. Preserve user choices separately from cached packages. Do not execute source scripts until the publisher is trusted and all content has been verified. The full format is in the [specification](docs/specification.md).

## Structure

```text
source.json                         publisher name and increasing revision
enhancements/<site>/enhancement.json
enhancements/<site>/*.js
ad-filters/<site>/filter.json
ad-filters/<site>/*.js or *.txt
mapping.json                        optional relationships between local parts
manifest.json                       generated catalog and file hashes
manifest.sig                        detached signature
public-key.txt                      public verification key
lib/                                reference loader (loader.mjs) and validation (source.mjs)
examples/source/                    runnable example source, never shipped
docs/                               specification and guides
tests/                              toolkit tests
tools/                              release and verification
```

## Docs

- [Specification](docs/specification.md): the independent format and host API.
- [Publishing a source](docs/publishing.md): creating, signing and publishing.
- [Relationships and choices](docs/relationships.md): mapping rules and how hosts present choices.

## Tests

- `tests/source.test.mjs`: signed verification, empty revisions, hash/publisher/rollback rejection, mapping rules, suppression, packaging limits and the HTTPS reader, using `examples/source/`. Run `npm test`.

## Tools

- `tools/release.mjs`: `npm run check` validates the source; `npm run build -- <private-key.pem>` writes the catalog and signature.
- `tools/verify.mjs`: `npm run verify` checks the published catalog against `public-key.txt`.
- `.github/workflows/check.yml`: runs the checks in CI.

## License

MIT. Preserve licenses and attribution for any third-party code you add.
