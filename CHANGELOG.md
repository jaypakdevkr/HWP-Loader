# Changelog

All notable changes to this project will be documented in this file.

The format is based on Keep a Changelog and this project follows SemVer.

## [1.0.0] - Unreleased

First stable release. There are no usage or behavior changes from 0.2.1:
code that works with 0.2.1 works unchanged with 1.0.0.

### Changed

- Declare the package stable (`Development Status :: 5 - Production/Stable`).
- Document the public API kept backward compatible throughout 1.x: `HwpHwpxLoader`,
  `HwpHwpxDirectoryLoader`, `HwpHwpxLoaderError`, their constructor options, and the
  document metadata keys (README "1.x에서 지키는 것" / "Stable in 1.x").
- Document the dependency version policy. `hwp-hwpx-parser` stays pinned to `==1.0.0`
  because the loader uses its internal APIs; parser upgrades ship as 1.x releases only
  if the documented contract holds, otherwise as 2.0.0.
- Clarify in the README that the `[distribution]` extra is an optional install for
  distribution HWP documents and that it installs `pyhwp` (AGPLv3+).
- Remove version pins from README install commands.
- Fix the README compatibility note, which listed `hwp-hwpx-parser>=1.0.0,<2.0.0`
  instead of the actual `==1.0.0` pin.
- Add a mypy override for the untyped `hwp_hwpx_parser` and `hwp5` modules.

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
