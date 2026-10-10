# Owlbear Rodeo

The companion runs as an extension inside [Owlbear Rodeo](https://www.owlbear.rodeo), right next to the map. During a session the room holds the values that change round by round (HP, temp HP, resilience, AC), so everyone sees them at once, and each player's companion saves their own character back to the vault.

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

## Who does what

| Who | What to do |
| --- | --- |
| **GM** | Open **Game table**, select a token on the map, choose the character and click **Link**. The token is renamed after the character. Its values from the vault become the room's live values. |
| **Player** | Open your character in the companion and tick **My character**, then switch on **Edit**. From then on, changes made anywhere in the room are saved to your vault. |
| **Everyone** | **Game table → Party, live** and the sheets of linked characters show the live values. |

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

Each player can switch this off with **Show rolls in the room** on the bar above the sheet. Rolls on unlinked characters stay in the companion.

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
| No effect on the token | The character must be linked to a **visible** token on the current map, and **Show rolls in the room** must be on. Effects only come from the sheet of a linked character. |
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
