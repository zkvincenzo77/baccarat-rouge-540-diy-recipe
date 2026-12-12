# baccarat-rouge-540-diy-recipe

[![make.fun · u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670](https://make.fun/badge/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670.svg)](https://make.fun/bounty/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670?utm_source=github&utm_medium=readme&utm_campaign=u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670)
[![rank](https://make.fun/badge/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670/zkvincenzo77/baccarat-rouge-540-diy-recipe/rank.svg)](https://make.fun/bounty/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670)
[![reward](https://make.fun/badge/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670/zkvincenzo77/baccarat-rouge-540-diy-recipe/reward.svg)](https://make.fun/bounty/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670?utm_source=github&utm_medium=readme&utm_campaign=u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670)

A home recipe that rebuilds the Baccarat Rouge 540 scent from its nine
public notes, written to fit a 1000-character gate. It is an original
inspired-by formula, not the commercial one, and it is meant to be
mixed with nothing more exotic than a dropper, a small dark bottle,
and patience. The entry itself is 992 of the allowed 1000 characters:

> BACCARAT ROUGE 540-STYLE EDP, 25 ml at 20% - inspired-by, not the commercial formula.
> CONCENTRATE (100 drops = 5 ml, mix in this order): saffron 10% in DPG 8 drops (top); jasmine absolute 10% in DPG 12 (top); amberwood 30 (heart); ambergris tincture 3% 10 (heart); fir balsam 12 (base); cedarwood 10 (base); sugar cane absolute 6 (base); ambroxan 10% in DPG 8 (base); oakmoss absolute 10% in DPG 4 (base). Saffron-jasmine sparkles, amberwood-ambergris glows, base dries sweet and woody.
> SOURCE: any perfumery supplier; saffron, jasmine, ambroxan, oakmoss come pre-diluted in DPG.
> MACERATE: cap and rest 21 days in a cool dark place, shaking daily.
> DILUTE: add 20 ml perfumer's alcohol to the 5 ml concentrate for 25 ml at 20%; rest 7 days, filter if cloudy, bottle in dark glass.
> WEAR: 2 sprays on pulse points. SAFETY: patch-test one diluted drop, wait 24 h; low-atranol oakmoss only; alcohol is flammable - no flame, ventilate; store cool and dark, away from children; never on broken skin.

## The scent being imitated

Baccarat Rouge 540 is built on a contrast. It opens bright and
almost candied — a spicy-floral sparkle — and then settles into a
warm, radiant, woody amber that lasts for hours. The public note
list describes that arc in three layers, and the recipe keeps each
note in its published place:

- **Top — saffron and jasmine.** Saffron gives the dry, leathery
  spice that makes the opening recognisable; jasmine gives it lift
  and a clean floral brightness. Together they are the first thing
  smelled and the first thing to fade.
- **Heart — amberwood and ambergris.** This is the identity of the
  fragrance: a glowing amber-woody accord with a salty, skin-like
  depth underneath. If the heart is wrong, nothing else can save
  the imitation.
- **Base — fir balsam, cedar, sugar cane, ambroxan, oakmoss.** The
  drydown people remember: resinous warmth, dry wood, measured
  caramel sweetness, a mineral amber glow, and an earthy fixative
  holding it all on skin.

## Why the concentrate is exactly 100 drops

Every material is dosed in drops out of a 100-drop concentrate, so
each drop count is also a percentage of the blend. That choice does
three jobs at once. First, it is measurable: a home blender with a
dropper can reproduce the formula exactly, batch after batch, with
no scale and no guesswork. Second, it is honest arithmetic: 100
drops is 5 ml by the recipe's own convention, and 5 ml of
concentrate plus 20 ml of perfumer's alcohol is 25 ml at exactly
20% — the stated eau de parfum strength falls out of the numbers
instead of being asserted. Third, it makes the shape of the scent
legible at a glance: 20% top, 40% heart, 40% base, with amberwood
the single largest material at 30 drops because the amber spine is
what the fragrance is.

Four materials arrive pre-diluted in DPG, and the recipe says so
outright, because dosing them neat at home is unrealistic: saffron
is far too potent drop-for-drop, jasmine absolute is heavy and
expensive, ambroxan is a crystalline solid, and oakmoss absolute is
thick and restricted. Naming the dilutions is what separates a
recipe someone can actually mix from a note list with numbers
attached.

## Maceration, dilution, and the calendar

The concentrate rests 21 days, shaken daily, in a cool dark place.
That is longer than a fresh citrus blend needs, deliberately:
amberwood and fir balsam marry slowly, and the third week is where
the blend stops smelling like its ingredient list and starts
smelling like a perfume. After dilution to 20%, the finished scent
rests 7 more days so the alcohol integrates and the first spray
does not read as solvent. Filtering is mentioned only as a
contingency — if cloudy — because that is the one thing that
actually goes wrong at bottling, and a beginner deserves to know
it is normal and fixable.

## Safety, including the oakmoss trap

The safety line covers the four things any home recipe owes its
reader: a 24-hour patch test, flammable alcohol kept away from
flame, ventilation while mixing, and cool dark storage away from
children and broken skin. It also names the trap specific to this
scent: ordinary oakmoss is restricted under IFRA rules, so the
recipe specifies low-atranol oakmoss only, and keeps it at just 4
drops — enough to anchor the base, not enough to dominate it.

## Fitting 1000 characters

The gate allows 1–1000 UTF-8 characters; the recipe uses 992. The
budget is spent in the order a reader needs it: what it is, the
full formula with places labelled, where to buy the materials, how
long to wait, how to dilute, how to wear it, and how not to hurt
yourself. The eight spare characters are headroom, not waste —
proof the text was fitted to the limit rather than truncated by it.

## Running the entry program

`main.py` validates the recipe and writes it to `/output/entry.txt`
(the directory can be overridden with the `ENTRY_OUTPUT_DIR`
environment variable for local testing):

```sh
python3 main.py
```

Before writing, the program checks itself against the brief:

- gate: 1–1000 characters, ASCII only, non-blank
- all nine public notes present, each in the text
- all four safety items present (patch-test, flammable, ventilate, store)
- all four process sections present (CONCENTRATE, MACERATE, DILUTE, SAFETY)
- the drop counts in the concentrate line sum to exactly 100

The program is deterministic — no network, no randomness, no clock —
so two runs produce byte-identical output: the same 992-character
recipe, every time.
