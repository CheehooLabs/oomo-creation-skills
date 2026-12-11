---
name: short-drama
description: Plan and make a short drama with the oomo-creation command - a few scenes, one video each, with the same characters in every scene - showing the full price in credits before anything is made. Use when the person wants a short drama, a story video, an episode or a mini series from Oomo.
---

# Short drama

Make a short drama: a few scenes, one video each, with the same characters in every scene. You plan it with the person, make one picture per character and place, save those pictures as elements, show the full price, and make the videos only after the person says yes. Every command here is the `oomo-creation` command-line tool; add `--json` when you need to read its answer.

## Rules for the whole skill

- **Money.** `oomo-creation image` and `oomo-creation video` spend credits. `oomo-creation price` does not. Never run a paid command until the person has seen its price in credits and then said yes. A yes to a plan that showed no price is not a yes to spend. If the person named a budget earlier ("up to 200 credits"), a price within it needs no new yes, but show it before you start. The only other exception is the single retry described under "When something goes wrong". This is the ask-before-spending skill's rule.
- **Price commands are free.** `oomo-creation price image ...` and `oomo-creation price video ...` start nothing and charge nothing. With `--json`, the answer holds the price in `price.credits` and the person's credits in `balance.credits`.
- **When to ask.** Ask the person only at the points marked **Ask**: the story questions (step 2), the plan and the picture price (step 4), keeping the pictures (step 5), the scene prices (step 6), after scene 1 when they chose to see it first (step 8), and when a failure needs their choice. Put every question for one point in one message, give a default for each, and accept "you choose".
- **Limits.** Read them from `oomo-creation models`. The numbers in this text are today's; when `models` says otherwise, it wins.
- **Language.** Talk to the person in their language. Spoken lines in the videos use that language unless they ask for another.
- **What the video model refuses.** Real people (the person, people they know, public figures), characters owned by someone else, sexual content and graphic violence. Do not plan them. If the person asks for them, say so plainly and offer another idea.
- **No real brands.** End every picture and scene prompt with "unbranded, no real brand names or logos", unless the person supplied a picture of their own product for it; then end it with "no other brand names or logos". Models paint real brands on products nobody named.
- **Signed in.** If a command says you are not signed in, ask the person to run `oomo-creation login` (it opens their browser), then go on.

## 1. Read the limits, the credits and the saved elements

Before planning, run:

- `oomo-creation models --kind video --json`. Use the model whose `default` is `true` if its `modes` include `reference_to_video`; otherwise the first model whose `modes` do. Note its `id`, the `duration` range (today 4 to 30 seconds), the `resolution` and `aspect_ratio` values, and the credits per second for each resolution in `prices.rows` (the rows whose `video_input` is `false`).
- `oomo-creation models --kind image --json`. Note the `id` of the model whose `default` is `true` and its credits per picture.
- `oomo-creation balance --json`. Note `credits`.
- `oomo-creation elements --json --limit 100`, then again with `--cursor <next_cursor>` until `next_cursor` is `null`. These are characters, places and props saved before. Each item's `id` is the picture's file ID, and its `element` holds the `name` and the `type`.

## 2. Ask about the story (**Ask**)

Send one message with these questions and their defaults:

1. **The story.** Ask for it in a few lines, or offer to write one from a theme. If the person gives only a theme, or says "you choose", write the story yourself.
2. **The look.** Offer drawn or animated looks: anime, comic, 3D animated film, clay, watercolor. Default: 3D animated film. Say in one sentence why a realistic look is a poor fit for people: the video model refuses character pictures that show a realistic human face, even pictures our own picture model made. Animals, robots and creatures may look realistic.
3. **The shape.** Tall (`9:16`, for phones) by default, or wide (`16:9`).
4. **The size.** Default: 4 scenes of about 8 seconds at `720p`. Give an estimate: the credits per second for that resolution times the seconds, plus the price of one picture per character and place. If that is more than the person's credits, make `480p` the default; if it still does not fit, fewer or shorter scenes. If even 3 scenes of 5 seconds at `480p` do not fit, say how many credits are missing and that credits come with a plan on the site (`oomo-creation balance` prints the link).
5. If `elements` found saved characters or places, ask whether any of them should be in this drama.

