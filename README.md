# Notflix Theme

Rounded hero banner, expandable row previews, red progress bars, and cleaner player & detail views.

## What It Does

* **Hero & Home:** A rounded hero card with a side fade, larger titles and styled Play/Info buttons; page headings like Discover, Favourites, Calendar and Settings are larger too. Hover it for a glow, a slight lift and a longer description. As the window narrows, the card shrinks without cropping the picture. Home rows run to the window edge and show arrows on hover, and a library row's small category label ("Shows", "Movies", "Collections") is a compact pill.
* **Netflix-Style Top Bar:** Plain-text tabs with the current page as a soft pill. Search, Settings and the profile sit on the right. On a TV the profile moves to the left and the logo to the right.
* **Cards & Previews:** Posters and wide cards rise a little and glow on hover or keyboard focus. The hover popup is laid out like Netflix's (picture, logo, dark info panel), and focused row items open out to show details.
* **Progress & Badges:** Thin red resume bars, dimmed watched artwork, a red heart on favourites, and no unwatched-count badges.
* **Title Page:** On desktop and tablet, a title opens as a Netflix-style pop-up over the dimmed page you came from. On a TV, the app's full title page stays, with the same buttons and focus styles; a collection's artwork fills the screen behind its title and rows.
  * The picture on top with the logo, tagline and buttons over it, then the facts, description, episodes, similar titles and cast.
  * In List layout, episodes are one column with dividers and the current one gets a soft translucent highlight that fits any page or artwork background.
  * Netflix-style buttons: a white Play box and round icon buttons, with the less-used ones behind a "..." button.
  * Trailers (**Settings > Browsing > Trailers**) play in the picture.
  * Close it with Back or Esc. In the desktop app, or the installed site, you can also click beside it.
  * Collections open in the same pop-up.
* **Phone & Tablet:** The app has three layouts by window width. Tablet and phone get the same hero card, buttons and rows. On a phone the title page keeps the app's own layout, with the same button style.
* **Discover & Player:** A cleaner Discover header with a quiet pill for the result count, and a minimal video player with a small floating clock.
* **Christmas Extras (temporary):** A candy-cane logo, a string of fairy lights across the top bar and the phone/tablet navigation (blinking in two alternating bulb groups on desktop/tablet, still on TV), a tiny Santa hat on the profile picture in every navigation layout (including the desktop sidebar), a warm gold card glow with a candlelit gold rim, halo and a faceted gold tree star perched on the hero's top-right corner, a champagne glare with tiny corner star glints on hovered posters, gold hover/focus accents on the Settings/Search icons and Play/Start over and round title-page buttons, a warm champagne current tab pill, candy-cane resume bars and light snowfall behind the page (one gentle layer, sparser on phones and tablets; no snow on TV; off with reduced motion). Snow pauses during playback and returns when the picture is paused, and the pause screen gets its own Christmas touch: bottom-edge fairy lights, a gold star on a candy-cane ribbon above the title, a warm candlelit tint and a soft layer of snow. Everything lives in one marked `Christmas` section in the CSS; delete that section after the holidays to restore the normal theme.
* **Easy Tweaking:** The main sizes (cards, side gaps, hero, title page pop-up, progress bar, spacing) are in a `Tunables` block at the top. Two optional extras are commented out: a Netflix `#141414` background with Netflix Sans, and a lighter block for slow TVs.

## How to Set Up

The theme is too long for the Custom CSS box (the app's box only takes 20,000 characters), so turn it on from the community list instead of pasting it.

**1. Add the theme**
1. Open **Settings > Theme**.
2. Find **CSS from the community or an address** and switch on this theme (Notflix Theme) in the community list.
3. To update later, apply it again. The app waits for you to apply updates.

**2. Change these settings so it looks right**

| Where | What to set | Why |
|---|---|---|
| **Settings > Theme > Accent** | Type `#e50914` | The Netflix red. Typing it is better than picking the red swatch, which is a darker maroon. |
| **Settings > Browsing > Home > Hero** | **Rotates through featured titles** | The rounded hero card only shows for the rotating hero. The "Following" modes keep the app's plain hero. |
| **Settings > Browsing > Posters and grids > Preview the card you rest on** | Switch **on** | Needed for the Netflix-style hover popup. |
| **Settings > Browsing > Posters and grids > Under posters** | **Nothing** (recommended) | Home's wide cards (Continue watching) show only what you pick here, and **Nothing** hides the whole caption for the cleanest Netflix look. **Title**, **Year** or both also work. |
| **Settings > Browsing > Episodes > Episode layout** | **List** | The pop-up's Netflix-style episode list needs it. **Automatic** puts episodes in a sideways row on wide screens. |
| **Settings > Interface > Navigation > On wide screens** | **Top tabs** | The theme is built for the top bar. With a sidebar, the top bar styling doesn't apply. |
| **Settings > Interface > Navigation > Top bar** | **Fade** or **Bar** | Avoid **Pill**: with it, search stays in the row of tabs instead of moving to the right like Netflix. |
| **Settings > Interface > Navigation > Tab names** | **Shown** | The Netflix-style tabs only appear when the tabs show their names. |

**3. If something looks off**
* Refresh the page if spacing or sizes don't apply.
* If the CSS ever breaks the page, add `?safe` to the address to load without it.

## Suggestions & Feedback

Questions, ideas or anything that doesn't look right? Ask me in the AIOStreams Discord server.