# Unit 5 — How Languages Are Processed (refresher)

**Part:** 2 — Learn Compilers · **Est. time:** ~6–11 h · **Tests:** none

## Goal
I already watched the front-end theory in the video series (parts 1–4 and 6; see
[VIDEOS.md](../../VIDEOS.md)). This unit doesn't re-teach it. Each lesson recaps a video in a
short checklist, then covers only what the course adds: the C syntax you'll be compiling, the
exact rules `rcc` uses (token regexes, EBNF grammars, unique renaming, TACKY), and how each phase
will look as Rust types. No compiler code is written yet. The exercises are on paper and prepare
directly for Units 7–10.

## What exists at the end
- Notes with hand-lexed token streams, an EBNF grammar, recursive-descent traces, a scoped symbol
  table and TACKY for small C programs.
- The ability to read a short C program (`int main(void)`, variables, `if`, `while`) and say what
  each phase of `rcc` produces for it, and as which Rust type.

## Lessons
| Lesson | Video | Type | Time |
|---|---|---|---|
| [5.1 Compilers and interpreters](5.1-compilers-and-interpreters.md) | part 1 | Refresher | 1–2 h |
| [5.2 Lexing](5.2-lexing.md) | part 2 | Refresher | 1–2 h |
| [5.3 Grammars and parsing](5.3-grammars-and-parsing.md) | part 3 | Refresher | 2–3 h |
| [5.4 ASTs and semantic analysis](5.4-asts-and-semantic-analysis.md) | part 4 | Refresher | 1–2 h |
| [5.5 Intermediate representations](5.5-intermediate-representations.md) | part 6 | Refresher | 1–2 h |

## What comes next
Unit 6 (The Machine) goes underneath: binary numbers, how a CPU runs code, x86-64 assembly, the
stack and calling conventions. The video series only touches on these, so lessons 6.1–6.4 are
full lessons. 6.5 and 6.6 are short refreshers again.
