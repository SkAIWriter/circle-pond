# designer · pdf-review

Model: anthropic/claude-opus-5-5

## Brief

(43 picture(s) sent with this brief)

# Task: check the printed PDF against the profile

The PDF has 43 pages. The pictures sent with this brief are pages 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, in that order.

Check every point of the profile and every note from the author that these pages show. Report what a layout can fix as problems, naming the pages. Report only what you can see.

When two points of the profile pull against each other on these pages (for example, large type and the words fitting one page), or the fault is in the book itself (a picture, the words), the layout cannot settle it: put it in forAuthor, not problems. The author decides, and the next build follows.

## The profile: "children's book - 5.06 x 7.81 inches no bleed"

PDF upload to kindle direct publishing for 5.06 inches by 7.81 inches with no bleed

images on left page at each chapter start centered vertically and horisontally.  Right facing page text centered vertically and right justified.  additional pages of each chapter centered sequentially.  blank pages between chapters if needed.  page numbers on text pages

## Notes from builds

- left-justify the text please
- move each picture to the start of its chapter in the draft, so the picture-left, text-right spread works.

long passages should split across two pages or more.

## The book

Title: circle pond
Format: illustrated read-aloud storybook, illustration on every other page
Chapters, in order, with their text runs and pictures:
- section-01.md: square picture, text of 920 characters
- section-02.md: portrait picture, text of 1259 characters
- section-03.md: portrait picture, text of 1028 characters
- section-04.md: portrait picture, text of 920 characters
- section-05.md: portrait picture, text of 1124 characters
- section-06.md: portrait picture, text of 828 characters
- section-07.md: portrait picture, text of 500 characters
- section-08.md: portrait picture, text of 883 characters
- section-09.md: portrait picture, text of 920 characters
- section-10.md: portrait picture, text of 1374 characters
- section-11.md: portrait picture, text of 1231 characters
- section-12.md: portrait picture, text of 966 characters
- section-13.md: portrait picture, text of 830 characters
- section-14.md: square picture, text of 523 characters

## The CSS it was printed with

