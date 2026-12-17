# producer · merge-summary

Model: anthropic/claude-opus-5-5

## Brief

# Task: summarize this merge run for the author

Say what changed for each intent and what the checkers found. Then sort every open question below. When the standing authorizations, or the author's own words in the intents, already settle a question or hand it to you, decide it and list it under decisions. That includes the author telling you to work something out, write something, or not be tedious. A checker finding with a clear fix that the files already reflect is a decision. One the files do not yet reflect goes under proposedFixes, never under decisions: the author must be able to tell what accepting will commit. Keep as questions only what truly needs the author, at most 5. Never ask again what the author passed over in chat; decide it. Every choice is a proposal the author approves at review, so decide boldly.

## Standing authorizations

# Standing authorizations

What the Producer may decide on its own during a merge run, without asking.
Everything it decides is still only a proposal: you review and approve every
change-set before it is committed.

Write one rule per line. The Producer adds rules here only when you tell it to.

- Make the book the right length to tell the story: the Producer decides the word count and number of sections/spreads.

## Intents in this change-set

### Intent 4b663219 (chat)

Summary: Come up with pictures that illustrate the book: plan where they go and how to prompt them

The author asked: "Please come up with pictures that illustrate the book: plan where they should go and how to prompt them." The format is an illustrated read-aloud storybook with an illustration on every other page, so plan one illustration per spread, each facing its text section (14 sections in draft v1), placed beside the moment it illustrates. Write a prompt for each picture. Art style (set as artStyle): soft watercolor, warm greens and golds, gentle ink lines, like a classic picture book. The koi should look like real koi. Keep characters visually consistent across pictures, for example Flip's half right fin after the raccoon bite.

## File changes

- sauce/art.md (intents: 4b663219)
- draft/section-01.md (intents: none)
- draft/section-02.md (intents: none)
- draft/section-03.md (intents: none)
- draft/section-04.md (intents: none)
- draft/section-05.md (intents: none)
- draft/section-06.md (intents: none)
- draft/section-07.md (intents: none)
- draft/section-08.md (intents: none)
- draft/section-09.md (intents: none)
- draft/section-10.md (intents: none)
- draft/section-11.md (intents: none)
- draft/section-12.md (intents: none)
- draft/section-13.md (intents: none)
- draft/section-14.md (intents: none)

## Agent notes

Continuity: Added one new sauce file, art.md, for the illustration plan.

**Author facts.** It records the author's own words with author source:
- one picture per spread, beside its moment;
- a prompt for each picture;
- artStyle;
- real-looking koi;
- consistent characters, including Flip's half right fin.

**My choices, tagged ai:**
- Drawing "left/right fin" as the pectoral fins. The text never says which fin, and this reading makes Flip's, Flirt's and Jack's fins readable in pictures.
- A section-by-section fin-state rule: Flip's fins are intact in 4–6, the attack is in 7, and his fin is half gone from 8.
- A no-gore opinion for the under-8 audience.

**Left for the Producer.** I left character designs (patterns, turtle species) out of sauce as facts, because nothing in the text commits to them. The Producer should fix them in the prompts.

**Unchanged sauce.** genre.md already records 14 sections and 14 illustrations, so it does not change.

**No chapter plan.** The change-set needs no prose changes. The only draft changes are the picture lines, which the Producer adds when planning pictures, so chapterPlan is empty.

**Continuity check.** Checking the draft against sauce for picturing found no contradictions.

**Possible follow-up.** The author did not ask for a cover or front-matter art. I planned none; the author may want to add one later.

## Pictures planned

Made when the author accepts, for about $1.96:
- From up high, Circle Pond looks like a donut, and a little fish flies right over the sleepy turtle's log. (section-01.md)
- The little fish jump and splash, and the grown-ups swim one way only, meeting face to face. (section-02.md)
- On Fin day the elders float in a row and look at a young fish's fins. (section-03.md)
- Squirt! Flip gets the sleepy old turtle right between the eyes. (section-04.md)
- Flip and Flirt practice their Fin day flips, until Big Jack pushes right between them. (section-05.md)
- No turtle on the log, just a big juicy worm wiggling in the shadows at the very end. (section-06.md)
- That was not a worm. That was a raccoon's claw! (section-07.md)
- Flip's right fin has a ragged edge, and Flirt looks at her own small right fin. (section-08.md)
- Jack and Flirt meet nose to nose. All Flip can see of Flirt is her tail. (section-09.md)
- The turtle digs a side loop, the elders bunch up to stop him, and Jack pushes to the front. (section-10.md)
- The loop is open! Fish go in coming and come out going, and Flip goes around on a fin and a half. (section-11.md)
- After the big rain the ponds join up, and a stripy newcomer looks Flip right in the eye. (section-12.md)
- Flirt calls Flip down to the catfish, and their whiskers tickle his belly. (section-13.md)
- A little fish splashes the old turtle right on the nose, and the turtle just sits back and grins. (section-14.md)

Planning notes: Fourteen pictures are planned, one per section. Each sits right after the moment it shows, and no two pictures are next to each other.

Art style: the planning note asked for the style string to be repeated in each prompt. The task brief says it is added to every prompt automatically, so I left it out to avoid doubling it.

Fixed descriptions are repeated in every prompt where the character appears:
- Flip is mostly white with an orange saddle and an orange 'cap' spot on his head.
- Flirt is mostly orange with a white face and a white crescent band behind her head.
- Jack is bigger, deep orange with a white belly and tail tip, and has a smooth stump where his left fin was.

