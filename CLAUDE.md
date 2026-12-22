# playlist-viewer

Static Hebrew (RTL) site of Chaim Salman's YouTube recordings. Everything is in `index.html`; no build step. Served by GitHub Pages from `main`: https://talsal.github.io/playlist-viewer/

Talk to the owner in Hebrew unless they write in another language. The repo is public: never commit email addresses, keys or private details.

## Adding an article by אהרון קלה

1. Add `{id, title, paragraphs}` to `const ARTICLES` in `index.html`, just before the entry with id `bereshit` (after the other topic articles). `id` is a short English slug.
2. Keep the author's wording. Fix typos and punctuation when asked to edit; each section heading or bullet is its own paragraph. Do not add text to the `book-full` entry.
3. Never guess unreadable handwriting or garbled words: show the doubtful parts and ask. Tell the owner about factual claims that look wrong, and change them only with approval.
4. Check that `ARTICLES` and `playlists` still parse, then commit and push to `main`.
5. Confirm the new `id` appears on the live page (add `?v=<commit>` to get past the cache).
6. After publishing, offer to reply to the existing "אהרון קלה" mail thread with: "המאמר הבא מוכן: <title>" and the site link. Send only when the owner says so; the recipient is the one already on that thread.

## Working notes

- Stage files by name, not `git add -A`.
- Skills in `.claude/skills/` (`deploy`, `sync-content`) may mention local paths; use the repository root instead.
- If `main` cannot be pushed to directly, open a pull request and say that the site updates only after it is merged.
- `demo-he.html`, `demo-en.html`, `demo-fr.html` are unlisted pages for prospective clients. Do not link them from the site, and keep every claim in them true.
