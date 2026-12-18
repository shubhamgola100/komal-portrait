# Animated ASCII Portrait

A browser-based portrait that turns a photo into animated ASCII characters.
The portrait can blink, follow the cursor, breathe, and move its hair in the wind.

No libraries or build step are required.

## Run it

1. Open `index.html` in a browser.
2. Choose a photo or drop one onto the page.

The photo stays in your browser and is not uploaded.

## Create a permanent portrait

You need Node.js installed.

```bash
node tools/embed-photo.js my-photo.jpg
```

This creates `my-portrait.js` with your photo embedded. Open `index.html` again to
view it.

> Keep `my-portrait.js` private if it contains a photo you do not want to share.

## Controls

- `C` — set eye and face positions
- `D` — show the settings overlay
- `T` — switch between dark and paper themes
- `S` — save the current frame as a PNG
- `R` — replay the reveal animation
- Mouse or touch — create ripples and move the portrait's gaze

## Files

- `index.html` — page and scripts
- `style.css` — layout and welcome screen
- `animated-ascii.js` — portrait rendering and animation
- `portrait.js` — default settings
- `tools/embed-photo.js` — embeds a photo into `my-portrait.js`

## License

MIT. See [LICENSE](LICENSE).
