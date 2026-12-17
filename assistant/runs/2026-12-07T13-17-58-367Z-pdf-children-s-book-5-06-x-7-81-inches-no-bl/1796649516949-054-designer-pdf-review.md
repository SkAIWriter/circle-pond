# designer · pdf-review

Model: anthropic/claude-opus-5-5

## Brief

(53 picture(s) sent with this brief)

# Task: check the printed PDF against the profile

The PDF has 53 pages. The pictures sent with this brief are pages 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, in that order.

Check every point of the profile and every note from the author that these pages show. Report what a layout can fix as problems, naming the pages. Report only what you can see.

When two points of the profile pull against each other on these pages (for example, large type and the words fitting one page), or the fault is in the book itself (a picture, the words), the layout cannot settle it: put it in forAuthor, not problems. The author decides, and the next build follows.

## Earlier reviews of this build

Stay consistent with them: don't send back what an earlier review accepted unless the profile or a note requires it.

- Round 1 (The profile’s last layout): fix: The CSS uses break-before or break-after with left or right, which Chrome ignores (it adds no blank page). Remove them and set --page-side: left or right on the box instead; the printer adds the blank pages. / Chapters 2, 4, 6, 8, 10, 12 and 14 have their picture on a right (odd) page and their text starting on a left (even) page. The pictures are on pages 5, 11, 17, 23, 29, 35 and 41, and the text starts on pages 6, 12, 18, 24, 30, 36 and 42. Chrome does not insert a blank page for break-before: left/right, so every chapter after a two-page text run lands one page off. In the next layout, add an explicit unnumbered blank page (a fixed 6.71in block with break-before: page and no page number) after any text run that ends on a left page. Since every run here is two pages, that means after every run except the last. Each picture then falls on an even left page and its text on the facing odd right page. / Page 7 (second text page of chapter 2) is not centred vertically. 'Every Coming fish has a Going fish partner…' sits at the top margin, then there is a large empty gap, then the remaining paragraphs. The first-page group for this run was too tall for one page and spilled over, so the auto-margin split landed mid-page. In the next layout, give each text page its own fixed-height box (6.71in) and centre each group within it, so nothing can spill from one half into the other. Choose the split so each page's group fits, for example by text length rather than block count, and check pages 6–7 in particular.. Checked: I checked all 43 pages against the profile and notes:
- Trim and margins.
- Title page.
- Pictures on left pages, centred both ways.
- Text on the facing right page, centred vertically and flush left per the note.
- Long runs split across pages.
- Page numbers only on text pages.
- Blank pages between chapters.

Pictures are centred, type is left-aligned, and numbering is correct. However, the left/right spread is broken for every even-numbered chapter, and page 7 is not centred.
- Round 2 (Fixing what the review found): matched. Checked: I checked all 53 pages against the profile and notes. Trim: 5.06 x 7.81in, no bleed. Title page (p1) is centred. Every picture is on an even left page, centred both ways: pp2, 6, 10, 14, 18, 22, 26, 28, 32, 36, 40, 44, 48, 52. Each chapter's text starts on the facing odd right page. Text is set flush left, per the note, and centred vertically on every page; the gap on p7 noted in round 1 is gone. Long runs continue onto the next page. Unnumbered blank pages separate the chapters, with none needed before p28. Page numbers appear only on text pages. Every picture is present.

## The profile: "children's book - 5.06 x 7.81 inches no bleed"

PDF upload to kindle direct publishing for 5.06 inches by 7.81 inches with no bleed

images on left page at each chapter start centered vertically and horisontally.  Right facing page text centered vertically and right justified.  additional pages of each chapter centered sequentially.  blank pages between chapters if needed.  page numbers on text pages

## Notes from builds

- left-justify the text please
- move each picture to the start of its chapter in the draft, so the picture-left, text-right spread works.

long passages should split across two pages or more.
- can you remove the style notes and version number from the first page?

## Notes from the author for this build (they outrank the profile; the last is the newest)

- can you remove the style notes and version number from the first page?

## The book

