# Supported E-Book Formats & Parsing Pipeline

Koobook (`com.niven.audible`) parses all imported files locally on your Android device before building the chapter index and audio playback queue.

## 1. EPUB (`.epub` — EPUB2 & EPUB3)
- Supports standard reflowable EPUB2 and EPUB3 archives, including Calibre exports and public-domain editions.
- Extracts leaf text blocks cleanly for poetry, essays, and web novels without duplicating nested containers.
- Merges split heading/subtitle anchors to keep chapter titles readable.
- Automatically scores and filters front matter (covers, ISBN/copyright pages, link-heavy inline tables of contents, blank image-only pages, and isolated footnote stub files) so playback starts at **Chapter 1**, while keeping front matter available in the chapter list.
- Explicitly detects and reports DRM-encrypted EPUBs and fixed-layout comic/picture EPUBs.

## 2. PDF (`.pdf`)
- Fast embedded text-layer extraction (optimized to import 500-page PDFs in roughly 5–8 seconds).
- Samples body pages (skipping cover pages) to identify the book's primary language accurately.
- Fuses embedded PDF bookmark outlines with page navigation so multi-chapter books remain easy to jump through.
- Repairs line-end hyphenated words split across lines.
- Strips isolated header and footer page numbers so audio narration flows uninterrupted.
- **Note:** Password-protected PDFs and image-only scanned PDFs without an embedded text layer cannot be narrated.

## 3. Kindle Formats (`.mobi`, `.azw`, `.azw3`, `.prc`)
- Native parser for DRM-free MOBI6, KF8/AZW3, AZW, and PRC files—no external conversion required.
- Strips real-world PalmDOC extra-data flags cleanly before chapter splitting.
- Extracts embedded book cover images and detects body language automatically.

## 4. Word Documents (`.docx`)
- Splits chapters using `Heading1` through `Heading6` document styles.
- Preserves structured tables and nested bullet/numbered lists.
- Filters out Word tracked deletions (`<w:del>`) so removed draft text is never read aloud.
- Supports non-standard document XML paths exported by LibreOffice and Pandoc.

## 5. FictionBook 2 (`.fb2`)
- Fault-tolerant XML parser handling custom entities common in real-world FB2 archives.
- Reads XML encoding declarations including `Windows-1251` and `UTF-8`.
- Extracts embedded Base64 cover artwork.
- Automatically skips separate footnote bodies during main audiobook playback.

## 6. Plain Text & Markdown (`.txt`, `.md`)
- Automatic character-set detection supporting `UTF-8`, `GB18030` / `GBK`, `Big5`, and `UTF-16LE/BE`.
- Unwraps 70-column hard-wrapped plain text (common in classic English plain-text archives) into natural paragraphs.
- Detects chapter boundaries across multiple languages.

## Privacy & Local Storage
All imported files, parsed chapter indexes, reading progress, and favorites are stored locally in Koobook's private on-device storage. See the full [Privacy Policy](https://koobook.app/privacy/) for details.
