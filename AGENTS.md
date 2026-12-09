# SyncTask - entry file: where things live and where to go

A Persona-themed to-do list: a static web app with no build step, published to GitHub Pages from `main`. The whole repository is uploaded, so every tracked file is public.

Read [the rules](_shared/rules.md) before changing anything. They are short and they prevent leaks.

## Where things live

| Path | What it holds |
|---|---|
| `index.html`, `css/style.css` | the single page and all styling |
| `js/` | the app's scripts; see [js/CONTEXT.md](js/CONTEXT.md) |
| `sw.js`, `manifest.json`, `assets/` | offline cache, install metadata, images, font and sounds |
| `tools/` | command-line access to the to-do data; see [tools/CONTEXT.md](tools/CONTEXT.md) |
| `_shared/` | reference that stays the same: [rules](_shared/rules.md), [data shape](_shared/data-shape.md) |
| `.claude/skills/worklog/` | the skill for adding to-dos and writing a day summary from a chat |
| `server.js`, `api/`, `main.js` | optional extras, not the main path; see [CONTEXT.md](CONTEXT.md) |

## Route by task

| If you are | Go to | Then |
|---|---|---|
| changing how the page looks or behaves | `index.html`, `css/style.css`, [js/CONTEXT.md](js/CONTEXT.md) | bump the cache version (rules) |
| changing sync or storage | [js/CONTEXT.md](js/CONTEXT.md), [data shape](_shared/data-shape.md) | check the tool still matches |
| changing the to-do tool | [tools/CONTEXT.md](tools/CONTEXT.md) | run its self-check |
| changing what a to-do or summary contains | [data shape](_shared/data-shape.md) | update app and tool together |
| unsure what a change will hit | [CONTEXT.md](CONTEXT.md) | read the row for what you touch |
| asked to add to-dos or write a day summary | the `worklog` skill | follow the skill |

## Check a change

1. Run `node tools/todo.mjs selftest`.
2. Run `node server.js`, open http://localhost:3001 and look at the browser console.
