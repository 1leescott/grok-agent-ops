---
name: "Anti-slop design"
description: "Design and review web pages, landing pages, decks, promo graphics and short promo videos so they look deliberately made rather than AI-generated. Use when building or critiquing anything visual, or when a result looks generic, templated or \"AI-looking\"."
---
# Anti-slop design

Keep the brief, brand identity, accessibility and existing design system first. Everything below is the floor under them: a hard "no" list of the defaults models reach for, plus checks to run before anything ships.

## 1. Direction before pixels
- Decide one idea per screen or slide: one subject or one typographic idea dominates. Write the idea in one sentence before styling.
- Make the offer and the next step clear within three seconds. The hero or title slide carries the headline, one sentence and the primary action, nothing more.
- Choose a direction that fits this subject (editorial, smokehouse, technical, playful). Consecutive pieces should not share the same shape; avoid the template sequence of hero, three feature cards, call to action, footer.
- Take colour from the subject's real material, light or brand, not from a preset palette.

## 2. Typography
- Do not use Inter, Roboto, Open Sans, Lato, Poppins, Montserrat, DM Sans, system-ui or Arial as the display face unless the brand requires it. Pick a face with character for headlines (for example Fraunces, Bitter, Newsreader, Libre Baskerville, Archivo, Barlow Condensed) and a clean reading face for body text.
- At most two families plus one outlier used for a single role (wordmark or figure). At most three weights in running use. Never fake bold or italic.
- Set one italic or coloured word inside an otherwise plain heading only if it is the brand's signature, and then only once.
- No small tracked-out capitals or small caps above headings (eyebrows, kickers, "TRUSTED BY"). Labels, captions and tags use the body face, a step smaller, in sentence case.
- Body text 16px or larger at 1.5 to 1.65 line height; nothing readable under 12px. Running text 45 to 75 characters wide. Balance headline line breaks so no line ends on a single short word.
- On decks and vertical video, type is larger still: nothing meant to be read under about 28px at 1080 wide.

## 3. Colour and surface
- No purple-to-blue, purple-to-pink or cyan-on-dark gradients, and no gradient-filled text. Use solid ink and one anchor hue.
- No pure #000 or #fff grounds; tint neutrals slightly toward the anchor hue.
- No aurora blobs, blurred glowing orbs, coloured glow shadows, glassmorphism panels or decorative grid/stripe backgrounds behind text.
- Keep the accent to a small share of the view (about 5 to 8 percent) unless a full-colour surface is a deliberate choice.
- Body text contrast at least 4.5:1; large text, icons and control edges at least 3:1. Dark panels swap to light text.

## 4. Layout and spacing
- No three equal columns of icon-above-heading cards, no icon in a rounded tile or coloured coin, no thick coloured stripe on the side of a card, no card inside a card.
- No emoji standing in for icons; use one icon set, custom line art, or typography alone. No hand-drawn browser or phone chrome around fake UI; use a real screenshot or nothing.
- Use a spacing scale. Leave generous gaps between sections and vary how sections are separated (whitespace, a hairline, a tinted band) instead of repeating one divider.
- Give headings about twice as much space above as below. Pad text boxes so text never sits close to an edge.
- Cap and centre wide containers; on phones keep at least a 16px gutter and never let the page scroll sideways.
- In 9:16 video, keep all words inside the band that TikTok, Reels and Shorts leave clear: roughly 288 to 1248px down and 120 to 888px across on a 1080x1920 frame.

## 5. Motion
- Animate transform and opacity only; never animate width, height, top or left, and never use "transition: all".
- Ease out smoothly (exponential or cubic ease-out). No bounce or overshoot on interface elements.
- One hover signal per element; nothing that is not interactive reacts to the pointer.
- Respect reduced-motion settings, and keep content visible if scripts fail.
- In video, frame 0 is the thumbnail: the title or key image is already on screen, never a blank or black opening. Let the final frame hold still long enough to read.

## 6. Copy
- Ban words that stand in for a fact: elevate, unlock, unleash, empower, harness, supercharge, seamless, effortless, cutting-edge, revolutionary, transformative, holistic, next-level, world-class, best-in-class, game-changer, state-of-the-art, robust, powerful, leverage, synergy, reimagine, delve, nestled, unparalleled. Replace each with the fact it hides.
- Use sparingly: innovative, streamlined, curated, high-quality, hassle-free, unforgettable.
- Cut stock lines: "Unlock the power of", "In today's fast-paced world", "The future of X is here", "Say goodbye to", "Whether you're A or B", "Look no further", "one-stop shop", "X made simple", "at your fingertips", "It's not just X, it's Y", "X, reimagined", "Ready to transform your X?".
- Avoid contrast frames ("not X, but Y", and their stand-ins "rather than", "instead of") and negation runs ("No forms, no waiting"). State the positive fact.
- Do not call the subject honest, genuine, thoughtful, carefully crafted or simply the best. Show it with a fact.
- No invented specifics, metrics, testimonials, logos, awards, prices, hours or urgency. Use only what the brief or source gives; if a needed fact is missing, leave a clearly marked gap for the owner to fill.
- Headlines name the subject and add one fact a picture cannot tell. Avoid category-label headlines that fit every competitor, and two-fragment headings like "Twelve rooms. Three ways to stay."
- Buttons are 2 to 4 words naming the action and its object ("Order catering", "See the menu"), not "Learn more" or "Get started". The closing heading should not just repeat the button.
- No middle-dot chains ("A · B · C"), arrows glued to link text, decorative status dots, or emoji bullets. No em-dash habit, no exclamation marks in body copy.
- No leftover residue: lorem ipsum, "[Company Name]", "{{tokens}}", placeholder names, or a copyright year older than the current one. Say each fact once, where it does work.

## 7. Verify before shipping
1. Render it for real: screenshot the page at 375, 1280 and 1920 wide; export deck slides to images; pull frames from the video at the start, each beat and the end.
2. Squint test at quarter size: the hierarchy and the one dominant idea should still read, and text should not look scattered.
3. At full size check fonts actually loaded (not a fallback), crops, line breaks, contrast, overlaps, and that no text runs off an edge or under another element.
4. Run the "no" lists above against the output: gradients, default fonts, eyebrows, card trios, icons, stock phrases, invented facts.
5. Check every claim, number, date, price and contact detail against the source. Read the copy aloud; cut anything that sounds like a template.
6. Fix the biggest problem first, then re-check once. Report what was checked and any gaps honestly; never claim a check that was not run.
