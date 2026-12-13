# Owlbear Rodeo

The companion runs as an extension inside [Owlbear Rodeo](https://www.owlbear.rodeo), right next to the map. During a session the room holds the values that change round by round (HP, temp HP, resilience, mana, AC, conditions, initiative), so everyone sees them at once, and each player's companion saves their own character back to the vault.

## Install the extension (GM)

1. In Owlbear Rodeo, open **Extensions → Manage Extensions → Add custom extension** and enter:
   ```
   https://walsplitter.github.io/dnd-companion-web/owlbear-manifest.json
   ```
2. Turn the extension on for your room (when creating the room, or by editing it). Everyone who joins the room gets it automatically. Players don't install anything.
3. A **d20** appears in the toolbar at the top left. Click it to open the companion as a panel. Opening takes a moment: a small box under the icon says so. Wait for the panel, and don't click the icon again meanwhile, as that cancels the opening. Once the panel is open, click the icon again to dock it left or right, narrow or wide, or to close it.

## The panel

- The companion opens as a panel at the right edge and stays open while you use the map, the players list or other extensions. Owlbear doesn't let extensions be dragged around freely; the d20's menu docks it left or right, narrow or wide.
- **–** at the top right minimizes it to a round d20 button next to the arrow that collapses Owlbear's tools, ringed by your character's HP. A click on it (or on the d20 in the toolbar) brings the panel back as it was. **✕** closes it.
- The panel follows the window's size without reloading. Drag its inner edge, its bottom edge or the corner between them to size it for your screen (the arrow keys work on a focused grip, too). A double click on a grip returns to the default. Narrow or wide in the d20's menu also resets a dragged width.

Inside Owlbear, vaults open **from GitHub** ([[GitHub Sync]]) or the sample. Browsers don't let embedded pages open folders on your device. Owlbear keeps its own storage, so enter your GitHub access token there once, even if you already use the app elsewhere.

## The party's room link

Pin the party's Owlbear room to the party overview (the character list), so nobody has to dig through the chat for the link:

1. In the overview's header, click **Link Owlbear room**.
2. Paste the room's link from Owlbear's address bar (it starts with `https://`) and click **Save**.
3. From then on, **Owlbear room** opens the room in a new tab, for everyone who opens the vault.

The pencil (**Edit Owlbear link**) changes it; saving it empty removes it. Anyone in the party who may edit the vault can set it. It's stored as `owlbear:` in the campaign note (`Kampagnenbuch.md`, see [[Campaign Log]]) and committed with the vault like any other change. Without a campaign note, the link can't be added yet: the note is created with the first log entry.

## Tokens for your characters

The **token workshop** turns a character's portrait into a round token, ready to drop into the room.

1. Open the character's **Biography** tab and click **Create token** under the portrait.
2. **Picture:** the portrait is used. **Upload picture…** takes another one instead. Drag the picture to move it, scroll (or use the **Zoom** slider) to zoom; **Reset** centres it again. Without a picture, the token shows the first letter of the name.
3. **Frame:** **Class frames** has one frame per class (★ marks the one for this character's class, e.g. *Oath* for paladins, *Pact eye* for warlocks); **General** has frames for everyone (Gilded, Runes, Iron, Dragon scales, Frost, Eldritch, …).
4. **Colour:** the class colour, a preset (Gold, Silver, Crimson, …) or a colour of your own.
5. **Name banner:** a banner with the name below the token, on or off; the text can be changed.
6. **Size:** **Standard** (280 px, one grid square), **Sharp** (512 px) or **Large & print** (1024 px). Click **Download PNG**; the background is transparent.

In Owlbear, drag the PNG into the room or upload it under **Assets**, then link the token to the character (see below). Picture position, frame, colour and banner are remembered per character in this browser. The picture never leaves your device.

## Who does what

| Who | What to do |
| --- | --- |
| **GM** | Right-click a token and choose **Link to a character**, or open **Game table** and select the token on the map. Choose the character and click **Link**. The token is renamed after the character. Its values from the vault become the room's live values. |
| **Player** | Open your character in the companion and tick **My character**, then switch on **Edit**. From then on, changes made anywhere in the room are saved to your vault. |
| **Everyone** | **Game table → Party, live** and the sheets of linked characters show the live values. Right-click a linked token and choose **Open character sheet** to jump to its sheet. While a sheet is open, clicking another linked token on the map switches to that character's sheet. |

A token that was linked in an earlier session comes back on its own: the GM's companion puts every linked character in the scene into the room again. **Remove** on the game table takes a character out of the room and unlinks its tokens.

### How a change travels

```mermaid
flowchart LR
  P["📜 Player's sheet"] <--> R[("Owlbear room<br>live values")]
  GM["🛡️ GM's sheet<br>(HP, temp HP, RP only)"] --> R
  C["⚔️ Clash!"] <--> R
  R -->|"player's companion saves"| V[("Player's vault<br>(GitHub)")]
```

- **The player changes HP or temp HP on their sheet.** The room has the new value at once, Clash shows it, and the player's vault saves it.
- **The GM changes HP or temp HP in Clash.** The room takes it over, every companion shows it, and the **player's** companion saves it to the vault.
- **The GM changes HP, temp HP or resilience on a player's sheet.** The value goes to the room only. The player's companion saves it. The rest of the sheet (inventory, spell slots, …) stays read-only for the GM.

Only the player who claimed a character ever writes its file, so there are no commit conflicts between GM and player.

> **The player's companion must be open to save.** The sync with Clash runs in the background for everyone, but saving to the vault happens in the player's panel. If it was closed, the sheet shows a notice next time it opens: **Save Owlbear values** keeps the room's values, **Send vault values to Owlbear** keeps the vault's.

## Clash!

If a linked token is also in the [Clash!](https://extensions.owlbear.rodeo/clash) combat tracker:

| Value | Linking fills Clash | Clash → sheet | Sheet → Clash |
| --- | :---: | :---: | :---: |
| Name | ✔ | | |
| HP | ✔ | ✔ | ✔ |
| Temp HP *(once the column is on in Clash)* | ✔ | ✔ | ✔ |
| Max HP, AC | ✔ | | ✔ |
| Resilience | Clash has no field for it, so it stays on the sheet. | | |

Clash doesn't document how it stores its values. If a Clash update breaks the sync, select the token on the **Game table** and open **Token data**. It shows everything Owlbear keeps on the token. Please attach that to a [bug report](https://github.com/WalSplitter/dnd-companion-web/issues).

## Rolls and effects

Rolls on the sheet of a linked character go to the whole room:

- **An attack roll (weapon or spell) closes in on the character's token**: a turquoise reticle turns and shrinks onto the token and flashes as it locks on, with the total rising on the **left**. A natural 20 locks on in gold and flashes brighter; a natural 1 is grey and drifts off target.
- **A damage roll (weapon or spell) flares out of the token**: two rings sweep outwards and the total rises on the **right**. The colour follows the damage type (fire orange, cold blue, necrotic purple, …) and turns red and bigger on a critical hit (Shift+click).
- **Checks and saves come as a notification** for everyone, e.g. `🎲 Borin Eisenfaust · Perception: 14  [12] + 2`. ✦ marks a natural 20, ✗ a natural 1. Attacks and damage come as a notification too, if the character has no token on the current map.

**Show rolls** on the bar above the sheet sets who sees them, for each player:

| Setting | Who sees the roll |
| --- | --- |
| **to everyone** | The whole room: notification and effect on the token. |
| **to the GM only (hidden)** | Only the GM. Marked with 🔒. Hidden rolls still reach every player's browser, they are only not shown there. They are not protected against a look into the browser's developer tools. |
| **to no one** | Nobody. The roll stays in the companion. |

Rolls on unlinked characters stay in the companion.

## Initiative

Rolling initiative on the sheet of a linked character enters it at the table. Endeavour characters roll twice: **Turn order** (Instinkt) and **Starting AP** (Beweglichkeit, which also gives the action points). **Game table → Party, live** then lists the party in turn order, with the action points. The GM resets everyone's initiative with **Reset initiative** before the next fight.

If the token is in Owlbear's own **Initiative Tracker**, the turn order roll is written there as well. The same goes for Clash, as long as the token already has an initiative field there. Initiative is entered even with **Show rolls** set to *to no one*.

## Conditions on the token

Conditions (rule `Zustände`, e.g. *Liegend*, *Blind*, *Verängstigt*) and exhaustion show as a ring around the token:

- **One condition** (or exhaustion alone): a coloured ring with a medallion and the condition's name. Exhaustion shows its level as a red number.
- **Several**: one bronze ring with a medallion for each, side by side over the top. Exhaustion comes first. From seven on, the last medallion shows *+n*.
- **Mana** is a blue arc on the left of the token.

The lower half stays free for Clash's HP bar. Every player's browser draws the rings for itself; nothing is added to the scene.

**Who sets conditions:** the GM, and the player who ticked **My character**. Use the bar above the sheet, or the **Game table**. The player's companion saves them to the character's note (`conditions.active`, see [[Vault Setup]]). When the character enters a new room, it brings its conditions along.

## Game table for the GM

- **Party, live** shows each linked character's HP, RP, AC, mana, passive perception, exhaustion, conditions and initiative.
- **Hand out loot**: choose a character and an item. An item with a note in the vault goes into the inventory with all its stats. Anything else becomes a temporary item with the number of slots you set. The loot waits in the room until the player's companion is open with **Edit** on, and then lands in the inventory by itself. **Withdraw** takes back loot that hasn't arrived yet.

## Testing the player side as a GM

You are always the GM in a room you created. To see the player side, join your own room a second time:

1. Copy the room's link from the browser's address bar.
2. Open it in a **private/incognito window** or a second browser. Owlbear asks for a name. Players don't need an account. That window joins as a **player**.
3. In the player window, open the companion (d20), open the same vault and the linked character, and tick **My character**.
   - For a quick test without GitHub, open **Explore the sample vault** in both windows. Its edits stay in memory and are never saved.
   - To test saving for real, open the GitHub vault in the player window and switch on **Edit**. Private windows don't share storage, so enter the token again.
4. Now change HP in Clash (GM window) or on the sheet (player window), and watch the other window follow.

Owlbear's player list (top right in the GM window) shows the second connection.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| The box under the d20 stays empty or the panel doesn't open | Wait a few seconds. If nothing happens, reload the Owlbear page (F5) and click the d20 once. |
| The panel stays white right after an update | Your browser still holds the previous version for a few minutes. Close the panel, reload the Owlbear page with Ctrl+F5 (or wait a few minutes) and open it again. |
| The panel moved after resizing the window | It moves back next to Owlbear's tools a moment after you stop resizing, and reloads on the page it showed. |
| I can't change anything on my character's sheet | Tick **My character** on the bar above the sheet, and switch on **Edit**. Without it the sheet of a linked character is read-only. |
| Changes from the room didn't reach my vault | Your companion was closed. Open your character: the notice above the sheet offers **Save Owlbear values**. |
| The token in Clash still has its old name | Linking renames it. For a token linked before this existed, click **Unlink** and **Link** again. |
| Temp HP don't show up in Clash | Turn on the temp HP column in Clash's settings. Until then Clash has no field for them. |
| No effect on the token | The character must be linked to a **visible** token on the current map, and **Show rolls** must be set to *to everyone* (or *to the GM only*, for the GM's screen). Effects only come from the sheet of a linked character. |
| No condition rings or mana arc after an update | The rings are drawn by the background page. Reload the Owlbear page (F5). With a local build, restart `npm run dev` first. |
| Loot doesn't arrive | The player's companion must be open, with **My character** ticked and **Edit** on. Until then the loot waits on the **Game table**. |
| A linked token is missing from *Party, live* | Only the GM's companion adds it. Open the companion as GM with the vault that has the character. |
| Two d20 buttons, everything happens twice | The extension is added twice (e.g. the released version and a local one). Turn one of them off for the room. |

## Testing a development build

To try a local build in Owlbear before it is released (developers only):

1. Start the dev server in the project folder:
   ```
   npm run dev
   ```
2. In Owlbear, add a custom extension with the address `http://localhost:5173/owlbear-manifest.json`. If Vite picked another port, use the one it printed.
3. Turn the local extension on for your room and the released one **off**, or everything runs twice.
4. Changes to the panel reload on their own. For changes to the background page (Clash sync, roll effects), reload the Owlbear page (F5).

`localhost` only works on your own computer. Extensions are switched on per room, so other players in that room would try to load your local build and get nothing: test in a room of your own, with a private window on your computer as the player (see above).
