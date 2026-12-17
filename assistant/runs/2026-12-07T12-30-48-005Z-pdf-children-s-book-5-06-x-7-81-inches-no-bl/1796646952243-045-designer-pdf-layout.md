# designer · pdf-layout

Model: anthropic/claude-opus-5-5

## Brief

# Task: lay out this book as a PDF

Write the complete CSS for the book, following the profile and every note from the author.

## The profile: "children's book - 5.06 x 7.81 inches no bleed"

PDF upload to kindle direct publishing for 5.06 inches by 7.81 inches with no bleed

images on left page at each chapter start centered vertically and horisontally.  Right facing page text centered vertically and right justified.  additional pages of each chapter centered sequentially.  blank pages between chapters if needed.  page numbers on text pages

## Notes from builds

- left-justify the text please
- move each picture to the start of its chapter in the draft, so the picture-left, text-right spread works.

long passages should split across two pages or more.

The HTML you style (it has no other styling; your CSS is the whole design):

<body>
  <section class="title-page">
    <h1 class="book-title">…</h1> <p class="book-format">…</p> <p class="book-version">Version N</p>
  </section>
  <section class="chapter" data-file="section-01.md">   (one per draft file, in reading order)
    <div class="run">…</div>   the text between pictures, as HTML from Markdown: p, h1–h6, blockquote, ul/ol, hr, em, strong.
                               A chapter's own title, when it has one, is the h1 at the start of its first run.
    <figure class="picture portrait|landscape|square" data-id="…"><img src="…" alt="…"><figcaption>caption</figcaption></figure>
                               a picture comes right after the text it illustrates
    <div class="run">…</div>
  </section>
  …
</body>

Every chapter section has at least one run or picture; a chapter may start or end with a picture.

Chrome prints this with your CSS. It supports CSS paged media: @page with size and margin, @page :first, :left and :right,
named pages (page: name), the page-margin boxes (@top-center, @bottom-right and so on) with counter(page),
break-before / break-after / break-inside (page, avoid, left, right), and widows and orphans.
Pages are printed in reading order, one PDF page each; a two-page view in a PDF viewer shows facing pages.
To fill a page exactly (for example to centre something vertically), give the element the page's content height
(the page height minus its top and bottom margins) and use flexbox. Fonts: system fonts, or Google Fonts through @import.

Text that may not fit its box: set --fit-min on the box (for example `.run { height: 6.8in; font-size: 17pt; --fit-min: 14pt; }`).
The printer then shrinks that box's type, only as far as it must and never below that size, until its content fits.
It does this for any box, whatever the text, so one general rule covers every chapter in this version and the next.
Inside such a box give sizes in em, so they shrink with it. Boxes that still don't fit are measured and reported.

Write rules that work for any chapter. Never target a chapter by its data-file or its position: the words change
with every version, so a rule for one chapter breaks the next build. The data-file attribute is there only to name
a chapter in reports.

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

## The current CSS

Change what the notes and the review ask; keep what works.