```css
@import url('https://fonts.googleapis.com/css2?family=Andika:ital,wght@0,400;0,700;1,400;1,700&display=swap');

/* Trim 5.06in x 7.81in, no bleed (KDP).
   Margins: top 0.45in, bottom 0.65in, inside 0.5in, outside 0.35in.
   These are above KDP's minimums (inside 0.375in, outside 0.25in).
   Content area: 4.21in wide x 6.71in high (7.81 - 0.45 - 0.65). */
@page {
  size: 5.06in 7.81in;
  margin: 0.45in 0.35in 0.65in 0.5in;
}
@page :right {
  margin-left: 0.5in;    /* inside (gutter) */
  margin-right: 0.35in;  /* outside */
}
@page :left {
  margin-left: 0.35in;   /* outside */
  margin-right: 0.5in;   /* inside (gutter) */
}

/* Page numbers only on text pages */
@page text {
  @bottom-center {
    content: counter(page);
    font-family: 'Andika', 'Trebuchet MS', sans-serif;
    font-size: 10pt;
    color: #444;
    vertical-align: middle;
  }
}
@page text:blank {
  @bottom-center { content: none; }
}
@page picture {
  @bottom-center { content: none; }
}
@page title {
  @bottom-center { content: none; }
}
@page :blank {
  @bottom-center { content: none; }
}

html, body {
  margin: 0;
  padding: 0;
}
body {
  font-family: 'Andika', 'Trebuchet MS', sans-serif;
  color: #1a1a1a;
  -webkit-print-color-adjust: exact;
  print-color-adjust: exact;
}
*, *::before, *::after { box-sizing: border-box; }

/* Title page: a right-hand page, everything centred */
.title-page {
  page: title;
  height: 6.71in;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  break-after: page;
}
.book-title {
  font-size: 30pt;
  font-weight: 700;
  line-height: 1.15;
  margin: 0 0 0.4in 0;
}
.book-format {
  font-size: 11pt;
  font-style: italic;
  margin: 0 0 0.15in 0;
}
.book-version {
  font-size: 10pt;
  color: #555;
  margin: 0;
}

/* Chapters flow; the runs and pictures make the pages */
.chapter {
  margin: 0;
  padding: 0;
}

/* Text runs: start on a right-hand page, numbered, flush left (author's note).
   A run is at least one full content page high (6.71in) and its text is
   centred vertically in it, so a run that fits on one page stays on one
   centred page. A longer run flows on: each page holds as many whole
   paragraphs as fit at 15pt, and a paragraph that will not fit moves whole
   to the next page (never split mid-paragraph). */
.run {
  page: text;
  break-before: right;
  break-after: page;
  display: flex;
  flex-direction: column;
  justify-content: center;
  min-height: 6.71in;
  width: 100%;
  margin: 0;
  padding: 0;
  font-size: 15pt;
  line-height: 1.4;
  text-align: left;
  hyphens: none;
  orphans: 2;
  widows: 2;
}

.run > * {
  flex: 0 0 auto;
  margin: 0 0 0.75em 0;
  break-inside: avoid;
  text-align: left;
}
.run > :last-child { margin-bottom: 0; }

.run p {
  margin-top: 0;
  break-inside: avoid;
}

/* Headings stay with the text that follows them */
.run h1, .run h2, .run h3, .run h4, .run h5, .run h6 {
  font-weight: 700;
  line-height: 1.2;
  text-align: left;
  break-after: avoid;
  break-inside: avoid;
}
.run h1 { font-size: 1.6em; margin-bottom: 0.6em; }
.run h2 { font-size: 1.35em; margin-bottom: 0.55em; }
.run h3 { font-size: 1.2em; margin-bottom: 0.5em; }
.run h4, .run h5, .run h6 { font-size: 1.05em; margin-bottom: 0.5em; }

.run > blockquote {
  padding: 0 0 0 0.8em;
  border-left: 0.12em solid #999;
  font-style: italic;
}
.run blockquote p { margin: 0 0 0.5em 0; }
.run blockquote p:last-child { margin-bottom: 0; }
.run > ul, .run > ol {
  padding: 0;
  list-style-position: inside;
}
.run li { margin: 0 0 0.2em 0; break-inside: avoid; }

/* A scene break is shown as a small ornament above the next block */
.run hr { display: none; }
.run hr + *::before {
  content: '\2042';
  display: block;
  text-align: left;
  color: #999;
  font-size: 0.9em;
  margin-bottom: 0.6em;
}
.run em { font-style: italic; }
.run strong { font-weight: 700; }

/* Pictures: always on a left-hand page, centred both ways, no page number */
figure.picture {
  page: picture;
  break-before: left;
  break-after: page;
  break-inside: avoid;
  height: 6.71in;
  width: 100%;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}
figure.picture img {
  display: block;
  max-width: 100%;
  max-height: 6.3in;
  width: auto;
  height: auto;
  object-fit: contain;
  margin: 0 auto;
}
figure.picture figcaption {
  margin-top: 0.12in;
  font-size: 9pt;
  font-style: italic;
  line-height: 1.25;
  text-align: center;
  color: #444;
  max-width: 100%;
}

```

## Reply

```json
```json
{"matches":false,"problems":["Chrome ignored break-before: left and right, so no blank pages were added. The pictures on pages 5, 11, 17, 23, 29, 33 and 39 print on right-hand (odd) pages, and their opening text pages (6, 12, 18, 24, 30, 34, 40) print on left-hand pages. This breaks the picture-left, text-right spread for chapters 2, 4, 6, 8, 10, 11 and 13. Do not rely on left/right breaks. Count the pages each chapter takes and insert an explicit blank page (a fixed 6.71in-high empty block with no page number) wherever needed. That way every chapter picture falls on an even page with its first text page on the following odd page. For example: picture 2, text 3–4, blank 5, picture 6, and so on.","Text is not centred vertically on the text pages. A run longer than one page flows from the top, and the min-height flex centring does not apply page by page. This leaves the text top-aligned with large empty space below on pages 3, 4, 6, 7, 9, 10, 12, 13, 15, 16, 18, 19, 21, 22, 24, 25, 27, 28, 30, 31, 32, 34, 35, 37, 38, 40 and 41. Only page 43 is centred. Split each run into explicit page blocks, each a fixed 6.71in high and centred with flex. Spread the paragraphs evenly across them rather than filling the first page and leaving a line or two on the last. Pages 22 and 32 hold only one or two short paragraphs. Each continuation page should also be centred vertically, as the profile asks."],"forAuthor":["Page 4 reads \"Thats fine for the small fish\", which is missing its apostrophe. Page 34 has \"Circle pond\" in lower case where the rest of the book uses \"Circle Pond\". These are in the words, not the layout."],"notes":"I checked trim and margins, picture placement and centring, spread sides, text alignment (flush left per the note, which overrides the profile's right-justify), vertical centring, page numbers (present on text pages only, which is correct), splitting of long runs, and the blank pages between chapters. Spread sides and vertical centring fail. The rest matches."}
```
```
