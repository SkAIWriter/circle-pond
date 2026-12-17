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
- section-01.md: text of 868 characters, square picture
- section-02.md: text of 620 characters, portrait picture, text of 427 characters
- section-03.md: text of 247 characters, portrait picture, text of 565 characters
- section-04.md: text of 120 characters, portrait picture, text of 799 characters
- section-05.md: text of 734 characters, portrait picture, text of 201 characters
- section-06.md: text of 725 characters, portrait picture, text of 102 characters
- section-07.md: text of 384 characters, portrait picture, text of 115 characters
- section-08.md: text of 593 characters, portrait picture, text of 251 characters
- section-09.md: text of 871 characters, portrait picture
- section-10.md: text of 769 characters, portrait picture, text of 261 characters
- section-11.md: text of 1166 characters, portrait picture, text of 64 characters
- section-12.md: text of 749 characters, portrait picture, text of 216 characters
- section-13.md: text of 528 characters, portrait picture, text of 300 characters
- section-14.md: text of 349 characters, square picture

## Reply

```json
```json
{"css":"@import url('https://fonts.googleapis.com/css2?family=Nunito:ital,wght@0,400;0,600;0,700;1,400&display=swap');\n\n/* ---------- Pages: 8.5in square ---------- */\n@page {\n  size: 8.5in 8.5in;\n  margin: 0.75in 0.75in 0.9in 0.75in; /* content box: 7in wide x 6.85in high */\n  @bottom-center {\n    content: counter(page);\n    font-family: 'Nunito', 'Trebuchet MS', sans-serif;\n    font-size: 9pt;\n    color: #8a8a8a;\n    vertical-align: middle;\n  }\n}\n\n@page title {\n  margin: 0.75in; /* content height 7in */\n  @bottom-center { content: none; }\n}\n\n@page picture {\n  margin: 0.4in; /* content box 7.7in x 7.7in */\n  @bottom-center { content: none; }\n}\n\nhtml, body {\n  margin: 0;\n  padding: 0;\n}\n\nbody {\n  font-family: 'Nunito', 'Trebuchet MS', 'Verdana', sans-serif;\n  font-size: 17pt;\n  line-height: 1.55;\n  color: #2b2b2b;\n  -webkit-print-color-adjust: exact;\n  print-color-adjust: exact;\n}\n\n/* ---------- Title page ---------- */\n.title-page {\n  page: title;\n  height: 7in;\n  display: flex;\n  flex-direction: column;\n  justify-content: center;\n  align-items: center;\n  text-align: center;\n  break-after: page;\n}\n\n.book-title {\n  font-size: 44pt;\n  font-weight: 700;\n  line-height: 1.15;\n  margin: 0 0 0.35in 0;\n  letter-spacing: 0.01em;\n}\n\n.book-format {\n  font-size: 13pt;\n  font-style: italic;\n  color: #666;\n  margin: 0 0 0.15in 0;\n}\n\n.book-version {\n  font-size: 10pt;\n  color: #999;\n  margin: 0;\n}\n\n/* ---------- Chapters ---------- */\n.chapter {\n  break-before: page;\n}\n\n/* ---------- Text pages ---------- */\n.run {\n  box-sizing: border-box;\n  height: 6.85in;\n  display: flex;\n  flex-direction: column;\n  justify-content: center;\n  break-before: page;\n  break-inside: avoid;\n}\n\n/* Words that go with a picture sit on the left page, facing it */\n.run:has(+ figure.picture) {\n  break-before: left;\n}\n\n.run p {\n  margin: 0 0 0.5em 0;\n  text-indent: 0;\n  widows: 2;\n  orphans: 2;\n}\n\n.run > :last-child {\n  margin-bottom: 0;\n}\n\n/* Chapter titles: small and quiet */\n.run h1, .run h2, .run h3, .run h4, .run h5, .run h6 {\n  font-size: 10.5pt;\n  font-weight: 600;\n  text-transform: uppercase;\n  letter-spacing: 0.14em;\n  color: #9a9a9a;\n  line-height: 1.3;\n  margin: 0 0 1.4em 0;\n  break-after: avoid;\n}\n\n.run blockquote {\n  margin: 0 0 0.5em 0;\n  padding-left: 0.8em;\n  border-left: 3px solid #d8d8d8;\n  font-style: italic;\n}\n\n.run ul, .run ol {\n  margin: 0 0 0.5em 0;\n  padding-left: 1.3em;\n}\n\n.run hr {\n  border: none;\n  text-align: center;\n  margin: 0.4em 0 0.9em 0;\n}\n.run hr::after {\n  content: '\\2022  \\2022  \\2022';\n  color: #b0b0b0;\n  font-size: 12pt;\n  letter-spacing: 0.3em;\n}\n\n.run em { font-style: italic; }\n.run strong { font-weight: 700; }\n\n/* The longest page (section 11, 1166 characters) gets slightly smaller type so it fits on one page */\n.chapter[data-file=\"section-11.md\"] .run:has(+ figure.picture) {\n  font-size: 14.5pt;\n  line-height: 1.5;\n}\n\n/* ---------- Picture pages ---------- */\nfigure.picture {\n  page: picture;\n  box-sizing: border-box;\n  margin: 0;\n  height: 7.7in;\n  width: 100%;\n  display: flex;\n  flex-direction: column;\n  justify-content: center;\n  align-items: center;\n  break-before: right;\n  break-after: page;\n  break-inside: avoid;\n}\n\nfigure.picture img {\n  display: block;\n  max-width: 7.7in;\n  max-height: 7.3in;\n  width: auto;\n  height: auto;\n  object-fit: contain;\n}\n\nfigure.picture.square img,\nfigure.picture.landscape img {\n  width: 7.3in;\n  max-width: 7.7in;\n}\n\nfigure.picture.portrait img {\n  height: 7.3in;\n}\n\nfigure.picture figcaption {\n  font-size: 9pt;\n  font-style: italic;\n  color: #8a8a8a;\n  text-align: center;\n  line-height: 1.3;\n  margin-top: 0.12in;\n  max-width: 7.7in;\n}\n","notes":"Text pages sit on the left and their picture on the facing right page, so every spread pairs words with a picture. Where a chapter ends with text and the next chapter starts on a left page, the right page between them is left blank. Pictures get a nearly full-bleed page with 0.4in margins and keep their small captions beneath. Text is set in 17pt Nunito, except section 11's long page, which uses 14.5pt so it still fits on one page. Text pages are a fixed 6.85in tall with the words centred vertically, and page numbers appear only on text pages."}
```
```