## 3. Write the plan

- **Title.**
- **Cast:** at most 4 characters. For each, a name and a look line: age, build, face, hair, clothes and their colors. The look line is copied word for word into every scene where the character appears, so write it once and keep it.
- **Places:** at most 3, each with a name and a look line.
- **Props:** only the ones the story turns on, each with a look line.
- **Scenes:** 3 to 6. For each: number, place, who is in it (at most 3 characters), what happens, the spoken lines, and the seconds.

Sizes that work:

- A scene is 4 to 30 seconds (the model's range). Most scenes fit in 5 to 12.
- Allow about 3 seconds for each short spoken line, and at most 3 lines in 8 seconds.
- A scene longer than about 8 seconds can hold 2 or 3 shots; give each shot its own seconds ("0-4 s", "4-9 s").
- 30 to 90 seconds in all suits a first episode. A story that needs more than 8 scenes becomes episodes: plan the first one only.
- Always give `--duration` a whole number of seconds. Never `auto`: an automatic length holds the price of the longest video and leaves the scene's timing to chance.

## 4. Price the pictures and show the plan (**Ask**)

List the pictures to make: one per character, place and prop that has no saved element. If there are none, show only the plan and the video estimate. Otherwise price one picture:

```bash
oomo-creation price image --model <image model id> --mode text_to_image --prompt "<one character prompt>" --json
```

Pictures from one model cost the same whatever their shape, so multiply its `price.credits` by the number of pictures.

Show the person, in one message:

- the plan from step 3;
- the pictures: how many, and their total in credits;
- an estimate for the videos (credits per second times the total seconds), marked as an estimate. The exact price comes in step 6, before any video is made.

Ask: "Shall I make the pictures?" The person may change the plan first; if they do, show it again with new prices.

## 5. Make or collect the pictures

**Making a picture.** Run `oomo-creation image` with:

- `--model`: the image model's `id`; `--mode text_to_image`; `--count 1`; `--max-credits`: the picture price from step 4; `--idempotency-key`: one per picture and try, such as `k7q2-pic-mara-try-1`.
- `--aspect-ratio`: `9:16` for a character, the drama's shape for a place, `1:1` for a prop.
- `--prompt`: for a character, the character alone, full body, standing, facing the viewer, on a plain light background in even light, then its look line and the drama's look. For a place, the place with nobody in it, then its look line and the drama's look. For a prop, the prop alone on a plain background. End each with "No text."

For example (the model, the price and the words are examples):

```bash
oomo-creation image --model gemini-3.1-flash-lite-image --mode text_to_image --count 1 --aspect-ratio 9:16 --max-credits 1 --idempotency-key k7q2-pic-mara-try-1 --json \
  --prompt "One character alone, full body, standing, facing the viewer, plain light gray background, even soft light. Mara: a woman in her thirties, short black hair, round glasses, green raincoat. 3D animated film look. No text."
```

A picture usually comes back in the same answer. If `job.status` is still `running`, run `oomo-creation jobs wait <job ID> --json` until it is done. In `job.results`, keep its `media_id` and its `page_url`. If `job.status` is `failed`, see "When something goes wrong". To look at the pictures yourself, save them with `oomo-creation download <job ID>` and open the files in `./oomo-creation/`.

**Using the person's own picture.** A picture of a real person cannot be a character picture: the video model refuses it. Offer to make a new character from a description instead. Other pictures (a drawing, a place, a prop) come in like this:

- A file on this computer: `oomo-creation upload ./drawing.png --json`. Use `media[0].id` when its `status` is `ready`. If it is `rejected`, show its `reject_reason`.
- A picture on the web: save it into the project folder first (for example with `curl -o`), then upload it as above.

Pictures must be PNG, JPEG or WebP, under 30 MB, and 300 to 6,000 pixels on each side.

**Check with the person (Ask).** Show every new picture at once, each as its `page_url` (or the saved file), and ask: "Keep these, or change any?" To fix one, price and then run `oomo-creation image` with `--mode image_edit`, the picture as `--ref-image <med_...>`, and the fix as the prompt; to start one again, use `--mode text_to_image`. Each new picture costs the picture price again: say that price in the message that offers the change, and make it only after a yes.

**Save the kept pictures.** For each picture the person keeps, run:

```bash
oomo-creation elements save <med_...> --name "Mara" --type character
```

The type is `character`, `place` or `prop`. The name is the character's or the place's name; if `elements` already has a different element with that name, add the drama's title in brackets. Save only the pictures the person keeps, so their elements stay tidy.

## 6. Price the scenes and get the yes (**Ask**)

Build each scene's command:

- `--model`: the video model's `id` from step 1, the same in every scene.
- `--mode reference_to_video`.
- `--ref-image`: the scene's pictures, one option each, in a fixed order: the scene's characters in cast order, then its place, then its props. Leave out pictures of characters who are not in the scene.
- `--prompt`: see below; at most 5,000 characters.
- `--duration`: the scene's seconds. `--resolution` and `--aspect-ratio`: the drama's, the same in every scene. `--audio`, so the spoken lines and sounds are made with the picture.

Writing the prompt:

- The video model numbers the pictures of each command in their `--ref-image` order: the first is `@Image 1`, the next `@Image 2`. The numbers start again in every scene.
- Begin with the drama's look, in the same words in every scene.
- Say who or what each picture is and what to take from it, for example: Mara is the woman in `@Image 1`: keep her face, hair and clothes.
- Add the look line of each character in the scene, word for word.
- Then what happens, shot by shot with their seconds, and how the camera moves.
- Put spoken lines in curly braces with the language before them: `Mara says in English: {The last ferry has gone.}`. Put sounds in angle brackets, `<rain on a tin roof>`, and music in round brackets, `(slow piano)`.
- Ask for no on-screen text unless the person wants some.

Price each scene. For example (the model, the IDs and the words are examples):

```bash
oomo-creation price video --model seedance-2.5 --mode reference_to_video \
  --ref-image med_01JD00000000000000000000A1 --ref-image med_01JD00000000000000000000B1 --ref-image med_01JD00000000000000000000P1 \
  --duration 8 --resolution 720p --aspect-ratio 9:16 --audio --json \
  --prompt "3D animated film look, soft evening light, warm colors. Mara is the woman in @Image 1: keep her face, hair and clothes. Teo is the boy in @Image 2: keep his face, hair and clothes. The place is the ferry dock in @Image 3: keep its layout and colors. Mara: a woman in her thirties, short black hair, round glasses, green raincoat. Teo: a boy of ten, curly brown hair, a yellow sweater too big for him, holding a paper lantern. 0-4 s: wide shot of the dock at dusk in the rain; Teo runs up to the ticket booth, out of breath. 4-8 s: close shot; Mara leans out of the booth window. Mara says in English: {The last ferry left an hour ago.} <rain on a tin roof> (quiet piano). No on-screen text."
```

Add up the scenes' `price.credits`. Show the person, in one message:

- each scene: its number, one line on what happens, its seconds and its credits;
- the total, the person's credits (`balance.credits`), and what would be left;
- if the total is more than the person has: how many credits are missing, and the choices: fewer or shorter scenes, `480p`, or adding credits on the site and coming back.

Ask: reply "yes" to make every scene, or "first" to make scene 1 alone and look at it before the rest. Any change after this (a scene, a length, the size) means new price commands and a new yes.

## 7. Make the scenes

For each approved scene, in order, run `oomo-creation video` with exactly the options of its price command (`video` instead of `price video`), and add:

- `--max-credits`: the scene's price from step 6. If the price has gone up, the command is refused with `price_changed` and nothing is charged. If it has gone down, the lower price is charged.
- `--idempotency-key`: one per scene and try, such as `k7q2-scene-3-try-1`, where k7q2 is a short random tag you make once for this drama. Same options, same key: if an answer is lost and you run the command again with its key, nothing starts or is charged twice. Changed options, or a deliberate new try, get a new key.
- `--json`, and keep each scene's `job.id`.

Do not add `--wait` here: start every scene first, then wait for them together. Tell the person once that the scenes take a few minutes and run a few at a time. If a command answers `too_many_jobs`, nothing was charged: wait (step 8) until one of the running scenes finishes, then run the command again with the same key.

## 8. Wait for the scenes and save them

```bash
oomo-creation jobs wait <job ID> <job ID> ... --json
```

It holds until every job's `status` is `succeeded` or `failed`, or 15 minutes have passed; run it again for the ones still running. Do not write to the person after each wait. Then save the finished scenes into the project folder:

```bash
oomo-creation download <job ID> <job ID> ... --to ./oomo-creation/<drama title>
```

If the person chose "first": when scene 1 has `succeeded`, save it and show it, and ask (**Ask**) whether to make the rest at the prices already shown, or to change something first (new price commands and a new yes).

## 9. Report

For each scene: its number, its one line, the saved file, the `page_url` of its result (a lasting link the person can open and share), its seconds and its `credits_charged`. Then the total charged, any `credits_returned`, and the credits left, from `oomo-creation balance`.

Also say:

- The scenes are separate videos, saved in order by job. These tools do not join them; any video editor can put them in order. If `ffmpeg` is on this computer and the person wants one file, offer to join them with it (this costs no credits).
- The characters and places are saved as elements, so a next episode can use them again.

## When something goes wrong

A job that fails has `status` `failed` and an `error` with a `reason` and a `message`; everything it held is returned by itself. A refused command starts nothing; with `--json` its `error` has a `code` and a `message`.

| What you get | What it means | What to do |
|---|---|---|
| Job failed, `content_refused` | The model refused the prompt or a picture. | Tell the person in plain words. Do not repeat it unchanged. Offer a change (the wording, the risky part, or a picture), then price it and ask before trying again. |
| Job failed, `vendor_failed` or `timed_out` | The model failed on its side. | Try once more with a new key and the same `--max-credits`, without asking: the failed try was returned in full. If it fails again, stop and tell the person. |
| Job failed, `invalid_input` | The model could not use an input. | Check the scene's pictures and settings, fix them, then price again and ask. |
| `insufficient_credits` | Not enough credits. Nothing was charged. | Show `needed` and `available`, and give the `billing_url` link. Offer a smaller plan. Wait until the person says to go on. Scenes already started keep going. |
| `price_changed` | The price went up since you showed it. Nothing was charged. | Show the new `price.credits` and ask. Then run with the new `--max-credits` and a new key. |
| `too_many_jobs` | The person already has `limit` jobs running. Nothing was charged. | Wait with `oomo-creation jobs wait`, then run the same command with the same key. No need to tell the person. |
| `rate_limited` | Too many commands in a minute. | Wait `retry_after_seconds`, then run the same command with the same key. |
| `model_daily_limit` | This model has made as many videos today as it may, for everyone together. Nothing was charged. | Tell the person it resets at `resets_at`. Offer the scene with another model (price it again and ask), or wait until then. Do not run it again before then. |
| `invalid_params` | A setting is not allowed. | Fix it from `issues` and `allowed`. If the fix changes the price (a length or a size), price it again and ask. Never change a setting without telling the person. |
| `media_not_ready` | A picture in `media_ids` is unknown, not checked yet, or was rejected. | Upload it again with `oomo-creation upload`. If a picture is rejected, show its `reject_reason` and replace it. |
| `vendor_error` | The model refused the job or could not be reached when it started. All credits were returned. | If `reason` is `content_refused`, do as for a refused job above. Otherwise wait a minute and try once more with a new key. |
| `duplicate_request` | A key was used before with other options. | Use a new key. |
| `not_signed_in`, `signed_out` or `unauthorized` | The sign-in is missing or has ended. | Ask the person to run `oomo-creation login`, then go on. |
| `internal` | Something went wrong on the app's side. | Run the same command once more with the same key. If it happens again, stop and give the person the request ID. |

Limits on trying again:

- At most one try again per scene without asking. After that, the person decides.
- Never try again at a higher price than the person approved.
- Never remake a scene that `succeeded` unless the person asks; a remake costs again, so price it and ask.
- When some scenes succeed and others cannot be fixed, report the finished ones with their files and links, say which failed and why, and that their credits came back.

## Commands this skill uses

`oomo-creation models`, `balance`, `elements`, `elements save`, `price image`, `image`, `upload`, `download`, `price video`, `video`, `jobs wait`, and `login` if the sign-in has ended.
