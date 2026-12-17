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
- can you remove the style notes and version number from the first page?

## Notes from the author for this build (they outrank the profile; the last is the newest)

- can you remove the style notes and version number from the first page?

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
break-before / break-after / break-inside with page and avoid, and widows and orphans.
Chrome ignores break-before / break-after: left and right (it adds no blank page), so never use them: use --page-side below.
Pages are printed in reading order, one PDF page each; a two-page view in a PDF viewer shows facing pages.
To fill a page exactly (for example to centre something vertically), give the element the page's content height
(the page height minus its top and bottom margins) and use flexbox. Fonts: system fonts, or Google Fonts through @import.

The printer does three things CSS can't. Each works on any chapter, whatever its length or language:

Text too long for one page: give the box a fixed page height and set --split: paragraphs on it (for example
`.run { height: 6.7in; break-before: page; display: flex; flex-direction: column; justify-content: center; --split: paragraphs; }`).
The printer moves whole paragraphs into copies of the box placed after it, as many as needed and shared out evenly, and never
ends a copy with a heading. Each copy has the box's classes, so each page is its own box: centred, numbered and sized by your
rule. Copies after the first have the attribute data-continued. Never split text by counting paragraphs in CSS (:nth-child),
and never make a box taller than one page to hold several pages of text: Chrome cannot centre or split such a box page by page.

A box that must start on a left or right page: set --page-side: left (or right) on it. The printer starts it on a new page,
prints, sees where it lands and puts a blank page before it when it is on the wrong side. Page 1 is a right-hand page.
A blank page is a div.blank-page on the named page "blank": style it with @page blank (for example no page number).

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

## The current CSS

Change what the notes and the review ask; keep what works.

