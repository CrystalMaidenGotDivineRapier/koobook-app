<p align="center">
  <img src="assets/hero-banner.png" alt="Koobook — Turn EPUB, PDF, MOBI & AZW3 e-books into clean audiobooks on Android" width="840" />
</p>

<h1 align="center">Koobook</h1>

<p align="center">
  <strong>Android e-book to audiobook &amp; text-to-speech (TTS) reader for your own DRM-free library.</strong><br />
  Supports EPUB, PDF, MOBI, AZW3, PRC, DOCX, FB2, TXT &amp; Markdown &middot; Smart Chapter 1 auto-start &middot; Foldable dual-pane UI &middot; No account required.
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.niven.audible"><img src="https://img.shields.io/badge/Google%20Play-Download%20Koobook-34A853?style=for-the-badge&logo=google-play&logoColor=white" alt="Download Koobook on Google Play" /></a>
  <a href="https://koobook.app"><img src="https://img.shields.io/badge/Website-koobook.app-F47D31?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Koobook Official Website" /></a>
  <a href="https://www.producthunt.com/products/koobook"><img src="https://img.shields.io/badge/Product%20Hunt-Koobook-DA552F?style=for-the-badge&logo=producthunt&logoColor=white" alt="Koobook on Product Hunt" /></a>
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android" />
  <img src="https://img.shields.io/badge/UI%20Languages-16-281414?style=for-the-badge" alt="16 UI Languages" />
</p>

---

> This repository hosts the official documentation, format parsing notes, changelog, and public issue tracker for **Koobook** (`com.niven.audible`). The Android application itself is closed-source; please open an issue here if you encounter tricky EPUB/PDF/MOBI/FB2 files or want to suggest a feature.

## Why Koobook?

Most Android TTS readers either read pages of cover metadata, ISBNs, copyright boilerplate, inline tables of contents, and PDF page numbers before reaching Chapter 1, or lock personal e-book listening behind recurring subscriptions and mandatory logins.

Koobook focuses on **real-world personal e-book libraries** on Android:

- **10 DRM-free formats in one local library**: EPUB (EPUB2 & EPUB3), PDF (embedded text layer), MOBI, AZW, AZW3 (KF8), PRC, DOCX, FB2 (FictionBook 2), TXT, and Markdown.
- **Smart chapter cleaning & Chapter 1 auto-start**: Automatically skips covers, copyright notices, inline TOCs, isolated footnote stubs, and public-domain legal footers so playback begins cleanly at Chapter 1 (while keeping front matter accessible in the chapter list).
- **PDF & DOCX cleanup without regex**: Repairs hyphenated line breaks, strips isolated header/footer page numbers, merges embedded PDF bookmark outlines, and skips Word tracked deletions (`<w:del>`).
- **Automatic language & charset detection**: 80+ spoken narration languages, 16 UI languages, and automatic encoding detection (`UTF-8`, `GB18030/GBK`, `Big5`, `UTF-16`, `Windows-1251`).
- **Native foldable, tablet & landscape dual-pane player**: Unfolding an Android foldable or rotating to landscape switches to a split-view player with cover/controls beside synchronized sentence-highlighted text.
- **Local-first & zero registration**: No account or login needed. Imported e-book files stay stored locally on your Android device.

---

## Screenshots

| Library & Phone Player | Chapters & Synced Reader |
| :---: | :---: |
| <img src="assets/screen-home.png" alt="Koobook Library" width="220" /> <img src="assets/screen-player.png" alt="Koobook Player" width="220" /> | <img src="assets/screen-chapters.png" alt="Koobook Chapters" width="220" /> <img src="assets/screen-reader.png" alt="Koobook Synced Reader" width="220" /> |

### Native Foldable & Landscape Dual-Pane Mode

<p align="center">
  <img src="assets/screen-player-foldable.png" alt="Koobook Foldable Dual-Pane Player" width="380" />
  &nbsp;&nbsp;
  <img src="assets/screen-player-landscape.png" alt="Koobook Landscape Dual-Pane Player" width="420" />
</p>

---

## Supported Formats & Parsing Behavior

See [`docs/supported-formats.md`](docs/supported-formats.md) for the full technical breakdown.

| Format | Extensions | Key Parsing & Cleanup Features |
| :--- | :--- | :--- |
| **EPUB** | `.epub` (EPUB2 & EPUB3) | Reflowable parsing, leaf-block extraction for poetry/web novels, inline TOC & blank-cover filtering, footnote stub removal, Chapter 1 auto-start. |
| **PDF** | `.pdf` | Fast text-layer extraction, multi-page body language sampling, PDF bookmark outline fusion, line-end hyphen repair, isolated page-number stripping. |
| **Kindle (DRM-free)** | `.mobi`, `.azw`, `.azw3`, `.prc` | Native MOBI6 & KF8/AZW3 chapter splitting, PalmDOC extra-data flag stripping, cover extraction. |
| **Word Document** | `.docx` | Heading 1–6 chapter splitting, table & nested list preservation, tracked deletion (`<w:del>`) filtering, LibreOffice/Pandoc XML support. |
| **FictionBook 2** | `.fb2` | Fault-tolerant XML entity handling, `Windows-1251` & `UTF-8` support, Base64 cover extraction, separate footnote body skipping. |
| **Plain Text & Markdown** | `.txt`, `.md` | Auto charset detection (`UTF-8`, `GB18030/GBK`, `Big5`, `UTF-16LE/BE`), 70-column hard-wrap unwrapping, multilingual chapter heading detection. |

