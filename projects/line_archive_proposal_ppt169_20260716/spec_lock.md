# Execution Lock

## canvas
- viewBox: 0 0 1280 720
- format: PPT 16:9

## mode
- mode: pyramid

## visual_style
- visual_style: soft-rounded

## colors
- bg: #FFFFFF
- surface: #F2F8F7
- tint_bg: #E3F0EE
- primary: #00796B
- primary_dark: #004D40
- accent: #F5A623
- secondary_accent: #4DB6AC
- text: #263238
- text_secondary: #5C6B70
- text_tertiary: #90A4AE
- border: #D5E5E2
- success: #2E7D32
- warning: #C05621
- line_brand: #06C755

## typography
- font_family: "Yu Gothic", "Hiragino Kaku Gothic ProN", Meiryo, sans-serif
- code_family: Consolas, "Courier New", monospace
- body: 24
- title: 42
- subtitle: 32
- lead: 30
- annotation: 18
- footnote: 16
- hero_number: 48
- cover_title: 72

## icons
- library: tabler-filled
- brand_library: simple-icons
- inventory: message, message-chatbot, file-description, sparkles, cloud, list-details, dashboard, clock, copy, user, circle-check, shield-check, lock, shield-lock, clipboard-list, database, coin-yen, rosette-discount-check, alert-triangle, flag, calendar-event, zoom-check, click, circle-key, external-link, search, label, bulb, archive, folder, bolt
- brand_inventory: line, googledrive

## page_rhythm
- P01: anchor
- P02: dense
- P03: dense
- P04: dense
- P05: dense
- P06: breathing
- P07: dense
- P08: dense
- P09: dense
- P10: dense
- P11: dense
- P12: anchor

## page_charts
- P02: vertical_list
- P03: comparison_table
- P04: process_flow
- P07: numbered_steps
- P08: labeled_card
- P09: kpi_cards
- P10: vertical_list
- P11: chevron_process

## forbidden
- Mixing icon libraries
- rgba()
- `<style>`, `class`, `<foreignObject>`, `textPath`, `@font-face`, `<animate*>`, `<script>`, `<iframe>`, `<symbol>`+`<use>`
- `<g opacity>` (set opacity on each child element individually)
- HTML named entities in text (`&nbsp;`, `&mdash;`, `&copy;` …) — raw Unicode only; escape `& < >` as `&amp; &lt; &gt;`
