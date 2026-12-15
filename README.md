<p align="center">
  <img src="docs/images/icon.svg" width="112" alt="">
</p>

<h1 align="center">Quire</h1>

<p align="center">
  Read, mark up, fill in, sign and edit PDF files on Linux.<br>
  The tools of a paid PDF app, free of charge.
</p>

<p align="center">
  <a href="https://github.com/SpiderX09/Quire/releases/latest"><b>Download</b></a>
</p>

<p align="center">
  <img src="docs/images/reading.png" width="820" alt="Quire showing a document with page thumbnails">
</p>

## What it does

- **Read:** thumbnails, outline, search, zoom, tabs, and it remembers where you were
- **Mark up:** highlight, underline, strike out, draw, sticky notes and text boxes
- **Forms and signatures:** fill in forms, and sign with a drawn, typed or picture signature
- **Pages:** rotate, delete, move, insert, add blank pages, extract, split and combine files
- **Reduce file size** of documents full of photos
- **Edit:** change text, move, resize or delete pictures and drawings, add pictures
- **Text recognition (OCR):** turn scanned pages into text you can search, select and copy
- **Convert:** pages to PNG or JPEG, text to a .txt file, pictures to a new PDF
- Every change can be undone, and nothing touches your file until you save

Your documents stay on your computer: Quire does not send anything anywhere.

<p align="center">
  <img src="docs/images/pages.png" width="820" alt="Arranging pages in Quire">
</p>

## Install

### Ubuntu and Debian (.deb)

Works on Ubuntu 24.04 or newer, and Debian 13 or newer. Download
`quire_<version>_amd64.deb` from the [latest release](https://github.com/SpiderX09/Quire/releases/latest), then:

```bash
sudo apt install ./quire_*_amd64.deb
```

Text recognition uses Tesseract, which this installs too. It reads English out
of the box; add other languages with their packages, for example
`sudo apt install tesseract-ocr-deu` for German.

### Any Linux distribution (Flatpak)

Download `quire-<version>.flatpak` from the [latest release](https://github.com/SpiderX09/Quire/releases/latest), then:

```bash
flatpak install --user ./quire-*.flatpak
```

The first time, this also downloads the GNOME runtime (about 450 MB) from
Flathub, which Flatpak apps share.

The Flatpak has text recognition built in, for English, German, French,
Spanish, Italian, Portuguese, Dutch, Polish, Russian, Ukrainian, Turkish,
Chinese, Japanese, Korean, Arabic, Hindi, Vietnamese and Indonesian.

Updates: install the newer file from the releases page the same way.

## Uninstall

```bash
sudo apt remove quire
```

or, for the Flatpak:

```bash
flatpak uninstall io.github.SpiderX09.Quire
```

## Problems and ideas

Please [open an issue](https://github.com/SpiderX09/Quire/issues). For a
problem with a particular document, say what you did and what happened; only
attach the document if it holds nothing private.

## License

Quire is **freeware**: free to use for any purpose, on any number of
computers, but it is not open source. You may share the unmodified packages
from this page. See [LICENSE](LICENSE) for the full terms.

Quire is built on [PDFium](https://pdfium.googlesource.com/pdfium/),
[Tesseract](https://github.com/tesseract-ocr/tesseract), GTK and libadwaita.
Their licenses, and those of every other library inside Quire, come with it
in `THIRD-PARTY-NOTICES.txt`.