**Explicit limitations:** Koobook only imports **DRM-free** local files. DRM-encrypted store files, fixed-layout picture/comic EPUBs, password-protected PDFs, and image-only scanned PDFs without an embedded text layer are not supported.

---

## Objective Comparison with Other Android E-Book TTS Apps

| Feature | Koobook | Speechify | ElevenReader | @Voice Aloud Reader |
| :--- | :--- | :--- | :--- | :--- |
| **Primary Focus** | Personal DRM-free e-book library on Android | Cross-platform web/docs/OCR TTS | Cloud AI voice narration | Power-user Android TTS utility |
| **E-Book Formats** | EPUB2/3, PDF, MOBI, AZW3, PRC, DOCX, FB2, TXT, MD | PDF, DOCX, EPUB, web, OCR | EPUB, PDF, TXT, web links | EPUB, PDF, DOCX, FB2, HTML, TXT |
| **Chapter Cleaning & Ch. 1 Auto-Start** | Automatic | Basic | Basic | Manual regex rules |
| **Account Required** | No | Yes | Yes | No |
| **Foldable / Tablet Dual-Pane** | Native split-view | Standard UI | Single-column UI | Single-pane UI |
| **One-Time Lifetime Option** | Yes (Free + Monthly / Yearly / Lifetime) | No (subscription-only) | No (subscription / hours) | Yes (ad-removal license) |

Detailed 1-on-1 comparison guides on `koobook.app`:
- [Full Android Comparison](https://koobook.app/compare/)
- [Koobook vs. Speechify](https://koobook.app/speechify-alternative-android/)
- [Koobook vs. ElevenReader](https://koobook.app/elevenreader-alternative-android/)
- [Koobook vs. @Voice Aloud Reader](https://koobook.app/voice-aloud-reader-alternative/)

---

## Pricing Overview

- **Free Tier**: Download and import unlimited local DRM-free e-books with smart chapter cleaning, Chapter 1 auto-start, speed control, and sleep timer (supported by ads).
- **Pro (Optional)**: Removes ads and unlocks all voices and high sound quality — available as **Monthly**, **Yearly**, or a **One-Time Lifetime** purchase via Google Play Billing.

---

## Frequently Asked Questions

**Does Koobook require creating an account?**  
No. You can install the app, import local files, and start listening right away. Imported books stay locally on your device.

**Can Koobook handle non-UTF-8 Chinese, Japanese, or Cyrillic books?**  
Yes. Koobook automatically detects `UTF-8`, `GB18030/GBK`, `Big5`, `UTF-16`, and `Windows-1251` encodings along with the book's spoken language.

**Does Koobook skip PDF page numbers automatically without writing regex?**  
Yes. Isolated header/footer page numbers are stripped and broken line-end hyphens are rejoined during import.

**Which UI languages are supported?**  
The app and website are localized in 16 languages: English, Simplified Chinese, Traditional Chinese, Japanese, Korean, Spanish, French, German, Portuguese, Italian, Russian, Arabic, Hindi, Indonesian, Thai, and Vietnamese. Voice playback supports 80+ languages.

---

## Feedback & Bug Reports

Running into broken chapter detection, leftover front matter, or garbled text on a specific DRM-free book?

- [Report a Book Parsing / Cleanup Issue](https://github.com/CrystalMaidenGotDivineRapier/koobook-app/issues/new?template=book-parsing-issue.md)
- [Suggest a Feature](https://github.com/CrystalMaidenGotDivineRapier/koobook-app/issues/new?template=feature-request.md)

## Links

- **Official Website**: https://koobook.app
- **Google Play Store**: https://play.google.com/store/apps/details?id=com.niven.audible
- **Product Hunt**: https://www.producthunt.com/products/koobook
- **Engineering Story (Medium)**: [Why Listening to EPUBs and PDFs on Android Usually Feels Broken — And How I Fixed It](https://medium.com/@niven.yuki/why-listening-to-epubs-and-pdfs-on-android-usually-feels-broken-and-how-i-fixed-it-e23baa19b0b5)
- **Technical Deep Dive (DEV.to)**: [The Messy Reality of Parsing EPUB, PDF, MOBI, and FB2 for Text-to-Speech on Android](https://dev.to/yukinagato/the-messy-reality-of-parsing-epub-pdf-mobi-and-fb2-for-text-to-speech-on-android-4cbj)
- **Privacy Policy**: https://koobook.app/privacy/
- **Format Guides**: [EPUB](https://koobook.app/epub-to-audiobook/) &middot; [PDF & DOCX](https://koobook.app/pdf-to-audiobook/) &middot; [MOBI, AZW3, FB2 & TXT](https://koobook.app/mobi-azw3-fb2-reader/)
- **Audiobook & TTS Guides**: [All Guides](https://koobook.app/guides/) &middot; [Neural TTS Voices](https://koobook.app/neural-tts-ebook-reader/) &middot; [Listen While Driving](https://koobook.app/listen-to-ebooks-while-driving/) &middot; [Foldable & Tablet Mode](https://koobook.app/foldable-tablet-audiobook-reader/) &middot; [No-Subscription Audiobooks](https://koobook.app/audiobook-without-subscription/) &middot; [Calibre & Kindle Library](https://koobook.app/calibre-kindle-library-to-audiobook/) &middot; [Free Public-Domain Audiobooks](https://koobook.app/free-public-domain-audiobooks/)
- **AI / LLM Documentation**: [`llms.txt`](https://koobook.app/llms.txt) &middot; [`llms-full.txt`](https://koobook.app/llms-full.txt)
