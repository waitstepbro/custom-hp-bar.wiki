# Boss and mechanic support

What the HP number covers, and which encounters have extra handling. The shield and charge bars have
their own page: [Shield and charge bars](Shield-and-charge-bars).

## Precise NPC HP

### Why the number is not just read off the game

The game does not send an NPC's current hitpoints. It sends a **ratio out of a scale** - a bar
that is so many segments full out of so many, usually 30 - which is all the native bar needs in
order to draw. Two NPCs on 40% look identical over that wire whether they have 50 hitpoints or 500.

The plugin ships max HP values for roughly 4,100 NPC ids. With a max HP to multiply the ratio by,
that same message becomes a real number. Between updates, hitsplats landing on the NPC adjust the
figure, so the number moves with your hits rather than stepping only when the game refreshes.

Where an id has no known max HP there is nothing to multiply, and the bar falls back to a
percentage. **Display Mode** in NPC Bar — Style controls which you see when both are available:
number, percentage, both, or a bar with no text at all.

### Tombs of Amascut

ToA scales monster HP by raid level, path level and party size, so a fixed table would be wrong in
almost every raid. The plugin applies the same scaling, in the same order the game does, and the
numbers match the raid you are actually in.

In a team, **minions fall back to a percentage**. The party-size term is only documented for bosses,
so a number on a minion would be a guess, and a confident wrong number is worse than a percentage.
Bosses keep their number in a team, because the game's own HUD carries the scaled figure for them.

### Doom of Mokhaiotl

- Max HP follows your **delve level**, picked up from the delve chat message, so the number stays
  right as you go deeper.
- He swaps between three combat forms during a fight - standing, shielded and burrowed - and all
  three are tracked, so the number survives the swaps instead of dropping to a percentage.
- His shield and his beam wind-up drive the [shield and charge bars](Shield-and-charge-bars).

### Kephri

Her shielded, recharging and true-health forms all carry HP values, so the bar stays a number the
whole way through. The first two draw as a [shield](Shield-and-charge-bars), because that is what
they are.

### Yama

Yama himself and his void flares both get normal HP bars. Each flare also gets a
[charge bar](Shield-and-charge-bars) running from its spawn to its detonation.

Known gap: in phase 3 a flare appears to spawn part-damaged rather than at full HP, so its HP can
read high until it takes a hit. Tracked in
[issue #31](https://github.com/waitstepbro/custom-hp-bar/issues/31).

### Moons of Peril

The three bosses carry HP values. The invisible mechanic entities that share the room are
deliberately excluded, so you do not get a bar or a name floating over nothing.

## Other bundled data

None of this needs a lookup at runtime; it all ships with the plugin.

| Data | Coverage | Drives |
|---|---|---|
| Max HP | ~4,100 NPC ids | The HP number on NPC bars |
| Elemental weakness | 1,762 NPCs | The surge icon and weakness percentage |
| Known-aggressive monsters | 2,831 ids | Aggressive name, bar colour and icon |
| Pets | 445 ids | The Show Pet Names toggle |

Aggression is a flat list rather than per-location, so a monster that is aggressive in one place and
tolerant in another gets a single answer everywhere. The aggressive marking still clears itself when
the game's tolerance timer expires.

## Requesting support for another encounter

Open an issue with the boss or NPC name and what the bar does today. A missing max HP row is a small
fix. Shield and charge mechanics need a live capture to add, so a short clip of the fight is worth
far more than a description - see [Reporting a bug](Reporting-a-bug).
