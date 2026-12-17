[readme.md](https://github.com/user-attachments/files/36521135/readme.md)
# When Ripples Meet

An interactive physics sandbox and explorable explanation about **wave interference**. Drag two wave sources around a live ripple tank, drop extra pebbles into the water, toggle Double-Slit mode, and actually *hear* constructive interference, 180° cancellation, and acoustic beats in your browser.

Built for [Hack Club Explorables](https://hackclub.com/).

## What you can do

- **Drag A, B, and M:** Move the two wave sources (`A` and `B`) and the virtual microphone probe (`M`) anywhere on the canvas (works with mouse and touch).
- **Drop Pebble Ripples:** Click or tap on empty water to spawn expanding ripples that interfere with the main waves.
- **Live Oscilloscope:** Watch Wave A, Wave B, and their combined sum (`A+B`) in real time at the microphone's position.
- **Quiet Zones & Wave Rays:** Toggle dashed nodal lines where waves cancel out, plus `A → M` and `B → M` measurement rays with a live path-difference readout (`Δd` in wavelengths).
- **Double-Slit Mode:** Switch to a barrier with two adjustable openings to see classic diffraction fringes.
- **Real-Time Audio:** Turn on **Listen at M** (powered by the Web Audio API) to hear cancellation and acoustic beating as you adjust frequency, phase, and detune.
- **Pause & Step:** Freeze time or nudge the simulation forward frame by frame.

## Running it locally

Everything lives in a single self-contained `index.html` file—no build tools or dependencies required.

1. Clone or download this repository.
2. Open `index.html` directly in any modern browser (or use the **Live Server** extension in VS Code).

## Built with

- HTML5 Canvas
- Web Audio API
- Vanilla JavaScript
- Tailwind CSS (via CDN)
