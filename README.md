# nirajkashyap.github.io

Personal portfolio and blog of **Niraj Kashyap**, live at **https://nirajkashyap.github.io**.

Built with [Hugo](https://gohugo.io/) and the [hugo-book](https://github.com/alex-shpak/hugo-book) theme, served by GitHub Pages from the `docs/` folder on `master`. The repo also holds an Obsidian knowledge base maintained with LLM-driven wiki skills.

## What's inside

| Path | Purpose |
|---|---|
| `hugo-blog-source/` | Hugo source: config (`hugo.yaml`), content, layouts, static assets, theme submodule |
| `docs/` | Compiled site output served by GitHub Pages (generated — don't edit by hand) |
| `wiki-vault/` | Obsidian vault (concepts, entities, skills, references, synthesis, journal, projects) |
| `wikis/` | Source documents fed into wiki ingest |
| `.claude/skills/`, `.agents/skills/` | Claude Code skills for the wiki pipeline (`/wiki-ingest`, `/wiki-query`, `/wiki-lint`, …) |

### Content

- **Blog posts** (`content/posts/`) — finite state machines, durable execution, BPMN vs FSM workflows, and related topics.
- **Docs** (`content/docs/`) — getting-started guides for Python and TypeScript.
- **Landing page** (`content/_index.md`) — profile, skills, work experience and certifications, all driven by front matter.

## Getting started

```sh
git clone --recurse-submodules https://github.com/Nirajkashyap/nirajkashyap.github.io.git
cd nirajkashyap.github.io/hugo-blog-source

# If you cloned without submodules:
git submodule update --init --recursive
```

Requires Hugo **extended** (developed with v0.160).

## Common commands

Run everything from `hugo-blog-source/`:

```sh
hugo server -D                          # local dev server, including drafts
hugo new posts/my-post-title.md         # new blog post
hugo new docs/section-name/page.md      # new docs page
hugo build                              # production build → ../docs
```

## Deploying

There is no CI/CD. To publish:

1. `cd hugo-blog-source && hugo build`
2. Commit the updated `docs/` directory.
3. Push to `master` — GitHub Pages serves `docs/`.

## Customisations

- `layouts/baseof.html` — overrides the theme base template (GTM hooks, social icon styling).
- `layouts/partials/docs/inject/` — Google Tag Manager injection (`gtmID` in `hugo.yaml`).
- `layouts/404.html` — custom 404 page.
- `themeRef/` — alternate reference configs (docs-sidebar hugo-book, PaperMod); not used in production.

Theme files under `themes/hugo-book` are a git submodule and should not be edited directly.
