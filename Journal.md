The **Journal** tab is the character's own notebook for the table: quests, people, places, loot and lore, written down during the session and saved into the vault like every other change.

> 💡 The sample vault has a journal for every party member, seven sessions into the campaign. Open any character and click **Journal**.

## Writing an entry

The **New entry** box sits at the top of the tab:

1. Pick what the entry is about. Each kind has its own colour and icon:

   | Kind | For |
   | --- | --- |
   | **Note** | anything that happened |
   | **Quest** | a task or goal, can be ticked off |
   | **Person** | an NPC you met |
   | **Place** | a town, a dungeon, a landmark |
   | **Loot** | what you found, bought or lost |
   | **Lore** | rumours, history, rules you figured out |

2. Add a **title** (optional) and the **text**. `[[Links]]` to people, places and items work like in Obsidian and become hover previews.
3. **Session** and **Date** are filled in for you: the latest session number and today. **+ New session** counts up when a new evening starts.
4. Click **Write down**, or press **Ctrl + Enter** (⌘ + Enter on a Mac).

After saving, the text field is empty again and keeps the focus, so the next note can follow right away. Kind, session and date stay as they were.

> Write whatever language you play in. Your entries are saved exactly as typed; only the labels around them follow the app's language.

## Reading the journal

- **Timeline by session:** the newest session first, each with its number and dates, the newest entry on top.
- **Pinned:** entries you pin stay above the timeline.
- **Filter and search:** the chips above the timeline show one kind at a time (with how many there are). The search box finds words in titles and texts and ignores case and accents (`brucke` finds *Brücke*).
- **Chronicle:** the number of sessions, entries and open quests.
- **Quest tracker:** every open quest as a checklist. Tick one off right there, or click it to jump to its entry.

Hover an entry (or tap it on a touch screen) for its actions: **Mark as done** (quests), **Pin to the top**, **Edit** and **Delete**. Deleting asks once more.

## Entries from the DM

If the DM keeps a [[Campaign Log]], its entries for your character show up in the timeline too, marked with the DM's seal, and its open quests join your quest tracker. They are read-only here. The **Campaign Log** chip in the filter row hides or shows them.

## Where it's saved

The journal is its own note next to the character, **`Tagebuch <Name>.md`** (German for journal), linked back with `Charakter:` just like the inventory note. Your character sheet stays untouched however long the journal grows.

- The note is **created with your first entry**, in the character's folder. Nothing to prepare.
- Entries are a `journal:` list in its frontmatter. The note body is free for your own text in Obsidian.
- Saving needs **Edit mode**, like every other change (see [[Getting Started#4-turn-on-editing-optional]]). Without it, the journal is read-only and says so.
- On a vault from GitHub, the new note and every entry go out with the next commit (see [[GitHub Sync#saving-changes]]).

The exact format is in [[Vault Formats#journal]]. You can also edit the list in Obsidian; reload the app afterwards to see the changes.

---

Next: [[Campaign Log]] · Back to [[Home]]
