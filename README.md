# Awesome Rattle [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of resources for [Rattle](https://github.com/anthropics/rattle), the Rust-like language for programs that are verified down to their x86 bytes, and AnTT, the proof assistant its contracts and proofs are written in.

> Community-maintained, not affiliated with Anthropic. Rattle is a research preview: not maintained, not accepting contributions, and not security audited. Nothing here makes it production-ready.

Contributions welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## Contents

- [Official](#official)
- [Learning](#learning)
- [Demos](#demos)
- [Editor support](#editor-support)
- [Development environments](#development-environments)
- [AI tools](#ai-tools)
- [Articles](#articles)
- [Background](#background)

## Official

- [anthropics/rattle](https://github.com/anthropics/rattle) - The repository: the compiler, AnTT, the x86 model, examples and skills. Apache 2.0.
- [Threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) - What a verified Rattle program trusts, and the known holes. Read it before relying on any proof. ([details](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL_DETAILS.md))
- [AnTT's soundness ledger](https://github.com/anthropics/rattle/blob/main/antt/docs/soundness-ledger.md) - The proof checker's trusted base and what is known about it.

## Learning

- [Building from source](https://github.com/anthropics/rattle/blob/main/rattle/README.md#building-from-source) - Bootstrapping the compiler. It takes 4 to 6 hours on 12 cores and 32 GiB.
- [A guide to Rattle](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md) - Start here: contracts, proofs, linear types, and what's missing.
- [Rattle reference](https://github.com/anthropics/rattle/blob/main/rattle/docs/REFERENCE.md) - The detailed rules and edge cases.
- [Proving by hand](https://github.com/anthropics/rattle/blob/main/rattle/docs/BY_HAND.md) - Separation logic proofs for raw pointers and unsafe code.
- [Macros](https://github.com/anthropics/rattle/blob/main/rattle/docs/MACROS.md) - How macros work in Rattle.
- [Starting from Rust](https://github.com/anthropics/rattle/blob/main/rattle/tests/dialect/README.md) - The Rust dialect: safety proofs for ordinary Rust with no contracts.
- [Small verified programs](https://github.com/anthropics/rattle/blob/main/rattle/tests/programs/README.md) - The test programs, a good source of worked examples.
- [Using Rattle from your own Bazel module](https://github.com/anthropics/rattle/tree/main/rattle/tests/outside)
- [The standard library: core](https://github.com/anthropics/rattle/blob/main/rattle/library/core/README.md) and [std](https://github.com/anthropics/rattle/blob/main/rattle/library/std/README.md) - Including how to read a contract's notation.
- [Inline assembly](https://github.com/anthropics/rattle/blob/main/rattle/logic/assembly/README.md) - `asm fn`: machine code proved against its contract.
- [The AnTT primer](https://github.com/anthropics/rattle/blob/main/antt/docs/primer.md) - AnTT for people who know Lean, Agda or Rocq. ([surface syntax](https://github.com/anthropics/rattle/blob/main/antt/docs/surface-syntax.md))
- [The bootstrap](https://github.com/anthropics/rattle/blob/main/rattle/bootstrap/README.md) - Each stage of building the compiler, and what each one trusts.

## Demos

- [A verified compiler](https://github.com/anthropics/rattle/blob/main/rattle/examples/exprc/README.md) - From a small expression language to x86 executables, with a one-line theorem.
- [A verified zlib](https://github.com/anthropics/rattle/blob/main/rattle/examples/zlib/README.md) - Three implementations of one 500-line spec, including proved AVX-512 assembly.
- [A verified ray tracer](https://github.com/anthropics/rattle/blob/main/rattle/examples/ray_tracer/README.md) - Proved from the physics over the reals down to floating point, SIMD and threads.
- [Mathlib in AnTT](https://github.com/anthropics/rattle/blob/main/antt/mathlib/README.md) - Nearly all of Lean's Mathlib, translated and checked.
- [Linux on the x86 model](https://github.com/anthropics/rattle/blob/main/x86-model/x86-examples/README.md) - Linux boots on the formal processor model, and GCC, Python and Doom run on it.
- [A verified compiler in Lean](https://github.com/anthropics/rattle/blob/main/x86-model/x86-demo/README.md) - The Lean counterpart of the Rattle compiler demo.

## Editor support

- [rattle-vscode](https://github.com/fakhrul62/rattle-vscode) - VS Code extension for `.rt` and `.antt`: contracts highlighted as AnTT, snippets, and AnTT's language server for errors and goals as you type.
- [tree-sitter-rattle](https://github.com/fakhrul62/tree-sitter-rattle) - tree-sitter grammar for Neovim, Helix and others. Parses 99.97% of the valid `.rt` files in the repository, and hands clauses to tree-sitter-antt. [Try it in the browser](https://fakhrul62.github.io/tree-sitter-rattle/).
- [AnTT's TextMate grammar](https://github.com/anthropics/rattle/blob/main/antt/editors/antt.tmLanguage.json) - Official.
- [tree-sitter-antt](https://github.com/anthropics/rattle/tree/main/antt/editors/tree-sitter) - Official.
- [The Rattle formatter](https://github.com/anthropics/rattle/blob/main/rattle/tools/format/README.md) - Official.

## Development environments

- [rattle-dev](https://github.com/fakhrul62/rattle-dev) - Prebuilt AnTT (`antt` and `antt-core`, built in public CI with attestations), plus a Docker image and dev container for building and sharing the compiler.

## AI tools

- [Rattle and AnTT skills](https://github.com/anthropics/rattle/tree/main/skills) - Official Agent Skills for writing Rattle code and AnTT proofs.
- [rattle-claude-plugin](https://github.com/fakhrul62/rattle-claude-plugin) - The official skills packaged as a Claude Code plugin, with a skill that finds the checkout they need.

## Articles

- [Anthropic's Rattle ships code with a machine-checked proof, and the job left for humans is writing the contract](https://www.i-scoop.eu/anthropic-rattle/) - i-SCOOP.
- [Anthropic releases Rattle for verified AI code, and a researcher finds three parser bugs in a day](https://i10x.ai/news/anthropic-rattle-verified-programming-language-three-parser-bugs) - i10x.
- [What is Rattle? Anthropic's new Rust-like language for AI-written code](https://claudefolio.com/blog/what-is-rattle-anthropic-rust-like-language) - Claudefolio.

## Background

- [Rattle's related work](https://github.com/anthropics/rattle/blob/main/rattle/RELATED_WORK.md) - The papers and projects Rattle builds on: RustBelt, Iris, CompCert, MiniRust and more.
- [AnTT's sources](https://github.com/anthropics/rattle/blob/main/antt/docs/sources.md) - Where AnTT's type theory and libraries come from.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this list.
