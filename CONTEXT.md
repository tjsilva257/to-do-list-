# SyncTask - the map: what moves when you change something

The flow in one line: the page stores to-dos in the browser, syncs them through a private GitHub Gist, and the tool reads and writes that same Gist from the command line.

## If you change this, check that

| You change | It also hits | It does not hit |
|---|---|---|
| any file the page loads (`index.html`, `css/`, `js/`, `assets/`) | `sw.js` cache name and the `?v=` numbers in `index.html`, or installed apps keep old files | the tool |
| the to-do or summary fields | `js/storage.js`, `js/sync.js`, `js/app.js`, `tools/todo.mjs`, [data shape](_shared/data-shape.md) | `css/`, `server.js` |
| the Gist file layout in `js/sync.js` | `tools/todo.mjs` (same file name and keys) and every device still running an older copy of the app | live sync and P2P, which carry single to-dos only |
| the path or commands of `tools/todo.mjs` | the worklog skill in `.claude/skills/worklog/`, and callers outside this repository (below) | the page |
| the room-code or pairing logic in `js/sync.js` | every paired device: they must all run the new version to keep talking | Gist sync |
| a file name or folder at the root | GitHub Pages serves these exact paths; `sw.js` lists them; `main.js` loads `index.html` | - |

## Callers outside this repository

Nothing in the tree names these, so they break silently:

- Scheduled Claude jobs and a personal copy of the worklog skill may call `tools/todo.mjs` by absolute path. Do not move or rename it without updating them.
- The tool reads credentials from `~/.synctask.json`, a file in the user's home folder that must never be in this repository.
- GitHub Pages publishes the repository root as the site.

## Three kinds of code

- **Main path**: `index.html`, `css/`, `js/`, `sw.js`, `manifest.json`, `assets/`, `tools/`.
- **Optional, still works**: `server.js` (local sync server, also used to preview the page) and `api/sync.php` (same idea for a PHP host). No login: home network only.
- **Leftover**: `main.js`, `package.json` build scripts and `.github/workflows/release.yml` wrap the page as a Windows program. The installable web app replaced that; touch only if asked.

## Where this structure bends the method, on purpose

- `tools/` is not named `_tools/`: outside callers use the current path.
- Only `js/` and `tools/` carry a `CONTEXT.md`. The other folders hold one kind of file each and this page covers them.
- `CLAUDE.md` imports the rules as well as `AGENTS.md`, so the leak-prevention rules load in every Claude Code session without relying on a link being followed.
- Nothing personal is produced into this repository. To-dos and summaries live in the user's private Gist, so there are no `output/` folders here.
