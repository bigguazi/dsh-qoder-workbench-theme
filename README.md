# dsh-qoder-workbench-theme

An unofficial **DeepSeek Harness (DSH)** client theme built from the palette tokens of **Qoder CN 0.6.9**.

Qoder 的森林、薄荷、蜜蜂、羊皮纸四套配色（各含浅色/深色）被映射为 132 个 DSH 设计令牌，并在 DSH 侧栏提供配色切换器。

## Palette

| Palette | light canvas | dark canvas | accent |
| --- | --- | --- | --- |
| Forest / 森林 | `#ffffff` | `#191b1a` | `#4b6f5a` / `#4d9c61` |
| Mint / 薄荷 | `#f9fbf9` | `#0b110e` | `#4fa98f` / `#62c9a8` |
| Bee / 蜜蜂 | `#ffffff` | `#10110e` | `#e0c65c` in dark |
| Parchment / 羊皮纸 | `#fbfbfa` | `#151310` | `#c96442` / `#e08a68` |

Each palette replaces 132 DSH tokens: background layers, cards, text tiers, borders, buttons, status colors, the sidebar, code blocks, diffs and scrollbars. Every token is supplied as a `{ light, dark }` pair.

## Install

From the command line:

```sh
dsh plugin --profile desktop add github:bigguazi/dsh-qoder-workbench-theme
```

Or use **Plugins → Add plugin / local directory** with a checkout of this repository, then enable `dsh-qoder-workbench-theme`.

After enabling, expand the DSH sidebar. A **Qoder 配色** row with four swatches appears under **New Session**. Click a swatch to switch palette; the choice is remembered in `localStorage` (`dsh-qoder-workbench-theme.palette`).

- Light / dark / system stays controlled by DSH's own **Settings → General → Appearance**.
- Disable the bundle to restore the stock DSH appearance.
- Requires DSH `>=0.3.0-rc.3 <0.4.0` (developed on 0.3.0-rc.3).

## How it works

- Client-only bundle: `client.js` + an empty `index.js` host half. No network, no credentials, no host service, no new settings file.
- `ctx.theme.overrideTokens('dsh-qoder-workbench-theme', tokens)` supplies light/dark pairs for each palette; DSH's theme service composes the active palette over its built-in light or dark theme.
- One `sidebar.session.action` slot occupant adds the palette row. It returns the untouched `children` when the sidebar is collapsed.
- Removing the plugin disposes its token layer, stylesheet and root attribute.

## Scope and limitations

This is a **colour layer**, not a pixel copy of Qoder: layout, sidebar structure, artwork and typography are still DSH's. v1 does not include Qoder's window gradients (e.g. Bee light's yellow-to-blue backdrop), corner radii or bundled fonts. The values are sourced from Qoder CN 0.6.9's local `app.asar` CSS and cross-checked with the community [OddlyLabs/QoderDesign](https://github.com/OddlyLabs/QoderDesign) 0.6.9 semantic palette.

This project is not affiliated with Qoder. Qoder and its marks belong to their owners. Code and documentation are MIT-licensed; see [LICENSE](./LICENSE).

## Files

- `client.js` — palette data, `ctx.theme.overrideTokens(...)` layer, persisted store, sidebar switcher.
- `index.js` — empty host half.
- `cordis.patch.yml` — inserts the `qoder-workbench-theme` row.
- `locale/{en,zh}.json`, `icon.svg`, `assets/icon-180.png` — Plugin Manager display metadata.
- `docs/DETAIL.md`, `docs/DESIGN-NOTES.md` — in-app detail page and source notes.
