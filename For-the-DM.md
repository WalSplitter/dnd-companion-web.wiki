This page is for whoever maintains the shared vault: items, spells, classes and rules. Everything you put in the vault correctly shows up for every player automatically: in the inventory search, as hover previews and in the calculations.

> 💡 The app only reads **frontmatter** (the YAML between the `---` lines). The note body is yours: infoboxes, Dataview, images, whatever you like for Obsidian. For spells and features, the body becomes the description in the app.

## Items

An item is recognised by its **tag**. Its name in the app is the **file name**, so `Langschwert.md` is linked as `[[Langschwert]]`.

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
| `Größe` | size, checked against a container's `MaxGroesse` | `Klein`, `Mittel`, `Groß`, `Sehr groß` |
| `Kosten` | price, shown in the detail view | `25 GM` |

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

For ranged or thrown weapons, add `SchadenFern`, `SchadensartFern` and the ranges `Range1` / `Range2` / `Range3`.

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

- a **`Trageplatz:`** field on any item: `Kopf` (or `Helm`, `Hut`, `Kapuze`, `Krone`, `Stirnreif`), `Umhang` (or `Mantel`), `Handschuhe` (or `Armschienen`), `Gürtel`, `Stiefel` (or `Schuhe`), `Halskette` (or `Amulett`), `Ring`, `Kleidung` (worn on the body instead of armour)
- a tag **`Gegenstand/Kleidung/<Platz>`**, e.g. `Gegenstand/Kleidung/Stiefel`
- for magic items, an **`Art:`** that names the slot, e.g. `Art: Ring` or `Art: Wundersamer Gegenstand (Amulett)`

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

The figure on the character screen shows what is worn: the body armour by its `Klasse` (`Leicht`, `Mittel`, `Schwer`, or clothing), the weapon by its tag `Gegenstand/Waffe/<Form>` or its name (sword, dagger, axe, mace, staff, polearm, bow, crossbow).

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

An item's size is its **slot count** (rule *Gegenstandsgrößen*): 1 = Klein, 2 = Mittel, 3 = Groß, 4 or more = Sehr groß. Backpacks allow `Groß` at most (rule *Gepäck*: size 3), so an item with `Plaetze: 4` fits into no backpack. If the rules list an item as *Groß* (e.g. the tent), its note needs `Plaetze: 3`.

### Charges and stacks

Consumables with charges (torches, throwing knives, chalk) use `Stapelgroesse`. How many are left is stored **per character** in their inventory note, not on the item, so every player tracks their own.

## Temporary items from players

If players need something that isn't in the vault yet, they can create a **temporary item** (name + slots). It carries a *Temporary* badge and is stored only in that character's inventory note:

```yaml
- name: Zwergischer Flachmann
  plaetze: 1
```

When you create a real note for it, the temporary entry is **not** replaced automatically. Either replace the line with a link (`- '[[Zwergischer Flachmann]]'`) in the inventory note, or have the player remove the temporary item in the app and add the real one via the search.

Tip: search all inventory notes for `name:` to find open temporary items.

## Spells

```yaml
---
type: spell
name: Brennende Hände
level: 1                 # 0 = cantrip
school: Feuer
casting_time: 1 Aktion
actions: 1
range: 4,5 m
components: [V, S]
duration: Sofort
classes: [Arkanist]
target_kind: area        # single | area
damage: 3d6
damage_type: Feuerschaden
---
Description of the spell…
```

For damage that grows with character level, add `damage_scaling` (see `Flammenpfeil` in the sample vault).

## Classes

A note named like the class lets the app calculate TP and RP maximums, mark core attributes, roll class saves with advantage/disadvantage and show weapon/armour training:

```yaml
---
tags:
  - Regeln/Endeavour/Charakter/Klasse
BasisTP: 2
BasisRP: 0
Kernattribute: ["[[Verstand]]", "[[Entschlossenheit]]"]
Übung:
  Waffen: ["[[Einfache Waffen]]"]
  Rüstungen: [keine]
Rettungswürfe:
  Vorteil: ["[[Verstandsrettungswürfe|VS-Rettungswürfe]]"]
  Nachteil: ["[[Stärkerettungswürfe|ST-Rettungswürfe]]"]
---
```

Max TP = (level + 1) × (BasisTP + KO), max RP = (level + 1) × (BasisRP + EN / 2). Subclasses work the same way. Their values are added to the class values.

## Features (Merkmale)

A feature note is tagged `Merkmal` and says when it's used with `Einsatz`:

```yaml
---
tags:
  - Merkmal
Einsatz: "[[Reaktion]]"   # "[[Aktion]]", "[[Reaktion]]" or Passiv
Beschreibung: Short text shown in the app.
---
```

Characters link it under `Merkmale:`. The app sorts it into **Actions**, **Reactions** or **Passive**. Without `Beschreibung`, the first paragraph of the note is shown.

## Rules notes

Every note can be linked: conditions, damage types, weapon properties, rules like `Ausweichwert` or `Erschöpfung`. The app shows the linked note as a hover preview, just like Obsidian does.

- Tag your rules with `Regeln/Endeavour`. The app uses this to recognise the vault as an Endeavour vault (**Ruleset** badge in the header).
- Folders starting with `.` (e.g. `.obsidian`, `.trash`) are skipped.

## Checklist for new content

- [ ] Item has a `Gegenstand/…` tag and `Plaetze`
- [ ] Container has `Plaetze` and `MaxGroesse`
- [ ] Armour has `BW_cap` if it limits evasion
- [ ] Spell has `type: spell`, `name` and `level`
- [ ] Class note has `BasisTP` / `BasisRP`
- [ ] Feature note has the `Merkmal` tag and `Einsatz` (unless it's passive)
- [ ] Open the app, search for the new item, check hover previews: no *Unresolved* links

---

Back to [[Home]]
