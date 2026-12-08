# Contributing to Bob

Bob started as a side project because I was bored and wanted to try making an esolang for the web. Contributions are welcome, but please read this first.

## What I would welcome

- **Compiler bugs.** A `.bob` file that crashes the compiler or produces broken HTML, CSS or JavaScript. Include the smallest file that shows the problem.
- **Docs fixes.** Anything in the [syntax reference](docs/SYNTAX_REFERENCE.md) or the guides that does not match what the compiler does.
- **Portability fixes.** Problems building with GCC or Clang on macOS, Linux or Windows.
- **Tests** for behaviour that is not covered yet.

## What I am unlikely to accept

- Changes that break existing Bob syntax, generated ID stability or nesting semantics without a discussion first.
- New dependencies in the compiler. It stays plain C11.
- Big new language features without an issue first. Open one so we can talk about the syntax before you build it.

## Setup

You need a C compiler (GCC or Clang) and `make`.

```sh
git clone https://github.com/thekzbn/bob.git
cd bob
make
make test
```

The Makefile names the compiler `bobc.exe` on every platform.

## How to contribute

1. Fork the repository and create a branch such as `fix/nested-block-parse` or `feat/table-captions`.
2. Make your change, then run `make` and `make test`.
3. Compile at least one example from `examples/` and open the output in a browser.
4. Update the docs your change affects (see below).
5. Open a pull request using the template.

## Documentation

Every change updates the documentation it affects: the README, technical references, setup steps, the changelog and these agent instructions. If a change has no documentation impact, say so in the pull request and explain why. Do not make filler documentation edits to satisfy this rule.

Syntax changes update [docs/SYNTAX_REFERENCE.md](docs/SYNTAX_REFERENCE.md), and deliberate design choices go in [docs/AMBIGUITIES_AND_DECISIONS.md](docs/AMBIGUITIES_AND_DECISIONS.md). User-facing changes get an entry under `Unreleased` in [CHANGELOG.md](CHANGELOG.md). Write everything following [WRITING.md](WRITING.md).

## Commit and pull request format

Every commit and pull request uses this format:

```text
<type>(<scope>): <short outcome summary>

Why this change was made:
<One or two paragraphs: the problem, root cause or request, and what the change achieves for the user or the project.>

Changes made:
<One sentence on the approach.>
- <What changed and why> ([+] path/to/added-file)
- <What changed and why> ([:] path/to/changed-file)
- <What changed and why> ([-] path/to/removed-file)
```

`[+]` marks an added file, `[:]` a changed file and `[-]` a removed file. Each item says what changed and why, not just the path.

Types: `feat` (new capability), `fix` (bug fix), `docs` (documentation only), `style` (visual or formatting changes with no behaviour change), `refactor` (code changes with no behaviour change), `test` (tests only), `ci` (workflows and automation), `chore` (tooling and maintenance).

Pull requests use the same headings, plus a **Verification** section that lists exactly what was run and what was checked by hand.

## Issues

Open a GitHub issue for bugs, questions or ideas. Report security problems privately as described in [SECURITY.md](SECURITY.md).

## Licence

By contributing, you agree that your contributions are licensed under the [GNU Affero General Public License v3.0](LICENSE).
