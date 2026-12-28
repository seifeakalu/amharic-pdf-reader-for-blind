# ንባብ: Amharic PDF and Text Reader

Reads Amharic PDFs and text aloud. Built with PHP, HTML and JavaScript in a single `index.php`.

**Live site:** _not online yet_ <!-- replace with: [Open the reader](https://seka.alwaysdata.net/reader/) -->

By **Seife Akalu**, with Claude.

## Screenshots

| Home | Two-sided book | Reading aloud |
|---|---|---|
| ![Home screen with Amharic text](screenshots/1-home.png) | ![A two-sided PDF page with side buttons](screenshots/2-two-sided-book.png) | ![Text highlighted while being read](screenshots/3-reading.png) |

## Features

- Amharic voices: Ameha (default) and Mekdes, plus optional Google Gemini voices
- PDF and `.txt` files, with text recognition (OCR) for scanned pages
- Page-by-page reading; left and right sides of two-sided pages
- Skips cover pages and page numbers, and removes English words
- Amharic New Testament as the default book, plus your own books

## Run it

Requirements: PHP with the `openssl` and `dom` extensions, and an internet connection.

```bash
php -S localhost:8000
```

Then open http://localhost:8000. With XAMPP, copy `index.php` into `htdocs/reader/`, start Apache and open http://localhost/reader/.

If the voice does not play, open `?test=1` after the page address to see why.

## Add your own books

Create a `books/` folder next to `index.php` and put PDF or text files in it. Only add files you have permission to share.

## Hosting

The host must run PHP and allow outgoing secure connections. GitHub Pages cannot run PHP.

## Optional keys

For Gemini voices, set the `GEMINI_API_KEY` environment variable. For Azure Speech, set `AZURE_SPEECH_KEY` and `AZURE_SPEECH_REGION`. **Never commit a key to GitHub.**

## Notes

- The default Ameha and Mekdes voices use an unofficial Microsoft Edge service that could stop working.
- Text recognition makes mistakes, especially with Ethiopic numerals.
- Amharic New Testament © 1962, 2003 United Bible Societies, from [eBible.org](https://ebible.org/amh/copyright.htm). Non-commercial use only, with this notice; commercial use needs written permission from the Bible Society of Ethiopia.

