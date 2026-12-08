# Security policy

## Supported versions

Bob is experimental. Security fixes go into the `main` branch and the next release.

## Reporting a vulnerability

Please do not report security problems in public issues.

Report them privately through [GitHub Security Advisories](https://github.com/thekzbn/bob/security/advisories/new). If that does not work for you, email [thekzbn@proton.me](mailto:thekzbn@proton.me).

Include:

1. What the problem is and what someone could do with it.
2. The smallest `.bob` file or command that reproduces it.
3. Your operating system, and whether you built from source or used a release binary.
4. A suggested fix, if you have one.

I aim to acknowledge reports within 48 hours and to send an assessment within 5 business days. Once a fix ships, I publish an advisory crediting you, unless you would rather stay anonymous.

## Scope

- **The compiler.** Memory-safety bugs (buffer overflows, out-of-bounds reads, use-after-free) triggered by a `.bob` file, and writing files outside the requested output path.
- **Generated output.** Cases where Bob turns text that should be inert, such as a string literal, into executable HTML or JavaScript.
- **Distribution.** The release workflow and the npm wrapper in `npm/`, including how it picks and runs the platform binary.

Out of scope: JavaScript you write yourself through Bob's interop features, and generated element IDs used as secrets. The README already says generated IDs are not security tokens.
