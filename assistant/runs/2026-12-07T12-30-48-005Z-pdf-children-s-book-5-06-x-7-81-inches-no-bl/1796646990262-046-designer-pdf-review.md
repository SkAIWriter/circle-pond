# designer · pdf-review

Model: anthropic/claude-opus-5-5

## Brief

(43 picture(s) sent with this brief)

# Task: check the printed PDF against the profile

The PDF has 43 pages. The pictures sent with this brief are pages 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, in that order.

Check every point of the profile and every note from the author that these pages show. Report what a layout can fix as problems, naming the pages. Report only what you can see.

When two points of the profile pull against each other on these pages (for example, large type and the words fitting one page), or the fault is in the book itself (a picture, the words), the layout cannot settle it: put it in forAuthor, not problems. The author decides, and the next build follows.

## Earlier reviews of this build

Stay consistent with them: don't send back what an earlier review accepted unless the profile or a note requires it.

- Round 1 (The profile’s last layout): fix: Chrome ignored break-before: left and right, so no blank pages were added. The pictures on pages 5, 11, 17, 23, 29, 33 and 39 print on right-hand (odd) pages, and their opening text pages (6, 12, 18, 24, 30, 34, 40) print on left-hand pages. This breaks the picture-left, text-right spread for chapters 2, 4, 6, 8, 10, 11 and 13. Do not rely on left/right breaks. Count the pages each chapter takes and insert an explicit blank page (a fixed 6.71in-high empty block with no page number) wherever needed. That way every chapter picture falls on an even page with its first text page on the following odd page. For example: picture 2, text 3–4, blank 5, picture 6, and so on. / Text is not centred vertically on the text pages. A run longer than one page flows from the top, and the min-height flex centring does not apply page by page. This leaves the text top-aligned with large empty space below on pages 3, 4, 6, 7, 9, 10, 12, 13, 15, 16, 18, 19, 21, 22, 24, 25, 27, 28, 30, 31, 32, 34, 35, 37, 38, 40 and 41. Only page 43 is centred. Split each run into explicit page blocks, each a fixed 6.71in high and centred with flex. Spread the paragraphs evenly across them rather than filling the first page and leaving a line or two on the last. Pages 22 and 32 hold only one or two short paragraphs. Each continuation page should also be centred vertically, as the profile asks.; for the author: Page 4 reads "Thats fine for the small fish", which is missing its apostrophe. Page 34 has "Circle pond" in lower case where the rest of the book uses "Circle Pond". These are in the words, not the layout.. Checked: I checked trim and margins, picture placement and centring, spread sides, text alignment (flush left per the note, which overrides the profile's right-justify), vertical centring, page numbers (present on text pages only, which is correct), splitting of long runs, and the blank pages between chapters. Spread sides and vertical centring fail. The rest matches.
- Round 2 (Fixing what the review found): fix: Text overflows onto an unplanned third page on pages 5, 41, 45 and 49. Each of these pages holds only one to three short lines, set at the top of the page, with a page number in a different (fallback) font. The single 13.4in flex box that is meant to span two pages does not split cleanly in Chrome. Drop that box. Instead, split each chapter's text into explicit page blocks, one per page. Each block should be a fixed 6.71in high, use page: text, and have break-before: page. Choose the number of blocks from the text length, and share the paragraphs evenly between them so no page holds just a line or two. Then add the no-number 6.71in spacer page only when a chapter has an even number of text pages. This keeps every picture on an even (left) page and its first text page on the next odd (right) page, as the current parity already does: pictures on 2, 6, 10 … 54. / Text is not centred vertically on the page; the auto margins spread the paragraphs from top to bottom instead. On pages 3, 4, 11, 12, 15, 16, 23, 24, 27, 28, 47, 48, 51, 52, 55 and 56 there are very large gaps between paragraphs. On page 55, for example, two paragraphs sit far apart, and on page 28 six short lines are strung down the whole page. On page 4 the text starts at the top and leaves the bottom third empty. On pages 31, 32, 35, 36, 39, 40, 43 and 44 the same layout gives tight spacing instead, so paragraph spacing differs from chapter to chapter. On each page block, use justify-content: center with normal fixed paragraph spacing (about 0.6em) and no auto margins. Each page's text should then sit as one centred group, as the profile asks for the first text page and for every continuation page.; for the author: In the words, not the layout: page 4 still reads "Thats fine for the small fish", which is missing its apostrophe. Page 43 has "Circle pond" and page 44 has "Fin day" in lower case, where the rest of the book uses "Circle Pond" and "Fin Day". The captions on pages 10 and 18 also say "Fin day".. Checked: I checked trim and margins, picture pages (full page, centred, no number), even/odd spread sides, left-justified text (per the note), vertical centring, splitting of long runs, page numbers (text pages only), and the blank spacer pages. Spread sides now work: every picture is on an even page and its text starts on the following odd page. Vertical centring, the even spreading of paragraphs, and overflow onto stray third pages still fail.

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
{"matches": false, "problems": ["The spreads are broken again, because this CSS still uses break-before: left / right, which Chrome ignores. No blank pages were added, so the pictures for chapters 2, 4, 6, 8, 10, 12 and 14 print on right-hand (odd) pages 5, 11, 17, 23, 29, 35 and 41. Their text starts on left-hand pages 6, 12, 18, 24, 30, 36 and 42. Remove every left/right break. Insert an explicit unnumbered blank page (a fixed 6.71in-high empty block with break-before: page) after any chapter whose text takes an even number of pages. This puts every picture on an even page and its first text page on the next odd page: picture 2, text 3–4, blank 5, picture 6, text 7–8, blank 9, and so on.", "The 13.4in two-page flex box that round 2 asked you to drop is still there, and it still does not split cleanly. On page 7, the paragraph 'Every coming fish has a going fish partner…' spills to the top of the page, a large empty gap follows, and the rest of the text sits below it. Replace .run with explicit page blocks, one per page. Give each block a fixed height of 6.71in, page: text, break-before: page, display: flex, flex-direction: column and justify-content: center, with no auto margins. Share the paragraphs evenly between a chapter's blocks.", "Text is not centred vertically on the page, and its position changes from page to page. It sits high, with a deep empty band below, on pages 3, 6, 9, 12, 15, 18, 21, 24, 27, 30, 31, 33, 34, 36, 39 and 42. It sits low, with a deep empty band above, on pages 40 and 43. The fixed-height centred page blocks above should fix this. Keep paragraph spacing fixed at about 0.6em, so each page's text is one group centred between the top and bottom margins.", "The page-number font is inconsistent. On the first text page of most chapters (for example pages 3, 6, 9, 12, 18, 21, 24, 30, 33, 36, 39 and 42), the number prints in a serif fallback font. On the following pages (for example 4, 7, 10, 16, 19, 22, 28, 31, 34, 37, 40 and 43), it prints in the sans text face. Set font-family on the @bottom-center margin box of every text page the same way, so all page numbers use Andika, or the same fallback, throughout."], "forAuthor": ["These are in the words, not the layout. Page 4 reads 'Thats fine for the small fish', which is missing its apostrophe. Page 33 has 'Circle pond' and page 34 has 'Fin day' in lower case, where the rest of the book uses 'Circle Pond' and 'Fin Day'. The captions on pages 8 and 14 also say 'Fin day'."], "notes": "I checked the trim and margins (inside and outside alternate correctly), the picture pages (full page, centred both ways, no page number), which side each spread falls on, flush-left text (per the author's note), vertical centring, the splitting of long runs, page numbers, and the blank pages between chapters. The picture pages and flush-left text match. Spread sides, blank pages, vertical centring, the clean splitting of runs, and the page-number font fail."}
```
```
