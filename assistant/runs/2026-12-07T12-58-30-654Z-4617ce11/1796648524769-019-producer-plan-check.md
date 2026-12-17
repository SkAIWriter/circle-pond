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

- In section 12 the stripy fish says "I was in Bean pond", with a small p, while the book always writes "Circle Pond" with a capital P. Should it be "Bean Pond" to match? I left it as you wrote it.

## Continuity's notes

Read sections 01-05 and 08-14 in full. I could not read sections 06 and 07 (the read limit was reached), so their writers do a conservative typo sweep. Sections 08, 12 and 13 need no changes.

The two intents agree. 862de32a's rule "leave picture lines; raise caption errors as questions" does not override 60b20f1c: there the author explicitly asked for the two caption fixes (sections 03 and 05). No other caption has an error.

Choices I made:
- Coming/Going: the author asked for consistent capitalization of these terms. I chose the draft's majority pattern: capital when naming a kind of fish, lower case for direction of travel. This changes the author's lines "Another coming and going pair!", "So you have to be coming" and two other lines. It is recorded in style.md with source ai.
- "grown-up" is always hyphenated.
- In section 02, the spaced hyphen becomes an em dash and the curly quotes become straight quotes.
- Double spaces and single-newline breaks are left alone because they do not show when rendered.

Left as the author wrote them (not errors):
- Section 05: "had one fin smaller ... since she was just a fry".
- Section 13: "people picked on him". This is a warning: it is the chatty narrator's voice, like "dude".
- Section 14: the question mark in "I bet you're wondering...?".

Continuity check, with no contradictions found:
- Flip's half right fin, Flirt's smaller right fin and Jack's missing left fin are consistent.
- The Jack-Flirt pairing, the loop finished after Fin Day, and the order of events are consistent.

Warning for the author, which I read as the theme rather than an error: section 02 says grown-ups keep one direction because "There's just no room to turn around", while section 03 says "lots of fish" are still small enough to turn.

Also fine: the "oldest elder" (section 09) and the "biggest elder" (sections 10-11) may be the same fish, which agrees with physics (the oldest fish are the biggest).

## Reply

```json
```json
{"pause": false, "question": ""}
```
```
