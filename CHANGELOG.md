# Notflix Theme Changelog

All notable changes to the Notflix Theme for AIOStreams.

## 1.3.1

Tested against AIOStreams nightly 2026.12.05.

### Fixed

- **Bigger gap under Continue watching.** A wide card's caption is hidden while the card is open but still took room, which the panel reserve then added to, so wide rows left about 50px more space under the description than poster rows. The caption box now collapses while the row is focused, so every row leaves the same gap.
- **Bigger gap beside a slid-out card.** The neighbours of an open card were still nudged aside, on top of the card's own margin. They are no longer nudged, and the open card's margins are retuned (`--open-scale-room` `0.6rem` to `0.75rem`, `--open-gap-left` and `--open-gap-right` `0.5rem` to `0`), so the gap matches the normal one. Raise `--open-gap-left` / `--open-gap-right` for extra room for the glow.

## 1.3.0

Tested against AIOStreams nightly 2026.12.05.

### Added

- **Netflix-style hover popup.** The popup that opens over a card when the pointer rests on it now has the picture on top with the logo at its bottom left, and a dark panel below with scores, year, length, a boxed age rating, genres, a two-line description and an inset resume bar. The panel grows a little on cards that have a resume bar, so the bar never touches the text. New tunables: `--preview-panel` (panel colour), `--preview-panel-height` and `--preview-bar-room`. Popups opened by keyboard focus are unchanged.

### Changed

- **Wide cards on Home** (continue watching and similar rows) are bigger: `--wide-card-basis` goes from `24rem` to `28rem`, so their slide-out preview is closer in size to a poster's. The space reserved under the hero follows automatically.
- **Top bar current tab** is now a soft translucent pill with white text instead of a solid white pill with black text, closer to the official Netflix look. Adjust it with the new `--tab-active-bg` tunable.

### Fixed

- Card glow no longer drops to a faint glow when the pointer rests on a poster and it opens into a preview or slide-out card. It now keeps the full glow, matching keyboard focus.

## 1.2.0

Tested against AIOStreams nightly 2026.12.05.

### Added

- **Netflix-style top bar tabs.** When the navigation runs along the top and the app's "show tab names" setting is on, tabs show as text. The current page is a white pill with black text. Search stays an icon and moves to the front. Settings and Account keep their icons.
- **Readable, commented source.** The file now has a table of contents, section headers, comments explaining the open-card and hero rules, and two gotchas (`:has()` cannot be nested inside `:has()`, and `!important` is only used where the app's own utility classes would win).
- **Commented-out optional extras** (off until uncommented):
  - Netflix `#141414` background and Netflix Sans font stack.
  - "No entrance animations" block.

### Changed

- **Neighbour nudge** now uses the CSS `translate` property with a `--s` direction variable instead of `transform: translateX(...)`. Cards still step aside when a neighbour is hovered or focused, but the shift can no longer clash with a card's own scale. No visual difference.

### Removed

- Forced red progress bar fill. Progress bars now follow the Accent setting; set Accent to `#e50914` (Settings > Theme) for Netflix red.

## 1.1.0

- Rounded hero card with backdrop fade, pill dots, larger titles/logos and styled Play/Info buttons.
- Card hover scale, white glow outline, glass sheen and neighbour nudge.
- Expandable row previews with floating logo/title and 3-line overview.
- Watch-state styling: dimmed watched artwork, hidden unwatched counts, favourite heart badge, red progress bars.
- Item page: poster hidden, details moved above the body, reordered action buttons, version badges above titles.
- Discover header cleanup and pill-shaped genre/live-group pickers.
- Minimal player: removed Fit, Statistics and skip buttons, reordered controls, idle clock.
- Shipped minified, without top bar styling.