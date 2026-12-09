# Notflix Theme

Rounded hero banner, expandable row previews, red progress bars, and cleaner player & detail views.

## What It Does

* **Hero & Home Layout:** Frames the hero banner in a rounded, bordered card on desktop with a smooth horizontal backdrop fade mask (`--hero-fade`), pill-shaped dot indicators, larger titles/logos, a 4-line overview, and styled Play/Info buttons with subtle zoom-in focus states. Hides row scrollbars and reveals row navigation arrows on hover/focus.
* **Netflix-Style Top Bar:** When the navigation runs along the top and "show tab names" is on, tabs become plain text with the current page shown as a soft translucent pill with white text. Search stays an icon and moves to the front; Settings and Account keep their icons.
* **Card Hover, Glow & Expandable Previews:** Scales poster and wide cards on hover/focus with a soft white glow outline (and thicker focus rings in TV mode) while smoothly nudging adjacent row neighbors outward to prevent overlap (using the CSS `translate` property so it never conflicts with the card's own scale). Adds a subtle diagonal glass sheen to card overlays and expands focused row items to reveal floating titles/logos and a 3-line overview underneath, dimming the card background when a trailer plays.
* **Netflix-Style Hover Popup:** The preview that grows over a poster or wide card when you rest the pointer on it is laid out like Netflix's: the picture on top with the title logo at its bottom left, and a dark info panel underneath with the scores, year, length, a boxed age rating, the genres, a two-line description and a thin resume bar. Only the pointer popup is restyled; popups opened by keyboard focus and the slide-out card are left as they were.
* **Watch States, Badges & Progress:** Dims watched artwork (`40%` opacity), hides unwatched episode count badges on posters, adds a red heart (`♥`) badge to favorited posters, and styles progress bars with a thin, translucent track (the fill follows your Accent colour).
* **Item Details & Version List:** Hides the item page poster in favor of a wider side-fade backdrop, moves metadata details above the main body in a clean horizontal wrap, reorders action buttons (Play, Favourite, Watched, Drop, Rating, Random, Add to Playlist, Trailer), and places version badges above the version title while hiding empty quick-filters.
* **Discover Cleanup:** Renames the Discover header to `"Discover"`, hides the redundant Discover label, turns the catalog picker into a bold inline heading, styles the item count as a pill badge, and rounds the genre and live-group pickers into pills.
* **Minimal Video Player:** Removes the Fit, Statistics, Skip Back, and Skip Forward buttons, reorders the remaining controls, and keeps a subtle floating clock in the top corner even when the player HUD is hidden.
* **Easy Tweaking:** All the main sizes live in a `Tunables` block at the top (card size, hero ratio/height/fade, corner radii, spacing, top bar tab highlight, hover popup panel). Two optional extras are included but commented out: a Netflix `#141414` background with Netflix Sans font, and a "no entrance animations" block. Uncomment them to enable.

## How to Set Up

1. Open your AIOStreams settings and navigate to the **Custom CSS** editor.
2. Paste the entire CSS snippet into the editor, press **Apply CSS**, then press **Keep** when asked (it undoes itself after 15 seconds otherwise).
3. For the Netflix red, go to **Settings > Theme**, and in the **Accent** box type `#e50914`. Typing it is better than picking a swatch, because the red swatch in the palette is a darker maroon.
4. For the Netflix-styled rounded hero card, go to **Settings > Browsing** and set the home hero to **Rotates through featured titles**. The card only appears for the rotating hero; both "Follows the selected card" modes keep the app's plain hero.
5. For the Netflix-style tabs, put the navigation along the top and turn on the app's "show tab names" setting. Without it the tab styling stays inactive.
6. For the hover popup, make sure card previews are on under **Settings > Browsing > Posters and grids**.
7. Refresh the page if any row spacing or hero dimensions don't apply immediately. If the CSS ever breaks the page, add `?safe` to the address to load without it.