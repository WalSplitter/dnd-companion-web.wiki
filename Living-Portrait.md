The **Biography** tab shows your character as a **living portrait**: cut out of their portrait picture and standing in a scene that suits their class. They breathe, the lower part of their figure (a cloak, a robe) moves in the wind, and whatever glows in the picture (magic, runes, eyes) pulses. Embers, fog, leaves or rain drift before and behind them. It's a bit of fun for the table and changes nothing on the sheet.

## Making the cut-out

Until you cut the character out, the whole picture stands in the scene. To cut it out:

1. Click **Cut out & animate the character** on the portrait (or the wand button below it).
2. **Drag a frame around the character.** The model needs one clear main subject. For a **collage**, frame the panel with the whole figure; on the full collage it finds nothing. **Whole picture** resets the frame. With the keyboard, the arrow keys move the frame and Shift + arrow keys resize it.
3. Click **Cut out**. The first time, the AI model is downloaded once (about 100 MB, with a progress bar). After that, a cut-out takes a moment on the graphics card or a few seconds on the processor.
4. **Touch it up with the brush.** The faint parts of the picture are not part of the figure. **Erase** removes what doesn't belong (background, other panels of a collage); **Paint back** adds what's missing. **Size** sets the brush, **Undo** takes back a stroke, **Run again** goes back to the frame. If the model found nothing, *Paint back* is already selected.
5. **Apply.** The cut-out is saved in this browser, for this picture.

The wand button below the portrait opens the cut-out again for changes; **Remove cut-out** in the dialog brings the whole picture back.

The original picture then sits in a **medallion** in the corner. Drag it to move the visible part, scroll on it to zoom (remembered per character).

## Moods and signature moves

The buttons below the portrait:

| Button | What happens |
| --- | --- |
| **At rest** | the figure breathes, cloth moves gently, the glow pulses slowly |
| **Gather power** | more particles, an aura behind the figure, the glow swells |
| **✦ signature move** | the class's move, played once |
| ⏸ | pauses the animation |

The scene and the move depend on the character's (first) class:

| Class | Scene | Signature move |
| --- | --- | --- |
| Warlock, Hexenmeister, Fluchwirker | misty ruins | Eldritch blast |
| Wizard, Magier, Arkanist | wizard's tower | Arcane circle |
| Cleric, Kleriker | cathedral | Divine light |
| Paladin | cathedral | Divine smite |
| Fighter, Kämpfer, Krieger | battlefield | Blade storm |
| Taktiker | battlefield | War horn |
| Barbarian, Barbar, Berserker | battlefield | Rage |
| Rogue, Schurke, Gauner | rooftops in the rain | Vanish |
| Ranger, Waldläufer | forest | Volley |
| Druid, Druide, Naturalist | sacred grove | Wild growth |
| Monk, Mönch | mountain peaks | Ki wave |
| Sorcerer, Zauberer | storm | Chaos bolt |
| Bard, Barde | tavern | Encore |
| Artificer, Magieschmied | workshop | Overdrive |
| any other class | hills at dusk | Flare |

The colours of the scene and the particles follow the picture: the most vivid colour in it (a warlock's green fire, a sorcerer's lightning) tints the effects.

If your device is set to **reduce motion**, the portrait stands still until you press a button.

## Without a picture

A character without a portrait gets a drawn figure instead: outfit and pose from the class, height and build from the species and the appearance fields (`height`, `size`, `weight`, `age`, `hair`, `skin`), and the equipped weapons and shield in the hands.

## Storage and privacy

- **Your picture never leaves your device.** The cut-out runs in your browser.
- **The AI model** ([BiRefNet](https://github.com/ZhengPeng7/BiRefNet), MIT license) is downloaded from Hugging Face on the first cut-out. Hugging Face receives your IP address for that download, nothing else. The file is checked against a fixed hash before it is used.
- **What stays in the browser:** the model (about 100 MB), so the next cut-out needs no download, and your cut-outs (a small mask per picture). The cut-out dialog shows when the model is stored; **Delete model** removes it, and the next cut-out downloads it again. Clearing the site data removes both.
- **Memory** for the computation (up to about 2 GB on the processor) is given back as soon as a cut-out is done.
- Cut-outs are kept **per browser and device**; they aren't saved into the vault.

## Troubleshooting

- **The cut-out is empty or misses parts.** Frame the character more tightly, especially in a collage, and use **Paint back**. Dark figures in dark fog can lose a few edges.
- **"The graphics card can't run the model – switching to the processor".** Some graphics cards can't run this model; the app then computes on the processor, which takes a few seconds longer. Nothing to do.
- **The download fails.** The model needs a connection to `huggingface.co` once. Browser extensions or networks that block it prevent the first cut-out. Making a cut-out needs a connection anyway; a finished living portrait works offline too.
- **The browser runs out of memory.** Close other heavy tabs and try again; on older phones the processor path may be too much.

---

Back to [[Home]]