```css
@import url('https://fonts.googleapis.com/css2?family=Andika:ital,wght@0,400;0,700;1,400;1,700&display=swap');

/* Trim 5.06in x 7.81in, no bleed (KDP).
   Margins: top 0.45in, bottom 0.65in, inside 0.5in, outside 0.35in,
   all above KDP's minimums (inside 0.375in, outside 0.25in).
   Content area: 4.21in wide x 6.71in high (7.81 - 0.45 - 0.65).
   Boxes are 6.7in high, a hair under the content height, so rounding
   never spills onto another page.

   Page plan:
   - Page 1 is the title page (right).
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

/* Title page: page 1, everything centred */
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

## Earlier rounds of this build

Keep what earlier rounds fixed: a later fix must not undo an earlier one.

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

## Reply

```json
```json
{"css":"@import url('https://fonts.googleapis.com/css2?family=Andika:ital,wght@0,400;0,700;1,400;1,700&display=swap');\n\n/* Trim 5.06in x 7.81in, no bleed (KDP).\n   Margins: top 0.45in, bottom 0.65in, inside 0.5in, outside 0.35in,\n   all above KDP's minimums (inside 0.375in, outside 0.25in).\n   Content area: 4.21in wide x 6.71in high (7.81 - 0.45 - 0.65).\n   Boxes are 6.7in high, a hair under the content height, so rounding\n   never spills onto another page.\n\n   Page plan:\n   - Page 1 is the title page (right). It shows only the title.\n   - Every picture starts on a left page (--page-side: left).\n   - Every text run starts on the facing right page (--page-side: right).\n     The printer adds an unnumbered blank page wherever one is needed.\n   - A run is one page box. If its text is too long, the printer splits\n     it by whole paragraphs into further page boxes (--split), each\n     centred on its own page and numbered. Those continuation pages\n     follow straight on, with no side forcing. */\n@page {\n  size: 5.06in 7.81in;\n  margin: 0.45in 0.35in 0.65in 0.5in;\n}\n@page :right {\n  margin-left: 0.5in;    /* inside (gutter) */\n  margin-right: 0.35in;  /* outside */\n}\n@page :left {\n  margin-left: 0.35in;   /* outside */\n  margin-right: 0.5in;   /* inside (gutter) */\n}\n\n/* Page numbers only on text pages */\n@page text {\n  @bottom-center {\n    content: counter(page);\n    font-family: 'Andika', 'Trebuchet MS', sans-serif;\n    font-size: 10pt;\n    color: #444;\n    vertical-align: middle;\n  }\n}\n@page picture { @bottom-center { content: none; } }\n@page title { @bottom-center { content: none; } }\n@page blank { @bottom-center { content: none; } }\n\nhtml, body {\n  margin: 0;\n  padding: 0;\n}\nbody {\n  font-family: 'Andika', 'Trebuchet MS', sans-serif;\n  color: #1a1a1a;\n  -webkit-print-color-adjust: exact;\n  print-color-adjust: exact;\n}\n*, *::before, *::after { box-sizing: border-box; }\n\n/* Blank pages inserted by the printer: empty, unnumbered */\n.blank-page {\n  page: blank;\n  height: 6.7in;\n  margin: 0;\n  padding: 0;\n}\n\n/* Title page: page 1, title only, centred */\n.title-page {\n  page: title;\n  height: 6.7in;\n  display: flex;\n  flex-direction: column;\n  justify-content: center;\n  align-items: center;\n  text-align: center;\n  break-after: page;\n}\n.book-title {\n  font-size: 30pt;\n  font-weight: 700;\n  line-height: 1.15;\n  margin: 0;\n}\n/* Author's note: no style notes or version number on the first page */\n.book-format,\n.book-version {\n  display: none;\n}\n\n.chapter {\n  margin: 0;\n  padding: 0;\n}\n\n/* Pictures: one full page on a left page, centred both ways, no number */\nfigure.picture {\n  page: picture;\n  --page-side: left;\n  break-after: page;\n  break-inside: avoid;\n  height: 6.7in;\n  width: 100%;\n  margin: 0;\n  padding: 0;\n  display: flex;\n  flex-direction: column;\n  justify-content: center;\n  align-items: center;\n  overflow: hidden;\n}\nfigure.picture img {\n  display: block;\n  max-width: 100%;\n  max-height: 6.2in;\n  width: auto;\n  height: auto;\n  object-fit: contain;\n  margin: 0 auto;\n}\nfigure.picture figcaption {\n  margin-top: 0.12in;\n  font-size: 9pt;\n  font-style: italic;\n  line-height: 1.25;\n  text-align: center;\n  color: #444;\n  max-width: 100%;\n}\n\n/* Text runs: one page box each, starting on a right page, text centred\n   vertically and set flush left (author's note). Long runs are split by\n   the printer into further one-page boxes by whole paragraphs. If a page\n   still overflows, the printer shrinks its type, never below 12pt. */\n.run {\n  page: text;\n  --page-side: right;\n  --split: paragraphs;\n  --fit-min: 12pt;\n  break-after: page;\n  break-inside: avoid;\n  display: flex;\n  flex-direction: column;\n  justify-content: center;\n  height: 6.7in;\n  width: 100%;\n  margin: 0;\n  padding: 0;\n  overflow: hidden;\n  font-size: 14pt;\n  line-height: 1.4;\n  text-align: left;\n  hyphens: none;\n  orphans: 2;\n  widows: 2;\n}\n/* Continuation pages of a long run follow straight on: new page,\n   no side forcing, so no blank page splits a chapter's text. */\n.run[data-continued] {\n  --page-side: initial;\n  break-before: page;\n}\n\n/* Fixed spacing between blocks; the group is centred on its page */\n.run > * {\n  flex: 0 0 auto;\n  margin: 0;\n  break-inside: avoid;\n  text-align: left;\n}\n.run > * + * { margin-top: 0.6em; }\n\n/* Headings stay with the text that follows them */\n.run h1, .run h2, .run h3, .run h4, .run h5, .run h6 {\n  font-weight: 700;\n  line-height: 1.2;\n  text-align: left;\n  break-after: avoid;\n  break-inside: avoid;\n}\n.run h1 { font-size: 1.6em; margin-bottom: 0.2em; }\n.run h2 { font-size: 1.35em; }\n.run h3 { font-size: 1.2em; }\n.run h4, .run h5, .run h6 { font-size: 1.05em; }\n\n.run p { break-inside: avoid; }\n\n.run > blockquote {\n  padding: 0 0 0 0.8em;\n  border-left: 0.12em solid #999;\n  font-style: italic;\n}\n.run blockquote p { margin: 0 0 0.5em 0; }\n.run blockquote p:last-child { margin-bottom: 0; }\n.run > ul, .run > ol {\n  padding: 0;\n  list-style-position: inside;\n}\n.run li { margin: 0 0 0.2em 0; break-inside: avoid; }\n\n/* A scene break is a small visible ornament */\n.run > hr {\n  border: 0;\n  height: auto;\n  overflow: visible;\n  color: #999;\n  font-size: 0.9em;\n  line-height: 1;\n  text-align: left;\n}\n.run > hr::before {\n  content: '\\2042';\n  display: block;\n}\n.run em { font-style: italic; }\n.run strong { font-weight: 700; }\n","notes":"The author's newest note asks to remove the style notes and version number from the first page. I hid the format line (.book-format) and the version line (.book-version), so the title page shows only the centred title. I also dropped the title's bottom margin so it sits truly centred. Everything else is unchanged from the matched round-2 layout: picture-left and text-right spreads, flush-left text centred vertically, paragraph splitting, blank pages and page numbers."}
```
```
