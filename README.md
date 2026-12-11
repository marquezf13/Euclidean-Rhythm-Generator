# Euclidean Rhythm Plotter

A small, browser-based tool for making circular diagrams of Euclidean rhythms. Choose `K` hits and `N` steps, generate the diagram, and download it as an SVG or PNG for a paper, presentation, or website.

## Use the diagram generator

1. Enter `K`, the number of hits, and `N`, the number of steps.
2. Select **Generate diagram**.
3. Optionally hide the interval counts.
4. Optionally select an instrument and BPM, enable hi-hat on rests, then choose **Play rhythm**. Stop playback at any time.
5. Download the image as SVG (scalable) or PNG (1280 × 1280).

`K` must be a whole number from `0` to `N`; `N` must be from `1` to `32`. Step labels start at `0`.
Playback is synthesized in your browser and includes kick, snare, closed hi-hat, woodblock, clave, and bass sounds. Tempo is measured in beats per minute; each diagram step is a 16th note, so four steps make one beat. When enabled, hi-hat plays on every step without a hit. No audio files or server-side audio processing are required.

## Run on GitHub Pages

Open <https://marquezf13.github.io/Euclidean-Rhythm-Generator/> in a browser.

## Run locally

No dependencies or build step are needed. From the project directory, start a local static server:

```sh
python3 -m http.server 8000
```

Open <http://localhost:8000> in a browser.
