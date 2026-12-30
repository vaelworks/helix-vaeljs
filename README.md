# VaelJS (`vjs`) for Helix

Syntax highlighting (via Helix's built-in TypeScript/JavaScript/JSONC tree-sitter grammars) and LSP support for VaelJS (`.vts`, `.vjs`) in [Helix](https://helix-editor.com).

## Contents

- `languages.toml` — registers the `vjs-lsp` language server (`command = "vjs"`, `args = ["lsp"]`) and language entries for `vaeljs` (`.vts`, `vjs`/`vjs-lite` shebangs, `grammar = "typescript"`), `vaeljs-js` (`.vjs`, `grammar = "javascript"`), and `vael.jsonc`/`vael.json` manifests (`grammar = "jsonc"`), all served by `vjs-lsp` where applicable.

## Prerequisites

Install `vjs` so it is on your `PATH` (see <https://vaeljs.com/getting-started/installation/>) and confirm the language server runs:

```sh
vjs lsp --help
```

Helix also needs the `typescript`, `javascript`, and `jsonc` tree-sitter grammars. They ship with most Helix builds; if highlighting is missing, fetch/build grammars with `hx --grammar fetch` / `hx --grammar build` (see the Helix book).

## User install

Merge the contents of `languages.toml` into your Helix language configuration at `~/.config/helix/languages.toml` (on Windows: `%APPDATA%\helix\languages.toml`):

```sh
mkdir -p ~/.config/helix
cat languages.toml >> ~/.config/helix/languages.toml
# or copy the file wholesale if you have no existing languages.toml:
# cp languages.toml ~/.config/helix/languages.toml
```

If you already have a `languages.toml`, paste the `[language-server.vjs-lsp]` table and the three `[[language]]` entries into it by hand instead of appending blindly, so you do not end up with duplicate `[[language]]` names (`vaeljs`, `vaeljs-js`).

Restart Helix and open a `.vts`, `.vjs`, or `vael.jsonc` file to verify:

```sh
hx script.vts
hx script.vjs
hx vael.jsonc
```

Once registered, `vjs lsp` provides diagnostics (syntax / erasable-TypeScript errors and `vael:*` / `node:*` / manifest import validation), completion, hover, and document symbols for `.vts`/`.vjs` files and manifest validation for `vael.jsonc`.

Scripts with a `#!/usr/bin/env vjs` or `vjs-lite` shebang are also detected as `vaeljs` even when they have no `.vts` extension.

## Upstream registration (helix-editor/helix)

To register VaelJS support upstream, add the contents of `languages.toml` from this repository to the `languages.toml` at the root of [`helix-editor/helix`](https://github.com/helix-editor/helix) (i.e. the `[language-server.vjs-lsp]` table and the `vaeljs`, `vaeljs-js`, and `vael-jsonc` `[[language]]` entries), then open a pull request against `helix-editor/helix`. Until that lands, users can use the [user install](#user-install) above.
