# adityaraj.github.io

Personal portfolio site for Aditya Raj, video editor and creator: a short bio, editing skills (After Effects, Photoshop, Premiere Pro), social links, and a carousel of Instagram reels.

It is a single static page, `index.html`, with no build step. GitHub Pages serves it from the `main` branch.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

Icons come from Font Awesome's CDN and the reels are Instagram embeds, so both need an internet connection.

## Editing

- **Showcase reels:** each reel is a `<div class="carousel-item">` with an `<iframe src="https://www.instagram.com/reel/<id>/embed">`. Add, remove or reorder those blocks; the carousel picks them up automatically.
- **Skills:** the `skills-section` block in `index.html`; the icons are the PNG files in the repo root.
- **Profile picture:** replace `profile_pic.png`.
- `Videos/` holds earlier reel uploads (`reel1.mp4` to `reel3.mp4`). The current page does not use them.
