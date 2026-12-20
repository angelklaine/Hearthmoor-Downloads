# Hearthmoor

Downloads for Hearthmoor, an old-school adventure with its own world, for Windows.

**[Download the newest version](https://github.com/angelklaine/Hearthmoor-Downloads/releases/latest)**

This page holds only the finished files. The source code is not public.

## Play on a Windows PC

1. Download `Hearthmoor.exe` from the newest release.
2. Put it in its own folder, for example a folder named `Hearthmoor` on the Desktop.
3. Double-click it. Windows may warn about an unknown app: click **More info**, then **Run anyway**.

Your saved game is kept in a folder named `data` next to `Hearthmoor.exe`. Keep that folder to keep your game.

**To update:** close the game, then replace `Hearthmoor.exe` with the new one. Leave the `data` folder where it is.

## Run your own server

1. Install [Node.js](https://nodejs.org) 22.5 or newer.
2. Put `hearthmoor-server.mjs` and `Start-Server.bat` from the newest release in an empty folder.
3. Double-click `Start-Server.bat`. The server makes its settings file, `config.json`, next to it.
4. Set a password in `config.json`, then start the server again.

The server listens on port 8850. The connection is not encrypted yet, so use it on your home network only.

The first two numbers of the game and the server must match: a 2.8 game can join any 2.8 server.

**To update:** stop the server by typing `stop`, then replace `hearthmoor-server.mjs`. Keep `config.json` and the `data` folder.

## Checking a download

Each release lists the SHA-256 of its files in `SHA256SUMS.txt`.

## Copyright

© Frontier Studios LLC. All rights reserved. The parts made by others are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
