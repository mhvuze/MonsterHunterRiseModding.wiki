## Introduction
Monster Hunter Rise stores it's files inside the Capcom proprietery **.pak** format. RETool can be used to extract these .pak files. The pak files do not contain file paths, only hashes. Therefore a list file containing file paths is required in conjunction with RE Tool in order to extract files.

## Requirements
Download **extract-rise-pak.bat** from the [Tool Collection](https://github.com/mhvuze/MonsterHunterRiseModding/wiki/Tool-Collection) page.

No other files are required as extract-rise-pak.bat will download the necessary files automatically.
## Extracting Files
Once you download extract-rise-pak.bat, open the zip file and copy the .bat file to wherever you want to extract files to.

The pak file can be found in the Monster Hunter Rise root folder.

**Steam Library/steamapps/common/Monster Hunter Rise/re_chunk_000.pak**

![Drag and drop pak](https://github.com/mhvuze/MonsterHunterRiseModding/blob/main/img/guides/files/extractingFiles/dragAndDropPak.png)

To extract the pak file, drag it onto **extract-rise-pak.bat**. This will extract all files from the pak file, requiring around 20 GB of storage.

![retool output](https://github.com/mhvuze/MonsterHunterRiseModding/blob/main/img/guides/files/extractingFiles/extract-rise-pak_output.png)

To save space, you can remove the files you don't want to extract from the list file before extracting. 

To cancel extracting, press CTRL + C. If you want to extract only certain files, cancel extracting, right click the .list file and select "Edit".

The extracted files will be placed in the "re_chunk_000" folder where RE Tool is.

![Extracted pak](https://github.com/mhvuze/MonsterHunterRiseModding/blob/main/img/guides/files/extractingFiles/extractedPak.png)

To install custom files, see the [Using Custom Files](https://github.com/mhvuze/MonsterHunterRiseModding/wiki/Using-Custom-Files-(PC)) guide.

## Important Info

When the game is updated, the list file must be updated and RETool may require an update.

To download the latest versions, delete RETool.exe and mhrisePC.list.

The extract-rise-pak.bat file will redownload the latest version automatically.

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