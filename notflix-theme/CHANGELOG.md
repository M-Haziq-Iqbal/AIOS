# Notflix Theme Changelog

All notable changes to the Notflix Theme for AIOStreams.

## 1.12.2

### Fixed
- **TV title page trailer and backdrop gradients.** While a title trailer plays on TV, the app's soft fade no longer overlays the artwork wash over the video in two half-screen wedges; the trailer fills the screen cleanly behind the app's own dark text gradients. The still backdrop's side shade also keeps the app's gradient on TV instead of resolving a desktop-only theme variable.
- **TV top bar hides while a title trailer plays.** On a TV title page, the top bar fades out while the inline trailer plays and returns when it stops/leaves or when focus is inside the bar, giving the trailer the full screen. The "Playing" / "Press Up for playback controls" hint moves up with it into the freed space and now disappears immediately when the trailer stops (e.g. scrolling down) instead of lingering for a split second over the returning bar.
- **Rate season button on the title page pop-up.** A row's glow room above and below the cards makes its boxes extend past the row over the next line, so the row could swallow clicks on the season summary (especially while the seasons row was hovered or focused). Those empty areas now let pointer events through to the content underneath, so Rate season (and anything else under a row edge) is clickable.
- **Player text and window buttons on bright scenes.** The clock, elapsed/remaining time, Ends at label, title detail and icon shadows now use brighter white text and wider dark halos, and the player's window control buttons are white with a stronger drop shadow, so they stay readable over bright video.
- **Favorites page poster badges.** The red heart badge is hidden on the Favorites page, where every card is already a favorite; it stays on other pages so favorites remain easy to spot.
- **Title pop-up cut-out at resized windows.** The cut-out in the dimmed page above the pop-up now uses the top bar's actual height plus the scaled gap, so it stays aligned with the pop-up when `--ui-u` changes with the window size instead of leaving a solid strip of page background above the panel.
- **Playlists and Watch together in the profile menu.** Both entries stay hidden from the top bar (desktop and TV) and always shown in the profile picture menu. They measure as 0 width in the app's fit calculation, so later tabs like Downloads stay in the bar when there is space and drop into the menu only when there isn't.
- **Profile menu always opens.** With the two hidden tabs no longer taking boxes once counted, the app always has a hidden page to trigger the profile menu, even when every other page fits in the top bar.

## 1.12.1

### Fixed
- **Slide-out preview trailer background (desktop app).** While a trailer played in a slid-out row card (or the Home hero, or the mini player), the theme's fixed title-page hole mask replaced the app's own video hole on the page background, leaving almost the whole page black. It now leaves the app's per-spot hole alone; only the title page pop-up trailer gets the theme's cut-out.

## 1.12.0

### Added
- **New Year theme.** `notflix-theme.css` gains a marked `New Year` section before `Versions`: a gold 2027 clock logo, champagne and ice-blue accents, a sparkle-firework navigation garland, a star-badged profile picture with a small confetti pop on hover/focus, falling confetti, and a midnight-toned pause screen. `--holiday-theme` defaults to `new-year`; set it to `off` in your own Custom CSS to hide the section without editing the stylesheet.

### Changed
- **Base loading and pause glows.** The loading-cover pulse now includes a soft halo, and the pause-screen title logo/text gets a matching halo. Both use normal white by default (`--cover-glow`, `--pause-glow`) and holiday themes only recolour them.

### Removed
- **Christmas section from the main theme.** The temporary marked Christmas section is gone; the `New Year` section takes its place for the season.

## 1.11.0

