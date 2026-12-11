# Notflix Theme Changelog

All notable changes to the Notflix Theme for AIOStreams.

## 1.4.0

Tested against AIOStreams nightly 2026.12.05.

### Added
- **Hero hover and focus effect.** On Home (desktop, rotating hero only), hovering or focusing the hero card gives it the same white glow as the posters and a slight lift, and opens the description from 2 to 4 lines. The text is anchored at the bottom, so it grows upward and nothing around the card moves. The lift is switched off for people who use reduced motion. New tunable: `--hero-lift` (set to `1` to turn it off).
- **Hero card on TV.** The rounded hero card, its text and buttons, and the hero focus effect (the glow, the lift, and the description opening smoothly) now also apply on a TV (rotating hero only), where the remote's focus acts as hover. They never applied there before, because a TV has no pointer and the desktop rules need one. A TV always lays the page out at 1280 x 720 whatever its resolution, so the same sizes work on every TV. Its height is set by `--tv-hero-height` (71vh, about the share Netflix's own TV home gives it, so only the first row's title peeks out below), and the description is a narrower column (`32rem`) that shows 3 lines, opening to 4. Rows are unchanged on TV.
- **Netflix-style top bar on TV.** The profile (a slightly smaller button, with a square-cornered picture and a drop-down arrow beside it) now sits on the left and the logo on the right. The settings cog moves into the row of tabs as its last item, and the tabs stay centred together with it. The item the remote is on is a solid white pill with dark text, so it can't be mistaken for the page you are on (the soft pill). Desktop keeps the logo on the left.
- **Play on another device hidden on TV.** The title page's cast button is hidden on a TV, which is the device you play on.
- **Netflix website top bar on desktop.** In the web app and the desktop app, the tabs sit next to the logo instead of centred, and on the right are search, the settings cog and the profile, in that order, as on Netflix's website. The profile is a smaller button with a square-cornered picture and a drop-down arrow beside it, as on TV. Search stays inside the pill with the Pill top bar style. New tunable `--window-buttons-room` (desktop app) sets the room reserved for the window buttons.

### Changed
- **Much cheaper to style, everywhere.** Two kinds of rule made the browser do far more work on every page change and focus move than needed, which is what made TVs (and, a little, every other page such as Settings) lag with the theme on. The reserved room under a focused row now uses `:focus-within` and looks for the hero as a sibling of the rows instead of nested `:has()` checks from the page root, and the profile picture's square corners are matched by its class instead of a text search through every element's class list. The rows and the profile look and behave the same. In a synthetic test the browser's style work for the theme dropped by about 200 times.
- **No layout animations on TV.** Moving to another row or to the next card of an opened row no longer animates the room reserved under the row, the margins around the slid-out card or the glow's fade. Those changes now happen at once, which in a test was about ten times less work for the browser. The grow animation of a focused card stays. Desktop is unchanged.
- **Optional lighter TV block.** The end of the file has a block, switched off, that cuts what a TV's weak chip finds hardest if one still lags: no animation from this theme, a plain white outline instead of the glow, and a calmer hero card. To switch it on, remove the comment marks around it.

### Fixed
- **Captions of neighbouring cards touching their picture.** With a card in the Continue watching row selected by keyboard, the other cards' captions jumped up against their pictures. The 1.3.1 caption collapse also removed the gap above every caption; it now keeps that gap, so the captions stay where they were.

### Removed
- **Details moved above the body.** The item page's Details block (studios, first aired, country) is back in its default place, below the actions, instead of being pulled up under the header.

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