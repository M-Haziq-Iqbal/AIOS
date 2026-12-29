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

The theme is tuned for these app settings:

| Where | Choose | Why |
|---|---|---|
| **Settings > Theme > Accent** | Type `#e50914` | The Netflix red; the red swatch is darker. |
| **Settings > Browsing > Home > Hero** | **Rotates through featured titles** | Draws the rounded hero card; “Following” keeps the stock banner. |
| **Settings > Browsing > Posters and grids > Preview the card you rest on** | **On** | Enables the Netflix-style hover popup. |
| **Settings > Browsing > Posters and grids > Under posters** | **Nothing** | Cleanest look; **Title**, **Year** or both work too. |
| **Settings > Browsing > Episodes > Episode layout** | **List** | Needed for the pop-up's episode column. |
| **Settings > Interface > Navigation > On wide screens** | **Top tabs** | The theme styles the top bar, not the sidebar. |
| **Settings > Interface > Navigation > Top bar** | **Fade** or **Bar** | **Pill** keeps search among the tabs instead of on the right. |
| **Settings > Interface > Navigation > Tab names** | **Shown** | Tabs only get the Netflix treatment when labels are visible. |

## What you get

- **Home:** A rounded hero card with soft side fade, large title, Play/Info buttons and hover glow; description expands on hover and the card scales smoothly with the window. Rows bleed to the screen edge, reveal arrows on hover, and tag library rows with a small “Shows”, “Movies” or “Collections” pill. Page headings are larger throughout.
- **Navigation:** Plain-text top tabs with a soft pill on the current page. Search, Settings and profile sit at the right; on TV the profile moves left and the logo goes right.
- **Browsing:** Cards lift with a soft glow on hover or focus; resting on one opens a Netflix-style preview with artwork, logo and details. Resume bars are thin red lines, watched artwork dims, favourites carry a red heart, and unwatched-count badges are hidden.
- **Title pages:** On desktop and tablet, titles open in a pop-up above the dimmed page with artwork, logo, actions, facts, description, episodes, similar titles and cast; trailers play in the picture, and List episodes give the current row a translucent highlight. Close with the top-right X, Back/Esc, or a click beside the panel. On TV the app's own title page stays, restyled with the same buttons and focus treatment.
- **Discover:** A calmer heading area with the result count in a quiet pill.
- **Player:** Minimal Netflix-style controls: bare white icons (solid play/pause) over a faint textured bottom scrim (`--player-scrim`, 0.05) and dark contrast foot (`--player-contrast`, 0.6), with restored 10-second skips, a centred desktop title, smaller time labels, a thin `--progress-color` seek bar and a larger hover/drag preview. Subtitles leads the right tools; desktop tucks audio, chapters, versions and previous/next away until hovered or focused, while touch and TV keep them visible. Watch Together stays on the title page, not the player. The clock follows **Show the time** and stays visible while controls fade; set `--player-clock` to `paused`, `idle` or `never` to change that. The loading cover hides the progress bar and softly pulses the title logo or text with a halo.
- **Type:** Figtree from Google Fonts (Inter fallback) with supporting text one step larger than the app default: 12px becomes 13px and 14px becomes 15px, with line heights unchanged.
- **Every screen:** The theme covers the app's desktop, tablet, phone and TV layouts, not only the wide top-bar view.

## Scaling and tuning

Desktop cards, spacing, title pages and headings scale from `--ui-u` (1440p reference: 1px at 2560×1440, about 0.75px at 1080p, capped at 1.5px for 4K). The player scales separately from `--player-u` (1px at 1920×1080, about 1.33px at 1440p, capped at 2px for 4K). TV, phones, tablets and windows under 1024px keep 1px.

Every major dimension and colour is a commented custom property in the `Tunables` block at the top of `notflix-theme.css`. Redeclare one in your own **Custom CSS** box, which layers over community themes:

```css
:root {
  --poster-basis: 14rem; /* bigger posters; Home's wide cards follow */
  --player-clock: paused; /* hide the player clock while playing */
}
```

Useful knobs include `--card-glow` / `--card-glow-line` (card glow), `--progress-color` (resume/seek bars), `--player-scrim` / `--player-contrast` (player bottom scrim) and `--cover-glow` / `--pause-glow` (loading and pause halos). Two commented-out blocks at the bottom cover a Netflix `#141414` background and a lighter variant for slow TVs.

## Holiday theme

The New Year's Eve look is included in `notflix-theme.css` as a marked `New Year` section before `Versions`: a gold 2027 clock logo, champagne and ice-blue accents, a sparkle-firework navigation garland, a star-badged profile picture with a small confetti pop, falling confetti and a midnight-toned pause screen, with cool champagne loading-cover and pause-title glows. TV and reduced motion keep the effects still.

It is on by default; hide it without editing the stylesheet by adding this to your own **Custom CSS**:

```css
:root {
  --holiday-theme: off;
}
```

Christmas and New Year are also available together as a standalone bundle in [`../holiday-theme/`](../holiday-theme/). See its [README](../holiday-theme/README.md) for setup and theme selection.

## If something's off

- **Settings didn't seem to apply:** reload the page.
- **The hero or hover preview is missing:** check the **Hero** and **Preview the card you rest on** rows above.
- **The top bar looks off:** confirm **Top tabs**, **Shown**, and **Fade** or **Bar** above.
- **A page looks broken:** turn the theme off under **Settings > Theme**, or load the app once with `?safe` in its address (e.g. `https://example.com/?safe`). On Apple TV, hold **Play/Pause** while starting the app.
- **A TV or Android device feels sluggish:** turn on **App's own renderer** under **Settings > Android app**, or try the lighter TV block from **Scaling and tuning**.

## Feedback

Something looks off, or have an idea that would make the theme better? Share it in the AIOStreams Discord server.