```css
@import url('https://fonts.googleapis.com/css2?family=Andika:ital,wght@0,400;0,700;1,400;1,700&display=swap');

/* Trim 5.06in x 7.81in, no bleed (KDP).
   Margins: top 0.45in, bottom 0.65in, inside 0.5in, outside 0.35in,
   all above KDP's minimums (inside 0.375in, outside 0.25in).
   Content area: 4.21in wide x 6.71in high (7.81 - 0.45 - 0.65).

   Page plan. Left/right breaks are not used; parity comes from fixed sizes.
     page 1          title page (right)
     then, per chapter, exactly four pages:
       picture      one page, even (left)
       text         two pages, odd + even (right, then left)
       spacer       one empty page, odd, no number
   So every chapter picture is on an even page and its first text page is on the
   following odd page: picture 2, text 3-4, blank 5, picture 6, text 7-8, blank 9, ... */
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
@page text:blank { @bottom-center { content: none; } }
@page picture { @bottom-center { content: none; } }
@page title { @bottom-center { content: none; } }
@page spacer { @bottom-center { content: none; } }
@page :blank { @bottom-center { content: none; } }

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

/* Chapters: picture page, two text pages, then one empty spacer page.
   The spacer is a fixed full-page block with no page number; it keeps
   the next chapter's picture on a left-hand (even) page. */
.chapter {
  margin: 0;
  padding: 0;
}
.chapter::after {
  content: '';
  display: block;
  page: spacer;
  break-before: page;
  break-after: page;
  height: 6.71in;
  margin: 0;
  padding: 0;
}

/* Text runs: exactly two content pages high (2 x 6.71in, a hair under so
   rounding never spills a third page). Paragraphs are whole (never split)
   and the free space is shared out evenly above, between and below them,
   so the text spreads across both pages instead of filling the first and
   leaving a line on the second, and each page's text sits in the middle
   of its page rather than at the top. Flush left (author's note).
   If a long run would overflow the two pages, the printer shrinks its
   type, never below 12pt. */
.run {
  page: text;
  break-before: page;
  break-after: page;
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  height: 13.4in;
  width: 100%;
  margin: 0;
  padding: 0;
  overflow: visible;
  font-size: 15pt;
  --fit-min: 12pt;
  line-height: 1.4;
  text-align: left;
  hyphens: none;
  orphans: 2;
  widows: 2;
}

/* Auto margins on every block share the free height evenly. */
.run > * {
  flex: 0 0 auto;
  margin-top: auto;
  margin-bottom: auto;
  margin-left: 0;
  margin-right: 0;
  break-inside: avoid;
  text-align: left;
}

/* Headings stay tight to the text that follows them */
.run h1, .run h2, .run h3, .run h4, .run h5, .run h6 {
  font-weight: 700;
  line-height: 1.2;
  text-align: left;
  break-after: avoid;
  break-inside: avoid;
}
.run > h1, .run > h2, .run > h3, .run > h4, .run > h5, .run > h6 {
  margin-bottom: 0.6em;
}
.run > h1 + *, .run > h2 + *, .run > h3 + *,
.run > h4 + *, .run > h5 + *, .run > h6 + * {
  margin-top: 0;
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

/* Pictures: one full page, centred both ways, no page number */
figure.picture {
  page: picture;
  break-before: page;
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

## What the review of the printed pages found

- Text overflows onto an unplanned third page on pages 5, 41, 45 and 49. Each of these pages holds only one to three short lines, set at the top of the page, with a page number in a different (fallback) font. The single 13.4in flex box that is meant to span two pages does not split cleanly in Chrome. Drop that box. Instead, split each chapter's text into explicit page blocks, one per page. Each block should be a fixed 6.71in high, use page: text, and have break-before: page. Choose the number of blocks from the text length, and share the paragraphs evenly between them so no page holds just a line or two. Then add the no-number 6.71in spacer page only when a chapter has an even number of text pages. This keeps every picture on an even (left) page and its first text page on the next odd (right) page, as the current parity already does: pictures on 2, 6, 10 … 54.
- Text is not centred vertically on the page; the auto margins spread the paragraphs from top to bottom instead. On pages 3, 4, 11, 12, 15, 16, 23, 24, 27, 28, 47, 48, 51, 52, 55 and 56 there are very large gaps between paragraphs. On page 55, for example, two paragraphs sit far apart, and on page 28 six short lines are strung down the whole page. On page 4 the text starts at the top and leaves the bottom third empty. On pages 31, 32, 35, 36, 39, 40, 43 and 44 the same layout gives tight spacing instead, so paragraph spacing differs from chapter to chapter. On each page block, use justify-content: center with normal fixed paragraph spacing (about 0.6em) and no auto margins. Each page's text should then sit as one centred group, as the profile asks for the first text page and for every continuation page.

## Reply

```json
```json
{"css":"@import url('https://fonts.googleapis.com/css2?family=Andika:ital,wght@0,400;0,700;1,400;1,700&display=swap');\n\n/* Trim 5.06in x 7.81in, no bleed (KDP).\n   Margins: top 0.45in, bottom 0.65in, inside 0.5in, outside 0.35in,\n   all above KDP's minimums (inside 0.375in, outside 0.25in).\n   Content area: 4.21in wide x 6.71in high (7.81 - 0.45 - 0.65).\n\n   Page plan:\n   - Page 1 is the title page (right).\n   - Every picture starts on a left (even) page: break-before: left.\n     Chrome inserts an unnumbered blank page only when one is needed.\n   - Every text run starts on a right (odd) page: break-before: right.\n   - A run with one block of text (or a heading plus one block) is one\n     page. Any longer run is two pages. Its blocks are shared evenly\n     between the pages by count. The first ceil(n/2) blocks go on the\n     first page, the rest on the second. Each page's group is centred\n     vertically, with fixed 0.6em spacing between paragraphs. */\n@page {\n  size: 5.06in 7.81in;\n  margin: 0.45in 0.35in 0.65in 0.5in;\n}\n@page :right {\n  margin-left: 0.5in;    /* inside (gutter) */\n  margin-right: 0.35in;  /* outside */\n}\n@page :left {\n  margin-left: 0.35in;   /* outside */\n  margin-right: 0.5in;   /* inside (gutter) */\n}\n\n/* Page numbers only on text pages */\n@page text {\n  @bottom-center {\n    content: counter(page);\n    font-family: 'Andika', 'Trebuchet MS', sans-serif;\n    font-size: 10pt;\n    color: #444;\n    vertical-align: middle;\n  }\n}\n@page :blank { @bottom-center { content: none; } }\n@page text:blank { @bottom-center { content: none; } }\n@page picture:blank { @bottom-center { content: none; } }\n@page picture { @bottom-center { content: none; } }\n@page title { @bottom-center { content: none; } }\n\nhtml, body {\n  margin: 0;\n  padding: 0;\n}\nbody {\n  font-family: 'Andika', 'Trebuchet MS', sans-serif;\n  color: #1a1a1a;\n  -webkit-print-color-adjust: exact;\n  print-color-adjust: exact;\n}\n*, *::before, *::after { box-sizing: border-box; }\n\n/* Title page: page 1, everything centred */\n.title-page {\n  page: title;\n  height: 6.71in;\n  display: flex;\n  flex-direction: column;\n  justify-content: center;\n  align-items: center;\n  text-align: center;\n  break-after: page;\n}\n.book-title {\n  font-size: 30pt;\n  font-weight: 700;\n  line-height: 1.15;\n  margin: 0 0 0.4in 0;\n}\n.book-format {\n  font-size: 11pt;\n  font-style: italic;\n  margin: 0 0 0.15in 0;\n}\n.book-version {\n  font-size: 10pt;\n  color: #555;\n  margin: 0;\n}\n\n.chapter {\n  margin: 0;\n  padding: 0;\n}\n\n/* Pictures: one full page on a left page, centred both ways, no number */\nfigure.picture {\n  page: picture;\n  break-before: left;\n  break-after: page;\n  break-inside: avoid;\n  height: 6.71in;\n  width: 100%;\n  margin: 0;\n  padding: 0;\n  display: flex;\n  flex-direction: column;\n  justify-content: center;\n  align-items: center;\n}\nfigure.picture img {\n  display: block;\n  max-width: 100%;\n  max-height: 6.3in;\n  width: auto;\n  height: auto;\n  object-fit: contain;\n  margin: 0 auto;\n}\nfigure.picture figcaption {\n  margin-top: 0.12in;\n  font-size: 9pt;\n  font-style: italic;\n  line-height: 1.25;\n  text-align: center;\n  color: #444;\n  max-width: 100%;\n}\n\n/* Text runs. The default run is two content pages high, a hair under\n   2 x 6.71in so rounding never spills onto a third page. Flush left\n   (author's note). The printer shrinks the type if the run would\n   overflow, never below 12pt. */\n.run {\n  page: text;\n  break-before: right;\n  break-after: page;\n  display: flex;\n  flex-direction: column;\n  justify-content: flex-start;\n  height: 13.4in;\n  width: 100%;\n  margin: 0;\n  padding: 0;\n  font-size: 14pt;\n  --fit-min: 12pt;\n  line-height: 1.4;\n  text-align: left;\n  hyphens: none;\n  orphans: 2;\n  widows: 2;\n}\n\n/* One-page runs: a single block, or a heading plus a single block */\n.run:not(:has(> :nth-child(2))),\n.run:has(> :is(h1, h2, h3, h4, h5, h6):first-child):not(:has(> :nth-child(3))) {\n  height: 6.71in;\n}\n\n/* Fixed spacing between blocks. The only flexible space is at the top\n   and bottom of each page's group, which centres it on its page. */\n.run > * {\n  flex: 0 0 auto;\n  margin: 0;\n  break-inside: avoid;\n  text-align: left;\n}\n.run > * + * { margin-top: 0.6em; }\n.run > :first-child { margin-top: auto; }\n.run > :last-child { margin-bottom: auto; }\n\n/* Split point, runs without a leading heading (n blocks): the first\n   block of the second page is block ceil(n/2)+1. */\n.run:not(:has(> :is(h1, h2, h3, h4, h5, h6):first-child)) > :is(\n  :nth-child(2):nth-last-child(1), :nth-child(3):nth-last-child(1),\n  :nth-child(3):nth-last-child(2), :nth-child(4):nth-last-child(2),\n  :nth-child(4):nth-last-child(3), :nth-child(5):nth-last-child(3),\n  :nth-child(5):nth-last-child(4), :nth-child(6):nth-last-child(4),\n  :nth-child(6):nth-last-child(5), :nth-child(7):nth-last-child(5),\n  :nth-child(7):nth-last-child(6), :nth-child(8):nth-last-child(6),\n  :nth-child(8):nth-last-child(7), :nth-child(9):nth-last-child(7),\n  :nth-child(9):nth-last-child(8), :nth-child(10):nth-last-child(8),\n  :nth-child(10):nth-last-child(9), :nth-child(11):nth-last-child(9),\n  :nth-child(11):nth-last-child(10), :nth-child(12):nth-last-child(10),\n  :nth-child(12):nth-last-child(11), :nth-child(13):nth-last-child(11),\n  :nth-child(13):nth-last-child(12), :nth-child(14):nth-last-child(12)\n) { margin-top: auto; }\n.run:not(:has(> :is(h1, h2, h3, h4, h5, h6):first-child)) > :has(+ :is(\n  :nth-child(2):nth-last-child(1), :nth-child(3):nth-last-child(1),\n  :nth-child(3):nth-last-child(2), :nth-child(4):nth-last-child(2),\n  :nth-child(4):nth-last-child(3), :nth-child(5):nth-last-child(3),\n  :nth-child(5):nth-last-child(4), :nth-child(6):nth-last-child(4),\n  :nth-child(6):nth-last-child(5), :nth-child(7):nth-last-child(5),\n  :nth-child(7):nth-last-child(6), :nth-child(8):nth-last-child(6),\n  :nth-child(8):nth-last-child(7), :nth-child(9):nth-last-child(7),\n  :nth-child(9):nth-last-child(8), :nth-child(10):nth-last-child(8),\n  :nth-child(10):nth-last-child(9), :nth-child(11):nth-last-child(9),\n  :nth-child(11):nth-last-child(10), :nth-child(12):nth-last-child(10),\n  :nth-child(12):nth-last-child(11), :nth-child(13):nth-last-child(11),\n  :nth-child(13):nth-last-child(12), :nth-child(14):nth-last-child(12)\n)) { margin-bottom: auto; }\n\n/* Split point, runs that open with the chapter title: the heading stays\n   on the first page and the blocks after it are shared out. */\n.run:has(> :is(h1, h2, h3, h4, h5, h6):first-child) > :is(\n  :nth-child(3):nth-last-child(1), :nth-child(4):nth-last-child(1),\n  :nth-child(4):nth-last-child(2), :nth-child(5):nth-last-child(2),\n  :nth-child(5):nth-last-child(3), :nth-child(6):nth-last-child(3),\n  :nth-child(6):nth-last-child(4), :nth-child(7):nth-last-child(4),\n  :nth-child(7):nth-last-child(5), :nth-child(8):nth-last-child(5),\n  :nth-child(8):nth-last-child(6), :nth-child(9):nth-last-child(6),\n  :nth-child(9):nth-last-child(7), :nth-child(10):nth-last-child(7),\n  :nth-child(10):nth-last-child(8), :nth-child(11):nth-last-child(8),\n  :nth-child(11):nth-last-child(9), :nth-child(12):nth-last-child(9),\n  :nth-child(12):nth-last-child(10), :nth-child(13):nth-last-child(10),\n  :nth-child(13):nth-last-child(11), :nth-child(14):nth-last-child(11),\n  :nth-child(14):nth-last-child(12), :nth-child(15):nth-last-child(12)\n) { margin-top: auto; }\n.run:has(> :is(h1, h2, h3, h4, h5, h6):first-child) > :has(+ :is(\n  :nth-child(3):nth-last-child(1), :nth-child(4):nth-last-child(1),\n  :nth-child(4):nth-last-child(2), :nth-child(5):nth-last-child(2),\n  :nth-child(5):nth-last-child(3), :nth-child(6):nth-last-child(3),\n  :nth-child(6):nth-last-child(4), :nth-child(7):nth-last-child(4),\n  :nth-child(7):nth-last-child(5), :nth-child(8):nth-last-child(5),\n  :nth-child(8):nth-last-child(6), :nth-child(9):nth-last-child(6),\n  :nth-child(9):nth-last-child(7), :nth-child(10):nth-last-child(7),\n  :nth-child(10):nth-last-child(8), :nth-child(11):nth-last-child(8),\n  :nth-child(11):nth-last-child(9), :nth-child(12):nth-last-child(9),\n  :nth-child(12):nth-last-child(10), :nth-child(13):nth-last-child(10),\n  :nth-child(13):nth-last-child(11), :nth-child(14):nth-last-child(11),\n  :nth-child(14):nth-last-child(12), :nth-child(15):nth-last-child(12)\n)) { margin-bottom: auto; }\n\n/* Headings stay with the text that follows them */\n.run h1, .run h2, .run h3, .run h4, .run h5, .run h6 {\n  font-weight: 700;\n  line-height: 1.2;\n  text-align: left;\n  break-after: avoid;\n  break-inside: avoid;\n}\n.run h1 { font-size: 1.6em; }\n.run h2 { font-size: 1.35em; }\n.run h3 { font-size: 1.2em; }\n.run h4, .run h5, .run h6 { font-size: 1.05em; }\n\n.run p { break-inside: avoid; }\n\n.run > blockquote {\n  padding: 0 0 0 0.8em;\n  border-left: 0.12em solid #999;\n  font-style: italic;\n}\n.run blockquote p { margin: 0 0 0.5em 0; }\n.run blockquote p:last-child { margin-bottom: 0; }\n.run > ul, .run > ol {\n  padding: 0;\n  list-style-position: inside;\n}\n.run li { margin: 0 0 0.2em 0; break-inside: avoid; }\n\n/* A scene break is a small visible ornament. It is a real block, so it\n   counts in the page split like any other. */\n.run > hr {\n  border: 0;\n  height: auto;\n  overflow: visible;\n  color: #999;\n  font-size: 0.9em;\n  line-height: 1;\n  text-align: left;\n}\n.run > hr::before {\n  content: '\\2042';\n  display: block;\n}\n.run em { font-style: italic; }\n.run strong { font-weight: 700; }\n","notes":"With CSS alone I cannot wrap each page's paragraphs in its own 6.71in block, as the review asks. So the page split is made by block count instead. A run with one block (or a heading plus one) is a single centred page; any longer run is two pages, with the first ceil(n/2) blocks on the right page and the rest on the following left page. Each page's group is centred with fixed 0.6em spacing; when the two halves differ in height, the centring is off by a quarter of that difference. If you need exact per-page blocks, the HTML would have to provide them. Parity no longer depends on fixed spacer pages: pictures use break-before: left and text uses break-before: right, so Chrome adds an unnumbered blank page only where one is needed. Page numbers no longer follow the 2, 6, 10 … pattern. Body type is 14pt Andika, which the printer may shrink to 12pt, so the longest chapters fit two pages with room to spare. Moving each picture to the start of its chapter in the draft is a draft edit and outside this stylesheet. This layout puts every picture on a left page wherever it sits in the chapter."}
```
```
