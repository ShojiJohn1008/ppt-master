# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## mode
- mode: instructional

## visual_style
- visual_style: soft-rounded

## colors
- bg: #FFFFFF
- surface: #EEF4F9
- primary: #1F4E79
- secondary_accent: #2E75B6
- accent: #B5500D
- warning: #C0392B
- success: #257247
- text: #333333
- text_secondary: #5F6B76
- text_tertiary: #8A939B
- border: #D5DEE7

## typography
- font_family: Meiryo, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Microsoft YaHei"
- code_family: Consolas, "Courier New", monospace
- body: 24
- title: 40
- subtitle: 30
- lead: 28
- subheading: 26
- annotation: 18
- footnote: 16

## icons
- library: tabler-filled
- inventory: settings, user, eye, binoculars, alert-triangle, circle-check, circle-x, truck, box-multiple, message, bulb

## page_rhythm
- P01: dense

## page_charts
- P01: process_flow

## forbidden
- Mixing icon libraries
- rgba()
- `<style>`, `class`, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<script>`, `<iframe>`, `<symbol>`+`<use>`
- `<g opacity>` (set opacity on each child element individually)
- HTML named entities in text (`&nbsp;`, `&mdash;`, `&copy;`, `&ndash;`, `&reg;`, `&hellip;`, `&bull;` …) — write as raw Unicode (`—`, `©`, `→`, NBSP, etc.); XML reserved chars `& < > " '` must be escaped as `&amp; &lt; &gt; &quot; &apos;`
