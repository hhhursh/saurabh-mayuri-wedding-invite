# Saurabh & Mayuri · Wedding Invitation

A single-page, scrollable wedding invitation. No build step: the page is `index.html`, plus a few images.

## Flow
1. **Opening screen:** Ganesha artwork (`ganesha.webp`) with hanging bells and marigold garlands.
2. **Scroll screen:** the peacock painting (`peacock.webp`), the SM logo (`monogram.png`), and a golden scroll with a wax seal (`monogram-gold.png`). Tap it to unroll the invitation and petals fall.
3. **Invitation:** groom, bride, date, muhurta, venue, and Add to Calendar (Google and .ics).
4. **Celebrations:** Haldi, Wedding and Reception (this version leaves out the Cocktail Party and Mehendi). Each card has animated caricatures in that event's dress code, plus the time, venue, directions and colour swatches.
5. Countdown, the venue list with directions, and the closing note.

## Editing
- **Events, times, venues, dress codes and map links:** the `VENUES` and `WEDDING` objects near the top of the `<script>` in `index.html`.
- **Parents' names and wording:** search `index.html` for `class="parents"`.

## Hosting
Served by GitHub Pages from the `main` branch root.
