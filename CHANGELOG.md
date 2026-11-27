# Changelog

## Unreleased

- The out-of-combat rotation no longer includes the main pawn (`Pawn: {pawn_name}`); the cover tooltip already lists every pawn.
- Combat rotates `Fighting: {enemy}`, `♥ {hp_percent}%` and `{condition}` again, as described in the README.
- Party size (`(4 of 4)`) is off by default (`show_party`).
- The config upgrades automatically (version 12); lines you edited are kept, `show_party` is turned off once.

## 2.3.1

- Added DD2 Key Art as a separate cover preset. Default keeps the original `dd2_cover` asset.

## 2.3.0

- Choose Dark arisen, Default or Burn the sky in the REFramework menu. The selected cover is used in Static mode and where no regional emblem applies.

## 2.2.0

- Regional cover art is enabled by default for Vermund, Battahl, Agamen Volcanic Island and Norgan. Select Static under Cover art in the REFramework menu to use the configured cover everywhere.
- The cover tooltip shows the current region before the party roster.
- Region image keys can be changed in `config.json` under `region_images`.
- Added four region emblems under `assets/regions-v2` for users with their own Discord application.

## 2.1.0

- The out-of-combat rotation now includes the main pawn again.
- Combat alternates between the enemy and the current condition; health percentage is omitted.
- Party size (`(4 of 4)`) is enabled by default, including for existing version 9 configs.

## 2.0.0

- The second line shows where you are and what you're doing: `{place} · {activity}`.
- New activities: climbing a monster (with its name), knocked down, fallen, afflictions, carrying, grappling, gliding.
- Small icon on the cover art: day / night, climbing, fallen.
- Place, in-game time and weather in the icon tooltip.
- The place is dropped when you leave its area (and after `place_timeout_min` outside towns).
- Lines are shortened to fit Discord's profile card (`max_line_length`) instead of being cut off.
- New placeholders: `{place}`, `{activity}`, `{climb_target}`, `{status}`, `{weather}`.
- The config upgrades automatically from 1.x and keeps your edited lines.

## 1.0.1

- Plugin DLL rewritten in plain C: 27 KB instead of 230 KB, one export, file version info, and it starts
  only when REFramework initializes it. This avoids the Windows Defender false positive some users saw.

## 1.0.0

- Initial release.
