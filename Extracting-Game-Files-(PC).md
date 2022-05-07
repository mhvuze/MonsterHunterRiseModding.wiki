_WIP, will fix later_

## Introduction
Monster Hunter Rise stores it's files inside the Capcom proprietery **.pak** format. RETool can be used to extract these .pak files. The pak files do not contain file paths, only hashes. Therefore a list file containing file paths is required in conjunction with RE Tool in order to extract files.

## Requirements
Download RE Tool, mhrisePC.list and extract-pak.bat from the [Tool Collection](https://github.com/mhvuze/MonsterHunterRiseModding/wiki/Tool-Collection) page.

## Extracting Files
Once you have downloaded the files listed above, they can be placed anywhere as long as they're all in the same directory.

The pak file can be found in the Monster Hunter Rise root folder.

**Steam Library/steamapps/common/Monster Hunter Rise/re_chunk_000.pak**

To extract the pak file, drag it onto **extract-pak.bat**. This will extract all files from the pak file, requiring around 20 GB of storage. To save space, you can remove the files you don't want to extract from the list file before extracting. The extracted files will be placed in the "re_chunk_000" folder where RE Tool is.

To install custom files, see the Using Custom Files guide.

## Frequently Used File Paths

* Weapon Models - **natives/STM/player/weapon/mod/TYPE/**
* Armor Models - **natives/STM/player/mod/**
* Monster Models - **natives/STM/em/mod/**
* Sounds - **natives/STM/Sound/WWise** and **natives/STM/streaming/Sound/Wwise**

Higher quality textures are located in **natives/STM/streaming**.

## Common file types
* Models - .mesh
* Model Material Definitions - .mdf2
* Textures - .tex
* Sounds - .bnk and .pck
* Motion Values - .rcol