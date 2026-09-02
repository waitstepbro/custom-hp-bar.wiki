# Boss and mechanic support

What the HP number covers, and which encounters have extra handling. The shield and charge bars have
their own page: [Shield and charge bars](Shield-and-charge-bars).

## Precise NPC HP

### Why a number is not simply read off the game

The game does not send an NPC's current hitpoints. It sends a **ratio out of a scale** - a bar so
many segments full out of so many - which is all the native bar needs to draw. Two NPCs on 40% look
identical over that wire whether they have 50 hitpoints or 500.

The plugin ships max HP values for roughly 4,100 NPC ids. With a max HP to multiply the ratio by,
that same message becomes a real number, and hitsplats landing between updates adjust it, so the
number moves with your hits instead of stepping only when the game refreshes.

An NPC with no known max HP shows a **percentage** instead. **Display Mode** in NPC Bar — Style
picks what you see when both are available: number, percentage, both, or a bar with no text.

## Tombs of Amascut

ToA scales monster HP by raid level, path level and party size, so a fixed table would be wrong in
almost every raid. The plugin applies the same scaling in the same order, and the numbers match the
raid you are in.

In a team, **minions show a percentage**. The party-size scaling is documented for bosses only, so a
minion's number would be a guess. Bosses keep their number in a team.

## Doom of Mokhaiotl

- Max HP follows your **delve level**, read from the delve chat message, so the number stays right
  as you go deeper.
- He swaps between three combat forms - standing, shielded and burrowed - and all three carry HP
  values, so the number survives the swaps instead of dropping to a percentage.
- His shield and his beam wind-up drive the [shield and charge bars](Shield-and-charge-bars).

## Kephri

Her shielded, recharging and true-health forms all carry HP values, so the bar stays a number the
whole way through. The first two draw as a [shield](Shield-and-charge-bars).

## Yama

Yama and his void flares both get normal HP bars, and each flare gets a
[charge bar](Shield-and-charge-bars) running from its spawn to its detonation.

## Moons of Peril

The three bosses carry HP values. The invisible mechanic entities sharing the room are excluded, so
no bar or name floats over nothing.

## Bundled data

None of this needs a lookup at runtime; it all ships with the plugin.

| Data | Coverage | Drives |
|---|---|---|
| Max HP | ~4,100 NPC ids | The HP number on NPC bars |
| Elemental weakness | 1,762 NPCs | The surge icon and weakness percentage |
| Known-aggressive monsters | 2,831 ids | Aggressive name, bar colour and icon |
| Pets | 445 ids | The Show Pet Names toggle |

Aggression is a flat list rather than per-location, so a monster aggressive in one place and
tolerant in another gets one answer everywhere. The marking still clears when the game's tolerance
timer expires.

If an NPC shows a percentage where you expect a number, its max HP is missing from the table. Post
the NPC's name on [Issues](https://github.com/waitstepbro/custom-hp-bar/issues) and it can be added.
