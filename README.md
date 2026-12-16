# Noita Co-op · Two-player Campaign playtest

**[Download Playtest 3 for Windows x64](https://github.com/ashtonkstehenson-ui/Noita-Coop-Playtest/releases/download/v0.1.0-playtest.3/Noita-Coop-Playtest-3-Windows-x64.zip)** · [Release notes](https://github.com/ashtonkstehenson-ui/Noita-Coop-Playtest/releases/tag/v0.1.0-playtest.3) · **[AI installation guide](AI-INSTALL.md)**

This unofficial build runs the world separately from the players. Both players need their own Steam installation of Noita for Windows, build **17130612**, and this **76c** kit. **Both players must update.** Start a new vanilla Campaign to test the pickups. An older world can keep your progress, but pickups already removed from that world stay gone.

### Give this to your friend's AI

> Install Noita Co-op Playtest 3 (76c) for me as a guest. Follow https://github.com/ashtonkstehenson-ui/Noita-Coop-Playtest/blob/v0.1.0-playtest.3/AI-INSTALL.md and verify the download and installed build. Keep my Steam game, mods and saves intact. Leave me at Join so I can paste the invite myself.

## Install or update

1. Extract the Windows ZIP into a fresh writable folder. Keep **Noita Co-op.exe** and **Noita Multiplayer.noitafix** together. GitHub's source archives contain documentation only.
2. Close any running co-op games and menus. Open **Noita Co-op.exe** from the download. Verify the Steam Noita folder and choose a separate, empty co-op folder. Select **Install co-op**. The launcher builds the private game copy from your Steam files. You don't need Python, Ghidra or a decompilation.
3. For an existing installation, back up your worlds. Select the existing co-op folder and choose **Update co-op**. **Open co-op** keeps the old version. Use the installed **Noita Co-op.exe** for future sessions.

## Play together

- **Host** — Select **Host → Campaign → New world**, choose **Vanilla** and set your player name. For a friend in another home, set **Who can join → Internet via UPnP**, then **Host & play**. Wait for router confirmation and use **Copy internet link**. Share that private link only with your friend.
- **Guest** — Open **Join**, paste the entire link, pick a different name and select **Join world**. Keep the same name when reconnecting. Only the host needs an inbound connection.
- **Other connections** — **This computer** is local only. On the same network choose **LAN or direct IP** and use the host's LAN address. The default port is **TCP 43121**. If UPnP cannot reach the host through the router, use a shared private network or a reachable direct address. The installed README explains connection options.
- **End the session** — The host uses **Save & stop**. World saves live in `Instances\Worlds`, and player data lives in `Instances\Players`. Keep those folders before removing a separate co-op installation.

## What changed in Playtest 3

- When you edit the wand in your hand, the server reloads its spells. At a Holy Mountain, replace Spark Bolt with Magic Arrow, fire, then swap back. Check the shot, sound and wand direction on both screens, including while walking backward.
- Each player can collect the health refill and spell refresh once per altar. Try taking both while a teammate is dead. After the shared revive restores fallen teammates at half their own maximum HP, they can still collect their refills.
- Dead players follow the nearest living teammate. Use **A / D** or **Left / Right** to switch targets when more are alive. The camera returns to your character on revival.
- The host handles another UPnP router response that previously stopped setup. If setup fails, a LAN link only works for players with a route to that network.

## Test coverage and known limits

The installer upgrade and gameplay checks ran on one PC. The spell sweep confirmed server execution for all 422 vanilla spell actions and Kinship after edits. It did not verify every interaction or visual effect. Audio was muted, so please report missing or repeated sounds. Internet play, distant travel, larger parties, Arena and Workshop combinations still need testing. Terrain and effects can differ briefly.

If something differs, note the time, area, action, connection type and what each player saw. Keep private links, addresses, join codes and raw logs out of public reports.

## Files and credits

The launcher is unsigned. Check the SHA-256 values on the [release page](https://github.com/ashtonkstehenson-ui/Noita-Coop-Playtest/releases/tag/v0.1.0-playtest.3) before opening it. Keep Windows security protections on.

Noita and the Falling Everything engine are by Nolla Games. This independent playtest was developed with OpenAI Codex. GPT-6 assisted with this update. The peer transport uses aiortc and aiohttp. The installer uses iced-x86. [Third-party notices](THIRD-PARTY-NOTICES.txt)
