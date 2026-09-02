# Boss and mechanic support

What the HP number, shield bar and charge bar actually cover today. Anything not listed here still
gets a normal bar; it just falls back to a percentage when the max HP is unknown.

## Precise NPC HP

The plugin ships max HP values for roughly 4,100 NPC ids, so an NPC bar can show a real number
instead of the coarse ratio the game transmits. Where an id has no known max HP, the bar shows a
percentage instead. Which of the two you see is also a setting: **Display Mode** in NPC Bar — Style
picks number, percentage, both, or a bar with no text at all.

### Tombs of Amascut

Max HP is scaled for raid level, path level and party size, so the numbers match the raid you are
actually in rather than a solo level-0 baseline.

In a team, **minions fall back to a percentage**. The party-size scaling is only documented for
bosses, so a number on a minion would be a guess. Bosses keep their number in a team, because the
game's own HUD carries the scaled figure for them.

### Doom of Mokhaiotl

- Max HP follows your **delve level**, picked up from the delve chat message, so the number stays
  right as you go deeper.
- All three combat forms are tracked, so the number survives him shielding and burrowing rather
  than dropping to a percentage mid-fight.
- **Shield bar:** while he is shielded, the bar shows the shield's remaining strength in the Shield
  Bar Color instead of his hitpoints.
- **Charge bar:** a second bar beneath his own fills while he winds up his beam attack.

Known gap: the charge fill was measured at delves 1-3. If the wind-up changes at deeper delves, the
fill may finish slightly early or late there.

### Kephri

She spawns already shielded and runs a three-cycle loop: shield, recharge, shield again, three
times over, then her true health phase. Both the shield and its recharge drive the **shield bar**,
so that whole stretch reads as a shield rather than as her hitpoints. Her health phase draws as a
normal HP bar.

### Yama's void flares

Each flare gets a **charge bar** that fills from the moment it spawns to the moment it detonates,
26 ticks later. Yama himself and the flares both get normal HP bars.

Known gap: in phase 3 a flare appears to spawn part-damaged rather than at full HP, so its HP can
read high until it takes a hit. Tracked in [issue #31](https://github.com/waitstepbro/custom-hp-bar/issues/31).

## Other bundled data

None of this needs a lookup at runtime; it all ships with the plugin.

| Data | Coverage | Drives |
|---|---|---|
| Max HP | ~4,100 NPC ids | The HP number on NPC bars |
| Elemental weakness | 1,762 NPCs | The surge icon and weakness percentage |
| Known-aggressive monsters | 2,831 ids | Aggressive name, bar colour and icon |
| Pets | 445 ids | The Show Pet Names toggle |

Aggression is a flat list rather than per-location, so a monster that is aggressive in one place and
tolerant in another gets a single answer everywhere.

## Requesting support for another encounter

Open an issue with the boss or NPC name and what the bar does today. Shield and charge mechanics
need a live capture to add, so a short clip of the fight is worth far more than a description - see
[Reporting a bug](Reporting-a-bug).
