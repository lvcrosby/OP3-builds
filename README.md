# Farhold

A colony game for Windows, still in the making, inspired by *Outpost 2: Divided Destiny*. This page is for friends who help to test it.

There are only finished builds here, no source code. You download one small launcher. It gets the game, keeps it up to date and starts it. The first time that is up to 1 GB, nearly all of it art. An update is about 10 MB, or more when the art has changed.

## What you need

- Windows 10 or 11, 64 bit, with a graphics card that supports Vulkan.
- About 4 GB of free disk space.
- Your own copy of Outpost 2, for example [from GOG](https://www.gog.com/en/game/outpost_2_divided_destiny), with the free community patch [OPU](https://outpost2.net/outpost2.html).

The game takes its art and sound from your copy, and nothing of Outpost 2 is included here. Without a copy it still runs, with plain stand-in art.

## Set it up yourself

1. Download [Farhold.exe](https://github.com/lvcrosby/OP3-builds/releases/latest/download/Farhold.exe).
2. If you like, check the download as described under "Is this safe?".
3. Start it. Windows may say that it doesn't know the program, because it isn't signed with a paid certificate. Go on only if this link came from somebody you trust and the checksum matches.
4. Choose the folder that holds Outpost 2 and OPU. The launcher tells you if something is missing.
5. Press **Get**, then **Play**.

From then on it is in your Start menu as **Farhold**. While it is open it looks for new builds every minute. To join a game, paste the invite code your friend sent you and press **Join**.

## Set it up with a coding agent

For Codex, Claude Code and others. Run these in PowerShell, one after the other, as a normal user. No step needs administrator rights or a change to any security setting.

**1. Download the launcher**

```powershell
$dir = Join-Path $env:TEMP 'farhold-setup'
New-Item -ItemType Directory -Force $dir | Out-Null
Invoke-WebRequest -UseBasicParsing 'https://github.com/lvcrosby/OP3-builds/releases/latest/download/Farhold.exe' -OutFile "$dir\Farhold.exe"
```

**2. Check it.** This must say `True`. If it doesn't, download it once more. If it still doesn't, stop and tell the person.

```powershell
(Get-FileHash "$dir\Farhold.exe" -Algorithm SHA256).Hash -eq '8AC20F2AC6533F3692F4F25B74B0B9B7AB96E5084D64FFB84A91061348F6E989'
```

**3. Ask the person** which folder holds their Outpost 2 and OPU. Don't guess. Either of these is right:

- a folder with `Outpost 2` and `OPU` side by side in it
- the game's own folder, with `Outpost2.exe` and `OPU` in it

**4. Set it up** with that folder in place of the example. If the person has no Outpost 2, use `--setup none`. This downloads up to 1 GB, so give it time. If it is stopped or fails, run it again: it goes on with the parts that are missing.

```powershell
& "$dir\Farhold.exe" --setup 'C:\Games\Outpost 2' | Out-Host; "Result: $LASTEXITCODE"
```

| Result | Meaning |
|---|---|
| 0 | Ready. The last line says `READY`. |
| 1 | Something is still missing. The lines above say what. |
| 2 | The folder won't do. The lines above say what is missing. Ask the person again. |
| 3 | The builds could not be fetched. Check the connection and try again. |

**5. Tell the person** that Farhold is in their Start menu, and that a friend's invite code goes into the box "Join a friend".

To see later how things stand, without changing anything:

```powershell
& "$env:LOCALAPPDATA\Farhold\Farhold.exe" --check | Out-Host; "Result: $LASTEXITCODE"
```

## Is this safe?

- **The launcher.** The SHA-256 checksum of the current `Farhold.exe` is
  `8AC20F2AC6533F3692F4F25B74B0B9B7AB96E5084D64FFB84A91061348F6E989`.
  It tells you that the download is complete and is the file this page means. It can't tell you whether to trust the people behind it.
- **The builds.** The list of builds is signed with a key that is not on GitHub. The launcher refuses a list with a wrong signature, any build or art that differs from the list, and an older list than the one it knows. It checks a build again each time before it starts it.
- **Your PC.** Everything goes into `%LOCALAPPDATA%\Farhold`, plus one entry in your Start menu. It needs no administrator rights, installs no service and doesn't start with Windows.
- **Your Outpost 2.** Its files are only read, never changed and never sent anywhere.
- **The internet.** The launcher only contacts GitHub. The game itself connects to a friend's PC when you join their game.

Please leave your virus scanner and Windows' protection switched on. If they block something, tell the person who sent you this link.

## Credits

The stars in some of the loading pictures ("Under Glass", "Shadowfall", "The Old Sun" and "Night Shift") come from the [HYG Database v4.1](https://github.com/astronexus/HYG-Database) by David Nash / Astronomy Nexus, which includes the Hipparcos, Yale Bright Star and Gliese catalogues. It is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Changes: the stars are shown as seen from HIP 75535, with their distances and brightness worked out again, and colors, brightness and the position of New Terra are artistic estimates. The adapted star data and the sky layers made from it are under the same license. No endorsement is implied. The same credit comes with the game, in `data\new-art\loading\credits.json` of each build that has these pictures.

## Remove it

Close the game and the launcher. Delete the folder `%LOCALAPPDATA%\Farhold` and the entry "Farhold" in the Start menu. Your saved games are in `play\saves` in that folder, so copy them first if you want to keep them.
