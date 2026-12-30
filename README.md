<div align="center">

# Quire — cross-platform EPUB reader

**Windows · macOS · iPhone · Android**

I built Quire around one reading interface, packaged with Electron for desktop and Capacitor for mobile. Turn pages from the corner, look up a word offline or highlight a passage and add a note.

<img src="docs/screenshots/library.png" alt="Quire library on the desktop, with reading goals, the book you are reading and what comes next in its series" width="900">

</div>

## What it does

**Reading that feels like paper.** Pages curl from the corner like a real book, with the print showing faintly through the back. You can also choose a plain slide, or no animation at all.

<img src="docs/screenshots/curl.png" alt="A page curling over on the desktop, two pages side by side" width="900">

**Five page themes.** Paper, Linen, Slate, Ember and Night, each with its own type and colours. The app itself follows your system's light or dark mode, in orange and white or orange and black.

<p>
<img src="docs/screenshots/reader.png" alt="Moby-Dick on the Paper theme, two pages" width="440">
<img src="docs/screenshots/night.png" alt="Moby-Dick on the Night theme" width="440">
</p>

**A dictionary that works offline.** Hold or double-click a word for its meaning, pronunciation and similar words. The same menu adds a note, copies, searches the book, or highlights in one of five colours. It covers nearly 150,000 English words from Princeton WordNet and the CMU Pronouncing Dictionary, with nothing sent anywhere.

<img src="docs/screenshots/define.png" alt="The dictionary card for the word sanity, with highlight colours" width="900">

**A dictionary of its own.** The book icon on the home screen opens the same offline dictionary without a book open: look up any word, hear it, and tap a recent word to see it again.

**Backup and restore.** Settings has a Backup block: one file with your books, your place in each, highlights, notes, goals, stats and settings. Restore it on the same device or another one. Restoring adds what is missing and never deletes.

**Shelves and filters.** Quire reads each book's series and genres from the file. Books of one series stand together on their own shelf, in order, and the home screen says which book comes next. Make your own shelves too ("To read", "Favourites"); a book can stand on several. Filter by reading status, author, genre, series or shelf, and search by title, author or series. A button in Settings finds covers for every book that has none.

<img src="docs/screenshots/shelves.png" alt="Your own shelf and a series shelf, with status chips and filters" width="900">

