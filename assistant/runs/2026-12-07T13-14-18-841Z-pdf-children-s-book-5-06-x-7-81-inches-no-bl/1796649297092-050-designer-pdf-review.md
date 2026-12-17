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

   Page plan:
   - Page 1 is the title page (right).
   - Every picture starts on a left (even) page: break-before: left.
     Chrome inserts an unnumbered blank page only when one is needed.
   - Every text run starts on a right (odd) page: break-before: right.
   - A run with one block of text (or a heading plus one block) is one
     page. Any longer run is two pages. Its blocks are shared evenly
     between the pages by count. The first ceil(n/2) blocks go on the
     first page, the rest on the second. Each page's group is centred
     vertically, with fixed 0.6em spacing between paragraphs. */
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
@page :blank { @bottom-center { content: none; } }
@page text:blank { @bottom-center { content: none; } }
@page picture:blank { @bottom-center { content: none; } }
@page picture { @bottom-center { content: none; } }
@page title { @bottom-center { content: none; } }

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

/* Title page: page 1, everything centred */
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

.chapter {
  margin: 0;
  padding: 0;
}

/* Pictures: one full page on a left page, centred both ways, no number */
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

/* Text runs. The default run is two content pages high, a hair under
   2 x 6.71in so rounding never spills onto a third page. Flush left
   (author's note). The printer shrinks the type if the run would
   overflow, never below 12pt. */
.run {
  page: text;
  break-before: right;
  break-after: page;
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  height: 13.4in;
  width: 100%;
  margin: 0;
  padding: 0;
  font-size: 14pt;
  --fit-min: 12pt;
  line-height: 1.4;
  text-align: left;
  hyphens: none;
  orphans: 2;
  widows: 2;
}

/* One-page runs: a single block, or a heading plus a single block */
.run:not(:has(> :nth-child(2))),
.run:has(> :is(h1, h2, h3, h4, h5, h6):first-child):not(:has(> :nth-child(3))) {
  height: 6.71in;
}

/* Fixed spacing between blocks. The only flexible space is at the top
   and bottom of each page's group, which centres it on its page. */
.run > * {
  flex: 0 0 auto;
  margin: 0;
  break-inside: avoid;
  text-align: left;
}
.run > * + * { margin-top: 0.6em; }
.run > :first-child { margin-top: auto; }
.run > :last-child { margin-bottom: auto; }

/* Split point, runs without a leading heading (n blocks): the first
   block of the second page is block ceil(n/2)+1. */
.run:not(:has(> :is(h1, h2, h3, h4, h5, h6):first-child)) > :is(
  :nth-child(2):nth-last-child(1), :nth-child(3):nth-last-child(1),
  :nth-child(3):nth-last-child(2), :nth-child(4):nth-last-child(2),
  :nth-child(4):nth-last-child(3), :nth-child(5):nth-last-child(3),
  :nth-child(5):nth-last-child(4), :nth-child(6):nth-last-child(4),
  :nth-child(6):nth-last-child(5), :nth-child(7):nth-last-child(5),
  :nth-child(7):nth-last-child(6), :nth-child(8):nth-last-child(6),
  :nth-child(8):nth-last-child(7), :nth-child(9):nth-last-child(7),
  :nth-child(9):nth-last-child(8), :nth-child(10):nth-last-child(8),
  :nth-child(10):nth-last-child(9), :nth-child(11):nth-last-child(9),
  :nth-child(11):nth-last-child(10), :nth-child(12):nth-last-child(10),
  :nth-child(12):nth-last-child(11), :nth-child(13):nth-last-child(11),
  :nth-child(13):nth-last-child(12), :nth-child(14):nth-last-child(12)
) { margin-top: auto; }
.run:not(:has(> :is(h1, h2, h3, h4, h5, h6):first-child)) > :has(+ :is(
  :nth-child(2):nth-last-child(1), :nth-child(3):nth-last-child(1),
  :nth-child(3):nth-last-child(2), :nth-child(4):nth-last-child(2),
  :nth-child(4):nth-last-child(3), :nth-child(5):nth-last-child(3),
  :nth-child(5):nth-last-child(4), :nth-child(6):nth-last-child(4),
  :nth-child(6):nth-last-child(5), :nth-child(7):nth-last-child(5),
  :nth-child(7):nth-last-child(6), :nth-child(8):nth-last-child(6),
  :nth-child(8):nth-last-child(7), :nth-child(9):nth-last-child(7),
  :nth-child(9):nth-last-child(8), :nth-child(10):nth-last-child(8),
  :nth-child(10):nth-last-child(9), :nth-child(11):nth-last-child(9),
  :nth-child(11):nth-last-child(10), :nth-child(12):nth-last-child(10),
  :nth-child(12):nth-last-child(11), :nth-child(13):nth-last-child(11),
  :nth-child(13):nth-last-child(12), :nth-child(14):nth-last-child(12)
)) { margin-bottom: auto; }

