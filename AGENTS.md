# AGENTS.md

Instructions for AI agents and contributors working on Bob. `CLAUDE.md` imports this file, so edit this one only.

## What this project is

Bob is an esoteric language for the web. Its compiler, written in C11 with no dependencies, turns `.bob` files into one standalone HTML file or split HTML, CSS and JavaScript. An npm wrapper (`npm/`) ships prebuilt binaries for macOS, Linux and Windows.

## Documentation rule

Every change updates the documentation it affects: the README, technical references, setup steps, the changelog and these agent instructions. If a change has no documentation impact, say so in the pull request and explain why. Do not make filler documentation edits to satisfy this rule.

The language reference is [docs/SYNTAX_REFERENCE.md](docs/SYNTAX_REFERENCE.md); any syntax change updates it in the same pull request. The HTML guides in `docs/` (`getting_started_guide.html` and `architecture_and_design_system.html`) are their own source, so edit them directly when behaviour they describe changes.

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

## Writing rules

Follow [WRITING.md](WRITING.md) for all prose: docs, commit messages, pull requests and generated starter files. Never use em dashes, in code or documentation.

## Design and development principles

- Preserve established Bob syntax, ID generator stability and nesting semantics. Record any deliberate change in [docs/AMBIGUITIES_AND_DECISIONS.md](docs/AMBIGUITIES_AND_DECISIONS.md).
- Keep the compiler dependency-free C11 that builds with GCC and Clang.
- In generated pages and docs: no top navigation bars, 1px subtle borders, and `#1e90ff` (Dodger Blue) as the primary accent colour.

## How to verify a change

```sh
make
make test
```

Then compile at least one example and open it in a browser:

```sh
mkdir -p dist
./bobc.exe examples/interactive_greeting.bob -o dist/index.html
```

## Repository and release safety

- Work on a branch and deliver through a pull request. Do not commit directly to `main`.
- Do not force-push or rewrite history that has already been pushed.
- Do not change repository visibility or create duplicate repositories.
- Do not deploy, publish a release or announce a launch without the owner's explicit approval.
- Follow [RELEASING.md](RELEASING.md) for tags and npm publishing. Never move or reuse a published tag.
