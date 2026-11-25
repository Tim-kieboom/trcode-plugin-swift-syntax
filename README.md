# Swift syntax for TerminalCode

Syntax highlighting for Swift (`.swift`) as a [TerminalCode](https://github.com/Tim-kieboom/TerminalCode) plugin.

It is a language and nothing else: there is no code in it and no pane. The plugin is

- `swift.wasm`, the tree-sitter grammar built for WebAssembly,
- `manifest.toml`, which says which files are Swift (`[language]`: `extensions`, `comment`) and has the
  highlight query as text.

TerminalCode loads the grammar in its sandbox (plugin API 1.12, TerminalCode 0.11.0 or later) and colors the
files with the query, using the colors of your theme (`syntax.keyword`, `syntax.string`, ... in the theme file).

## Use

"Plugins: Manage", install **Swift**, and turn it on. Swift files are colored when they are opened, and `ctrl+/` comments a line with `//`.

## Where the grammar comes from

The grammar and the query are those of [alex-pinkus/tree-sitter-swift](https://github.com/alex-pinkus/tree-sitter-swift) at 0.7.4 (171fa3b)
(MIT, `LICENSE-GRAMMAR`). The module was built from that revision with the tree-sitter CLI:

```sh
git clone https://github.com/alex-pinkus/tree-sitter-swift && cd tree-sitter-swift
git checkout 0.7.4
tree-sitter generate
# external scanner: remove the fprintf/exit on an out-of-memory calloc (src/scanner.c), which a Wasm grammar cannot call
tree-sitter build --wasm -o swift.wasm
```

The grammar has no generated parser in its repository, so `tree-sitter generate` is run first, and one change is made to `src/scanner.c` before building: the `fprintf(stderr, ...)` and `exit(1)` after a failed `calloc` in `tree_sitter_swift_external_scanner_create` are removed, because a WebAssembly grammar cannot call them (`tree-sitter build --wasm` refuses the module otherwise).

A new version of the grammar needs a new `version` in `manifest.toml` and a release (the module is the file the
installer checks). The query is copied into the manifest with its patterns in the opposite order (TerminalCode takes the first of two patterns on the same text; the grammar's file is written for the last).

## Licence

The plugin is MIT or Apache-2.0, as the other plugins; the grammar is MIT (`LICENSE-GRAMMAR`).
