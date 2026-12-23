# Changelog

## 0.2.0 (2026-12-14)

### Fixed

- RFC 4180 quoting. A comma-delimited value that contains the delimiter, a quote or an embedded newline no longer corrupts columns on read or write. The parser and the streaming parser share one tokenizer, and quoting state is kept across stream chunks.

### Added

- `schema.quote` for the stringifier: `'auto'` (default), `'always'` or `'never'`.
- MIT `LICENSE` file.

Published from GitHub Actions with npm provenance.

## 0.1.2 (2026-02-21)

- Fixed the `repository` URL in `package.json` and updated the README to the scoped package name.

## 0.1.1 (2026-02-21)

- `parseStream` handles string chunks, such as those from `Readable.from()`.

## 0.1.0 (2026-02-21)

- First release as `@faizkhairi/flatfile-js`: schema-first parser, streaming parser and stringifier for pipe, comma and tab delimited files, with type coercion and validation.
