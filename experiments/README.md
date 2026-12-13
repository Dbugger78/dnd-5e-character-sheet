# Level Up tab experiments

Work in progress. Not part of a release yet.

`Level-Up-experiments-v15.xlsx` is the v14 sheet with the old Level Up tab swapped out for three new versions so they can be compared:

- **Level Up A (Summary):** one page with a before → after banner, a table showing only what actually changes, the new features one per row, and a to-do list with no gaps.
- **Level Up B (Step by step):** a numbered list of everything to do this level, including each new feature, worked through top to bottom.
- **Level Up C (Class roadmap):** a table of levels 1–20 for your class with features, choices (subclass, ASI, spells) and resources at each level. Levels you already have are greyed out and the next one is green.

- **Level Up D (Checklist):** exactly what to do this level, each with a tick box. Unticked steps show what you'd miss out on (e.g. "You miss +2 to a stat"), and the top shows how many are done and what's left.

In the .xlsx download the Done column is a TRUE/FALSE dropdown. In Google Sheets select D9:D30 on that tab and use Insert → Tick box to turn them into tick boxes.

All four use the same class picker and none of them change your character.

## Automatic checklist (newest)

`Level-Up-auto-checklist-v15.xlsx` has a single Level Up tab that ticks itself:

- **Your classes:** tracks every class you have (up to 3) with level, subclass, hit die, spellcasting and warnings such as a missing subclass or failing a multiclass requirement.
- **Level BEFORE boxes:** if you levelled several times at once, type what each class was before and it lists every level in between. Leave them blank to check every level you have.
- **Checklist:** every choice for each level (HP, subclass, ASI/feat, fighting style, expertise, cantrips, spells, new spell levels, prepared spells, invocations / metamagic / infusions, Pact Boon, multiclass skill and requirements) is ticked automatically from what's filled in on the Create tab. Anything missing is marked ⚠ with what you're missing out on, and the top line lists everything still to do.
