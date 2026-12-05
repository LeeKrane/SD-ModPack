# surroundead-mods

SurrounDead (Steam 1645820) modpack, game 0.8.0 only. Mods are not stored here: install each from its link.

## Setup

Game folder: `~/.local/share/Steam/steamapps/common/SurrounDead` (Linux), `C:\Program Files (x86)\Steam\steamapps\common\SurrounDead` (Windows). Mods go into `SurrounDead/Binaries/Win64` (holds `dwmapi.dll` and `ue4ss/`).

- **Linux (Proton):** force a Proton version in Steam, Properties, Compatibility before the first install. Set the launch option `WINEDLLOVERRIDES="dwmapi=n,b" %command%` (with another UE4SS-based loader: `"dwmapi,dsound=n,b"`); without it mods have no effect. Check `ue4ss/UE4SS.log` for fresh timestamps.
- **Windows:** extract the mod archive into `Binaries\Win64`, replacing files. No launch option.
- Install SDCoop first: its archive provides the only UE4SS (4.0.0). Never run a second UE4SS: any mod shipping its own overwrites `dwmapi.dll` and `mods.txt`.
- Same game and mod versions for all players. Back up saves first. Mods for 0.7.1g crash 0.8.0.
- Paks go into `SurrounDead/Content/Paks/mods/` (create it; Linux paths are case-sensitive). Lua mods go into `Binaries/Win64/ue4ss/Mods/`.
- Uninstall by deleting the installed files. To remove UE4SS, delete `dwmapi.dll` and `ue4ss/`.
- Antivirus may delete helper executables: whitelist the game folder.
- Unverified: SDCoop's Steam helper under Proton (use IP joining otherwise).

## Mods

| Mod | Link | Install | Notes |
|---|---|---|---|
| SDCoop | https://github.com/Chepchek/SurrounDead-Coop/releases | extract the archive into the game folder; uninstall: delete `dwmapi.dll` and `ue4ss/` | co-op, alpha; config `ue4ss/Mods/SDCoop/config.ini`; extra vehicle seats: copy [`SDCoop/sdc_vehseats.lua`](SDCoop/sdc_vehseats.lua) into `ue4ss/Mods/SDCoop/scripts/` (newer than the release, replace it; `vehicle_seats` config, `sdcoop_seat` console command) |
| MiniMap | https://www.nexusmods.com/surroundead/mods/161 | `Minimap/` | needs a GPS; settings `config.lua` |
| Scavenger's QoL | https://www.nexusmods.com/surroundead/mods/182 | `ScavengersQoL/` | regular zip, not zDEV; settings `Scripts/config.lua` |
| SD Crafting | https://www.nexusmods.com/surroundead/mods/165 | `SD_Crafting/` + pak `SD_Crafting_P.pak` | conflicts with mods editing `DT_CraftingTableTypes` or loot tables |
| SD Stacks | https://www.nexusmods.com/surroundead/mods/163 | `SD_Stacks/` (adjustable version, no pak) | conflicts with any mod editing item data assets |
| SD Storage | https://www.nexusmods.com/surroundead/mods/164 | `SD_Storage/` | after loading a save, wait about 15 s |
| KranesBiggerBackpacks | https://www.nexusmods.com/surroundead/mods/193 | `KranesBiggerBackpacks/` | own mod ([source](https://github.com/LeeKrane/SD-KranesBiggerBackpacks)); doubles all 13 backpacks; empty bags before removing |
| CL50 NVG Enhancer | https://www.nexusmods.com/surroundead/mods/128 | pak `CL50_NVG_ENHANCER_P.pak` | untested |
| Nailed Bat - Restored | https://www.nexusmods.com/surroundead/mods/185 | `TH_RestoredNailedBat_Probe/` + pak `TH_RestoredNailedBat_P.pak` | recipe missing: reopen the bench or press F8; untested with SD Crafting |

Co-op: only SDCoop and KranesBiggerBackpacks (short test) were tried together. Dropped: SurrounSync (conflicts with SDCoop), 0.7.1g-only mods, Richer Traders, Black Ops Large Coyote Backpack, Use SMGs as Sidearm.
