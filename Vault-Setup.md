The app reads the **frontmatter** (the YAML block between `---` lines at the top of a note) of every Markdown file in your vault. This page shows what a note needs so the app recognises it as a character, an item or a spell.

> 💡 The easiest start: open the app, click **Start the adventure** on the start page and look at the sample vault. The examples below are based on it.

## Folder structure

**Folders don't matter.** The app scans the whole vault, and links resolve by name, just like in Obsidian. A layout that works well:

```
Kampagne/Gruppe/<Character>/   ← campaign / party
    <Character>.md          ← character sheet
    Inventar <Character>.md ← inventory & coins
    Spell Sheet <Character>.md ← spells (casters only)
    Tagebuch <Character>.md ← journal, created by the app with the first entry
Gegenstände/               ← items, weapons, armour, containers
Klassen/                   ← class notes (TP/RP, level table for the skill tree)
Regeln/                    ← rules notes, shown as link previews
```

**Templates are skipped.** Notes in a folder with `Vorlage` (German for template) in its path (e.g. `Kampagne/Gruppe/_Vorlage Charakter/`) are treated as blank templates. They never show up as characters or spells, even with `type: character`, so you can keep a commented example sheet right next to the real ones.

## Characters

A note becomes a character through `type: character` plus a `name`. Everything else is optional; the sheet shows what is there.

```yaml
---
type: character
name: Borin Eisenfaust
portrait: "[[Borin Eisenfaust Portrait.svg]]"
class:
  - name: Krieger   # the class note's name (warrior)
    level: 4
    subclass: Pfad des Bergherzens   # optional: the subclass note's name
species: Mountain dwarf
background: Soldier
alignment: Lawful good
experience: 2900
backstory: |   # or write it in the note body
  Borin served twenty years in the guard of Hammerfels, …
personality:
  - Says little, but when he does, every word counts.
ideals: No one gets left behind.
bonds: His captain's scale mail.
flaws: Doesn't trust any magic he can't touch.
appearance:   # or a single text
  age: 112
  height: 1,35 m
  eyes: Grey as granite
formation: front   # optional: front | middle | back (vorne | mitte | hinten)
nimble_attributes: { st: 3, bw: 3, ko: 2, ge: 0, in: 1, vs: -1, pr: -1, en: 1 }
nimble_skills: { athletics: 3, intimidation: 2, survival: 2, perception: 1, history: 1 }
armor: "[[Schuppenpanzer]]"
shield: "[[Holzschild]]"
head: "[[Lederkappe]]"
cloak: "[[Reiseumhang]]"
belt: "[[Ledergürtel]]"
gloves: "[[Lederhandschuhe]]"
boots: "[[Reisestiefel]]"
rings: ["[[Ring des Schutzes]]"]   # up to two; necklace: works the same as cloak
speed: 7,5 m
hp: { current: 21, max: 36, temp: 4 }
resilience: { current: 5, max: 16 }
senses: { darkvision: 18 m }
languages: [Common, Dwarvish]
attacks:
  - "[[Langschwert]]"    # a weapon note: damage, range and bonus come from it
  - link: "[[Wurfmesser]]"   # a stackable weapon, with how many are left
    charges: 4
  - name: Improvised weapon   # or written out, for an attack without a note
    kind: melee          # melee | ranged | thrown
    attack_bonus: 3
    damage_dice: 1d4
    damage_bonus: 3
    damage_type: Bludgeoning
Merkmale:
  - "[[Dunkelsicht]]"   # link to a feature note (sorted by its Einsatz)
features:
  - name: Second Wind   # or written out directly
    source: Krieger 1
    description: Once per rest, regain … [[Resilienzpunkte]].
    usage: action        # action | reaction | passive (default)
conditions:
  exhaustion: 1
  active: [Liegend, Verängstigt]   # conditions of rule Zustände; optional
---
```

Good to know:

