# Trays

Click **Attacks**, **Skills**, **Spells**, **Items** or **Misc** on the HUD to open its tray; click it again, or press **Escape**, to close it. Each button shows how many actions it holds. Trays never scroll: long lists come in pages, with **Previous page** and **Next page** buttons.

**Click a tile** to use it. Every roll goes through the RMU system, so its dialogue and chat card are the same as from the sheet. The tray closes once the roll starts, unless it is pinned; if the roll can't go ahead (no target, weapon not equipped), you get a warning and the tray stays open.

**Right-click a tile** for its menu: **Add to quick actions** (see [Quick actions](Quick-actions)), and, for an attack or item, **Equip** or **Unequip** and **Open Item**.

**The pin** at the end of a tray's head keeps trays open after a roll or a click on the map (one choice for all trays). **Escape**, the tray's own button or **Collapse** still close it.

**Columns:** trays show one, two or three columns of tiles, set in the [Layout panel](Layout-panel). With one column, tiles also show their detail line.

When the HUD is in a window, one tray is always open and fills the space there is: see [The HUD in a window](The-HUD-in-a-window).

## Attacks

Melee, ranged, natural and shield attacks, in their own sections. Each tile shows the total OB; its tooltip gives the skill, table, handedness, size, reach or range, fumble range, ranks, item bonus and total.

- An attack needs at least one target: target a token (Foundry's **T** key) before you click.
- An attack whose weapon is not equipped is dimmed. Right-click it to **Equip** it.

## Skills

![The Skills tray with its category chips and Ranked only](screenshots/tray-skills.png)

- Every skill the system can roll, untrained ones included, sorted by **category chips** (one category at a time).
- **Ranked only** in the tray's head hides skills without ranks; it is saved for you, and it also filters search and the counts.
- **Search** finds a skill by name across every category; results come in pages like any section.

## Spells

![The Spells tray with its list type tabs and list chips](screenshots/tray-spells.png)

- **Tabs** for each list type (Base, Open, Closed and so on), with **Favourites** first when the sheet has favourite spells.
- Then **list chips**, one per spell list; a tab with more than 18 lists shows one drop-down list picker instead.
- Each list's title carries its **Spell Mastery** button, which rolls that list's Spell Mastery.
- Tiles read like "Blur (1)", with the SCR, and the OB as a second value on attack spells. Instantaneous and subconscious spells carry a small mark.
- **Instantaneous** and **Subconscious** in the tray's head narrow the tray to those spells (both on: spells that are both). Each is saved for you; a tray emptied by its filters stays open and says so.
- **Search** finds a spell by name across all your lists.
- **Click** a spell to make its Spell Casting Roll (SCR); the system's chat card carries on to any attack or template.

## Items

Every magic item the character carries, each in its own section titled with its state (Equipped, Carried):

- Castable spells show their charges or PP cost; click one to cast it from the item, as from the sheet.
- Constant and triggered spells are listed for information: a click tells you when they work.
- **Right-click the item's title** to **Equip**, **Unequip** or **Open Item**.
- Item charges are shown as the system reports them. The RMU system does not track item charges yet; it will in a future release.

## Misc

- **Resistances:** each resistance roll, with its bonus.
- **Endurance:** the **Physical** and **Mental** Endurance checks.
