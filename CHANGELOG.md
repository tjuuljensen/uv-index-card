# Changelog

## 1.3.1 - 2026-12-22

### Added

- Added Russian (`ru`) and Ukrainian (`uk`) translations by [@TheLightTwist](https://github.com/TheLightTwist) in [#4](https://github.com/tjuuljensen/uv-index-card/pull/4).

## 1.3.0 - 2026-12-22

### Added

- Added `layout` option with `full`, `compact`, and `icon` layouts.
- Added `show_name`, `show_index`, and `show_risk` options for controlling visible text elements.
- Added `decimals` option for UV index formatting, clamped from 0 to 3 decimal places.
- Added Lovelace editor controls for layout, decimals, and text visibility options.
- Added Danish and incorporated Catalan, Spanish, Finnish, Hebrew, Norwegian, Polish, Brazilian Portuguese, Slovak, and Slovenian translations from outstanding upstream PRs.
- Added layout screenshots and editor screenshots for the README.

### Changed

- Refactored card rendering into clear TypeScript methods for full, compact, icon, pyramid, risk, and formatting behavior.
- Centered the pyramid and optional text together in the icon layout with an 8px gap.
- Centered the pyramid and visible readings in the full layout with a 24px gap. Hiding both readings centers the pyramid alone.
- The full layout now shows a header only for a nonblank name. Set `name: UV Index` to restore the previous default title.
- Compact layout now uses a native Home Assistant card-like text/value layout with the pyramid on the right.
- Pyramid rendering preserves the fixed SVG aspect ratio and full UV index threshold granularity.
- README now documents layouts, editor usage, installation, language support, and development workflow.
- Repository metadata and GitHub Actions workflows have been updated for current fork maintenance and HACS-oriented validation.

### Fixed

- Avoid treating `unknown`, `unavailable`, empty, or non-numeric entity states as UV index 0.
- Fixed inactive low-risk pyramid segments so only active low-risk segments render green.
- Removed unused tap action bookkeeping while preserving configured card actions.
- Removed the debug-only warning/error toggles from the visual editor while keeping developer support in YAML.
