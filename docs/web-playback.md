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

## Trade-offs: audio and visuals

What the papers in [References](#references) say about these modes, and what we infer from
them. Points 1-3 come from the papers; point 4 is the nbsvis draft's own finding; the
visuals and design sections are our reasoning, not measured.

### What the papers show

1. **Which thread runs the audio matters most.** Choi (ICMC 2018), Yi et al.
   (`yi2018waaw`) and the nbsvis draft agree: audio on the main thread competes with
   drawing, and heavy graphics cause breakups. Csound reports that leaving
   `ScriptProcessorNode` fixed the breakups and also smoothed the animation. All four modes
   here mix on the main thread (two through `ScriptProcessorNode`, two through cpal, whose
   refills run on main-thread timers).
2. **WebAssembly is not automatically faster.** Wasm runs about 1.5x slower than native on
   average (`jangda2019notsofast`), up to about 66% slower for Faust DSP
   (`letz2018faustwasm`), and plain JavaScript often matches it inside an AudioWorklet
   (`roma2022audioworklets`). The real advantage of a Rust mixer is no garbage collector:
   Roma and Csound both name GC pauses as a glitch source. The core mixer allocates nothing
   per note; the raylib mode creates a `Sound` per note.
3. **Process audio in blocks, not samples.** One Wasm call per buffer always beats one per
   sample (`roma2022audioworklets`). The modes already mix 2048-frame blocks.
4. **A small buffer alone is not enough.** An AudioWorklet block is 128 frames, about
   2.7 ms at 48 kHz. nbsvis found a worklet doing all the mixing still underran on dense
   songs and fixed it by rendering ahead in a Worker. A player has no live input, so extra
   latency costs nothing: render ahead, keep a big buffer.

### Visuals

No paper compares graphics libraries.

- **While audio stays on the main thread**, drawing time is taken from audio. GPU renderers
  (wgpu, macroquad) cost the main thread less than Canvas 2D, which draws on the CPU, so
  Canvas should glitch first on dense songs. wgpu and Canvas share their audio code, so
  measuring them side by side tests this directly.
- **Once audio is off the main thread**, the renderer no longer affects audio. Choose on
  other grounds: wgpu has GPU rendering with a WebGL2 fallback but the largest download;
  macroquad is smaller, WebGL only; Canvas runs everywhere but draws slowest.

### Best option and its cost

Mix in an AudioWorklet and draw on the GPU (wgpu or macroquad), with the core Rust mixer in
the worklet. Two ways to get there:

1. **Worker + worklet (the nbsvis design).** A Worker renders ahead into a
   `SharedArrayBuffer` ring buffer; the worklet only reads it. cpal's `audioworklet` host
   could do this but needs wasm threads (nightly Rust) and `SharedArrayBuffer`, which needs
   the COOP/COEP headers. GitHub Pages cannot set them; the usual workaround is a service
   worker that adds them.
2. **Sequencer inside the worklet.** The player is playback-only, so the worklet can get the
   whole song and the mixer at load time and fire notes itself; the main thread only reads
   the playhead to draw. No shared memory, no special headers, no timer jitter between
   drawing and audio. The cost: loading Wasm inside a worklet is awkward (Csound called its
   workaround "a hack" in 2018; browsers have improved since).

| Choice | Gains | Costs |
|---|---|---|
| `ScriptProcessorNode` (main thread) | simplest | glitches under graphics load; deprecated |
| cpal scheduled buffers (main thread) | no deprecated API | same main-thread problem, timer jitter |
| AudioWorklet alone | off the main thread | 2.7 ms per block, underruns on dense songs |
| Worker + worklet (nbsvis) | most robust | `SharedArrayBuffer`, special headers, most code |
| Sequencer in worklet | robust, no headers | Wasm loading in a worklet is awkward |
| Higher voice cap | fewer dropped notes | more CPU per block |

## References

Versions are the ones in `Cargo.lock` (and the Emscripten SDK used locally and in CI).
Update this list when dependencies change.

| Library | Version | Role | URL |
|---|---|---|---|
| raylib (raylib-sys) | 5.5.0 | graphics + audio, raylib mode | https://github.com/raysan5/raylib |
| miniaudio | 0.11.x (bundled in raylib) | audio device/mixing, raylib mode | https://github.com/mackron/miniaudio |
| macroquad / miniquad | 0.4.16 / 0.4.11 | graphics + wasm loader, macroquad mode | https://github.com/not-fl3/macroquad |
| wgpu | 30.0.1 | graphics, wgpu mode | https://github.com/gfx-rs/wgpu |
| winit | 0.30.13 | windowing/input, wgpu mode | https://github.com/rust-windowing/winit |
| cpal | 0.18.2 | audio output, wgpu and canvas modes | https://github.com/RustAudio/cpal |
| wasm-bindgen / web-sys | 0.2.129 / 0.3.106 | JS bindings, wgpu and canvas modes | https://github.com/rustwasm/wasm-bindgen |
| Emscripten | 4.0.5 | toolchain, raylib mode | https://emscripten.org |

Platform references. DOIs and pages were checked against researchr and the papers' own
pages; the Emscripten DOI only against Wikipedia, so resolve it once. Author lists marked
`others` are abbreviated: take the full list from the ACM Digital Library before using them
in a paper.

```bibtex
@misc{webaudio-spec,
  title        = {Web Audio API},
  author       = {Adenot, Paul and Choi, Hongchan},
  howpublished = {W3C Recommendation},
  year         = {2021},
  url          = {https://www.w3.org/TR/webaudio/}
}

@inproceedings{haas2017wasm,
  title     = {Bringing the Web up to Speed with {WebAssembly}},
  author    = {Haas, Andreas and Rossberg, Andreas and Schuff, Derek L. and Titzer, Ben L. and others},
  booktitle = {Proceedings of the 38th ACM SIGPLAN Conference on Programming Language Design and Implementation (PLDI)},
  pages     = {185--200},
  year      = {2017},
  doi       = {10.1145/3062341.3062363}
}

@inproceedings{zakai2011emscripten,
  title     = {Emscripten: An {LLVM}-to-{JavaScript} Compiler},
  author    = {Zakai, Alon},
  booktitle = {Companion of the ACM SIGPLAN Conference on Object-Oriented Programming, Systems, Languages, and Applications (SPLASH/OOPSLA)},
  pages     = {301--312},
  year      = {2011},
  doi       = {10.1145/2048147.2048224}
}
```

Note: the Web Audio spec marks `ScriptProcessorNode` as deprecated in favour of
`AudioWorklet`; two of the four modes still output through it.

### Related work

Earlier web audio systems close to these modes. Taken from the papers' records and
abstracts, not from reading them in full. The WAC 2017/2018 papers have no DOI that we could
find, so they are cited by URL.

- Zbyszynski et al. (WAC 2017): C++ audio code compiled with Emscripten and played through a
  `ScriptProcessorNode`, the same design as the raylib mode.
- Roberts (WAC 2017): per-sample audio graphs on a `ScriptProcessorNode`, benchmarked against
  native Web Audio graphs.
- Roberts (WAC 2018): moving the same libraries to `AudioWorklet`.
- Correya et al. (TISMIR 2021): Essentia.js, C++ audio analysis compiled to WebAssembly,
  benchmarked against native Essentia.

```bibtex
@inproceedings{zbyszynski2017wora,
  title     = {Write once run anywhere revisited: machine learning and audio tools in the browser with {C++} and emscripten},
  author    = {Zbyszynski, Michael and Grierson, Mick and Yee-King, Matthew and Fedden, Leon},
  booktitle = {Proceedings of the 3rd Web Audio Conference (WAC)},
  address   = {London, UK},
  year      = {2017},
  url       = {https://research.gold.ac.uk/id/eprint/20968}
}

@inproceedings{roberts2017persample,
  title     = {Strategies for Per-Sample Processing of Audio Graphs in the Browser},
  author    = {Roberts, Charles},
  booktitle = {Proceedings of the 3rd Web Audio Conference (WAC)},
  address   = {London, UK},
  pages     = {72},
  year      = {2017},
  url       = {https://qmro.qmul.ac.uk/xmlui/handle/123456789/26124}
}

@inproceedings{roberts2018metaprogramming,
  title     = {Metaprogramming Strategies for {AudioWorklets}},
  author    = {Roberts, Charles},
  booktitle = {Proceedings of the 4th Web Audio Conference (WAC)},
  address   = {Berlin, Germany},
  year      = {2018},
  url       = {https://webaudioconf.github.io/papers/metaprogramming-strategies-for-audioworklets.pdf}
}

@article{correya2021essentiajs,
  title   = {Audio and music analysis on the web using {Essentia.js}},
  author  = {Correya, Albin and Marcos-Fern{\'a}ndez, Jorge and Joglar-Ongay, Luis and Alonso-Jim{\'e}nez, Pablo and Serra, Xavier and Bogdanov, Dmitry},
  journal = {Transactions of the International Society for Music Information Retrieval},
  volume  = {4},
  number  = {1},
  pages   = {167--181},
  year    = {2021},
  doi     = {10.5334/tismir.111}
}
```

The four papers below were read (Roma and Letz et al. in full; Yi et al. in full from the
arXiv HTML version; Jangda et al. sections 1-4 only).

- Roma (WAC 2022): new AudioWorklets in JavaScript, C++ (Emscripten) and AssemblyScript,
  counting how many run before a reference tone glitches. Plain JavaScript holds up well
  against WebAssembly, and one Wasm call per 128-sample buffer always beats one per sample.
  The "how many before it glitches" method fits a voice stress test of these modes.
- Letz, Orlarey, Fober (WWW '18): Faust compiled straight to WebAssembly and wrapped as Web
  Audio nodes. Outside the browser Wasm DSP runs up to about 66% slower than native C++.
- Yi, Lazzarini, Costello (WAC 2018): Csound compiled with Emscripten, run in an AudioWorklet
  with a `ScriptProcessorNode` fallback. Moving off `ScriptProcessorNode` fixed audio breakups
  under graphics load (reported qualitatively, no numbers).
- Jangda et al. (USENIX ATC 2019): SPEC CPU in Chrome and Firefox; WebAssembly is 1.55x
  (Chrome) and 1.45x (Firefox) slower than native on average. No audio or real-time workloads.

```bibtex
@inproceedings{roma2022audioworklets,
  title     = {Comparing approaches for new {AudioWorklets}},
  author    = {Roma, Gerard},
  booktitle = {Proceedings of the Web Audio Conference (WAC)},
  address   = {Cannes, France},
  year      = {2022},
  doi       = {10.5281/zenodo.6767468}
}

@inproceedings{letz2018faustwasm,
  title     = {{FAUST} Domain Specific Audio {DSP} Language Compiled to {WebAssembly}},
  author    = {Letz, St{\'e}phane and Orlarey, Yann and Fober, Dominique},
  booktitle = {Companion Proceedings of The Web Conference 2018 (WWW '18 Companion)},
  address   = {Lyon, France},
  pages     = {701--709},
  year      = {2018},
  doi       = {10.1145/3184558.3185970}
}

@inproceedings{yi2018waaw,
  title     = {{WebAssembly AudioWorklet Csound}},
  author    = {Yi, Steven and Lazzarini, Victor and Costello, Edward},
  booktitle = {Proceedings of the 4th Web Audio Conference (WAC)},
  address   = {Berlin, Germany},
  year      = {2018},
  eprint    = {1804.11120},
  archivePrefix = {arXiv}
}

@inproceedings{jangda2019notsofast,
  title     = {Not So Fast: Analyzing the Performance of {WebAssembly} vs. Native Code},
  author    = {Jangda, Abhinav and Powers, Bobby and Berger, Emery D. and Guha, Arjun},
  booktitle = {Proceedings of the 2019 USENIX Annual Technical Conference (USENIX ATC '19)},
  pages     = {107--120},
  year      = {2019}
}
```

`yi2018waaw` is listed on arXiv as "WAAW Csound"; the title above is the one other papers cite.
