---
name: product-ad
description: Make a short product ad video, and matching pictures, with the oomo-creation command from the person's own product photos, showing the price in credits before anything is made. Use when the person wants an ad, a promo, a product video or product shots for social media or a shop.
---

# Product ad

A short ad for one product: 1 to 3 shots of 5 to 10 seconds each, made from the person's own product photos, so the product in the video looks like the real one. You plan it with the person, show the price, and make it only after a yes. Every command here is the `oomo-creation` command-line tool; add `--json` when you need to read its answer.

## Rules

- **Money.** `oomo-creation video` and `oomo-creation image` spend credits; `oomo-creation price` does not. Price every shot first, tell the person the total in credits and what they have, and wait for their yes. Then run each paid command with `--max-credits` set to its price and an `--idempotency-key`. This is the ask-before-spending skill's rule.
- **The real product.** Always give the product photos as references. Never invent features, labels, sizes or claims the person did not give you.
- **No real people from photos.** The video model refuses pictures that show a realistic human face. Hands holding the product, or a person seen from behind, written in the prompt, are fine; so are drawn or animated looks.
- **Nobody else's brand.** No other brands' logos, characters or songs. End every picture and video prompt with "no other brand names or logos" when the person's own product photos are references, and with "unbranded, no real brand names or logos" when they are not: models paint real brands on unlabelled products.
- **No text on screen.** Words drawn by the model come out wrong. Ask for "No on-screen text"; the person adds the price, the offer and the logo in their editor.
- **Limits.** Read them from `oomo-creation models --kind video`; it wins over any number here.
- **Signed in.** If a command says you are not signed in, ask the person to run `oomo-creation login`.

## 1. Ask about the ad (**Ask**)

One message, with a default for each:

1. The product, the photo files on this computer, and who the ad is for.
2. Where it runs: tall `9:16` for TikTok, Reels and Shorts (default), square `1:1`, or wide `16:9`.
3. The one thing to show: how it tastes, works, feels, or its size.
4. The size: default 2 shots of 6 seconds at `720p`.
5. Sound: music and sound effects only (default), or a short spoken line (ask for the words).

Then run `oomo-creation balance --json` and `oomo-creation models --kind video --json` to check the credits, the model's modes and its prices.

## 2. Send the photos

```bash
oomo-creation upload ./product-front.jpg ./product-side.jpg --json
```

Use each file whose `status` is `ready`; for a `rejected` one, show its `reject_reason`. The best references show the product alone, sharp, on a plain background, from the front and from the side.

If the photos are cluttered, offer a clean product picture first (it costs credits: price it, then ask):

```bash
oomo-creation price image --mode image_edit --ref-image <med_...> --aspect-ratio 1:1 \
  --prompt "The same product alone on a plain white background, soft studio light. Keep its shape, colors and label exactly. No text."
```

Save the picture you will reuse, so a later ad finds it:

```bash
oomo-creation elements save <med_...> --name "<product name>" --type prop
```

## 3. Plan the shots

Shots that work for a short ad:

- **Hook** (the first 2 seconds): the product moving, or seen from a surprising angle.
- **Hero:** the product turning slowly, or being used, close up.
- **End:** the product still and centered, with room left for the person's text.

For each shot write what we see, how the camera moves, its seconds and its sound.

## 4. Price the shots and get the yes (**Ask**)

Price each shot with the product photos as references, for example (the IDs and the words are examples):

```bash
oomo-creation price video --mode reference_to_video --ref-image med_01JD00000000000000000000F1 --ref-image med_01JD00000000000000000000S1 \
  --duration 6 --resolution 720p --aspect-ratio 9:16 --audio --json \
  --prompt "The product is the bottle in @Image 1 and @Image 2: keep its shape, colors, label and size exactly. A sunlit kitchen counter, morning light. The bottle turns slowly as water drops run down it; the camera pushes in to the label. <a cap clicks open> (light, upbeat music). No on-screen text."
```

The pictures are numbered in their `--ref-image` order: the first is `@Image 1`. For a shot that must start exactly on a product photo, use `--start-image <med_...>` instead (mode `image_to_video`; the shape follows the photo).

Show the person each shot with its seconds and credits, the total, their credits and what would be left. Ask "yes" to make every shot, or "first" to make shot 1 and look at it before the rest.

## 5. Make, wait and save

For each approved shot, run the same options with `video` instead of `price video`, plus `--max-credits <its price>`, an `--idempotency-key` such as `ad7f-shot-1-try-1`, and `--json`. Keep each `job.id`. Then:

```bash
oomo-creation jobs wait <job ID> <job ID> --json
oomo-creation download <job ID> <job ID> --to "./oomo-creation/<product> ad"
```

Look at each saved shot. If the product looks wrong (the label changed, the shape is off), tell the person and offer a new try with a cleaner reference picture or a simpler camera move: price it and ask again.

## 6. Matching pictures (optional)

For posts and shop pages, offer stills of the same product:

```bash
oomo-creation price image --mode image_edit --ref-image <med_...> --aspect-ratio 1:1 \
  --prompt "The same product on a wooden table beside a cup of coffee, morning light. Keep its shape, colors and label exactly. No text."
```

Then, after a yes, `oomo-creation image` with the same options, `--max-credits <price>`, an `--idempotency-key` such as `ad7f-still-1-try-1`, and `--download`.

## 7. Report

The saved files, each shot's `page_url`, the credits charged, any credits returned, and the credits left (`oomo-creation balance`). The shots are separate files: the person joins them and adds text and the logo in their editor. If `ffmpeg` is on this computer and the person wants one file, offer to join them with it (this costs no credits).

If a command is refused or a job fails, follow the table in the ask-before-spending skill: a refusal charges nothing, a failed job returns its credits, and at most one try again without asking, only after a failure on the model's side.

## Commands this skill uses

`oomo-creation balance`, `models`, `upload`, `elements save`, `price image`, `image`, `price video`, `video`, `jobs wait`, `download`, and `login` if the sign-in has ended.
