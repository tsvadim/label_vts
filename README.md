# Label VTs

**English** | [Русский](README.ru.md)

Label VTs is a desktop program for designing and printing labels and barcodes. You lay out a label once,
fill it from a table or a file, and print it on sheets of labels or on a label printer. It runs on Windows
and Linux, in English and Russian.

This page is the place to download the program and to report problems.

## Features

- **Label editor:** formatted text with counters and dates, images, lines and grids on a canvas with rulers,
  zoom, snapping, rotation and undo.
- **Barcodes:** 27 types, including QR Code, Data Matrix, EAN-13, Code 128 and GS1-128.
- **Sheets and rolls:** a library of label sheets (Generic, Avery, HERMA, APLI), your own sheet sizes, and rolls
  for label printers.
- **Your data:** CSV, Excel (.xlsx), SQLite, the clipboard, or a table kept in the project file. Drag fields
  onto the label, filter and sort the records, and set how many labels each record gets.
- **Pictures:** built-in clipart, more than 2,000 icons that work offline, icon search on the internet, and a
  library for your own pictures.
- **Printing:** uses the printer driver's own settings (stock, darkness, speed, cutter) and can start from the
  first free label on a used sheet.
- **Export** to PDF, PNG, JPG, TIFF and BMP.
- **Command line:** `--print` and `--export-pdf` for printing and PDF export without opening the window.

## AI agents over MCP

Label VTs has no AI of its own. An external AI agent that supports MCP (Claude Desktop, Claude Code, Cursor and
others) can connect to the running program and work in the open window. You see every change and can undo it with
Ctrl+Z. For example: "Make price tags from prices.xlsx, 58 × 40 mm, with the name, the price and an EAN-13 barcode."

- **To turn it on:** open *File ▸ MCP connection...* and paste the text from that window into the settings of your
  agent. The connection is off at first.
- **Files:** the agent sees the open document. It opens and saves files only in the folders you allow, at first
  `Label VTs` in your documents.
- **Printing** is a separate permission, also off at first.
- **Privacy:** what the agent reads goes to the AI service you use.

## Download

**[Download the latest version](https://github.com/tsvadim/label_vts/releases/latest)**

On the release page, open *Assets* and take the file for your system. `<version>` stands for the version number,
for example `1.2.3`.

| System | File | How to use it |
|---|---|---|
| Windows, installer | `LabelVTs-<version>-win64-setup.exe` | Run it. You can install for yourself only, without administrator rights, or for all users. |
| Windows, portable | `LabelVTs-<version>-win64.zip` | Unpack it to any folder and run `LabelVTs.exe`. |
| Debian/Ubuntu | `labelvts_<version>-1_amd64.deb` | `sudo apt install ./labelvts_<version>-1_amd64.deb` |
| Other Linux | `LabelVTs-<version>-linux-x86_64.tar.gz` | Unpack it and run `bin/LabelVTs`. The libraries it needs must be installed, see below. |

If you are not sure which Windows file to take, take the installer.

## System requirements

- **Windows:** Windows 10 or 11, 64-bit. Everything the program needs is included.
- **Linux, .deb package:** 64-bit (amd64). The package is built for Ubuntu 26.04, and `apt` installs the libraries
  it needs. It may not install on releases that have a different version of Qt.
- **Linux, .tar.gz archive:** 64-bit (x86_64). It is built on Ubuntu 26.04 and may not start on older systems. Qt
  and zint are not included: install Qt 6.10 (with its SVG, SQLite and image format plugins) and zint 2.15 from
  your distribution.

The program works without an internet connection; searching for icons online needs one.

## Report a problem

Open an issue on the [Issues](https://github.com/tsvadim/label_vts/issues) page. Please include:

- the Label VTs version and your operating system;
- what you did, what you expected and what happened instead;
- the printer model, if the problem is with printing.

If it helps to show the problem, attach a sample `.lvt` project file.

Issues are public. A project file also holds a copy of the data linked to it, so remove private data before you
attach one.

## Third-party components

| Component | Used for | Licence |
|---|---|---|
| [Qt 6](https://www.qt.io) | user interface, printing | LGPLv3 |
| [zint](https://github.com/zint/zint) | barcodes | BSD-3-Clause |
| [QXlsx](https://github.com/QtExcel/QXlsx) | reading Excel files | MIT |
| [Lucide](https://lucide.dev) | icons | ISC; some icons come from Feather, MIT |

Icons found online come from [Iconify](https://iconify.design). Each icon set has its own licence, which the
program shows next to the icon.
