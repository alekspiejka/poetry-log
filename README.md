# Poetry Log

A single-file app for writing and keeping poems.

## What it does

- **write** — a title and an open field. The frame grows with the poem. Drafts are saved automatically as you type, so an unfinished poem survives a closed tab. Below the poem there is an optional one-line note to self ("what is not working yet?") saved together with that draft.
- **poems** — all saved poems listed by title and date. Open one to read it, edit it, or delete it.
- **versions** — editing never overwrites. "Save as new version" adds the changed text (and a fresh note, if you write one) on top of the poem's history. A row of dates under the title lets you read any earlier version; the word **notes** under a version unfolds the note you wrote at that time. Individual versions can be deleted; deleting a poem removes all of them.
- **italics** — wrap a span in asterisks while writing (`the *quiet* machine`) and the reading view renders it in italics, asterisks hidden. Works in notes too. A pair of asterisks can cross line breaks, so a whole stanza can be italicized with one mark before and one after. An unpaired asterisk stays a literal asterisk — but note that any two asterisks in a poem will pair up, so an even number of "decorative" asterisks will be read as markup. The stored text and the exports keep the asterisks as typed.
- Line breaks and spacing are preserved exactly as typed.
- Light and dark mode (dark by default), switched with the moons at the bottom. Full moon: light. Crescent: dark.

## Where the poems live

Everything is stored locally in the browser (localStorage), on the device where it was written. Nothing leaves your machine. This also means poems do **not** sync between devices, and clearing browser data deletes them.

**export** downloads all poems, with their full version histories, as a JSON file. **import** asks what to do with the file:

- **Merge** (the default for syncing): new poems are added, and poems that exist on both sides have their version histories combined, so nothing is lost in either direction. Importing the same file twice is harmless. One consequence: a version deleted on one device will come back if it still exists in an imported backup.
- **Replace**: the file becomes the whole collection on this device, discarding what was there. Use this when one file is meant to be authoritative — for example after editing the JSON by hand (re-dating poems, corrections). When replacing, do it on every device, or the next merge will reintroduce the old data.

Use export and import to move poems between devices and to keep backups. Export regularly.

## Running it

Open `index.html` in any browser, or serve it from http://alekspiejka.github.io/poetry-log.

## License

Do what you want with it.
