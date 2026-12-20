# NEX Compiler & Toolchain Architecture

NEX is implemented as a std-only Rust workspace (Edition 2024, Rust 1.85+) with no third-party compiler dependencies. The compiler is split into focused crates so each stage can be tested independently and reused across `nexc`, `nex`, and the built-in language server.

## Compilation Pipeline

```text
.nex source
  -> nex-diagnostics   (spans, source files, error codes, diagnostic rendering)
  -> nex-lexer         (indentation-aware tokenization; rejects tabs in leading indentation)
  -> nex-ast           (untyped abstract syntax tree)
  -> nex-parser        (recursive-descent parser with statement-level recovery)
  -> nex-semantic      (scope resolution, type checking, inference, move/borrow checking)
  -> nex-ir            (NEX intermediate representation & AST-to-IR lowering)
  -> nex-backend       (LLVM textual IR emission & Clang toolchain integration)
  -> nex-driver        (orchestrates full pipeline for `nexc` and `nex`)
  -> clang             (compiles & links LLVM IR + runtime/core/nex_rt.c)
  -> native executable
```

## Compiler Crates (`compiler/`)

- **`nex-diagnostics`** (`compiler/diagnostics`): Source file management, byte/line spans, diagnostic severity/codes (e.g., `NXS007`, `NXP010`), and human/JSON diagnostic rendering.
- **`nex-lexer`** (`compiler/lexer`): Indentation-aware lexer producing tokens with spans. Tabs in leading indentation are rejected.
- **`nex-ast`** (`compiler/ast`): Untyped syntax tree definitions for items, statements, expressions, types, and patterns.
- **`nex-parser`** (`compiler/parser`): Recursive-descent parser building `nex-ast` from `nex-lexer` tokens, with statement-level error recovery.
- **`nex-semantic`** (`compiler/semantic`): Name/scope resolution, static type checking and inference, trait/impl resolution, generics monomorphization, stage-1 move checking for growable arrays and strings, and stage-2 statement-scoped borrow checking (`&T`/`&mut T`).
- **`nex-ir`** (`compiler/ir`): NEX's own target-independent intermediate representation and AST-to-IR lowering (including automatic RAII drop insertion for `[T]` locals and struct fields).
- **`nex-backend`** (`compiler/backend`): Emits textual LLVM IR from `nex-ir` and invokes Clang (discovered via `NEX_CLANG`, `PATH`, or common installation paths) to produce native object files and executables.
- **`nex-driver`** (`compiler/driver`): Coordinates the end-to-end compilation pipeline used by the standalone `nexc` binary and `nex` CLI.

## Runtime (`runtime/core/nex_rt.c`)

Generated native executables are linked against a small, self-contained C runtime (`runtime/core/nex_rt.c`), which is embedded into the compiler at build time:

- Printing, panic/assert support, and `exit`
- Strings, string builder, and f-string helpers
- Growable arrays (`[T]`), maps, and JSON parsing/serialization
- File I/O, blocking TCP and HTTP helpers, and HTTP router
- Threads, mutexes, and a thread pool
- Time, math, process arguments/environment, and logging

## Tools (`tools/`)

- **`tools/cli` (`nex-cli`)**: The `nex` project-oriented CLI (`new`, `build`, `run`, `check --json`, `fmt`, `lint`, `doctor`, `debug`, `profile`, and `lsp` stdio language server).
- **`tools/fmt` (`nex-fmt`)**: Source code formatter for `.nex` files.
- **`tools/lint` (`nex-lint`)**: Static linter for `.nex` source.
- **`tools/studio_egui`**: Standalone desktop IDE for NEX (excluded from the root workspace in `Cargo.toml`).
- **`tools/studio`** & **`tools/studio_native`**: Earlier web-based and Win32 desktop editor prototypes.