- **`name`** is what other notes link to (`Charakter: "[[Borin Eisenfaust]]"`). Case doesn't matter.
- **`speed`** accepts metres (`7,5 m`), feet (`30 ft`) or squares (`5 Felder`, German for squares).
- **`armor`** links the worn armour. Its `RK` is your armour class, its *Max BW* (agility cap) caps your evasion value.
- **`shield`** links the carried shield. Its `RK` only counts when you *Block* (a reaction); the sheet shows it as a badge next to the armour class.
- **`head`**, **`cloak`**, **`gloves`**, **`belt`**, **`boots`**, **`necklace`** and **`rings`** (up to two) link worn accessories. The German keys `Kopf` / `Helm`, `Umhang` / `Mantel`, `Handschuhe`, `Gürtel`, `Stiefel`, `Halskette` / `Amulett` and `Ringe` work too.
- **`attacks`** lists your weapons, best as links to weapon notes. The app calculates the attack bonus from your attributes.
- Equipped items are **not** listed in the inventory as well. You don't have to write any of this by hand: equipping in the app moves items between the inventory and these keys (see [[Endeavour Rules#equipment]]).
- **`Merkmale`** (German for features) / **`features`** are shown split into actions, reactions and passive (see [[Endeavour Rules#features]]).
- Endeavour sheets need **no** `abilities`, `proficiency_bonus` or `armor_class`: the app calculates everything from `nimble_attributes` and the linked notes.
- **`backstory`**, **`personality`**, **`ideals`**, **`bonds`**, **`flaws`** and **`appearance`** fill the **Biography** tab. All are optional; the tab only appears when there is something to show. `appearance` is either a text or a list of fields (`gender`, `age`, `size`, `height`, `weight`, `eyes`, `hair`, `skin`; any other key is shown as written). The German blocks of the old sheet work too: `Persönlichkeit` (personality, with `Persönlichkeitsmerkmale` traits, `Ideale` ideals, `Bindungen` bonds, `Makel` flaws) and `Aussehen` (appearance, with `Geschlecht` gender, `Alter` age, `Größe` height, `Augenfarbe` eye colour, …).
- **`conditions.active`** lists the conditions the character has, by the names of the rule notes in `Regeln/Zustände` (e.g. `Liegend`, `Blind`). You don't need to write it by hand: in edit mode the sheet's header sets and removes conditions, and in Owlbear Rodeo the player's companion saves them (see [[Owlbear Rodeo#conditions-on-the-token]]). Without conditions the key is left out.
- **`subclass`** in a `class` entry names the subclass note. The [[Skill Tree]] shows its features in their own lane, and its `BasisTP` / `BasisRP` add to the class's.
- **`formation`** sets where the character stands in the party lineup on the character list. Without it, the main class decides: melee classes in front, skirmishers and support casters in the middle, full casters at the back.
- **`[[Links]]` inside descriptions** become hover previews in the app.
- The note body below the frontmatter is shown as the backstory on the **Biography** tab, unless the note sets `backstory:`, which then takes its place.

## Inventory and coins

Inventory and coins can live in a separate note that points back to the character with `Charakter:` (character). This keeps the character sheet short.

```yaml
---
Charakter: "[[Borin Eisenfaust]]"
endeavour_inventory:
  containers:
    - container: '[[Rucksack (Groß)]]'
      items:
        - '[[Langschwert]]'
        - '[[Ration]]'
        - '[[Ration]]'
        - link: '[[Fackel]]'      # an item with charges / a partial stack
          charges: 3
        - name: Dwarven hip flask   # temporary item without its own note
          plaetze: 1
    - container: '[[Gürteltasche]]'
      items:
        - '[[Heiltrank]]'
currency: { cp: 12, sp: 30, gp: 8 }
---
```

- Every **container** is a link to a container note. Its `Plaetze` (slots) sets how many slots it has.
- Items are listed once per piece. Two rations = two lines.
- **Temporary items** (`name` + `plaetze`) are for gear the DM hasn't written up yet. You can also create them in the app.
- You don't have to write this by hand: with **Edit mode** on, dragging, searching and adding items in the app updates this note for you.

## Journal

You don't have to set anything up. The first entry on the **Journal** tab creates `Tagebuch <Character>.md` next to the character (see [[Journal]]):

```yaml
---
Charakter: "[[Borin Eisenfaust]]"
journal:
  - session: 5
    date: '2026-09-25'
    kind: note            # note | quest | npc | place | loot | lore
    title: Die Nacht im Lager
    pinned: true
    text: |-
      Aschenfells Rudel hat das Lager überrannt. …
---
```

## Items

Items are recognised by their **tag**. Their name is the file name.

Tags stay German, as in the vault (`Gegenstand` = item).

| Tag | For |
| --- | --- |
| `Gegenstand/Waffe` (and sub-tags) | weapons |
| `Gegenstand/Rüstung`, `Gegenstand/Schild` | armour, shields |
| `Gegenstand/Behälter` | backpacks, pouches |
| `Gegenstand/Magischer_Gegenstand` | potions, magic items |
| `Gegenstand/Ausrüstung`, `Werkzeug` | everything else |

Example weapon (the fields are explained in [[For the DM#weapons]]):

```yaml
---
tags:
  - Gegenstand/Waffe/Nahkampfwaffe
  - Gegenstand/Waffe/Schwert
Reichweite: 1,5(1)
Schaden: 1d8
Schadensart: "[[Hiebschaden]]/[[Stichschaden]]"
Eigenschaften: ["[[Finesse]]", "[[Parade]]", "[[Vielseitig]]"]
Mindeststärke: 0
Hände: 1
Plaetze: 2
Stapelgroesse: 1
Kosten: 25 GM
---
```

Example container:

```yaml
---
tags:
  - Gegenstand/Behälter
Kosten: 5 SM
Plaetze: 1            # capacity: how many slots fit inside
MaxGroesse: Klein     # largest item size it accepts
---
```

The fields that matter most for the inventory:

- **`Plaetze`** (slots): how many slots the item takes (for a container: how many it holds)
- **`Stapelgroesse`** (stack size): how many pieces share one slot (e.g. 10 chalk sticks)
- **`BW_cap`** (armour only): the *Max BW* limit (agility cap) for evasion
- **`Trageplatz`** (wear slot): which body slot a wearable goes into (`Kopf` head, `Umhang` cloak, `Handschuhe` gloves, `Gürtel` belt, `Stiefel` boots, `Halskette` necklace, `Ring`, `Kleidung` clothing), see [[For the DM#helmets-cloaks-gloves-belts-boots-necklaces-and-rings]]

## Spells

Spells are notes with `type: spell`. A caster's spells are listed in a spell sheet (or directly on the character):

```yaml
---
Charakter: "[[Elandra Windrider]]"
spellcasting:
  ability: int
  mana: { current: 9, max: 12 }
  max_tier: 2
spells_known:
  - "[[Flammenpfeil]]"
  - "[[Brennende Hände]]"
---
```

A single spell:

```yaml
---
type: spell
name: Flammenpfeil
level: 0              # 0 = cantrip
school: Feuer          # fire
casting_time: 1 Aktion # 1 action
actions: 1
range: 12 m (8 Felder)
components: [V, S]
duration: Sofort       # instantaneous
classes: [Arkanist]
target_kind: single
damage: 1d10
damage_type: Feuerschaden   # fire damage
---
An arrow of embers hisses towards a target.
```

The note body becomes the spell's description in the app.

## Classes

A note named like the class (e.g. `Arkanist.md`, the arcanist) can declare the base TP and RP a character gains per level (`BasisTP` / `BasisRP`) and its core attributes (`Kernattribute`). The app then calculates the maximums itself:

```yaml
---
tags:
  - Regeln/Endeavour/Charakter/Klasse
BasisTP: 2
BasisRP: 0
Kernattribute: ["[[Verstand]]", "[[Entschlossenheit]]"]
---
```

Max TP = (level + 1) × (BasisTP + KO), max RP = (level + 1) × (BasisRP + EN / 2, rounded down). Level 1 counts twice. Without a class note, the app uses `hp.max` and `resilience.max` from the character sheet.

A **`## Klassentabelle`** (class table) in the class note, listing the features per level, fills the [[Skill Tree]]. The format is explained there.

## Checking your setup

- The **Ruleset** badge in the header shows which format the app thinks your vault uses.
- A link that can't be found is shown as *Unresolved*. Check the spelling against the target note's `name` or file name.
- An empty character list means no note has `type: character`.

The full technical schema (including the plain D&D 5e format) is in [[Vault Formats]].

---

Next: [[Endeavour Rules]] · Back to [[Home]]
