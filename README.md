<p align="center">
  <img src="docs/images/icon.svg" width="112" alt="">
</p>

<h1 align="center">Quire</h1>

<p align="center">
  Read, mark up, fill in and sign PDF files on Linux.<br>
  Fast, simple and free of charge.
</p>

<p align="center">
  <a href="https://github.com/SpiderX09/Quire/releases/latest"><b>Download</b></a>
</p>

<p align="center">
  <img src="docs/images/reading.png" width="820" alt="Quire showing a document with page thumbnails">
</p>

## What it does

- **Read:** one page or two side by side, thumbnails, outline, clickable links with a way back, search, zoom towards the pointer, tabs, recent files, and it remembers where you were
- **Mark up:** highlight, underline, strike out, draw, shapes with solid or see-through fills, arrows you can bend, sticky notes, and text in the size and colour you choose
- **Find:** a list of all annotations, also those from other programs; a click goes there
- **Adjust:** move what you placed, resize text, drawings, shapes and signatures, and change the colour of highlights, text, drawings and shapes and the width of lines at any time
- **Forms and signatures:** fill in forms in any language, and sign with a signature that you draw, type or photograph; Quire takes the paper out of the photo
- **Pages:** rotate, delete, move, insert, add blank pages, extract, split and combine files
- **Convert:** pages to PNG or JPEG, pictures to a new PDF, in the order you choose
- **Without a mouse:** links, forms, annotations and text selection work with the keyboard alone
- Every change can be undone and redone, and nothing touches your file until you save
- What you add is there in other programs too, on the screen and on paper
- After a crash or power cut, Quire offers to recover what you had not saved

Your documents stay on your computer: Quire does not send anything anywhere.
While you have unsaved changes, it keeps a private copy of the document in its
own folder, in case of a crash, and deletes it when you save or close.
It remembers the documents you opened last; you can clear that list, and if
file history is turned off in your desktop's settings, there is none unless you
ask Quire for it. The page where you stopped reading is remembered without the
document's name.
A PDF made from photos does not tell where and when they were taken.
Links to the web open in your browser, and only when you click them.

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

### Any Linux distribution (Flatpak)

Download `quire-<version>.flatpak` from the [latest release](https://github.com/SpiderX09/Quire/releases/latest), then:

```bash
flatpak install --user ./quire-*.flatpak
```

The first time, this also downloads the GNOME runtime (about 450 MB) from
Flathub, which Flatpak apps share.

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

Found a security problem? Please
[report it privately](https://github.com/SpiderX09/Quire/security/advisories/new),
so that it can be fixed before others read about it.

## License

Quire is **freeware**: free to use for any purpose, on any number of
computers, but it is not open source. You may share the unmodified packages
from this page. See [LICENSE](LICENSE) for the full terms.

Quire is built on [PDFium](https://pdfium.googlesource.com/pdfium/), GTK
and libadwaita.
Their licenses, and those of every other library inside Quire, come with it
in `THIRD-PARTY-NOTICES.txt`.
