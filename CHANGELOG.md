# Changelog

## 1.1.2
- New player settings `FixTooltips` and `FixImbuementIcon` (both on by default, so nothing changes unless you turn them off),
  to narrow down a reported stutter ([#1](https://github.com/jnxldr/VRising-PotionDuration/issues/1)). With
  `FixImbuementIcon = false` the imbuement icon fix doesn't run at all.
- The player's log line at start shows both settings.

## 1.1.1
New icon; README gains a Credits section. No code changes: the mod works exactly as 1.1.0, so updating is optional.

## 1.1.0
- Imbuements (weapon coatings: Blood, Chaos, Frost, Illusion, Storm, Unholy) last `ImbuementMinutes`, 1 to 1440 minutes;
  default 120 (base game 60). The coating tooltips follow.
- The imbuement's buff icon shows its timer above 60 minutes when the mod is installed on the player's game
  (the base game's icon shows no timer then).

## 1.0.0
First release.
- Potions and brews (`PotionMinutes`) and elixirs (`ElixirMinutes`) last a configurable time, 1 to 1440 minutes;
  default 120 (base game 60).
- The buff icon timer and the tooltips (bag item and buff icon) show the new time when the mod is installed on the player's game.
- Advanced: `Include`, `Exclude`, and `DumpBuffs` to list every timed buff.
