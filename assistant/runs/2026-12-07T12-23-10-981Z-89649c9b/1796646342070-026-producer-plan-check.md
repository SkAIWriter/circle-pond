# producer · plan-check

Model: anthropic/claude-opus-5-5

## Brief

# Task: decide whether the merge must stop for the author before drafting

Continuity planned this merge and raised the questions below. Drafting comes next and costs most of the merge, so stop now only for a decision about continuity, or a contradiction between the intents, that the author must make: one no standing authorization, guidance or anything the author said settles. Everything else you decide later, in the write-up, and the author can reverse it at review. When you stop, ask one plain question with the options you see; the author answers you in the chat.

## Standing authorizations

# Standing authorizations

What the Producer may decide on its own during a merge run, without asking.
Everything it decides is still only a proposal: you review and approve every
change-set before it is committed.

Write one rule per line. The Producer adds rules here only when you tell it to.

- Make the book the right length to tell the story: the Producer decides the word count and number of sections/spreads.

## Guidance for this merge

(none)

## Intents in this change-set

### Intent b5c19e69 (chat)

Summary: Move each picture to the start of its chapter in the draft

The author asked: "move each picture to the start of its chapter in the draft." This is for the KDP 5.06 x 7.81 PDF layout, where each chapter opens with its picture on the left page and the text on the facing right page. In every section, move the existing picture line to the very start of that chapter, as its own paragraph. Keep each picture line exactly as written, and keep each picture with its own chapter. Do not remove, rename or add any picture.

### Intent 1e304bfe (chat)

Summary: Fix the typos the author found

The author found these errors. The page numbers refer to the current PDF build, so locate each one by its text.
- Page 27: 'fih have one!' should be 'fish have one!'
- Page 8: 'raccons' should be 'raccoons'.
- Page 37: 'Water rushed' has a capital W mid-sentence; make it lowercase 'water rushed', since it continues the sentence.
- 'its' is used where 'it's' (it is / it has) is meant on pages 3, 5, 9, 11, 33, 36 and 44. Correct each one.

Also check the whole draft for any other its/it's mix-ups of the same kind. Change only possessive-vs-contraction errors and leave correct possessive 'its' alone. Make no other wording changes.

## Continuity's questions

- Section 1 also has "Thats fine for the small fish to jump and play", which is missing its apostrophe ("That's"). You asked for no wording changes beyond the listed typos and its/it's fixes, so I left it alone. Should it become "That's"? Two other spellings were also left as they are: "Circle pond" with a lowercase p in section 11, and "Fin day" in section 11, which sauce records as your own edit.

## Continuity's notes

Intents checked against each other. The two intents touch different things: one moves the picture lines, the other fixes words in the text. They overlap in sections 1, 2, 3, 7, 8, 10, 11, 12 and 13, where one edit does both.

The author's request to put each picture at its chapter start outranks the general rule of keeping a picture beside the text it illustrates. Every picture stays in its own chapter, so nothing moves across chapters.

its/it's audit of the twelve chapters I read. I found eight contraction errors, which fits the seven pages the author listed:
- section 1: two (both likely on page 3)
- section 2: one
- section 3: two
- section 10: two
- section 13: one
One possessive "its" in section 1 ("makes its way around") is correct and stays.

I did not read sections 7 and 12. Their writers are told to check for its/it's errors themselves. The section 10 summary had silently normalized "Its"; the real text has the error.

Only typo-related changes are planned. I am leaving these alone and asking about them:
- "Thats" in section 1
- "Circle pond" in section 11
- "Fin day" in section 11

Sauce updates only quotes that contain the corrected words:
- style.md
- culture.md
- characters/jack.md
- timeline.md

The new placement rule and the print format are recorded in art.md and genre.md as author facts. No other sauce file quotes the corrected text: turtle.md already has lowercase "water rushes".

Continuity warning (no action needed): with the picture first, section 7's caption ("That was a raccoon's claw!") shows the claw before the text reveals it. On a facing-page spread the child sees both at once anyway, and the author chose this layout.

## Reply

```json
{"pause": false, "question": ""}
```
