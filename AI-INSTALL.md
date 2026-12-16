# Install Noita Co-op Playtest 3 for a guest

Use this guide on the guest's Windows x64 PC. The target is **Campaign 76c**, tag `v0.1.0-playtest.3`. Both players must use this release. Older peer helpers cannot join. The goal is a verified local installation with **Join** ready. Leave the actual invitation to the player. No server, inbound port, router change, Workshop subscription or decompiler is needed for a vanilla guest.

## 1. Check the PC and get the right files

- Use the player's own Steam copy of Noita, app **881100**, build **17130612**. Find the game through Steam → Noita → Properties → Installed Files → Browse. For automation, check the Steam libraries in `steamapps\libraryfolders.vdf`, then read `steamapps\appmanifest_881100.acf` in the matching library. Use its `buildid` and `installdir`. The source folder is `steamapps\common\<installdir>` containing `noita.exe`. On a build mismatch, stop and report the versions.
- If a game, server or old menu is open, have the player save and exit first. Preserve Steam files, mods, profiles, saves and any existing co-op worlds.
- Download [the Windows ZIP for Playtest 3](https://github.com/ashtonkstehenson-ui/Noita-Coop-Playtest/releases/download/v0.1.0-playtest.3/Noita-Coop-Playtest-3-Windows-x64.zip) from [this release](https://github.com/ashtonkstehenson-ui/Noita-Coop-Playtest/releases/tag/v0.1.0-playtest.3). Use the release ZIP. GitHub's source archives contain only documentation. Before extracting, verify the ZIP with `Get-FileHash -Algorithm SHA256 -LiteralPath $Zip`, where `$Zip` is the downloaded file path. Stop if the result differs from `4698d8090790c690d4ad42229ed5626c5902cbf85e499d3ae621021771644db4`. Use a new writable local folder. Keep the two installer files together and leave the `.noitafix` intact.
- In PowerShell set `$Kit` to the extracted folder containing the EXE. Run these checks before opening it. The launcher is unsigned. Leave Windows security controls enabled and let the player decide on any trust prompt.

```powershell
$ErrorActionPreference = 'Stop'
function Confirm-PlaytestFile($Path, $Expected) {
    if ((Get-FileHash -LiteralPath $Path -Algorithm SHA256).Hash -ne $Expected) {
        throw "Playtest file mismatch at $Path"
    }
}
$LauncherHash = 'e606461dc8818c373a2fca75514f1a9f56e6345e0ec1b27e4c1d3d19b27c541f'
$FixHash = 'bfa2f4bff3756f72ffcb4126421bbabc47b8fb3df019ef7272199249a3081ee6'
Confirm-PlaytestFile (Join-Path $Kit 'Noita Co-op.exe') $LauncherHash
Confirm-PlaytestFile (Join-Path $Kit 'Noita Multiplayer.noitafix') $FixHash
```

## 2. Use the installer window

Open **Noita Co-op.exe** from the verified extraction as the regular user. The installer is graphical. There is no silent install flag. Use desktop controls if available. If you lack desktop controls, give the player the steps below and verify the result afterward.

1. Check **Steam Noita folder** against the path above. **Multiplayer fix** must point to this download's **Noita Multiplayer.noitafix**.
2. Choose a separate local **Co-op destination**. For a fresh install, use an empty writable folder outside Steam and the download, for example `%LOCALAPPDATA%\NoitaCoop\Playtest3`. Expand the variable before entering the path. For an update, use the existing co-op folder containing `coop-install.json`, even if its folder name mentions an older playtest. Preserve `Instances` and back up valuable worlds first. Never merge into an unrelated nonempty folder.
3. Choose **Install co-op** or **Update co-op**. **Open co-op** keeps the previous version. If the menu opens directly, check the install below before deciding whether to update via **Install**. If **Back up & repair** is offered, pause for the player's decision about the changed helper.
4. Wait for verification to finish. If the installer rejects a file, report its message and stop. Do not replace Steam files, copy the host's game, edit the receipt, or bypass file checks.

## 3. Verify and hand over

Set `$Dest` to the actual co-op destination. The remembered path is also recorded under `%LOCALAPPDATA%\NoitaCoop\installation.json` when available. Run in the same PowerShell session as step 1.

```powershell
$Revision = '49daa0a4cee24e1dfc53f868048586bd3762dc22b5a85c3e7f63174938a83fe4'
$Receipt = Get-Content -LiteralPath (Join-Path $Dest 'coop-install.json') -Raw | ConvertFrom-Json
$Active = (Get-Content -LiteralPath (Join-Path $Dest 'Builds\current.txt') -Raw).Trim()
if ($Receipt.revision -ne $Revision -or $Active -ne $Revision.Substring(0,20)) {
    throw 'Incorrect active build. Recheck the destination and use Update co-op.'
}
$Game = Join-Path $Dest "Builds\$Active"
$Build = Get-Content -LiteralPath (Join-Path $Game 'coop-build.json') -Raw | ConvertFrom-Json
if ($Build.revision -ne $Revision -or [string]$Build.steam_build -ne '17130612') {
    throw 'Unexpected game manifest'
}
Confirm-PlaytestFile (Join-Path $Dest 'Noita Co-op.exe') $LauncherHash
Confirm-PlaytestFile (Join-Path $Dest 'Peer\Noita Peer.exe') 'f84881533a2271c46cb45e8a1fbec35f025ffc575ec809db5606e5267cfd4ded'
Confirm-PlaytestFile (Join-Path $Game 'ncoop.dll') '9829054a460217d4878d4ea9185e59f11d26893cdfd7ebcac93a43bb27f60cf7'
Confirm-PlaytestFile (Join-Path $Game 'noita.exe') '5b1f12c193bc6b819011c127841bc0525bf5d6a505beac39603a27f0ac275485'
Confirm-PlaytestFile (Join-Path $Game 'data\data.wak') '21b1cb237a7a9d01fe7d9a29279418f35d484682eab92f357b9a8cab8c9e5d93'
Write-Output "Verified Playtest 3 (76c) at $Dest"
```

Open the installed **Noita Co-op.exe** if needed. Select **Join** and leave it there. Tell the player the verified folder and any steps you could not perform. The player pastes the host's entire private link, chooses a unique name and selects **Join world**. Reuse that name on reconnect. If the host is running mods, confirm with both players before accepting Workshop changes. Never put an invite, address, code or unredacted log into a public issue. Installation checks alone do not prove an internet connection.