Title: circle pond
Format: illustrated read-aloud storybook, illustration on every other page
Chapters, in order, with their text runs and pictures:
- section-01.md: square picture, text of 921 characters
- section-02.md: portrait picture, text of 1260 characters
- section-03.md: portrait picture, text of 1028 characters
- section-04.md: portrait picture, text of 920 characters
- section-05.md: portrait picture, text of 1124 characters
- section-06.md: portrait picture, text of 828 characters
- section-07.md: portrait picture, text of 500 characters
- section-08.md: portrait picture, text of 883 characters
- section-09.md: portrait picture, text of 920 characters
- section-10.md: portrait picture, text of 1376 characters
- section-11.md: portrait picture, text of 1231 characters
- section-12.md: portrait picture, text of 966 characters
- section-13.md: portrait picture, text of 830 characters
- section-14.md: square picture, text of 524 characters

## The CSS it was printed with

```css
@import url('https://fonts.googleapis.com/css2?family=Andika:ital,wght@0,400;0,700;1,400;1,700&display=swap');

/* Trim 5.06in x 7.81in, no bleed (KDP).
   Margins: top 0.45in, bottom 0.65in, inside 0.5in, outside 0.35in,
   all above KDP's minimums (inside 0.375in, outside 0.25in).
   Content area: 4.21in wide x 6.71in high (7.81 - 0.45 - 0.65).
   Boxes are 6.7in high, a hair under the content height, so rounding
   never spills onto another page.

   Page plan:
   - Page 1 is the title page (right). It shows only the title.
   - Every picture starts on a left page (--page-side: left).
   - Every text run starts on the facing right page (--page-side: right).
     The printer adds an unnumbered blank page wherever one is needed.
   - A run is one page box. If its text is too long, the printer splits
     it by whole paragraphs into further page boxes (--split), each
     centred on its own page and numbered. Those continuation pages
     follow straight on, with no side forcing. */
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
@page picture { @bottom-center { content: none; } }
@page title { @bottom-center { content: none; } }
@page blank { @bottom-center { content: none; } }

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

/* Blank pages inserted by the printer: empty, unnumbered */
.blank-page {
  page: blank;
  height: 6.7in;
  margin: 0;
  padding: 0;
}

/* Title page: page 1, title only, centred */
.title-page {
  page: title;
  height: 6.7in;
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
  margin: 0;
}
/* Author's note: no style notes or version number on the first page */
.book-format,
.book-version {
  display: none;
}

.chapter {
  margin: 0;
  padding: 0;
}

/* Pictures: one full page on a left page, centred both ways, no number */
figure.picture {
  page: picture;
  --page-side: left;
  break-after: page;
  break-inside: avoid;
  height: 6.7in;
  width: 100%;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  overflow: hidden;
}
figure.picture img {
  display: block;
  max-width: 100%;
  max-height: 6.2in;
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

/* Text runs: one page box each, starting on a right page, text centred
   vertically and set flush left (author's note). Long runs are split by
   the printer into further one-page boxes by whole paragraphs. If a page
   still overflows, the printer shrinks its type, never below 12pt. */
.run {
  page: text;
  --page-side: right;
  --split: paragraphs;
  --fit-min: 12pt;
  break-after: page;
  break-inside: avoid;
  display: flex;
  flex-direction: column;
  justify-content: center;
  height: 6.7in;
  width: 100%;
  margin: 0;
  padding: 0;
  overflow: hidden;
  font-size: 14pt;
  line-height: 1.4;
  text-align: left;
  hyphens: none;
  orphans: 2;
  widows: 2;
}
/* Continuation pages of a long run follow straight on: new page,
   no side forcing, so no blank page splits a chapter's text. */
.run[data-continued] {
  --page-side: initial;
  break-before: page;
}

/* Fixed spacing between blocks; the group is centred on its page */
.run > * {
  flex: 0 0 auto;
  margin: 0;
  break-inside: avoid;
  text-align: left;
}
.run > * + * { margin-top: 0.6em; }

/* Headings stay with the text that follows them */
.run h1, .run h2, .run h3, .run h4, .run h5, .run h6 {
  font-weight: 700;
  line-height: 1.2;
  text-align: left;
  break-after: avoid;
  break-inside: avoid;
}
.run h1 { font-size: 1.6em; margin-bottom: 0.2em; }
.run h2 { font-size: 1.35em; }
.run h3 { font-size: 1.2em; }
.run h4, .run h5, .run h6 { font-size: 1.05em; }

.run p { break-inside: avoid; }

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

/* A scene break is a small visible ornament */
.run > hr {
  border: 0;
  height: auto;
  overflow: visible;
  color: #999;
  font-size: 0.9em;
  line-height: 1;
  text-align: left;
}
.run > hr::before {
  content: '\2042';
  display: block;
}
.run em { font-style: italic; }
.run strong { font-weight: 700; }

```

