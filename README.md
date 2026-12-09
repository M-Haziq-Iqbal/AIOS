# Notflix Theme

Rounded hero banner, expandable row previews, red progress bars, and cleaner player & detail views.

## What It Does

* **Hero & Home Layout:** Frames the hero banner in a rounded, bordered card on desktop with a smooth horizontal backdrop fade mask (`--hero-fade`), pill-shaped dot indicators, larger titles/logos, a 4-line overview, and styled Play/Info buttons with subtle zoom-in focus states. Hides row scrollbars and reveals row navigation arrows on hover/focus.
* **Card Hover, Glow & Expandable Previews:** Scales poster and wide cards on hover/focus with a soft white glow outline (and thicker focus rings in TV mode) while smoothly nudging adjacent row neighbors outward to prevent overlap. Adds a subtle diagonal glass sheen to card overlays and expands focused row items to reveal floating titles/logos and a 3-line overview underneath, dimming the card background when a trailer plays.
* **Watch States, Badges & Progress:** Dims watched artwork (`40%` opacity), hides unwatched episode count badges on posters, adds a red heart (`♥`) badge to favorited posters, and styles progress bars with a `#e50914` red fill.
* **Item Details & Version List:** Hides the item page poster in favor of a wider side-fade backdrop, moves metadata details above the main body in a clean horizontal wrap, reorders action buttons (Play, Favourite, Watched, Drop, Rating, Random, Add to Playlist, Trailer), and places version badges above the version title while hiding empty quick-filters.
* **Discover & Live Cleanup:** Renames the Discover header to `"Discover"`, hides the redundant Discover label, turns the catalog picker into a bold inline heading, styles the item count as a pill badge, rounds the genre/group pickers into pills, and hides the first pill tab in the live-group bar.
* **Minimal Video Player:** Removes the Fit, Statistics, Skip Back, and Skip Forward buttons, reorders the remaining controls, and keeps a subtle floating clock in the top corner even when the player HUD is hidden.

## How to Set Up

1. Open your AIOStreams settings and navigate to the **Custom CSS** editor.
2. Paste the entire CSS snippet into the editor and save.
3. For the Netflix-styled rounded hero card, go to **Settings > Browsing > Hero** and set it to **Rotates through featured titles**.
4. Refresh the page if any row spacing or hero dimensions don't apply immediately.