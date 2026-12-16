# Notflix Theme

Rounded hero banner, expandable row previews, red progress bars, and cleaner player & detail views.

## What It Does

* **Hero & Home:** A rounded hero card with a side fade, larger titles, and styled Play/Info buttons, with a soft dark halo around it that sets it off from the coloured background. Hovering or focusing it adds the same glow as the posters, a slight lift, and a description that opens from 2 to 4 lines. Home rows run to the window edge, hide their scrollbars, and show arrows on hover.
* **Netflix-Style Top Bar:** Plain-text tabs with the current page as a soft pill. On desktop the tabs sit next to the logo, with search, Settings and the profile (a square picture with a drop-down arrow) on the right. On a TV the profile is on the left and the logo on the right. The side gaps (`--page-gutter`) are shared by the top bar, hero and rows.
* **Cards & Previews:** Posters and wide cards grow with a white glow on hover or focus. The pointer popup is laid out like Netflix's (picture, title logo, then a dark info panel), and focused row items open out to show details.
* **Progress & Badges:** Resume bars are thin red lines under the picture (`--progress-color`; in the hover popup the time left sits at the end of the bar), watched artwork is dimmed, favourites get a red heart, and unwatched-count badges are hidden. On Home, wide cards follow the "Under posters" setting.
* **Title Page:** On desktop with the top bar, a movie or show opens as a Netflix-style pop-up over the page you came from: the picture on top with the logo and buttons over it, the description with genres beside it, then episodes, similar titles, cast and details. Close it with Back or Esc. Its action buttons are Netflix-style (a white Play box and round icon buttons, with the less-used ones behind a "..." button). Title page trailers don't play in the pop-up. Collections keep the full page, with the picture as a rounded card.
* **Discover & Player:** A cleaner Discover header, and a minimal video player with a small floating clock.
* **Easy Tweaking:** The main sizes (cards, side gaps, hero, title page card, progress bar, spacing) are in a `Tunables` block at the top. Two optional extras are commented out: a Netflix `#141414` background with Netflix Sans, and a lighter block for slow TVs.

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