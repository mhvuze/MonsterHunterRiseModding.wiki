## Introduction
Monster Hunter Rise uses the proprietary **RE Engine** developed by Capcom. Much like in other games based on RE Engine (like Resident Evil 7 and Devil May Cry 5), Monster Hunter Rise game data is stored in `.pak` container files. Resident Evil modder FluffyQuack has created [**REtool**](https://residentevilmodding.boards.net/thread/10567/pak-tex-editing-tool), which among other things can be used to unpack and repack Monster Hunter Rise `.pak` container files. More information on the structure of said `.pak` files can be found in the source code of REtool linked above.

In order to access the game data itself, the Nintendo Switch container files need to be decrypted and unpacked first, however. There are various ways to do this. This guide will cover a more advanced tool that should allow you to easily tackle game updates as well.

## Requirements
* [hactool](https://github.com/SciresM/hactool/releases/latest) — to unpack the Nintendo Switch container files
* [Dumped Switch `prod.keys`](https://yuzu-emu.org/help/quickstart/#dumping-prod-keys-and-title-keys) — for use with hactool
* [REtool](https://residentevilmodding.boards.net/thread/10567/pak-tex-editing-tool) — to unpack `.pak` files
* [File list for Monster Hunter Rise](https://github.com/mhvuze/MonsterHunterRiseModding/blob/main/files/mhrise.list) — for use with REtool
* [Dumped copy of Monster Hunter Rise and/or update(s)](https://yuzu-emu.org/help/quickstart/#dumping-cartridge-games)

The above tools and files may be updated periodically.

## Unpacking the Nintendo Switch container files
1. Put the `prod.keys` file you dumped from your Switch console in the same directory as `hactool.exe`
2. Put your dumped game/update in the same directory as `hactool.exe`
2. Open a command line in the same directory as `hactool.exe` as follows: hold down the Shift key and right click on empty space in the Explorer window, then select `Open PowerShell window here`
3. Depending on the format of your game/update dump, copy and paste the matching commands found below in the command line while adjusting the file names accordingly. Then press the Enter key to execute each command
4. Done. You should find the `romfs` directory with the `re_chunk_000.pak` file inside the same directory as `hactool.exe`

### hactool commands
* **NSP**: `./hactool.exe -k prod.keys -tpfs0 -x --outdir="unpacked" game.nsp`, then: `./hactool.exe -k prod.keys -tnca --romfsdir=romfs unpacked/program.nca`
* **XCI**: `./hactool.exe -k prod.keys -txci --securedir="unpacked" game.xci`, then: `./hactool.exe -k prod.keys -tnca --romfsdir=romfs unpacked/name_of_biggest_nca.nca`

## Unpacking the `.pak` files
1. Find the `re_chunk_000.pak` file in the `romfs` folder you extracted in the previous section and move it to the same directory as `REtool.exe`
2. Move the `mhrise.list` file you downloaded in the same directory as `REtool.exe`
3. Open a command line in the same directory as `re_chunk_000.pak` as follows: hold down the Shift key and right click on empty space in the Explorer window, then select `Open PowerShell window here`
4. Copy and paste the following command in the command line: `.\REtool.exe -h mhrise.list -x -skipUnknowns re_chunk_000.pak`. Then press the Enter key to execute the command
5. Done. You should find the `re_chunk_000` directory with all known game data files inside the same directory as `REtool.exe`