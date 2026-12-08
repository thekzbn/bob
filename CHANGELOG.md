# Changelog

All notable user-facing changes to Bob are recorded here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] - not yet published

The `v0.1.0` tag was pushed on 2026-11-15, but both release runs were cancelled, so there is no GitHub Release and nothing on npm yet. See [RELEASING.md](RELEASING.md).

### Added

- A C11 compiler (`bobc`) that turns `.bob` files into one standalone HTML file (`-o`) or split `index.html`, `style.css` and `script.js` (`--split`).
- Elements with IDs, attributes, modifiers, inline sibling nesting and block nesting (`make-->` / `<--`).
- Page and all-element styling, reusable CSS classes and runtime class changes.
- Variables, arithmetic, conditionals, event handlers, input reading and text or visibility updates.
- SVG elements, tables and JavaScript interop (expressions, statements and multi-line blocks).
- Generated IDs for elements without a custom ID (experimental; see [docs/ID_GENERATOR.md](docs/ID_GENERATOR.md)).
- Document metadata and head links: `name:`, `css+:` and `favicon+:`.
- `bobc init [directory]` to create a starter project.
- An npm wrapper (`bob-lang`) with prebuilt binaries for macOS (arm64, x64), Linux (x64, arm64) and Windows (x64).
