# Browser compatibility and TOP output

**Status — proposed, awaiting approval.** Reviewed against avTools 8467207, macOS distribution 15, SDK 9 and Three.js r187. This document describes potential changes. The code still has its original behavior.

Keep ordinary rendering code portable between a browser and a TOP. Make resource ownership, dimensions and presentation explicit where TouchDesigner controls them. A DOM, browser layout, p5 WEBGL and browser input handling remain outside scope.

## What happens today

In `packages/native-webgpu/src/td-webgpu-canvas.ts`, `document.body.appendChild(renderer.domElement)` assigns the canvas to a single output slot. There is no DOM tree. With no attached canvas, the first WebGPU canvas that acquired a texture wins. In the one-canvas meetup cube, removing the line should therefore leave the image unchanged. In a multi-canvas sketch an intermediate pass can accidentally become the output. Removing a canvas clears its attachment, and fallback selection may still produce an image.

In `src/td-runtime.ts` a texture returned from `draw()` takes precedence. Otherwise the selected WebGPU canvas wins if ready, followed by the main p5 surface when a draw function exists. A setup-only WebGPU triangle can display indefinitely. The TOP may sample a canvas into a matching RGBA8 texture on the GPU for format, dimensions or alpha handling. Output to TouchDesigner in this build still has a separate readback step. Sharing the device avoids a CPU round trip between renderers.

## Proposed public API

| Current behavior | Proposed approach |
| --- | --- |
| The emulated body uses append and remove as routing commands | Expose `host.setCanvasAsOutput(canvas)` and clear with `host.setCanvasAsOutput(null)`. Use the same API for 2D and WebGPU. |
| `window.innerWidth` and `innerHeight` mirror the TOP resolution | Expose `host.width` and `host.height` in setup. Keep the aliases for npm compatibility. |
| `devicePixelRatio` is always 1 | Keep it as a compatibility value. Document one pixel per texel. |
| `document.createElement('canvas')` and `createElementNS` produce a WebGPU-only surface | Offer `host.createCanvas()` in TD examples. Preserve canvas factories for libraries. |
| `style` stores values without CSS layout, client dimensions equal texture dimensions, and attributes store metadata | Keep the minimal surface. Three r187 uses createElementNS, writes display and size styles, and conditionally sets data-engine. Avoid teaching CSS or layout through these examples. |

Today a document canvas returns null for `getContext('2d')`. Native Canvas2D uses `host.createCanvas2D()`, then `getContext('2d')`, with `return canvas.flush()` for explicit texture output. Eventually unify the two canvas factories by choosing the backend on the first successful context request. Keep the existing 2D factory for compatibility. Preserve GPU-backed Canvas2D texture use in Three.js and postprocessing.

**Proposed output rules**
Use the p5 main surface automatically for a p5 sketch. Require explicit canvas selection for new standalone Canvas2D, Three.js and raw WebGPU sketches. Keep texture return from draw for direct GPU pipelines. Retain first-use fallback and legacy append/remove during a compatibility period. Document precedence and define clearing, unready canvas and mixed return/selection cases before changing defaults. Test that an offscreen canvas cannot steal output and that setup-only draws still work.

## Proposed Three.js example

This example assumes the new host members exist. Three r187 accepts a device in WebGPUBackend. The current built-in examples and the meetup file still use the original API.

```ts
import {
  BoxGeometry,
  Mesh,
  MeshNormalMaterial,
  PerspectiveCamera,
  Scene,
  WebGPURenderer,
} from 'three/webgpu';

export async function setup(_p, host) {
  const { width, height, device } = host;

  const scene = new Scene();
  const camera = new PerspectiveCamera(40, width / height, 0.1, 100);
  camera.position.z = 4;

  const cube = new Mesh(new BoxGeometry(), new MeshNormalMaterial());
  scene.add(cube);

  const renderer = new WebGPURenderer({ device });
  renderer.setSize(width, height);

  // Send the renderer's canvas to this TOP.
  host.setCanvasAsOutput(renderer.domElement);

  await renderer.setAnimationLoop((milliseconds) => {
    const time = milliseconds / 1000;
    cube.rotation.set(time * 0.7, time, 0);
    renderer.render(scene, camera);
  });
}
```

## Other discrepancies to address

1. **Device identity.** The guard in `src/td-timing.ts` validates requested features and limits and returns one host device for adapter requests. Preserve sharing across p5, Canvas2D, WebGPU and Three within each TOP. Prefer passing `host.device`. Align reported adapter capabilities with the borrowed device, especially if the system has multiple adapters.
2. **Ownership.** Calling destroy on the borrowed device silently does nothing. Document this prominently and consider a diagnostic for accidental destruction while allowing library teardown. Keep disposal of sketch-owned resources.
3. **Texture lifetime.** `getCurrentTexture()` reuses its texture until size or configuration changes. Document persistence and evaluate frame-scoped texture validity before changing it. Test retained references, resize, reconfigure and static rendering.
4. **Timing.** `requestAnimationFrame` responds to accepted TD frames and uses a real monotonic timestamp. It does not advance on its own while paused. Keep that behavior and explain how it differs from timeline time. Keep performance.now, timers, promises, AbortController and standard GPU commands where they have meaningful behavior.
5. **Color.** Types allow Display P3, WebGPU canvas configuration rejects it, and `src/td-external-image.ts` ignores destination color space. Narrow declarations for supported calls and reject unsupported configurations consistently. Check alpha conversion and sampled colors.
6. **Events.** EventTarget accepts mouse, keyboard and resize listeners even though the host supplies no native events of those kinds. Document actual sources such as unhandled rejections and explicit dispatch. Keep browser-like listener mechanics without implying a browser input surface.

Before shipping any change, update SDK declarations, generated project documentation, the built-in TOP triangle and cube, and the separate meetup cube together. Verify old sketches and new multi-canvas routing in the standalone host first. Use TouchDesigner for the final output, reload and resize checks.
