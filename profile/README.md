# MLF

<p>
  <a href="https://mlf-lang.org"><img src="https://img.shields.io/badge/Website-mlf--lang.org-3b5978?style=flat-square&labelColor=1c2128" alt="mlf-lang.org"></a>
  <a href="https://github.com/mlf-lang/mlf"><img src="https://img.shields.io/badge/Repository-mlf--lang%2Fmlf-786042?style=flat-square&labelColor=1c2128" alt="mlf-lang/mlf"></a>
  <a href="https://github.com/mlf-lang/mlf/releases"><img src="https://img.shields.io/badge/Releases-Developer_Preview-2d4561?style=flat-square&labelColor=1c2128" alt="Releases"></a>
  <a href="https://github.com/mlf-lang/mlf/blob/main/docs/reference.md"><img src="https://img.shields.io/badge/Docs-Language_Reference-2b504e?style=flat-square&labelColor=1c2128" alt="Documentation"></a>
  <a href="https://mlf-lang.github.io/mlf-perf/"><img src="https://img.shields.io/badge/Benchmarks-mlf--perf-4a5d3a?style=flat-square&labelColor=1c2128" alt="mlf-perf Benchmarks"></a>
  <a href="https://github.com/orgs/mlf-lang/discussions"><img src="https://img.shields.io/badge/Community-Discussions-52456b?style=flat-square&labelColor=1c2128" alt="Discussions"></a>
  <a href="https://github.com/mlf-lang/mlf/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-BSD--3--Clause-3f4854?style=flat-square&labelColor=1c2128" alt="BSD-3-Clause License"></a>
</p>

**MLF** is a functional programming language bringing **graphical second-order polymorphism** (Le Botlan & Rémy, 2003; Rémy & Yakobowski, 2008) to a **Haskell 2010 surface baseline**, with a self-hosting native compiler, custom generational C11 runtime, and native crate package toolchain.

By representing polymorphic types and binding bounds as directed acyclic graphs rather than syntax trees, MLF preserves principal type inference for unannotated Hindley–Milner programs while supporting first-class, impredicative System F polymorphism with minimal local annotations.

```text
eMLF Source ──▶ Graphical Inference & Classes ──▶ Checked xMLF ──▶ mlf-ncg (Mach-O / ELF / COFF) or LLVM IR ──▶ Generational C11 Runtime
```

## Toolchain

All core language components are developed openly in **[`mlf-lang/mlf`](https://github.com/mlf-lang/mlf)** and verified to a native self-hosting fixed point across **macOS ARM64**, **Linux ARM64 & x86-64**, and **Windows x86-64**:

- **`emlf`** — The self-hosting MLF compiler, standalone `xMLF` core type checker, interpreter, built-in multi-target native code generator (`mlf-ncg` emitting ARM64 and x86-64 Mach-O, ELF, and COFF objects directly), and LLVM backend, paired with a custom generational C11 GC runtime (nursery + mark-and-sweep bitmap old generation).
- **`mlfpkg`** — The native crate package manager, written in MLF, featuring deterministic SCC declaration inference, binary crate artifacts, content-addressed build caching, and integrated test orchestration.
- **Libraries, conformance & performance telemetry** — Standard prelude, algebraic data types, multi-parameter type classes, `IO`, cooperative typed fibers (`Async.Task`), 197 oracle-backed test families (differential, metamorphic, fixed-point, and machine-IR verification), reference paper archive ([`mlf-lang/mlf-papers`](https://github.com/mlf-lang/mlf-papers)), and continuous Frozen-MLF vs. GHC performance tracking at **[`mlf-lang.github.io/mlf-perf`](https://mlf-lang.github.io/mlf-perf/)**.

## Community & Contact

MLF is under active development (BSD 3-Clause). Pre-1.0 developer-preview releases are published at [`mlf-lang/mlf/releases`](https://github.com/mlf-lang/mlf/releases).

- **Website**: [`mlf-lang.org`](https://mlf-lang.org)
- **Discussions**: [GitHub Discussions](https://github.com/orgs/mlf-lang/discussions)
- **Lead & Contact**: Patrick Wales ([@soulomoon](https://github.com/soulomoon)) · [`patrickwales@mlf-lang.org`](mailto:patrickwales@mlf-lang.org)
