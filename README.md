# Kirti's Birthday Website 🐱🎂

A cute pastel, crayon-cat birthday website made by **Mello** for **Kirti (Kiki)**.

Everything is in one page: a pop-up welcome, 32 memories, a quiz, a cat fishing mini-game, scratch-card gifts, a wish wall, a typewriter letter, a photo slideshow, a birthday cake, a finale, a floating Kiki companion, a memory match game, and a prize wheel.

---

## What's inside

| Section | What it does |
| --- | --- |
| Welcome | Animated gift box, balloons, ribbons, and a "Pop it open" button |
| Memories | All 32 photos in a polaroid wall with captions and a lightbox (arrow keys, swipe, Escape) |
| Quiz | 10 Hinglish questions; wrong answers stay on the same question with a custom reply; correct answers unlock Next |
| Fish Frenzy | 30-second catch-the-fish game with keyboard, mouse, and touch controls, plus a saved personal best |
| Gifts | 4 scratch cards that reveal coupons; reset button included |
| Wishes | A wish wall with 6 default notes; visitors can add their own (saved in their browser) |
| Letter | An envelope that opens into a typewriter letter, with a skip button |
| Memory | A 4×4 neon memory match with 8 pairs, 3D flips, moves/timer, captions, and a confetti win screen |
| Prize Wheel | An 8-prize neon wheel with physics spin, tick sounds, 3 free spins, and a screenshot voucher wallet |
| Kiki companion | A floating Kiki avatar that bobs, follows your scroll with a little lag, emotes when clicked, cheers correct quiz answers, and gets grumpy at wrong ones |
| Slideshow | Auto-playing photo slideshow with pause, arrows, swipe, and progress bar |
| Cake | 5 clickable candles, a wish message, and a relight button |
| Finale | Confetti button and a secret footer cat (click it a few times) |

The background music and sound effects are generated in the browser with the Web Audio API, so there are no audio files and no copyright worries.

---

## Files

```
kirti-birthday/
├── index.html                       ← the whole website (HTML, CSS, and JS inline)
├── our-moments-memory-game.html     ← standalone memory game test page
├── our-moments-memory-game.css
├── kiki-prize-wheel.html            ← standalone prize wheel test page
├── kiki-prize-wheel.css
├── photos/
│   ├── full/                        ← 32 full-size photos (used in the lightbox + slideshow)
│   └── thumbs/                      ← 32 smaller photos (used in the gallery grid)
└── README.md
```

Keep `index.html` and the `photos` folder together. The site uses relative paths, so it works from any folder or host. The two standalone game pages are optional extras; the full site already includes both games inline.

---

## View it locally

**Easiest:** double-click `index.html`.

**Recommended (so audio and fonts behave):** serve the folder with a tiny local server.

With Python:

```bash
cd kirti-birthday
python -m http.server 8000
```

Then open <http://localhost:8000>.

With Node:

```bash
npx serve kirti-birthday
```

---

## Make it yours

Open `index.html` in any text editor and search for:

```js
const CONFIG = {
```

That object holds almost all of the editable content:

- `herName`, `nick`, `yourName`
- `photos` — captions, alt text, and image paths
- `quiz` — 10 questions, 4 options each, `isCorrect` flags, and a custom `reply` for every option
- `wishes` — the default notes on the wish wall
- `coupons` — the four scratch-card gifts
- `letter` — the full birthday letter

A few other spots you may want to change:

- The hero date: search for `December 6 • Official Kiki Day`
- The footer date: search for `December 6, 2026`
- The page title and social description: near the top of `index.html`
- Colors: the `:root` block at the top of the `<style>` section

If you add or replace photos, keep the same filenames (`photo-01.jpg` … `photo-32.jpg`) or update the paths in `CONFIG.photos`. Update the `w` and `h` values to the image's natural width and height so the layout does not jump while loading.

The memory game looks for `img1.jpg` … `img6.jpg`, `cat-icon.jpg`, and `monster-icon.jpg` in the site root. Those files are optional: if they are missing, each card shows its colorful emoji fallback instead. Drop in images with those exact names to use real pictures.

The prize wheel's 3 spins and voucher wallet are intentionally in-session only. Refreshing the page resets them so Kiki can play again.

---

## Put it online

### Option 1 — Netlify Drop (fastest, no coding)

1. Go to <https://app.netlify.com/drop>.
2. Drag the **whole `kirti-birthday` folder** onto the page.
3. Wait a few seconds. Netlify gives you a live link like `https://something.netlify.app`.
4. Create a free account if you want to keep the link, rename the site, or update it later.

### Option 2 — GitHub Pages (free, permanent)

1. Create a new repository on GitHub.
2. Upload the contents of `kirti-birthday` (so `index.html` is at the repository root).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Your site appears at `https://yourusername.github.io/repository-name/` after a minute or two.

### Option 3 — Vercel

1. Go to <https://vercel.com/new>.
2. Import the folder or repository.
3. Keep the default settings and deploy.

### A note about privacy

The photos are personal. Anyone with the link can view them. If you want to keep the site private:

- Share the link only with Kirti.
- Use a host with password protection (Netlify has password protection on paid plans).
- Or put the site behind a simple private link service.

---

## Browser support

Works in current Chrome, Edge, Firefox, and Safari on desktop and mobile. It uses:

- Web Audio API for music and sound effects
- IntersectionObserver for scroll reveals and slideshow autoplay
- Canvas for the game, scratch cards, and confetti
- `localStorage` for the wish wall and personal best

If JavaScript is disabled, the welcome overlay is skipped and the page content is still readable.

---

Made with Love by Mello for Kirti. Copyright owner @mellobeings 2026.
