# Data shape - what a to-do and a day summary contain

The app (`js/storage.js`, `js/app.js`) and the tool (`tools/todo.mjs`) must agree on this. Change both in the same commit.

## The Gist file

One file, `synctask-data.json`:

```json
{ "version": 1, "updatedAt": 0, "tasks": [], "categories": [], "summaries": {} }
```

## A to-do (`tasks[]`)

| Field | Meaning |
|---|---|
| `id` | `task_<time>_<random>`, never reused |
| `title` | one line |
| `priority` | `low`, `medium` or `high` |
| `category` | `Work`, `Personal`, `Shopping` or `Study`; the sidebar knows only these |
| `dueDate` | `YYYY-MM-DD` or `null` |
| `notes` | first line is shown as the summary; the rest opens as the explanation |
| `completed`, `completedAt` | done or not, and when |
| `subtasks`, `tags` | arrays, currently unused by the page |
| `createdAt`, `updatedAt` | times in milliseconds |
| `deletedAt` | set instead of removing, so the delete reaches other devices |
| `source` | optional `https://` link to the message the to-do came from |

Two copies of one to-do are merged by `updatedAt`: the newer one wins.

## A day summary (`summaries["YYYY-MM-DD"]`)

| Field | Meaning |
|---|---|
| `text` | the summary, written by Claude |
| `updatedAt` | time in milliseconds; the newer copy wins per day |
| `pasted` | the user ticked it as pasted; the tool refuses to overwrite a pasted day |
