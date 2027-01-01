# Changelog

## 1.1.4 - 2027-01-01

### Fixes
- **`animations: false`** stops everything that moves in the card: its transitions too, and what still moved outside the illustrated header. Its states and its buttons stay.

### Performance
- The JavaScript files of the release are minified: they are about a quarter smaller, so dashboards download and read them faster. Nothing else changes.

## 1.1.3 - 2026-12-27

### Fixes
- With the classic header (`illustration: false`), a page scrolled to its end no longer moves up when the card is drawn again.
- When a value changes, the card is updated in place instead of being written again: hover, focus, scroll and animations are kept.

## 1.1.2 - 2026-12-27

### Performance
- The card is no longer written again when an update changes nothing it shows, such as a sensor's last decimals.

## 1.1.1 - 2026-12-26

### Fixes
- The dashboard no longer jumps back up when the card is drawn again.

## 1.1.0 - 2026-12-22

### Features
- The illustrated header is redrawn as a field of solar panels, day and night.
- The sun follows its dashed arc through the day, its rays turning and its light running to the panels while they produce; grey clouds gather around it below the forecast, the moon takes its place once it has set.
- The picture fades in right of the text, whatever the length of the title and the width of the card.

## 1.0.8 - 2026-12-13

### Fixes
- Mini card: `illustration: false` now applies to the collapsed view too. Only the expanded view honoured it: the collapsed card kept the illustrated header. It now shows the plain compact header — the ring of today's forecast already produced around the state badge, the title, the status and the energy chips — and the zoom button works as before.

## 1.0.7 - 2026-12-10

### Fixes
- Translations: a card built while its language was still loading — not yet in the page (masonry view, a view kept in cache, a cold start of the iOS app) — is now redrawn in its language once the file is in, instead of staying in English. A language file that fails to load is fetched again after 1, 2, 4, 8 then 16 s, and the language picked in Home Assistant is fetched at once along with the page's.
- Visual editor: the option labels are translated again once the language's file is in.

## 1.0.6 - 2026-12-10

### Fixes
- Status pill: placed again whenever the card's width changes, even by a fraction of a pixel. The width was rounded, so a card crossing a CSS breakpoint by a quarter of a pixel kept the old placement, the title cut beside the label.
- Status pill: a title or a label cut by less than a pixel is now seen — their whole widths are measured from their text (fractional), not from the whole-pixel scroll and client widths.

## 1.0.5 - 2026-11-27

### Fixes
- Tiles have the 10 px corner radius shared by the ha-* cards.

## 1.0.4 - 2026-11-24

### Fixes
- The production follows the `production` sensor live (#6). The recorder compiles an hour's statistics only once the hour is over, so the energy produced today moved once an hour; the hour under way now comes from the sensor's live reading, minus its reading at the end of the hour before (a drop of more than 10 % is a reset, as for the recorder — a daily sensor at midnight starts again from 0; a smaller one adds nothing, so a counter's glitch is not counted as energy). A `production` sensor set in the config is still the one read, the Energy dashboard's solar source only when none is set.

## 1.0.3 - 2026-11-24

### Maintenance
- The card source is split into ES modules: `src/shared/` (entry `src/shared/index.js`), cut at its sections, with the translations in one file per language (`i18n/<lang>.js`). `scripts/bundle.mjs` concatenates them back, in their original order, into the same single file and per-language files as before; the tests evaluate that bundle.

## 1.0.2 - 2026-11-22

### Performance
- Card picker: the previews are back (`preview: true`), and light. Each card's preview is drawn only once it scrolls into view of Home Assistant's card picker, which otherwise builds the preview of every card at once: until then it holds Home Assistant's state (no render, no history request, no animation). On a dashboard or in the card editor the card is drawn as before.

## 1.0.1 - 2026-11-22

### Performance
- Card picker: the cards no longer ask Home Assistant for a live preview (`preview: false` in `window.customCards`). The picker drew every card at once (history requests, animations), which made the list slow to open; it now shows each card's description instead.

## 1.0.0 - 2026-11-22

### Features
- First release: `solar-forecast-card` and `solar-forecast-mini-card`. Today hour by hour as a ribbon coloured by the sun, the hours already produced faded, the marker of now and the best window to run appliances; produced, still to come and the power now; tomorrow and the day after as thinner ribbons; an illustrated header whose sun follows the time of day. Forecast.Solar, Solcast and Open-Meteo Solar Forecast, the hour by hour forecast from their sensors or from the Energy dashboard, the actual production from the recorder.
