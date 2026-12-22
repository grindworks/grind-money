# Money: details

Values, formats, past faults and reasons for this product. `AGENTS.md` is what to follow; open the part you need before working in its area.

## 1. Stack

- Vanilla JavaScript, no frontend framework.
- Wasm SQLite (`sql.js`): the database lives in memory. Manage memory explicitly (`stmt.free()`, `db.close()` before re-instantiating) to prevent leaks.
- Tailwind CSS v4.3.1. `./build.sh` downloads the standalone binary for the current OS on first run and checks its pinned SHA-256. The binary is git-ignored. npm is a development tool only (Prettier); nothing from `node_modules` ships.

## 2. Data and files

- Name (owner, 2026-12-08): the app is shown as **Money**, like Cash, People and QR Coder. Internal identifiers keep the old name and never change: `DB_NAME = 'GrindMoneyDB'` (the IndexedDB draft store; renaming it loses users' drafts), the `grindmoney-` prefix of `CACHE_NAME` in `sw.js`, the `.money` extension, the `GRINDEN2` format, the `/tools/money/` URL and the repository name.
- Files: SQLite databases opened as `.money` or `.grind` (`manifest.json` file handlers).

## 3. UI

- Look, top bar, shortcuts, toasts, dialogs, wording and languages follow the UI section of the PWA rules (`pwa.md`). Do not restate them here; add only what differs.
- Product-specific top-bar controls: the account dictionary selector, placed before the file password field.
- UI language: Japanese only, for Japanese users. Strings stay inline in `index.html` and `main.js`; money has no `lang/` folder or `i18n.js`, and no language choice.

## 4. Known gaps against the PWA rules (`pwa.md`)

- Japanese comments in `main.js` and `index.html` stay: `web.md` §5 do not require rewriting existing comments.
- `sw.js` has an `offline.html` fallback; keep it in the precache, and keep its text bilingual.

## Opening, saving and the kept backup

- Opening a file replaces the open one only after the new file proves readable: a plain `records` table with integer ids, and settings that load. On any failure the open file, its name and its password stay.
- The field being edited is committed to the old file first, and the old rows are removed before the new ones are drawn, because row ids repeat across files.
- Text typed into an add row but not added keeps the file marked as unsaved after a save, with a message.
- A backup the user chose to keep at startup (`keepStoredDraft`) survives opening and saving files. Only a newer backup replaces it.
- Setting, changing or removing the password marks the file as unsaved.
- A file changed outside the window since it was opened or saved (size or time differs) asks before it is overwritten.
- A save writes to the file that was open when it started; opening another file waits until it finishes.
- CSV import: columns are detected again for every file, rows without a date are skipped and counted, and an amount with irregular comma grouping (`12,34`) is refused.
- Export: a negative 売掛金 or 未収入金 is a payment received, so it is written as 普通預金 / 売掛金.
