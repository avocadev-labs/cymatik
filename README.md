# cymatik

A native macOS desktop synthesizer and sound visualizer in Rust. All DSP is hand-written: crates
are used only for plumbing such as audio I/O, the GUI, the FFT and ring buffers. The goal is to
learn how sound works by building it and measuring it, with a strong emphasis on display, live
measurement and an editable mapping from sound to colour.

## Build and run

| Task | Command |
| --- | --- |
| Build | `cargo build --release` |
| Run (interactive keyboard synth) | `cargo run --release` |
| Test | `cargo test` |
| Lint | `cargo clippy --all-targets -- -D warnings` |

Requires the Rust toolchain.

## Where things are

- `src/dsp/`: the hand-written primitives (oscillators, noise, envelopes, filter, voice); see `src/dsp/README.md`.
- `src/audio/`: device setup and the real-time render callback.
- `src/measure.rs`, `src/scope_buffer.rs`: measurement and the audio-to-display buffer.
- `src/looper.rs`, `src/colormap/`: the looper and the sound-to-colour map.
- `tests/`: integration tests for the DSP.
- `CLAUDE.md`: the full layout and conventions.
