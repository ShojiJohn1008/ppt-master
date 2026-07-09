# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## mode
- mode: instructional

## visual_style
- visual_style: swiss-minimal

## colors
- bg: #FFFFFF
- primary: #000000
- accent: #E60000
- surface: #EFEFEF
- text: #000000
- text_secondary: #595959
- border: #B7B7B7

## typography
- font_family: Meiryo, "Hiragino Kaku Gothic ProN", sans-serif
- body: 32
- title: 60
- lead: 36
- annotation: 24
- footnote: 18

## page_rhythm
- P01: breathing
- P02: dense
- P03: breathing
- P04: dense
- P05: breathing
- P06: dense

## page_charts
- P01: process_flow
- P03: process_flow
- P05: process_flow
- P06: basic_table

## forbidden
- Icons (`<use data-icon>`) — this deck uses no icon library
- Images — this deck uses no image assets (all diagrams are native SVG shapes)
- Rounded corners (rx > 0) — swiss-minimal + user's existing slide style
- Gradients, shadows, decorative blocks
- Colors outside the `colors` section
- rgba()
- `<style>`, `class`, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<script>`, `<iframe>`, `<symbol>`+`<use>`
- `<g opacity>` (set opacity on each child element individually)
- HTML named entities in text (`&nbsp;`, `&mdash;` …) — raw Unicode only; XML reserved chars escaped as `&amp; &lt; &gt; &quot; &apos;`
