# Changelog

## 1.11.0

- "Equip:" bonuses (Spell Damage, Healing, Attack Power, Hit, Crit, Mana per 5 sec and the others) now count on German, French, Spanish, Russian, Brazilian Portuguese, Korean and Chinese clients too, not only in English.
- WoW Forever, Mists and Retail: bonuses written in the newer wording ("Increases your critical strike by 28", "Increases your armor by 50") count in every language, English included.
- "Improves your chance to hit" and "to get a critical strike with all spells and attacks" count for both attacks and spells.

## 1.10.3

- Shared window code updated (no visible change in Stat Delta).

## 1.10.2

- Marked as up to date for retail 12.1.7 and Titan Classic 3.80.2.

## 1.10.1

- The Tylesser settings window lists the addons in one column, each with its icon and name.

## 1.10.0

- Themes: pick one of eight looks (Runestone, Hearthwood, Classic, Slate, Dusk, Obsidian, Onyx, Bronze) with **Theme** at the top of the Tylesser settings window. One theme for every Tylesser addon, the same as Codex's when Codex is installed; it shows after a reload.

## 1.9.0

- The Tylesser settings window works with a controller in gamepad mode: the cursor moves into it when it opens and B closes it.

## 1.8.4

- Tylesser settings window: the addon list is narrower: each addon is a small square icon tile, three to a row; an addon with sub-pages (Buff Tracker's Party buffs and Dispels, ...) has a +/- in its tile's corner that shows or hides them.

## 1.8.3

- Shared window code updated (no visible change in Stat Delta).

## 1.8.2

- Tylesser settings window: each addon's row in the list shows only its icon (hover it for the name); sub-pages keep their names.

## 1.8.1

- Tylesser settings window: drag its bottom right corner to make it bigger, and each addon in its list shows its icon.

## 1.8.0

- **Best in your bags**: `/sdelta best` (or the **Best in your bags** button in the options) lists in chat the items in your bags that beat what you wear by your upgrade score, one for each slot. Hover an item you wear on the character window and its tooltip names a better one in your bags, like "Better in your bags: [Ring] (Upgrade: +4.2%)".
- **Upgrade arrows at the auction house**: the green arrow now also marks upgrades in the auction house's lists. In the browse list, gear with a random suffix ("of the Bear") gets no arrow, because its stats depend on the suffix; open the item to see an arrow on each of its auctions.

## 1.7.0

- **Clearer options page**: the options come in two titled sections, Stat changes and Upgrade score, and the score options sit under their own heading.
- **Tylesser settings window**: the options now open in a window of their own with room for everything, every Tylesser addon you have listed on its left. Options > AddOns has one **Tylesser** entry that opens it.

## 1.6.0

- **In your language**: German, French, Spanish, Russian and Brazilian Portuguese game clients now show the addon in their language (other clients stay in English). Russian clients get the game's own font for headings, since the addon's fonts have no Cyrillic letters.

## 1.5.0

- WoW Forever: **talents that turn one stat into another now count** under "Your character", at the rank you have. Mental Dexterity adds your Intellect to your Attack Power, so a +10 Intellect ring now shows +10 Attack Power for an Enhancement shaman. Also Careful Aim, Mental Quickness, Champion of the Light, Spiritual Guidance and Arcane Resilience, and the talents that raise a stat by a percentage (Ancestral Knowledge, Toughness, Lightning Reflexes and others). The upgrade score and arrows use these totals too. ([#2](https://github.com/Tylesser/StatDelta/issues/2))

## 1.4.0

- New: **one upgrade score for each talent group** (dual spec). Switching talents brings back that group's preset and points; the first switch starts from a copy. The score line in the options says which talents it is for.

## 1.3.0

- Options page: Esc > Options > AddOns > Tylesser - Stat Delta, also opened with `/sdelta` and from the addon menu next to the minimap.
- Upgrade score: pick a preset for your class and role, and the Stat Delta section shows "Upgrade: +4.2%" (or the difference in points) for each comparison. The presets are rough starting values; you can change the points for every stat. Saved per character, off until you pick a preset; "Off" clears the points. For Classic Era and WoW Forever only: on other game versions the score and arrows are off.
- Upgrade arrows: once a preset is picked, a green arrow in the top right corner marks upgrades in Blizzard's bags, in Baganator and on quest rewards. Can be turned off.
- Strength, Agility, Stamina, Intellect, Spirit, Armor, Block, resistances and weapon damage, speed and DPS are now read on every client language. "Equip:" effects still need an English client.
- Fixed: Weapon DPS was never counted.
- Item tooltips of other addons and chat links (ItemRefTooltip) get the Stat Delta section more reliably, also before they are on screen.

## 1.2.1

- The feedback window (`/sdelta feedback`) also points to tylesser.com for the other Tylesser addons.

## 1.2.0

- Works with DialogueUI's quest reward tooltips, and with the item tooltips of other addons and chat links, not only Blizzard's main tooltip.
- A `/sdelta feedback` command: it shows the link to tylesser.com/feedback, where you can report a bug or suggest an idea.

## 1.1.0

- New Tylesser look: the Stat Delta section in tooltips starts with a gold "Stat Delta" heading, and chat messages match the other Tylesser addons.

## 1.0.0

- First release.
- Hold Shift over an item to add a Stat Delta section to its tooltip, with the stat changes compared to your equipped item: green for gains, red for losses.
- Two sections: "Item stats" (the stats printed on the items) and "Your character" (totals after your class's stat conversions).
- Attack Power, Ranged Attack Power, Health, Mana and Armor from Strength, Agility, Stamina and Intellect, based on your class (Classic Era and WoW Forever). Estimated Crit, Dodge and Spell Crit at level 60.
- Equip effects: Spell Damage, Healing, school damage, Attack Power, Hit, Crit, Mana per 5 sec, Defense, Block and more.
- Rings, trinkets, two-handed weapons, dual wielding and off-hand items are compared with the right equipped items.
- `/sdelta` to turn the stat changes, or just the base stats, on and off.
