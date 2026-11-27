# Discord Rich Presence for Dragon's Dogma 2

Shows what your Arisen is doing in your Discord status, live from the game:

```
Playing Dragon's Dogma 2
Aldric · Warfarer · Lv. 108
Checkpoint Rest Town                         <- what you're doing (rotates)
14:50 elapsed
[cover art, hover: "Battahl · Rook (Mage) · Brant (Fighter) · Ayla (Thief)"]
[small activity icon, hover: "Checkpoint Rest Town · 22:30 · Downpour"]
```

What you're doing, most telling first: fallen, `Climbing: Ox`, combat, knocked down, an affliction
(`Burning`, `Poisoned`, `Petrified`...), carrying / grappling / gliding, and otherwise a rotation of the quest set
as destination, the place and the in-game day (`Day 103`), with a flavour line when none of them is known.
In combat the line rotates between `Fighting: Griffin`, your HP (`♥ 82%`) and your condition (knocked down or
an affliction), starting with the enemy. Hovering the cover shows the current region, followed by your pawns and their vocations. The small
icon shows the time of day (sun or moon), or that you are climbing a monster or have fallen.

Starts and stops with the game. No external program, no Python. Requires REFramework.

## Requirements

- [REFramework](https://www.nexusmods.com/dragonsdogma2/mods/8) (tested with 1.5.9.1)
- The Discord **desktop** app running on the same PC, with activity sharing turned on
  (User Settings → Activity Privacy)


## Cover art

In REFramework, open **Script Generated UI → Discord Presence → Cover art**.

- **Regional** (default) displays the emblem for Vermund, Battahl, Agamen Volcanic Island or Norgan.
  It uses **Default cover** in the main menu and outside recognized regions.
- **Static** always uses **Default cover**.

Choose **Dark arisen**, **Default**, **Burn the sky** or **DD2 Key Art** under **Default cover**
in the same menu. **Default** is selected for new installations.
The selection is saved as `large_image` in `reframework/data/DiscordPresence/config.json`.
An existing custom image is shown as **Custom** until a preset is selected.

The region appears in the cover tooltip in either mode when it can be identified.

### Using your own Discord application

Upload the PNGs from `assets/regions-v2` under **Rich Presence → Art Assets**. Use the filename
without `.png` as the asset key: `region_vermund`, `region_battahl`, `region_agamen_volcanic_island`
and `region_norgan`. To use different keys, edit `region_images` in `config.json`.

| Cover preset | Asset key |
| --- | --- |
| Dark arisen | `dd2_dark_arisen` |
| Default | `dd2_cover` |
| Burn the sky | `dd2_burn_the_sky` |
| DD2 Key Art | `dd2_key_art` |

## Building from source

The DLL is plain C (Windows API and the C runtime only, one export) and is built with
[Zig 0.13](https://ziglang.org/download/), a self-contained C compiler:

```
./build.ps1 -Zig C:\path\to\zig.exe -Release
```

Sources: `plugin/DiscordPresence.c` (plugin), `plugin/DiscordPresence.rc` (file version info),
`DiscordPresence.lua` (game side), `modinfo.ini`, `build.ps1`.

## License

[MIT](LICENSE) © 2026 JustS73. Static cover art is hosted by Discord.
