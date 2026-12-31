# Label VTs

**English** | [Русский](README.ru.md)

Label VTs is a desktop program for designing and printing labels and barcodes. You lay out a label once,
fill it from a table or a file, and print it on sheets of labels or on a label printer. It runs on Windows,
in English, Russian and Ukrainian.

This page is the place to download the program and to report problems.

## Features

- **Label editor:** formatted text with counters, random numbers for coupons and lotteries, dates and masks for phone and article numbers, images, single to triple lines and grids on a canvas
  with rulers, zoom, snapping, rotation and undo. While you resize a barcode, you see its real size in millimetres. A pipette takes colours from anywhere on the screen.
- **Barcodes:** 28 types, including QR Code, Micro QR, Data Matrix, EAN-13, Code 128 and GS1-128, with check digits and
  bearer bars of your choice.
- **QR code wizard:** forms for a link, a contact card, a Wi-Fi network, an e-mail, an SMS, a phone call, a payment in
  Ukraine (QR code of the National Bank) and Russian payment details.
- **Sheets and rolls:** a library of label sheets (Generic, Avery, HERMA, APLI, Buromax, Axent, Optima, Swift, UKRMARK), your own
  sheet sizes, which you can pass on as a file, and rolls for label printers. New sheets can be loaded from the internet without a new version.
- **Templates:** more than 100 ready-made labels and stickers, among them parcel and goods labels in Ukrainian for sellers in
  Ukraine, and your own templates.
- **Your data:** CSV, Excel (.xlsx, .xlsm, .xlsb and the old .xls; new formats also with a password), XML, JSON, Google Sheets by link, dBase (.dbf), SQLite, the
  clipboard, or a table kept in the project file, with fields that number the records by themselves and fields with a
  drop-down list. Databases: SQL Server, MySQL/MariaDB, PostgreSQL, Oracle, Microsoft Access and others through ODBC. Drag fields onto the label, filter and sort the records or
  select them with an SQL query, and set how many labels each record gets
  and which text is printed for an empty value.
- **Pictures:** built-in clipart, more than 2,000 icons that work offline, icon search on the internet, and a
  library for your own pictures. A label can also take its picture from a web address in your data; nothing is loaded
  from a server before you agree to it.
- **Printing:** uses the printer driver's own settings (stock, darkness, speed, cutter) and can start from the
  first free label on a used sheet. Before printing, the program says if Windows reports the printer as offline, paused or
  out of paper.
- **Password:** a project file can be encrypted with a password (AES-256).
- **Export** to PDF, PNG, JPG, TIFF and BMP. For printing companies, a PDF can hold every page as one picture.
- **Command line:** printing and export without opening the window, also unattended from a script or the Task Scheduler
  (`--quiet`).

## AI agents over MCP

Label VTs has no AI of its own. An external AI agent that supports MCP (Claude Desktop, Claude Code, Cursor and
others) can connect to the running program and work in the open window. You see every change and can undo it with
Ctrl+Z. For example: "Make price tags from prices.xlsx, 58 × 40 mm, with the name, the price and an EAN-13 barcode."
The agent can also type a table into the project itself, print a part of the labels, make QR codes for Wi-Fi, contacts and
payments, and see what you have selected ("make this bigger").

- **To turn it on:** open *File ▸ MCP connection...* and paste the text from that window into the settings of your
  agent. The connection is off at first.
- **Files:** the agent sees the open document. It opens and saves files only in the folders you allow, at first
  `Label VTs` in your documents.
- **Your own library:** the agent uses your templates and pictures, and changes them and your sheet sizes, only if you allow
  it; this is off at first. What it deletes or replaces there goes to the Recycle Bin.
- **Printing** is a separate permission, also off at first.
- **Privacy:** what the agent reads goes to the AI service you use.

## Download

**[Download the latest version](https://github.com/tsvadim/label_vts/releases/latest)**

On the release page, open *Assets* and take one of the two files. `<version>` stands for the version number,
for example `1.2.3`.

| | File | How to use it |
|---|---|---|
| Installer | `LabelVTs-<version>-win64-setup.exe` | Run it. You can install for yourself only, without administrator rights, or for all users. |
| Portable version | `LabelVTs-<version>-win64.zip` | Unpack it to any folder and run `LabelVTs.exe`. |

If you are not sure which file to take, take the installer.

There are no Linux packages any more. The last version for Linux is
[0.9.0](https://github.com/tsvadim/label_vts/releases/tag/v0.9.0); it is not updated.

## System requirements

Windows 10 or 11, 64-bit. Everything the program needs is included, except the drivers of databases: for SQL Server,
MySQL/MariaDB, PostgreSQL, Oracle and Access, install the free 64-bit ODBC driver from the maker of the database.

The program works without an internet connection; searching for icons online and pictures from web addresses need one.

## Report a problem

Open an issue on the [Issues](https://github.com/tsvadim/label_vts/issues) page. Please include:

- the versions of Label VTs and Windows;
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
| [QXlsx](https://github.com/QtExcel/QXlsx) | reading Excel files (.xlsx) | MIT |
| [libxls](https://github.com/libxls/libxls) | reading old Excel files (.xls) | BSD-2-Clause |
| [GS1 Barcode Syntax Dictionary](https://github.com/gs1/gs1-syntax-dictionary) | rules for GS1 barcodes | Apache-2.0 |
| [Lucide](https://lucide.dev) | icons | ISC; some icons come from Feather, MIT |

Icons found online come from [Iconify](https://iconify.design). Each icon set has its own licence, which the
program shows next to the icon.