Fin rules:
- Flip's fins are whole and matching in pictures 4–6.
- In picture 7, his fins are still whole, because it shows the dive before the bite.
- From picture 8 on, his right fin is ragged and half gone, including as the young elder in 14.
- The raccoon scene has no blood.

Questions for the author:
1. The fish's markings (Flip's saddle and cap, Flirt's crescent, Jack's tail tip, the freckled little fish in 14) are my invention so the koi can be told apart. Please approve or change them.
2. Picture 1's flying fish is left unnamed, because Flip is introduced in section 4. Should it be Flip instead?
3. Picture 13 shows only Flirt and the catfish. Jack swimming off with the tadpole was left out to keep the page focused. Should he be added in the background?
4. Picture 14 shows Flip at the same small size as before. Should the young elder look visibly bigger?

## Findings

- [fact-checker, info] Supported: "Kingfishers hunt and eat small fish from ponds.". Source: https://www.allaboutbirds.org/guide/Belted_Kingfisher/lifehistory
- [fact-checker, info] Supported: "Raccoons catch fish by reaching into the water with their paws.". Source: https://www.britannica.com/animal/raccoon
- [fact-checker, warning] Unverified: "Pond turtles bask on logs and snap insects off the surface.". Basking on sunlit logs is well supported, and freshwater turtles do eat insects. No source says they snap insects off the water's surface, so that part is unconfirmed.
- [fact-checker, info] Supported: "Koi are commonly orange and white.". Source: https://www.champkoi.com/pages/koi-variety/kohaku
- [fact-checker, info] Supported: "Catfish have whisker-like barbels around the mouth.". Source: https://en.wikipedia.org/wiki/Barbel_(zoology)
- [fact-checker, issue, for the author] Contradicted: "Otters float on their backs in the water.". Floating on the back is true of sea otters but not river otters, which swim belly-down. A pond setting would have river otters, so the claim fails there; it would hold only for sea otters at sea. Source: https://www.nps.gov/subjects/aknatureandscience/wildlifemarineotters.htm
- [fact-checker, info] Supported: "Water snakes swim with their heads held above the water.". Source: https://dwr.virginia.gov/blog/snakes-on-the-water/
- [fact-checker, info] Supported: "Heavy rain can flood neighboring ponds together and let fish move between them.". Source: https://pmc.ncbi.nlm.nih.gov/articles/PMC3605840/

## Questions raised

(none)

## Reply

```json
{"summary":"This run planned the book's pictures. There are no changes to the story text.\n\n**Pictures (intent 4b663219).** There are 14 illustrations, one per spread. Each sits right after the moment it shows in its section, and no two pictures are next to each other. Every prompt describes the scene and the characters in it. Your art style (soft watercolor, warm greens and golds, gentle ink lines, like a classic picture book) is added to every prompt automatically.\n\nThe koi are drawn as real koi, each with a fixed look so readers can tell them apart:\n- Flip is mostly white, with an orange saddle and an orange cap on his head.\n- Flirt is mostly orange, with a white face and a white crescent behind her head.\n- Jack is bigger, deep orange, with a white belly and tail tip, and a smooth stump where his left fin was.\n\nFlip's fins are whole through picture 7, which shows the dive just before the bite. From picture 8 on, his right fin is ragged and half gone. The new sauce file art.md records your wishes and the planning rules. The pictures will be made when you accept, for about $1.96.\n\n**Fact check.** Most of the animal facts check out: kingfishers, raccoons fishing with their paws, orange-and-white koi, catfish whiskers, water snakes, and flooded ponds joining. Two findings need attention:\n- Pond turtles snapping insects off the water's surface is plausible but unconfirmed.\n- Otters floating on their backs is wrong for a pond. Only sea otters do that; river otters swim belly-down. That one needs your call.","decisions":["One picture per spread, 14 in all, each placed right after the moment it shows. There is no cover or front-matter art, since you didn't ask for it; say so if you'd like a cover.","\"Right fin\" and \"left fin\" are drawn as the side (pectoral) fins, so Flip's, Flirt's and Jack's fin injuries read clearly in pictures.","Flip's fins are whole in pictures 4–7 (picture 7 shows the dive before the bite). His right fin is ragged and half gone from picture 8 onward, including picture 14.","The raccoon scene shows no blood or gore, to suit readers under 8.","Fixed koi markings so the characters can be told apart: Flip is white with an orange saddle and cap; Flirt is orange with a white face and white crescent; Jack is bigger, deep orange with a white belly and tail tip and a smooth left-fin stump; the little fish in picture 14 is freckled. These are repeated in every prompt.","The flying fish in picture 1 stays unnamed and generic, because Flip isn't introduced until section 4.","Picture 13 shows only Flirt, Flip and the catfish. Jack and the tadpole are left out to keep the page focused.","The art style isn't repeated inside each prompt, because it's added to every prompt automatically.","The turtle snapping insects stays as written. Turtles do eat insects, and the detail is harmless storybook license."],"proposedFixes":["Picture 14: show Flip as the young elder, visibly bigger than in the earlier pictures but still with his ragged right fin, so the page shows that time has passed."],"questions":[{"text":"The story has an otter floating on its back in the pond, but only sea otters do that; pond (river) otters swim belly-down. Should I reword that line so the otter swims belly-down, or keep it as storybook license? My recommendation is to reword it, because it's a small change and keeps the nature details true.","intentIds":["4b663219"]}]}
```
