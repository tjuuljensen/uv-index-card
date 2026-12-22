# UV Index Card

A custom Lovelace card for Home Assistant that renders the current UV index as a pyramid-style visual card. This fork continues active development of the original project with an updated visual editor, additional layouts, and broader language support.

[Latest Release](https://github.com/tjuuljensen/uv-index-card/releases/latest) |
[Release History](https://github.com/tjuuljensen/uv-index-card/releases) |
[License](LICENSE)

## Features

- Visual Lovelace editor with live preview.
- `full`, `compact`, and `icon` layouts.
- Optional name, index, and risk visibility controls.
- Configurable decimal precision from `0` to `3`.
- Graceful handling of `unknown`, `unavailable`, and non-numeric states.
- Tap, hold, and double-tap action support.
- Extended translation coverage from upstream community PRs.

[Compare layouts and YAML examples](#screenshots)

<!-- ha-marketplace:exclude-start -->

## Installation

Choose one installation method to avoid loading the card twice.

### Home Assistant Marketplace

The [Marketplace](https://www.home-assistant.io/integrations/marketplace/) is built into Home Assistant 2026.11 and later. Sign in as an administrator and use the button below to open this fork.

[![Open UV Index Card in Home Assistant Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=tjuuljensen&repository=uv-index-card&category=plugin)

To find the same repository from Home Assistant, open **Settings > Marketplace** and select **Add from link**. Enter `https://github.com/tjuuljensen/uv-index-card` in **GitHub link** and select **Add**. Connect GitHub if prompted. If asked for a type, choose **Dashboard** and select **Add** again.

1. Open **UV Index Card** by `tjuuljensen` and select **Install**.
2. Review the version and confirm **Install**.
3. Marketplace registers the dashboard resource automatically. If you manage resources in YAML, add the resource shown in the installation dialog instead.

### Manual installation

1. Download [`uv-index-card.js` from the latest release](https://github.com/tjuuljensen/uv-index-card/releases/latest/download/uv-index-card.js).
2. Save it as `/config/www/uv-index-card.js`. If you just created the `www` folder, restart Home Assistant once.
3. Under **Settings > Dashboards**, open the top-right menu and select **Resources > Add resource**. Enter `/local/uv-index-card.js` and choose **JavaScript module**.

If you [manage resources in YAML](https://contributors.home-assistant.io/frontend/custom-ui/resources/#in-yaml), add this entry to your existing `lovelace.resources` list instead of step 3 and run `lovelace.reload_resources`.

```yaml
- url: /local/uv-index-card.js
  type: module
```

<!-- ha-marketplace:exclude-end -->

## Quick Start

After installation, reload your browser, edit the dashboard and select **Add card > UV Index Card**. Choose your UV index sensor in the visual editor. For YAML, replace `sensor.openuv_current_uv_index` with your sensor's entity ID.

### Minimal Configuration

The default full layout has no title. It centers the pyramid beside the index and risk.

![Full layout without a title showing a UV index of 1.2 and low risk](docs/images/uv-index-card.png)

```yaml
type: custom:uv-index-card
entity: sensor.openuv_current_uv_index
```

## Screenshots

These four dashboard examples show the same UV reading of 11.3 (Extreme).

### Full Layout with a Title

![Full card with a UV Index title and labeled index and risk readings beside the pyramid](docs/images/uv-index-card-full-named.png)

```yaml
type: custom:uv-index-card
entity: sensor.openuv_current_uv_index
layout: full
name: UV Index
```

### Compact Layout

![Compact card with the name, reading and risk on the left and the pyramid on the right](docs/images/uv-index-card-compact.png)

```yaml
type: custom:uv-index-card
entity: sensor.openuv_current_uv_index
layout: compact
name: UV Index
decimals: 1
show_name: true
show_index: true
show_risk: true
```

### Icon with Text

![Name, UV reading and risk centered together with a small pyramid](docs/images/uv-index-card-icon.png)

```yaml
type: custom:uv-index-card
entity: sensor.openuv_current_uv_index
layout: icon
name: UV Index
show_name: true
show_index: true
show_risk: true
```

### Icon without Text

![A centered UV pyramid with no text](docs/images/uv-index-card-icon-no-text.png)

```yaml
type: custom:uv-index-card
entity: sensor.openuv_current_uv_index
layout: icon
```

The icon layout hides text by default. When switching layouts in the visual editor, turn off **Show name**, **Show index** and **Show risk** if they are still enabled.

### Visual Editor

![Visual editor with layout and visibility controls and a live card preview](docs/images/uv-index-card-editor.png)

## Configuration

| Option | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `type` | string | Yes |  | Must be `custom:uv-index-card` |
| `entity` | string | Yes |  | UV index entity to render |
| `name` | string | No | None in `full`, `UV Index` otherwise | Optional full card header or inline label |
| `language` | string | No | Home Assistant language | Force a translation code |
| `layout` | string | No | `full` | One of `full`, `compact`, `icon` |
| `show_name` | boolean | No | `true` for `full` and `compact`, `false` for `icon` | Show the configured name |
| `show_index` | boolean | No | `true` for `full` and `compact`, `false` for `icon` | Show the numeric UV value |
| `show_risk` | boolean | No | `true` for `full` and `compact`, `false` for `icon` | Show the localized risk label |
| `decimals` | number | No | `1` | Decimal precision from `0` to `3` |
| `tap_action` | object | No | `more-info` | Action to run on tap |
| `hold_action` | object | No |  | Action to run on hold |
| `double_tap_action` | object | No |  | Action to run on double tap |

### Layout Notes

- `full` centers the pyramid and readings together. Leave Name empty to omit the header. Set `name: UV Index` to keep the previous default title, or use a location such as `Garden`. Set `show_name: false` to hide a configured title.
- `compact` keeps the text on the left and the pyramid on the right with 16px padding.
- `icon` centers the pyramid alone by default. Optional text stays next to the pyramid as a centered group.
- If the entity state is `unknown`, `unavailable`, empty, or non-numeric, the card stays visible and renders `N/A`.

## Supported Languages

| Language | Code | Contributor |
| --- | --- | --- |
| Catalan | `ca` | [@carlesfernandez](https://github.com/carlesfernandez) |
| Czech | `cs` | [@MiisaTrAnCe](https://github.com/MiisaTrAnCe) |
| Danish | `da` | [@tjuuljensen](https://github.com/tjuuljensen) |
| German | `de` | [@t1gr0u](https://github.com/t1gr0u) |
| English | `en` | [@t1gr0u](https://github.com/t1gr0u) |
| Spanish | `es` | [@vmbajop](https://github.com/vmbajop) |
| Finnish | `fi` | [@PolarFox](https://github.com/PolarFox) |
| French | `fr` | [@t1gr0u](https://github.com/t1gr0u) |
| Hebrew | `he` | [@EarthGoodness](https://github.com/EarthGoodness) |
| Hungarian | `hu` | [@erelke](https://github.com/erelke) |
| Italian | `it` | [@SiriosDev](https://github.com/SiriosDev) |
| Norwegian Bokmal | `nb` | [@kilrolf](https://github.com/kilrolf) |
| Dutch | `nl` | [@WoBBeLnl](https://github.com/WoBBeLnl) |
| Polish | `pl` | [@madkrystiank](https://github.com/madkrystiank) |
| Portuguese | `pt` | [@ViPeR5000](https://github.com/viper5000) |
| Brazilian Portuguese | `pt-BR` | [@hudsonbrendon](https://github.com/hudsonbrendon) |
| Russian | `ru` | [@TheLightTwist](https://github.com/TheLightTwist) |
| Slovak | `sk` | [@milandzuris](https://github.com/milandzuris) |
| Slovenian | `sl` | [@palfyz](https://github.com/palfyz) |
| Swedish | `sv` | [@el97](https://github.com/el97) |
| Ukrainian | `uk` | [@TheLightTwist](https://github.com/TheLightTwist) |

## Development

```bash
npm ci
npm run build
```

The GitHub Actions workflows check the build, validate the repository for Marketplace and bundle the card for each release.

## Credits

- Original card by [@t1gr0u](https://github.com/t1gr0u)
- Based on the custom card boilerplate from [@iantrich](https://github.com/iantrich)
