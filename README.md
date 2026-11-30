# Noita co-op playtest

Host a Noita world in its own Windows process and join from a separate player client. This is an unofficial vanilla playtest for people who own Noita on Steam. Each player needs Windows x64 and Steam build **17130612**.

## Install

1. Download **Noita-Coop-Playtest-1-Windows-x64.zip** from the [playtest release](https://github.com/ashtonkstehenson-ui/Noita-Coop-Playtest/releases/tag/v0.1.0-playtest.1).
2. Extract both files into the same folder. Open **Noita Recompiler.exe** and click **Install multiplayer**. The installer finds your Steam game, verifies the files, and builds a separate co-op copy on your PC.
3. Click **Open installed folder**. Your friend follows the same steps on their own computer. The install uses the game files each of you already owns. Downloading a decompilation, Ghidra, or Python is unnecessary.

## Host and join

1. The host opens **Server on LAN.cmd** and leaves the world console running. It displays the join code. The default port is **TCP 43121**.
2. Both players open **Join Server.cmd**, enter different player names, and enter the join code. On the host computer use `127.0.0.1`. On the other computer enter the host's address on your LAN or shared private network. Across the internet, the host can also forward TCP 43121 to their PC and share the public address.
3. To use a private invite, choose **Host by Invite.cmd**. This requires a broker that both players can reach. Setup is in the installed `Peer/README.md`.
4. Keep your player name when rejoining a world. Type `status` in the server console to see the connected player count, or `stop` to save and exit.

## What to test

Start with vanilla. Try moving independently, firing the starting wand while your friend watches, digging through the same terrain, and reconnecting with the same name. If something differs between the two screens, note the time, which player performed the action, your connection method and what each player saw.

On one Windows PC, the packaged server and two separate game clients passed direct-IP, WebRTC and private-relay checks. The returning client recovered the same character. A direct-IP reconnect also recovered a previous terrain edit. Two-home internet play is the next test. Dense effects can reach different screens on different frames. One movement check failed with the original 13 Workshop mods enabled.

## Saves and removal

Server saves are under `Instances/Worlds` in the co-op installation. Back up that folder before removing a world. For a clean uninstall, stop the server, close the clients, keep any saves you want, and remove the separate co-op folder.

Noita and the Falling Everything engine are by Nolla Games. This independent playtest was developed with OpenAI Codex. The peer transport uses aiortc and aiohttp. The recompiler uses iced-x86. [Third-party notices](THIRD-PARTY-NOTICES.txt)
