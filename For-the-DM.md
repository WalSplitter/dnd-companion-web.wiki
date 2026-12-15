This page is for whoever maintains the shared vault: items, spells, classes and rules. Everything you put in the vault correctly shows up for every player automatically: in the inventory search, as hover previews and in the calculations.

> 📜 To keep quests, people and places for the whole party, use the [[Campaign Log]]: you write it in the app, and every player sees it in their journal.

> 🎲 At the table, the [[DM Tools]] track initiative, balance encounters, roll in secret and come up with NPCs, taverns and loot.

> 💡 The app only reads **frontmatter** (the YAML between the `---` lines). The note body is yours: infoboxes, Dataview, images, whatever you like for Obsidian. For spells and features, the body becomes the description in the app.

## Items

An item is recognised by its **tag**. Its name in the app is the **file name**, so `Langschwert.md` (longsword) is linked as `[[Langschwert]]`.

Tags and field names stay German, as in the vault. `Gegenstand` means item.

| Tag | Kind |
| --- | --- |
| `Gegenstand/Waffe/…` | weapon |
| `Gegenstand/Rüstung` | armour |
| `Gegenstand/Schild` | shield |
| `Gegenstand/Behälter` | container |
| `Gegenstand/Magischer_Gegenstand` | magic item, potion |
| `Gegenstand/Ausrüstung`, `Werkzeug` | equipment, tools |

### Fields for every item

| Field | Meaning | Example |
| --- | --- | --- |
| `Plaetze` | slots the item takes in a container | `2` |
| `Stapelgroesse` | pieces that share one slot | `10` (chalk) |
| `Größe` | size, checked against a container's `MaxGroesse` | `Klein` (small), `Mittel` (medium), `Groß` (large), `Sehr groß` (huge) |
| `Kosten` | price, shown in the detail view | `25 GM` (gold pieces; `SM` silver, `KM` copper) |

**Always set `Plaetze`.** It's the value the inventory relies on. Without it, the app has to estimate the slot cost.

### Weapons

```yaml
---
tags:
  - Gegenstand/Waffe/Nahkampfwaffe
  - Gegenstand/Waffe/Schwert
Reichweite: 1,5(1)
Schaden: 1d8
Schadensart: "[[Hiebschaden]]/[[Stichschaden]]"
Rüstungsdurchschlag: 0
Eigenschaften: ["[[Finesse]]", "[[Parade]]", "[[Vielseitig]]"]
Mindeststärke: 0
Hände: 1
Plaetze: 2
Stapelgroesse: 1
Kosten: 25 GM
---
```

The fields are range (`Reichweite`), damage (`Schaden`), damage type (`Schadensart`), armour penetration (`Rüstungsdurchschlag`), properties (`Eigenschaften`), minimum strength (`Mindeststärke`) and hands (`Hände`). For ranged or thrown weapons, add the ranged damage `SchadenFern`, its type `SchadensartFern` and the ranges `Range1` / `Range2` / `Range3`.

Weapon properties (`[[Finesse]]`, …) are notes of their own. Players see them as hover previews.

### Armour

```yaml
---
tags:
  - Gegenstand/Rüstung
RK: 5
Mindeststärke: 2
BW_cap: 2        # "Max BW": caps the wearer's evasion
Plaetze: 3
Kosten: 50 GM
---
```

`RK` and `BW_cap` only count for the armour a character links with `armor: "[[…]]"` on their sheet. `RK` becomes the character's armour class (damage reduction).

### Shields

```yaml
---
tags:
  - Gegenstand/Schild
RK: 1
Plaetze: 2
Kosten: 10 SM
---
```

A shield's `RK` never raises the armour class by itself. It's the bonus a player adds with **Block** (reaction), shown as a badge on the sheet.

### Helmets, cloaks, gloves, belts, boots, necklaces and rings

Players can equip these into the body slots of their character screen. The app needs to know which slot an item goes into. Any one of these works:

