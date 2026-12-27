# stylist

An agent skill that shops for clothes the way a careful person does: it opens the real
product page, looks at the photos, reads the size chart and the fabric line, selects
your size to see whether it is in stock, and checks that the shop takes returns — before
it recommends anything.

It works in any agent harness that reads `SKILL.md` skills and has a browser tool
(Claude Code, Codex, Cursor, Gemini CLI, OpenCode and others).

## What it does

- **Finds specific products**, not search links. Three to six picks, each checked on its
  own page, with the size to order.
- **Fits your body first.** It works from your measurements and the garments you already
  own that fit, compares them with the retailer's garment chart, and gives every pick a
  fit-risk rating of low, medium or high so you can see how likely a return is.
- **Asks only for the measurements the piece needs**, and shows you how to take them.
- **Handles sold-out items.** When something is gone in your size, it looks for the same
  piece elsewhere, then a sibling, then the closest match from another maker, and tells
  you exactly what differs.
- **Judges quality from the page**: fibre, cloth weight, construction — not the logo.
- **Respects your budget**, with value, core and investment picks inside your range.
- **Links only to retailers you can return to.** It reads the shop's own return policy
  first and keeps a ledger of the ones it has read.
- **Takes inspiration** — a photo, a link, a film — and turns it into a spec. If you have
  none, it helps you find a direction by looking at real examples.
- **Builds outfits when you ask**, considering colour, texture, pattern, formality,
  climate and the occasion.

It never checks out, logs in or enters payment details. It opens tabs; buying is yours.

## Install

With [skillshare](https://skillshare.runkids.cc):

```sh
skillshare install alex-roytikh/stylist-skill
skillshare sync
```

Update later with `skillshare update stylist-skill`.

Without it, clone the repository into your harness's skills folder, for example:

```sh
git clone https://github.com/alex-roytikh/stylist-skill ~/.claude/skills/stylist-skill
```

## Your data stays yours

The skill holds no personal data. It keeps what it learns about you in three plain
Markdown files that live on your machine:

| File | Holds |
|---|---|
| `fit-profile.md` | Measurements, garments that fit, size by brand, budget, preferences, style direction |
| `retailers.md` | Makers tried or ruled out, and the return policies that have been read |
| `shopping-log.md` | What was looked at, rejected and ordered, with return deadlines |

It looks for them in this order: paths named in your project's `AGENTS.md` or
`CLAUDE.md`; a `fit-profile.md` in the current project; then `$STYLIST_DATA_DIR` or
`~/.stylist/`. On first use it asks where to keep them and creates them from the
templates in `assets/`.

A project can map the three roles onto notes it already has. Add something like this to
the project's instructions:

```markdown
For clothing questions use the `stylist` skill. Its fit profile is `notes/fit.md`, its
retailer ledger is `notes/shops.md` and its shopping log is `notes/wardrobe.md`.
```

Searches and retailer sites receive product terms and a size filter. They never receive
your name, your photographs or the contents of your files.

## Layout

```
SKILL.md                     the workflow
references/body-fit.md       fit for your build, the fit-risk rating, what a tailor can fix
references/measurements.md   what each category needs and how to measure it
references/product-check.md  reading photos and size charts, quality markers, stock, the returns gate
references/inspiration.md    turning a reference into a spec; finding a direction
references/outfits.md        building an outfit on request
assets/                      templates for the three data files
```

## Licence

MIT.
