# DiceCore engine

Chromium for DiceLogin, built from [ungoogled-chromium-windows](https://github.com/ungoogled-software/ungoogled-chromium-windows) (BSD-3-Clause) plus `patches/dicelogin`.

`--dice-seed=<text>` gives each profile its own canvas and audio values. The same seed always gives the same values; without it nothing changes.

- Canvas text and shapes made only of curves are drawn up to 0.3 % larger or smaller; text also moves up to 0.4 pixels sideways.
- The output of the audio compressor is up to 0.01 % louder or quieter.
- The change happens while drawing or calculating, not when a page reads the result. Flat colours, straight shapes, images and silence stay exact.

Each of these switches is for one profile; without it nothing changes.

- `--dice-cores=<n>` (1 to 64): `navigator.hardwareConcurrency` in pages and workers.
- `--dice-memory=<GB>` (2, 4, 8, 16 or 32): `navigator.deviceMemory` and the `Device-Memory` client hint.
- `--dice-hide-local-voices`: `speechSynthesis.getVoices()` leaves out the voices installed with this computer's system.
- `--dice-webgl` (with `--dice-seed`): everything WebGL draws is up to 0.1 % larger or smaller, so the same scene gives each profile its own picture. The page's shader text, as `getShaderSource()` gives it, doesn't change.
- `--dice-gpu-vendor=<text>` and `--dice-gpu-renderer=<text>`: the graphics card that `WEBGL_debug_renderer_info` reports.
- `--dice-hide-webgpu`: `navigator.gpu.requestAdapter()` gives no adapter, as on a computer whose card WebGPU doesn't support.
- `--dice-fonts-os=mac` or `linux`: websites find that system's usual fonts, drawn with a Windows font of the same kind (Helvetica with Arial, Menlo with Consolas), and none of the fonts only Windows has.
- `--dice-standard-fonts`: websites find only the font families that come with every Windows 10 and 11; fonts that Office, other programs or the user added are not found. Fallback for characters a font lacks is unchanged.

`dicelogin-engine.json` next to `chrome.exe` lists the switches of this build, so DiceLogin knows what it may use.

Not changed: element sizes. ungoogled-chromium's own feature for the graphics card name is available but not used.

Build: run the `build-x64` workflow by hand. It takes 14 to 33 hours on GitHub's machines.
