# Euclidean Rhythm Plotter

A small, browser-based tool for making circular diagrams of Euclidean rhythms. Choose `K` hits and `N` steps, generate the diagram, and download it as an SVG or PNG for a paper, presentation, or website.

## Use the diagram generator

1. Enter `K`, the number of hits, and `N`, the number of steps.
2. Select **Generate diagram**.
3. Optionally hide the interval counts.
4. Download the image as SVG (scalable) or PNG (1280 × 1280).

`K` must be a whole number from `0` to `N`; `N` must be from `1` to `32`. Step labels start at `0`.

## Run locally

No dependencies or build step are needed. From the project directory, start a local static server:

```sh
python3 -m http.server 8000
```

Open <http://localhost:8000> in a browser.

## Publish it as a website

This project is a static website: `index.html` is the entry point, and it can be served by GitHub Pages or another static web host.

To publish it with GitHub Pages:

1. Open the repository’s **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and the `/(root)` folder, then save.
4. Wait for the Pages deployment to finish. The site should be available at <https://marquezf13.github.io/Euclidean-Rhythm-Generator/>.

Once published, share that URL so visitors can generate and download their own diagrams. You can also embed the tool in another page:

```html
<iframe
  src="https://marquezf13.github.io/Euclidean-Rhythm-Generator/"
  title="Euclidean rhythm diagram generator"
  width="100%"
  height="900"
  loading="lazy"
></iframe>
```

For a paper or a page that only needs the result, download an SVG or PNG and add that image directly instead of embedding the interactive tool.
