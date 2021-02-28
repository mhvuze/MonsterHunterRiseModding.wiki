## Introduction
If you're coming from Monster Hunter: World modding, you might expect that you can simply drop your mods in a folder and call it a day. Unfortunately things are a tiny bit more involved for the time being. The game prioritises the `.pak` container files and only checks the `natives/NSW` folder if a referenced file doesn't exist in the `.pak` files. The most sensible solution to this problem is creating a new patch file with your mods that will take priority over any other `.pak`.

## Requirements
* [Rise Pak Patch Tool](https://github.com/mhvuze/MonsterHunterRiseModding/blob/main/files/RisePakPatch.zip)

The above tools and files may be updated periodically.

## `.pak` load order
To understand how to take advantage of the games loading system for `.pak` files, we have to look at the load order.

1. `rom:/re_chunk_000.pak`
2. `rom:/re_chunk_000.pak.patch_000.pak`
3. `rom:/re_chunk_000.pak.patch_001.pak`

This means we should build a custom `re_chunk_000.pak.patch_001.pak` as it will take priority over any other `.pak` file. Please note that this load order and the amount of containers being loaded might change depending on Capcom's update policy.

## Building a custom `.pak` patch
1. Create a mod folder that contains your modified files. Pay attention to use the matching relative file path for each file based on where you found it in the extracted folder (e.g. `C:\...\your-mod-folder\natives\NSW\systems\gui\SystemDialog.gui.400022`)
2. Open a command line in the same directory as `RisePakPatch.exe` as follows: hold down the Shift key and right click on empty space in the Explorer window, then select `Open PowerShell window here`
3. Enter the following command in the command line: `.\RisePakPatch.exe your-mod-folder`. Then press the Enter key to execute the command
4. Done. You should find your `re_chunk_000.pak.patch_001.pak` file the same directory as `RisePakPatch.exe`

## Using a custom `.pak` patch with Ryujinx
[**Ryujinx**](https://github.com/Ryujinx/Ryujinx) is an experimental Nintendo Switch emulator with mod support, making it ideal for comfortably testing and debugging your mods on PC. Follow the official guide [here](https://github.com/Ryujinx/Ryujinx/wiki/Ryujinx-Setup-&-Configuration-Guide#managing-mods) and then move the previously built `re_chunk_000.pak.patch_001.pak` file in the newly created `romfs` directory.

## Using a custom `.pak` patch with Yuzu
[**Yuzu**](https://github.com/yuzu-emu/yuzu) is another experimental Nintendo Switch emulator with mod support. Follow the official guide [here](https://yuzu-emu.org/help/feature/game-modding/) and then move the previously built `re_chunk_000.pak.patch_001.pak` file in the newly created `romfs` directory.

## Using a custom `.pak` patch on Nintendo Switch
[Atmosphère](https://github.com/Atmosphere-NX/Atmosphere) custom firmware for Nintendo Switch supports **LayeredFS** and therefore allows you to use game mods as well. Move the previously built `re_chunk_000.pak.patch_001.pak` file to the directory `atmosphere\titles\<title-id>\romfs` on your SD card.