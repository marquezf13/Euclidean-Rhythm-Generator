# Design system

## Direction

A mathematical figure is the interface's main event. The experience uses the visual grammar of the supplied reference: numbered points around a polygonal cycle, filled hit nodes, and dark chords connecting hits in order.

## Color

- White canvas: `#ffffff`
- Primary ink: `#171717`
- Ring and rules: `#777777` and `#d3d3d3`
- Supporting text: `#666666`
- Focus indicator: `#1d5fc4`
- Validation errors use a dark red and remain text-labeled.

Keep the generated diagram monochrome so it stays close to the reference and reproduces clearly in a written math explanation.

## Typography

Use the system UI sans-serif stack throughout. Rhythm notation and numeric labels use tabular figures. Diagram labels are centered on their positions and scale down modestly for denser cycles.

## Geometry

The image is a square SVG with a centered polygonal perimeter. Step labels sit outside the perimeter; hollow circles represent rests, filled circles represent hits, and heavier chords connect consecutive hits. Optional interval counts sit beside the chords. Keep a white background in exported files.

## Layout

Present K and N inputs before the diagram on narrow screens and beside it on wider screens. The diagram remains the largest object in the workspace. Keep playback controls, captions, and export actions simple and legible without enclosing the image in a decorative card.

## Interaction

Generate on explicit form submission, validate whole-number values with `0 <= K <= N` and `1 <= N <= 32`, and announce errors and export results accessibly. Let readers show or hide interval counts. Export the current diagram as SVG or a 1280-by-1280 PNG. Playback is optional, uses synthesized Web Audio instruments, treats each diagram step as a 16th note at the selected BPM, and can add hi-hat on rest steps. Mark the active step on the diagram without including the playhead in exported images.
