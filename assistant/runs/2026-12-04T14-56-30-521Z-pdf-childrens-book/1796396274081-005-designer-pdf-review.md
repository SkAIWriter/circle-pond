# designer · pdf-review

Model: anthropic/claude-opus-5-5

## Brief

(40 picture(s) sent with this brief)

# Task: check the printed PDF against the profile

The PDF has 40 pages. The pictures sent with this brief are pages 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, in that order.

Check every point of the profile and every note from the author that these pages show. Report what is wrong as instructions for the next layout, naming the pages. Report only what you can see.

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

/* ---------- Title page ---------- */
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

/* ---------- Chapters ---------- */
.chapter {
  break-before: page;
}

/* ---------- Text pages ---------- */
.run {
  box-sizing: border-box;
  height: 6.85in;
  display: flex;
  flex-direction: column;
  justify-content: center;
  break-before: page;
  break-inside: avoid;
}

/* Words that go with a picture sit on the left page, facing it */
.run:has(+ figure.picture) {
  break-before: left;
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

/* The longest page (section 11, 1166 characters) gets slightly smaller type so it fits on one page */
.chapter[data-file="section-11.md"] .run:has(+ figure.picture) {
  font-size: 14.5pt;
  line-height: 1.5;
}

/* ---------- Picture pages ---------- */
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
  break-before: right;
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

## Measured while printing

These boxes are too small for their content:
- section.chapter[data-file="section-09.md"] > div.run: its content is 1.18 in taller than its box, so text is cut off or spills over. Make that box fit its content, for example by letting it grow onto another page.

## Reply

```json
```json
{"matches":false,"problems":["Pages 24–26: the section-09 text overflows its fixed 6.85in box, as the print measurement reported. It starts at the bottom of page 24 under the end of section 8, so chapter 9 does not begin on a new page. It runs over page 25 and then prints underneath the picture on page 26 ('Going. Sam…', '\"Jack with…'). Give the section-09 run (871 characters, no facing picture) min-height instead of a fixed height, with break-inside: auto, so it flows onto a second text page. Keep break-before: page on the chapter so it starts on a fresh page after page 24's section-08 text.","Pages 26–27: the first line of section 10 ('Scrape. Scrape. Scoop. There was an odd noise…') is cut in half across the foot of page 26 and the top of page 27. Start section 10 cleanly on its own page.","Pages 27–28: the section-10 first run (769 characters) overflows its box. Its last line ('A big fish w… …ish!') prints behind the top of the picture on page 28. Make this run fit one page, for example with a slightly smaller size like the section-11 override. Alternatively, let the overflow continue on a separate text page before the facing page, so nothing reaches the picture page.","Pages 29–30: the first line of section 11 ('When the turtle scooped out one last lump of mud…') is cut across the foot of page 29 and the top of page 30. Section 11 must start cleanly on a new page.","Pages 30–31: the section-11 first run (1166 characters) still overflows at 14.5pt. Its last line ('Flip went arc…') prints behind the top-left of the picture on page 31. Reduce that run's size further, or split it so the page facing the picture holds only what fits. No text may print on a picture page.","Pages 7–8, 13–14, 19–20, 25–26, 33–34 and 39–40: the words for a picture sit on an odd (right) page and the picture falls on the following even (left) page. In a two-page view they are therefore not a spread. Chrome is not honouring break-before: left/right here. Instead, insert an explicit blank page before any text run that faces a picture whenever that run would otherwise land on an odd page, so the text is always on the even page and its picture on the odd page that faces it. Correctly paired spreads (2–3, 4–5, 10–11, 16–17, 22–23, 36–37) must stay as they are."],"notes":"Checked the square 8.5in size, the title page, that each picture is alone on its page, large and centred, and that text pages are vertically centred in large, generously spaced type with no indents. Also checked that page numbers appear only on text pages, that chapters start on new pages, and that every text run faces its picture. Overflowing runs in sections 9–11 cut lines and print over pictures, and six of the text-and-picture pairs do not fall on the same spread."}
```
```
