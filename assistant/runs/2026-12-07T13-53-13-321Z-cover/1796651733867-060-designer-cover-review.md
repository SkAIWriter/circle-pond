# designer · cover-review

Model: anthropic/claude-opus-5-5

## Brief

(1 picture(s) sent with this brief)

# Task: check the printed cover

The picture sent with this brief is the whole printed cover, bleed included: back on the left, spine in the middle, front on the right. The outer edge is trimmed off.

Check that every word is spelled as given, reads clearly over the art, and sits well; that the spine text runs along the spine, centred; that the front works as a small thumbnail; and that the design and the note are met as far as type can meet them. Report what the next layout of the words can fix as problems. What only the author can settle (the art, the words themselves, the size) goes in forAuthor.

## Earlier reviews of this cover

Stay consistent with them.

- Round 1: fix: Front and back: the web fonts did not load. The title, subtitle and back-cover headline print in a Trebuchet-like fallback rather than Grandstander, and the author name and back body text print in a Helvetica/Arial fallback rather than Nunito. Embed both families locally with @font-face, or make sure they finish loading before printing, so the intended rounded, friendly faces appear. / Front: the title band and the subtitle band do not join cleanly. A step or notch shows at their seam, most clearly at the right edge. The '.front .title:last-of-type' rule matches the title even when a subtitle follows, so the title band is rounded on all four corners. Remove that rule, or limit it to the case with no subtitle (for example '.front .title:not(:has(+ .subtitle))'), or put title and subtitle in one shared band, so they read as a single cream panel. / Back: the text panel is pushed to the left. It has about 0.4 in of space on the outer side and about 1 in toward the spine. Centre it horizontally in the back panel (align-items: center, or margin-inline: auto) so the margins balance. / Back: the closing line breaks with 'idea...' alone on its last line. Balance that paragraph (text-wrap: balance) so the last line does not carry a single word.. Checked: I checked spelling (title, subtitle, author and all three back paragraphs are correct) and legibility over the art (all text sits on cream panels and reads clearly). The barcode box is clear of words. The spine carries no text, as intended. The front title, subtitle and author read well at thumbnail size. The art otherwise matches the design: a round pond, an island with a large tree, and a log from the shore.
- Round 2: fix: Front and back: the web fonts still do not load, and the CSS still relies on the Google Fonts @import. The title, subtitle and back headline print in a regular rounded fallback (Arial Rounded-like) instead of Grandstander's playful forms. The author name prints in a square-ended Verdana-like fallback instead of Nunito. Embed Grandstander (600, 800, italic 500) and Nunito (500, 700, italic 500) locally with @font-face and src: url(...) pointing at bundled font files, or make sure document.fonts.ready resolves before printing, so the intended faces appear.. Checked: I checked spelling (title, subtitle, author and all three back paragraphs are correct) and legibility (all text sits on cream panels and reads clearly). The round 1 fixes are in place: the title and subtitle now read as one joined panel, the back panel is centred with balanced margins (about 0.55 in on each side), and the closing line breaks evenly as 'But the wise old / turtle has an idea...'. The barcode box is clear of words, the spine correctly carries no text, and the front reads well at thumbnail size within the safe area.

## The design, in the author's words

a bird'd eye view of a roughly circular pond with a large island where there's a large tree.  A log joins the shore to the island, two orange and white fish can be seen in the water

## The cover

