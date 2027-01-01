# The Human Archive — Foundation

A static, portable public archive. The website is a presentation layer; `content/archive.json` is the catalogue source of truth.

## Preview locally
Open `index.html` in a browser. If your browser blocks local JSON loading, run a simple local web server from this folder (for example `python -m http.server 8000`) and visit `http://localhost:8000`.

## Publish
A simple first host is GitHub Pages. Create a public repository, upload the contents of this folder to its root, then enable Pages in repository Settings. GitHub Pages publishes static HTML/CSS/JS from a repository. A custom domain can be connected later. Do not put private drafts or sensitive files in a public repository.

## Important catalogue integrity note
This initial catalogue includes 21 Facebook-related records and 14 notebook titles. It is an index of recovered leads, not a complete transcription of all original writing. Each record has a status describing what is currently known. Do not replace summaries with invented prose. Import original text only after locating and verifying its source.

## Adding a work
1. Add a record to `content/archive.json`.
2. Give it a stable `id`, original `date` (if known), exact `title`, collection, topics, status, and description.
3. Put the verbatim original in `text`. Do not silently correct spelling, punctuation, or grammar. If an edited reading copy is desired, preserve a separate original and label the edited version.
4. Keep source provenance in `source` (e.g. conversation date, original Facebook URL, notebook filename/page, image filename).
5. Update `preservation/MANIFEST-SHA256.txt` after changes.

## Preservation workflow
- Keep an untouched master copy and separate public access copy.
- Maintain at least three copies, on at least two kinds of media, with one copy in a different physical location.
- Use open, documented formats: UTF-8 TXT, Markdown, JSON, HTML, PDF/A where appropriate; keep original media files too.
- Generate SHA-256 checksums and verify them periodically.
- Make periodic static exports and submit individual public pages to Internet Archive Save Page Now; one Save Page Now submission is not a guarantee of a whole-site crawl or future availability.
- Review storage media and formats periodically; migrate before they become unreadable.
- Keep an export README and schema so a future person can understand the archive without this website.

## Attribution and rights
Public reading and sharing are enabled. The author retains copyright unless explicitly stated otherwise. Public visibility does not mean public domain or permission to commercially reuse the work. The author's chosen public name is not yet supplied, so the site currently uses a neutral placeholder.
