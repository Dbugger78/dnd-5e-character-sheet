# D&D 5e Character Sheet for Google Sheets

A character sheet for Dungeons & Dragons 5th Edition (2014 rules) built in Google Sheets. You pick your race, class, background, stats and gear from dropdowns on one tab, and the sheet works out the numbers (modifiers, proficiency, AC, HP, attacks, spell save DC, spell slots and so on). It then lays everything out on a character sheet you can print.

**Latest version: v15.** Older versions are kept in the [`versions`](versions) folder for anyone who wants them.

---

## Getting the sheet

**You need your own copy.** The original is a template. Don't request edit access to it. Make a copy and fill that in.

### Option 1: Google Drive (easiest)

1. Open the v15 copy link: **[Make a copy of v15](https://docs.google.com/spreadsheets/d/1I_E9af-qajppjWIs33wIJ-ufcUM5ys_Yr0gEgf6Q500/copy)**
2. Click **Make a copy**. A copy is saved to your own Google Drive.
3. Rename it to your character's name and start filling it in.

### Option 2: Download from GitHub

1. Download [`DnD-5e-Character-Sheet-v15.xlsx`](versions/DnD-5e-Character-Sheet-v15.xlsx) (click **Download raw file** on that page).
2. In Google Drive, click **New → File upload** and pick the file.
3. Open it with Google Sheets, then use **File → Save as Google Sheets**.

The sheet relies on Google Sheets functions (`FILTER`, `REGEXMATCH`, `LAMBDA` and others). It won't work properly in Excel or LibreOffice, so use Google Sheets.

---

## How to use it

| Tab | What it's for |
|---|---|
| **Guide** | Short instructions. Read this first. |
| **Create** | Where you make your character. Everything you choose goes here. |
| **Character** | The finished sheet. Don't type in it. It fills itself in from Create. |
| **Level Up** | Pick a class and it shows what changes at your next level, plus a checklist. |
| **Spells** | The spell list your character can choose from. |

The other tabs hold data (races, classes, spells, items and so on) and the calculations. You don't need to touch them.

**Basic steps**

1. On **Create**, pick your race, class(es) and level, background and alignment.
2. Enter your ability scores (rolled, point buy or standard array, as your DM allows).
3. Choose skills, subclass, fighting style, feats, equipment, spells and magic items where the sheet asks for them.
4. Check the **Character** tab. If something says *check*, *too high* or shows a warning, go back to Create and fix it.
5. Print the Character tab: **File → Print**, fit to width.

**Levelling up:** change your level on Create, then use the **Level Up** tab to see what's new (HP, features, spells, ASIs) and what you still need to choose.

**Optional rules (section 12 of Create):** if your DM allows it, type your rolled HP for each level (CON is added for you), move your racial bonuses Tasha's-style, or swap your background and race skills. Leave them blank for the normal rules.

The sheet does the maths, but the choices are yours. It won't pick spells, feats or subclasses for you. Your DM's rulings always win over the sheet.

---

## What's included

- Every official class and subclass from the 2014 books, including Artificer and multiclassing
- Races from the PHB, Volo's, Mordenkainen's, Monsters of the Multiverse and setting books, plus Custom Lineage
- Spell slots worked out for single class, multiclass and Pact Magic, shown as fill-in circles for printing
- Spells from other lists where a race or feat allows it (High Elf, Magic Initiate, Pact of the Tome, Magical Secrets and others)
- Weapons and armour, including firearms and exotic weapons
- Magic items with attunement tracking and automatic bonuses (AC, saves, spell attack, ability score items)
- Wild Shape helper for Druids, with CR, swim and fly limits by level
- A Level Up helper
- Optional rules: rolled HP per level, Tasha's racial bonus swap, custom background and race skills
- Items & Loot and Notes boxes on the printed sheet

---

## Versions

| Version | Main change |
|---|---|
| v15 | Optional rules (rolled HP, Tasha's bonuses, skill swaps), Items & Loot and Notes on the printed sheet |
| v14 | Magic items, more races, Wild Shape, Level Up tab |
| v13 | Printable spell slots, cross-class spell access, fixes |
| v12 | More races |
| v11 | All subclasses |
| v10 | Character page redesigned to look like the official sheet |
| v9 | Reworked layout, tested across many builds |
| v8 | Cleaner Create tab |
| v7 | Multiclassing |
| v6 | Subclass features and proficiencies |
| v5 | Artificer and more class content |
| v4 | Items and class options (invocations, metamagic, etc.) |
| v3 | Personality and backstory page |
| v2 | Features and spells pages on the character sheet |
| v1 | First version |

Every version is in [`versions`](versions) as an .xlsx file. Upload it to Google Drive the same way as above.

---

## Credits

- Sheet design, formulas and layout by **[Dbugger78](https://github.com/Dbugger78)**.
- Dungeons & Dragons and all related rules, names and game content belong to **Wizards of the Coast**.

---

## Copyright and legal

**Wizards of the Coast.** This is unofficial Fan Content permitted under the [Fan Content Policy](https://company.wizards.com/en/legal/fancontentpolicy). It is not approved or endorsed by Wizards. Portions of the materials used are property of Wizards of the Coast. ©Wizards of the Coast LLC. Dungeons & Dragons, D&D and their logos are trademarks of Wizards of the Coast LLC.

**SRD 5.1.** This work includes material taken from the System Reference Document 5.1 ("SRD 5.1") by Wizards of the Coast LLC, available at <https://dnd.wizards.com/resources/systems-reference-document>. The SRD 5.1 is licensed under the Creative Commons Attribution 4.0 International License, available at <https://creativecommons.org/licenses/by/4.0/legalcode>.

Content from outside the SRD (other subclasses, races, spells and items) appears only as names and short summaries so the sheet can do its job. For the full rules, use the books. If you play with this content, you should own the books it comes from.

**This sheet.** The spreadsheet itself (its design, layout, formulas and original text) is © 2026 Dbugger78. You're free to make copies for your own games and share the link with your group. Don't sell it, and don't re-upload it as your own. See [LICENSE.md](LICENSE.md).
