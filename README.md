# AmberClassic 150

A game server for patch 1.0.0.150 (October 2012) of a MOBA and its Adobe AIR client 1.70, with the player app, Amberline 150
Player. Host your own server and play with the people you invite.

This repository holds the 1.0.0.150 line only. The 1.0.0.126 and 1.0.0.132 lines are separate programs, in the
[AmberClassic](https://github.com/AmberClassicdev/AmberClassic) repository.

You need your own copy of the game. This repository includes no game or AIR client files and none of the game's own scripts. You
and each player need Windows 10 or 11 (64-bit), or Linux for players, and the game on patch 1.0.0.150 with its AIR client 1.70.
The client zip (`patch-1.0.0.150-client-bundle.zip`) contains both, and the server scripts the game needs. A host who is allowed
to share their own copy can let their players download it from their server ([Game files](150/HOSTING.md#game-files)).

## Downloads

Releases are tagged `p150-v<version>` on this repository's [Releases](https://github.com/AmberClassicdev/amberclassic-150/releases)
page. A release has:

| File | For |
|---|---|
| `Amberline-150-<version>-win-x64.zip` | the host: the server and its setup |
| `Amberline-150-Player-<version>.exe` | players on Windows |
| `Amberline-150-Player-<version>-x86_64.AppImage` | players on Linux (test) |

Each file has a `.sha256` beside it.

## Host a server

1. Download `Amberline-150-<version>-win-x64.zip` from the latest release and unzip it.
2. Double-click `START-HERE.cmd`. It finds your game and AIR client folders, or takes the client zip, and asks where to install
   (press Enter for `C:\Amberline 150`).
3. Follow the page in your browser. Name your server, check your game folders, make your login, then choose **Allow through
   Windows Firewall**.
4. Add users. Choose **Add a user** and send them the invite link and the message it shows.

The full guide is [150/HOSTING.md](150/HOSTING.md). To host on a Linux server, see
[A Linux server as a service](150/HOSTING.md#a-linux-server-as-a-service). Error codes are in [150/TROUBLESHOOTING.md](150/TROUBLESHOOTING.md).

## Join a server

1. Open the invite link your host sent you. On its page, choose **Download Amberline 150 Player** and open the file.
2. Choose **Join** on the page, then **Yes** in the app.
3. The setup window installs the game, from your host or from your own copy.

On Linux, use the AppImage instead. See [150/LINUX.md](150/LINUX.md).

## Ports

| Use | Port | Open to the internet |
|---|---|---|
| Host page (management) | TCP 8590 | no |
| Sign-in for players (HTTPS) | TCP 8591 | yes |
| AIR client connection (RTMP) | TCP 2299 | no |
| Chat | TCP 5232 | no |
| Games, one port per game | UDP 5419 to 5422 | yes |

## Build from source

| Path | What it is |
|---|---|
| `150/` | the 1.0.0.150 line: its projects (`150/Amberline.slnx`), natives, tests, tools, setup guide start and facts (`patch.json`) |
| `150/scripts/` | spell, item and character scripts written for this project (the 1.0.0.150 client ships none for its new champions) |
| `host/` | code the line compiles together with its own (`HostRoot` in `Directory.Build.props`); a file is in one of the two places only |
| `docs/join/` | the Join page that invite links open (GitHub Pages) |

Inside `150/` and `host/`:

| Path | What it is |
|---|---|
| `src/Amberline` | the core: readers of the player's game data, the simulation, the BuildingBlocks and Lua script engines, the network protocol |
| `src/Amberline.Server` | the match server, one process per match |
| `src/Amberline.Host` | starts and supervises the match servers |
| `src/Amberline.Platform` | the AIR platform: HTTPS sign-in, RTMP/AMF, XMPP chat, the host's pages and the management page |
| `src/Amberline.Rtmp` | the RTMP/AMF library (vendored rtmp-sharp, see `NOTICE`) |
| `src/Amberline.AirCompanion` | the player app |
| `src/Amberline.Tools` | a headless bot match and audits of your own game data |
| `native/enet` | ENet (modified) and the bridge the server loads |
| `native/exehost` | the x86 helper that runs unit movement from the player's own game executable |
| `tests/Amberline.Tests` | the checks |
| `tools/` | `150/tools/check.ps1` (build and checks), `150/tools/build-linux-appimage.sh` (the Linux player), protocol and data analysis tools; `host/tools/build-server.ps1` (the release zip and a rented server's package) |

Requirements: the .NET SDK named in `global.json`, PowerShell 7.5 or later, and Zig for the two native parts (the build scripts
find it as `ZIG`, on `PATH` or in `.tools/zig`). The checks that read game data need your own 1.0.0.150 game folder and AIR client
folder.

```powershell
dotnet build 150/Amberline.slnx -c Release
pwsh ./150/tools/check.ps1 -GameDataRoot <your release folder> -AirClientRoot <your AIR client folder>
pwsh -NoProfile -File ./host/tools/build-server.ps1 -Patch 150 -Layout Home -Version <x.y.z> -GameRoot <game release folder> -AirRoot <AIR client folder>
```

To build a rented server's package, see [A rented server](150/HOSTING.md#a-rented-server).

## Contributing and licence

Open an issue for a bug or a feature. The code is under the MIT License (`LICENSE`). Third-party licences are in `NOTICE`.

This is an independent, non-commercial project. It contains no files or data of the game or its client. Game and AIR client
files, captures and replays are never committed.
