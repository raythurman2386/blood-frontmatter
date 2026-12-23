# frontmatter

Standalone Blood library package (`package.blood` + `.blood` files). Pure Blood with `caps: []`
and no runtime dependencies; `verify` is a test-only `.Blood` dependency.

- API and behavior: see `README.md` and doc comments in `frontmatter.blood`.
- Run `blood check`, `blood test .`, and `blood lint frontmatter` after edits.
- The package mirrors Muninn's Rust `crates/muninn-core/src/frontmatter.rs`; keep their test
  cases aligned (`frontmatter_tests.blood` is the parity suite).
- Package name is intentionally top-level `frontmatter` (Blood rejects `md.frontmatter` beside the
  official `md` package; external packages cannot nest under it).
- For full YAML, use a dedicated YAML package; this reader is deliberately flat and read-only.
