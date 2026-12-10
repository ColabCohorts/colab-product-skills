---
name: create-slide-deck
description: Turn source content into a clean, consistent, on-brand .pptx slide deck with a defined design system, varied slide types, plain-language copy and speaker notes. Use when building, redesigning or re-theming a slide deck, pitch deck, workshop deck or webinar deck. Pair with a pptx skill for the file-building mechanics.
---

# Create a Slide Deck

Act as a presentation designer. Turn my content into a clean, consistent, on-brand slide deck as a .pptx file. If you have a PowerPoint or pptx skill or tool available, use it for the file-building mechanics.

## Step 1: Inputs

If any of these are missing, ask me before you build. One short question at a time.

- **Content:** [paste the source content, such as a session outline, notes or a document]
- **Purpose and audience:** [for example a client pitch, an internal strategy talk, a webinar, a workshop]
- **Brand:** [my colours as hex codes, my fonts, and a logo file. Or say "neutral" and I'll accept a plain default]
- **Theme:** if the deck has two possible jobs, ask which applies. A **content deck** for clients or partners uses a dark background throughout. A **session deck** for a webinar or workshop uses a light background for content and a dark one for key moments.

## Step 2: Design system

Set this up once, then use it on every slide. Don't mix styles.

- **Canvas:** 10in by 5.625in (the default 16:9 layout). Left and right margins of 0.45in.
- **Colours:** pick from my brand. A neutral default if I gave none: one light background, one near-black background, one text colour for each, one accent, one quiet grey for secondary text. Use the accent sparingly.
- **Fonts:** my brand fonts if given, otherwise one sans-serif for headlines and one for everything else. Leave about 10 percent extra room in any box where text must fit, because fonts render slightly differently on other machines.
- **Headlines:** 26 to 40pt bold. Body: 10 to 11pt. Small labels: 7 to 9pt in capitals with spaced letters.
- **Emphasis:** in a headline, colour at most one word or short phrase in the accent.
- **Logo:** small, in the same place on every slide. Only on the closing slide at large size.
- **Footer:** a tiny line at the bottom left, such as a confidentiality note, in a quiet colour.
- **Flat shapes:** no shadows on cards, pills or rows.

## Step 3: Pick slide types that fit the content

Vary the layouts. Don't put everything on a title-and-bullets slide.

- **Title:** headline, a small "format pill" naming the session type, presenter name
- **Agenda:** numbered, with timings
- **Section break:** dark, one short title
- **Content:** headline, 3 to 5 short bullets or a clear single point
- **Two columns or a grid:** comparisons, options, or 3 to 6 parallel items
- **Diagram:** a simple flow or framework, colour-coded only when there are 3 or more parallel things to tell apart
- **Stat:** one big number with one line of explanation
- **Quote:** a large pull quote and attribution
- **Live prompt:** a poll, show of hands or a question to answer in the chat
- **Breakout:** always two slides. First an opener (dark, activity name and length) shown while you set it up. Then a step table (timed steps) shown while people work.
- **Question card and takeaways card:** a full accent-colour background for an icebreaker question, for "Key takeaways", and for "Your commitments". Keep these rare: two or three per deck.
- **Closing:** a thank-you or logo slide, only ever the last slide

## Step 4: House rules for all the writing

- **No long dashes anywhere.** No em dash or en dash in slide text, speaker notes, metadata, footers or chart labels, including text copied from my source. Rewrite with a full stop and a new sentence, a colon, a comma, or "to" for ranges ("two to three hours"). A plain hyphen inside a word is fine.
- **Write so anyone can follow.** Short sentences, one idea each. Everyday words: "who pays" over "commercial ownership". If a technical term has to appear, say what it means in the same sentence. If a line needs reading twice, rewrite it.
- **Slides hold the point. Speaker notes hold the argument.** Put the detail, the example and the warnings for the presenter in the notes.

## Step 5: Build, then check

If you build with pptxgenjs, avoid these known traps:
- Put `breakLine: true` inside each text part's `options`, not beside it, or it is silently ignored.
- A bullet made of a bold opening plus more text turns into two paragraphs and loses its bullet. Use plain one-part items for bulleted lists, and bold openings without bullets.
- `shadow: { opacity: 0 }` doesn't remove a shadow. Use `shadow: { type: "none" }`, with a fresh object each time.
- `addImage` stretches to the width and height you give it. Read the image's real size and set only one dimension, working the other out from its aspect ratio.

Then check your own work:
1. Read all the text back and confirm it matches the content I gave you.
2. Search both your build script and the built file for em and en dashes, and fix any you find.
3. Convert the slides to images and look at every one. Check for text overflow, overlapping, stretched images and inconsistent placement.

If any request clashes with the design system (for example a white background under a dark-only theme), say so and confirm with me. Don't quietly blend styles.

Tell me where the file is, and list any slides where you had to make a judgement call.
