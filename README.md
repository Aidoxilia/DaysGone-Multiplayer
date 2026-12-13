# Days Gone Multiplayer

Play Days Gone with **2–4 players**. This free, unofficial co-op mod is in early alpha. You can explore together, share resources and ride as a passenger on a friend's motorcycle. Expect bugs, especially during story missions and when players travel far apart.

**[Download DaysGoneCoop 0.3 on Nexus Mods](https://www.nexusmods.com/daysgone/mods/1037?tab=files)** · [Mod page](https://www.nexusmods.com/daysgone/mods/1037) · [Known limitations](#what-to-expect-in-03)

| Requirement | Supported version |
| --- | --- |
| Operating system | Windows x64 |
| Game | Days Gone 1.13 on Steam (build 19221447) |
| Mod | **0.3** (build 341) for everyone in the session. Players on 0.1 cannot join. |

> [!IMPORTANT]
> Back up your saves and settings before playing. Use a separate campaign for co-op. The full mod is available under **Main files** on Nexus Mods. GitHub's **Download ZIP** only contains this repository's documentation.

## Install or update

The archive includes UE4SS and the required Microsoft runtime. If another mod uses `dwmapi.dll` or UE4SS, back up its files and settings before extracting. Use a clean installation if you're unsure how to merge the loader configurations.

1. Close the game. In your Steam library, right-click **Days Gone** and select **Manage → Browse local files**. Keep the folder containing `BendGame` open.
2. **Upgrading from 0.1 only** — Back up any custom files, then remove these two old folders. Keep `daysgonecoop.ini` and your saves.
   - `BendGame/Binaries/Win64/ue4ss/Mods/DaysGoneCoopLobby/Scripts`
   - `DaysGoneCoop-docs`
3. **Extract** the full 0.3 archive into the open game folder. Allow the files to merge with the existing `BendGame` folder. Check that `DaysGoneCoop-docs` sits alongside `BendGame`.
4. Launch the game through Steam and select **MULTIPLAYER**.

## Start a session

1. **Host** — Open **MULTIPLAYER**, choose a save and create a lobby.
2. **Guests** — Join through Steam or enter the host's address and port for a direct connection. On a LAN, use the host's local IP address. The default port is **UDP 43919**.
3. **Host** — Start the session once everyone has joined.

Direct connections work without Steam networking. LAN games have no automatic server list. If an Internet connection fails, check the host's firewall and router. UPnP can request a port mapping, but carrier-grade NAT may prevent incoming connections.

### Saves and returning to solo

The host owns the campaign. Co-op saves live under `Saved/MultiplayerSaves`. Rejoin the same host and campaign to resume your character and motorcycle progress. Some personal upgrades and mission progress may still differ between players.

Use `/save` to save the current campaign. **`/save <name>` creates a separate co-op campaign.** The game's usual save restrictions apply. Return to the title screen before loading a solo save.

### Useful commands

Press **Enter** to open chat. Type `/help` for the full list.

| Goal | Commands |
| --- | --- |
| Check players, latency and rules | `/players`, `/ping`, `/rules` |
| Coordinate on the map | `/mark`, `/marks`, `/unmark`, `/gps` |
| Recover or refresh your state | `/revive`, `/respawn`, `/stuck`, `/resync` |
| Leave the session | `/leave` |
| Manage the session as host | `/kick <player>`, `/ban <player>`, `/unban <name or identity>`, `/pvp on`, `/pvp off` |

## What to expect in 0.3

| Feature | What works and where it can break |
| --- | --- |
| Players and motorcycles | Movement, appearance, riding and passengers are shared. Remote players can slide or miss an animation. Motorcycle physics can differ between screens. |
| Enemies and hordes | Enemies can appear around each player. Far from the host, some may stay idle, stop moving or fail to appear. |
| Combat and recovery | Damage, stealth kills, explosions, revives and respawns have co-op support. Guests may miss attacks, reactions or dismemberment effects. |
| Missions and cutscenes | Stay together and let the host lead. Objectives, cutscenes and quick-time events can get out of sync or leave a player without control. The full campaign needs further testing. |
| World and resources | Players can share crafting resources and interact with doors, containers and generators. Some effects and weather changes may differ between players. |
| Audio | Voices and other sounds may be missing, duplicated or stuck in a loop. |

## Development preview

**December 2026 · Unreleased** — Automated tests running three copies of the game showed two guests keeping different credit balances, motorcycle parts and NERO upgrades. In a separate recovery check, each guest received a test XP reward only once, even after a duplicate delivery and a restart. Purchases through in-game merchant menus and rewards from real missions still need verification.

## Report a problem

Leave a comment on the [Nexus Mods page](https://www.nexusmods.com/daysgone/mods/1037?tab=posts). Include the mod version, player count, connection type, mission or checkpoint, and the steps to reproduce it. Describe what the host saw and what each guest saw. Omit IP addresses and account IDs.

## Uninstall

Close the game. Remove only files listed in `DaysGoneCoop-docs/manifest.json` and restore any shared loader files you backed up. Keep personal saves, co-op campaigns and other mods.

## Videos

- [First multiplayer test](https://www.youtube.com/watch?v=WiVKn-ZAMDI)
- [Chat, NPCs and networking update](https://www.youtube.com/watch?v=g3zG5G9H4ZQ)

## Credits and permissions

Thanks to the **Days Gone modding community**, **UE4SS / UE4SS-RE, Narknon and contributors**, **ENet / Lee Salzman and contributors**, and **Microsoft**. Full credits and component licenses are included in the package.

Free for personal, non-commercial use. Don't re-upload, repack, sell or convert the original mod to another game, or earn donations/Donation Points from redistributing it or its derivatives. Ask me before modifying or reusing original mod code/assets; gameplay settings changes are fine. Third-party licenses and rights provided by law remain unchanged.

Unofficial fan project, not affiliated with Sony Interactive Entertainment or Bend Studio. Days Gone belongs to its respective rights holders. A legitimate game copy is required.

**This repository is only for releases and their documentation.**
