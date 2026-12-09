# Notflix Theme Changelog

All notable changes to the Notflix Theme for AIOStreams.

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