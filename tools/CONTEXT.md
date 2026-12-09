# tools - command-line access to the to-do data

One job: let Claude or a person read and change the same private Gist the app syncs with, without opening the app.

## Inputs
- Reference (every run): `../_shared/data-shape.md`
- Reference (every run): `../_shared/rules.md`
- Working (this change): `todo.mjs`

Credentials come from `~/.synctask.json` in the user's home folder (`{ "token": "...", "gistId": "..." }`). Never read it into a chat, never copy it into this repository.

Do NOT load: the page's scripts, unless the data shape itself is changing.

## Process
1. Run `node tools/todo.mjs` to see the commands.
2. Change `todo.mjs`. New logic gets a line in its `selftest`.
3. If a command's name or arguments change, update `../.claude/skills/worklog/SKILL.md` and tell the user: callers outside this repository use the same commands.

## Outputs
- the edited `todo.mjs`

## Check
Run `node tools/todo.mjs selftest`. It must print `selftest ok`.
