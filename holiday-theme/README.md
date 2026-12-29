# Holiday Theme

A standalone holiday stylesheet for AIOStreams that bundles two looks — **Christmas** and **New Year** — in one file. It layers over any custom CSS or theme and does not require Notflix Theme.

## Install

Requires AIOStreams 2.39 or newer. The stylesheet is larger than the 20,000-character Custom CSS box, so install it from the community list or host it at an address:

1. Go to **Settings > Theme > CSS from the community or an address**.
2. Turn on **Holiday Theme**.

- **Updates:** wait until you apply them.
- **Tested on:** desktop and web apps, Android phone and TV.
- **Performance:** in the Android app, turn on **App's own renderer** under **Settings > Android app** if it isn't already on.

## Choose a theme

New Year is selected by default. Set `--holiday-theme` in your own **Custom CSS** box to switch:

```css
:root {
  --holiday-theme: christmas; /* christmas, new-year (default) or off */
}
```

- `christmas` — candy-cane logo and resume bars, fairy lights, a Santa hat on your profile picture, warm gold accents, gentle snow and a candlelit pause screen.
- `new-year` — a gold 2027 fireworks-and-clock logo, champagne/ice-blue accents, a sparkle-and-firework navigation garland, a star-badged profile picture with a small confetti pop, falling confetti and a midnight-toned pause screen. With Notflix Theme loaded it also recolours the loading-cover and pause-title glows.
- `off` — no holiday styling.

If Notflix Theme is also active, the same setting controls both: choosing `christmas` turns Notflix's built-in New Year off and shows the Christmas look.

TV and reduced motion keep the decorations still; reduced motion skips the falling layer.

## Notes

- Works on its own over other custom CSS; delete either section in the file to remove that theme.
- `--holiday-theme` can be changed again at any time in **Custom CSS** without editing the stylesheet.
- Over the default app CSS, only the seasonal decorations apply. Notflix-specific pieces — hero card ring/star, title page popup rim, loading-cover pulse/glow and pause-title glow — are added only when `notflix-theme.css` is also loaded; the bundle then recolours the glows.
- The **New Year** look is also built into `notflix-theme.css`; this bundle is for using Christmas or both themes from a separate entry.

## Feedback

Something looks off, or have an idea that would make the theme better? Share it in the AIOStreams Discord server.
