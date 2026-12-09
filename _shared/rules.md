# Rules - what every change must respect

1. **Nothing personal in the repository.** No tokens, Gist IDs, room codes or real to-dos in any file, default value, placeholder or example. Credentials live only in the browser's storage per device and in `~/.synctask.json` for the tool. A new visitor must start empty with every sync channel off.
2. **No sync without the user's action.** Nothing may send to-do data on page load unless that device was configured by its user.
3. **Data from other devices is untrusted.** Escape it with `escapeHtml` or set `textContent`; never put it in `innerHTML` raw. A link from that data becomes clickable only if it is a plain `https://` address.
4. **No third-party request may carry to-do data or pairing codes.** This is why the QR-code service was removed.
5. **After changing any file the page loads**, raise `CACHE_NAME` in `sw.js` and the `?v=` numbers in `index.html` together, or installed apps keep the old files.
6. **Slack is read-only.** Nothing in this project sends or drafts messages.
7. **Anything that rewrites the Gist file keeps the keys it does not know.**
8. **The optional servers have no login.** Never expose `server.js` or `api/sync.php` to the internet.