- a **`Trageplatz:`** (wear slot) field on any item: `Kopf` (head; also `Helm`, `Hut`, `Kapuze`, `Krone`, `Stirnreif`), `Umhang` (cloak; also `Mantel`), `Handschuhe` (gloves; also `Armschienen`), `Gürtel` (belt), `Stiefel` (boots; also `Schuhe`), `Halskette` (necklace; also `Amulett`), `Ring`, `Kleidung` (clothing, worn on the body instead of armour). The English words (`head`, `cloak`, `gloves`, `belt`, `boots`, `necklace`, `ring`, `clothing`) work too.
- a tag **`Gegenstand/Kleidung/<slot>`**, e.g. `Gegenstand/Kleidung/Stiefel`
- for magic items, an **`Art:`** (kind) that names the slot, e.g. `Art: Ring` or `Art: Wundersamer Gegenstand (Amulett)`

```yaml
---
tags:
  - Gegenstand/Ausrüstung
Trageplatz: Handschuhe
Plaetze: 1
Kosten: 1 GM
---
```

Without any of these, the item can't be equipped. Worn accessories don't change any values on the sheet yet.

Armour works the same way: a helmet written as armour (`Gegenstand/Rüstung` with `Trageplatz: Kopf`) goes into the head slot instead of the body slot.

The figure on the character screen shows what is worn: the body armour by its `Klasse` (`Leicht` light, `Mittel` medium, `Schwer` heavy, or clothing), the weapon by its tag `Gegenstand/Waffe/<type>` (e.g. `Schwert`) or its name (sword, dagger, axe, mace, staff, polearm, bow, crossbow).

### Containers

```yaml
---
tags:
  - Gegenstand/Behälter
Plaetze: 1          # capacity: slots inside
MaxGroesse: Klein   # largest item size allowed inside
Kosten: 5 SM
---
```

The app won't let players put more into a container than `Plaetze` allows, or an item larger than `MaxGroesse`.

An item's size is its **slot count** (rule note *Gegenstandsgrößen*, item sizes): 1 = `Klein` (small), 2 = `Mittel` (medium), 3 = `Groß` (large), 4 or more = `Sehr groß` (huge). Backpacks allow large at most (rule note *Gepäck*, pack: size 3), so an item with `Plaetze: 4` fits into no backpack. If the rules list an item as large (e.g. the tent), its note needs `Plaetze: 3`.

### Charges and stacks

Consumables with charges (torches, throwing knives, chalk) use `Stapelgroesse`. How many are left is stored **per character** in their inventory note, not on the item, so every player tracks their own.

## Temporary items from players

If players need something that isn't in the vault yet, they can create a **temporary item** (name + slots). It carries a *Temporary* badge and is stored only in that character's inventory note:

```yaml
- name: Dwarven hip flask
  plaetze: 1
```

When you create a real note for it, the temporary entry is **not** replaced automatically. Either replace the line with a link (`- '[[Dwarven hip flask]]'`) in the inventory note, or have the player remove the temporary item in the app and add the real one via the search.

Tip: search all inventory notes for `name:` to find open temporary items.

## Spells

```yaml
---
type: spell
name: Brennende Hände
level: 1                 # 0 = cantrip
school: Feuer          # fire
casting_time: 1 Aktion # 1 action
actions: 1
range: 4,5 m
components: [V, S]
duration: Sofort       # instantaneous
classes: [Arkanist]
target_kind: area        # single | area
damage: 3d6
damage_type: Feuerschaden   # fire damage
---
Description of the spell…
```

For damage that grows with character level, add `damage_scaling` (see `Flammenpfeil` in the sample vault).

## Classes

A note named like the class lets the app calculate TP and RP maximums, mark core attributes (`Kernattribute`), roll class saves (`Rettungswürfe`) with advantage (`Vorteil`) or disadvantage (`Nachteil`) and show weapon and armour training (`Übung.Waffen` / `.Rüstungen`):

