The technical reference for the character-file shapes the app reads. For a step-by-step setup, see [[Vault Setup]]; for how the Endeavour rules show up on the sheet, see [[Endeavour Rules]].

The app recognises several shapes, and they can all live in the same vault. The detected ruleset (a best guess) is shown on the start page and in the tooltip of the vault name in the header.

| Format | Recognised by | Typical vault |
| --- | --- | --- |
| [Native schema](#native-schema) | `type: character` / `item` / `spell` | plain D&D 5e |
| ["Endeavour"](#endeavour) | `type: character` plus Nimble attributes, tagged item notes | the Endeavour / Nimble campaign |
| [Legacy adapter](#legacy-adapter) | nested German `Attribute` / `Rettungswürfe` / `Fertigkeiten`, no `type:` | an older German vault |

## Native schema

The app's own frontmatter format (full shape in [`src/vault/types.ts`](https://github.com/WalSplitter/dnd-companion-web/blob/main/src/vault/types.ts)). Items and spells are separate notes, referenced from a character via `[[Wikilinks]]`:

```yaml
---
type: character
name: Elandra Windrider
class: [{ name: Wizard, level: 5, subclass: School of Evocation }]
species: Elf (High Elf)
background: Sage
alignment: Neutral Good
experience: 6500
abilities: { str: 8, dex: 14, con: 13, int: 17, wis: 12, cha: 10 }
proficiency_bonus: 3
saving_throw_proficiencies: [int, wis]
skill_proficiencies: [arcana, history]
skill_expertise: [arcana]
armor_class: 12
speed: 30 ft
hp: { current: 27, max: 38 }
hit_dice: { die: d6, total: 5, used: 1 }
inventory:
  equipped: ["[[Quarterstaff]]"]
  carried: ["[[Spellbook]]"]
currency: { gp: 45 }
spellcasting: { ability: int, slots: { "1": { max: 4, used: 1 } } }
spells_known: ["[[Fire Bolt]]"]
features: [{ name: Arcane Recovery, source: Wizard 1, description: "..." }]
---
```

Derived numbers (modifiers, saves, skills, passive perception, spell DC, …) are computed from these raw values (`src/rules/deriveStats.ts`), never stored. `speed` accepts feet (`30 ft`), metres (`9 m`, 1.5 m per square) or squares (`6 Felder`). See [`src/sample-vault/`](https://github.com/WalSplitter/dnd-companion-web/tree/main/src/sample-vault) for complete, Endeavour-flavoured examples.

### Biography

The **Biography** tab reads optional roleplay fields:

- `personality` (a list or a text), `ideals`, `bonds`, `flaws`
- `appearance`, either a text or a map such as `{ age: 112, height: 1,35 m, eyes: grau }` (`gender`, `age`, `size`, `height`, `weight`, `eyes`, `hair`, `skin`; other keys are shown as written)
- `backstory:`, or else the note body

The older German blocks `Persönlichkeit` (`Persönlichkeitsmerkmale`, `Ideale`, `Bindungen`, `Makel`) and `Aussehen` (`Geschlecht`, `Alter`, `Größe`, …) work too. The tab only appears when there is something to show.

### Party lineup

The **lineup** on the character list places each character by the main class: melee classes in front, skirmishers and support casters in the middle, full casters at the back. `formation: front | middle | back` (or `vorne` / `mitte` / `hinten`) overrides it.

### Journal

The **Journal** tab reads and writes a `journal:` list (oldest first). It lives on `Tagebuch <Name>.md` in the character's folder, linked back with `Charakter: "[[<character file name>]]"`; the app creates that note with the first entry. A `journal:` on the character's own file, or on any other back-linked note, is used instead.

| Key | Meaning |
| --- | --- |
| `kind` | `note` (default), `quest`, `npc`, `place`, `loot`, `lore` |
| `text` | Markdown, `[[Wikilinks]]` allowed |
| `title` | optional |
| `session` | session number, optional |
| `date` | `YYYY-MM-DD`, optional (quoted, so YAML keeps it as text) |
| `pinned` | `true` keeps it at the top |
| `done` | `true` for a completed quest |

A bare string in the list is read as a plain note. The whole list is rewritten when an entry changes; `false` flags are left out.

### Campaign log

The [[Campaign Log]] is one note for the whole vault: the first note with `type: campaign-journal`, else one named `Kampagnenbuch.md`. Without one, the app creates it with the first entry, one folder above the folder holding the character folders (`Kampagne/Gruppe/<Name>/` → `Kampagne/Kampagnenbuch.md`), or in the vault root.

```yaml
---
type: campaign-journal
title: Die Schatten über Dornfurt   # optional, shown in the banner
dm:
  - LorenJaffrey                    # GitHub logins; a leading @ is allowed
journal:
  - session: 7
    date: '2026-10-02'
    kind: quest
    title: Zum Steinkreis
    for: ["[[Aldric von Hohenwacht]]"]
    text: |-
      …
---
```

`journal:` uses the keys of the character [journal](#journal), plus `for:`: the characters (links or names) an entry is meant for. Without `for:`, it's for the whole party. `dm:` only matters for vaults from GitHub; while it's empty, the first account with push access can claim it in the app.

### Class progression

The **Skill tree** tab reads the class note's first table with a `Stufe` / `Level` column and a `Merkmale` / `Features` column (any table in the body; the app's own notes keep it under `## Klassentabelle`):

- Feature cells are comma-separated `[[Links]]` (`\|` escapes an alias pipe inside a table), optionally followed by a rank (`(2)`). The same link on several levels forms one feature with ranks.
- The link to the note named in `Name_Subklassen` (or to `Subklasse` / `Subclass`) is the subclass choice; later links to it, and text cells containing `Merkmal` (`Merkmal: Kampfarchetyp`, `Pfadmerkmal`), are the subclass's features of that level.
- The chosen subclass (`class[].subclass`) is a note with its own `Stufe` / `Merkmal` table; its features replace those rows, its extra columns add values.
- Extra columns are values per level. Dataview cells are evaluated for simple expressions: `this.path.to.value`, string and number literals joined with `+`. Anything else, empty cells and `0` are skipped.
- Each feature's description, usage, options (`## Optionen` list) and icon (`Icon:`) come from its note, else from the character's own `features` entry of the same name.
- Without a table, the character's `features` whose `source` names the class and a level (`Waldläufer 2`) are used.

Both rulesets read the same format, so the old German vault's class tables work as they are.

### Templates

Notes under a path containing `vorlage` (e.g. `Kampagne/Gruppe/_Vorlage Charakter/`) are treated as blank templates: they never show up as characters or spells, even with `type: character`, but links to them still resolve.

### Inventory and linked notes

The `inventory` lists can be edited in the app: items are searched in the vault, added to either list, removed, and moved between `equipped` and `carried`; the whole block is written back.

`endeavour_inventory`, `inventory`, `currency`, `spellcasting` and `spells_known` don't have to live on the character's own file: they are also read from separate notes that link back via `Charakter: "[[<character file name>]]"`. A field set directly on the character's file always takes priority.

## Endeavour

A from-scratch Nimble ruleset. It uses the native `type: character` marker but a genuinely different underlying ruleset, layered on additively:

- **Items** are detected by tag (`Gegenstand/Waffe|Rüstung|Schild|Magischer_Gegenstand|Behälter|Ausrüstung`, bare `Werkzeug`) and kept in their own collection, because the tag scheme overlaps with the legacy adapter's weapon/armour detection.
- **Slot-grid inventory** (`endeavour_inventory`): containers have a `Plaetze` capacity; items cost one or more slots and are placed as tiles. Container contents are written back to the owning file.
- **Attributes and skills** (`nimble_attributes` / `nimble_skills`): eight attributes valued −5…+5 and used directly as the roll modifier, with the 18 skills reassigned to the attribute that governs them. `abilities` / `proficiency_bonus` are optional: armor class is the worn armor's `RK`, initiative is split into turn order (IN) and starting AP (BW), and the spell DC is `8 + attribute` without a proficiency bonus.
- **Armor and evasion**: `armor: "[[Kettenhemd]]"` (or `Rüstung:`) links the worn armor note; its "Max BW" (`BW_cap` on the note) caps the BW part of the evasion value (`10 + BW`). The cap is never read from the character file itself. `shield: "[[Holzschild]]"` (or `Schild:`) links the shield, whose `RK` is only the Block bonus.
- **Equipment**: a character screen with body slots for head, necklace, armor, belt, boots, cloak, shield, gloves and two rings (`head`, `cloak`, `gloves`, `belt`, `boots`, `necklace`, `rings` on the character, German keys accepted) plus the weapons in `attacks`. Equipping moves an item out of its container (equipped gear takes no slots); a taken slot swaps the old item back. Wearables are assigned to a slot by a `Trageplatz:` field, a `Gegenstand/Kleidung/<Platz>` tag, or a magic item's `Art`; armor with a `Trageplatz` (e.g. a helm with `Trageplatz: Kopf`) goes to that slot instead of the body. The silhouette shows the body armor by its `Klasse` (clothing, `Leicht`, `Mittel`, `Schwer`) and the weapon by its `Gegenstand/Waffe/<Form>` tag or name; a second one-handed weapon goes into the off hand when no shield is carried.
- **TP / RP without hit dice**: Nimble characters have no hit dice (a `hit_dice` block is ignored). Level 1 grants `(BasisTP + KO) × 2` TP and every further level `BasisTP + KO`, so max TP is `(level + 1) × (BasisTP + KO)`; RP likewise with `BasisRP` and half EN rounded down. `BasisTP` / `BasisRP` are read from the note named like the class (a subclass note's own values add on top). Without a class note declaring them, the sheet's own `hp.max` / `resilience.max` are used.
- **Weapon attacks**: `attacks: ["[[Kampfstab]]", "[[Dolch]]"]` links weapon notes; damage, damage type, range and properties come from the note, the bonus from the attributes (melee and thrown ST, ranged GE, `Finesse` the higher of ST/GE). A note with both a melee and a ranged profile yields two attacks ("Dolch" and "Dolch (Wurf)"). Written-out attack objects still work for attacks without a note.
- **Class notes**: besides the pools, the note named like the class supplies `Kernattribute` (highlighted as core attributes), `Rettungswürfe.Vorteil` / `.Nachteil` (those saves are rolled with advantage/disadvantage by default) and `Übung.Waffen` / `.Rüstungen` (listed on the Senses & Languages card).

## Legacy adapter

An older vault predating this app uses a different schema with no `type:` marker: nested `Attribute` / `Rettungswürfe` / `Fertigkeiten` objects, Dataview-flavoured formulas, and items in markdown tables inside a linked `Inventar <Name>.md`. The app detects it structurally (skipping the blank sheets in `vorlage` folders) and normalises it on the fly; nothing in the source vault is modified except through explicit edits.

This adapter is best-effort, not full fidelity:

- Hit die comes from the linked class file's `Trefferwürfel`, falling back to `d8`.
- Feature descriptions use the first summary line of the linked feature note.
- Armor class is `Natürliche_Rüstung + Zusätzliche_Rüstung + DEX modifier` when present, otherwise `10 + DEX modifier`; equipped-armour item stats are not cross-referenced.
- Inventory and currency come from a sibling file whose `Charakter` field links back to the character.
- Spellcasting is read from the character file or a linked spell sheet, whichever carries `Zauber` / `Zauberplätze`.

To move such a sheet to the Endeavour format, see [[Migrating from the Legacy Format]].

---

Back to [[Home]]
