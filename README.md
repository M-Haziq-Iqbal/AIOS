# Notflix Theme

A CSS-only theme that gives AIOStreams a Netflix feel: cinematic home artwork, informative hover cards, roomy title pages and minimal playback controls.

## Install

Requires AIOStreams 2.39 or newer. The stylesheet is too long for the 20,000-character Custom CSS box, so install it from the community list:

1. Go to **Settings > Theme > CSS from the community or an address**.
2. Turn on **Notflix Theme**.

- **Updates:** wait until you apply them.
- **Tested on:** desktop and web apps, Android phone and TV.
- **Performance:** in the Android app, turn on **App's own renderer** under **Settings > Android app** if it isn't already on.

## Recommended settings

| Where | Choose | Why |
|---|---|---|
| **Settings > Theme > Accent** | Type `#e50914` | The Netflix red. The red swatch in the picker is a darker maroon. |
| **Settings > Browsing > Home > Hero** | **Rotates through featured titles** | Only this mode draws the rounded hero card. The "Following" modes keep the stock banner. |
| **Settings > Browsing > Posters and grids > Preview the card you rest on** | **On** | Turns on the Netflix-style popup when you rest on a card. |
| **Settings > Browsing > Posters and grids > Under posters** | **Nothing** | Picks what Home's wide cards show under the picture. **Nothing** is the cleanest look; **Title**, **Year** or both work too. |
| **Settings > Browsing > Episodes > Episode layout** | **List** | The pop-up's episode column needs it. **Automatic** lays episodes out sideways on wide windows. |
| **Settings > Interface > Navigation > On wide screens** | **Top tabs** | The theme styles the top bar; with the sidebar, that styling doesn't apply. |
| **Settings > Interface > Navigation > Top bar** | **Fade** or **Bar** | **Pill** keeps search among the tabs instead of at the right. |
| **Settings > Interface > Navigation > Tab names** | **Shown** | Tabs only get the Netflix-style treatment when their names are visible. |

## What you get

- **Home:** A rounded hero card with a soft side fade, a large title treatment and Netflix-style Play/Info buttons. Hovering lifts and glows the card and grows its description; narrowing the window shrinks the card instead of cropping the picture. Rows bleed to the screen edges and reveal arrows on hover; library rows tag their "Shows", "Movies" or "Collections" label with a small pill. Page headings everywhere grow as well. On desktop the poster and wide-card sizes, row spacing, hero and card hover preview scale from a 1440p reference (`--ui-u`) with readable text floors, so 1080p and 4K show the same grid density as 1440p.
- **Navigation:** Plain-text top tabs, with a soft pill on the current page. Search, Settings and your profile sit at the right; on a TV the profile moves left and the logo goes right.
- **Browsing:** Hovering or focusing a card raises it with a soft glow. Rest on it and a Netflix-style popup shows the artwork, logo and a dark panel of details; focused row items expand in place. Thin red resume bars track progress, watched artwork is dimmed, favourites carry a red heart, and unwatched-count badges are removed.
- **Title pages:** On desktop and tablet, a title opens as a pop-up above the dimmed page you came from, with artwork, logo, tagline and action buttons leading into facts, description, episodes, similar titles and cast. Trailers play in the picture. In List layout, episodes sit in one column and the current one gets a translucent highlight that suits any background. On desktop its width, spacing and text follow the shared `--ui-u`, which takes 1440p as its reference (1px at 2560x1440; 1080p scales to 0.75px, so the pop-up keeps the same proportions on both). Close with the X button at the panel's top-right (it scrolls away with the panel top), Back or Esc, or a click beside the panel (desktop app and installed site). The trailer's fullscreen button sits just left of the X in the same top-right row. On TV the app's own full title page stays, restyled with the same buttons and focus treatment.
- **Discover:** A calmer heading area, with the result count in a quiet pill.
- **Player:** Netflix-style bottom bar: bare icons over a bottom scrim only, 10-second skip buttons restored, the title centred on the control row (desktop), a thin seek bar whose fill and scrubber dot follow `--progress-color` (Netflix red, or candy-cane stripes during Christmas), a slightly larger seek preview when hovering or dragging the bar, and smaller, quieter time labels. The clock stays visible by default whenever **Show the time** is on, including while the controls fade out; Watch Together is hidden in the player but remains on the title page. On desktop the whole player scales with the window from `--player-u` (1px at 1920x1080, about 1.33px at 1440p, capped at 2px for 4K and OS scaling handled automatically), with controls raised off the bottom edge, a faint pre-dithered white bottom scrim (`--player-scrim`, a small PNG texture so it stays smooth on HDR) over a dark contrast foot (`--player-contrast`, 0.6; 0 = white scrim only), so the white haze stays on dark video while the controls, title and time labels remain readable on bright scenes, outer icons aligned near the screen edges and a tighter top bar. The loading cover hides the progress bar and gently pulses the title logo (or title text) while the stream starts. Icons are pure white and a little larger on desktop, and play/pause are solid. Subtitles leads the right-hand tools; on desktop, audio, chapters, versions and previous/next episode are tucked away at rest and slide out while their cluster is hovered or focused (including over subtitles), so the resting bar matches Netflix's five icons; touch and TV keep them visible with subtitles first. Set `--player-clock` to `paused` (hide once playback starts), `idle` (show only when the controls are hidden) or `never` to hide it completely.
- **Every screen:** The theme covers the app's desktop, tablet, phone and TV layouts, not only the wide top-bar view.

## Font and text size

The theme uses Figtree, loaded from Google Fonts, for a closer match to Netflix Sans. If Google Fonts is unreachable, it falls back to the app's bundled Inter.

Supporting text — metadata, descriptions, labels and menus — is one step larger than the app's default: 12px becomes 13px and 14px becomes 15px. The theme's own popup, hero and Discover details are raised by 1px to match. Line heights are unchanged.

## Tuning

Every major dimension is a CSS custom property gathered in the `Tunables` block at the top of `notflix-theme.css`, each with a comment. To change one, redeclare it in your own **Custom CSS** box, which layers over community themes:

```css
:root {
  --poster-basis: 14rem; /* bigger posters; Home's wide cards follow */
}
```

Two other blocks are included but commented out: a Netflix `#141414` background, and a lighter variant for slow TVs.

## If something's off

- **Spacing didn't update after a settings change:** reload the page.
- **The hero or hover popup is missing:** the **Hero** and **Preview the card you rest on** rows above are the two switches that control them.
- **The top bar doesn't look right:** confirm **Top tabs**, **Shown**, and **Fade** or **Bar** from the table above.
- **A page looks broken:** turn the theme off under **Settings > Theme** if you can still reach it. Otherwise, load the app once without the theme by adding `?safe` to its address in your browser (e.g. `https://example.com/?safe`). On Apple TV, hold **Play/Pause** while starting the app.
- **A TV or Android device feels sluggish:** check **App's own renderer** under **Settings > Android app** if you have the switch, and try the lighter block for slow TVs from **Tuning**.

## Christmas extras (temporary)

Over the holidays the theme dresses up: a candy-cane logo, fairy lights on the top bar and navigation, a Santa hat on your profile picture, warm gold glows, rims and stars on the hero and cards, gold accents on icons and title buttons, candy-cane resume bars, and soft snow along the page and pause screen. Snow pauses with playback and is absent on TV, where the lights also hold still; reduced motion switches the seasonal movement off.

All of it sits in one marked `Christmas` section in `notflix-theme.css`. Delete that section to restore the regular theme.

## Feedback

Something looks off, or have an idea that would make the theme better? Share it in the AIOStreams Discord server.
