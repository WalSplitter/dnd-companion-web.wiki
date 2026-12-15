The **DM tools** are a screen for running the table: initiative, encounter balance, secret rolls and an oracle for when the players go off script. Open them from the start page with **Step behind the DM screen** (the red card below *Continue your journey*), or go to `/dm`.

They work **without a vault**. If one is open, they know the party: the heroes can join the initiative, their levels feed the encounter balance, and their checks can be rolled in secret.

> 💡 The DM tools write nothing to your vault. The initiative and the encounter plan are remembered **in this browser**, so a fight paused at the end of an evening is still there next time.

## Initiative

| Do this | How |
| --- | --- |
| Add monsters or NPCs | Fill in **Name**, **Count**, **Init** (the initiative bonus) and optionally **HP** and **AC**, then **Add**. *Goblin* × 3 becomes *Goblin 1–3*; each rolls its own initiative (d20 + bonus). |
| Add the party | **+ Party** adds every hero from the open vault who isn't in the list yet, with their initiative bonus and current HP, and rolls for them. |
| Change an initiative | Type over the number at the start of the row; the list re-sorts. |
| Roll again for everyone | **Reroll all**. |
| Run the fight | **Start fight** gives the turn to the highest initiative; **Next turn** passes it on, **Back** undoes a turn passed by mistake. The badge shows the round. |
| Deal damage or heal | Type the amount in the **±** field of a row: **Enter** or the blade deals damage, **Shift+Enter** or **+** heals. HP stay between 0 and the maximum. |
| Keep a note | The line under the name: *concentrating*, *prone*, *behind the pillar*. |
| Finish | **End fight** keeps everyone on the list for the next fight; **Clear** empties it. |

Ties go to the higher bonus, then to heroes, then to whoever was added first. Anyone at 0 HP is greyed out. Monsters at 0 HP are skipped; **heroes at 0 HP keep their turn** for their death saves.

Heroes show their AC only on D&D sheets. On Endeavour sheets the armour value is damage reduction, not a target to hit (see [[Endeavour Rules]]).

## Encounter balance

1. **Party:** one chip per hero with their level. Adjust them with − and +, add or remove heroes, or take the levels from the open vault with **Use vault party**.
2. **Monsters:** add a row per kind of monster with name, count and challenge rating (**CR**). Each row shows the XP it is worth.
3. The bar weighs the monsters' XP against the party's budget and names the difficulty:

| Difficulty | Monster XP |
| --- | --- |
| Trivial | less than half the *low* budget |
| Low | up to the *low* budget |
| Moderate | up to the *moderate* budget |
| High | up to half again the *high* budget |
| Deadly | more than that |

**Add monsters to initiative** puts the monsters into the initiative list, initiative already rolled. Add their HP there if you want to track them.

> ⚠️ The budget follows the XP tables of the D&D 2024 *Dungeon Master's Guide*. It is a rule of thumb, and for Endeavour groups only a rough guide.

## Secret rolls

Rolls only you see:

- **d4 to d100:** one click each.
- **Formula:** anything the sheet's dice understand, such as `2d6+3`, `1W20-1` or `4d8+1d6`. A natural 20 or 1 on a single d20 is marked.
- **Veil:** blurs the results until you point at them (or focus them with the keyboard), against curious glances at your screen.
- **Secret party check** (with a vault open): pick Perception, Insight, Stealth, Investigation or Survival and click **Roll for everyone**. Each hero's result is listed, the highest first, with their passive value in brackets.

The last twelve rolls are kept until you leave the page.

## Oracle

Click a kind for something to work with right away:

| Kind | You get |
| --- | --- |
| **NPC** | a name, a look, a manner and a secret |
| **Tavern** | a name and what it is known for |
| **Loot** | a find for an empty pocket |
| **Weather** | the day's weather, sometimes ominous |
| **Hook** | the start of an adventure |
| **Twist** | something that changes a scene |

**Ask again** draws another of the same kind; the last few results stay listed below. The tables come in English and German and follow the app's language.
