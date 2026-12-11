<p align="center">
  <a href="https://github.com/ewanc26/plainspeak/actions/workflows/ci.yml"><img src="https://github.com/ewanc26/plainspeak/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/ewanc26/plainspeak?label=licence" alt="Licence"></a>
  <a href="https://github.com/sponsors/ewanc26"><img src="https://img.shields.io/github/sponsors/ewanc26?logo=githubsponsors&logoColor=white&label=sponsors" alt="Sponsor"></a>
</p>

# plainspeak

A deterministic, non-ML **prose-syntax systems programming language**. PlainSpeak programs are written as paragraphs: punctuation and explicit phrases such as `End if.` carry structure, while line breaks and indentation are ordinary whitespace.

PlainSpeak's capability target is the union of **C99, C11, C17 and C23**: the language is intended to grow to cover the C object/type model, pointer and array semantics, aggregates, linkage/storage duration, preprocessing/build-time capabilities, atomics/threads, and the hosted/freestanding standard-library surface while retaining PlainSpeak syntax. Arbitrary embedded C does not count as support.

The compiler frontend is C++20. Current programs lower through readable portable C plus the PlainSpeak runtime and then use the system C compiler for the native binary. Backend lowering may use runtime helpers or a newer C dialect as C99-C23 facilities are implemented; the frontend semantics and conformance tests define the language, not accidental capabilities of the host compiler.

```text
Set primes to List with 2 followed by 3 followed by 5 done. (Grow the list before reading it.) Append 7 to primes. For each prime in primes: Say prime. End for.
```

Parentheses at statement boundaries are comments. Parentheses inside expressions still group arithmetic, so `Say (2 plus 3) times 4.` behaves as expected.

See:

- `docs/grammar.md` for the accepted PlainSpeak syntax.
- `docs/c-compatibility.md` for the C99-C23 capability matrix and conformance rules.
- `tests/conformance/c99-c23.json` for the machine-readable implementation status.
- `AGENTS.md` for compiler architecture and contribution invariants.

## Build

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build -j
ctest --test-dir build
python3 scripts/check_c_conformance.py
./scripts/run_golden_tests.sh build/plainspeak
```

## Fallback build without CMake

```sh
g++ -std=c++20 -Wall -Wextra \
  -DPLAINSPEAK_RUNTIME_C="\"$(pwd)/runtime/plainspeak_runtime.c\"" \
  -DPLAINSPEAK_RUNTIME_DIR="\"$(pwd)/runtime\"" \
  -Isrc \
  src/lexer/tokenizer.cpp src/parser/parser.cpp src/sema/sema.cpp src/codegen/mangling.cpp src/codegen/c_emitter.cpp src/ast/ast_printer.cpp src/cli/main.cpp \
  -o plainspeak
```

## Try it

```sh
./plainspeak examples/hello.eng -o hello && ./hello
```

Inspect or lint a program without building a binary:

```sh
./plainspeak examples/hello.eng --lint
./plainspeak examples/hello.eng --show-generated-c
./plainspeak examples/feature.eng --define FEATURE
```

The native compiler defaults to `cc`. Set `PLAINSPEAK_CC` when a program uses
a target-specific C23 facility such as `_BitInt` and needs a different C
compiler, for example `PLAINSPEAK_CC=clang ./plainspeak program.eng`.

`Compile if FEATURE is defined:` and `Otherwise:` provide deterministic
compile-time branch selection. Pass `--define FEATURE` (or
`--define FEATURE=VALUE`) to select the defined branch; the current foundation
tests whether the name is present, while expression-valued conditions and
`elif` forms remain pending.

PlainSpeak source highlighting for VS Code is provided in
`editors/vscode-plainspeak`.

## Star History

<a href="https://www.star-history.com/?repos=ewanc26%2Fplainspeak&type=date&legend=bottom-right">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=ewanc26/plainspeak&type=date&theme=dark&legend=bottom-right" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=ewanc26/plainspeak&type=date&legend=bottom-right" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=ewanc26/plainspeak&type=date&legend=bottom-right" />
 </picture>
</a>

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the workflow and the checks required before opening a pull request.

## Support

If you find this project useful, consider supporting its development:

[![Ko-fi](https://img.shields.io/badge/Ko--fi-F16061?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/ewancroft)
[![GitHub Sponsors](https://img.shields.io/badge/GitHub%20Sponsors-30363D?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sponsors/ewanc26)
[![Liberapay](https://img.shields.io/badge/Liberapay-A60000?style=for-the-badge&logo=liberapay&logoColor=white)](https://liberapay.com/ewanc26/)

Interactive terminal runs show this link at most once every 180 days. Set `PLAINSPEAK_NO_SUPPORT_NOTICE=1` to turn it off.

## Licence

See [LICENSE](LICENSE) for the licence terms.

Copyright (C) 2026 Ewan Croft (ewanc26).
