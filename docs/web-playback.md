# Web playback modes

The web page (`index.html`) offers four builds of the player. They share the Rust core
(`crates/nbs-player-core`: song parsing, timing, which notes fire each tick, the piano roll)
and differ in graphics library and audio path.

**None of them uses an AudioWorklet or a Web Worker: all audio work runs on the browser's
main thread, alongside rendering.**

| Mode | Target | Graphics | Mixing | Web Audio output | Max voices (web) |
|---|---|---|---|---|---|
| Raylib + raylib audio | `wasm32-unknown-emscripten` (JSPI) | WebGL | miniaudio (C, in wasm), one `Sound` per note | `ScriptProcessorNode` | 32 |
| Macroquad + core mixer | `wasm32-unknown-unknown` | WebGL | core mixer (Rust) | `ScriptProcessorNode`, 2048 frames | 64 |
| wgpu + winit + cpal | `wasm32-unknown-unknown` (wasm-bindgen) | WebGPU, WebGL2 fallback | core mixer (Rust) | 2 scheduled `AudioBufferSourceNode`s (cpal) | 64 |
| Canvas 2D + cpal | `wasm32-unknown-unknown` (wasm-bindgen) | Canvas 2D | core mixer (Rust) | 2 scheduled `AudioBufferSourceNode`s (cpal) | 64 |

## Raylib (emscripten) + raylib audio

The original player (root crate, `src/`).

- Each note creates a new raylib `Sound` from the instrument's `Wave`, with its own pitch,
  volume and pan (`src/audio/raylib_backend.rs`).
- Sounds live in a pool of 32 on wasm (128 native); when full, the oldest is stopped.
- raylib's miniaudio mixes inside wasm and outputs through a `ScriptProcessorNode`. raylib does
  not define `MA_ENABLE_AUDIO_WORKLETS`, so miniaudio's AudioWorklet path is not used.
- Build: `scripts/build-raylib-web.sh`. JSPI instead of Asyncify; see the README.

## Core mixer

Used by the other three modes (`crates/nbs-player-core/src/audio/mixer.rs`).

- Fixed voice pool, `MAX_VOICES` = 64 on wasm (128 native). Starting a note allocates nothing;
  when the pool is full the oldest voice is replaced.
- Pitch by linear-interpolation resampling on the fly, no cache.
- Per-voice gain and pan, summed, then master volume and a soft clip (knee 0.7).
- `SharedMixer` wraps it in `Arc<Mutex<_>>` so the frame loop can trigger notes while the
  audio callback pulls samples. On the web both run on the main thread.

## Macroquad (wasm) + core mixer / Web Audio

- `crates/nbs-player-macroquad`. cpal's wasm host needs wasm-bindgen, which does not coexist
  with miniquad's loader, so output is a small JS plugin (`web/nbs_audio.js`).
- The plugin creates a `ScriptProcessorNode` (2048 frames, about 43 ms at 48 kHz) whose
  `onaudioprocess` calls the exported `nbs_audio_fill` and copies interleaved stereo out of
  wasm memory.

## wgpu + winit (wasm) + cpal

- `crates/nbs-player-wgpu`. Audio goes through `crates/nbs-player-cpal`, which uses cpal 0.18's
  default Web Audio host (`wasm-bindgen` feature, not its `audioworklet` host).
- That host renders 2048-frame blocks into `AudioBuffer`s and plays them on two
  `AudioBufferSourceNode`s scheduled ahead with `start(when)` (double buffering). Refills run in
  main-thread timer callbacks.
- Audio starts on the first click or key, as browsers require.

## Canvas 2D (wasm) + cpal

- `crates/nbs-player-canvas`. Audio is identical to wgpu; only the renderer changes (2D
  `<canvas>`, no GPU API).
- Audio differences between this mode and wgpu come only from how much main-thread time
  drawing takes.

## Notes for comparisons

- Voice caps (32 / 64) are compile-time constants. Dense songs lose notes by design (oldest
  first) rather than stuttering, so "effective voices" measures the cap, not the CPU.
- Main-thread audio competes with rendering, input and other page work; a busy frame or a
  background tab can delay refills and cause dropouts.
- wgpu and Canvas share their audio code, which makes them the cleanest pair for isolating
  renderer load.
