# designer · pdf-review

Model: anthropic/claude-opus-5-5

## Brief

(51 picture(s) sent with this brief)

# Task: check the printed PDF against the profile

The PDF has 51 pages. The pictures sent with this brief are pages 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, in that order.

Check every point of the profile and every note from the author that these pages show. Report what a layout can fix as problems, naming the pages. Report only what you can see.

When two points of the profile pull against each other on these pages (for example, large type and the words fitting one page), or the fault is in the book itself (a picture, the words), the layout cannot settle it: put it in forAuthor, not problems. The author decides, and the next build follows.

## The profile: "Children's book"

A picture book to read aloud to young children.

- Square pages, 8.5 × 8.5 inches, in reading order, so a two-page view shows each spread.
- Each picture on a page of its own, as large as the page allows, centred both ways.
- The words that go with a picture on the facing page, vertically centred, in large, friendly type with generous line spacing.
- No paragraph indent; a little space between paragraphs.
- Each chapter starts on a new page. Chapter titles small and quiet.
- A title page with the book's title. Small page numbers at the foot of text pages only.

## The book

Title: circle pond
Format: illustrated read-aloud storybook, illustration on every other page
Chapters, in order, with their text runs and pictures:
- section-01.md: text of 918 characters, square picture
- section-02.md: text of 760 characters, portrait picture, text of 496 characters
- section-03.md: text of 312 characters, portrait picture, text of 713 characters
- section-04.md: text of 120 characters, portrait picture, text of 799 characters
- section-05.md: text of 1045 characters, portrait picture, text of 78 characters
- section-06.md: text of 725 characters, portrait picture, text of 102 characters
- section-07.md: text of 384 characters, portrait picture, text of 115 characters
- section-08.md: text of 630 characters, portrait picture, text of 251 characters
- section-09.md: text of 920 characters, portrait picture
- section-10.md: text of 1176 characters, portrait picture, text of 195 characters
- section-11.md: text of 1166 characters, portrait picture, text of 64 characters
- section-12.md: text of 749 characters, portrait picture, text of 216 characters
- section-13.md: text of 528 characters, portrait picture, text of 300 characters
- section-14.md: text of 523 characters, square picture

## The CSS it was printed with

