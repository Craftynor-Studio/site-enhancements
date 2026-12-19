# Publishing a source

Requires Node.js 20 or newer; no dependencies to install.

1. Copy this repository or use it as a template. Keep the MIT license notice.
2. Copy the relevant example site folder from `examples/source/` into `enhancements/` or `ad-filters/` (create the folder if it is absent), then replace `example.com`, hosts, metadata, and code with your site. Each package lives in `<site>/enhancement.json` or `<site>/filter.json`, where `<site>` is the site's canonical DNS domain.
3. Leave `mapping.json` empty for independent parts, or declare the relationships described in [relationships and choices](relationships.md).
4. Increase `source.json`'s `revision` for every release, including removals. Increase each changed package's `version`.
5. Run `npm test` and `npm run check`.
6. Create your own P-256 signing key outside the repository, for example `openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out /private/source.pem`.
7. Run `npm run build -- /private/source.pem`. Only public artifacts are written into the repository.
8. Run `npm run verify`, then commit the packages, mapping, generated catalog, signature, and public key together. Publish them through raw HTTPS. Give consumers the source folder URL and public key through a trusted channel.

Never publish a private key. A copied source needs its publisher's own key. Consumers pin the expected key; downloading `public-key.txt` from an untrusted source is not sufficient authentication. Updating or removing a source must not silently replace its pinned key.

The two package paths are independent. A filters-only repository can omit `enhancements/`; an enhancements-only repository can omit `ad-filters/`. No relationship is implied by sharing a site name. Examples live outside the package folders and are never shipped by default.
