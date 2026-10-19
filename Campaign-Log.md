The **Campaign Log** is the DM's journal for the whole party: quests, people, places, treasures and lore that everyone should know. The DM writes it, and every player reads it in its own tab and inside their character's [[Journal]].

> 💡 The sample vault has a campaign log seven sessions deep, matching the party's journals. Open the sample vault and click **Campaign Log** on the party page.

## Where to find it

On the character list, next to **Party** and **Compare**, sits the **Campaign Log** tab. A small number on the tab counts the DM's entries that are new on this device; it clears once you have seen them.

The tab shows:

- a **banner** with the campaign's title, who keeps it, and the number of open quests, people and places,
- the **timeline by session**, newest first, with the same filter chips and search as the character journal,
- the **quest board** with every quest, open and done,
- indexes of **Dramatis personae**, **Places** and **Treasures & finds**. Click a name to jump to its entry.

New entries from the DM carry a **New** ribbon the first time you see them.

## For players

You only read the campaign log. Its entries also show up in your character's **Journal** tab, marked with the DM's seal, and its quests appear in your quest tracker. They can't be edited there; only the DM can change them.

- An entry the DM meant for certain characters only (*only for Aldric*) appears just in their journals. In the Campaign Log tab everyone sees it, with that note.
- The **Campaign Log** chip in your journal's filter row hides or shows the DM's entries.
- The log looks for new entries by itself: when you open it, when you come back to the window and every minute while it's open. **Check for updates** does it right away.

## For the DM

### Who is the DM?

- **Vault from GitHub:** the GitHub accounts listed under `dm:` in the campaign note. As long as that list is empty, the Campaign Log tab asks *Who runs this campaign?*; **I am the DM** puts your account there (needs a token that may push). Listed DMs start in the DM's view.
- **Vault folder or sample vault:** there are no accounts, so a **DM / Player** switch in the banner decides. Everyone starts as a player; whoever runs the table switches to **DM** on their device. The choice is remembered per vault and device.

A DM can switch to **Player** at any time to see the log the way the players do.

> The DM role is a convenience, not a lock. Anyone who can edit the vault can still change the note in Obsidian.

### Writing entries

With the DM view on and editing switched on (see [[Getting Started#4-turn-on-editing-optional]]), the **New entry for the party** box works like the one in the [[Journal#writing-an-entry]]: kind, title, text, session and date. In addition, **For** picks who the entry is meant for: **Whole party** (default) or one or more characters.

Hover an entry for **Mark as done**, **Pin to the top**, **Edit** and **Delete**, as in the character journal.

On a vault from GitHub, campaign edits are committed **15 seconds** after the last change instead of the usual 5 minutes, so the players see them quickly (see [[GitHub Sync#saving-changes]]). On a shared folder, the players see them once the folder is synced to them (e.g. after a `git pull`).

## Where it's saved

The campaign log is one note for the whole vault, **`Kampagnenbuch.md`** (German for campaign book), found by `type: campaign-journal` in its frontmatter or by its name.

- Without one, it's **created with the first entry**, one folder above the party: with characters in `Kampagne/Gruppe/<Name>/`, it goes to `Kampagne/Kampagnenbuch.md`.
- Entries are a `journal:` list in the frontmatter, in the same format as the character journal, plus `for:`. The note body is free for your own text.

The exact format is in [[Vault Formats#campaign-log]].

---

Next: [[Skill Tree]] · Back to [[Home]]
