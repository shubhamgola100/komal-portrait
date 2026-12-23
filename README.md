# Image Portrait

> A cinematic, CGI-inspired portrait rendered entirely with Portrait characters in the browser.

Turn a normal photo into a living digital portrait with breathing, blinking eyes,
cursor tracking, wind-driven hair, cinematic reveals, particles, light, and
film-style effects.

Built with plain HTML, CSS, and JavaScript. No libraries, build tools, or server
are required.

## VFX & CGI Features

- Cinematic camera reveal and full-screen composition
- Breathing body motion and flowing hair
- Blink animation and eyes that follow the cursor
- Wind, ripple, shimmer, dust, and spotlight effects
- Film grain, vignette, glow, and dark/paper themes
- Interactive touch and mouse reactions
- Optional hand and finger motion details
- Reduce-motion support for accessibility

## Quick Start

1. Open `index.html` in any modern browser.
2. Choose one or more photos or videos, or drag them onto the page.
3. Use the gallery or arrow keys to switch media.

Your photo stays on your device and is never uploaded.

## Create a Permanent Portrait

Install [Node.js](https://nodejs.org), then run:

```bash
node tools/embed-photo.js my-photo.jpg
```

This creates `my-portrait.js` containing your photo and portrait settings.
Open `index.html` again to view it without choosing the photo each time.

> `my-portrait.js` may contain a private photo. Do not share or publish it unless
> you want the image to be public.

## Controls

| Key / Action | Result |
| --- | --- |
| `C` | Set eye and face positions |
| `D` | Show settings and guide shapes |
| `T` | Switch between dark and paper themes |
| `S` | Save the current frame as a PNG |
| `R` | Replay the cinematic reveal |
| `←` / `→` | Switch between uploaded photos |
| Mouse / touch | Move the gaze and create ripples |
| Drop a photo or video | Load a new portrait instantly |

## Best Results

- Use a clear, front-facing portrait
- Keep the face evenly lit
- Use a plain or transparent background
- Frame the head and shoulders in the center
- Use a photo around 700–1200 px wide
- For videos, use a clear, front-facing clip with a supported browser format

## Project Files

| File | Purpose |
| --- | --- |
| `index.html` | Main browser page |
| `style.css` | Layout and welcome screen |
| `animated-Portrait.js` | Portrait renderer, animation, and VFX |
| `portrait.js` | Default portrait settings |
| `tools/embed-photo.js` | Embeds a photo into `my-portrait.js` |
| `my-portrait.js` | Generated private portrait file |

## How It Works

The photo or video frame is resized to a small canvas and sampled pixel by
pixel. Brightness selects an ASCII character, while color and contrast preserve
the image's shape. Video frames are captured periodically and fed through the
same renderer. Each character is then animated independently to create
breathing, hair, lighting, ripples, and other cinematic effects.

## License

Released under the [MIT License](LICENSE).
