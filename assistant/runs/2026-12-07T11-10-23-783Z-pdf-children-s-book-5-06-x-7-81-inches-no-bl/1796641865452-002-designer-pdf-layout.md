# designer · pdf-layout

Model: anthropic/claude-opus-5-5

## Brief

# Task: lay out this book as a PDF

Write the complete CSS for the book, following the profile and every note from the author.

## The profile: "children's book - 5.06 x 7.81 inches no bleed"

PDF upload to kindle direct publishing for 5.06 inches by 7.81 inches with no bleed

images on left page at each chapter start centered vertically and horisontally.  Right facing page text centered vertically and right justified.  additional pages of each chapter centered sequentially.  blank pages between chapters if needed.  page numbers on text pages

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

## Reply

```json
```json
{"css":"@import url('https://fonts.googleapis.com/css2?family=Andika:ital,wght@0,400;0,700;1,400;1,700&display=swap');\n\n/* Trim 5.06in x 7.81in, no bleed. Content area: 3.96in x 6.51in. */\n@page {\n  size: 5.06in 7.81in;\n  margin: 0.6in 0.5in 0.7in 0.6in;\n}\n@page :right {\n  margin-left: 0.6in;   /* inside (gutter) */\n  margin-right: 0.5in;  /* outside */\n}\n@page :left {\n  margin-left: 0.5in;   /* outside */\n  margin-right: 0.6in;  /* inside (gutter) */\n}\n\n/* Page numbers only on text pages */\n@page text {\n  @bottom-center {\n    content: counter(page);\n    font-family: 'Andika', 'Trebuchet MS', sans-serif;\n    font-size: 10pt;\n    color: #444;\n    vertical-align: middle;\n  }\n}\n@page text:blank {\n  @bottom-center { content: none; }\n}\n@page picture {\n  @bottom-center { content: none; }\n}\n@page title {\n  @bottom-center { content: none; }\n}\n@page :blank {\n  @bottom-center { content: none; }\n}\n\nhtml, body {\n  margin: 0;\n  padding: 0;\n}\nbody {\n  font-family: 'Andika', 'Trebuchet MS', sans-serif;\n  color: #1a1a1a;\n  -webkit-print-color-adjust: exact;\n  print-color-adjust: exact;\n}\n*, *::before, *::after { box-sizing: border-box; }\n\n/* Title page: a right-hand page, everything centred */\n.title-page {\n  page: title;\n  height: 6.51in;\n  display: flex;\n  flex-direction: column;\n  justify-content: center;\n  align-items: center;\n  text-align: center;\n  break-after: page;\n}\n.book-title {\n  font-size: 30pt;\n  font-weight: 700;\n  line-height: 1.15;\n  margin: 0 0 0.4in 0;\n}\n.book-format {\n  font-size: 11pt;\n  font-style: italic;\n  margin: 0 0 0.15in 0;\n}\n.book-version {\n  font-size: 10pt;\n  color: #555;\n  margin: 0;\n}\n\n/* Chapters flow; the pages are made by the runs and pictures */\n.chapter {\n  margin: 0;\n  padding: 0;\n}\n\n/* Text: always on a right-hand page, one page per run,\n   centred vertically, aligned to the right. */\n.run {\n  page: text;\n  break-before: right;\n  break-after: page;\n  height: 6.51in;\n  width: 100%;\n  display: flex;\n  flex-direction: column;\n  justify-content: center;\n  text-align: right;\n  font-size: 15pt;\n  --fit-min: 11.5pt;\n  line-height: 1.45;\n  hyphens: none;\n}\n.run > :first-child { margin-top: 0; }\n.run > :last-child { margin-bottom: 0; }\n.run p {\n  margin: 0 0 0.6em 0;\n  widows: 2;\n  orphans: 2;\n}\n.run h1, .run h2, .run h3, .run h4, .run h5, .run h6 {\n  font-weight: 700;\n  line-height: 1.2;\n  margin: 0 0 0.7em 0;\n  break-after: avoid;\n}\n.run h1 { font-size: 1.6em; }\n.run h2 { font-size: 1.35em; }\n.run h3 { font-size: 1.2em; }\n.run h4, .run h5, .run h6 { font-size: 1.05em; }\n.run blockquote {\n  margin: 0 0 0.6em 0;\n  padding: 0 0.8em 0 0;\n  border-right: 0.12em solid #999;\n  font-style: italic;\n}\n.run ul, .run ol {\n  margin: 0 0 0.6em 0;\n  padding: 0;\n  list-style-position: inside;\n}\n.run li { margin: 0 0 0.25em 0; }\n.run hr {\n  border: none;\n  border-top: 0.06em solid #999;\n  width: 30%;\n  margin: 0.8em 0 0.8em auto;\n}\n.run em { font-style: italic; }\n.run strong { font-weight: 700; }\n\n/* Pictures: always on a left-hand page, centred both ways */\nfigure.picture {\n  page: picture;\n  break-before: left;\n  break-after: page;\n  break-inside: avoid;\n  height: 6.51in;\n  width: 100%;\n  margin: 0;\n  padding: 0;\n  display: flex;\n  flex-direction: column;\n  justify-content: center;\n  align-items: center;\n}\nfigure.picture img {\n  display: block;\n  max-width: 100%;\n  max-height: 6.1in;\n  width: auto;\n  height: auto;\n  object-fit: contain;\n  margin: 0 auto;\n}\nfigure.picture figcaption {\n  margin-top: 0.12in;\n  font-size: 9pt;\n  font-style: italic;\n  line-height: 1.25;\n  text-align: center;\n  color: #444;\n  max-width: 100%;\n}\n","notes":"One conflict needs your decision. The book's HTML places each picture after the text it illustrates, so a picture can't come before its chapter's text unless the content is reordered, which I won't do. As built, every picture sits alone on a left page and every text run alone on a right page, with blank pages added where needed. Each picture therefore faces the text that follows it, not the text that opens its chapter. If you want the picture to open each chapter, the pictures need to move ahead of the text in the draft.\n\nWhere the profile left things open, I chose:\n- \"Right justified\" read as flush-right text.\n- Andika at 15pt, allowed to shrink to 11.5pt so each run fits its single centred page.\n- Inside margins of 0.6in and outside margins of 0.5in, above KDP minimums.\n- Page numbers centred at the bottom of text pages only.\n- Captions kept, small and centred under each picture."}
```
```
