# Site Enhancements maintenance

Read [README.md](README.md) and the relevant document in `docs/` ([specification](docs/specification.md), [publishing](docs/publishing.md), [relationships](docs/relationships.md)).

Keep the format and toolkit independent of any particular host application or service; describe hosts and publishers generically. The published catalog stays free of active site packages unless a release deliberately adds them; examples stay in `examples/source/` and are never shipped.

Run `npm test`, `npm run check` and `npm run verify` for applicable changes. Increase `source.json` `revision` for every release, including removals, and each changed package's `version`. Commit packages, mapping, generated `manifest.json`, `manifest.sig` and `public-key.txt` together. Never commit, print or upload a private signing key; keep it outside the repository. Updating a source must not silently replace its pinned public key.

Keep the introduction, role and connections in README.md, topic documents in `docs/` (no README inside `docs/`, `tests/`, `tools/` or package folders), tests in `tests/` and release scripts in `tools/`. Preserve the MIT license and third-party attribution.

Repository owner: Craftynor-Studio. Author and committer must both use Craftynor-Studio <209887593+Craftynor-Studio@users.noreply.github.com>. Preserve identity hooks and verify origin before commits/pushes.
