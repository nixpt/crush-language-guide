# play/pkg

Generated files. Do not edit by hand.

`crush_web_bg.wasm` and `crush_web.js` are the browser build of the `crush-web`
crate, **built locally** with `scripts/build-play-pkg` from the crush-ast `v0.13.0` tag:

- source: [nixpt/crush-ast](https://github.com/nixpt/crush-ast) commit
  `dc0d027836befbba1caa6322bb3f6a7d04998a6f` (`v0.13.0`, 2026-12-03), the
  same commit the guide's examples are verified against (`CRUSH_AST_COMMIT`).
- features: the defaults (`stdlib`, `panic-hook`) plus **`polyglot-javascript`**
  and **`polyglot-python`**, so a granted `@javascript` / `@python` block gets
  Crush variables in and a typed value out, as with `crush-run --polyglot` (the
  page runs the block with `src/play/guest-js.js` (with `src/play/node-inspect.js`),
  or `src/play/guest-py.js` in Pyodide, `src/play/pyodide.json`; see
  `src/play/worker.js`)
- toolchain: rustc 1.100.0 for `wasm32-unknown-unknown` with crush-web's own release
  profile (`opt-level = "s"`, LTO, one codegen unit), then `wasm-bindgen 0.2.126
  --target web --remove-name-section`, local paths remapped. No `wasm-opt` pass.
- size: `crush_web_bg.wasm` is **6,932,513 bytes (2,216,815 gzipped)**.
- sha256 (the `.wasm` hash depends on the checkout path, see the script):
  - `crush_web_bg.wasm` `3624cbb61e27facb688a8ce1409ab6c364f88d04e567923fe3f9860931e2a1b6`
  - `crush_web.js` `3f4c724d6ff16488d12b9ee2416fe4eb2164ed534eed2dd0817d3776bbcbd3be`
    (byte-identical to the previous build's glue)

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