## Arranged while printing

The printer did this, as the CSS asks (--split, --page-side):
- section.chapter[data-file="section-01.md"] > div.run: its text shared out over 2 pages
- section.chapter[data-file="section-02.md"] > div.run: its text shared out over 2 pages
- section.chapter[data-file="section-03.md"] > div.run: its text shared out over 2 pages
- section.chapter[data-file="section-04.md"] > div.run: its text shared out over 2 pages
- section.chapter[data-file="section-05.md"] > div.run: its text shared out over 2 pages
- section.chapter[data-file="section-06.md"] > div.run: its text shared out over 2 pages
- section.chapter[data-file="section-08.md"] > div.run: its text shared out over 2 pages
- section.chapter[data-file="section-09.md"] > div.run: its text shared out over 2 pages
- section.chapter[data-file="section-10.md"] > div.run: its text shared out over 2 pages
- section.chapter[data-file="section-11.md"] > div.run: its text shared out over 2 pages
- section.chapter[data-file="section-12.md"] > div.run: its text shared out over 2 pages
- section.chapter[data-file="section-13.md"] > div.run: its text shared out over 2 pages
- section.chapter[data-file="section-02.md"] > figure.picture.portrait: a blank page put before it, to start it on its side
- section.chapter[data-file="section-03.md"] > figure.picture.portrait: a blank page put before it, to start it on its side
- section.chapter[data-file="section-04.md"] > figure.picture.portrait: a blank page put before it, to start it on its side
- section.chapter[data-file="section-05.md"] > figure.picture.portrait: a blank page put before it, to start it on its side
- section.chapter[data-file="section-06.md"] > figure.picture.portrait: a blank page put before it, to start it on its side
- section.chapter[data-file="section-07.md"] > figure.picture.portrait: a blank page put before it, to start it on its side
- section.chapter[data-file="section-09.md"] > figure.picture.portrait: a blank page put before it, to start it on its side
- section.chapter[data-file="section-10.md"] > figure.picture.portrait: a blank page put before it, to start it on its side
- section.chapter[data-file="section-11.md"] > figure.picture.portrait: a blank page put before it, to start it on its side
- section.chapter[data-file="section-12.md"] > figure.picture.portrait: a blank page put before it, to start it on its side
- section.chapter[data-file="section-13.md"] > figure.picture.portrait: a blank page put before it, to start it on its side
- section.chapter[data-file="section-14.md"] > figure.picture.square: a blank page put before it, to start it on its side

## Reply

```json
{"matches":true,"problems":[],"forAuthor":[],"notes":"I checked all 53 pages against the profile and the notes:\n- **Trim and title page:** the trim is 5.06 x 7.81in with no bleed. Page 1 shows only the title, centred, with no style notes or version number.\n- **Pictures:** all 14 pictures are present, each centred both ways on an even left page: pp2, 6, 10, 14, 18, 22, 26, 28, 32, 36, 40, 44, 48 and 52.\n- **Text:** each chapter's text starts on the facing odd right page. It is set flush left, per the note, and centred vertically on every page.\n- **Long passages:** they continue onto the next page.\n- **Blank pages:** unnumbered blank pages separate the chapters where needed. None is needed before p28, because chapter 7's text fits on p27.\n- **Page numbers:** they appear only on text pages.\n\nThis is consistent with the round 2 review."}
```