**More than EPUB.** Quire opens EPUB, Kindle (MOBI and AZW3 without copy protection), FictionBook (FB2, FBZ) and comics and manga (CBZ and CBR; a CBR's pages are unpacked on your device with the official unRAR code). A comic's ComicInfo.xml fills in its title, series, writer and genres, and manga tagged right to left reads right to left, with the spreads the right way round. Any picture book can be switched to right to left from its menu. Comics and manga get their own Comics tab in the library, next to Books; any book can be moved between the two from its menu. A PDF is rebuilt as a reflowable EPUB on your device: paragraphs rejoined, running headers and page numbers removed, chapters from the PDF's outline or its headings, pictures kept in place, the first page as the cover. A scanned PDF becomes a book of page pictures, readable but not resizable or searchable. Tables and complex layouts are not rebuilt. A long conversion can be cancelled.

**Twelve reading typefaces.** Literata, Source Serif, EB Garamond, Lora, Crimson Pro, Bitter, Geist, Inter, Atkinson Hyperlegible, OpenDyslexic, Courier Prime, or the book's own.

**A book that opens.** Tap a cover and it grows toward you while the page comes up behind it; close the book and it settles back on the shelf. The home screen takes a soft tint from the cover you are reading.

**A page for every book.** Hold a cover, or choose Book page in its menu: progress, time left, and every highlight and note in one place. Tap a highlight to open the book there.

**Quote cards.** Any selection or highlight becomes a picture to keep or share, in three styles, with the dot-matrix mark. It is drawn on your device.

**Reading stats.** Your streak, minutes read today, and the last four weeks as columns of dots. Counted on your device while a book is open.

<p>
<img src="docs/screenshots/book-page.png" alt="The book page: progress, time left, series, genres and highlights" width="440">
<img src="docs/screenshots/stats.png" alt="Reading stats: streak, today, books finished, and four weeks of dots" width="440">
</p>

**Notes and words.** Tap a footnote number and the note opens in a small card; you stay on your page. Every word you look up inside a book is kept, with the sentence you met it in, under Your words in the dictionary, with a simple flashcard review.

**Small touches.** Drop caps at chapter starts, a light haptic tick on page turns (phones), an Evening appearance that is light by day and dark from 7 pm to 7 am, and three short tips the first time you open the app. Every screen is checked against the WCAG 2.1 AA accessibility rules.

**Book details you can fix.** The menu on any book opens its details: change the title, the author or the cover, with your own image or with a match from [Open Library](https://openlibrary.org). This is the one place Quire uses the internet, and only when you press Search; it sends the title and author you typed, nothing else. The EPUB file is never changed, so you can always reset to the original.

**Straight back into your book.** Quire reopens the book you were reading on the page you left, with a short welcome. Settings, Advanced, When Quire opens, can send it to the library instead.

**A chapter bar that knows the book.** The bar at the bottom follows the table of contents, with one segment per chapter and wider gaps between parts. Hover or drag to see the page, chapter and part before you jump.

<img src="docs/screenshots/scrubber.png" alt="The chapter bar showing Page 519 of 942 and the chapter name" width="900">

**Reading goals.** Set how many books you want to finish each month and each year. The library shows how far you are, and how many books you are reading now.

**Make it yours.** Settings, Advanced, has six app styles: Quire (clean, with dot-matrix numbers), Paperback (cream paper, serif titles, small caps), Studio (warm grey and graphite, squared controls), Blueprint (drafting paper, slab titles, typed labels), Typewriter (the app and your books in Courier Prime) and Dot matrix. Each comes with its own accent, pattern and corners, and you can change any of them. There are also five accent colours, four background patterns, three interface sizes, and your own page theme from two colours you pick.

<img src="docs/screenshots/style-paperback.png" alt="Paperback style: cream paper and serif titles" width="290">
<img src="docs/screenshots/style-studio.png" alt="Studio style: warm grey, graphite and an orange mark" width="290">
<img src="docs/screenshots/style-blueprint.png" alt="Blueprint style at night: navy drafting paper with a fine grid" width="290">

**Room to read.** Focus mode leaves only the text: no running heads, no page info, no pointer. On a computer, full window hides the title bar too; press Esc, or move to the top edge and click the X, to come back.

### On your phone

<p>
<img src="docs/screenshots/phone-library-dark.png" alt="Library on a phone in dark mode" width="200">
<img src="docs/screenshots/phone-shelves.png" alt="Shelves and filters on a phone" width="200">
<img src="docs/screenshots/phone-reader.png" alt="Reading on a phone" width="200">
<img src="docs/screenshots/phone-curl.png" alt="A page curling on a phone" width="200">
<img src="docs/screenshots/phone-ember.png" alt="The Ember theme on a phone" width="200">
<img src="docs/screenshots/phone-appearance.png" alt="Appearance settings: page turn, focus mode, layout" width="200">
</p>

Open a book straight from Files, Downloads or the share sheet, and it lands in your library.

## Everything else

- Fonts: the book's own, or Literata, Source Serif 4, Geist, Atkinson Hyperlegible Next and Typewriter, with size, line spacing and margins
- One or two pages side by side, or continuous scrolling
- Bookmarks with a ribbon, notes, highlights, and export of all your highlights
- Search inside a book, and a side panel with the contents, your bookmarks and your highlights
- Respects your system's reduced-motion setting, with keyboard control throughout

## Install

Builds for all four platforms come from GitHub Actions in this repository: **Actions, Build apps, Run workflow**, then download from **Artifacts**. Step-by-step instructions for each platform, including sideloading on iPhone with a free Apple ID, are in [INSTALL.md](INSTALL.md).

## Build it yourself

```
npm install
npm run desktop      # run the desktop app
npx cap sync         # copy www/ into the iOS and Android projects after editing
```

The workflow in `.github/workflows/build.yml` builds a Windows installer, a Mac disk image (Apple silicon and Intel), an Android APK and an unsigned iPhone app.

## How it is made

| Part | What it uses |
| --- | --- |
| Reader | One web codebase in `www/`, with the [foliate-js](https://github.com/johnfactotum/foliate-js) EPUB engine |
| Windows and Mac | Electron, with a locked-down `app://` scheme and context isolation |
| iPhone and Android | Capacitor 8 |
| Page curl | WebGL, drawn from a picture of the page. On phones the picture comes from a small native plugin (PixelCopy on Android, WKWebView snapshots on iPhone) |
| Storage | IndexedDB on each device |

## Privacy

Quire has no backend. Books, highlights, notes, progress and goals live only on the device you read on, and the dictionary is built in. Nothing is uploaded, and there are no API keys in this project. The one exception is optional: if you press Search in a book's details, the title and author you typed are sent to Open Library to find matching details and a cover. The flip side is that devices do not sync with each other.

## Status

- The apps build on all four platforms. Real-device testing has only just started.
- Pages are counted from the layout on screen, so the count changes with the font size, the same as in most e-readers.
- English dictionary only, without word origins.
- No DRM: books bought from Kindle or Kobo will not open.

## Credits

- [foliate-js](https://github.com/johnfactotum/foliate-js) by John Factotum, MIT licence (`www/vendor/foliate-js/LICENSE`)
- Princeton WordNet 3.0 and the CMU Pronouncing Dictionary (`www/dict/LICENSE-*.txt`)
- Literata, Source Serif 4, EB Garamond, Lora, Crimson Pro, Bitter, Inter, Atkinson Hyperlegible Next, OpenDyslexic, Geist, Doto and Courier Prime under the SIL Open Font License (`www/fonts/OFL-*.txt`)
- [pdf.js](https://github.com/mozilla/pdf.js) by Mozilla, Apache 2.0 licence (`www/vendor/pdfjs/LICENSE`), for reading PDFs
- [node-unrar-js](https://github.com/YuJianrong/node-unrar.js) (MIT) with the RARLAB unRAR source, freeware (`www/vendor/unrar/`), for opening CBR comics
- Screenshots use public-domain and openly licensed sample books.

## License

[MIT](LICENSE) for my own code. The fonts, the dictionary and the libraries listed under Credits keep their own licenses.

---

[Aayush Motwani](https://github.com/aayushmotwani-dev) · [Engineering portfolio](https://aayushmotwani.vercel.app/)
