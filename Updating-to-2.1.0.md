2.1.0 cut the settings panel from about 150 options to 106, renamed roughly 45 of them, and
reordered every section. Most of your settings carry over, and a stock profile behaves exactly as
before.

## Check these three first

They kept one half of a merged pair, so they can turn something on that you had off.

- **Grey Out Bars & Names** kept the bars setting. If you greyed bars but not names, names are now
  greyed too.
- **Restore Previews** kept the food setting. If you previewed food only, Prayer and run energy now
  preview as well.
- **Prayer Bar** cannot be both hidden out of combat and limited to while praying. That combination
  now lands on While praying.

## Options that are gone

- **Show Pet Names**, because pets never get a bar or a name now.
- The **Toggle Weakness Icons** hotkey. Any key you had bound to it does nothing.
- The gradient's mid and low colours and their midpoints, the shield, charge and stamina colours,
  the damage trail's hold and drain timings, and the death fade length. All are now fixed at their
  old defaults, and the features themselves stay.

## Settings that were renamed

| Old | New |
|---|---|
| Show for Self, Show for Other Players, Always Show *x* Bar | **Show Bar** - Never, When tracked, Always |
| Hide Native Health Bar | **Hide Native Bar** |
| Prioritize Self on Same Tile | **Prioritize Self** |
| Grey Out Health Bars, Grey Out Names | **Grey Out Bars & Names** |
| Show Weakness Icon | **Weakness Icon** - Off, Icon, Icon & percent |
| Show Shield Bar, Show Charge Bar | **Shield Bar**, **Charge Bar** |
| Charge Bar Width, Height, Gap | **Charge Width**, **Height**, **Gap** |
| NPC Blacklist | **Blacklist** |
| Target Bar — Style, Target Bar — NPC Info | **NPC Bar — Style**, **NPC Bar — Info** |
| Behavior, Hotkeys | **Behavior & Hotkeys** |

Eleven checkbox pairs became single dropdowns. The dropdown keeps the stored value of its "show"
half, so the migration runs once on startup and needs nothing from you.

Anything set to a non-default value that is not listed above came through unchanged.
