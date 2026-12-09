# js - the page's scripts

One job: everything the page does after it loads. Four files, loaded in this order by `index.html`.

| File | Job |
|---|---|
| `p5-audio.js` | sounds and background music |
| `storage.js` | saves to-dos, settings and summaries in the browser; merges copies, newer wins |
| `sync.js` | sync channels: private Gist (the lasting store), encrypted live sync, P2P, optional local servers |
| `app.js` | wires the page: list, filters, edit and sync windows, day summary |

## Inputs
- Reference (every run): `../_shared/rules.md`
- Reference (every run): `../_shared/data-shape.md`
- Working (this change): the one file above that owns the behaviour, plus `../index.html` for the element ids it uses

Do NOT load: all four scripts at once, `../css/style.css` unless the change is visual, `../package-lock.json`.

## Process
1. Find the owning file in the table; read only the part you change.
2. Make the change. Text from other devices goes through `escapeHtml` or `textContent`.
3. Raise `CACHE_NAME` in `../sw.js` and every `?v=` number in `../index.html`.

## Outputs
- the edited script, plus the version bump in `../sw.js` and `../index.html`

## Check
A person opens http://localhost:3001 (started with `node server.js`), tries the changed behaviour and confirms the browser console shows no errors.
