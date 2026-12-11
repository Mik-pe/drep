<p align="center">
  <img src="docs/banner.jpg" alt="drep — Dunder storm troll mascot holding a glowing lightning magnifying glass with DREP wordmark" width="100%">
</p>

<p align="center">
  <a href="#benchmarks-apple-silicon-macos">Benchmarks</a> ·
  <a href="#build-test--install">Install</a> ·
  <a href="#usage">Usage</a> ·
  <a href="#project-layout">Architecture</a> ·
  <a href="https://github.com/Mik-pe/dunder">Dunder</a>
</p>

**drep** (*Dunder grep*) is a high-performance, multi-threaded line-oriented search tool written **100% in [Dunder](https://github.com/Mik-pe/dunder)**.

It uses Dunder 2.5's register-resident 128-bit SIMD (`std.simd.U8x16` lowering directly to zero-spill ARM64 NEON `Q`-register loops and x86-64 SSE), a hybrid Lazy DFA + Thompson NFA regex engine with literal/range prefiltering, `mmap`-backed zero-copy scanning, and parallel directory traversal via `task scope`.

## Highlights

- **100% pure Dunder** — no external crates, no C search kernels, no `memchr` in hot scanning loops (~18 ms full native build with `dunder build`).
- **Register-resident 128-bit SIMD (`std.simd.U8x16`)**:
  - 32 B/iter packed-pair literal and case-insensitive scanning (`cmeq.16b` + `and.16b` + `orr.16b` + `umaxv.16b`) running at ~59 GB/s in microbenchmarks on Apple Silicon.
  - 64 B/iter NEON newline counting (`-n`).
  - 32 B/iter NEON byte-range (`[0-9]`, etc.), single-byte, and multi-byte (`any2`/`any3`) prefilters.
- **Regex engine (`src/regex.ddr`)**:
  - Required-literal extraction, first-byte class prefiltering, whole-buffer Lazy DFA with automatic fallback to Thompson NFA.
  - Supports `-F`, `-i`, `-S` (smart-case), `-w`, `-x`, `-v`, `-e`, `-o`, `-c`, `-l`, `--files-without-match`, `-n`/`-N`, `-H`/`-h`, `-m`, `-q`, `--color`, `-r`/`-.`/`-L`/`-a`/`-j`.
- **Parallel tree search (`src/walk.ddr`)**:
  - Work-stealing `task scope` worker pool with `mmap` for large files and reusable per-worker scratch buffers for small files.

## Benchmarks (Apple Silicon, macOS)

Measured on a 200.1 MB source corpus (`big_200mb.txt`) and a 6,410-file directory tree (133.4 MB) against `ripgrep 16.0.0` (`rg`) and `BSD grep 2.6.0` (median of 5–9 warm runs, verified identical match counts on all 12 benchmarks):

| Benchmark | `drep` (ms) | `rg 16.0.0` (ms) | `grep 2.6.0` (ms) | `drep / rg` | `grep / drep` |
|---|---:|---:|---:|---:|---:|
| 1. 200 MB Literal (rare) | **13.31** | 16.08 | 471.18 | **0.83×** | 35.4× |
| 2. 200 MB Literal `-c` (common) | **17.17** | 18.08 | 590.58 | **0.95×** | 34.4× |
| 3. 200 MB Literal `-n` (common) | **25.74** | 26.35 | 679.25 | **0.98×** | 26.4× |
| 4. 200 MB Literal `-i` (alpha CI) | **15.58** | 28.82 | 2637.58 | **0.54×** | 169.3× |
| 5. 200 MB Multi-literal (3×) | **16.74** | 16.75 | 3121.56 | **1.00×** | 186.5× |
| 6. 200 MB Regex w/ literal | **14.89** | 26.37 | 1026.32 | **0.56×** | 68.9× |
| 7. 200 MB Pure regex (date) | **30.81** | 34.70 | 2158.58 | **0.89×** | 70.1× |
| 8. 200 MB Word literal (`-w`) | **14.28** | 16.25 | 486.12 | **0.88×** | 34.1× |
| 9. Tree 6,410 files Literal (rare) | **71.45** | 73.47 | 429.83 | **0.97×** | 6.0× |
| 10. Tree 6,410 files Literal (`-c`) | **71.22** | 77.59 | 521.87 | **0.92×** | 7.3× |
| 11. Tree 6,410 files Regex w/ lit | **71.43** | 73.65 | 713.71 | **0.97×** | 10.0× |
| 12. Tree 6,410 files Literal `-i -c` | **72.08** | 73.86 | 1679.00 | **0.98×** | 23.3× |

## Requirements

- [Dunder](https://github.com/Mik-pe/dunder) `v2.5.0` or newer (`@repr(simd)` + register-resident `std.simd.U8x16`).

Install Dunder:

```sh
curl -fsSLo install-dunder.sh https://raw.githubusercontent.com/Mik-pe/dunder/main/tools/install.sh && sh install-dunder.sh --release
```

## Build, Test & Install

```sh
# Build standalone native binary (~18 ms)
dunder build -o build/drep src/main.ddr

# Run unit test suite
dunder test

# Install `drep` into ~/.dunder/bin (or DUNDER_HOME/bin)
dunder install
```

## Usage

```sh
# Search recursively in the current directory
drep "pub fn" .

# Case-insensitive regex with line numbers
drep -in "fn\s+[a-z_]+_init" src/

# Count matches per file
drep -c "TODO|FIXME" src/

# Fixed-string whole-word search
drep -Fw "U8x16" src/

# Search stdin
cat file.txt | drep -n "pattern"
```

Run `drep --help` for the full list of CLI options.

## Project Layout

- `src/main.ddr` — CLI parser, dispatch, stdin/file/tree entry points
- `src/scan.ddr` — Register-resident `std.simd.U8x16` NEON/SSE scanning & newline kernels
- `src/regex.ddr` — Regex parser, compiler, prefilter analyzer, Lazy DFA, and Thompson NFA
- `src/matcher.ddr` — Unified literal, multi-literal, and regex matcher
- `src/search.ddr` — Whole-buffer, prefiltered, and streaming line search + output formatting
- `src/walk.ddr` — Multi-threaded directory walker (`task scope`)
- `src/lowlevel.ddr` — POSIX `mmap`/`open`/`read`/`opendir` wrappers & fast formatting
- `src/config.ddr` — CLI configuration types
- `tests/suite.ddr` — Unit tests covering SIMD scanners, regex engine, CLI parser, and search modes
