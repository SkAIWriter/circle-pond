# designer · cover-layout

Model: anthropic/claude-opus-5-5

## Brief

(1 picture(s) sent with this brief)

# Task: set the words on this book cover

Write the CSS for the cover’s words, following the design and the author’s note. The picture sent with this brief is the cover art, the whole wraparound: back on the left, spine, front on the right. Place and colour the words so they read clearly over it and suit it.

The HTML you style (the art and the panels are placed already; your CSS styles the words):

<div class="cover">                 the whole cover, bleed included
  <img class="art">                 the painted art, filling the cover (object-fit: cover; you may set object-position)
  <section class="back">            the back cover's safe area
    <div class="back-text"><p>…</p>…</div>        the back-cover text, when there is any
  </section>
  <section class="spine">           the spine's safe area
    <div class="spine-text">…</div>               the spine words, only when the spine is wide enough
  </section>
  <section class="front">           the front cover's safe area
    <h1 class="title">…</h1> <p class="subtitle">…</p> <p class="author">…</p>   (empty ones are left out)
  </section>
  <div class="barcode-area"></div>  the printer's barcode box on the back, when it is kept clear
</div>

The cover, the art, the panels and the barcode box have fixed positions and sizes; rules that move or resize them are overridden.
Inside a panel you decide everything: display (flex or grid), alignment, spacing, padding, fonts, sizes, colours,
text shadows, a tinted band behind text so it reads over the art. Every word must stay inside its panel and off the
barcode box: words outside are measured and fail the round.
Spine text runs along the spine: rotate it (writing-mode: vertical-rl reads top to bottom, the English-language
convention; use the book's own convention for other languages) and keep it centred across the spine's width.
Fonts: system fonts, or Google Fonts through @import at the top of your CSS. Sizes in pt.
Text that may not fit its box: set --fit-min on the box; the printer shrinks its type, never below that size, until it fits.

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

## The current CSS

Change what the note and the review ask; keep what works.

```css
@import url('https://fonts.googleapis.com/css2?family=Grandstander:ital,wght@0,600;0,800;1,500&family=Nunito:ital,wght@0,500;0,700;1,500&display=swap');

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
  font-family: 'Grandstander', 'Trebuchet MS', sans-serif;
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
  font-family: 'Grandstander', 'Trebuchet MS', sans-serif;
  font-style: italic;
  font-weight: 500;
  font-size: 17pt;
  line-height: 1.2;
  color: #b4521e;
  background: rgba(255, 250, 236, 0.82);
  border-radius: 0 0 14pt 14pt;
  --fit-min: 12pt;
}

/* When there is no subtitle, round the title band fully */
.front .title:last-of-type,
.front .title:only-child { border-radius: 14pt; padding-bottom: 12pt; }

/* Push the author to the bottom */
.front .subtitle + .author,
.front .title + .author { margin-top: auto; }

.front .author {
  margin: 0;
  padding: 6pt 18pt;
  font-family: 'Nunito', 'Helvetica Neue', Arial, sans-serif;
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
  align-items: flex-start;
  padding: 0.45in 0.3in 0.3in;
}

.back .back-text {
  box-sizing: border-box;
  width: 88%;
  max-height: 4.6in;
  padding: 14pt 16pt;
  background: rgba(255, 250, 236, 0.72);
  border-radius: 12pt;
  font-family: 'Nunito', 'Helvetica Neue', Arial, sans-serif;
  font-weight: 500;
  font-size: 14pt;
  line-height: 1.45;
  color: #2e3a24;
  text-shadow: 0 0 3pt rgba(255, 252, 240, 0.9);
  --fit-min: 10pt;
}

.back .back-text p { margin: 0 0 9pt; }
.back .back-text p:first-child {
  font-family: 'Grandstander', 'Trebuchet MS', sans-serif;
  font-weight: 600;
  font-size: 1.15em;
  color: #2f4a1f;
}
.back .back-text p:last-child {
  margin-bottom: 0;
  font-style: italic;
  font-weight: 700;
  color: #b4521e;
}

/* ---------- SPINE ---------- */
.spine .spine-text { display: none; }

```

## What the review of the printed cover found

- Front and back: the web fonts did not load. The title, subtitle and back-cover headline print in a Trebuchet-like fallback rather than Grandstander, and the author name and back body text print in a Helvetica/Arial fallback rather than Nunito. Embed both families locally with @font-face, or make sure they finish loading before printing, so the intended rounded, friendly faces appear.
- Front: the title band and the subtitle band do not join cleanly. A step or notch shows at their seam, most clearly at the right edge. The '.front .title:last-of-type' rule matches the title even when a subtitle follows, so the title band is rounded on all four corners. Remove that rule, or limit it to the case with no subtitle (for example '.front .title:not(:has(+ .subtitle))'), or put title and subtitle in one shared band, so they read as a single cream panel.
- Back: the text panel is pushed to the left. It has about 0.4 in of space on the outer side and about 1 in toward the spine. Centre it horizontally in the back panel (align-items: center, or margin-inline: auto) so the margins balance.
- Back: the closing line breaks with 'idea...' alone on its last line. Balance that paragraph (text-wrap: balance) so the last line does not carry a single word.

## Reply

```json
```json
{"css":"@import url('https://fonts.googleapis.com/css2?family=Grandstander:ital,wght@0,600;0,800;1,500&family=Nunito:ital,wght@0,500;0,700;1,500&display=block');\n\n.cover .art { object-position: center center; }\n\n/* ---------- FRONT ---------- */\n.front {\n  box-sizing: border-box;\n  display: flex;\n  flex-direction: column;\n  justify-content: space-between;\n  align-items: center;\n  padding: 0.22in 0.18in 0.28in;\n  text-align: center;\n}\n\n.front .title {\n  box-sizing: border-box;\n  width: 100%;\n  margin: 0;\n  padding: 12pt 12pt 2pt;\n  font-family: 'Grandstander', 'Arial Rounded MT Bold', 'Varela Round', 'Trebuchet MS', sans-serif;\n  font-weight: 800;\n  font-size: 46pt;\n  line-height: 1.05;\n  letter-spacing: 0.5pt;\n  color: #2f4a1f;\n  background: rgba(255, 250, 236, 0.82);\n  border-radius: 14pt 14pt 0 0;\n  text-shadow: 0 1pt 0 rgba(255,255,255,0.7);\n  --fit-min: 30pt;\n}\n\n.front .subtitle {\n  box-sizing: border-box;\n  width: 100%;\n  margin: 0;\n  padding: 2pt 12pt 12pt;\n  font-family: 'Grandstander', 'Arial Rounded MT Bold', 'Varela Round', 'Trebuchet MS', sans-serif;\n  font-style: italic;\n  font-weight: 500;\n  font-size: 17pt;\n  line-height: 1.2;\n  color: #b4521e;\n  background: rgba(255, 250, 236, 0.82);\n  border-radius: 0 0 14pt 14pt;\n  --fit-min: 12pt;\n}\n\n/* Only when no subtitle follows, round the title band fully */\n.front .title:not(:has(+ .subtitle)) { border-radius: 14pt; padding-bottom: 12pt; }\n\n/* Push the author to the bottom */\n.front .subtitle + .author,\n.front .title + .author { margin-top: auto; }\n\n.front .author {\n  margin: 0;\n  padding: 6pt 18pt;\n  font-family: 'Nunito', 'Arial Rounded MT Bold', 'Varela Round', 'Helvetica Neue', Arial, sans-serif;\n  font-weight: 700;\n  font-size: 19pt;\n  letter-spacing: 1.5pt;\n  color: #2f4a1f;\n  background: rgba(255, 250, 236, 0.8);\n  border-radius: 20pt;\n  max-width: 100%;\n  box-sizing: border-box;\n  --fit-min: 13pt;\n}\n\n/* ---------- BACK ---------- */\n.back {\n  box-sizing: border-box;\n  display: flex;\n  flex-direction: column;\n  justify-content: flex-start;\n  align-items: center;\n  padding: 0.45in 0.3in 0.3in;\n}\n\n.back .back-text {\n  box-sizing: border-box;\n  width: 88%;\n  margin-inline: auto;\n  max-height: 4.6in;\n  padding: 14pt 16pt;\n  background: rgba(255, 250, 236, 0.72);\n  border-radius: 12pt;\n  font-family: 'Nunito', 'Arial Rounded MT Bold', 'Varela Round', 'Helvetica Neue', Arial, sans-serif;\n  font-weight: 500;\n  font-size: 14pt;\n  line-height: 1.45;\n  color: #2e3a24;\n  text-shadow: 0 0 3pt rgba(255, 252, 240, 0.9);\n  --fit-min: 10pt;\n}\n\n.back .back-text p { margin: 0 0 9pt; text-wrap: pretty; }\n.back .back-text p:first-child {\n  font-family: 'Grandstander', 'Arial Rounded MT Bold', 'Varela Round', 'Trebuchet MS', sans-serif;\n  font-weight: 600;\n  font-size: 1.15em;\n  color: #2f4a1f;\n}\n.back .back-text p:last-child {\n  margin-bottom: 0;\n  font-style: italic;\n  font-weight: 700;\n  color: #b4521e;\n  text-wrap: balance;\n}\n\n/* ---------- SPINE ---------- */\n.spine .spine-text { display: none; }\n","notes":"I have no font files to embed locally. So the Google Fonts import now uses display=block, which makes Chrome wait for Grandstander and Nunito instead of swapping to a fallback early. If they still fail to load, rounded system faces (Arial Rounded MT Bold, Varela Round) come before the old Trebuchet/Arial fallbacks. The title band now rounds fully only when no subtitle follows it, so title and subtitle join as one cream panel. The back panel is centred, and its closing line is balanced."}
```
```
