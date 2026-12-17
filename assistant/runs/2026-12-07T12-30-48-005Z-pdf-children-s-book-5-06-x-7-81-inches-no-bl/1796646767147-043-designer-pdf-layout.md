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

## What the review of the printed pages found

- Chrome ignored break-before: left and right, so no blank pages were added. The pictures on pages 5, 11, 17, 23, 29, 33 and 39 print on right-hand (odd) pages, and their opening text pages (6, 12, 18, 24, 30, 34, 40) print on left-hand pages. This breaks the picture-left, text-right spread for chapters 2, 4, 6, 8, 10, 11 and 13. Do not rely on left/right breaks. Count the pages each chapter takes and insert an explicit blank page (a fixed 6.71in-high empty block with no page number) wherever needed. That way every chapter picture falls on an even page with its first text page on the following odd page. For example: picture 2, text 3–4, blank 5, picture 6, and so on.
- Text is not centred vertically on the text pages. A run longer than one page flows from the top, and the min-height flex centring does not apply page by page. This leaves the text top-aligned with large empty space below on pages 3, 4, 6, 7, 9, 10, 12, 13, 15, 16, 18, 19, 21, 22, 24, 25, 27, 28, 30, 31, 32, 34, 35, 37, 38, 40 and 41. Only page 43 is centred. Split each run into explicit page blocks, each a fixed 6.71in high and centred with flex. Spread the paragraphs evenly across them rather than filling the first page and leaving a line or two on the last. Pages 22 and 32 hold only one or two short paragraphs. Each continuation page should also be centred vertically, as the profile asks.

## Reply