```css
@import url('https://fonts.googleapis.com/css2?family=Nunito:ital,wght@0,400;0,600;0,700;1,400&display=swap');

/* ---------- Pages: 8.5in square ---------- */
@page {
  size: 8.5in 8.5in;
  margin: 0.75in 0.75in 0.9in 0.75in; /* content box: 7in wide x 6.85in high */
  @bottom-center {
    content: counter(page);
    font-family: 'Nunito', 'Trebuchet MS', sans-serif;
    font-size: 9pt;
    color: #8a8a8a;
    vertical-align: middle;
  }
}

@page title {
  margin: 0.75in; /* content height 7in */
  @bottom-center { content: none; }
}

@page picture {
  margin: 0.4in; /* content box 7.7in x 7.7in */
  @bottom-center { content: none; }
}

@page blank {
  margin: 0.75in;
  @bottom-center { content: none; }
}

html, body {
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Nunito', 'Trebuchet MS', 'Verdana', sans-serif;
  font-size: 17pt;
  line-height: 1.55;
  color: #2b2b2b;
  -webkit-print-color-adjust: exact;
  print-color-adjust: exact;
}

/* ---------- Title page (page 1) ---------- */
.title-page {
  page: title;
  height: 7in;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  break-after: page;
}

.book-title {
  font-size: 44pt;
  font-weight: 700;
  line-height: 1.15;
  margin: 0 0 0.35in 0;
  letter-spacing: 0.01em;
}

.book-format {
  font-size: 13pt;
  font-style: italic;
  color: #666;
  margin: 0 0 0.15in 0;
}

.book-version {
  font-size: 10pt;
  color: #999;
  margin: 0;
}

/* ---------- Chapters ----------
   Spreads are kept by page parity. The title page is page 1, so every
   chapter starts on an even page as long as every chapter takes an even
   number of pages. Every run and every picture is exactly one page.
   A chapter of run + picture + run takes 3 pages, so it gets one blank
   page at its end. Words sit on the even (left) page, the picture on the
   odd (right) page beside it. */
.chapter {
  break-before: page;
}

.chapter:has(> figure.picture + .run:last-child)::after {
  content: "";
  display: block;
  page: blank;
  height: 1px;
  break-before: page;
}

/* ---------- Text pages: one page each ----------
   Every run, in every chapter, is a fixed 6.85in box with --fit-min, so the
   printer shrinks its type (never below 12pt) until it fits.
   Vertical centring uses auto margins on the first and last child instead
   of justify-content: when text is too tall, the auto margins collapse to
   zero, so the text starts at the top and any excess runs off the bottom,
   where the box's scroll height counts all of it. Children never shrink,
   so the measured height is the real height of the words. */
section.chapter > div.run,
.run {
  box-sizing: border-box;
  height: 6.85in;
  max-height: 6.85in;
  font-size: 17pt;
  line-height: 1.55;
  --fit-min: 12pt;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  padding: 0;
  break-before: page;
  break-after: page;
  break-inside: avoid;
}

.run > * {
  flex: 0 0 auto;
  min-height: auto;
}

.run > :first-child {
  margin-top: auto;
}

.run > :last-child {
  margin-bottom: auto;
}

.run p {
  margin-top: 0;
  margin-bottom: 0.5em;
  text-indent: 0;
  widows: 1;
  orphans: 1;
}

.run > p:first-child { margin-top: auto; }
.run > p:last-child { margin-bottom: auto; }

/* Chapter titles: small and quiet */
.run h1, .run h2, .run h3, .run h4, .run h5, .run h6 {
  font-size: 0.62em;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.14em;
  color: #9a9a9a;
  line-height: 1.3;
  margin-top: 0;
  margin-bottom: 1.4em;
  break-after: avoid;
}

.run > h1:first-child, .run > h2:first-child, .run > h3:first-child,
.run > h4:first-child, .run > h5:first-child, .run > h6:first-child {
  margin-top: auto;
}

.run blockquote {
  margin: 0 0 0.5em 0;
  padding-left: 0.8em;
  border-left: 3px solid #d8d8d8;
  font-style: italic;
}

.run ul, .run ol {
  margin: 0 0 0.5em 0;
  padding-left: 1.3em;
}

.run > blockquote:first-child, .run > ul:first-child, .run > ol:first-child { margin-top: auto; }
.run > blockquote:last-child, .run > ul:last-child, .run > ol:last-child { margin-bottom: auto; }

.run hr {
  border: none;
  text-align: center;
  margin: 0.4em 0 0.9em 0;
  height: auto;
}
.run hr::after {
  content: '\2022  \2022  \2022';
  color: #b0b0b0;
  font-size: 0.7em;
  letter-spacing: 0.3em;
}

.run em { font-style: italic; }
.run strong { font-weight: 700; }

/* ---------- Picture pages: one page each ---------- */
figure.picture {
  page: picture;
  box-sizing: border-box;
  margin: 0;
  height: 7.7in;
  width: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  break-before: page;
  break-after: page;
  break-inside: avoid;
}

figure.picture img {
  display: block;
  max-width: 7.7in;
  max-height: 7.3in;
  width: auto;
  height: auto;
  object-fit: contain;
}

figure.picture.square img,
figure.picture.landscape img {
  width: 7.3in;
  max-width: 7.7in;
}

figure.picture.portrait img {
  height: 7.3in;
}

figure.picture figcaption {
  font-size: 9pt;
  font-style: italic;
  color: #8a8a8a;
  text-align: center;
  line-height: 1.3;
  margin-top: 0.12in;
  max-width: 7.7in;
}

```

## Fitted while printing

The printer made this type smaller so the text fits, as the CSS allows (--fit-min):
- section.chapter[data-file="section-01.md"] > div.run: type made smaller from 17 pt to 16.5 pt so its text fits
- section.chapter[data-file="section-05.md"] > div.run (1st): type made smaller from 17 pt to 15.5 pt so its text fits
- section.chapter[data-file="section-09.md"] > div.run: type made smaller from 17 pt to 13 pt so its text fits
- section.chapter[data-file="section-10.md"] > div.run (1st): type made smaller from 17 pt to 14 pt so its text fits
- section.chapter[data-file="section-11.md"] > div.run (1st): type made smaller from 17 pt to 13.5 pt so its text fits

## Reply

```json
```json
{"matches":true,"problems":[],"forAuthor":["Large type and one text page per spread pull against each other on four pages. To keep each run on a single page facing its picture, the printer shrank the type: page 32 to 13 pt, page 38 to 13.5 pt, page 34 to 14 pt and page 16 to 15.5 pt. Every other text page is about 17 pt. Page 32 in particular now reads small for a read-aloud book and fills the page from top to bottom with no room for vertical centring. To keep 17 pt everywhere, the words on those pages would need trimming, or those runs would need to be split across two text pages, which adds pages and spreads. Which do you prefer?","The words have small slips that the layout prints as written. Page 6 has 'raccons'. Page 28 has 'fih'. Pages 2, 4, 10, 34, 36 and 46 have 'Thats' and 'its' where 'That's' and 'it's' are meant. Pages 4 and 6 mix curly and straight quotation marks. Do you want these corrected in the draft?"],"notes":"I checked all 51 pages against the profile. Pages are square, with the title on page 1. Every picture has its own page, is large and centred, with no page number. Each first run of words sits on the even page facing its picture. Text pages have no indent, space between paragraphs and small page numbers at the foot. Every chapter starts on a new even page, and blank pages carry no number. No text is cut off. The book has no chapter titles to check."}
```
```
