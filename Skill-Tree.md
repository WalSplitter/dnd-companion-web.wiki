The **Skill tree** tab shows a class's whole progression from level 1 to 20: what the character already has, what the next level brings and what comes later. It works for every ruleset, as long as the class note has a level table (see [For the DM](#for-the-dm-the-level-table)).

## Reading the board

The **Tree** view is a talent board with one row per level, level 1 at the top:

- **Tiles** are the features, each with a small icon. Hover one for a short description, click it for the details.
- **Ranks** of the same feature (*Thrill of the Hunt I, II, III …*) line up in one column and are joined by a line. The small Roman numeral on a tile is its rank.
- **The violet column** on the right is the **subclass**: the level where it's chosen and every feature it grants.
- **Tile shapes:** square for features, small round for attribute increases, spell tiers and similar picks, a large diamond for the level-20 capstone.
- **"You are here":** a golden line below the character's level. Everything above it is unlocked and lit, the next level's tiles pulse, everything further down waits dimmed.
- **Values:** the column on the far right shows the table's other values (*Fury die W4 → W6*, *Sneak Attack 2W8*) on the levels where they change.

Above the board, **Progress** shows the level, how many features are unlocked, what the next level brings and the current values (with the next value next to them).

Clicking a tile opens its details right next to it (on phones, as a sheet from the bottom). The panel follows the tile as you scroll; **Escape** or a click elsewhere closes it. It shows the feature's description and when it's used (action, reaction, passive), whether it's unlocked, all its ranks and, for features that offer choices, the list of options. **Open note** opens the feature's note.

Search finds features by name or description and dims everything else. On phones the **List** view shows the same progression level by level; it's the default there.

> A multiclass character gets one tab per class above the board.

## For the DM: the level table

The board is built from the class note's **`## Klassentabelle`** (class table) heading. Below it, a table with a **`Stufe`** (level) column and a **`Merkmale`** (features) column of links to the feature notes:

```markdown
## Klassentabelle

| Stufe | Merkmale                                          | Wutwürfel |
|:-----:| ------------------------------------------------- |:---------:|
|   1   | [[Kampfrausch]], [[Ist das schon alles]]          | W4        |
|   2   | [[Wachsende Wut]], [[Eins mit den Ahnen]]         | W4        |
|   3   | [[Kriegerpfade\|Pfad]], [[Blutdurst]]             | W4        |
|   4   | [[Unbändiger Rausch]], [[Kernattribut-Steigerung]]| W4        |
|   5   | [[Kampfrausch]] (2), [[Nebenattribut-Steigerung]] | W4        |
|   6   | [[Wachsende Wut]] (2)                             | W6        |
|   7   | Merkmal: Pfad                                     | W6        |
```

- **Ranks:** link the same note again on a later level, optionally with the rank behind it (`[[Kampfrausch]] (2)`).
- **More columns** (here `Wutwürfel`, fury die) become the values on the right. Simple Dataview cells such as `` `=this.HinterhältigerAngriff.Stufe3 + "W6"` `` are worked out from the class note's frontmatter; empty cells and `0` are skipped.
- `Level` / `Features` work as column names too, and an English vault can mark the subclass choice with `[[Subclass]]`.

### Subclasses

- Add **`Name_Subklassen: "[[Kriegerpfade|Pfad]]"`** to the class note. The table cell that links `[[Kriegerpfade|Pfad]]` marks the level the subclass is chosen; the alias (*Pfad*, path) names it on the board.
- Rows with **`Merkmal: Pfad`** (also `Merkmal Pfad`, `Pfadmerkmal`) stand for "the subclass's feature of this level".
- The character names the subclass with `subclass:` in its `class:` entry. That note has its own table, **`Stufe`** and **`Merkmal`**:

  ```markdown
  ## Merkmale

  | Stufe | Merkmal                                             |
  |:-----:| --------------------------------------------------- |
  | 3     | [[Zähigkeit der Berge]], [[Steinerne Widerstandskraft]] |
  | 7     | [[Unzerbrechlich]]                                  |
  ```

  Its features take the place of the `Merkmal: …` rows. Without a chosen subclass, those rows show as placeholders.

### Feature notes

The tooltip and the details come from each linked note, the same note the character sheet uses (see [[For the DM#features]]):

```yaml
---
tags:
  - Merkmal/Klasse/Krieger
Einsatz: Aktion          # Aktion, Reaktion or Passiv
Beschreibung: Once per turn: roll a fury die and add it to every Strength attack.
Icon: flamme             # optional, see below
---
Longer text …

## Optionen
- **Todesstoß**: After a critical hit, spent fury dice deal double damage.
- **Wirbelwind**: 2 actions: attack every target in reach.
```

- **`Beschreibung`** (description) is the short text; without it the first paragraph is used.
- An **`## Optionen`** (options) list (`- **Name**: text` or `- [[Name]]`) shows as the choices of a pick-one feature.

### Icons

The app picks an icon from keywords in the feature's name, then its description, in German and English: *Rausch* or *rage* gets a flame, *Heil* or *heal* a heart, *Bogen* or *arrow* a bow, and so on. To set one yourself, add **`Icon:`** to the feature note:

| `Icon:` | | `Icon:` | |
| --- | --- | --- | --- |
| `sword` / `schwert` | weapon, attack | `heart` / `herz` | healing, endurance |
| `bow` / `bogen` | ranged | `shield` / `schild` | defence, auras |
| `flame` / `flamme` | rage, fire | `sun` / `sonne` | radiant, holy |
| `magic` / `magie` | spells, mana | `skull` / `schädel` | death, finishing blows |
| `eye` / `auge` | senses, insight | `mask` / `maske` | tricks, stealth |
| `wind` / `bewegung` | movement | `target` / `ziel` | marking a foe |
| `leaf` / `natur` | nature | `paw` / `tier` | beasts, companions |
| `spirit` / `geist` | spirits, ancestors | `dice` / `würfel` | luck, fate |
| `book` / `buch` | knowledge, languages | `bolt` / `blitz` | extra actions, speed |
| `crown` / `krone` | capstones, epic boons | `attribute` / `steigerung` | attribute increases |
| `choice` / `wahl` | choosing a subclass | `rune` | anything else |

### No table yet?

Without a level table the tab says so and shows the format above. If the character's own `features` carry a source like `source: Krieger 2`, those are shown on their levels in the meantime, but without anything that comes later.

---

Next: [[Vault Setup]] · Back to [[Home]]
