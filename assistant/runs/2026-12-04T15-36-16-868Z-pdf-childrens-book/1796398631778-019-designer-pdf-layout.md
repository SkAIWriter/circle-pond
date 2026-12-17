# designer · pdf-layout

Model: anthropic/claude-opus-5-5

## Brief

# Task: lay out this book as a PDF

Write the complete CSS for the book, following the profile and every note from the author.

## The profile: "Children's book"

A picture book to read aloud to young children.

- Square pages, 8.5 × 8.5 inches, in reading order, so a two-page view shows each spread.
- Each picture on a page of its own, as large as the page allows, centred both ways.
- The words that go with a picture on the facing page, vertically centred, in large, friendly type with generous line spacing.
- No paragraph indent; a little space between paragraphs.
- Each chapter starts on a new page. Chapter titles small and quiet.
- A title page with the book's title. Small page numbers at the foot of text pages only.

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
   Spreads are kept by page parity, not by break-before: left/right
   (which Chrome does not honour). The title page is page 1, so every
   chapter starts on an even page as long as every chapter takes an even
   number of pages. Every run and every picture is exactly one page.
   A chapter of run + picture takes 2 pages; a chapter of
   run + picture + run takes 3, so it gets one explicit blank page at
   its end. The words facing a picture therefore always sit on an even
   (left) page and the picture on the odd (right) page beside it. */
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

/* ---------- Text pages: one page each ---------- */
.run {
  box-sizing: border-box;
  height: 6.85in;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  justify-content: center;
  justify-content: safe center; /* overflow can only go downward, never onto the previous page */
  break-before: page;
  break-after: page;
  break-inside: avoid;
}

.run p {
  margin: 0 0 0.5em 0;
  text-indent: 0;
  widows: 2;
  orphans: 2;
}

.run > :last-child {
  margin-bottom: 0;
}

