# Design notes

## Source snapshot

- Qoder CN 0.6.9 (Electron 43.8.4, Windows)
- `resources/app.asar → out/renderer/assets/styles-qYRAPK9X.css` (472,984 bytes)
- `data-theme` states used: `forest-light`, `forest-dark`, `mint-light`, `mint-dark`, `bee-light`, `bee-dark`, `light-parchment`, `parchment-dark`
- CSS custom-property root tokens extracted per state: 199 / 204 / 198 / 204 / 199 / 204 / 199 / 204

The community Qoder 0.6.9 semantic names in [OddlyLabs/QoderDesign](https://github.com/OddlyLabs/QoderDesign) were used to assign readable roles (`bg-layout`, `text`, `primary`, `border`, etc.) to the hashed Qoder CSS variables. The mapping in `client.js` defines 132 DSH tokens per palette. It is a hand-written semantic mapping, not an automatic one-to-one rename.

## What is mapped

- surfaces: `bg-base`, `bg-layer-1..3`, `bg-overlay`, `card-fill`, code/markdown and diff surfaces
- text and icons: `label-primary/secondary/tertiary/caption`, menu icon, link
- borders: `border-l1..l4`, selected border
- actions: primary button fill/hover, ghost states, info button, state business/success/warn/error
- sidebar, menu, bubble, input and selector surface tokens
- interactive hover/active, scrollbar and chart accents

Qoder-side effects such as window gradients, the squircle corner scale and custom font families are intentionally not applied in v1. They live outside the colour alias layer and need separate, scoped stylesheet work.

## Safety

The bundle has no dependencies and no install scripts. It makes no network requests and does not read files or credentials. The only persistence is a palette name in `localStorage`.
