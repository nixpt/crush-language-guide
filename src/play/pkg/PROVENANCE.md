# play/pkg

Generated files. Do not edit by hand.

`crush_web_bg.wasm` and `crush_web.js` are the browser build of the `crush-web`
crate, **built locally** with `scripts/build-play-pkg` from the crush-ast `v0.17.0` tag
(that tag has no GitHub release yet, so there is no `crush-web` tarball to download):

- source: [nixpt/crush-ast](https://github.com/nixpt/crush-ast) commit
  `8237f27f544b92326129ee668529cfc89c3c20be` (`v0.17.0`, 2027-01-01), the
  same commit the guide's examples are verified against (`CRUSH_AST_COMMIT`).
- features: the defaults (`stdlib`, `panic-hook`) plus **`polyglot-javascript`**
  and **`polyglot-python`**, so a granted `@javascript` / `@python` block gets
  Crush variables in and a typed value out, as with `crush-run --polyglot` (the
  page runs the block with `src/play/guest-js.js` (with `src/play/node-inspect.js`),
  or `src/play/guest-py.js` in Pyodide, `src/play/pyodide.json`; see
  `src/play/worker.js`)
- toolchain: rustc 1.100.1 for `wasm32-unknown-unknown` with crush-web's own release
  profile (`opt-level = "s"`, LTO, one codegen unit), then `wasm-bindgen 0.2.126
  --target web --remove-name-section`, local paths remapped. No `wasm-opt` pass.
- size: `crush_web_bg.wasm` is **7,370,847 bytes (2,385,546 gzipped)**.
- sha256 (the `.wasm` hash depends on the checkout path, see the script):
  - `crush_web_bg.wasm` `60d4725873ad69ecb8cf934837fe025fa3450d6738e48328013c0074b4fa3eff`
  - `crush_web.js` `bcb73ba0f5f6f64053c56bf6d926e573e53f723cccd3785221c686804b666d42`
    (differs from the previous build's glue only in comments)

> **`fs` in the browser.** At `v0.12.0` granting the in-memory filesystem (`fs`)
> panicked before the program ran (`SystemTime::now` on `wasm32-unknown-unknown`).
> crush-ast #534 fixed that in `v0.13.0`. The book still does **not** grant `fs`
> (`BROWSER_FLAGS` in `scripts/mdbook-crush-run.py`) and `--fs` examples are still
> labelled as needing the host; enabling it is a separate follow-up.

The book serves its own copy: the page fetches these files and hands them to the
worker in its sandboxed iframe, which has no network of its own.

To refresh: download `crush-web-<ver>-pkg.tar.gz` from the crush-ast release of the
pinned commit, check it against `SHA256SUMS`, copy `crush_web_bg.wasm` and
`crush_web.js` here, and update the tag, commit, sizes and hashes above. (Or run
`scripts/build-play-pkg ../crush-ast` to build the same commit locally.) Then update
`BROWSER_CAPS` / `HOST_CAPS` / `BROWSER_LANGS` / `BROWSER_FLAGS` in
`scripts/mdbook-crush-run.py` if crush-web's capabilities changed, and run
`node scripts/check-browser.mjs`: it runs every guide block through this build and
fails if any block's Run/label would now be wrong. After `mdbook build`,
`scripts/check-corpus-browser.py` runs the verified corpus through it in headless
Chromium.