```json
```json
{"css":"@import url('https://fonts.googleapis.com/css2?family=Andika:ital,wght@0,400;0,700;1,400;1,700&display=swap');\n\n/* Trim 5.06in x 7.81in, no bleed (KDP).\n   Margins: top 0.45in, bottom 0.65in, inside 0.5in, outside 0.35in,\n   all above KDP's minimums (inside 0.375in, outside 0.25in).\n   Content area: 4.21in wide x 6.71in high (7.81 - 0.45 - 0.65).\n\n   Page plan. Left/right breaks are not used; parity comes from fixed sizes.\n     page 1          title page (right)\n     then, per chapter, exactly four pages:\n       picture      one page, even (left)\n       text         two pages, odd + even (right, then left)\n       spacer       one empty page, odd, no number\n   So every chapter picture is on an even page and its first text page is on the\n   following odd page: picture 2, text 3-4, blank 5, picture 6, text 7-8, blank 9, ... */\n@page {\n  size: 5.06in 7.81in;\n  margin: 0.45in 0.35in 0.65in 0.5in;\n}\n@page :right {\n  margin-left: 0.5in;    /* inside (gutter) */\n  margin-right: 0.35in;  /* outside */\n}\n@page :left {\n  margin-left: 0.35in;   /* outside */\n  margin-right: 0.5in;   /* inside (gutter) */\n}\n\n/* Page numbers only on text pages */\n@page text {\n  @bottom-center {\n    content: counter(page);\n    font-family: 'Andika', 'Trebuchet MS', sans-serif;\n    font-size: 10pt;\n    color: #444;\n    vertical-align: middle;\n  }\n}\n@page text:blank { @bottom-center { content: none; } }\n@page picture { @bottom-center { content: none; } }\n@page title { @bottom-center { content: none; } }\n@page spacer { @bottom-center { content: none; } }\n@page :blank { @bottom-center { content: none; } }\n\nhtml, body {\n  margin: 0;\n  padding: 0;\n}\nbody {\n  font-family: 'Andika', 'Trebuchet MS', sans-serif;\n  color: #1a1a1a;\n  -webkit-print-color-adjust: exact;\n  print-color-adjust: exact;\n}\n*, *::before, *::after { box-sizing: border-box; }\n\n/* Title page: page 1, everything centred */\n.title-page {\n  page: title;\n  height: 6.71in;\n  display: flex;\n  flex-direction: column;\n  justify-content: center;\n  align-items: center;\n  text-align: center;\n  break-after: page;\n}\n.book-title {\n  font-size: 30pt;\n  font-weight: 700;\n  line-height: 1.15;\n  margin: 0 0 0.4in 0;\n}\n.book-format {\n  font-size: 11pt;\n  font-style: italic;\n  margin: 0 0 0.15in 0;\n}\n.book-version {\n  font-size: 10pt;\n  color: #555;\n  margin: 0;\n}\n\n/* Chapters: picture page, two text pages, then one empty spacer page.\n   The spacer is a fixed full-page block with no page number; it keeps\n   the next chapter's picture on a left-hand (even) page. */\n.chapter {\n  margin: 0;\n  padding: 0;\n}\n.chapter::after {\n  content: '';\n  display: block;\n  page: spacer;\n  break-before: page;\n  break-after: page;\n  height: 6.71in;\n  margin: 0;\n  padding: 0;\n}\n\n/* Text runs: exactly two content pages high (2 x 6.71in, a hair under so\n   rounding never spills a third page). Paragraphs are whole (never split)\n   and the free space is shared out evenly above, between and below them,\n   so the text spreads across both pages instead of filling the first and\n   leaving a line on the second, and each page's text sits in the middle\n   of its page rather than at the top. Flush left (author's note).\n   If a long run would overflow the two pages, the printer shrinks its\n   type, never below 12pt. */\n.run {\n  page: text;\n  break-before: page;\n  break-after: page;\n  display: flex;\n  flex-direction: column;\n  justify-content: flex-start;\n  height: 13.4in;\n  width: 100%;\n  margin: 0;\n  padding: 0;\n  overflow: visible;\n  font-size: 15pt;\n  --fit-min: 12pt;\n  line-height: 1.4;\n  text-align: left;\n  hyphens: none;\n  orphans: 2;\n  widows: 2;\n}\n\n/* Auto margins on every block share the free height evenly. */\n.run > * {\n  flex: 0 0 auto;\n  margin-top: auto;\n  margin-bottom: auto;\n  margin-left: 0;\n  margin-right: 0;\n  break-inside: avoid;\n  text-align: left;\n}\n\n/* Headings stay tight to the text that follows them */\n.run h1, .run h2, .run h3, .run h4, .run h5, .run h6 {\n  font-weight: 700;\n  line-height: 1.2;\n  text-align: left;\n  break-after: avoid;\n  break-inside: avoid;\n}\n.run > h1, .run > h2, .run > h3, .run > h4, .run > h5, .run > h6 {\n  margin-bottom: 0.6em;\n}\n.run > h1 + *, .run > h2 + *, .run > h3 + *,\n.run > h4 + *, .run > h5 + *, .run > h6 + * {\n  margin-top: 0;\n}\n.run h1 { font-size: 1.6em; }\n.run h2 { font-size: 1.35em; }\n.run h3 { font-size: 1.2em; }\n.run h4, .run h5, .run h6 { font-size: 1.05em; }\n\n.run p { break-inside: avoid; }\n\n.run > blockquote {\n  padding: 0 0 0 0.8em;\n  border-left: 0.12em solid #999;\n  font-style: italic;\n}\n.run blockquote p { margin: 0 0 0.5em 0; }\n.run blockquote p:last-child { margin-bottom: 0; }\n.run > ul, .run > ol {\n  padding: 0;\n  list-style-position: inside;\n}\n.run li { margin: 0 0 0.2em 0; break-inside: avoid; }\n\n/* A scene break is shown as a small ornament above the next block */\n.run hr { display: none; }\n.run hr + *::before {\n  content: '\\2042';\n  display: block;\n  text-align: left;\n  color: #999;\n  font-size: 0.9em;\n  margin-bottom: 0.6em;\n}\n.run em { font-style: italic; }\n.run strong { font-weight: 700; }\n\n/* Pictures: one full page, centred both ways, no page number */\nfigure.picture {\n  page: picture;\n  break-before: page;\n  break-after: page;\n  break-inside: avoid;\n  height: 6.71in;\n  width: 100%;\n  margin: 0;\n  padding: 0;\n  display: flex;\n  flex-direction: column;\n  justify-content: center;\n  align-items: center;\n}\nfigure.picture img {\n  display: block;\n  max-width: 100%;\n  max-height: 6.3in;\n  width: auto;\n  height: auto;\n  object-fit: contain;\n  margin: 0 auto;\n}\nfigure.picture figcaption {\n  margin-top: 0.12in;\n  font-size: 9pt;\n  font-style: italic;\n  line-height: 1.25;\n  text-align: center;\n  color: #444;\n  max-width: 100%;\n}\n","notes":"CSS cannot count pages or split a run into separate page blocks, so the layout fixes the page count instead. Every chapter is exactly four pages: the picture on an even page, a text run fixed at two pages, then an unnumbered spacer page (made by .chapter::after). The paragraphs are spread evenly over the two text pages using auto margins, so each page's text sits around its middle. Strict per-page centring isn't possible without splitting the HTML. Long runs shrink to no less than 12pt to stay on two pages. This relies on each chapter being picture first, then one run, as the author's note asks. A chapter with text before its picture, or a second picture, would shift the left/right parity. Short chapters (such as section-07, 500 characters) also spread over two pages, because that keeps the spread pattern."}
```
```