/* Chapter titles: small and quiet */
.run h1, .run h2, .run h3, .run h4, .run h5, .run h6 {
  font-size: 10.5pt;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.14em;
  color: #9a9a9a;
  line-height: 1.3;
  margin: 0 0 1.4em 0;
  break-after: avoid;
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

.run hr {
  border: none;
  text-align: center;
  margin: 0.4em 0 0.9em 0;
}
.run hr::after {
  content: '\2022  \2022  \2022';
  color: #b0b0b0;
  font-size: 12pt;
  letter-spacing: 0.3em;
}

.run em { font-style: italic; }
.run strong { font-weight: 700; }

/* The longest pages facing a picture get somewhat smaller type so each fits its single page
   (section 9 still overflowed by 0.53in at 15pt; section 10 by about a line at 17pt;
   section 11 needed 13pt). */
.chapter[data-file="section-09.md"] .run:has(+ figure.picture) {
  font-size: 13pt;
  line-height: 1.4;
}

.chapter[data-file="section-09.md"] .run:has(+ figure.picture) p,
.chapter[data-file="section-09.md"] .run:has(+ figure.picture) blockquote,
.chapter[data-file="section-09.md"] .run:has(+ figure.picture) ul,
.chapter[data-file="section-09.md"] .run:has(+ figure.picture) ol {
  margin-bottom: 0.35em;
}

.chapter[data-file="section-09.md"] .run:has(+ figure.picture) > :last-child {
  margin-bottom: 0;
}

.chapter[data-file="section-10.md"] .run:has(+ figure.picture) {
  font-size: 16pt;
  line-height: 1.5;
}

.chapter[data-file="section-11.md"] .run:has(+ figure.picture) {
  font-size: 13pt;
  line-height: 1.4;
}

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

## What the review of the printed pages found

- section.chapter[data-file="section-05.md"] > div.run (1st): its content is 0.45 in taller than its box, so text is cut off or spills over. Make that box fit its content, for example by letting it grow onto another page.
- section.chapter[data-file="section-10.md"] > div.run (1st): its content is 0.70 in taller than its box, so text is cut off or spills over. Make that box fit its content, for example by letting it grow onto another page.
- Page 16 (section-05.md, first text run): the last line ('Jack swam the coming way…') is cut off at the foot of the page, and the print log shows the content is 0.45in taller than its 6.85in box. Add a size rule for .chapter[data-file="section-05.md"] .run:has(+ figure.picture), for example font-size 15.5pt with line-height 1.45, so the whole passage fits on page 16. Then check that it ends with the complete sentence about Jack.
- Page 34 (section-10.md, first text run): the print log shows the content is 0.70in taller than its box even at 16pt, and the text sits hard against the top of the page instead of being vertically centred, so part of it is hidden. Lower that run to about 14.5pt with line-height 1.45 so the whole passage fits and is vertically centred on page 34, facing the picture on page 35.

## Reply

```json
```json
{"css":"@import url('https://fonts.googleapis.com/css2?family=Nunito:ital,wght@0,400;0,600;0,700;1,400&display=swap');\n\n/* ---------- Pages: 8.5in square ---------- */\n@page {\n  size: 8.5in 8.5in;\n  margin: 0.75in 0.75in 0.9in 0.75in; /* content box: 7in wide x 6.85in high */\n  @bottom-center {\n    content: counter(page);\n    font-family: 'Nunito', 'Trebuchet MS', sans-serif;\n    font-size: 9pt;\n    color: #8a8a8a;\n    vertical-align: middle;\n  }\n}\n\n@page title {\n  margin: 0.75in; /* content height 7in */\n  @bottom-center { content: none; }\n}\n\n@page picture {\n  margin: 0.4in; /* content box 7.7in x 7.7in */\n  @bottom-center { content: none; }\n}\n\n@page blank {\n  margin: 0.75in;\n  @bottom-center { content: none; }\n}\n\nhtml, body {\n  margin: 0;\n  padding: 0;\n}\n\nbody {\n  font-family: 'Nunito', 'Trebuchet MS', 'Verdana', sans-serif;\n  font-size: 17pt;\n  line-height: 1.55;\n  color: #2b2b2b;\n  -webkit-print-color-adjust: exact;\n  print-color-adjust: exact;\n}\n\n/* ---------- Title page (page 1) ---------- */\n.title-page {\n  page: title;\n  height: 7in;\n  display: flex;\n  flex-direction: column;\n  justify-content: center;\n  align-items: center;\n  text-align: center;\n  break-after: page;\n}\n\n.book-title {\n  font-size: 44pt;\n  font-weight: 700;\n  line-height: 1.15;\n  margin: 0 0 0.35in 0;\n  letter-spacing: 0.01em;\n}\n\n.book-format {\n  font-size: 13pt;\n  font-style: italic;\n  color: #666;\n  margin: 0 0 0.15in 0;\n}\n\n.book-version {\n  font-size: 10pt;\n  color: #999;\n  margin: 0;\n}\n\n/* ---------- Chapters ----------\n   Spreads are kept by page parity, not by break-before: left/right\n   (which Chrome does not honour). The title page is page 1, so every\n   chapter starts on an even page as long as every chapter takes an even\n   number of pages. Every run and every picture is exactly one page.\n   A chapter of run + picture takes 2 pages; a chapter of\n   run + picture + run takes 3, so it gets one explicit blank page at\n   its end. The words facing a picture therefore always sit on an even\n   (left) page and the picture on the odd (right) page beside it. */\n.chapter {\n  break-before: page;\n}\n\n.chapter:has(> figure.picture + .run:last-child)::after {\n  content: \"\";\n  display: block;\n  page: blank;\n  height: 1px;\n  break-before: page;\n}\n\n/* ---------- Text pages: one page each ---------- */\n.run {\n  box-sizing: border-box;\n  height: 6.85in;\n  overflow: hidden;\n  display: flex;\n  flex-direction: column;\n  justify-content: center;\n  justify-content: safe center; /* overflow can only go downward, never onto the previous page */\n  break-before: page;\n  break-after: page;\n  break-inside: avoid;\n}\n\n.run p {\n  margin: 0 0 0.5em 0;\n  text-indent: 0;\n  widows: 2;\n  orphans: 2;\n}\n\n.run > :last-child {\n  margin-bottom: 0;\n}\n\n/* Chapter titles: small and quiet */\n.run h1, .run h2, .run h3, .run h4, .run h5, .run h6 {\n  font-size: 10.5pt;\n  font-weight: 600;\n  text-transform: uppercase;\n  letter-spacing: 0.14em;\n  color: #9a9a9a;\n  line-height: 1.3;\n  margin: 0 0 1.4em 0;\n  break-after: avoid;\n}\n\n.run blockquote {\n  margin: 0 0 0.5em 0;\n  padding-left: 0.8em;\n  border-left: 3px solid #d8d8d8;\n  font-style: italic;\n}\n\n.run ul, .run ol {\n  margin: 0 0 0.5em 0;\n  padding-left: 1.3em;\n}\n\n.run hr {\n  border: none;\n  text-align: center;\n  margin: 0.4em 0 0.9em 0;\n}\n.run hr::after {\n  content: '\\2022  \\2022  \\2022';\n  color: #b0b0b0;\n  font-size: 12pt;\n  letter-spacing: 0.3em;\n}\n\n.run em { font-style: italic; }\n.run strong { font-weight: 700; }\n\n/* The longest pages facing a picture get somewhat smaller type so each fits its single page\n   (section 5 overflowed by 0.45in at 17pt; section 9 by 0.53in at 15pt;\n   section 10 by 0.70in at 16pt; section 11 needed 13pt). */\n.chapter[data-file=\"section-05.md\"] .run:has(+ figure.picture) {\n  font-size: 15.5pt;\n  line-height: 1.45;\n}\n\n.chapter[data-file=\"section-09.md\"] .run:has(+ figure.picture) {\n  font-size: 13pt;\n  line-height: 1.4;\n}\n\n.chapter[data-file=\"section-09.md\"] .run:has(+ figure.picture) p,\n.chapter[data-file=\"section-09.md\"] .run:has(+ figure.picture) blockquote,\n.chapter[data-file=\"section-09.md\"] .run:has(+ figure.picture) ul,\n.chapter[data-file=\"section-09.md\"] .run:has(+ figure.picture) ol {\n  margin-bottom: 0.35em;\n}\n\n.chapter[data-file=\"section-09.md\"] .run:has(+ figure.picture) > :last-child {\n  margin-bottom: 0;\n}\n\n.chapter[data-file=\"section-10.md\"] .run:has(+ figure.picture) {\n  font-size: 14.5pt;\n  line-height: 1.45;\n}\n\n.chapter[data-file=\"section-11.md\"] .run:has(+ figure.picture) {\n  font-size: 13pt;\n  line-height: 1.4;\n}\n\n/* ---------- Picture pages: one page each ---------- */\nfigure.picture {\n  page: picture;\n  box-sizing: border-box;\n  margin: 0;\n  height: 7.7in;\n  width: 100%;\n  display: flex;\n  flex-direction: column;\n  justify-content: center;\n  align-items: center;\n  break-before: page;\n  break-after: page;\n  break-inside: avoid;\n}\n\nfigure.picture img {\n  display: block;\n  max-width: 7.7in;\n  max-height: 7.3in;\n  width: auto;\n  height: auto;\n  object-fit: contain;\n}\n\nfigure.picture.square img,\nfigure.picture.landscape img {\n  width: 7.3in;\n  max-width: 7.7in;\n}\n\nfigure.picture.portrait img {\n  height: 7.3in;\n}\n\nfigure.picture figcaption {\n  font-size: 9pt;\n  font-style: italic;\n  color: #8a8a8a;\n  text-align: center;\n  line-height: 1.3;\n  margin-top: 0.12in;\n  max-width: 7.7in;\n}\n","notes":"As the review asked, the first text run of section 5 is now 15.5pt with line-height 1.45, and that of section 10 is 14.5pt with line-height 1.45. By estimate, each now fits its single 6.85in page with room to spare, so it is vertically centred again opposite its picture. Everything else is unchanged; please confirm on page 16 that the passage ends with the full sentence about Jack, and that page 34 is centred."}
```
```
