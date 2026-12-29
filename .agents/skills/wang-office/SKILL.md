---
name: wang-office
description: "Read and build minimal OOXML DOCX/XLSX/PPTX documents in Wang."
---

<!-- wang-library-agent-skill:v1 -->
# wang-office

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-office`, manifest version `0.7.0`, entry `src/lib.wang`.
- Source revision: `6cff092f74d05dfcbcfb02f909447cfdb7c4e4c6` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: archive, bytes, wjson. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `office = { git = "https://github.com/neko233-com/wang-office", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import office;`. Do not silently update an existing lock.

## Choose the API

`Docx`, `DocxText`, `Xlsx`, `XlsxTsv`, `Pptx`, `PptxText`

- Choose format-specific APIs, preserve original files, and validate a small synthetic roundtrip. Inspect archive/worksheet/formula capabilities before use.

- `CellAt` returns an owned snapshot. Check `Ok` for a missing sheet or cell. Editing the snapshot leaves the workbook unchanged.

## Boundaries

- Minimal OOXML subset, not full Office rendering/format fidelity or safe extraction of arbitrary embedded content.

## Local validation

- The archive, bytes and wjson selectors track `main`. With an empty `WANG_HOME` or a lock that still selects the old archive release, run `wang get --update .` and review the six dependency revisions before testing. Use `wang get .` to reuse an initialized cache and matching lock.

- Start with `wang check .`; run only the affected existing test group(s): `tests/Office.test.wang`, `tests/Resources.test.wang`.
- Example from repo root: `wang test tests/Office.test.wang --strict -j 1` and `wang test tests/Office.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