```yaml
---
tags:
  - Regeln/Endeavour/Charakter/Klasse
BasisTP: 2
BasisRP: 0
Kernattribute: ["[[Verstand]]", "[[Entschlossenheit]]"]
Übung:
  Waffen: ["[[Einfache Waffen]]"]
  Rüstungen: [keine]   # none
Rettungswürfe:
  Vorteil: ["[[Verstandsrettungswürfe|VS-Rettungswürfe]]"]
  Nachteil: ["[[Stärkerettungswürfe|ST-Rettungswürfe]]"]
---
```

Max TP = (level + 1) × (BasisTP + KO), max RP = (level + 1) × (BasisRP + EN / 2). Subclasses work the same way. Their values are added to the class values.

### Level table for the skill tree

Below a **`## Klassentabelle`** heading, a table with the features per level builds the [[Skill Tree]] for every character of the class:

```markdown
## Klassentabelle

| Stufe | Merkmale                                   | Hinterhältiger Angriff |
|:-----:| ------------------------------------------ |:----------------------:|
|   1   | [[Hinterhältiger Angriff]], [[Gaunersprache]] | 1W6                 |
|   3   | [[Gaunerwerkzeuge\|Werkzeug]], [[Hinterhältiger Angriff]] (2) | 1W8 |
|   7   | Merkmal: Werkzeug, [[Hinterhältiger Angriff]] (3) | 2W8          |
```

- `Stufe` is the level, `Merkmale` links the feature notes. Linking a note again on a later level (optionally with `(2)`) makes it a rank.
- Further columns are shown as values per level.
- `Name_Subklassen: "[[Gaunerwerkzeuge|Werkzeug]]"` on the class note marks which link is the subclass choice; `Merkmal: Werkzeug` rows are the subclass's features. The subclass note itself has a `Stufe` / `Merkmal` table.

All details, including icons, are on [[Skill Tree#for-the-dm-the-level-table]].

## Features

A feature note is tagged `Merkmal` (feature) and says when it's used with `Einsatz` (usage):

```yaml
---
tags:
  - Merkmal
Einsatz: "[[Reaktion]]"   # "[[Aktion]]" (action), "[[Reaktion]]" (reaction) or Passiv (passive)
Beschreibung: Short text shown in the app.
---
```

Characters link it under `Merkmale:`. The app sorts it into **Actions**, **Reactions** or **Passive**. Without `Beschreibung` (description), the first paragraph of the note is shown.

For the [[Skill Tree]], a feature note can also have:

- an **`## Optionen`** (options) section listing the choices of a pick-one feature (`- **Name**: text`),
- an **`Icon:`** field to choose the tile's icon (`schwert`, `flamme`, `herz`, … see [[Skill Tree#icons]]).

## Rules notes

Every note can be linked: conditions, damage types, weapon properties, rules like `Ausweichwert` (evasion) or `Erschöpfung` (exhaustion). The app shows the linked note as a hover preview, just like Obsidian does.

- Tag your rules with `Regeln/Endeavour`. The app uses this to recognise the vault as an Endeavour vault (**Ruleset** badge in the header).
- Folders starting with `.` (e.g. `.obsidian`, `.trash`) are skipped.

## Checklist for new content

- [ ] Item has a `Gegenstand/…` tag and `Plaetze`
- [ ] Container has `Plaetze` and `MaxGroesse`
- [ ] Armour has `BW_cap` if it limits evasion
- [ ] Spell has `type: spell`, `name` and `level`
- [ ] Class note has `BasisTP` / `BasisRP`
- [ ] Class note has a `## Klassentabelle` (and `Name_Subklassen` if it has subclasses); open the **Skill tree** tab of a character of that class
- [ ] Feature note has the `Merkmal` tag and `Einsatz` (unless it's passive)
- [ ] Open the app, search for the new item, check hover previews: no *Unresolved* links

---

Back to [[Home]]
