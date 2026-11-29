# Pranjul Sharma — Portfolio

Personal portfolio site. Plain HTML/CSS/JS with no build step or dependencies.

## Structure

```
index.html   # all content (sections: hero, about, experience, projects, skills, education, contact)
styles.css   # theme tokens (dark/light) + layout
script.js    # theme toggle, mobile menu, scroll reveal, active nav
resume.pdf   # linked from the nav "Resume" button
assets/      # images (profile photo, logos)
```

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Updating content

- **New job:** copy an `<li class="tl-item reveal">` block in `#experience` (newest first).
- **New project:** copy an `<article class="card project reveal">` block in `#projects`.
- **Profile photo:** add `assets/profile.jpg` and replace the `.terminal` block in the hero with
  `<img src="assets/profile.jpg" alt="Pranjul Sharma" class="avatar" />`.
- **Resume:** overwrite `resume.pdf`.
- **Colors:** edit `--accent` / `--accent-2` in `styles.css`.

## Deploy

Pushes to `main` deploy automatically (GitHub Pages / Cloudflare Pages / Vercel, depending on setup).
