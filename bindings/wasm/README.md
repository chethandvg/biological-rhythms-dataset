# Biological rhythms dataset: WebAssembly bindings

WebAssembly build of [biological-rhythms-dataset](https://github.com/chethandvg/biological-rhythms-dataset) for browsers and Node. Function names and results are identical to the Rust crate; the shared golden vectors check it in CI.

```bash
npm install @chethandvg/biological-rhythms-dataset
```

In Node the package is ready as soon as it is loaded, with `require` or with `import`:

```js
const lib = require("@chethandvg/biological-rhythms-dataset");
console.log(lib.version()); // "0.1.2"
```

The `/web` build is for browsers. It is an ES module that fetches its `.wasm` file from beside itself, so wait for its default export once before calling anything. The bare name below needs a bundler or an import map; a page can also import the file by its path, `pkg/web/biological_rhythms_dataset_wasm.js`. A bundler that builds for browsers gets this build for the package's bare name too.

```js
import init, * as lib from "@chethandvg/biological-rhythms-dataset/web";

await init();
console.log(lib.version()); // "0.1.2"
```

If your bundler does not copy the `.wasm` file for you, import it by its path, `@chethandvg/biological-rhythms-dataset/pkg/web/biological_rhythms_dataset_wasm_bg.wasm`, and hand its address to the default export: `await init({ module_or_path: url })`.

Both builds come with TypeScript declarations.

**Licence.** The code is under the PolyForm Noncommercial License 1.0.0 ([LICENSE](https://github.com/chethandvg/biological-rhythms-dataset/blob/main/LICENSE)). The records built into this package are data under CC BY-NC 4.0 ([LICENSES/CC-BY-NC-4.0.txt](https://github.com/chethandvg/biological-rhythms-dataset/blob/main/LICENSES/CC-BY-NC-4.0.txt)). Both texts are in the package, as `LICENSE` and `LICENSE-CC-BY-NC-4.0.txt`.

## Building from source

These steps are for a clone of the repository, in `bindings/wasm`; the installed package holds only the two builds.

```bash
npm install
npm run build   # pkg/web for browsers, pkg/node for Node
npm test
```

Building needs Rust with the `wasm32-unknown-unknown` target and the `wasm-bindgen` CLI at the version pinned in `Cargo.toml`.
