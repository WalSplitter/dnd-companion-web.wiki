Older character sheets from the German character sheet template (*Character Sheet Vorlage*: no `type:` field, nested `Attribute` / `Rettungswürfe` / `Fertigkeiten` / `Hintergrund` blocks, i.e. attributes, saving throws, skills, background) **still work**. The app recognises them automatically and shows them as a character. You only need to migrate if you want the full Endeavour features.

## Do I need to migrate?

| | Legacy sheet | Endeavour sheet |
| --- | :---: | :---: |
| Shows up in the character list | ✅ | ✅ |
| TP, temp TP, hit dice, exhaustion, luck points, spell slots, coins editable | ✅ | ✅ |
| Nimble attributes (−5…+5) and skills | ❌ D&D values | ✅ |
| Resilience points (RP) | ❌ | ✅ |
| Slot-grid inventory with drag & drop, search, charges | ❌ table only | ✅ |
| Evasion with *Max BW*, rests by Endeavour rules, mana | ❌ | ✅ |

The legacy support is **best-effort**: armour class, hit die and feature texts are approximated, and the old Dataview formulas are not evaluated.

## How the app reads a legacy sheet

A note counts as a legacy character when it has **all four** of these blocks: `Attribute`, `Rettungswürfe`, `Fertigkeiten` and `Hintergrund`.

| Legacy field | Shown as | Notes |
| --- | --- | --- |
| `Hintergrund.Name` | name | falls back to the file name |
| `Hintergrund.Klasse` / `Subklasse` / `Volk` / `Herkunft` / `Gesinnung` | class, species, background, alignment | |
| `Hintergrund.Bild` | portrait | |
| `Stufe` | level | proficiency bonus is derived from it |
| `Attribute.Stärke` … `Charisma` | ability scores | D&D scale (3–20) |
| `Rettungswürfe.<attribute>` | saving throw proficiency | value > 0 = proficient |
| `Fertigkeiten.<skill>` | skills | 1 = proficient, 2 = expertise |
| `Gesundheit.TP` / `MaxTP` / `TempTP` | hit points | |
| `Gesundheit.TW` | remaining hit dice | die size comes from the class note's `Trefferwürfel` (default d8) |
| `Bewegung` | speed | in squares |
| `Übung.Sprachen` / `Übung.Werkzeuge` | languages, tools | |
| `Merkmale`, `Talente` | features | description = first line of the linked note |
| `Waffen` | attacks | from the linked weapon notes |
| `InputData.ErschöpfungsPunkte` | exhaustion | |
| `InputData.GlücksPunkt1` … `5` | luck points | |
| `Zauber` / `Zauberplätze` | spells, spell slots | on the character or on a spell sheet with `Charakter:` |
| `Inventar <Name>.md` → tables *Am Körper* (worn) / *Rucksack* (backpack) | inventory | |
| `Inventar <Name>.md` → `Geld.GM` / `SM` / `KM` | coins | gold, silver, copper |

## Migrating to the Endeavour format

The two formats are based on **different rules**, so this is not a 1:1 copy. Attributes, skills and TP/RP have to be set up again according to the Endeavour rules. Ideally, do this together with the DM.

### 1. Create a new character note

Create a new note (e.g. `Kampagne/Gruppe/<Name>/<Name>.md`) and use the character example from [[Vault Setup#characters]]. Carry over these fields:

| From legacy | To Endeavour |
| --- | --- |
| `Hintergrund.Name` | `name` |
| `Hintergrund.Klasse` + `Stufe` | `class: [{ name: …, level: … }]` |
| `Hintergrund.Volk` / `Herkunft` / `Gesinnung` | `species` / `background` / `alignment` |
| `Hintergrund.Bild` | `portrait: "[[image.png]]"` |
| `Übung.Sprachen` | `languages` |
| `Gesundheit.TP` / `TempTP` | `hp: { current, temp }` |
| `InputData.ErschöpfungsPunkte` | `conditions: { exhaustion }` |
| `Merkmale` / `Talente` | `Merkmale` (links to `Merkmal` notes), or `features` (with `name`, `source`, `description`, `usage`) |

### 2. Set up the new values

These have **no** legacy equivalent and must be determined by the Endeavour rules:

- `nimble_attributes`: the eight attributes St, Bw, Ko, Ge, In, Vs, Pr, En (−5…+5)
- `nimble_skills`: skill values
- `resilience: { current, max }`
- `armor: "[[<armour note>]]"`, and `shield: "[[<shield note>]]"` if the character carries one
- `attacks: ["[[<weapon note>]]", …]`: links to the weapon notes (the app calculates the attack bonus)
- `hp.max` and `resilience.max`, unless the class note provides `BasisTP` / `BasisRP` (see [[Endeavour Rules#tp-and-rp]])

`Attribute` (ability scores), `Übungsbonus` (proficiency bonus) and `Rüstungsklasse` (armour class) from the old sheet are **not** carried over: armour class, initiative and spell DC are calculated from `nimble_attributes` and the linked armour (see [[Endeavour Rules]]).

### 3. Move the inventory

Create `Inventar <Name>.md` with `Charakter: "[[<Name>]]"` and an `endeavour_inventory` block (see [[Vault Setup#inventory-and-coins]]).

- The old tables *Am Körper* (worn) / *Rucksack* (backpack) become containers with items.
- `Geld.GM` / `SM` / `KM` becomes `currency: { gp, sp, cp }`.
- Items need an Endeavour item note (tag `Gegenstand/…`, item). Anything that doesn't have one yet can be added as a temporary item for now (`name` + `plaetze`).
- Worn armour, the shield and wielded weapons go on the sheet (`armor`, `shield`, `attacks`), **not** into a container. Equipped gear takes no slots.

Tip: create an **empty** inventory note, open the character in the app with **Edit mode** on and add the items via the search. The app writes the YAML for you.

### 4. Move spells (casters only)

Create a spell sheet with `Charakter:`, `spellcasting` and `spells_known` (see [[Vault Setup#spells]]). Spells need `type: spell` notes.

### 5. Retire the old sheet

Once the new sheet looks right in the app, **move the old legacy files out of the vault folder** (or delete them). Otherwise the character appears twice in the list.

---

Next: [[FAQ and Troubleshooting]] · Back to [[Home]]
