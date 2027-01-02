# Pac-Man 3D

**Version 5.4.0 · Web/PWA and Android · Eituprogamer**

[Play online](https://pac-man-3d-ghost-relay.alejandracohen-psico.chatgpt.site) · [Android releases](https://github.com/eituprocoder/Pac-Man3D/releases/tag/APK) · [All releases](https://github.com/eituprocoder/Pac-Man3D/releases)

Explore a 3D maze, collect dots, dodge ghosts and face bosses alone or with friends. Competitive rooms include free-for-all, team battles, pursuit games and football.

## Version 5.4.0 — Bot Intelligence and Boss Rush

Choose a game mode and create a room. The host can change **Bot fill** in the lobby and then select **Bot intelligence**. The preview counts human players first. For example, Fill maximum with four humans in Trios adds 11 bots, for five teams of three. To keep a seat open for a friend, have them join before starting.

| Intelligence | Decisions |
| --- | --- |
| LOW | Follows nearby dots, navigates walls, reacts to immediate danger. |
| MEDIUM | Pursues vulnerable targets, searches for power and escapes threats. |
| HIGH | Predicts movement, weighs alternate routes, spreads out among teammates and can donate a spare life. |
| ULTRA | Combines the same legal movement and target choices with a local TensorFlow.js DQN. Uses HIGH while loading or if the Worker is unavailable. |

The host simulates the bots and sends their state to guests. All tiers share the same stats and player collision checks. Dash lasts 240 ms with a 10-second cooldown. A jump or a combined jump and dash requires a legal jump. A frozen seeker, defeated player or actor being bounced by a boss cannot start a bot action.

**Practice matches** with bots do not award monthly league trophies or online leaderboard scores. Local XP and mission rewards remain available. Filling a room that is already full of humans adds zero bots.

### Shared boss combat

| Adventure and Adventure Co-op | Boss profile | Regular attack warning | Skill warning |
| --- | --- | ---: | ---: |
| Auto, Easy | EASY | 1.35 s | 1.755 s |
| Classic, Medium | NORMAL | 1.00 s | 1.300 s |
| Hard, Extreme, Pro | HARD | 0.80 s | 1.040 s |
| Max, Impossible | NIGHTMARE | 0.60 s | 0.780 s |

Adventure follows the selected difficulty automatically. The host chooses it in Co-op. **Boss Rush** and **Co-op Boss Rush** have their own four-way selector, defaulting to NORMAL. The host chooses the room value. HARD and NIGHTMARE disable jumping in Rush. Adventure keeps its existing movement rules. Boss Rush saves and leaderboard categories are separated by combat profile. NORMAL can import the previous Rush save associated with your selected solo difficulty.

The shared system adjusts pursuit speed, attack cadence, warning windows, skill cooldowns and summoned army movement. Progressive HP, Power Pellets, hit recoil, the 1 HP stun, the finishing pickup and the original cinematics remain in place. The last boss retains its faster base timing.

### ULTRA offline model

TensorFlow.js 4.22.0 runs in a dedicated Worker on the host. The packaged starting model was trained on synthetic tactical episodes, with four target choices and four movement combinations. It is not a model trained on recordings of human players. Bots learn from local outcomes such as survival, progress, points, boss damage and support. The host stores model weights, a recovery checkpoint and up to 64 recent experiences locally. Clearing application data removes local learning. The model and experience history are excluded from multiplayer messages. Gameplay does not require a remote AI service.

### Build and release

Use the source archive with Python 3.10+ and Node.js 20+ (tested on Node.js 24). Run `sh verify540.sh` from its root. It generates the web and Android game files and executes the tests. To retrain offline, run `node ai/train.cjs 3200` first. Back up `ai/model.json` before retraining. Bump the model protocol and storage key when changing feature or action semantics.

Deploy the contents of `dist/` together over HTTPS, including the service worker, audio, license and `ultra540.js`. Increment the cache version for subsequent releases. Host and guests should run the same version. For Android, use the signed 5.4.0 APK or follow the included Android packaging instructions. Keep the signing key private. Release uploads to GitHub are separate from publishing the PWA.

## Version 5.3.0 — Impossible and monthly leagues

- **Impossible** is available for solo and host-selected Co-op. It keeps the timer and jump restrictions. Regular stages contain only dots, with no special pellets. All ghosts enter Frenzy for the last 20 dots. Boss fights keep their four yellow Power Pellets, including the finishing pickup at 1 HP.
- From Medium upwards, Fire Trail, Tornado and Pac-Bomb become dots. Max retains its Freeze and Ghost Pellet rules. Pac-Battle keeps its own settings.
- The compass shows the camera heading in degrees with a red north pointer during play.
- In Championship Edition and CE Co-op, each pickup advances through Cherry, Strawberry, Peach, Apple, Grapes, Galaxian, Bell and Key. Further pickups remain Keys. A new run starts at Cherry.
- The globe selector saves the language locally for the main menus, core HUD labels and league. Options include English, Spanish, Hebrew, Portuguese, French, Italian, German, Japanese, Simplified Chinese, Korean, Russian, Arabic and Turkish. The full manual and some secondary messages remain in English.

### Monthly league

Finish Pac-Battle FFA, Duos, Trios, Quads, Ghost Tag, Hide and Seek or Football online. A win adds 30 trophies and a loss adds 5, only in matches without bots. Cooperative and solo modes award no league trophies. Division thresholds in order are 0, 50, 120, 200, 300, 425, 575, 750, 950, 1200, 1500, 1850, 2250, 2750, 3350 and 4100.

A new season begins at 00:00 UTC on the first day of each month. The local profile stores progress on this device. A public HiveMQ WSS topic receives only the monthly random alias and total, even when playing over PeerJS. Standings depend on broker availability and retained results. Scores are client-reported and are not independently verified. Clearing storage removes local progress.

## Version 5.2.0 — CE Co-op and special pellets

Gameplay requires WebGL. On devices without a working 3D context, the game displays a startup error with a retry option. The HUD and minimap remain available.

Choose **CE Co-op** in the online mode selector. Two to four players share five minutes, a score and a multiplier. Each player starts with three lives. Transfer a life to revive a teammate. Clear a half and collect the fruit to refill it. A hit resets the shared multiplier. The last 30 seconds are a sprint. Update everyone in the room before playing.

Bonus lives arrive every **1,000,000 points** in modes that allow them. Championship and PvP do not grant score-based lives.

Adventure, Co-op and all four Pac-Battle variants offer three individual powers outside boss stages. A colored aura and countdown identify each active effect.

| Pellet | Duration | Effect |
| --- | --- | --- |
| Fire Trail | 8 s | Leave flames that linger for 1.8 seconds. |
| Tornado | 9 s | A vortex follows enemies and hits them on contact. |
| Pac-Bomb | 6 s maximum | Explode once on enemy contact or when the timer expires. |

Laser and Speed keep their previous mode and difficulty rules and are now available in FFA, Duos, Trios and Quads. The laser has a wider glowing beam. Freeze availability is unchanged. In Pac-Battle, teammates share the yellow Power Pellet. Other powers belong to the collector and cannot damage allies.

## Version 5.1.6 — Plus ghost visual coverage

When the Plus gameplay skin is selected, normal ghosts, minions and trains, Ghost Tag costumes, guardians and Ghost Army summons, the fully 3D entrance, intermissions, boss cinematic minion swarms and supported 3D replay actors use the Plus design. Bosses themselves, including the final boss and its prism components, retain their original geometry and effects. Ghosts retain their angry, frightened blue, sleeping and eyes-only states where applicable. All changes are local visual customizations; no hitboxes, AI, boss health or network rules are altered. Swarms use low-poly instanced rendering. The 2D compatibility renderer and existing recorded video files keep their original visuals.

Automated checks used the actual Three.js ghost meshes and a 144-minion swarm, including skin toggling, power colors, cleanup, Tag and guardian routing, and unchanged boss geometry. Physical-device rendering and FPS are not yet verified.

## Version 5.1.5 — Team bot synchronization

Host bot fill uses explicit team assignments for Duos, Trios and Quads. Team IDs travel with the authoritative roster and survive disconnects; guests validate a new round using its new mode before applying the roster. Team labels appear above actors and in the battle HUD. Teammates share Power Pellets and cannot bite or push each other. Minimum fill creates two complete teams; full fill creates eight Duos, five Trios or four Quads teams. Bots navigate the real maze on the host and move toward safety during the final zone. Bot-filled matches remain excluded from competitive leaderboards.

Automated tests used the real team assignment, collision, combat, maze and movement functions for all six fill combinations in both builds. Live multi-device connections via HiveMQ and PeerJS still require a device test.

## Android 5.1.4 — Local video exports

Enable **Record gameplay video** before a supported timed or competitive match. In PAC-SOCIAL → Recorded gameplay, choose a recording, then **Save video clip** or **Save all clips**. Android 10+ exports via MediaStore to Downloads/Pac-Man 3D; each video segment is a separate WebM or MP4 file. Completed segments are also checkpointed in local app storage while recording. LIVE is not recorded. The Android bridge and JavaScript routing were checked statically and in a mock test; saving on a physical Android device still needs verification. The native export feature is Android-only.

## What's new in 5.1.3

- **Complete Plus skin coverage.** Pac-Man's selected gameplay model is also used for lives, reactions, intermissions, boss finishing sequences, 3D replays and the 3D intro. Other players' models follow the local viewer's skin preference. Plus ghosts show angry eyes and expressions when alerted (the ! indicator), and scared expressions while vulnerable.
- **Reliable match start.** READY and GO use a host-controlled countdown, independent of sound playback, with a bounded visual overlay and synchronized start state for guests.
- **Audio and power effects.** Android starts audio automatically after loading; browsers retain their interaction requirement. The Power Pellet siren plays whenever a living player has power in Pac-Battle FFA, Duos, Trios or Quads, and in Championship Edition when power is active. The multicolor aura appears during powered boss encounters.
- **Host bot fill.** Choose Off, Fill minimum, Fill room or Fill maximum after creating a multiplayer room. Bots are labeled, assigned to teams by the host, follow normal room limits and use regular gameplay rules. Matches with bots do not qualify for online leaderboards.
- **HiveMQ LIVE.** Discovery, viewers, gameplay image packets and next-match invitations now use HiveMQ MQTT over secure WebSockets rather than the previous direct PeerJS frame connection.
- **Retained 5.1.2 improvements.** Animated real-time 3D intro without a static poster; vulnerable ghosts stay blue throughout the Power Pellet effect. Classic and Plus designs remain selectable locally.

## Boss and Pac-Battle improvements from 5.0.3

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
| CE Co-op | Play a five-minute Championship round with 2–4 players and a shared score. |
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
2. Create a public or private HiveMQ room. PeerJS rooms are private-only. Share the room code with friends or search public HiveMQ rooms.
3. The host selects the co-op difficulty where available, optionally enables bot fill, then starts the match. READY/GO is synchronized from the host; guests wait for the authoritative playing state.
4. In co-op, choose a defeated ally and press **Transfer Life**. You lose one life and the ally returns beside you with one life and brief protection. Sharing your last life requires confirmation.

The host resolves shared combat and pickups. Keep the host connected throughout the match. Friends uses HiveMQ and a Friend ID for requests. Both games need to be open for queued requests to arrive. Use a nickname and avoid sharing personal information in public rooms.

## Host bot fill

| Option | Behavior |
| --- | --- |
| Off | Human players only (default). |
| Fill minimum | Adds bots to reach the mode's minimum and complete Pac-Battle teams where possible. |
| Fill room | Original shortcut to fill every available seat. |
| Fill maximum | Adds the exact number of bots needed after counting all human players. |

Bots are created at match start and simulated only by the host. They navigate the maze, seek pellets, pursue opponents when powered, retreat or chase in pursuit modes and approach the ball in Football. Cooperative bots target pellets and bosses. Their movement uses the same collision rules as regular players. In Duos, Trios and Quads, bot and human teams receive their normal team IDs. Co-op has a four-player limit; Trios has a 15-player limit; other supported competitive modes have a 16-player limit. Bot matches are excluded from online leaderboards. Bot fill is an official feature, not the private testing toolkit.

## LIVE gameplay

Open LIVE from the main menu to watch or share the next match. Discovery, session heartbeats, gameplay frames and viewer requests use HiveMQ MQTT over WSS, regardless of the transport chosen for the actual game. The broadcaster can accept or decline requests to join a later private HiveMQ room. When Web Crypto is available, invitation contents are encrypted for the requesting viewer.

- Up to four registered spectators per stream.
- Low-bandwidth 320 × 180 gameplay images, with an adaptive frame interval and backpressure handling. This is a lightweight gameplay preview, not a full-motion video encoder.
- No microphone, camera, operating-system screen capture, chat or voice audio in LIVE gameplay frames.
- No retained MQTT frame messages or automatic permanent LIVE recording by the game.
- Sessions close on game end, explicit stop, disconnect or backgrounding.

LIVE is public by design. A public MQTT broker carries the gameplay images; WSS protects the connection in transit, not access to the public stream. Viewers can still capture images themselves. Never show personal information in a public game. Actual playback quality depends on device and network conditions.

## Customization, seasons and graphics

The Classic 3D and Pac-Man 3D Plus gameplay skins use the player's local setting without changing collision, power or speed. The startup sequence renders a 3D neon maze and animated characters in real time, with a lightweight fallback for devices without WebGL. Seasonal events offer time-limited activities, cosmetic rewards and missions. The game uses adaptive rendering resolution and mobile-friendly controls.

## Progress and extras

XP, difficulty-specific solo saves, daily missions, monthly leaderboards, customization, seasonal events and replays are available from the game menus. Some features depend on browser capabilities, network availability or the current event calendar. Web and Android storage are separate. Clearing app or browser data can remove local progress.

## Release files

The web version runs at the link above. For Android, use the signed APK named `Pac-Man-3D-5.4.0.apk` when publishing this release. The APK and web game use the same combat and Pac-Battle rules. The Android build includes its own release interface. The private testing build is excluded from public distributions.

## Verification and compatibility

The 5.4.0 web and Android game modules passed the automated logic tests. Tests covered the nine Adventure mappings, all 25 Rush encounters at four settings, fill limits, navigation, movement gates, team assignment, simulated room snapshots and TensorFlow.js Worker learning, recovery and action masks. The Android package was checked for ZIP integrity, alignment and signer continuity.

Physical Android performance, rendered gameplay, real multi-device HiveMQ and PeerJS sessions and long-term learning quality still need device testing. Check the technical report for the scope of each test.

## Reporting a problem

Include the version, device, browser or Android version, mode, difficulty, level and steps to reproduce. For multiplayer, include the transport, player count and whether you were host or guest. Remove room codes and personal information from screenshots.

## Credits

Fan project by **Eituprogamer**. Built with Three.js, TensorFlow.js, PeerJS and MQTT. PAC-MAN and associated characters belong to their respective rights holders. This project is unofficial and is not affiliated with or endorsed by Bandai Namco.