- The whole cover: 10.489 in × 8.06 in, bleed included (3147 × 2418 px at 300 DPI).
- Front panel (the words' safe area): 4.81 in wide × 7.56 in tall. Back panel: 4.81 in wide × 7.56 in tall.
- The spine is 0.119 in wide, too narrow for words, so it carries none.
- The barcode box on the back: 2 in wide × 1.2 in tall, at the bottom right. Keep it clear of words.

## The words

- Title: Circle Pond
- Subtitle: The tale of Flip and Flirt
- Author: Michael Finley

- Back-cover text: 

At Circle Pond, Flip and Flirt love to laugh and play.

Fin Day is coming soon, when tradition says that the oldest youngsters must grow up and begin to swim as adults.

But the wise old turtle has an idea...

## The CSS it was printed with

```css
@import url('https://fonts.googleapis.com/css2?family=Grandstander:ital,wght@0,600;0,800;1,500&display=block');
@import url('https://fonts.googleapis.com/css2?family=Nunito:ital,wght@0,500;0,700;1,500&display=block');

/* Font stacks: the Google faces first, then rounded system faces so any fallback stays soft and playful. */
:root {
  --display-face: 'Grandstander', 'Arial Rounded MT Bold', 'Varela Round', 'Quicksand', 'Trebuchet MS', sans-serif;
  --text-face: 'Nunito', 'Arial Rounded MT Bold', 'Varela Round', 'Quicksand', 'Trebuchet MS', sans-serif;
}

.cover .art { object-position: center center; }

/* ---------- FRONT ---------- */
.front {
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  align-items: center;
  padding: 0.22in 0.18in 0.28in;
  text-align: center;
}

.front .title {
  box-sizing: border-box;
  width: 100%;
  margin: 0;
  padding: 12pt 12pt 2pt;
  font-family: var(--display-face);
  font-weight: 800;
  font-size: 46pt;
  line-height: 1.05;
  letter-spacing: 0.5pt;
  color: #2f4a1f;
  background: rgba(255, 250, 236, 0.82);
  border-radius: 14pt 14pt 0 0;
  text-shadow: 0 1pt 0 rgba(255,255,255,0.7);
  --fit-min: 30pt;
}

.front .subtitle {
  box-sizing: border-box;
  width: 100%;
  margin: 0;
  padding: 2pt 12pt 12pt;
  font-family: var(--display-face);
  font-style: italic;
  font-weight: 500;
  font-size: 17pt;
  line-height: 1.2;
  color: #b4521e;
  background: rgba(255, 250, 236, 0.82);
  border-radius: 0 0 14pt 14pt;
  --fit-min: 12pt;
}

/* Only when no subtitle follows, round the title band fully */
.front .title:not(:has(+ .subtitle)) { border-radius: 14pt; padding-bottom: 12pt; }

/* Push the author to the bottom */
.front .subtitle + .author,
.front .title + .author { margin-top: auto; }

.front .author {
  margin: 0;
  padding: 6pt 18pt;
  font-family: var(--text-face);
  font-weight: 700;
  font-size: 19pt;
  letter-spacing: 1.5pt;
  color: #2f4a1f;
  background: rgba(255, 250, 236, 0.8);
  border-radius: 20pt;
  max-width: 100%;
  box-sizing: border-box;
  --fit-min: 13pt;
}

/* ---------- BACK ---------- */
.back {
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  align-items: center;
  padding: 0.45in 0.3in 0.3in;
}

.back .back-text {
  box-sizing: border-box;
  width: 88%;
  margin-inline: auto;
  max-height: 4.6in;
  padding: 14pt 16pt;
  background: rgba(255, 250, 236, 0.72);
  border-radius: 12pt;
  font-family: var(--text-face);
  font-weight: 500;
  font-size: 14pt;
  line-height: 1.45;
  color: #2e3a24;
  text-shadow: 0 0 3pt rgba(255, 252, 240, 0.9);
  --fit-min: 10pt;
}

.back .back-text p { margin: 0 0 9pt; text-wrap: pretty; }
.back .back-text p:first-child {
  font-family: var(--display-face);
  font-weight: 600;
  font-size: 1.15em;
  color: #2f4a1f;
}
.back .back-text p:last-child {
  margin-bottom: 0;
  font-style: italic;
  font-weight: 700;
  color: #b4521e;
  text-wrap: balance;
}

/* ---------- SPINE ---------- */
.spine .spine-text { display: none; }

```

## Reply

Rejected (notes: Invalid input: expected string, received array):

```
```json
{"matches":false,"problems":["Front and back: the web fonts still do not load, for the third round running, and the CSS still depends on the two Google Fonts @import lines. The title 'Circle Pond', the subtitle and the back headline print in an Arial Rounded-like fallback instead of Grandstander. The subtitle and the closing back line are a slanted fallback rather than Grandstander Italic 500. The author name and the back body text print in a Verdana-like fallback instead of Nunito. Remove the @import lines. Declare @font-face rules with src: url(...) pointing at font files bundled with the book: Grandstander 600, 800 and italic 500, and Nunito 500, 700 and italic 500. If they cannot be bundled, hold printing until document.fonts.ready resolves and check that document.fonts.check('800 46pt Grandstander') returns true."],"forAuthor":["The design asks for two orange and white fish in the water. The art shows four koi: one leaping near the centre and three swimming along the right and bottom of the pond. If exactly two matters to the story, the art needs changing."],"notes":["I checked spelling: the title, subtitle, author and all three back paragraphs are correct. All text reads clearly on its cream panels. The title and subtitle form one joined panel. The back panel is centred with balanced side margins, and the closing line breaks evenly as 'But the wise old / turtle has an idea...'. The barcode box is clear of words. The spine correctly carries no text. The front reads well as a thumbnail and stays within the safe area. Only the font loading is left to fix."]}
```
```

Asked again:

```json
```json
{"matches":false,"problems":["Front and back: the web fonts still do not load, for the third round running, and the CSS still depends on the two Google Fonts @import lines. The title 'Circle Pond', the subtitle and the back headline print in an Arial Rounded-like fallback instead of Grandstander. The subtitle and the closing back line are a slanted fallback rather than Grandstander Italic 500. The author name and the back body text print in a Verdana-like fallback instead of Nunito. Remove the @import lines. Declare @font-face rules with src: url(...) pointing at font files bundled with the book: Grandstander 600, 800 and italic 500, and Nunito 500, 700 and italic 500. If they cannot be bundled, hold printing until document.fonts.ready resolves and check that document.fonts.check('800 46pt Grandstander') returns true."],"forAuthor":["The design asks for two orange and white fish in the water. The art shows four koi: one leaping near the centre and three swimming along the right and bottom of the pond. If exactly two matters to the story, the art needs changing."],"notes":"I checked spelling: the title, subtitle, author and all three back paragraphs are correct. All text reads clearly on its cream panels. The title and subtitle form one joined panel. The back panel is centred with balanced side margins, and the closing line breaks evenly as 'But the wise old / turtle has an idea...'. The barcode box is clear of words. The spine correctly carries no text. The front reads well as a thumbnail and stays within the safe area. Only the font loading is left to fix."}
```
```
