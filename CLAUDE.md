# CLAUDE.md — AI Assistant Guide for git_test

This repository is a learning project following [The Odin Project](https://www.theodinproject.com/) web development curriculum. It serves as a hands-on sandbox for practicing HTML fundamentals and Git workflows.

---

## Repository Structure

```
git_test/
├── README.md                          # Project description
├── hello_world.txt                    # Simple text file used in Git practice
├── html-boilerplate/
│   ├── index.html                     # HTML boilerplate exercise (text formatting, em/strong)
│   └── lists.html                     # Ordered and unordered list examples
├── interneting-links-and-images/
│   ├── links.html                     # Anchor tag exercise
│   ├── images.html                    # Image tag exercise (stub)
│   ├── misc/
│   │   └── extras.html                # Stub page for extras
│   └── img/
│       ├── mochi.gif
│       ├── mochi.jpg
│       ├── mochi.png
│       └── mochi.svg
└── odin-links-and-images/
    ├── index.html                     # Homepage with external/internal links and an image
    ├── pages/
    │   └── about.html                 # About page with back-link and image
    └── img/
        └── dog.jpg                    # Photo of Charles the pug
```

---

## Purpose & Context

This is a **beginner Git and HTML tutorial repository**, not a production application. It contains:

- **Git practice**: The commit history (`hello_world.txt`, `README.md` edits) reflects basic Git add/commit/push exercises from The Odin Project's Git Basics lessons.
- **HTML exercises**: Static HTML files exploring boilerplate structure, text formatting, lists, links, and images — aligned with The Odin Project's HTML Foundations curriculum.

There is no build system, package manager, test suite, or server-side code.

---

## Development Workflow

### Branching
- The default history branch is `master` (local) / `main` (remote origin).
- Feature/AI branches follow the pattern `claude/<description>-<id>`.

### Making Changes
Since this is a static HTML project, no compilation or build step is needed. To work on files:

1. Edit HTML files directly.
2. Open them in a browser to verify visually (no dev server required).
3. Commit with a descriptive message.

### Git Conventions
Commit messages used in this repo follow a short, imperative style:
- `Add hello_world.txt`
- `Edit README.md and hello_world.txt`
- `Fix index.html & add lists.html`
- `A bunch of tutorial stuff added`

Keep commit messages concise and descriptive of what changed.

---

## HTML Conventions

Based on the existing files:

- **DOCTYPE**: Always `<!DOCTYPE html>` on line 1.
- **Lang attribute**: Use `lang="en"` on the `<html>` tag where present (some older exercise files omit it — prefer including it).
- **Charset**: `<meta charset="UTF-8">` (or `utf-8`) in `<head>`.
- **Viewport**: Include `<meta name="viewport" content="width=device-width, initial-scale=1.0">` for responsive-ready pages.
- **Indentation**: 2 or 4 spaces (both styles exist across files; match the file you're editing).
- **External links**: Use `target="_blank" rel="noopener noreferrer"` for security.
- **Images**: Always include `alt` text; specify `height` and `width` attributes when known.

---

## Key Files at a Glance

| File | What it demonstrates |
|------|----------------------|
| `html-boilerplate/index.html` | HTML document structure, `<em>`, `<strong>` |
| `html-boilerplate/lists.html` | `<ul>`, `<ol>`, `<li>` |
| `interneting-links-and-images/links.html` | Relative `<a href>` links |
| `interneting-links-and-images/images.html` | Placeholder for image exercises |
| `odin-links-and-images/index.html` | External + internal links, `<img>` with alt/size |
| `odin-links-and-images/pages/about.html` | Multi-page navigation, relative paths |

---

## Notes for AI Assistants

- This repo is **educational**, not production code. Avoid over-engineering solutions.
- There are **no tests, linters, or build tools** — don't assume or add them unless explicitly requested.
- When adding HTML, follow the conventions above and match the style of the file being edited.
- The `interneting-links-and-images/images.html` and `misc/extras.html` files are intentional stubs — they may be completed as future exercises.
- Prefer editing existing files over creating new ones.
