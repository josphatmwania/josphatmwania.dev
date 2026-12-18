# josphatmwania.dev

My personal site: a single static page with plain HTML and CSS, no framework and no build step.

## Run it locally

```bash
python3 -m http.server 8000
```

Open http://localhost:8000.

## Layout

```text
index.html             the page: hero, projects/, CHANGELOG, build.gradle, say hello
styles.css             design tokens, light and dark themes, layout
assets/                photo and app screenshots
Josphat-Mwania-CV.pdf  linked from "Download CV"
```

## Assets

The page expects these files in `assets/`:

| File           | Used for                    |
|----------------|-----------------------------|
| `me.jpg`       | photo in the hero preview   |
| `little.png`   | Little rider app screenshot |
| `rfit.png`     | R-Fit trainee and trainer   |
| `droidcon.png` | Droidcon Kenya screenshot   |
| `gror.png`     | Gror field app screenshot   |

## Deploy

The site is static, so any static host works. Point `josphatmwania.dev` at it.
