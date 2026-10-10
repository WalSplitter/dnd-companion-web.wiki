The app understands the **Endeavour** ruleset (built on *Nimble*). This page explains where each rule shows up on the sheet and what the app calculates for you. The rules themselves live in your vault under `Regeln/` (rules). Hover any linked rule in the app to read it.

A character counts as an Endeavour character as soon as its sheet has `nimble_attributes` or `resilience`.

## Attributes and skills

Eight attributes, each from **−5 to +5**. The value is used **directly** as the roll modifier:

| Short | Attribute | Skills |
| --- | --- | --- |
| St | Strength | Athletics |
| Bw | Agility | Acrobatics |
| Ko | Constitution | — |
| Ge | Finesse | Sleight of Hand, Stealth |
| In | Instinct | Animal Handling, Insight, Perception, Survival |
| Vs | Mind | Arcana, History, Investigation, Nature, Religion, Medicine |
| Pr | Presence | Deception, Intimidation, Performance, Persuasion |
| En | Resolve | — |

The short forms come from the German names and are what the sheet shows (e.g. BW for agility).

- **Skill roll:** d20 + attribute + skill value. Hover a skill to see the breakdown.
- **Saving throws** exist for St, Bw, Ko, Vs, Pr and En. Ge and In have none.

## TP and RP

- **TP (hit points)** and **RP (resilience points)** are separate bars. Use the +/− buttons (Shift = ±5). Temporary HP are shown on top of TP.
- Endeavour characters have **no hit dice**.
- If there is a class note (e.g. `Klassen/Arkanist/Arkanist.md`) with `BasisTP` / `BasisRP`, the app calculates the maximums. Level 1 counts twice:
  - **Max TP** = (level + 1) × (BasisTP + KO)
  - **Max RP** = (level + 1) × (BasisRP + EN ÷ 2, rounded down)
  - `BasisTP` / `BasisRP` are the class's base TP / RP; KO is constitution, EN resolve.
- Without a class note, the maximums from the character sheet are used.
- At **0 TP** the character is shown as *Fallen*.

## Evasion

**Evasion = 10 + BW** (agility). If the worn armour (`armor:` on the sheet) has a *Max BW* (agility cap), BW is capped at that value. The tooltip shows the calculation and reminds you of **Dodge** (reaction, 1 AP: +2 against one attack).

## Armour class

**Armour class = `RK` (armour class value) of the worn armour** (`armor:` on the sheet), **0 without armour**. In Endeavour it doesn't decide whether an attack hits (that's evasion). It reduces the damage of every hit, down to 0 at most. Shields don't add to it permanently; they only count when you **block**. An `armor_class` typed onto the sheet is ignored.

## Initiative

At the start of combat you roll **twice**. The sheet has a button for each:

- **Turn order** = d20 + IN (instinct). Decides when you act. On a tie, the higher agility roll goes first.
- **Starting AP** = d20 + BW (agility). Decides your action points in the first round: **1–9 = 1 AP, 10–19 = 2 AP, 20+ (or a natural 20) = 3 AP**. The roll result shows the AP directly.

## Spell DC and spell attack

Endeavour has **no proficiency bonus**. A `proficiency_bonus` on the sheet is ignored.

- **Spell DC** = 8 + spellcasting attribute (e.g. VS, mind), minus exhaustion
- **Spell attack** = d20 + spellcasting attribute

## Features

List a character's features as links under `Merkmale:` (or `features:`):

```yaml
Merkmale:
  - "[[Dunkelsicht]]"
```

Each linked note (tagged `Merkmal`, German for feature) sets when it's used with `Einsatz` (usage): `"[[Aktion]]"` (action), `"[[Reaktion]]"` (reaction) or `Passiv` (passive). The sheet shows the features in their own section, split into **Actions**, **Reactions** and **Passive**. Notes without `Einsatz` count as passive. The description comes from the note's `Beschreibung` (description) field, otherwise from the first paragraph of its text.

## Exhaustion

Each exhaustion level:

- **−2 on every d20 roll** (attacks, checks, saves, initiative). The app subtracts it automatically when you roll and shows it in the result.
- **−2 on your spell save DC**
- **−1 square (1.5 m) movement**

