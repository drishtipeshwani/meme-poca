# Poka Pull

Tear open a glittery lucky-draw packet and pull out a random **BTS GIF photocard** — funny reactions, cute moments, and iconic official MV scenes, with a holographic tilt and rare gold/purple foil packets.

Live site: https://drishtipeshwani.github.io/poka-pull/

> Fan-made · not affiliated with BTS or HYBE.

## Features
- Interactive tear-open foil packet (drag from the notch, tap the strip, or press `Enter`)
- Shuffled deck persisted in `localStorage` so every card appears once before repeats
- Rare gold and purple foil packets (1 in 15 chance)
- Holographic tilt effect on pointer move/drag
- Optional synthesized foil-rip & chime sound effects (off by default, no audio files)
- One-tap GIF saving (share sheet on mobile, download on desktop)
- Keyboard-accessible controls and `prefers-reduced-motion` support

## Updating the GIF Pool
Edit the `CARDS` array near the top of the `<script>` in [`index.html`](index.html):

```js
const CARDS = [
  ['https://giphy.com/gifs/...', 'Short description for screen readers'],
];
```

Each card plays directly from GIPHY (`giphy.mp4`, with `giphy_s.gif` poster and `giphy.gif` fallback/download) with a `via GIPHY` link back to its source page.
