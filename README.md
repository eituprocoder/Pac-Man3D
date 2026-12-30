# Pac-Man 3D

**Version 5.0.2 · Web PWA and Android · Eituprogamer**

[Play online](https://pac-man-3d-ghost-relay.alejandracohen-psico.chatgpt.site) · [Android releases](https://github.com/eituprocoder/Pac-Man3D/releases/tag/APK) · [All releases](https://github.com/eituprocoder/Pac-Man3D/releases)

Explore a 3D maze, collect dots, dodge ghosts and face bosses alone or with friends. Competitive rooms include free-for-all, team battles, pursuit games and football.

## What's new in 5.0.2

- Every boss starts with **100 HP**. The HUD displays the boss name, remaining HP, a health bar and attack warnings. The bar turns red at 25 HP.
- A Power Pellet lasts **8 seconds**. Each successful powered hit deals **10 damage** and pushes the attacker away from the boss. Move back in for another hit before the timer runs out. The boss has a short recovery window after each hit.
- Shields and surviving Guardians can block damage. Regeneration and Healing Crystals restore 10 HP per successful heal, up to two heals per encounter.
- The hit that brings the boss to zero starts the finishing cinematic after the rebound. In co-op, the player who landed that hit leads the sequence.
- Dots, Power Pellets, special pellets and Ghost Pellets sit higher above the floor.
- Older solo boss saves convert proportionally to the new health scale. A saved boss with 6/10 HP resumes with 60/100 HP.

## Getting started

### Web and PWA

Open the [game](https://pac-man-3d-ghost-relay.alejandracohen-psico.chatgpt.site) in a browser with WebGL support. Allow the first load to complete so the browser can cache the game assets. Use Install app or Add to Home Screen where available. Online features require a connection. If an older build appears, close other game tabs, reopen the game online and check the version in the menu.

### Android

Download the APK from the project's Releases page when available. Open the downloaded file and confirm the installation in Android's system installer. For an update, install over the existing app with the same signing certificate. Avoid uninstalling first if you want to keep local saves. The in-game release link opens GitHub for release notes and downloads.

## Game modes

| Mode | Goal |
| --- | --- |
| Classic | Clear the maze, survive boss stages and reach level 256. |
| Boss Rush | Fight 25 bosses in sequence. |
| Co-op and Co-op Boss Rush | Play with 2–4 players. Share lives to bring defeated teammates back. |
| Championship Edition | Maximize your score in five minutes. Clear a half and collect the fruit to refill it and restore its minions. |
| Time Trial | Race against your personal best and compare splits. |
| Endless Maze | Follow the gates through successive maze sections. |
| Pac-Battle | Compete in FFA, Duos, Trios or Quads. Collect points, use powered bites and stay inside the shrinking arena. |
| Hide and Seek | Hide during the opening countdown or hunt the runners as a seeker. |
| Ghost Tag | Avoid infection or catch runners as a ghost. |
| Football | Push the ball into the opposing goal. First to five goals or highest score when time expires wins. |

## Controls and strategy

Use the touch joystick to move and the on-screen buttons to jump or dash. Desktop players can review and change bindings in the controls menu. Jump availability depends on difficulty. Solo players can pause and change audio from the HUD.

- **Power Pellet** makes vulnerable ghosts edible and enables boss damage.
- **Laser, Speed Boost and Ghost Freeze** provide temporary advantages where available.
- **Ghost Pellets** can empower ghosts on Max difficulty. Watch for the frenzy warning.
- **Minion trains** can trigger a special aerial combo when a vulnerable leader has more than eight followers.
- **Miru** helps in standard solo and co-op by collecting and delivering items.

## Boss battles

Classic features a boss every ten levels and a final encounter at level 256. Boss Rush ends at encounter 25. Both routes lead to **Prism Overlord**, a faster battle with shorter ability intervals and its own soundtrack. Track the boss on the minimap and watch for warnings before moving in.

Bosses progressively unlock Regeneration, Energy Shield, Ghost Guardians, Overdrive, Rage Mode, Ghost Army, Invisibility and Healing Crystals. Guardians and Army summons use the Minion Ghost design.

## Multiplayer and friends

1. Update all players to the same version. Select the same mode and connection method, HiveMQ MQTT or PeerJS.
2. Create a public or private room. Share its code with friends or use public room search.
3. The host selects the co-op difficulty where available and starts the match.
4. In co-op, choose a defeated ally and press **Transfer Life**. You lose one life and the ally returns beside you with one life and brief protection. Sharing your last life requires confirmation.

The host resolves shared combat and pickups. Keep the host connected throughout the match. Friends uses HiveMQ and a Friend ID for requests. Both games need to be open for queued requests to arrive. Use a nickname and avoid sharing personal information in public rooms.

## Progress and extras

XP, difficulty-specific solo saves, daily missions, monthly leaderboards, customization, seasonal events and replays are available from the game menus. Some features depend on browser capabilities, network availability or the current event calendar. Web and Android storage are separate. Clearing app or browser data can remove local progress.

## Reporting a problem

Include the version, device, browser or Android version, mode, difficulty, level and steps to reproduce. For multiplayer, include the transport, player count and whether you were host or guest. Remove room codes and personal information from screenshots.

## Credits

Fan project by **Eituprogamer**. Built with Three.js, PeerJS and MQTT. PAC-MAN and associated characters belong to their respective rights holders. This project is unofficial and is not affiliated with or endorsed by Bandai Namco.
