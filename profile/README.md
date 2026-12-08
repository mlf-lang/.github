# MLF

<p>
  <a href="https://github.com/mlf-lang/mlf"><img src="https://img.shields.io/badge/Repository-mlf--lang%2Fmlf-786042?style=flat-square&labelColor=1c2128" alt="mlf-lang/mlf"></a>
  <a href="https://github.com/mlf-lang/mlf/releases"><img src="https://img.shields.io/badge/Releases-Developer_Preview-2d4561?style=flat-square&labelColor=1c2128" alt="Releases"></a>
  <a href="https://github.com/mlf-lang/mlf/blob/main/docs/reference.md"><img src="https://img.shields.io/badge/Docs-Language_Reference-2b504e?style=flat-square&labelColor=1c2128" alt="Documentation"></a>
  <a href="https://github.com/orgs/mlf-lang/discussions"><img src="https://img.shields.io/badge/Community-Discussions-52456b?style=flat-square&labelColor=1c2128" alt="Discussions"></a>
  <a href="https://github.com/mlf-lang/mlf/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-BSD--3--Clause-3f4854?style=flat-square&labelColor=1c2128" alt="BSD-3-Clause License"></a>
</p>

**MLF** is a functional programming language bringing **graphical second-order polymorphism** (Didier Rémy & Boris Yakobowski, 2008) to a **Haskell 2010 surface baseline**, with a self-hosting native compiler and crate package toolchain.

By representing polymorphic types and binding bounds as directed acyclic graphs rather than syntax trees, MLF preserves principal type inference for unannotated Hindley–Milner programs while supporting first-class, impredicative System F polymorphism with minimal local annotations.

```text
eMLF Source ──▶ Graphical Inference & Classes ──▶ Checked xMLF ──▶ LLVM & C11
```

## Toolchain

All core language components are developed openly in **[`mlf-lang/mlf`](https://github.com/mlf-lang/mlf)** and verified to a native LLVM self-hosting fixed point across **macOS ARM64**, **Linux x64**, and **Windows x64**:

- **`emlf`** — The self-hosting MLF compiler, standalone `xMLF` type checker, interpreter, and LLVM native code generator, written in MLF.
- **`mlfpkg`** — The native crate package manager, written in MLF, featuring deterministic SCC declaration inference, `.mlfci` / `.mlfco` crate interface and object artifacts, content-addressed build caching, and integrated test orchestration.
- **Standard libraries & conformance suites** — Standard prelude, algebraic data types, multi-parameter type classes, `IO`, cooperative typed fibers (`Async.Task`), independent Algorithm W and Figure 12 impredicativity oracles, and native benchmark suites.

## Community & Status

MLF is under active development (BSD 3-Clause). Pre-1.0 developer-preview releases are published at [`mlf-lang/mlf/releases`](https://github.com/mlf-lang/mlf/releases); `mlfpkg` currently resolves local source dependencies and pinned checked release artifacts while a public package registry remains future work.

Join **[GitHub Discussions](https://github.com/orgs/mlf-lang/discussions)** for language design ideas, type-inference questions, and toolchain feedback.
