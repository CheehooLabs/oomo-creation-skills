---
name: same-characters
description: Keep the same characters, places and products looking the same across several Oomo videos and pictures, with pictures saved as elements (oomo-creation elements). Use when a story, a series, an episode or a campaign needs someone or something to look the same in every scene.
---

# Same characters in every scene

The video model remembers nothing between commands. A character looks the same in every scene only when every scene gets the same picture of it and the same words about it. An element is that picture saved under a name on the person's account, so it can be found again in a later scene, a later episode or a new session. Every command here is the `oomo-creation` command-line tool; add `--json` when you need to read its answer.

## Rules

- **Money.** Making a picture or a video spends credits. Price it first with `oomo-creation price image ...` or `oomo-creation price video ...`, tell the person, wait for their yes, and run the paid command with `--max-credits <the price>` and an `--idempotency-key` (a short random tag you make once, then a number per picture or video and per try), so a command run again after a lost answer starts and charges nothing twice. This is the ask-before-spending skill's rule.
- **No realistic human faces.** The video model refuses reference pictures that show a realistic human face, even pictures our own picture model made, and pictures of real people. Drawn, anime, clay or 3D animated looks work; so do animals, robots and creatures in any look.
- **Signed in.** If a command says you are not signed in, ask the person to run `oomo-creation login`.

## 1. Look for saved elements first

```bash
oomo-creation elements --json
oomo-creation elements --type character --json
```

Each item's `id` is the picture's file ID (`med_...`), and its `element` holds the `name` and the `type` (`character`, `place` or `prop`). With `next_cursor` set, run again with `--cursor <next_cursor>`. Ask the person whether any saved one should be in this work.

## 2. One clean picture for each new character, place and prop

Write a **look line** for each: age, build, face, hair, clothes and their colors (for a place: what is there, the light, the colors). Write it once; it is copied word for word into every prompt.

Price one picture, tell the person the total for all of them, and after a yes make each:

```bash
oomo-creation price image --mode text_to_image --aspect-ratio 9:16 \
  --prompt "One character alone, full body, standing, facing the viewer, plain light gray background, even soft light. Mara: a woman in her thirties, short black hair, round glasses, green raincoat. 3D animated film look. No text."
oomo-creation image --mode text_to_image --aspect-ratio 9:16 --count 1 --max-credits <price> --idempotency-key m4ra-pic-1-try-1 --json --prompt "<the same prompt>"
```

- A character: alone, full body, standing, facing the viewer, plain light background, even light, `9:16`.
- A place: with nobody in it, in the shape of the scenes.
- A prop or a product: alone on a plain background, `1:1`.
- End every prompt with the look of the work (the same words each time) and "No text."

Or use the person's own file (not a photo of a real person): `oomo-creation upload ./drawing.png --json`, and use the file whose `status` is `ready`.

Show the person the pictures (their `page_url`, or save them with `oomo-creation download <job ID>` and open the files) and keep only the ones they like. A remake costs again: price it and ask.

## 3. Save each kept picture as an element

```bash
oomo-creation elements save <med_...> --name "Mara" --type character
oomo-creation elements save <med_...> --name "Ferry dock" --type place
```

Use the character's or the place's name. If another element already has that name, add the story's title in brackets: `Mara (The Last Ferry)`. Save only pictures the person keeps.

## 4. Use the same pictures and words in every scene

For each scene, give its elements as reference pictures with `--mode reference_to_video`:

- One `--ref-image` for each element in the scene, always in the same order: characters in cast order, then the place, then props. Leave out elements not in the scene.
- The pictures are numbered in their `--ref-image` order: the first is `@Image 1`. The numbers start again in every command.
- In the prompt, say who each picture is and what to keep: "Mara is the woman in @Image 1: keep her face, hair and clothes." Then add each character's look line, word for word.
- Keep the model, `--resolution`, `--aspect-ratio` and the look words the same in every scene.
- At most 3 characters in one scene work well.

For example (the IDs and the words are examples):

```bash
oomo-creation price video --mode reference_to_video --ref-image med_01JD00000000000000000000A1 --ref-image med_01JD00000000000000000000P1 \
  --duration 6 --resolution 720p --aspect-ratio 9:16 --audio --json \
  --prompt "3D animated film look, soft evening light. Mara is the woman in @Image 1: keep her face, hair and clothes. The place is the ferry dock in @Image 2: keep its layout and colors. Mara: a woman in her thirties, short black hair, round glasses, green raincoat. Mara walks to the end of the dock and looks out at the water. <waves against the posts> No on-screen text."
```

After the person's yes, run the same options with `video` instead of `price video`, plus `--max-credits <price>` and an `--idempotency-key`, then `oomo-creation jobs wait <job ID>` and `oomo-creation download <job ID>`.

## 5. Pictures with the same character

To put a saved character into a new picture, edit from its element:

```bash
oomo-creation price image --mode image_edit --ref-image <Mara's med_...> --aspect-ratio 16:9 \
  --prompt "Mara, the woman in the picture, reading on the deck of a ferry at sunset. Keep her face, hair and clothes. 3D animated film look. No text."
```

Then, after a yes, `oomo-creation image` with the same options, `--max-credits <price>` and an `--idempotency-key`.

## Limits

Read today's limits with `oomo-creation models`: each mode lists how many files of each kind it takes (for example `image_reference 0 to 30` for video, `1 to 9` for a picture edit). Reference pictures must be PNG, JPEG or WebP, under 30 MB, and 300 to 6,000 pixels on each side.

## Commands this skill uses

`oomo-creation elements`, `elements save`, `price image`, `image`, `upload`, `download`, `price video`, `video`, `jobs wait`, `models`, and `login` if the sign-in has ended.
