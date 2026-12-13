## Saving and editing

### The app says "Read-only" and I can't change anything
Your browser can't write files. Only **Chrome, Edge and Opera** support it (Chromium-based browsers). Firefox and Safari can show a vault folder, but not save changes. Open the app in Chrome or Edge instead, or keep the vault on GitHub: a vault opened [[from a repository|GitHub Sync]] saves in every browser.

### I use Brave and editing doesn't work
Brave is Chromium-based but switches the needed feature off. Open `brave://flags/#file-system-access-api`, set it to **Enabled** and restart Brave.

### I clicked "Edit" and nothing is saved
- Check the button: **Editing on** means saving is active. **Editing denied — retry** means the browser permission was refused; click it again and choose *Allow* / *Edit files*.
- The browser forgets the permission when the tab is closed. After reopening, click **Edit** again.
- For a vault from GitHub, changes are collected and committed a few minutes later. The cloud next to the lock shows what is still waiting; see [[GitHub Sync#saving-changes]].

### A change didn't save / I see an error
When saving fails, the change is **rolled back**, so nothing half-written ends up in your note. The error appears in the error log with:
- **Retry**: try the same change again
- **Details**: what exactly went wrong
- **Copy error report**: for a bug report. ⚠️ It contains file paths and values from your vault.

Common causes: the note is open with unsaved changes in another program, the file was moved or renamed, or its YAML is broken (see below).

### Does the app mess up my notes?
No. It changes **only the one value** you edited (e.g. `current: 21` → `current: 18`). Formatting, comments, key order and the note text stay untouched. The only exceptions are lists: the inventory (`endeavour_inventory` or `inventory`), the equipment keys (`armor`, `shield`, `cloak`, `gloves`, `boots`, `necklace`, `rings`), the `attacks` list and the `journal` list are each rewritten as a whole block, but nothing outside them.

The app creates only one kind of note itself: `Tagebuch <Name>.md`, with a character's first journal entry. An existing note is never overwritten.

If the app isn't sure where a value belongs, it refuses to save instead of guessing.

### Can I have Obsidian open at the same time?
Yes. Before every save the app reads the note fresh from disk, so edits you made in Obsidian to *other* fields are kept.

But the app does **not** notice changes made in Obsidian on its own. After editing a note in Obsidian, **reload the page** (F5) to see them. In Chrome/Edge the vault reopens automatically.

## Opening a vault

### My recent vaults don't show up on the start page
Recent vaults need Chrome or Edge. They also don't work in private/incognito windows or if you clear the site data.

### Clicking a recent vault asks for permission again
That's normal. For security, the browser asks again after a while. Click *Allow* and the vault opens.

### Dragging a folder onto the page doesn't work
Drag & drop only works in Chrome/Edge, and it needs a **folder**, not a single file. Use **Choose folder…** instead.

### Loading takes long
The app reads every Markdown file in the folder. If you picked a folder *above* your vault (e.g. your whole Documents folder), pick the vault folder itself.

### Does the app work offline?
Yes, after it has been opened once with a connection. A vault from GitHub opens from its last visit, and your edits are committed when you're back online (the cloud in the header shows **Offline** meanwhile). A vault folder works offline anyway. See [[GitHub Sync#offline]].

### A notice says "A new version is available"
A new version of the app has been downloaded in the background. Click **Reload** to switch to it; unsaved changes are kept. Until then, the old version keeps working.

### Is my vault uploaded anywhere?
No. The app is only *delivered* from GitHub Pages. A vault folder is read directly from your disk in the browser and never leaves your device. A vault from GitHub is downloaded from your repository and changes go back to it as commits, straight from the browser. There is no server of ours in between that could receive anything.

## Characters and content

### The character list is empty
No note in the vault has `type: character` in its frontmatter (and none matches the old legacy format). See [[Vault Setup#characters]].

### My character is missing from the list
- Is the YAML valid? A single wrong indentation or a missing `"` makes Obsidian (and the app) ignore the whole frontmatter. Check the note's *Properties* view in Obsidian: if it shows an error, the app can't read it either.
- Is the note inside the folder you opened?

### My template sheet doesn't show up as a character
That's on purpose. Notes in a folder with `Vorlage` (German for template) in its path (e.g. `_Vorlage Charakter/`) are blank templates and are skipped. Copy the sheet into its own folder outside it to turn it into a character.

### A character stands in the wrong line of the party lineup
The lineup places characters by their main class. Set `formation: front`, `middle` or `back` (or `vorne`, `mitte`, `hinten`) on the character to override it. See [[Vault Setup#characters]].

### The Biography tab is missing
It only appears when the character has a backstory (`backstory:` or text in the note body) or any of `personality`, `ideals`, `bonds`, `flaws` or `appearance`. See [[Vault Setup#characters]].

### The living portrait finds no character in my picture
The cut-out model needs one clear main subject. Drag the frame tightly around the character, around one panel in a collage, and paint missing parts back with the brush. See [[Living Portrait#making-the-cut-out]].

### What does the living portrait store, and how do I remove it?
The AI model (about 100 MB, downloaded once from Hugging Face) and a small mask per cut-out picture, both in this browser. **Delete model** in the cut-out dialog removes the model, **Remove cut-out** a mask; clearing the site data removes everything. Your picture is never uploaded. See [[Living Portrait#storage-and-privacy]].

### My journal entry isn't saved
Saving needs **Edit mode**, like every other change; without it the **Journal** tab says *Switch on editing to write in the journal*. The entries go into `Tagebuch <Name>.md` next to the character (the tab names the file at the bottom). On a vault from GitHub, they are committed with the next sync. See [[Journal]].

### I can't write in the Campaign Log
Only the DM writes it, and only with editing switched on. On a vault from GitHub, your account has to be listed under `dm:` in `Kampagnenbuch.md` (while that list is empty, **I am the DM** in the tab adds you). On a vault folder, switch the banner to **DM**. See [[Campaign Log#who-is-the-dm]].

### The DM's new entries don't show up
The Campaign Log looks for them every minute and whenever you come back to the window; **Check for updates** does it now. On a vault from GitHub, the DM's changes reach the repository about 15 seconds after their last edit. On a shared folder, they only arrive once the folder is synced (e.g. `git pull`).

### How do I roll with advantage on a phone?
Open the roll log (the d20 at the end of the tab row on the sheet) and pick **Advantage** or **Disadvantage**. It applies to your next d20 roll only.

### The skill tree is empty or says the class has no level table
The class note needs a `## Klassentabelle` with a `Stufe` and a `Merkmale` column, and the character's `class` entry has to name that note exactly. See [[Skill Tree#for-the-dm-the-level-table]].

### The skill tree shows "Merkmal: …" placeholders instead of subclass features
The character has no `subclass:` in its `class` entry, or the subclass note has no `Stufe` / `Merkmal` table. The details panel of a placeholder says which.

### A skill tree tile has an unfitting icon
The icon is picked from keywords in the name and description. Set `Icon:` on the feature note to choose one, see [[Skill Tree#icons]].

### A character appears twice
Probably an old legacy sheet and a new sheet for the same character. Move the old one out of the vault (see [[Migrating from the Legacy Format]]).

### A link shows as "Unresolved"
The app found no note with that name. Links match the target note's `name` field or its file name (case doesn't matter). Check the spelling, including `ä/ö/ü/ß` and extra spaces.

### An item doesn't show up in the inventory search
Items need a matching tag (`Gegenstand/Waffe`, `Gegenstand/Behälter`, …). See [[Vault Setup#items]].

### An item doesn't fit into a container
The app checks two things:

- **Free slots:** there must be enough room left. They don't have to be next to each other, the app repacks the backpack if needed.
- **Item size:** an item's size is its slot count, and a container caps the size of each single item (`MaxGroesse`, maximum size). A backpack takes items up to 3 slots, a belt pouch only 1-slot items. An item with 4 slots fits into no backpack, however empty it is.

The warning says which of the two it is. If an item is bigger than the rules say (e.g. a tent with `Plaetze: 4` although the rules list it as large, `Groß`), ask the DM to fix the item note (see [[For the DM#containers]]).

### I can't equip an item
Only armour, shields, weapons and wearables can be equipped. A helmet, cloak, gloves, belt, boots, a necklace or a ring needs a `Trageplatz:` field (or a matching tag or magic `Art:`) so the app knows its slot (see [[For the DM#helmets-cloaks-gloves-belts-boots-necklaces-and-rings]]). Equipping also needs **Edit mode** on, and swapping fails if the old item has no room in your inventory.

### TP / RP maximum looks wrong
With a class note that has `BasisTP` / `BasisRP`, the app calculates the maximums itself and ignores `hp.max` / `resilience.max`. Hover the maximum: its tooltip shows the calculation per class. Check the class note, the level and the KO / EN values. See [[Endeavour Rules#tp-and-rp]].

### Armour class, initiative or spell DC look wrong
Endeavour characters don't use `armor_class`, `abilities` or `proficiency_bonus` from the sheet. The armour class comes from the `RK` of the armour linked with `armor:` (0 without armour), initiative from IN and BW, and the spell DC from the spellcasting attribute without a proficiency bonus. Check those values. See [[Endeavour Rules#armour-class]].

### A skill or saving throw has an unexpected bonus
Hover it: the tooltip lists every part of the bonus (attribute, skill value or proficiency, expertise, exhaustion), so you can see which one is off in the note.

### How do I get rid of Splitter, or bring Splitter back?
The scroll at the top right opens the menu; **Mentor & quest log** switches the mentor off or on. **Reset progress** starts the journey over. See [[Quest Log]].

### A feature is listed under the wrong heading
Actions, reactions and passive features are sorted by the `Einsatz` (usage) field of the feature note. Without it, a feature counts as passive. See [[Endeavour Rules#features]].

### The "Ruleset" badge shows the wrong ruleset
The badge is only a best guess based on your notes. It doesn't change how the sheet works.

## Screen and browser

### Which browsers does the app need?
Current Chrome, Edge, Firefox or Safari: Chrome and Edge 111 or newer, Firefox 128 or newer, Safari 16.4 or newer (on iPhone and iPad too). Older browsers miss CSS features the app is built on and show it broken. Saving to a vault folder additionally needs Chrome, Edge or Opera; see [[Home#quick-facts]].

### I have an ultra-wide monitor, can the app use the room?
Yes, from a window width of 1900 pixels. The sheet's tabs lay their cards out side by side instead of stacking them: the character sheet in four or five columns, the inventory in three, spell grades and journal sessions in columns, the biography in up to four. Most tabs then fit one screen without scrolling. The party page shows as many cards per row as fit (the whole party in one row on a very wide screen), and the start page hangs its feature banners beside the cards. Below 1900 pixels nothing changes, so a laptop, tablet or phone shows the familiar layout.

### Where are the licenses of the software the app uses?
Click **Licenses** at the bottom of any page. The app is free software under the MIT license and bundles a few open-source packages and fonts; the dialog lists each with its license text. ONNX Runtime, which runs the living portrait's cut-out, lists the libraries compiled into it as well (among them Eigen, under the Mozilla Public License 2.0), and the AI model the cut-out downloads is listed too.

## Still stuck?

Open an [issue](https://github.com/WalSplitter/dnd-companion-web/issues) and describe what you did, what you expected and what happened. The **Copy error report** button in the error log helps, but check it for private notes first.

---

Back to [[Home]]