At the **6th level** the character dies (shown as *Dead*).

## Conditions

The sheet's header shows the conditions the character has (rule `Zustände`, e.g. *Liegend*, *Blind*), each with its symbol. In edit mode, **Add condition …** sets one and **×** removes it. They are saved in the note as `conditions.active` (see [[Vault Setup]]). In Owlbear Rodeo they also show as a ring on the token (see [[Owlbear Rodeo#conditions-on-the-token]]).

## Rests

The **Rest** button shows exactly what each rest restores *before* anything changes. All percentages round down.

| Rest | Duration | RP | TP | Mana / slots | Exhaustion |
| --- | --- | --- | --- | --- | --- |
| **Catch your breath** | 10 min, up to 2×/day | +50 % | — | — | — |
| **Field rest** | 8 h in camp, 1×/day | all | +25 % | +50 % | stays |
| **Safe rest** | 8 h at a safe place, 1×/day | all | +50 % | all | −1 level, temp TP end |

Resting needs **Edit mode** on, because it writes to your notes.

## Inventory: slots instead of weight

- Every **container** has a number of slots (`Plaetze`). The big backpack is shown as a grid, belt pouches as **Quick access** slots.
- Every **item** costs one or more slots. Stackable items (`Stapelgroesse`, stack size) share a slot, e.g. 10 chalk sticks.
- **An item's size is its slot count:** 1 = small, 2 = medium, 3 = large, 4 or more = huge. A container caps the size of each *single* item: a backpack takes items up to large (3 slots), a belt pouch only small ones (1 slot). So a 4-slot item fits into no backpack, however much room is left. The app tells you why when it refuses.
- **Drag** items between containers. The app won't let you overfill a container or put in an item that is too big for it.
- Free slots don't have to be next to each other. If a big item only fits once the grid is rearranged, the app repacks the backpack's display for you. The order in your note stays the same.
- **Find item** searches every item in the vault and adds it to your inventory.
- **Charges:** consumables show how many uses are left, with buttons to use up or restore one.
- **Temporary items:** if something isn't in the vault yet, add it via *Not in the vault? Create a temporary item*. It only lives on your sheet until the DM creates a real item note.
- **Coins:** GP, SP and CP, with an *Exchange* button to change between them.

## Equipment

The **Equipment** panel at the top of the inventory tab shows your character like a game's character screen: a figure in the middle, slots on both sides, weapons below.

| Left | Right |
| --- | --- |
| Cloak | Shield |
| Armour | Necklace |
| Gloves | Ring 1 |
| Boots | Ring 2 |

- **Equip** an item by dragging it from a container or the search onto the panel, by double-clicking it, or with its ↑ button. The *Equip* button in the detail view shows beforehand what changes (armour class, evasion, block, new attacks). The item goes to the slot its kind belongs in.
- **Swap:** if the slot is taken, the old item goes back into your inventory. If there's no room for it, nothing changes. A ring takes the next free finger; drop it onto a ring slot to replace that ring.
- **Take off** with the button on the slot, the *Take off* button in the detail view, or by dragging it onto a container.
- Equipped gear **takes no slots** in your containers.
- **What counts:** armour sets your armour class and Max BW; a red **!** on the armour slot means your strength (ST) is below the armour's requirement. The shield's `RK` shows as a *Block* bonus. Weapons become attacks, as many as you like. Cloak, gloves, boots, necklace and rings don't change any values yet.
- The figure lights up where you wear something, and hovering a slot highlights its body part.

Equipping needs **Edit mode** on.

## Magic

- Casters use **mana** instead of spell slots. A spell costs as much mana as its grade. Cantrips are free.
- `max_tier` is the highest grade you can cast (or upcast to).
- Spell cards show how the spell works: **you roll to hit** (against evasion), **the DM rolls a save** (against your spell DC), or **it hits automatically**. Damage dice are clickable.

## Luck points

Luck points are shown as pips. Click a pip to spend it or get it back.

## Dice

Click any value with a die to roll it.

- d20 rolls: **Shift** = advantage, **Alt** = disadvantage
- Damage: **Shift** = critical hit
- A natural 20 is a critical hit, a natural 1 a miss.

---

Next: [[FAQ and Troubleshooting]] · Back to [[Home]]
