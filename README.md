# Pac-Man 3D

**A 3D arcade fan project by Eituprogamer · Android 4.9.8**

Explore full 3D mazes, chase fruit, escape ghosts, challenge giant bosses and compete with friends. Arcader, Eituprogamer's blue fox mascot, accompanies the Android update experience.

[Play online](https://pac-man-3d-ghost-relay.alejandracohen-psico.chatgpt.site) · [GitHub Releases — APK](https://github.com/eituprocoder/Pac-Man3D/releases/tag/APK)

## Download and install

1. Open the [APK release](https://github.com/eituprocoder/Pac-Man3D/releases/tag/APK).
2. Download the latest versioned Android APK.
3. Open it and follow the standard Android installer. Android may ask you to allow installations from the app that opened the APK.
4. Open the game. A connection is required for online rooms, release checks and updates.

Android 8.0 (API 26) or later is required. A compatible Android System WebView and 3D graphics support are recommended. Install updates over the existing compatible 4.9.x installation to retain local data. Older builds using a different package name or signing certificate cannot be updated in place.

The web edition is available as a progressive web app (PWA) and can be installed from a compatible browser. The Android updater is provided in the APK edition. Web and Android release numbers may differ.

## Game modes

| Mode | Description |
| --- | --- |
| Classic | Progress through mazes, collect pellets and power-ups, and face boss stages. |
| Championship Edition | Five-minute score attack. Clear a maze half, collect the fruit, regenerate it and increase the multiplier. Defeated minion ghosts return with the regenerated half. |
| Time Trial | Race against the clock and improve your times. |
| Endless Maze | Explore procedurally generated maze sections and keep moving toward the next gate. |
| Boss Rush | Take on 25 consecutive boss stages. |
| Co-op | Explore and fight together with 2–4 players. |
| Co-op Boss Rush | Face the boss rush with 2–4 players. |
| Pac-Battle | Online competitive matches in FFA, Duos, Trios and Quads. |
| Hide and Seek | Hide from seekers or hunt the other players. |
| Ghost Tag | Chase, escape and switch roles. |
| Football | Team-based arcade football in the maze arena. |

## Features

- 3D graphics, camera controls, minimap, touch joystick, desktop controls and dash.
- Power pellets, fruit, speed, freeze and laser abilities.
- Ghost trains, minion attack sequences, ghost behavior and boss attack patterns with visible warnings.
- Fruit bonuses during boss phases and a continuous Championship Edition soundtrack.
- XP progression, arcade difficulty settings and selected leaderboards and replays.
- Miru, a companion in supported maze modes.
- Mobile HUD with safe-area support, cooldown indicators, audio toggle and single-player pause.
- Online rooms with private room codes or public room discovery. Select **HiveMQ (MQTT)** or **PeerJS** before creating or joining. Every participant must choose the same mode and transport. PeerJS sessions still use HiveMQ for public room discovery. Network performance depends on the internet connection and service availability.
- Arcader's animated Android download screen, release menu and user-approved APK installation.

## Android updates (4.9.7 and later)

Open **Updates & Releases** on the main menu.

- **Check for updates** reads the GitHub APK release metadata. Newer versioned APKs are offered when available.
- **View GitHub Releases** opens the official project release in the browser, where you can read notes and download manually.
- **Download APK** asks for confirmation, then hands the download to Android Download Manager. Arcader animates only while an actual download is queued, active or paused by the network. Progress comes from Android's downloaded and total bytes.
- Reopening the game restores an active download screen. You can return to the game or discard the download.
- **Open Android installer** is available after a successful download. The installer requires your explicit approval. If Android requires permission to install from this app, enable it only if you trust the APK, return, and tap the installer button again.

Arcader is a visual companion. The app checks version metadata and Android handles the download and installation. No background silent installation is performed. Android enforces APK signing and package compatibility. Always use the project release linked above.

### For maintainers

- Publish APK files to the existing `APK` release tag, using names such as `Pac-Man-3D-4.9.7.apk` so the automatic version comparison can work.
- Keep the package `com.eituprocoder.pacman3d.c490` and the existing 4.9.x signing certificate for compatible updates. Increase both the Android version code and the semantic version on subsequent builds. Android 4.9.7 uses version code 40.
- Never publish private signing keys, passwords or developer credentials. Keep release assets and notes up to date.
- The updater uses a restricted GitHub release asset URL, Download Manager and Android's package installer. The app requests the standard install-packages capability for this user-controlled flow.
- Test downloads, interruption, resume, cancellation, and the installer on real Android devices before promoting a release. Verify the APK signature and keep a known-good build available.

## Troubleshooting

- **Online room does not connect:** check that everyone is using the same game version, mode, connection type and room code. Try the other transport if available.
- **Download is paused:** check network connectivity and storage. Android may queue a download before transferring data.
- **Installer asks for permission:** review the prompt and return to the game after enabling the allowed source if you choose to trust it.
- **App won't update:** ensure the APK package and signing certificate match the installed version. Avoid uninstalling unless you have backed up your progress.
- **Low FPS:** use a compatible WebView/browser and close other demanding apps.
- **No sound:** enable in-game sound and check device media volume.

## Credits

- Project and game direction: **Eituprogamer / eituprocoder**.
- Arcader: Eituprogamer's original blue fox mascot and Pets sprite design.
- 3D rendering: Three.js.
- Multiplayer: PeerJS and HiveMQ MQTT.

Pac-Man 3D is an independent fan project. The original PAC-MAN franchise and related trademarks belong to their respective owners. This project is not an official Bandai Namco product and does not claim affiliation or endorsement.

Report issues and suggestions through the project's GitHub repository.
