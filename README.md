# Pac-Man 3D

**Version 5.0.3 · Web PWA and Android · Eituprogamer**

[Play online](https://pac-man-3d-ghost-relay.alejandracohen-psico.chatgpt.site) · [Android releases](https://github.com/eituprocoder/Pac-Man3D/releases/tag/APK) · [All releases](https://github.com/eituprocoder/Pac-Man3D/releases)

Explore a 3D maze, collect dots, dodge ghosts and face bosses alone or with friends. Competitive rooms include free-for-all, team battles, pursuit games and football.

## What's new in 5.0.3

- **Progressive boss health.** The first boss has 100 HP. Each subsequent fight adds 10 maximum HP. Prism Overlord reaches 350 HP at Classic level 256 and 340 HP at Boss Rush stage 25. The health bar tracks the current maximum and turns red at 25% remaining.
- **Finishing pellet.** At 1 HP, the boss stops moving and attacking. Spiral eyes and orbiting stars signal the stun. The previous power effect ends and all four corner Power Pellets reappear. Collect one to trigger the finishing cinematic. In co-op the first player to collect one leads the sequence. Miru does not participate in this race.
- **Pac-Battle.** FFA, Duos, Trios and Quads now have four Power Pellets around the center. Unpowered opponents push each other apart without taking damage. In team modes a single pickup powers every living teammate for eight seconds.
- **Startup and help.** A loading screen covers menu initialization. Open the Field Guide for detailed controls, rules, boss skills, online play, progression and installation help.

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

A powered bite deals 10 damage. The attacker rebounds and the boss briefly resists further hits. A Power Pellet lasts eight seconds, so turn back for another bite. Energy Shield and surviving Guardians block hits. Destroy Healing Crystals quickly. Regeneration and crystal pulses can restore 10 HP per heal, with at most two heals in a fight.

## Pac-Battle rules

| Mode | Team size | Players |
| --- | --- | --- |
| Free for All | 1 | 2–16 |
| Duos | 2 | 4–16 |
| Trios | 3 | 6–15 |
| Quads | 4 | 8–16 |

The four yellow pellets at the corners of the central area respawn after 15 seconds. In FFA, only the collector gains power. In team modes, teammates share the timer. Teammates pass through each other. Powered opponents can bite unpowered players once spawn protection expires. Two powered opponents cannot bite each other.

A regular dot scores 10 points, a Power Pellet 50 and a successful bite 100. Stay inside the shrinking zone in the final minute of the five-minute match. The last surviving team wins. At timeout, the highest scoring surviving team wins. Vote on the next round from the results screen.

## Multiplayer and friends

1. Update all players to the same version. Select the same mode and connection method, HiveMQ MQTT or PeerJS.
2. Create a public or private room. Share its code with friends or use public room search.
3. The host selects the co-op difficulty where available and starts the match.
4. In co-op, choose a defeated ally and press **Transfer Life**. You lose one life and the ally returns beside you with one life and brief protection. Sharing your last life requires confirmation.

The host resolves shared combat and pickups. Keep the host connected throughout the match. Friends uses HiveMQ and a Friend ID for requests. Both games need to be open for queued requests to arrive. Use a nickname and avoid sharing personal information in public rooms.

## Progress and extras

XP, difficulty-specific solo saves, daily missions, monthly leaderboards, customization, seasonal events and replays are available from the game menus. Some features depend on browser capabilities, network availability or the current event calendar. Web and Android storage are separate. Clearing app or browser data can remove local progress.

## Release files

The web version runs at the link above. For Android, use the signed APK named `Pac-Man-3D-5.0.3.apk` when publishing this release. The APK and web game use the same combat and Pac-Battle rules. The Android build includes its own release interface. The private testing build is excluded from public distributions.

## Reporting a problem

Include the version, device, browser or Android version, mode, difficulty, level and steps to reproduce. For multiplayer, include the transport, player count and whether you were host or guest. Remove room codes and personal information from screenshots.

## Credits

Fan project by **Eituprogamer**. Built with Three.js, PeerJS and MQTT. PAC-MAN and associated characters belong to their respective rights holders. This project is unofficial and is not affiliated with or endorsed by Bandai Namco.
