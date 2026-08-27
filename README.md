# render-markdown ⚡

Zero-network, deterministic markdown-to-HTML renderer with theme support, sidebar TOC, and a local dashboard.

![dashboard](https://img.shields.io/badge/dashboard-localhost:4747-c4a7e7?style=flat-square)
![themes](https://img.shields.io/badge/themes-5-89b4fa?style=flat-square)
![zero deps](https://img.shields.io/badge/deps-zero-a6e3a1?style=flat-square)

## Features

- **Instant render** — converts any `.md` file to styled HTML with a sidebar table of contents
- **5 built-in themes** — Dark, Light, Catppuccin Mocha, Rosé Pine, Gruvbox
- **Live theme switching** — swap themes in the rendered page without re-rendering
- **Local dashboard** — browseable index of everything you've rendered at `http://localhost:4747`
- **Archive/restore** — hide old renders from the dashboard, bring them back anytime
- **Zero network** — uses `npx marked` locally, no external calls
- **Deterministic output** — same file + same theme = same output path

## Quick Start

```bash
# Render a file
node cli.mjs README.md

# Render with a specific theme
node cli.mjs README.md --theme catppuccin-mocha

# Open the dashboard
open http://localhost:4747
```

The dashboard auto-starts in the background on every render.

## Usage

```
Usage: node cli.mjs <file.md> [options]

Options:
  --theme <name>   Theme (default: dark)
  --open           Open in browser after rendering
  --serve          Start dashboard server in foreground
  --stop           Stop background dashboard server
  --purge          Delete all cached HTML files
  --list           List cached files
  -h, --help       Show help
```

## Themes

| Theme             | Background | Accent      |
|-------------------|-----------|-------------|
| `dark`            | #0d1117   | GitHub Dark |
| `light`           | #ffffff   | GitHub Light|
| `catppuccin-mocha`| #1e1e2e   | Catppuccin  |
| `rose-pine`       | #191724   | Rosé Pine   |
| `gruvbox`         | #282828   | Gruvbox     |

Add custom themes by dropping a `.css` file in the `themes/` directory.

## Dashboard

The dashboard at `http://localhost:4747` provides:

- Reverse-chronological index of all renders
- Instant search by title, theme, or source path
- Click any entry to view the rendered HTML
- Archive/restore entries
- Hacker News and Show HN feeds
- Research article reader (fetches from d3dev.pages.dev)

### Environment Variables

| Variable          | Default | Description           |
|-------------------|---------|-----------------------|
| `RENDER_MD_PORT`  | `4747`  | Dashboard server port |

## As a Pi Skill

This repo doubles as a [pi coding agent](https://github.com/earendil-works/pi-coding-agent) skill. Copy or symlink into your skills directory:

```bash
# Clone
git clone https://github.com/rk185371/render-markdown.git \
  ~/.pi/agent/skills/render-markdown

# Or symlink an existing clone
ln -s /path/to/render-markdown ~/.pi/agent/skills/render-markdown
```

The agent will auto-discover the skill via `SKILL.md` and use it when you say "render this markdown", "preview this file", etc.

## File Structure

```
render-markdown/
  cli.mjs         — CLI renderer (render + manifest update)
  server.mjs      — Dashboard HTTP server
  SKILL.md        — Pi skill definition
  config.json     — Default theme config
  package.json    — Package metadata
  themes/         — CSS theme files
    dark.css
    light.css
    catppuccin-mocha.css
    rose-pine.css
    gruvbox.css
  cache/          — Generated HTML output (gitignored)
  content/        — Rendered markdown copies (gitignored)
  manifest.json   — Render history (gitignored)
```

## License

MIT
