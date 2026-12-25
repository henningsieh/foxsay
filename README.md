# foxsay

**A Cowsay-style speech-bubble CLI written in [Blood](https://github.com/anomalyco/blood) — built as a learning and testing project.**

`foxsay` is a derivative/variant of the classic [`cowsay`](https://en.wikipedia.org/wiki/Cowsay): it takes a message, wraps it in an ASCII speech bubble, and prints it alongside an ASCII fox.

> **Status:** early scaffold. The repository currently contains the mascot artwork and project documentation; the Blood implementation is the next step.

## Why this exists

- To learn and test [Blood](https://github.com/anomalyco/blood), the new pre-alpha systems language by anomalyco.
- To build a small but complete CLI in Blood: arguments and stdin, text wrapping, file loading, error handling, and tests.
- To compare a familiar Cowsay-style tool with Blood's ownership, effects, and tooling.

## Current contents

- `assets/fox.txt` — the ASCII fox artwork used as the mascot.
- `README.md` — this description.

## Planned behaviour

- `foxsay [TEXT...]`, or text supplied on stdin.
- Word-wrap the message into an ASCII speech bubble (default width 40).
- Draw a fox from `assets/` underneath the bubble.
- Options for bubble width and alternative fox artwork.
- Tests covering wrapping, bubble layout, input handling, and errors, using Blood's built-in test runner.

## Requirements (when the implementation lands)

**To build from source**

- [Blood](https://github.com/anomalyco/blood) 0.0.22 or newer (Blood is pre-alpha; syntax may change).
- Clang 16+.

**To run a prebuilt release**

- No Blood or Clang installation is required. A native Linux x86-64 binary runs on a compatible Linux system with glibc, like any normal executable.
- A WebAssembly build runs in a modern browser without installing Blood.


## Credits

- [`cowsay`](https://en.wikipedia.org/wiki/Cowsay) by Tony Monroe — the original idea and format.
- [Blood](https://github.com/anomalyco/blood) by anomalyco — the language.

`foxsay` is an independent learning project and is not affiliated with the original `cowsay`.
