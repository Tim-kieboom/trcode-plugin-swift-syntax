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
patch -p1 < the-patch-below.patch
tree-sitter build --wasm -o swift.wasm
```

The grammar is changed before it is built, with this patch to its sources:

```diff
diff --git a/src/scanner.c b/src/scanner.c
index 6d53d68..e9dc86a 100644
--- a/src/scanner.c
+++ b/src/scanner.c
@@ -281,10 +281,6 @@ struct ScannerState {
 
 void *tree_sitter_swift_external_scanner_create() {
     void *payload = calloc(1, sizeof(struct ScannerState));
-    if (!payload) {
-        fprintf(stderr, "tree-sitter-swift: out of memory allocating scanner state\n");
-        exit(1);
-    }
     return payload;
 }
```

A new version of the grammar needs a new `version` in `manifest.toml` and a release (the module is the file the
installer checks). The query is copied into the manifest in the order TerminalCode needs (it takes the first of two patterns on the same text; a grammar's file written for the last is reversed).
This plugin is made by `scripts/make_syntax_plugin.py` of [trcode-plugins](https://github.com/Tim-kieboom/trcode-plugins) from `syntax/swift.toml`.

## Licence

The plugin is MIT or Apache-2.0, as the other plugins; the grammar is MIT (`LICENSE-GRAMMAR`).
