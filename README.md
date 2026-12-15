# TD TypeScript

TouchDesigner TOP and CHOP plugins that compile TypeScript and execute it in embedded V8. This standalone tree includes avTools updates through `c521a08` with SDK 9. No checkout of avTools is needed.

[Using the plugins](packages/native-webgpu/prebuilt/README.md) · [Sketch API and examples](tools/td-native-build/template/README.md) · [Browser compatibility proposals](improvement%20log/browser-shims.md)

## Build from source

Use a Git checkout on Apple Silicon macOS or x64 Windows. Install the prerequisites in [CONTRIBUTING.md](CONTRIBUTING.md), then run the same commands from the repository root on either system.

```sh
npm ci
npm run doctor
npm run bootstrap
npm run build
npm test
```

The first build compiles Chromium dependencies, Dawn, V8 and the Rust TypeScript compiler. The Mac build also compiles Skia. Subsequent builds reuse local objects. TouchDesigner can stay closed. The default build includes plugins when it finds the C++ sample headers. Use `npm run build -- --standalone` to omit them or `npm run build -- --plugins` to require them.

**Run without TouchDesigner.** `npm test` checks compilation of real TOP and CHOP entries, two V8 runtimes, and a hardware GPU readback. macOS adds Three.js and Canvas2D checks. For machines without a usable GPU, run `npm run test:cpu`. On macOS `npm start` renders the built-in layers and triangle sketches to `build/layers.png` and `build/triangle.png`. On Windows it runs the standalone GPU smoke test. Windows Skia support is deferred.

**Find the result.** The standalone compiler is in `tools/td-native-build/target/release/`. Packaged operators and the CLI go in `apps/td-projects/Plugins/`. The platform ZIP goes in `packages/native-webgpu/prebuilt/`. No root command publishes a release. The inherited package-level release script still targets the original avTools repository.

See [CONTRIBUTING.md](CONTRIBUTING.md) for setup checks, incremental rebuilds, native test coverage and CI. The browser API recommendations in the improvement log remain proposals.
