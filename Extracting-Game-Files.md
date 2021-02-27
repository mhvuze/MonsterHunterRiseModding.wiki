## Introduction
Monster Hunter Rise uses the proprietary **RE Engine** developed by Capcom. Much like in other games based on RE Engine (like Resident Evil 7 and Devil May Cry 5), Monster Hunter Rise game data is stored in `.pak` container files. Resident Evil modder FluffyQuack has created [**REtool**](https://residentevilmodding.boards.net/thread/10567/pak-tex-editing-tool), which among other things can be used to unpack and repack Monster Hunter Rise `.pak` container files. More information on the structure of said `.pak` files can be found in the source code of REtool linked above.

In order to access the game data itself, the Nintendo Switch container files need to be decrypted and unpacked first, however. There are various ways to do this. This guide will cover a more advanced tool that should allow you to easily tackle game updates as well.

## Requirements
* [hactool](https://github.com/SciresM/hactool/releases/latest) — to unpack the Nintendo Switch container files
* [Dumped Switch `prod.keys`](https://github.com/Ryujinx/Ryujinx/wiki/Keys) — for use with hactool
* [REtool](https://residentevilmodding.boards.net/thread/10567/pak-tex-editing-tool) — to unpack `.pak` files
* [File list for Monster Hunter Rise](https://github.com/mhvuze/MonsterHunterRiseModding/blob/main/files/mhrise.list) — for use with REtool
* [Dumped copy of Monster Hunter Rise and/or update(s)](https://suchmememanyskill.github.io/guides/switchdumpguide/)

## Unpacking the Nintendo Switch container files
1. Put the `prod.keys` file you dumped from your Switch console in the same directory as `hactool.exe`
2. 