# Noita Co-op · Two-player Campaign playtest

**[Download Playtest 2 for Windows x64](https://github.com/ashtonkstehenson-ui/Noita-Coop-Playtest/releases/download/v0.1.0-playtest.2/Noita-Coop-Playtest-2-Windows-x64.zip)** · [Release notes](https://github.com/ashtonkstehenson-ui/Noita-Coop-Playtest/releases/tag/v0.1.0-playtest.2) · **[AI installation guide](AI-INSTALL.md)**

This unofficial build runs the world separately from the players. Both players need their own Steam installation of Noita for Windows, build **17130612**, and this **75e** kit. Start with a new vanilla Campaign.

### Give this to your friend's AI

> Install Noita Co-op Playtest 2 (75e) for me as a guest. Follow https://github.com/ashtonkstehenson-ui/Noita-Coop-Playtest/blob/v0.1.0-playtest.2/AI-INSTALL.md and verify the download and installed build. Keep my Steam game, mods and saves intact. Leave me at Join so I can paste the invite myself.

## Install or update

1. Extract the Windows ZIP into a fresh writable folder. Keep **Noita Co-op.exe** and **Noita Multiplayer.noitafix** together. GitHub's source archives contain documentation only.
2. Close any running co-op games and menus. Open **Noita Co-op.exe** from the download. Verify the Steam Noita folder and choose a separate, empty co-op folder. Select **Install co-op**. The launcher builds the private game copy from your Steam files. You don't need Python, Ghidra or a decompilation.
3. Updating an existing copy? Back up your worlds, check the destination and choose **Update co-op**. **Open co-op** keeps the old version. Use the installed **Noita Co-op.exe** for future sessions.

## Play together

- **Host** — Select **Host → Campaign → New world**, choose **Vanilla** and set your player name. For a friend in another home, set **Who can join → Internet via UPnP**, then **Host & play**. Wait for router confirmation and use **Copy internet link**. Share that private link only with your friend.
- **Guest** — Open **Join**, paste the entire link, pick a different name and select **Join world**. Keep the same name when reconnecting. Only the host needs an inbound connection.
- **Other connections** — **This computer** is local only. On the same network choose **LAN or direct IP** and use the host's LAN address. The default port is **TCP 43121**. If UPnP cannot reach the host through the router, use a shared private network or a reachable direct address. The installed README explains connection options.
- **End the session** — The host uses **Save & stop**. World saves live in `Instances\Worlds`, and player data lives in `Instances\Players`. Keep those folders before removing a separate co-op installation.

## What to test

Try the starting wand, break terrain while your friend watches, walk into the Mines separately and rejoin using the same name. If something differs, note the time, area, action, connection type and what each player saw. Keep private links, addresses, join codes and raw logs out of public reports.

The packaged installer, local hosting, movement, friendly fire, mod matching and save/restart have local test coverage. Two PCs over the internet are the next test. Terrain and effects can still differ briefly. Larger parties, distant travel, Arena and modded play remain experimental.

## Files and credits

The launcher is unsigned. Check the SHA-256 values on the [release page](https://github.com/ashtonkstehenson-ui/Noita-Coop-Playtest/releases/tag/v0.1.0-playtest.2) before opening it. Keep Windows security protections on.

Noita and the Falling Everything engine are by Nolla Games. This independent playtest was developed with OpenAI Codex. The peer transport uses aiortc and aiohttp. The installer uses iced-x86. [Third-party notices](THIRD-PARTY-NOTICES.txt)
