# Databender

Open a picture as text, cut, paste and break its bytes, and watch the image glitch live.

Everything runs in your browser. Images are never uploaded anywhere.

## Features

- **Live text editing.** The image file is shown as text. Edit it like a text file and the picture redraws as you type.
- **Two-way selection.** Drag across the picture to select the bytes that draw that area. Select text to see which part of the picture it draws.
- **Glitch lab.** Buttons that edit the JPEG's blocks directly:
  - **Colour bands** and **Burn / Blow out** shift the colour or brightness.
  - **Slide** and **Drag down** move or repeat blocks.
  - **Pixelate** and **Crunch** strip or exaggerate detail.
  - **Flip hue** swaps colours for their opposites.
  - **Surprise me** applies several at once.
  - **Photocopy**, **Negative**, **1-bit** and **Grey stripes** push contrast, invert brightness, snap blocks to dark or light, or drain colour in stripes.
  - **Recipe + Generate** applies a chosen mix (colour storm, tears, burn and blow out…) to the picture, stacking on top of what's there (or re-rolling from the original if you tick that option).
- **Collapsible panels.** The glitch lab and the three video-generation steps fold away with a click on their title, and stay folded next time.
- **Black & white switch.** While it's on, every effect, recipe and permutation comes out black and white.
- **Header lock.** The first bytes of the file stay locked so the picture keeps loading. You can unlock them.
- **Video generation.** Upload a batch of pictures and/or generate glitched permutations of any of them. Play them as a flickering reel (steady shuffle, jittery bursts or in order) add video feedback (echo, glow, light or shadow trails), and record it as a video in square, 4:5 or 9:16 format.
- **Send to Sonify** (on the GitHub Pages site). Opens the picture in
  [Sonify](https://gdinello.github.io/sonify/) as sound, either as raw pixels (an uncompressed BMP)
  or as the file itself. Edit it there as audio, then **Send to Databender** brings it back as a
  glitched picture.
- **Bake.** Saves the glitched look as a clean JPEG, so new edits stack on top.

## Running it

It's a single file, `index.html`, with no build step. Open it in a browser, or serve it from any static host.

When it's served from a website, the page checks for a newer version when it opens and whenever you come back to it, and offers a **Reload** bar. That matters for Home Screen web apps on iPhone, which otherwise keep showing an old copy.