/* Split point, runs that open with the chapter title: the heading stays
   on the first page and the blocks after it are shared out. */
.run:has(> :is(h1, h2, h3, h4, h5, h6):first-child) > :is(
  :nth-child(3):nth-last-child(1), :nth-child(4):nth-last-child(1),
  :nth-child(4):nth-last-child(2), :nth-child(5):nth-last-child(2),
  :nth-child(5):nth-last-child(3), :nth-child(6):nth-last-child(3),
  :nth-child(6):nth-last-child(4), :nth-child(7):nth-last-child(4),
  :nth-child(7):nth-last-child(5), :nth-child(8):nth-last-child(5),
  :nth-child(8):nth-last-child(6), :nth-child(9):nth-last-child(6),
  :nth-child(9):nth-last-child(7), :nth-child(10):nth-last-child(7),
  :nth-child(10):nth-last-child(8), :nth-child(11):nth-last-child(8),
  :nth-child(11):nth-last-child(9), :nth-child(12):nth-last-child(9),
  :nth-child(12):nth-last-child(10), :nth-child(13):nth-last-child(10),
  :nth-child(13):nth-last-child(11), :nth-child(14):nth-last-child(11),
  :nth-child(14):nth-last-child(12), :nth-child(15):nth-last-child(12)
) { margin-top: auto; }
.run:has(> :is(h1, h2, h3, h4, h5, h6):first-child) > :has(+ :is(
  :nth-child(3):nth-last-child(1), :nth-child(4):nth-last-child(1),
  :nth-child(4):nth-last-child(2), :nth-child(5):nth-last-child(2),
  :nth-child(5):nth-last-child(3), :nth-child(6):nth-last-child(3),
  :nth-child(6):nth-last-child(4), :nth-child(7):nth-last-child(4),
  :nth-child(7):nth-last-child(5), :nth-child(8):nth-last-child(5),
  :nth-child(8):nth-last-child(6), :nth-child(9):nth-last-child(6),
  :nth-child(9):nth-last-child(7), :nth-child(10):nth-last-child(7),
  :nth-child(10):nth-last-child(8), :nth-child(11):nth-last-child(8),
  :nth-child(11):nth-last-child(9), :nth-child(12):nth-last-child(9),
  :nth-child(12):nth-last-child(10), :nth-child(13):nth-last-child(10),
  :nth-child(13):nth-last-child(11), :nth-child(14):nth-last-child(11),
  :nth-child(14):nth-last-child(12), :nth-child(15):nth-last-child(12)
)) { margin-bottom: auto; }

/* Headings stay with the text that follows them */
.run h1, .run h2, .run h3, .run h4, .run h5, .run h6 {
  font-weight: 700;
  line-height: 1.2;
  text-align: left;
  break-after: avoid;
  break-inside: avoid;
}
.run h1 { font-size: 1.6em; }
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

/* A scene break is a small visible ornament. It is a real block, so it
   counts in the page split like any other. */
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

## Reply

```json
```json
{"matches":false,"problems":["Chapters 2, 4, 6, 8, 10, 12 and 14 have their picture on a right (odd) page and their text starting on a left (even) page. The pictures are on pages 5, 11, 17, 23, 29, 35 and 41, and the text starts on pages 6, 12, 18, 24, 30, 36 and 42. Chrome does not insert a blank page for break-before: left/right, so every chapter after a two-page text run lands one page off. In the next layout, add an explicit unnumbered blank page (a fixed 6.71in block with break-before: page and no page number) after any text run that ends on a left page. Since every run here is two pages, that means after every run except the last. Each picture then falls on an even left page and its text on the facing odd right page.","Page 7 (second text page of chapter 2) is not centred vertically. 'Every Coming fish has a Going fish partner…' sits at the top margin, then there is a large empty gap, then the remaining paragraphs. The first-page group for this run was too tall for one page and spilled over, so the auto-margin split landed mid-page. In the next layout, give each text page its own fixed-height box (6.71in) and centre each group within it, so nothing can spill from one half into the other. Choose the split so each page's group fits, for example by text length rather than block count, and check pages 6–7 in particular."],"forAuthor":[],"notes":"I checked all 43 pages against the profile and notes:\n- Trim and margins.\n- Title page.\n- Pictures on left pages, centred both ways.\n- Text on the facing right page, centred vertically and flush left per the note.\n- Long runs split across pages.\n- Page numbers only on text pages.\n- Blank pages between chapters.\n\nPictures are centred, type is left-aligned, and numbering is correct. However, the left/right spread is broken for every even-numbered chapter, and page 7 is not centred."}
```
```
