# Install Noita Co-op Playtest 2 for a guest

Use this guide on the guest's Windows x64 PC. The target is **Campaign 75e**, tag `v0.1.0-playtest.2`. The goal is a verified local installation with **Join** ready. Leave the actual invitation to the player. No server, inbound port, router change, Workshop subscription or decompiler is needed for a vanilla guest.

## 1. Check the PC and get the right files

- Use the player's own Steam copy of Noita, app **881100**, build **17130612**. Find the game through Steam → Noita → Properties → Installed Files → Browse. For automation, check the Steam libraries in `steamapps\libraryfolders.vdf`, then read `steamapps\appmanifest_881100.acf` in the matching library. Use its `buildid` and `installdir`. The source folder is `steamapps\common\<installdir>` containing `noita.exe`. On a build mismatch, stop and report the versions.
- If a game, server or old menu is open, have the player save and exit first. Preserve Steam files, mods, profiles, saves and any existing co-op worlds.
- Download [the Windows ZIP for Playtest 2](https://github.com/ashtonkstehenson-ui/Noita-Coop-Playtest/releases/download/v0.1.0-playtest.2/Noita-Coop-Playtest-2-Windows-x64.zip) from [this release](https://github.com/ashtonkstehenson-ui/Noita-Coop-Playtest/releases/tag/v0.1.0-playtest.2). Ignore GitHub's source archives and Playtest 1. Compare the ZIP's SHA-256 with the release notes before extracting. Use a new writable local folder. Keep the two installer files together and leave the `.noitafix` intact.
- In PowerShell set `$Kit` to the extracted folder containing the EXE. Run these checks before opening it. The launcher is unsigned. Leave Windows security controls enabled and let the player decide on any trust prompt.

```powershell
$ErrorActionPreference = 'Stop'
function Confirm-PlaytestFile($Path, $Expected) {
    if ((Get-FileHash -LiteralPath $Path -Algorithm SHA256).Hash -ne $Expected) {
        throw "Playtest file mismatch at $Path"
    }
}
$LauncherHash = '4a6da3cf568e72d600baa300389554dcd06432fd0c7a181fe0d8832fb5d55220'
$FixHash = '1b2c6ed10d3753b265bcf098985e1028b06551c18e12a84e4fdb8835f20b69f6'
Confirm-PlaytestFile (Join-Path $Kit 'Noita Co-op.exe') $LauncherHash
Confirm-PlaytestFile (Join-Path $Kit 'Noita Multiplayer.noitafix') $FixHash
```

## 2. Use the installer window

Open **Noita Co-op.exe** from the verified extraction as the regular user. The installer is graphical. There is no silent install flag. Use desktop controls if available. A text-only assistant should hand over just the clicks below, then verify the result.

1. Check **Steam Noita folder** against the path above. **Multiplayer fix** must point to this download's **Noita Multiplayer.noitafix**.
2. Choose a separate local **Co-op destination**. For a fresh install, use an empty writable folder outside Steam and the download, for example `%LOCALAPPDATA%\NoitaCoop\Playtest2`. Expand the variable before entering the path. For an authorized update, check the remembered destination contains `coop-install.json`. Preserve `Instances` and back up valuable worlds first. Never merge into an unrelated nonempty folder.
3. Choose **Install co-op** or **Update co-op**. **Open co-op** keeps the previous version. If the menu opens directly, check the install below before deciding whether to update via **Install**. If **Back up & repair** is offered, pause for the player's decision about the changed helper.
4. Wait for verification to finish. If the installer rejects a file, report its message and stop. Do not replace Steam files, copy the host's game, edit the receipt, or bypass file checks.

## 3. Verify and hand over

Set `$Dest` to the actual co-op destination. The remembered path is also recorded under `%LOCALAPPDATA%\NoitaCoop\installation.json` when available. Run in the same PowerShell session as step 1.

```powershell
$Revision = 'e805545a3ca3bf90b441dbf65ae061e3dd897738dc5a3cdef25aeb50b6d5a840'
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
Confirm-PlaytestFile (Join-Path $Dest 'Peer\Noita Peer.exe') '60f57f8bab86604dd9ef995b990c4babead6bf4a417896918d8f7a9341f1c593'
Confirm-PlaytestFile (Join-Path $Game 'ncoop.dll') 'ade17d5a650af8909cd81e32bef2c3044d25d6e75803ffbab11f8db6851ad623'
Confirm-PlaytestFile (Join-Path $Game 'noita.exe') '5b1f12c193bc6b819011c127841bc0525bf5d6a505beac39603a27f0ac275485'
Confirm-PlaytestFile (Join-Path $Game 'data\data.wak') '1b77bc2e6233158d8166b4a46335951eee57ea52b036d324e698af8d7689d1ad'
Write-Output "Verified Playtest 2 (75e) at $Dest"
```

Open the installed **Noita Co-op.exe** if needed. Select **Join** and leave it there. Tell the player the verified folder and any steps you could not perform. The player pastes the host's entire private link, chooses a unique name and selects **Join world**. Reuse that name on reconnect. If the host is running mods, confirm with both players before accepting Workshop changes. Never put an invite, address, code or unredacted log into a public issue. Installation checks alone do not prove an internet connection.
