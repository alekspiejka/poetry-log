# Poetry Log

A single-file app for writing and keeping poems.
## What it does

- **write** — a title and an open field. The frame grows with the poem. Drafts are saved automatically as you type, so an unfinished poem survives a closed tab.
- **poems** — all saved poems listed by title and date. Open one to read it, edit it, or delete it.
- Line breaks and spacing are preserved exactly as typed.
- Light and dark mode (dark by default), switched with the moons at the bottom. Full moon: light. Crescent: dark.

## Where the poems live

Everything is stored locally in the browser (localStorage), on the device where it was written. Nothing leaves your machine. This also means poems do **not** sync between devices, and clearing browser data deletes them.

**export** downloads all poems as a JSON file. **import** merges a JSON backup into the current collection without duplicating. Use these to move poems between devices or to keep a backup. Export regularly.

## Running it

Open `index.html` in any browser, or serve it from http://alekspiejka.github.io/poetry-log.

## License

Do what you want with it.
