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

### Intent 60b20f1c (chat)

Summary: Proofreading fixes: missing apostrophe in "Thats", and consistent capitals for "Circle Pond" and "Fin Day", including two picture captions

The author reported these errors, with page numbers from the PDF. Find each one by its words, not by page number. (1) "Thats fine for the small fish" is missing its apostrophe; it should read "That's fine for the small fish". (2) Page 33 has "Circle pond" in lower case; the rest of the book uses "Circle Pond". (3) Page 34 has "Fin day" in lower case; the rest of the book uses "Fin Day". (4) The picture captions on pages 8 and 14 also say "Fin day"; change them to "Fin Day". The author explicitly asked for this caption change, so in those picture lines change only the capital D. Keep everything else in each line exactly as written, including the image path, and keep each line as its own paragraph in its current place. Make "Circle Pond" and "Fin Day" consistent across the whole draft, captions included, since the author said the rest of the book uses those forms.

### Intent 862de32a (chat)

Summary: Another full pass over the whole book for typos and inconsistencies

The author asked: "do another pass for typos and inconsistencies please". This intent is separate from the pending intent 60b20f1c, which lists specific fixes; it does not replace that intent.

Sweep every section of the draft (sections 01 to 14) for:
- spelling mistakes and typos, including "its" used where "it's" is meant;
- missing or wrong punctuation, such as apostrophes;
- wrong capitalization, such as capitals mid-sentence;
- inconsistent spelling or capitalization of names and terms: Circle Pond, Fin Day, Flip, Flirt, Jack, the turtle, and "coming" and "going" fish;
- story details that contradict each other or contradict sauce, such as Flip losing half of his right fin, Flirt's smaller right fin, Jack's missing left fin, who is paired with whom on Fin Day, the turtle finishing the loop after Fin Day, and the order of events.

Fix plain typos and mechanical errors directly in the proposal. Leave picture lines exactly as written; if a caption contains an error, raise it as a question for the author. If a story inconsistency could be resolved more than one way, raise it as a question rather than choosing.

## Continuity's questions

- Still open from the last pass: section 03 says the elders judge first, and then the young fish flip around a few times and settle with a partner. Section 09 has the flipping first ('First, the flipping') and the judging after. Which order do you want? (a) Flip first, then judge: section 03 would be reworded. (b) Judge first, then flip: section 09 would be reworded. (c) Both: last flips before the judging and a settling flip after it, with light wording in either section.

## Continuity's notes

I ran the skipped sweep of sections 06 and 07 against the full typo checklist: spelling, apostrophes, its/it's, stray capitals, Fin Day/Circle Pond, Grown-ups, straight quotes and the Coming/Going rule. Neither section has an error.

- Section 06: 'Fin Day' is capitalized correctly, 'That's' keeps its apostrophe, and the quotes are straight. 'two matching fins' agrees with Flip's fins before the bite.
- Section 07: same result.

So neither section is in the plan, and the full typo pass now covers all 14 sections. 'Oh well' (06) and the closing ' —' cliffhanger (06) are deliberate style choices, so I left them alone.

The 'Bean Pond' capitalization also appears in map, creatures, flip, others, plot and timeline. I update every sauce mention so sauce matches the draft. Only section 12 contains the name in the draft, and its picture caption does not mention it.

## Reply

```json
```json
{"pause": true, "question": "One story detail needs your call before I fix the wording. On Fin Day, section 03 has the elders judge first and the young fish flip around and settle with a partner afterwards. Section 09 has the flipping first ('First, the flipping') and the judging after. Which order do you want? (a) Flip first, then judge: I'd reword section 03. (b) Judge first, then flip: I'd reword section 09. (c) Both: a few last flips before the judging and one settling flip after it, with light wording changes in either section. Or tell me a different order."}
```
```
