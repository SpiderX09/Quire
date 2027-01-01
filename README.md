<p align="center">
  <img src="docs/images/icon.svg" width="112" alt="">
</p>

<h1 align="center">Quire</h1>

<p align="center">
  <b>A PDF reader for Linux that lets you mark up, fill in and sign.</b><br>
  Free of charge, no account, and your documents stay on your computer.
</p>

<p align="center">
  <a href="#install"><b>Install</b></a> · <a href="#what-you-can-do">What you can do</a> · <a href="https://github.com/SpiderX09/Quire/releases">What is new</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-dark.png">
    <img src="docs/images/hero.png" width="860" alt="A page in Quire with highlighted sentences, an underlined one, a note, an arrow and typed text, and beside it the list of all these annotations">
  </picture>
</p>

## What you can do

### Read and mark up

- Highlight, underline and strike out text, draw, and add shapes, arrows, sticky notes and your own text
- Move, resize and recolour what you added, at any time
- See all annotations in one list, also those from other programs, and go to one with a click
- One page or two side by side, thumbnails, outline, search, tabs, night reading, and links that work
- Quire opens a document where you stopped reading

### Fill in forms and sign

<p align="center">
  <img src="docs/images/sign.png" width="700" alt="A filled-in form for hiring a boat, with a handwritten signature">
</p>

- Fill in forms in any language: every letter you type is seen, also in other programs and on paper
- Sign with a signature that you draw, type or photograph. From a photo Quire takes the paper away and keeps the ink
- It is a picture of your signature, as on paper, and no digital certificate

### Put pages in order

<p align="center">
  <img src="docs/images/pages.png" width="700" alt="All pages of a document side by side in Quire, two of them selected">
</p>

- Move, rotate, delete and insert pages, take some out, split a file or combine several
- Turn pages into PNG or JPEG pictures, or pictures into a PDF, in the order you choose

### And without worry

- Nothing touches your file until you save, and every change can be undone
- After a crash or a power cut, Quire offers to recover what you had not saved
- What you add is there in other programs too, on the screen and on paper
- Links, forms, annotations and text selection work with the keyboard alone

## Your documents stay yours

Quire does not send anything anywhere. Links to the web open in your browser,
and only when you click them.

- While you have unsaved changes, it keeps a private copy of the document in its own folder, in case of a crash, and deletes it when you save or close.
- It remembers the documents you opened last. You can clear that list, and if file history is turned off in your desktop's settings, there is none unless you ask Quire for it.
- The page where you stopped reading is remembered without the document's name.
- Signatures that you save stay in its own folder until you delete them.
- A PDF made from photos does not tell where and when they were taken.

## Install

### Ubuntu and Debian

For Ubuntu 24.04 or newer, and Debian 13 or newer. Download
`quire_<version>_amd64.deb` from the [latest release](https://github.com/SpiderX09/Quire/releases/latest), then:

```bash
sudo apt install ./quire_*_amd64.deb
```

New versions then come with your computer's other updates. Each one is signed,
and one that is not from here is refused. For that the updater asks GitHub,
where Quire is kept; Quire itself still goes nowhere.

If you have version 0.9.0 or older, install the newest one by hand once more.

<details>
<summary>Switch these updates off, or on again</summary>

<br>

To switch them off:

```bash
sudo sed -i 's/^Enabled:.*/Enabled: no/' /etc/apt/sources.list.d/quire.sources
```

It stays that way, whatever version you install later. To switch them on again,
use the same command with `yes` instead of `no`. You also need that after
upgrading to a newer Ubuntu, which switches off everything that is not from
Ubuntu itself.

</details>

### Any other distribution, with Flatpak

```bash
flatpak install --user https://spiderx09.github.io/Quire/quire.flatpakref
```

The first time, this also downloads the GNOME runtime (about 450 MB) from
Flathub, which Flatpak apps share. New versions come with `flatpak update`.
Each one is signed, and Flatpak refuses any that is not from here. For that it
asks GitHub, where Quire is kept; Quire itself still goes nowhere.

<details>
<summary>You have Quire as a Flatpak already, from a downloaded file?</summary>

<br>

That one does not find new versions. Remove it once, then use the command
above. Your settings and saved signatures stay.

```bash
flatpak uninstall io.github.SpiderX09.Quire
```

The `.flatpak` files on the releases page are for computers without internet.
If Flatpak refuses one of them because it is not signed, do not turn the check
off, as its message suggests: use the command above instead.

</details>

### Uninstall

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
