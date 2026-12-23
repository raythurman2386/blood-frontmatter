# Changelog

## 0.1.0

Initial release.

- `Frontmatter.parse` / `parse` for leading flat frontmatter with `key: value` scalars, quoted
  values, `- item` lists, `[a, b]` flow lists, comments, CRLF and UTF-8 BOM.
- `FrontmatterValue.Text(str)` / `FrontmatterValue.List(Vec<str>)`.
- Getters `get`, `entries`, `text`, `list`, `len`, `is_empty`, and exact `body_start` offsets.
- Behavior ported from Muninn's Rust `frontmatter` module, including thematic-break guard,
  nested-map ignoring, duplicate-key first-wins `get`, and quote/escape/comment edge cases.
- 13 behavior tests + 3 shrinking `verify.property` tests.
