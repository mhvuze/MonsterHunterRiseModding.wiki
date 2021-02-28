## Introduction
If you're coming from Monster Hunter: World modding, you might expect that you can simply drop your mods in a folder and call it a day. Unfortunately things are a tiny bit more involved for the time being. The game reads prioritises the `.pak` container files and only checks the `natives/NSW` folder if a referenced file doesn't exist in the `.pak` files. The most sensible solution to this problem is creating a new patch file with your mods that will take priority over any other `.pak`.

## Requirements
* [Extracted Monster Hunter Rise `.pak` file(s)](https://github.com/mhvuze/MonsterHunterRiseModding/wiki/Extracting-Game-Files)
* [File list for Monster Hunter Rise](https://github.com/mhvuze/MonsterHunterRiseModding/blob/main/files/mhrise.list) — for use with REtool

The above tools and files may be updated periodically.

## `.pak` load order
To understand how to take advantage of the games loading system for `.pak` files, we have to look at the load order.

1. `rom:/re_chunk_000.pak`
2. `rom:/re_chunk_000.pak.patch_000.pak`
3. `rom:/re_chunk_000.pak.patch_001.pak`

This means we should build a custom `re_chunk_000.pak.patch_001.pak` as it will take priority over any other `.pak` file. Please note that this load order and the amount of containers being loaded might change depending on Capcom's update policy.

## Building a custom `.pak` patch