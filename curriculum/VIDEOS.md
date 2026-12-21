# The video series

Before starting this course I watched Premature Abstraction's 10-part compiler series. It covers
compiler *theory*, so this course doesn't teach that theory again. The theory lessons are short
**refreshers** that point back to the right video, then move on to what we actually build.

Playlist: https://www.youtube.com/playlist?list=PL6whQ6CW68oe3tcmFcBLYFQChqwYEaG7_

| # | Video | What it covers | Refreshed in | Used again in |
|---|---|---|---|---|
| 1 | [Wait, how can a compiler compile itself?!](https://youtu.be/zA5iLLP9v-I) | Compiler vs. interpreter vs. bytecode VM, the phases, front/middle/back end, bootstrapping | 5.1 | 8.1 |
| 2 | [Okay, so why are lexers even needed?](https://youtu.be/MBpMYTTEvLU) | Tokens and lexemes, maximal munch, keyword priority, regexes and automata, lexer errors | 5.2 | 7.1, 8.2 |
| 3 | [Parsing explained: grammars, trees, and everything in between](https://youtu.be/HuSCzN5IPAo) | Context-free grammars, derivations, CST vs. AST, LL vs. LR, recursive descent, left recursion, precedence, error recovery | 5.3 | 7.2, 8.3, 9.4, 10.3 |
| 4 | [Should a compiler allow this?](https://youtu.be/OOKzW1GZiu0) | Semantic analysis: declarations, scopes, shadowing, symbol tables, lvalues, type checking | 5.4 | 10.2, 10.4, 11.2, Unit 12 |
| 5 | [Should a compiler optimize this?](https://youtu.be/8LXOYCriwWw) | The as-if rule, desugaring, constant folding, copy propagation, dead code, inlining, undefined behaviour | 13.1 | 13.2–13.6 |
| 6 | [Why every compiler uses an intermediate representation](https://youtu.be/lflRnEfZgYQ) | Why IRs exist (M + N), three-address code, stack vs. register IRs, lowering, SSA and phi nodes | 5.5 | 9.2 |
| 7 | [Compiler Optimizations](https://youtu.be/BOrAVwwCXq8) | Basic blocks and CFGs, SSA-based optimisation, loop optimisations, aliasing, purity | 6.6, 13.1 | 13.3–13.6 |
| 8 | [Handling Infinite Variables in a Compiler](https://youtu.be/YlFYXewYJ8M) | Instruction selection, liveness, interference graphs, graph colouring, spilling, stack frames, System V, peephole | 6.4, 6.6, 14.1 | 9.3, 11.3, 14.2–14.4 |
| 9 | [Who calls main(), and who gets its return value?](https://youtu.be/y1SGTYh1_Xs) | Assembler, object files and sections, symbols and relocations, linker, static vs. shared libraries, loader, `_start` | 6.5 | 8.1, 8.5, 11.4 |
| 10 | [Open source is not enough](https://youtu.be/7zmuMKR7q8w) | What compilers can't decide (Rice's theorem), conservative checks, Thompson's trusting-trust attack, reproducible builds | 13.1 (optional) | none |

## How to use it
- Before a **refresher** lesson, rewatch the video it names if the ideas feel hazy. The refresher's
  recap list is a checklist: if you can explain every bullet, skip the rewatch.
- **Build** lessons don't recap theory. They name the video in a `Refresher` line at the top, then
  go straight into what to build in Rust.
