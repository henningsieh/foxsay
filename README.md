# foxsay

**A Cowsay-style speech-bubble CLI written in [Blood](https://github.com/anomalyco/blood) — built as a learning and testing project.**

`foxsay` is a derivative/variant of the classic [`cowsay`](https://en.wikipedia.org/wiki/Cowsay): the goal is a CLI that takes a message, wraps it in an ASCII speech bubble, and prints it alongside an ASCII fox.

> **Status:** v0.0.2 proof of concept. Running `foxsay` now prints the embedded smaller ASCII fox to standard output with no leading blank line; a Cowsay-style message bubble is next.

## Why this exists

- To learn and test [Blood](https://github.com/anomalyco/blood), the new pre-alpha systems language by anomalyco.
- To build a small but complete CLI in Blood: arguments and stdin, text wrapping, file loading, error handling, and tests.
- To compare a familiar Cowsay-style tool with Blood's ownership, effects, and tooling.

## Current contents

- `assets/fox_42×24.txt` — the smaller ASCII fox used by v0.0.2 (23 artwork lines, max 42 columns); embedded in `main.blood` and compiled into the binary.
- `assets/fox.txt` — the original full-size ASCII fox artwork, kept for reference.
- `main.blood` — the Blood implementation; v0.0.2 prints the smaller fox.
- `package.blood` — package manifest (`version: "0.0.2"`).
- `LICENSE` — MIT.
- `README.md` — this description.

## Current behaviour (v0.0.2)

Running `foxsay` with no arguments prints the smaller ASCII fox to stdout starting on the first line (23 artwork lines, max 42 columns) and exits 0. It does not yet accept a message, draw a speech bubble, or read options.

From the repository root:

```sh
blood test
blood check
blood lint
blood build --release -o foxsay
./foxsay
```

Prebuilt release binaries are attached to [GitHub Releases](https://github.com/henningsieh/foxsay/releases) and require neither Blood nor Clang.

## Planned behaviour

- `foxsay [TEXT...]`, or text supplied on stdin.
- Word-wrap the message into an ASCII speech bubble (default width 40).
- Draw a fox from `assets/` underneath the bubble.
- Options for bubble width and alternative fox artwork.
- Tests covering wrapping, bubble layout, input handling, and errors, using Blood's built-in test runner.

## Requirements

**To build from source**

- [Blood](https://github.com/anomalyco/blood) 0.0.22 or newer (Blood is pre-alpha; syntax may change).
- Clang 16+.

**To run a prebuilt release**

- No Blood, Clang, or system glibc is required. The Linux x86-64 release asset is a statically linked (musl) ELF executable.
- A WebAssembly build runs in a modern browser without installing Blood.

## Credits

- [`cowsay`](https://en.wikipedia.org/wiki/Cowsay) by Tony Monroe — the original idea and format.
- [Blood](https://github.com/anomalyco/blood) by anomalyco — the language.

`foxsay` is an independent learning project and is not affiliated with the original `cowsay`.

## License

[MIT](LICENSE) © 2026 Henning Sieh
