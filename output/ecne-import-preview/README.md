# ECNE Lumora Import Preview

This preview maps the attached local source files into an importable ECNE Lumora catalog shape without storing the full content in git.

## What Was Found

- Local/external catalog items mapped: 1377
- DJVU: 2
- EPUB: 1001
- EPUB3: 150
- PDF: 223
- TXT: 1
- Project Gutenberg Top 150 CSV rows added: 150
- Gutenberg books specially marked in library: 150
- Gutenberg title matches already present in local sources: 63
- Cloud source links extracted from PDFs: 7
- Cover samples extracted: 9


## Import Shape

- Project Gutenberg rows are external pull candidates using the provided EPUB3 URLs; they should be mirrored to HiDrive during server import before production serving.
- EPUB titles can be unpacked from `FE - EPUB.zip` and staged to `/users/ecne76/ECNE-Lumora/titles/<slug>/ebook.epub`.
- PDF/DJVU/TXT titles can be cataloged, but the web reader needs a PDF/document viewer path for those formats.
- Audio is not local yet; the audio PDF provides Google Drive and MEGA source links that need a server-side downloader before MP3 staging.
- Each item is marked `rights_review_status: needs_review` until distribution rights are confirmed.


## Library Marking

Every Project Gutenberg Top 150 item includes:

- `library_card_badge: Gutenberg Top 150`
- `special_collection: project-gutenberg-top-150`
- `collection_tags` including `project-gutenberg-top-150`
- `library_marker` with label, style, rank, and UI priority
- `badges[]` for reader/library card rendering

The reader UI should display these titles with the `Gutenberg Top 150` badge and can sort/promote them using `library_marker.ui_priority`.

## Files

- `source-audit.json`: source file sizes, PDF links, and counts.
- `catalog-preview.json`: full generated catalog preview with HiDrive destination paths.
- `sample-preview.json`: smaller sample for quick review.
- `covers/`: extracted sample embedded EPUB covers.

## Next Import Step

Run the import on the VPS, not Windows, so the server can download cloud sources, unzip packages, normalize filenames, and rsync directly into HiDrive using the key you already connected.
