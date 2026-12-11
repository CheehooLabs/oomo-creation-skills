# Oomo skills for Claude Code

These skills teach Claude Code to make AI videos and pictures with Oomo, through the
`oomo-creation` command-line tool. Each one names the exact commands to run, and every one
follows the same money rule: tell the price in credits and wait for a yes before spending.

## Set up

```bash
npm i -g oomo-creation
oomo-creation login
npx skills add CheehooLabs/oomo-creation-skills
```

`oomo-creation login` opens your browser to sign in with Google. There is no key to copy.
New accounts start with no credits: start the free trial or a plan at
https://app.oomotv.com/app/billing.

## The skills

| Skill | What it is for |
|---|---|
| `ask-before-spending` | The money rule, and the short path from a request to a saved video or picture. |
| `short-drama` | A short drama: a few scenes, one video each, with the same characters in every scene. |
| `product-ad` | A short product ad, and matching pictures, made from the person's own product photos. |
| `same-characters` | Keeping characters, places and products the same across scenes, with saved elements. |

Then ask Claude Code for what you want, for example "Make a 30-second drama about a lighthouse
keeper and her cat" or "Make an ad for this water bottle from ./photos".

## What it costs

Every video and picture costs credits. Claude runs `oomo-creation price` first, which starts
nothing, tells you the price and waits for your yes. The tool will not start a video or a picture
without `--max-credits`, the price you agreed to, and the app refuses to charge more than that.

## Read a skill without installing it

```bash
oomo-creation skills
oomo-creation skills show short-drama
```
