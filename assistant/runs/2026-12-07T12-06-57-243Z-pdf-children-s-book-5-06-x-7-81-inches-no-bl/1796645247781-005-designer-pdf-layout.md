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

## Notes from the author for this build (they outrank the profile; the last is the newest)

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

/* Text: always on a right-hand page, one full content-height page per run,
   centred vertically, aligned flush left (author's note), numbered. */
.run {
  page: text;
  break-before: right;
  break-after: page;
  height: 6.71in;
  width: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  text-align: left;
  font-size: 15pt;
  --fit-min: 11pt;
  line-height: 1.4;
  hyphens: none;
}
.run > :first-child { margin-top: 0; }
.run > :last-child { margin-bottom: 0; }
.run p {
  margin: 0 0 0.5em 0;
  text-align: left;
  widows: 2;
  orphans: 2;
}
.run h1, .run h2, .run h3, .run h4, .run h5, .run h6 {
  font-weight: 700;
  line-height: 1.2;
  margin: 0 0 0.6em 0;
  text-align: left;
  break-after: avoid;
}
.run h1 { font-size: 1.6em; }
.run h2 { font-size: 1.35em; }
.run h3 { font-size: 1.2em; }
.run h4, .run h5, .run h6 { font-size: 1.05em; }
.run blockquote {
  margin: 0 0 0.5em 0;
  padding: 0 0 0 0.8em;
  border-left: 0.12em solid #999;
  font-style: italic;
}
.run ul, .run ol {
  margin: 0 0 0.5em 0;
  padding: 0;
  list-style-position: inside;
}
.run li { margin: 0 0 0.2em 0; }
.run hr {
  border: none;
  border-top: 0.06em solid #999;
  width: 30%;
  margin: 0.7em auto 0.7em 0;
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
{"css":"@import url('https://fonts.googleapis.com/css2?family=Andika:ital,wght@0,400;0,700;1,400;1,700&display=swap');\n\n/* Trim 5.06in x 7.81in, no bleed (KDP).\n   Margins: top 0.45in, bottom 0.65in, inside 0.5in, outside 0.35in.\n   These are above KDP's minimums (inside 0.375in, outside 0.25in).\n   Content area: 4.21in wide x 6.71in high (7.81 - 0.45 - 0.65). */\n@page {\n  size: 5.06in 7.81in;\n  margin: 0.45in 0.35in 0.65in 0.5in;\n}\n@page :right {\n  margin-left: 0.5in;    /* inside (gutter) */\n  margin-right: 0.35in;  /* outside */\n}\n@page :left {\n  margin-left: 0.35in;   /* outside */\n  margin-right: 0.5in;   /* inside (gutter) */\n}\n\n/* Page numbers only on text pages */\n@page text {\n  @bottom-center {\n    content: counter(page);\n    font-family: 'Andika', 'Trebuchet MS', sans-serif;\n    font-size: 10pt;\n    color: #444;\n    vertical-align: middle;\n  }\n}\n@page text:blank {\n  @bottom-center { content: none; }\n}\n@page picture {\n  @bottom-center { content: none; }\n}\n@page title {\n  @bottom-center { content: none; }\n}\n@page :blank {\n  @bottom-center { content: none; }\n}\n\nhtml, body {\n  margin: 0;\n  padding: 0;\n}\nbody {\n  font-family: 'Andika', 'Trebuchet MS', sans-serif;\n  color: #1a1a1a;\n  -webkit-print-color-adjust: exact;\n  print-color-adjust: exact;\n}\n*, *::before, *::after { box-sizing: border-box; }\n\n/* Title page: a right-hand page, everything centred */\n.title-page {\n  page: title;\n  height: 6.71in;\n  display: flex;\n  flex-direction: column;\n  justify-content: center;\n  align-items: center;\n  text-align: center;\n  break-after: page;\n}\n.book-title {\n  font-size: 30pt;\n  font-weight: 700;\n  line-height: 1.15;\n  margin: 0 0 0.4in 0;\n}\n.book-format {\n  font-size: 11pt;\n  font-style: italic;\n  margin: 0 0 0.15in 0;\n}\n.book-version {\n  font-size: 10pt;\n  color: #555;\n  margin: 0;\n}\n\n/* Chapters flow; the runs and pictures make the pages */\n.chapter {\n  margin: 0;\n  padding: 0;\n}\n\n/* Text: starts on a right-hand page, aligned flush left (author's note), numbered.\n   A run is at least one full content-height page, so a short run is centred\n   vertically on its page. A long run is not shrunk: the box grows and the\n   text continues onto the following page(s) (author's note). */\n.run {\n  page: text;\n  break-before: right;\n  break-after: page;\n  min-height: 6.71in;\n  width: 100%;\n  display: flex;\n  flex-direction: column;\n  justify-content: safe center;\n  text-align: left;\n  font-size: 15pt;\n  line-height: 1.4;\n  hyphens: none;\n}\n.run > :first-child { margin-top: 0; }\n.run > :last-child { margin-bottom: 0; }\n.run p {\n  margin: 0 0 0.5em 0;\n  text-align: left;\n  widows: 2;\n  orphans: 2;\n}\n.run h1, .run h2, .run h3, .run h4, .run h5, .run h6 {\n  font-weight: 700;\n  line-height: 1.2;\n  margin: 0 0 0.6em 0;\n  text-align: left;\n  break-after: avoid;\n  break-inside: avoid;\n}\n.run h1 { font-size: 1.6em; }\n.run h2 { font-size: 1.35em; }\n.run h3 { font-size: 1.2em; }\n.run h4, .run h5, .run h6 { font-size: 1.05em; }\n.run blockquote {\n  margin: 0 0 0.5em 0;\n  padding: 0 0 0 0.8em;\n  border-left: 0.12em solid #999;\n  font-style: italic;\n}\n.run ul, .run ol {\n  margin: 0 0 0.5em 0;\n  padding: 0;\n  list-style-position: inside;\n}\n.run li { margin: 0 0 0.2em 0; break-inside: avoid; }\n.run hr {\n  border: none;\n  border-top: 0.06em solid #999;\n  width: 30%;\n  margin: 0.7em auto 0.7em 0;\n}\n.run em { font-style: italic; }\n.run strong { font-weight: 700; }\n\n/* Pictures: always on a left-hand page, centred both ways, no page number */\nfigure.picture {\n  page: picture;\n  break-before: left;\n  break-after: page;\n  break-inside: avoid;\n  height: 6.71in;\n  width: 100%;\n  margin: 0;\n  padding: 0;\n  display: flex;\n  flex-direction: column;\n  justify-content: center;\n  align-items: center;\n}\nfigure.picture img {\n  display: block;\n  max-width: 100%;\n  max-height: 6.3in;\n  width: auto;\n  height: auto;\n  object-fit: contain;\n  margin: 0 auto;\n}\nfigure.picture figcaption {\n  margin-top: 0.12in;\n  font-size: 9pt;\n  font-style: italic;\n  line-height: 1.25;\n  text-align: center;\n  color: #444;\n  max-width: 100%;\n}\n","notes":"Per the newest note, text runs now have a minimum height of one page (6.71in) instead of a fixed height, and the type no longer shrinks. A short run stays centred on its right-hand page, and a long run (roughly 900+ characters at 15pt) flows onto the next page(s), starting at the top of each continuation page. A continuation that lands on a left page can push the following picture forward by a blank page. Moving each picture to the start of its chapter is a draft edit, not a layout one: CSS must not reorder content, so I have left it for the Producer to schedule as an intent. In the current HTML the pictures still follow their text, and each picture faces the run that comes after it."}
```
```
