# DiceCore engine

Chromium for DiceLogin, built from [ungoogled-chromium-windows](https://github.com/ungoogled-software/ungoogled-chromium-windows) (BSD-3-Clause) plus `patches/dicelogin`.

`--dice-seed=<text>` gives each profile its own canvas and audio values. The same seed always gives the same values; without it nothing changes.

- Canvas text and shapes made only of curves are drawn up to 0.3 % larger or smaller; text also moves up to 0.4 pixels sideways.
- The output of the audio compressor is up to 0.01 % louder or quieter.
- The change happens while drawing or calculating, not when a page reads the result. Flat colours, straight shapes, images and silence stay exact.

Not changed: WebGL pictures, fonts and element sizes. ungoogled-chromium's own feature for the graphics card name is available but not used.

Build: run the `build-x64` workflow by hand. It takes 14 to 33 hours on GitHub's machines.
