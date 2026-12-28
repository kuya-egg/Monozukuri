---
name: gengoka
description: "Turn a creator's raw brain dump into the exact words of the field: say it back, match every described idea to its real term (sunlight bouncing around a room becomes global illumination), teach the words, and rewrite the dump as a brief an agent can build from. Use when someone dumps ideas, dictates a rough description, asks 'what is it called when', or describes a look, feel, or behavior without its name in games, web, mobile, motion, DevOps, backend, AI, or media."
---

# Gengoka

Gengoka (言語化) means putting into words what you can feel but cannot yet
name. Creators usually know exactly what they want and lack only the
vocabulary. An agent given "make the light feel real" guesses; an agent given
"baked global illumination with one warm directional light" builds. This skill
closes that gap and leaves the creator knowing the words.

## Use this skill when

- the user dumps everything in their head, typed or dictated, in any order;
- they describe a look, feel, motion, or behavior without naming it;
- they ask "what is it called when…" or "what's the word for…";
- a request is clear to a human but too vague to build from; or
- `monozukuri-core` receives a description with no field vocabulary in it.

Do not use it when the request already uses precise terms. Do the work.

## Two sizes

- **One word.** For "what is it called when…", answer at once: the term, one
  plain sentence, and the nearest term it gets confused with. Stop there.
- **A full dump.** Run the workflow below.

## Outcome

- the goal and problem, said back in plain words;
- every idea in the dump accounted for: matched, ambiguous, or unnamed;
- a short lesson on the words that change what gets built; and
- the dump rewritten as a brief, in the creator's intent and the field's words.

## Workflow

### 1. Take the whole dump

Let it be messy. Do not interrupt, correct grammar, or ask for structure.
Accept any language and any mix of languages. Reply in the user's language and
keep the technical term in the form practitioners search for.

Dictated text carries mishearings. When a word makes no sense, read it by
sound and by context before treating it as meaningful. State the reading you
chose if it affects the work.

### 2. Say it back

In two to four sentences of your own, state what you think the user is trying
to achieve and what problem that solves. Not a summary of their sentences: your
understanding of the goal behind them. A wrong reading is cheapest to fix here.

### 3. Split the dump into ideas

List every phrase that carries intent: a look, a behavior, a feeling, a
constraint, a reference ("like that app where…"), a dislike. Merge repeats.
Nothing is dropped silently; an idea you cannot place still goes on the list.

### 4. Find the field, then the word

Pick the domain or domains the ideas belong to and read the matching lexicon:

| Domain | Lexicon |
| --- | --- |
| Games, 3D, game feel | `references/lexicon/games.md` |
| Web design and front end | `references/lexicon/web.md` |
| Mobile apps | `references/lexicon/mobile.md` |
| Animation and transitions, any screen | `references/lexicon/motion.md` |
| DevOps, cloud, reliability | `references/lexicon/devops.md` |
| Backend, APIs, data | `references/lexicon/backend.md` |
| AI features and agents | `references/lexicon/ai.md` |
| Video, photo, sound | `references/lexicon/media.md` |

Read only the ones that apply. The lexicons are a starting point, not the limit
of the language: use any established term, and for a field with no lexicon
(finance, hardware, music theory) apply the same method.

Give each idea one of three results:

- **Matched.** One established term fits. Say whether it is exact or the
  closest available.
- **Ambiguous.** Two or three terms could fit and they lead to different
  builds. Name each with the visible difference between them: "Do shadows also
  get lighter near a sunny wall, or do you want visible beams through the
  window?" separates global illumination from volumetric light.
- **Unnamed.** The field has no standard term. Say so and write a precise
  description instead. Never coin a term and present it as real.

Work from the bundled lexicons and what you already know. Do not browse for
terms. When a term is unfamiliar, new, or tied to one product, mark it
`not verified` and say what the user could check.

### 5. Teach the words that matter

Rank matched terms by how much each changes what gets built. Show the top
8 to 12 in full and list the rest in one compact line.

| You said | The word | What it means | What it changes |
| --- | --- | --- | --- |
| their phrase | the term | one plain sentence | cost, choice, or what they can now ask for |

Correct a near-miss gently and concretely. If the user already named a term
that is close but off, say what their term covers and which one they want.

Then add two to four words they did not say but will need soon, each with the
reason it matters to this build. These are suggestions, not scope.

### 6. Rewrite the dump as a brief

Write the description the creator would have written with the vocabulary:

```text
Goal:        <outcome, one or two sentences>
Must have:   <ideas in field terms, each with its acceptance sign>
Feel:        <references and qualities, made concrete>
Avoid:       <dislikes and non-goals>
Open:        <ambiguous ideas, each with its deciding question>
Suggested:   <not requested; include only if the user agrees>
```

Every line except `Suggested` traces to something the user said. Keep their own
names for their own things. Where a plain word is as precise as the jargon,
keep the plain word.

### 7. Settle what is open, then hand off

Ask only the ambiguous items that change the build, the most consequential
first, and offer a default for the rest. If the user asked for the work and not
only the words, continue into it once those are settled.

If the project has a `.monozukuri/` directory or the user wants to keep the
words, record them in `.monozukuri/glossary.md` so later sessions and other
agents use the same vocabulary.

## Worked example

> "I want the game to feel cozy, the sunshine comes in the window and the whole
> room gets warm, like the red carpet makes the wall a bit red. And when you
> pick up stuff it should feel nice, like a little pop."

| You said | The word | What it means | What it changes |
| --- | --- | --- | --- |
| red carpet makes the wall a bit red | **global illumination**, seen here as **color bleeding** | light that bounces off surfaces and carries their color | the main cost decision: baked is cheap but static, real-time moves with the sun but needs stronger hardware |
| sunshine comes in the window | **directional light** | the sun itself: parallel rays from one direction | sets angle, warmth, and shadow shape; global illumination is what happens after it lands |
| feels nice, a little pop | **game feel** or **juice**; the pop is **squash and stretch** plus a **pickup sound** | small feedback that makes an action satisfying | cheap to add, large effect; tune it by hand |

Open: does the sun move during play? A fixed sun means the lighting can be
baked.

## Evidence standard

A term is matched only if a practitioner would recognize it with the meaning
you gave. Do not cite sources you have not opened. Mark uncertainty instead of
smoothing it over.

## Boundaries

- Do not replace what the user wants with what the terminology makes easy.
- Do not pad the list. A word that changes nothing is trivia.
- Do not add features under cover of vocabulary.
- Do not make the user feel corrected. They had the idea; you have the word.
- Do not choose the tech stack here. Naming comes before deciding.

## Handoff

Hand the brief to `nemawashi` for constraints and success criteria,
`monozukuri-blueprint` for a new project, `kyosaku` when the brief allows
several good directions, or `kata` when it is already buildable.

If a referenced skill is not installed, apply its named lens inline instead of
trying to invoke it.
