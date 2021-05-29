### ExeFS patches
For guidance on how to **install ExeFS patches**, check here for [Ryujinx](https://github.com/Ryujinx/Ryujinx/wiki/Ryujinx-Setup-&-Configuration-Guide#managing-mods), [Yuzu](https://yuzu-emu.org/help/feature/game-modding/) and [Switch Hardware](https://github.com/mhvuze/MonsterHunterRiseModding/wiki/Using-Custom-Files#using-a-custom-pak-patch-on-nintendo-switch).

| Mod | Description | Applies to | Credit |
| --- | ----------- | ---------- | ------ |
| [60 FPS](https://github.com/theboy181/switch-ptchtxt-mods/raw/main/MONSTER%20HUNTER%20RISE/%5B0100B04011742000%5D/2.0.0/60fps.rar) | Unlocks the game frame rate to 60 FPS. | `2.0.0` | theboy181 (commission: MHVuze)
| [1x resolution](https://github.com/theboy181/switch-ptchtxt-mods/raw/main/MONSTER%20HUNTER%20RISE/%5B0100B04011742000%5D/2.0.0/1080p.rar) | Renders the game at 1x resolution (1080p docked, 720p handheld). | `2.0.0` | theboy181 (commission: MHVuze)
| [1440p](https://github.com/theboy181/switch-ptchtxt-mods/raw/main/MONSTER%20HUNTER%20RISE/%5B0100B04011742000%5D/2.0.0/2K.rar) | Renders the game at 2560x1440. | `2.0.0` | theboy181
| [2160p](https://github.com/theboy181/switch-ptchtxt-mods/raw/main/MONSTER%20HUNTER%20RISE/%5B0100B04011742000%5D/2.0.0/4K.rar) | Renders the game at 3840x2160. Enable the 6GB DRAM hack in Ryujinx in `Options → Settings → System → Hacks` to avoid crashes. | `2.0.0` | theboy181
| [21:9 AR](https://github.com/theboy181/switch-ptchtxt-mods/raw/main/MONSTER%20HUNTER%20RISE/%5B0100B04011742000%5D/2.0.0/21-9.rar) | Changes aspect ratio to 21:9. | `2.0.0` | theboy181 (commission: nihil)

#### Known issues
* [2160p] For some reason, the game crashed in the cutscene after the Apex Arzuros Rampage urgent quest on my system. I reproduced the issue 4 times, so be sure to disable the mod for that quest. Tested on game version 2.0.0.

### RomFS mods
For guidance on how to **install RomFS mods**, carefully read, understand and follow the instructions [here](https://github.com/mhvuze/MonsterHunterRiseModding/wiki/Using-Custom-Files).

**Note:** These mods might cause your game not to load, crash, or otherwise behave erroneous after a game update. Always keep a backup of your save data and remove the mods before updating.

| Mod | Description | Applies to | Credit |
| --- | ----------- | ---------- | ------ |
| [Xbox One/PS4 controller prompts](https://github.com/mhvuze/MonsterHunterRiseModding/raw/main/mods/Rise_PS4_and_Xbox_Buttons_Mod.zip) | Changes the controller prompts to Xbox One/PS4. | `1.0.0+` | NSA Cloud
| [RE Engine Logo Replacement](https://github.com/mhvuze/MonsterHunterRiseModding/raw/main/mods/Rise_RE_Engine_Clip_Replacement.zip) | Replaces the 4 second RE Engine clip with a shorter dummy video file. | `1.0.0+` | MHVuze
| [Longer Rampage Preparation Time](https://github.com/mhvuze/MonsterHunterRiseModding/raw/main/mods/2-0-0_Rise_Longer_Rampage_Prep.zip) | Increases Rampage preparation time significantly. Not tested in multiplayer yet. | `2.0.0+` | MHVuze
| [Offline Quest Unlock](https://github.com/mhvuze/MonsterHunterRiseModding/raw/main/mods/2-0-0-Rise-Quest-Offline-Unlock.zip) | Unlocks certain quests that otherwise require internet connectivity offline. Useful for Ryujinx/Yuzu or whenever the servers are shut down. Yet unreleased content may show up as empty entry in the menu, don't claim it yet and heed the note above. | `2.0.0+` | MHVuze
| [Free Space in Item Bar](https://github.com/mhvuze/MonsterHunterRiseModding/raw/main/mods/3-0-0_Rise_Hide_Items_In_Bar.zip) | Hides the following infinite items from the item bar: Whetstone, BBQ Spit. Make sure to add them to your radial menu before applying this mod, you can still use them without problems that way. | `3.0.0` | MHVuze