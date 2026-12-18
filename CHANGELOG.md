# Changelog

All notable changes to this project will be documented in this file.

The format is based on Keep a Changelog and this project follows SemVer.

## [1.0.0] - Unreleased

No usage changes from 0.2.1. This release declares the package stable.

### Changed

- Mark the package as stable: version 1.0.0 and the
  `Development Status :: 5 - Production/Stable` classifier.
- Document what 1.x keeps stable in the README: the public API (`HwpHwpxLoader`,
  `HwpHwpxDirectoryLoader`, `HwpHwpxLoaderError`, `__version__`), both loaders'
  constructor options, and the metadata keys. Underscore names, the `parser_compat`
  module and the exact rendered string formats are not public API.
- Document the parser policy: `hwp-hwpx-parser` stays pinned to `==1.0.0`; a parser
  upgrade ships as a minor/patch release if the 1.x guarantees hold, otherwise as 2.0.0.
- Clarify in the README that the `distribution` extra is optional, only for distribution
  HWP documents, installs `pyhwp` (AGPLv3+) and `six`, and needs
  `distribution_backend="pyhwp"`. Fix the English README parser version to `==1.0.0`.
- Let mypy skip missing type information for `hwp_hwpx_parser` and `hwp5` only.

## [0.2.1] - 2026-10-16

### Fixed

- Serialize table `metadata["cells"]` as a JSON string so default HWP/HWPX elements
  can be split and stored in Chroma without filtering metadata. Cell coordinates,
  merged spans and text are preserved; consumers of `cells` should use `json.loads()`.
- Add Chroma storage and retrieval regression tests for split documents in both modes.

## [0.2.0] - 2026-10-15

### Fixed

- Detect distribution HWP files instead of silently indexing their compatibility notice.
- Close parser file handles after success, policy skips, errors, and generator closure.
- Extract tables once and honor `include_tables=False`, including table-only documents.
- Preserve HWP/HWPX cell coordinates and merged spans; expose `cells` in table metadata.
- Prevent cross-document image overwrites and ignore embedded filenames for output paths.
- Read HWPX sections in numeric order and avoid repeated nested tables.
- Align the package license classifier with the existing MIT LICENSE and fix repository URLs.

### Added

- Explicit `on_unsupported` policy and optional `distribution_backend="pyhwp"`.
  Install the `distribution` extra for this backend; pyhwp has its own AGPLv3+ license.
- Real-parser regression tests and release checks before publishing.

### Compatibility

- Parser is pinned to tested version 1.0.0 because adapters use its internal record APIs.
- Table text and image paths change; rebuild existing vector indexes after upgrading.
- `elements` groups body and top-level tables; it does not reconstruct page layout.

## [0.1.1] - 2026-02-17

### Changed

- Updated README with Korean-first usage guide and examples.
- Fixed hyperlink parsing for tuple/object/dict forms from parser results.
- Normalized `file_type` metadata to stable values (`hwp`, `hwpx`).
- Fixed CSV table rendering to respect `extract_options.table_delimiter`.
- Improved type-check compatibility and expanded tests for parser-realistic data shapes.

## [0.1.0] - 2026-02-17

### Added

- `HwpHwpxLoader` with `single` and `elements` modes.
- `HwpHwpxDirectoryLoader` with deterministic file ordering.
- Extraction toggles for tables, notes, memos, hyperlinks, and images.
- Error and policy handling for encrypted/invalid/parsing failures.
- Unit tests with parser reader mocking.
- Packaging metadata for PyPI and CI workflows.
