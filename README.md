# Happy Birthday, Naaila 🎂

An interactive, tech-themed birthday card built as a single self-contained HTML file
(`index.html`) — no build step, no dependencies.

## What it does
Hit **Power on** and it runs a birthday "boot" sequence:

1. A boot log counts down to the birthday and decodes the name from binary.
2. The year / month / date reels spin and lock onto **2026 · AUG · 28**.
3. **HAPPY BIRTHDAY / NAAILA HOSSAIN** resolves from a stream of 0s and 1s.
4. A beach scene plays — surf rolling up the sand and drawing back.
5. The photo materializes through a binary pixel-decode.
6. Fireworks burst over the photo, then confetti and the birthday message.

All colors ride a continuously cycling hue. The photo is embedded in the file, so it
works fully offline — nothing is uploaded anywhere.

## Run it locally
Just open `index.html` in any browser, or serve it:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Publish it (GitHub Pages)
1. Create a new empty repo on GitHub (no README).
2. Push this repo (see commands below).
3. In the repo: **Settings → Pages → Branch: `main` / root → Save**.
4. Your card goes live at `https://<username>.github.io/<repo>/`.
