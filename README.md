# foxsay

> The fox knows many things. The cow only knows moo.

**A Cowsay-style speech-bubble CLI written in [Blood](https://github.com/anomalyco/blood) — built as a learning and testing project.**

`foxsay` is a derivative/variant of the classic [`cowsay`](https://en.wikipedia.org/wiki/Cowsay): the goal is a CLI that takes a message, wraps it in an ASCII speech bubble, and prints it alongside an ASCII fox.

> **Status:** v0.0.3 proof of concept. Running `foxsay "message"` now prints a speech bubble above the embedded smaller fox, with the tagline below it; no arguments prints the fox and tagline. Word wrapping and stdin are next.

## Why this exists

- To learn and test [Blood](https://github.com/anomalyco/blood), the new pre-alpha systems language by anomalyco.
- To build a small but complete CLI in Blood: arguments and stdin, text wrapping, file loading, error handling, and tests.
- To compare a familiar Cowsay-style tool with Blood's ownership, effects, and tooling.

## Current contents

- `assets/fox_42×24.txt` — the smaller ASCII fox used by v0.0.3 (23 artwork lines, max 42 columns); embedded in `main.blood` and compiled into the binary.
- `assets/fox.txt` — the original full-size ASCII fox artwork, kept for reference.
- `main.blood` — the Blood implementation; v0.0.3 prints a bubble, the smaller fox, and the tagline.
- `package.blood` — package manifest (`version: "0.0.3"`).
- `LICENSE` — MIT.
- `README.md` — this description.

## Current behaviour (v0.0.3)

Running `foxsay "hello"` prints a blank line, then a one-line speech bubble sized to the message, followed by two standalone `\` tail lines and the 42-column fox — the third `\` is appended to the fox's first line (` ░░      \`) — then a blank line, the quoted tagline prefixed with `> `, and a trailing blank line. Multiple arguments are joined with spaces. Running `foxsay` with no arguments prints the fox and the same blank-line spacing around the `> `-prefixed tagline (with no leading blank line).

```text

 _________________________________________
< text text text text text text text text >
 -----------------------------------------
       \
        \
 ░░      \
        [rest of fox]

> The fox knows many things. The cow only knows moo.

```

The bubble has one leading space plus `text.len() + 2` underscores/dashes on its top and bottom lines, with `< ` and ` >` around the text. Message text is not wrapped yet; stdin and options are still planned.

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

- Text supplied on stdin when no arguments are given.
- Word-wrap long messages into a multi-line speech bubble (default width 40).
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