### Added
- **Figtree typography.** The theme now loads Figtree from Google Fonts and applies it across the app for a closer match to Netflix Sans. The app's bundled Inter remains the fallback if Google Fonts can't be reached. The old commented-out Netflix Sans font stack is gone; the optional `#141414` background block is still there.
- **Slightly larger detail text.** Supporting text across the app goes up one step: `text-xs` from 12px to 13px and `text-sm` from 14px to 15px. The theme's own popup, hero and Discover details are raised by 1px to match, with line heights and layout sizes unchanged. Responsive text keeps its breakpoint steps, with the 12px and 14px steps raised too.
- **Player clock option.** New `--player-clock` chooses when the player clock shows: `always` (default, whenever the app's **Show the time** option is on), `paused` (only while paused), `idle` (only while controls are hidden) or `never`. With **Show the time** off in the app, the clock is never rendered. New player tunables: `--player-control-size` (48u), `--player-title-size` (18u), `--player-title-width` (512u), `--player-time-size` (12u), `--player-bar-height` (3.5u rest, +1.5u on hover), `--player-preview-width` (224u), `--player-side-gap` (12u), `--player-bottom-gap` (28u), `--player-bar-gap` (16u), `--player-control-gap` (6u), `--player-top-edge` (10u), `--player-scrim` (0.05), `--player-contrast` (0.6), `--player-secondary-opacity` (0.7) and `--player-icon-share` (0.62).
- **1440p-based UI scaling.** `--ui-u` is 1px at 2560x1440, 0.75px at 1920x1080 and caps at 1.5px for 4K (with a 0.75px floor). It sizes desktop page headings, the page gutter and the title page pop-up. The player keeps its own `--player-u` (1px at 1920x1080, about 1.33px at 1440p, cap 2px). TV, phones and windows under 1024px stay at 1px.

### Changed
- **Netflix-style player chrome (desktop).** The top bar loses its gradient and keeps the back arrow, clock and window buttons. On 1024px+ the title/episode moves to the bottom-centre control row. The 10-second back/forward buttons are restored, and Fit, Statistics and Watch Together are hidden (Watch Together stays on the title page). Subtitles is now the first tool; on hover-capable desktops, audio, chapters, versions and previous/next episode fold away at rest and slide out while their cluster is hovered or keyboard-focused. TV and touch keep every tool visible.
- **Player loading cover.** The loading cover's progress bar is hidden; the title logo (or title text) gently expands and shrinks (96%–106%) while the stream starts. Reduced-motion users keep a static logo.
- **Player visuals.** Larger pure-white icons, solid play/pause, a smaller and lighter clock, a thinner seek bar whose fill and scrubber dot follow `--progress-color` (including the Christmas stripes), smaller time labels, a larger seek preview (`--player-preview-width`) and a faint white bottom scrim (`--player-scrim`, 0.05; 0 turns it off) over a dark contrast foot (`--player-contrast`, 0.6; 0 = white scrim only) so the controls stay visible on bright scenes while the white haze remains. The scrim is a pre-dithered PNG so it stays smooth on HDR displays, and the player's controls, title, clock and time labels have stronger shadows for bright backgrounds.
- **Player layout at every resolution.** Built from `--player-u`: the control row sits 28u above the bottom with a 16u gap under the seek bar, the bar and times are inset 12u while the outer glyphs stay about 15u from the window edges, button spacing is 6u, and the top bar sits 10u from the edges with a smaller back arrow. The bottom-centre title is 18u and capped to clear the tool groups, and the Skip Intro/Credits button sits above the scaled bar instead of overlapping the time and progress row. TV, phones and windows under 1024px keep the app's sizes.
- **Title page pop-up.** At 1440p it keeps its tuned sizes (1360px panel, 48px padding) and scales down to 1020px at 1080p; spacing, buttons and text follow `--ui-u` with readable text floors (the app's text utilities inside scale to 13u–24u). The popup Back button is now a visible close X at the panel's top-right (40u circle, same close behavior, scrolls away with the panel; the click-beside strips stay fixed), and the trailer fullscreen control is a compact 40u button 12u left of the X.
- **Home and cards.** Poster and wide-card sizes follow `--ui-u` (`--poster-basis` 208u, `--wide-card-basis` 416u): unchanged at 1440p, 156px/312px at 1080p and up to 312px/624px at 4K. Row spacing, hero sizes and buttons, card radii and the hover preview scale too, with readable text floors.

## 1.10.3

### Changed
- **Current episode highlight fits any background.** In the title page pop-up's List layout, the current episode's row was a fixed grey (`#333`), which looked out of place when the app's artwork or coloured background showed through the see-through panel. It is now a translucent white tint (`--episode-current-bg`, 12% white) that simply lightens whatever is behind it, so it reads as the same soft highlight on black, a solid colour or artwork. The row dividers are translucent white too instead of a fixed grey. Set `--episode-current-bg` to `transparent` to remove the highlight.

### Fixed
- **One set of desktop window buttons while playing.** When a video played over a title pop-up, the floating window buttons stayed on screen along with the player's own top-bar set, showing minimise/restore/close twice. The rule that keeps the floating set visible while the pop-up hides the top bar now leaves the player alone, so the player's top-bar set (next to the clock and mini-player button) is the only one shown while playing; the floating set stays hidden in full screen too. Dialogs and menus over the player still get their own window buttons from the app when needed.

## 1.10.2

### Changed
- **Cheaper catalogue scrolling.** Removed the restyle triggers that made the browser re-style the page or a whole row while posters loaded and rows updated: the `:has(... .opacity-0)` title-trailer/backdrop rules, the `html:active` preview-hide rule and the `:has(:focus-visible)` selectors. They are replaced with direct state selectors (`data-open`, `data-previewed`, the player-page sibling) and plain `:focus-within`. In a large-row style test, artwork class updates dropped from ~40 ms to ~0.1 ms and adding a row from ~65 ms to ~3 ms per flush.
- **Lighter hover transitions and Christmas extras.** Pointer hover on poster and wide cards keeps the glare, rise and full glow, but without the old shadow/outline transitions; the full glow also stays on keyboard focus, open cards and previews. Christmas star glints are now background layers on the existing glare instead of two extra clipped pseudo-elements per card, and desktop snow uses one composited layer.
- **No page-wide Home query container.** The Home content wrapper is no longer `container-type: inline-size`, with the hero's height using viewport math instead. Failed poster fallbacks no longer force a full-document layout (~75 ms for ~7,000 elements in the theme, ~3 ms with default CSS).
- **Tidier CSS, no visual change (about 19% smaller).** Long explanatory comments shortened to concise function notes (tunable docs kept), repeated selectors and values consolidated with nesting and shared custom properties, the Christmas star's `:has()` scoped to the hero's direct wrapper, redundant rules removed, and compositor hints added to the snow layers.

### Fixed
- **Resume bar on open cards and grid previews.** An open row card hides the poster's own resume bar so only the preview bar shows, and in grid mode the card behind a hover or keyboard preview hides its bar too. The keyboard/side preview's bar now sits below the card like the catalogue slide-out instead of inside its bottom edge.

## 1.10.1

### Added
- Christmas pause screen: a warm candlelit tint, a string of red, gold, green and white fairy lights along the bottom edge (blinking on desktop/tablet, still on TV), a faceted gold star on a little candy-cane ribbon above the title, a soft warm glow on the logo/title, and a gentle layer of snow inside the pause screen above the dimmed picture (no snow on TV, off with reduced motion). All CSS only and layered around the app's pause text. Snow now stays out of full-screen playback and comes back over the frozen picture as soon as it is paused (including on phones and tablets, where it was hidden behind the video before).

### Fixed
- Hover popup: the facts line now wraps onto a second line when it is too wide for the popup (shows with more scores, longer age ratings, or narrow wide-card and episode popups), instead of clipping the boxed age rating at the right edge, and the row no longer clips the rating box's top border.

## 1.10.0

### Added
- Christmas extras (temporary, all in one marked `Christmas` section to delete after the holidays): the logo becomes a candy-cane and bauble picture (a hosted PNG shown at 32×32px, including the sidebar and rail logos), a small string of red, gold, green and white fairy lights runs along the top bar (including the pill and fade styles), the phone bottom bar and the touch side rail (blinking in two alternating bulb groups on desktop/tablet, still on TV), a tiny Santa hat sits on the profile picture in every navigation layout (desktop sidebar, top bar, phone bottom bar, side rails and corner menu), the existing card hover/focus glow is warm gold, the hero card has a warm gold rim and faint amber halo at rest (a single smaller halo on TV, so slow boxes stay smooth) that brighten to the gold glow on hover/focus, plus a faceted gold tree star perched on its top-right corner, hovered/focused posters get a warm champagne glare with two tiny corner star glints, the Settings/Search icons and the Play/Start over and round title-page buttons pick up the same gold hover/focus accent, the current top-bar tab pill is warm champagne instead of white, resume bars get candy-cane stripes, and gentle snow falls behind the page content (two layers on desktop; one slower, sparser layer of smaller flakes on phones and tablets; none on TV; off when reduced motion is on). Everything is CSS only and doesn't block clicks.

### Changed
- Catalogue row headings: the small category label next to a library name ("Shows", "Movies", "Collections", on Home rows and a collection's part rows) is now a compact uppercase pill with a soft border and tint, instead of loose muted text. It brightens with the row on hover/focus.
- Discover: the result count beside the title ("10 titles") now uses the same quiet metadata pill as those catalogue labels, instead of a solid dark pill that looked like another filter button.
- Christmas logo: the candy-cane picture is now inline as a `data:` URL instead of an external image host, so the Community site's CSS URL allowlist accepts the file.
- Page headers on every page (Discover, Favourites, Calendar, Downloads, History, Live TV, Search, Settings) are a little bigger: 2.25rem on desktop/tablet and 2.5rem on TV (2rem on phones), with tighter line-height and letter-spacing; dropdown titles like "For You" grow with them and their chevron is slightly larger.
- TV: the Netflix-style title page buttons (white Play box, round dark icon buttons, grey Trailer) now apply on a TV too, even without hover, and focused buttons use the theme's remote focus style (Play and Start over dim and grow; round buttons grow with a white ring).
- TV: a collection's artwork now fills the whole screen behind its title and rows, instead of sitting in a right-aligned band that left the left side empty.
- TV: the gap between an opened card's description and the next row's title is 1rem smaller (`--open-reserve-trim`).
- Title page pop-up: the episode pictures in the List layout are bigger (14% of the panel's width instead of 11%; `--modal-episode-thumb`).
- Desktop and TV cards: portrait posters are back near the app's default size with a small bump (`--poster-basis`: 12rem at 1024–1535px and 13rem from 1536px, instead of the 13.9rem formula), and Home's wide cards stay two posters wide, following that size (`--wide-card-basis`: 24rem and 26rem). TV now uses the same card sizes.
- Tidier file with no change to how anything looks: the long repeated selectors of the title page pop-up and the Home hero rules are grouped with CSS nesting (about 6 KB smaller), the Home hero's width container is set on the hero's own parent instead of being tested against every element on Home, and old unused rules are gone (the first hover and focus "grow" rules, which later rules overrode, and the `--card-grow` setting that went with them).

### Fixed
- Discover: the poster grid no longer disappears after the Nightly header update. The theme now follows the app's new header (catalog picker in the title, controls in the filter bar, grid below) instead of rebuilding the old header, which needed the removed `discover-filters`, `catalog-picker`, `genre-picker` and `sort-picker` hooks. The old Discover layout, fixed "Discover" title and locale strings, and combobox dropdown rules are removed; the result count keeps its pill look and now shows the full text instead of being clipped.

## 1.9.1

### Changed
- Poster cards on desktop are a little bigger: as wide as a wide card is tall (`--poster-basis` is worked out from `--wide-card-basis`, 24rem, which keeps its size; about 13.9rem instead of 12rem).
- Collections now open in the same pop-up as movies and shows (desktop and tablet widths), with the same picture, buttons and rounded panel; before, they kept the full page. Their poster grid fits its columns to the panel (`--modal-card-min`, 10rem) instead of the app's window-width columns, which made the posters tiny in the panel.
- Tablet Home hero card: the picture keeps its own shape and its left edge fades into the empty left side like on desktop (before, only the shade matched), and the card's height follows its width so the picture is not cropped.
- Phone Home hero card: it starts below the status bar (the clock) and its height follows the screen: it takes what is left after the first row (title, wide card and resume bar) and the bottom bar, so every phone shows the resume bars.

### Fixed
- Home hero card (all layouts): scrolling down no longer opens an empty gap at the card's top. The card clips the picture that the app's half-speed scroll (parallax) slides down; the picture's box is now taller at the top by just enough to cover it. The parallax itself is the app's own, unchanged.
- Title page pop-up: the corners could look square on a dark page background. The cut-out in the blurred page behind had square corners, so the panel's rounded corners only showed through the shadow; the cut-out is now rounded to match.

## 1.9.0

### Added
- **Narrower windows (under 1024px, tablet and phone layouts).** The app has three layouts by window width, and the theme only styled the widest. Under 1024px the hero is now an inset rounded card with the same text, white Play and grey More info buttons, bolder row titles and rounded card corners, and the title page gets the white Play button and readable text. The app's own shade stays on the hero there. Tablet width (640–1023px) follows Netflix on the web: left-aligned text in a narrower column. It uses the same hero shade as desktop: no bottom darkening, one left shade of fixed width. Phone width (under 640px) follows the Netflix app: no description, a wide Play button beside the app's round More info icon, and plain page dots instead of a dark bar. Delete the "Home and title page on narrower windows" section to undo. The title page pop-up itself is still desktop only.

### Changed
- Title page pop-up (desktop and tablet): the tagline sits directly under the title logo instead of above the description.
- **Title page on a phone (under 640px).** The buttons use the same look as the other modes (white square-cornered Play, dark round buttons, grey Trailer), including the phone app's labelled row and "More" sheet, and the text is readable over the picture. More like this now comes straight after the episodes, as in the pop-up (the app had it last). There is no left shade over a playing trailer. Touch phones keep the app's own layout, with the external links centred in the sheet. In a narrow window with a mouse, Play has its own row, the "..." button folds the less-used buttons as on desktop (pressing it slides them out onto a second row), and the external links sit centred underneath.
- **Title page pop-up at tablet width (640–1023px).** The same pop-up as desktop (blurred page behind, see-through panel, trailer, button styling), starting 3.5rem from the window's top. There the details use the full width (so the ratings fit on one line), the title logo is larger and the text sits a little higher. On a narrow window the external-site links stay at the right end of the buttons' line without taking room in it (hidden when the panel is under 40rem wide, or while the "..." area is pressed open; they return only after its buttons have folded), and the blurred page behind is hidden (no leftover slivers at the sides). Phone width (under 640px) keeps the app's own layout, with the white Play button and readable text. At tablet width there is no Back button for the click-beside-the-panel-to-close strips to use, so closing is with the app's own gestures, bottom bar or keys.
- **Home hero card on a narrowing window (desktop).** The card keeps its height and shrinks in width until the picture fills its whole width. After that the card gets lower with the width instead (down to 20rem), so the picture is never cropped. The fade at the picture's left edge stays as it is. The description is cut with "..." (two lines, four on hover), and a left shade of fixed width (`--hero-shade-width`, 34rem; strength `--hero-shade`, 0.6) keeps it readable on a bright picture without covering much of it. The text column (logo and description) narrows with the card too: it takes at most 55% of the card's width (`--hero-text-share`), up to 48rem as before.
- **Pop-up panel colour.** The panel is see-through: the page you came from is cut out behind it, so what shows is the app's own page background (including "Background from artwork"), the same colour the Home card fades into, instead of a fixed dark grey. The picture and a playing trailer fade into it over the bottom 25% of the picture, on a smooth S-curve so neither end of the fade shows as an edge, even on HDR screens (`--modal-fade`; raise it for a longer fade, lower it so the background colour shows less over the trailer). `--modal-bg` is gone. The background is dimmed to 70% inside the panel (`--modal-bg-dim`; 1 = as the app has it, lower = darker); a playing trailer is not dimmed. The cut follows the panel as you scroll (the blurred page stays visible in the gap above the panel and below its end), using scroll-driven animation, which needs a recent Chromium (the desktop app has it).
- **Page side gap shrinks with the window (desktop).** `--page-gutter` (space left and right of the hero card, rows and top bar) is 4.5rem on wide windows and eases down to 1.5rem as the window narrows to 1024px, instead of staying 4.5rem.
- **Side gap before the pop-up narrows.** `--modal-gap-x`, now 1.5rem each side.
- **One set of window buttons in the pop-up (desktop app).** The app's floating set stays, scrolled or not; the top bar's set stays hidden.
- **Rounded top corners while the trailer plays.**

## 1.8.0

### Added
- **Title page as a pop-up (desktop).** A movie or show opens as a tall, scrolling Netflix-style panel over the page you came from, which is darkened and slightly blurred. The panel has rounded corners all round, sits a little higher than the top bar's bottom edge and keeps a gap under it at the end. It keeps its width (`--modal-width`, 85rem) until the window has no room left beside it, and only then narrows. A 16:9 picture fades into the panel with the logo and buttons over it; the facts, the genres (the app's own chips) and the description sit underneath, the description cut to four lines with the app's own "More" button for the rest; then come episodes, similar titles, cast and crew, and details. The tagline sits in italics above the description, and the IMDb, TMDB and Trakt links sit at the right end of the button row. Collections keep the full page. New tunables: `--modal-width`, `--modal-lift` (2.5rem, how far the panel is raised), `--modal-bottom-gap`, `--modal-overview-lines` (4), `--modal-blur`, `--modal-dim`, `--modal-bg`, `--modal-pad`.
- **Click outside to close (desktop app and installed web app).** Clicking beside the panel closes it. This uses the app's own top bar Back button, made invisible, so it does not work in an ordinary browser tab, where Back or Esc closes. There is no close button on the picture. The rest of the top bar is hidden while the pop-up is open.
- **Trailer in the pop-up.** With title page trailers switched on in the app, the trailer plays in the picture at the top after the app's usual pause, with the app's "Playing ..." line over the top of the picture, and a round full screen button beside it at the top right (opens it with sound and controls). In the desktop app the app's own fade at the left and bottom of the video is replaced by a plain cut-out, so no colour shade shows at the left. Scrolling stops it, as in the app. The blurred page behind stays as it is while it plays.
- **Episode list in the pop-up.** With the app's Episode layout set to List, episodes are one column with dividers, and the one you are partway through is shaded.
- **"..." button on the title page (desktop).** Watch together, add to playlist, shuffle, play on another device, download and drop fold into a "..." button and slide out when it is pressed. They stay out while the pointer is on the button row or their menu is open, and fold away after it leaves. Hovering alone does not open them. Favourite, Watched, Rating and a dropped show are always in view. With the keyboard, moving onto a folded button opens the group. Order in the group: drop, shuffle, watch together, download, then add to playlist and play on another device. Arrow keys step through the group in that order.

### Changed
- **Cleaner slid-out preview.** The dark fade over the bottom of the picture is much lighter (`--open-shade`, 0.35; 1 is the app's own), with a soft shadow under the logo, and the resume bar is the same short line under the picture as on other cards.
- **Normal gap beside a slid-out card.** It still had 0.75rem of extra room on each side from when hovered cards grew. Cards rise now, so that room (`--open-scale-room`) is gone.
- **More compact title page buttons (desktop).** `--item-button-size` is now 2.5rem (was 2.75rem), with less padding in Play and Trailer and slightly smaller Play text.

## 1.7.1

### Changed
- **Cards rise instead of growing.** A hovered or focused poster or wide card, in rows and in grids (Discover, search, favourites...), now lifts `--grid-card-lift` (0.5rem) instead of scaling up.
- **Dark halo around the title page card (desktop).** The same soft shadow as around the Home hero card (`--home-dim`, `--home-dim-reach`). It fades out down the sides before the picture's bottom fade begins, so nothing is drawn along the bottom.
- **Title page card starts where the Home hero card does (desktop).** `--item-page-inset` is now 0, so the picture card has the Home hero card's left edge, top edge and width, and everything under it follows. Raise it (1.5rem was the old value) for a narrower page; the trailer's hole shape repeats the numbers, see the comment at the card rules.
- **No dark fade on the left of the title page picture.** `--item-text-shade` is now 0 (0.55 was the old value; up to 1 brings it back). To keep the text readable without it, the description is pure white and slightly heavier, with a stronger soft shadow behind it and the facts line.
- **Picture-in-picture button second to last in the player.** It sat first in the control bar, left of Subtitles. It now comes just before full screen. (The old "mini player" order rule did nothing in the control bar, since the mini player's button is in the top bar, and is gone.)
- **Rated title: the rating button fits its number.** After rating a title, the title page's rating button (star and number) was squeezed into a disc. It now widens into a pill of the same height.
- **Hover popup stays on screen.** A card near the bottom of the window used to open a popup whose info panel ran off the screen. The popup's picture is now centred on the card with the panel hanging below it (so it is no longer cut off at the top either; `--preview-shift` brings back the old centring), and it lifts just enough (in 2.25rem steps) to fit at the bottom, in browsers that support CSS position fallbacks (Chromium 125+, which includes the desktop app).
- **No drop-down arrow beside the profile when it has no menu.** With every page in the top bar, the profile goes straight to the account page, so the arrow (and the room it took) is hidden. Search moves over by the same amount so its gap to the settings cog stays the same. The arrow shows again when some pages move into the menu, for example in a narrow window.
- **Discover title follows the interface language.** The fixed title is no longer always "Discover": it uses the app's own word for the Discover tab in each language the app has one for (German, Spanish, French, Malay, Chinese and others). CSS can't read the tab's text, so other languages show `--discover-title`.

## 1.7.0

### Added
- **Time left beside the resume bar in the hover popup.** As in Netflix's popup, the time left ("23m left") now sits at the right end of the resume bar instead of in the facts line, centred on the bar, and the bar stops short of it. Titles without a resume bar keep their length in the facts line. New tunables: `--preview-time-room` (5.5rem) is the room kept for the text, so raise it if a long time such as "1h 25m left" gets cut, and `--preview-bar-bottom` (1.25rem) is the gap between the bar and the bottom of the panel.
- **Same layout on every title page (desktop).** The title logo now sits in a fixed-size box (`--item-logo-height` 9rem, `--item-logo-width` 30rem) with the picture at its bottom-left, so the facts line, description and buttons start at the same height whatever shape the logo is. Before, a short wide logo (common on movies) pulled everything up while a tall one pushed it down.
- **Fixed room for the tagline (desktop).** The tagline is one line of a set height (`--item-tagline-room`, 1.5rem), and titles without a tagline get the same room as extra space, so the facts line starts at the same height on every title.
- **Narrower title page (desktop).** The title page is pulled in from both sides (`--item-page-inset`, 1.5rem; 0 = as wide as Home), and the picture card, the episodes, cast and similar titles under it all follow the same edges. Everything on the page (season posters, episodes, cast, details, similar titles) starts where the Play button starts, and rows end at the card's right edge instead of running to the window edge. Rows scrolled sideways (seasons, episodes, cast, similar titles) are cut off at the card's left edge, the mirror of the right end, instead of just beside the first card.
- **Easier to read text on the title page (desktop).** One smooth dark shade, darkest at the left edge around the text and easing out to the right, replaces the old left-to-right shade, so the text stays readable over bright or busy pictures while the top corner keeps its colour. The same shade is used on the still image and the trailer. Strength: `--item-text-shade` (0.55; 0 = off).
- **Title page picture is a rounded card (desktop).** The still image and the playing trailer now share one shape, like the Home hero card and Netflix's title popup: with the Home hero card's sides, top and corner size (the text sits a little inside the card's edge too), a soft fade into the page along the bottom and the Home hero card's hairline edge, and a dark shade on the left for the text. The trailer no longer fills the window behind the page, and the app's own left-side fade is replaced, so the picture shows across the full width. Height: `--item-card-height` (88vh, taller than before so less of the picture is cropped), and the bottom fade is eased so it blends in gradually. The trailer's hole shape repeats the card's numbers (see the comment in the theme) if you change them.
- **Netflix-style title page buttons (desktop).** Play is a solid white box with 4px corners and bold dark text instead of a pill. The icon buttons (favourite, watched, dislike, rate, shuffle, watch together, play on another device, start over, the movie download button, and the rest) are dark round buttons with a thin translucent ring that turns white on hover. Trailer is a translucent grey box like the hero's More info, start over is the same white box as Play (icon only), and now sits right after Play (it used to be at the end of the row). Buttons that are switched on (favourite, watched and so on) keep the app's own colour. New tunables: `--item-button-size` (2.75rem), `--item-button-radius` (0.25rem; 9999px brings the pills back), `--item-button-ring` and `--item-button-fill`.
- **Rows cut off at the card's edges (desktop).** On the title page, seasons, episodes, cast and similar titles slide out exactly at the hero card's left and right borders. The card's shade and edge are hidden while the trailer plays fullscreen.

### Changed
- **Larger facts line and title logo in the hero card (desktop).** The year, score and genres line is 1rem (was 0.875rem). The hero's title logo can be up to 10.5rem tall and 34rem wide (was 9rem and 30rem); the title page's logo keeps its old size. New tunables: `--hero-logo-height` and `--hero-logo-width`.
- **Darker page around the hero card (desktop).** A soft black halo (`--home-dim`, 0.55, reaching `--home-dim-reach`, 8rem) fades out around the card, so the card stands out from the coloured background and keeps its own colours. It is a shadow of the card, which is only painted outside the card's box, and it is bounded, so it never cuts off when scrolling and hovering the card only repaints the area around it. Set `--home-dim` to 0 to switch it off.
- **Bigger, whiter hero description (desktop).** The description is 1.1875rem (was 1.0625rem), semibold, always pure white (it was being dimmed by the app's own text colour in places), with a slightly stronger shadow, and its column is 48rem wide (was 44rem) so the larger text still fits about as many words per line.
- **Whiter row titles.** Row titles on Home are `rgb(247 247 247)` (was `rgb(229 229 229)`) and still turn full white when the row is hovered.
- **Search closer to the settings cog.** Search moved 0.5rem to the right. New tunable `--search-offset` (7.5rem; was a fixed 8rem) sets its distance from the right edge: lower puts it closer to the cog.
- **More room around the popup's resume bar.** The gap above the bar and the gap below it are each about 0.375rem larger (`--preview-bar-room` goes from 0.75rem to 1.5rem, and the bar sits 1.25rem from the bottom instead of 0.875rem).

## 1.6.1

### Changed
- **Hovered cards no longer push their neighbours aside.** A hovered or keyboard-focused card now grows from its centre and overlaps its neighbours by about 0.3rem a side, inside the 1rem gap, as it did before 1.6.0. Moving the pointer across a row used to change the style of every card after the hovered one (up to 79 in a row of 80), which made rows less smooth to scroll than with the default theme. In a test, style work while moving across a row of 80 cards went from about 124 ms to about 21 ms. The slid-out card's own margin is unchanged.
- **Cheaper stacking of the open row.** The row with a slid-out card is raised above the next row with `:is(:hover, :focus-within)` instead of `:has([data-open])`, so the browser no longer searches the whole row each time cards are added to it. A hovered row is now raised even when no card is open, which looks the same.

### Removed
- **Card effects no longer pause while a row is dragged (added in 1.6.0).** The rules that did it depended on the row being pressed, so pressing or releasing the mouse on a row made the browser re-style every card in it. That cost grows with the row: in a test about 14 ms per drag for 80 cards and about 60 ms for 300 cards, against about 1 ms and 4 ms without the rules, which is why long catalogues stuttered and short ones did not. Cards grow and glow while you drag a row again. The hover popup still stays hidden while a button is held down.

### Fixed
- **Scrolling the Discover catalogue was less smooth while posters were loading in.** The Discover header rules were anchored to a `:has()` on the page's content column, which also holds the card grid, so every batch of new cards made the browser re-style the whole column (about 29 ms for 24 new cards in a test, now about 3.5 ms). They are now anchored with `[data-page='discover'] [data-ui='page-body'] > div:not([hidden])` and no `:has()`. Looks the same.

## 1.6.0

### Added
- **Card effects pause while a row is dragged.** While you hold the mouse button down on a row and drag it, the cards sliding under the pointer no longer grow, glow, show the diagonal glare or nudge their neighbours, and the hover popup stays hidden while a button is held anywhere on the page (unless you pressed on the popup itself). They come back when you let go. This only covers holding the button down. A mouse wheel, a trackpad swipe and the glide after letting go can't be detected from CSS.

### Changed
- **Wider gap above the resume bar.** `--progress-gap` is now 0.25rem (was 0.1875rem).
- **Lighter card glow.** The glow around a hovered or focused card now has two shadow layers instead of four, and the extra soft glare shadow on the hovered picture is gone. It looks a little softer but costs less to redraw as cards pass under the pointer. The hero card's glow uses the same shadow.
- **Cheaper card neighbour step.** A hovered card now grows to the right from its left edge and every card after it steps aside (by the whole growth), so the gap to the next card stays as wide as at rest. Before, both neighbours stepped aside by half each, which needed a `:has()` rule on every card and made rows slow to load new cards (about 38 ms for 80 cards in a test, now about 11 ms). A card focused with the keyboard or a remote now steps the cards after it aside too, so its gap is no longer smaller.

### Fixed
- **The neighbour step kept going while a row was dragged.** The step now pauses with the other card effects while the button is held.

## 1.5.0

### Added
- **Home's wide cards follow "Under posters".** Settings -> Browsing -> Under posters only affected posters. On Home, the wide cards (Continue watching and similar rows) now follow it too: without Title, the title and the time left are hidden; without Year, the episode or year line is hidden; with Nothing chosen, the whole caption goes. The episode lists on a title page are not touched, so they keep their names.

### Changed
- **Wider side gaps on desktop with the top bar.** New tunable `--page-gutter` (4.5rem; the app's own is 2.5rem). The hero card, the rows, the row titles and the whole top bar (tabs, search, settings, profile, and the desktop app's window buttons) share the same left and right edges.
- **Rows run to the window edge.** The app's row margin stopped rows short of the window edge once the gap got wider, cutting the last card off in mid-air. Rows now run to the window edge on the right; on Home and on a collection page they also run to it on the left, so scrolled cards slide off the window edge instead of being cut at the gap. The first card stays where it was.
- **Wide cards are exactly two posters wide.** `--wide-card-basis` is now `2 x --poster-basis` (24rem, was 28rem), which makes a wide card two poster cards plus the gap between them.
- **Taller hero card on desktop.** The first row's title, its wide cards and their resume bars show under it when the app opens, with the captions below the fold, like Netflix. New tunable `--row-peek` (worked out from `--wide-card-basis`; add to it for a shorter hero). `--hero-card-scale` goes from `1.4` to `2` so the window height is what limits the card.
- **Resume bar like Netflix.** The progress bar on poster and wide cards is now a thin rounded line, shorter than the card (`--progress-inset`, 20% each side) and centred under the picture instead of running along its bottom edge, with a translucent track and a red fill (`--progress-color`, Netflix red). `--progress-gap` sets its distance from the picture. To draw outside the picture the card's clip is removed on pages and the picture rounds its own corners. The hover popup keeps its own bar.

### Fixed
- **Rows load new cards more than twice as fast.** Scrolling a row makes the app add new cards, and several `:has()` rules were being re-checked for each one (about 97 ms for 80 cards in a test, now about 38 ms). The Discover header rules now find their elements by looking one or two levels down instead of searching whole subtrees.
- **Dragging a row was heavy.** Some rules (the hover popup's styling and the "Under posters" rules for wide cards) tested the `style` attribute of an element high up the tree. The row's carousel changes its own style on every frame of a drag, so the browser re-checked every card under it each frame (about eight times the style work in a test). The popup rules now tell the popup apart by its content instead, and the "Under posters" rules read the setting with style queries. Looks and behaves the same.
- **Pressing a row opened a gap under it.** Clicking or dragging a row with the mouse focuses it, and the reserved room for a slid-out card's description (and the collapsed captions) kicked in as if you were moving through it with the keyboard or remote. Only keyboard or remote focus does that now; the mouse leaves the row as it is.

## 1.4.0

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

### Fixed
- **Bigger gap under Continue watching.** A wide card's caption is hidden while the card is open but still took room, which the panel reserve then added to, so wide rows left about 50px more space under the description than poster rows. The caption box now collapses while the row is focused, so every row leaves the same gap.
- **Bigger gap beside a slid-out card.** The neighbours of an open card were still nudged aside, on top of the card's own margin. They are no longer nudged, and the open card's margins are retuned (`--open-scale-room` `0.6rem` to `0.75rem`, `--open-gap-left` and `--open-gap-right` `0.5rem` to `0`), so the gap matches the normal one. Raise `--open-gap-left` / `--open-gap-right` for extra room for the glow.

## 1.3.0

### Added
- **Netflix-style hover popup.** The popup that opens over a card when the pointer rests on it now has the picture on top with the logo at its bottom left, and a dark panel below with scores, year, length, a boxed age rating, genres, a two-line description and an inset resume bar. The panel grows a little on cards that have a resume bar, so the bar never touches the text. New tunables: `--preview-panel` (panel colour), `--preview-panel-height` and `--preview-bar-room`. Popups opened by keyboard focus are unchanged.

### Changed
- **Wide cards on Home** (continue watching and similar rows) are bigger: `--wide-card-basis` goes from `24rem` to `28rem`, so their slide-out preview is closer in size to a poster's. The space reserved under the hero follows automatically.
- **Top bar current tab** is now a soft translucent pill with white text instead of a solid white pill with black text, closer to the official Netflix look. Adjust it with the new `--tab-active-bg` tunable.

### Fixed
- Card glow no longer drops to a faint glow when the pointer rests on a poster and it opens into a preview or slide-out card. It now keeps the full glow, matching keyboard focus.

## 1.2.0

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