# Hearthmoor

Downloads for Hearthmoor, an old-school adventure with its own world, for Windows.

**[Download the newest version](https://github.com/angelklaine/Hearthmoor-Downloads/releases/latest)**

This page holds only the finished files. The source code is not public.

## Play on a Windows PC

1. Download `Hearthmoor.exe` from the newest release.
2. Put it in its own folder, for example a folder named `Hearthmoor` on the Desktop.
3. Double-click it. Windows may warn about an unknown app: click **More info**, then **Run anyway**.

Your saved game is kept in a folder named `data` next to `Hearthmoor.exe`. Keep that folder to keep your game.

**Updates come by themselves.** While you play, the game looks on this page for a newer version and puts it in place. Then it asks whether to restart now; otherwise the new version starts the next time you open the game. Your saved game is not touched. If the game sits in a folder it may not change, for example inside Program Files, it tells you instead and you replace `Hearthmoor.exe` yourself.

## Run your own server

### With the server manager

`Hearthmoor-Server.exe` runs Hearthmoor servers on your PC: start, stop, restarts, backups of the database, players and logs, in a page of its own.

1. Install [Node.js](https://nodejs.org) 22.5 or newer.
2. Download `Hearthmoor-Server.exe` and put it in its own folder, for example `C:\Hearthmoor\Hearthmoor Server`.
3. Double-click it, then choose **New server**. It fetches the server files from this page.

The manager updates itself and the game servers from this page. A running server is only updated while nobody plays: it is stopped cleanly, backed up, updated and started again. All of this can be switched off under **Updates**, at the bottom of its page.

### By hand

1. Install [Node.js](https://nodejs.org) 22.5 or newer.
2. Put `hearthmoor-server.mjs` and `Start-Server.bat` from the newest release in an empty folder.
3. Double-click `Start-Server.bat`. The server makes its settings file, `config.json`, next to it.
4. Set a password in `config.json`, then start the server again.

**To update:** stop the server by typing `stop`, then replace `hearthmoor-server.mjs`. Keep `config.json` and the `data` folder.

### Good to know

The server listens on port 8850. The connection is not encrypted yet, so use it on your home network only.

A game joins a server of its own line (the first two numbers) that is not newer than the game itself: a 2.8.5 server lets in 2.8.5 and newer 2.8 games. Older games are kept out until they update, which the PC game does by itself.

## Checking a download

Each release lists the SHA-256 of its files in `SHA256SUMS.txt`. The game and the manager only use files listed in `latest.json`, which is signed with the maker's key.

## Copyright

© Frontier Studios LLC. All rights reserved. The parts made by others are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
