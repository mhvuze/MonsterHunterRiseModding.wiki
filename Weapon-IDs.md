**List of Weapon**
- [Great Sword](#Great-Sword)
- [Sword & Shield](#Sword--Shield)
- [Hammer](#Hammer)
- [Lance](#Lance)
- [Long Sword](#Long-Sword)
- [Switch Axe](#Switch-Axe)
- [Gunlance](#Gunlance)
- [Dual Blades](#Dual-Blades)
- [Hunting Horn](#Hunting-Horn)
- [Insect Glaive](#Insect-Glaive)
- [Charge Blade](#Charge-Blade)
- [Light Bowgun](#Light-Bowgun)
- [Heavy Bowgun](#Heavy-Bowgun)
- [Bow](#Bow)
- [Kinsect](#Kinsect)

snow.data.ContentsIdSystem:
- AllItemMixFlag: `0x80000000`
- MainCategoryStartBit: `26`
- SubCategoryStartBit: `20`
- SubCategoryStartBitMask: `0x000FFFFF`

snow.data.ContentsIdSystem.MainCategoryType:
- `0x08000000` Weapon

snow.data.ContentsIdSystem.SubCategoryType:
- `0x08000000` W_Unclassified
- `0x08100000` W_GreatSword
- `0x08200000` W_ShortSword
- `0x08300000` W_Hammer
- `0x08400000` W_Lance
- `0x08500000` W_LongSword
- `0x08600000` W_SlashAxe
- `0x08700000` W_GunLance
- `0x08800000` W_DualBlades
- `0x08900000` W_Horn
- `0x08A00000` W_InsectGlaive
- `0x08B00000` W_ChargeAxe
- `0x08C00000` W_LightBowgun
- `0x08D00000` W_HeavyBowgun
- `0x08E00000` W_Bow
- `0x08F00000` W_Insect
- `0x09000000` W_Max

snow.data.DataDef.PlArmorId:
- `0x00000000` A_Table_None
- `0x0C000000` A_None
- `0x0000FFFF` A_NoneForPlEquipPack
- `0x00010000` A_Error
- `0x00010001` A_Changed_EX
- `0x0C1000AC` A_Head_Max
- `0x0C2000AC` A_Chest_Max
- `0x0C3000AC` A_Arm_Max
- `0x0C4000AC` A_Waist_Max
- `0x0C5000AC` A_Leg_Max

snow.data.ContentsIdSystem.WeaponId:
- `0x08000000` W_None
- `0x08000001` W_Unclassified_Max
- `0x08100084` W_GreatSword_Max
- `0x0820008A` W_ShortSword_Max
- `0x0830008D` W_Hammer_Max
- `0x08400086` W_Lance_Max
- `0x08D00078` W_HeavyBowgun_Max
- `0x08C00075` W_LightBowgun_Max
- `0x0850008B` W_LongSword_Max
- `0x0860008B` W_SlashAxe_Max
- `0x08700088` W_GunLance_Max
- `0x08E00091` W_Bow_Max
- `0x08800085` W_DualBlades_Max
- `0x08900085` W_Horn_Max
- `0x08A00081` W_InsectGlaive_Max
- `0x08B00078` W_ChargeAxe_Max
- `0x08F00014` W_Insect_Max
- `0x08F00015` Error

# Great Sword
| Weapon ID | Enum Name | Model ID | Model Name | Sort ID | Weapon Name |
| --- | --- | --- | --- | --- | --- |
| 08100000 | W_GreatSword_000 | 08100005 | G_Swd024 | 79 | Buster Sword I |
| 08100001 | W_GreatSword_001 | 08100005 | G_Swd024 | 80 | Buster Blade |
| 08100002 | W_GreatSword_002 | 08100014 | G_Swd059 | 77 | Iron Sword I |
| 08100003 | W_GreatSword_003 | 08100014 | G_Swd059 | 78 | Steel Sword |
| 08100004 | W_GreatSword_004 | 08100006 | G_Swd025 | 30 | Axeblade I |
| 08100005 | W_GreatSword_005 | 08100006 | G_Swd025 | 31 | Axeblade II |
| 08100006 | W_GreatSword_006 | 08100006 | G_Swd025 | 32 | Colossal Axeblade |
| 08100007 | W_GreatSword_007 | 08100015 | G_Swd060 | 81 | Chrome Razor I |
| 08100008 | W_GreatSword_008 | 08100015 | G_Swd060 | 82 | Chrome Quietus |
| 08100009 | W_GreatSword_009 | 08100008 | G_Swd027 | 122 | Bone Cleaver I |
| 0810000A | W_GreatSword_010 | 08100008 | G_Swd027 | 123 | Bone Slasher |
| 0810000B | W_GreatSword_011 | 08100009 | G_Swd028 | 124 | Jawblade I |
| 0810000C | W_GreatSword_012 | 08100009 | G_Swd028 | 125 | Giant Jawblade |
| 0810000D | W_GreatSword_013 | 08100016 | G_Swd061 | 126 | Wyvern Fang I |
| 0810000E | W_GreatSword_014 | 08100016 | G_Swd061 | 127 | Great Wyvern Fang |
| 0810000F | W_GreatSword_015 | 08100007 | G_Swd026 | 137 | Golem Blade I |
| 08100010 | W_GreatSword_016 | 08100007 | G_Swd026 | 138 | Blade of Talos |
| 08100011 | W_GreatSword_017 | 08100017 | G_Swd062 | 89 | Barbaroi Blade I |
| 08100012 | W_GreatSword_018 | 08100017 | G_Swd062 | 90 | Barbaroi Blade II |
| 08100013 | W_GreatSword_019 | 08100017 | G_Swd062 | 91 | Crimson Goat |
| 08100014 | W_GreatSword_020 | 0810000B | G_Swd050 | 6 | Kamura Cleaver I |
| 08100015 | W_GreatSword_021 | 0810000B | G_Swd050 | 7 | Kamura Cleaver II |
| 08100016 | W_GreatSword_022 | 0810000B | G_Swd050 | 8 | Kamura Cleaver III |
| 08100017 | W_GreatSword_023 | 0810000B | G_Swd050 | 9 | Kamura Cleaver IV |
| 08100018 | W_GreatSword_024 | 0810000B | G_Swd050 | 10 | Kamura Cleaver V |
| 08100019 | W_GreatSword_025 | 0810000B | G_Swd050 | 11 | Kamura Ninja Cleaver |
| 0810001A | W_GreatSword_026 | 0810002C | G_Swd086 | 271 | Rampage Cleaver I |
| 0810001B | W_GreatSword_027 | 0810002C | G_Swd086 | 272 | Rampage Cleaver II |
| 0810001C | W_GreatSword_028 | 0810002C | G_Swd086 | 273 | Rampage Cleaver III |
| 0810001D | W_GreatSword_029 | 0810002C | G_Swd086 | 276 | Rampage Cleaver S |
| 0810001E | W_GreatSword_030 | 08100018 | G_Swd063 | 253 | Frozen Speartuna I |
| 0810001F | W_GreatSword_031 | 08100018 | G_Swd063 | 254 | Frozen Speartuna II |
| 08100020 | W_GreatSword_032 | 08100018 | G_Swd063 | 255 | Freezer Speartuna |
| 08100021 | W_GreatSword_033 | 0810002D | G_Swd087 | 258 | Ninja Parasol I |
| 08100022 | W_GreatSword_034 | 0810002D | G_Swd087 | 259 | Ninja Parasol II |
| 08100023 | W_GreatSword_035 | 0810002D | G_Swd087 | 260 | Dragonslayer Parasol |
| 08100024 | W_GreatSword_036 | 0810001A | G_Swd065 | 263 | Cat's Soul I |
| 08100025 | W_GreatSword_037 | 0810001A | G_Swd065 | 264 | Cat's Soul II |
| 08100026 | W_GreatSword_038 | 0810001A | G_Swd065 | 265 | Cat's Curse |
| 08100027 | W_GreatSword_039 | 08100019 | G_Swd064 | 243 | Wyvern's Perch I |
| 08100028 | W_GreatSword_040 | 08100019 | G_Swd064 | 244 | Wyvern's Perch II |
| 08100029 | W_GreatSword_041 | 08100019 | G_Swd064 | 245 | Roguish Deathcap |
| 0810002A | W_GreatSword_042 | 08100029 | G_Swd083 | 248 | Sleepy Shellblade I |
| 0810002B | W_GreatSword_043 | 08100029 | G_Swd083 | 249 | Sleepy Shellblade II |
| 0810002C | W_GreatSword_044 | 08100029 | G_Swd083 | 250 | Soporific Shellblade |
| 0810002D | W_GreatSword_045 | 0810000C | G_Swd051 | 51 | Izuchi Blade I |
| 0810002E | W_GreatSword_046 | 0810000C | G_Swd051 | 52 | Izuchi Blade II |
| 0810002F | W_GreatSword_047 | 0810000C | G_Swd051 | 53 | Snapper Blade |
| 08100030 | W_GreatSword_048 | 0810000D | G_Swd052 | 110 | Aknosom Blade I |
| 08100031 | W_GreatSword_049 | 0810000D | G_Swd052 | 111 | Aknosom Blade II |
| 08100032 | W_GreatSword_050 | 0810000D | G_Swd052 | 112 | Daybreak Cleaver |
| 08100033 | W_GreatSword_051 | 0810000E | G_Swd053 | 116 | Tetranadon Edge I |
| 08100034 | W_GreatSword_052 | 0810000E | G_Swd053 | 117 | Tetranadon Edge II |
| 08100035 | W_GreatSword_053 | 0810000E | G_Swd053 | 118 | Tetranadon Cutter |
| 08100036 | W_GreatSword_054 | 0810000F | G_Swd054 | 68 | Frilled Blade I |
| 08100037 | W_GreatSword_055 | 0810000F | G_Swd054 | 69 | Frilled Blade II |
| 08100038 | W_GreatSword_056 | 0810000F | G_Swd054 | 70 | Illusory Frilled Blade |
| 08100039 | W_GreatSword_057 | 08100010 | G_Swd055 | 203 | Sinister Blade I |
| 0810003A | W_GreatSword_058 | 08100010 | G_Swd055 | 204 | Sinister Blade II |
| 0810003B | W_GreatSword_059 | 08100010 | G_Swd055 | 205 | Sinister Shadowblade |
| 0810003C | W_GreatSword_060 | 08100011 | G_Swd056 | 17 | Gossblade I |
| 0810003D | W_GreatSword_061 | 08100011 | G_Swd056 | 18 | Gossblade II |
| 0810003E | W_GreatSword_062 | 08100011 | G_Swd056 | 19 | Abominable Great Sword |
| 0810003F | W_GreatSword_063 | 08100012 | G_Swd057 | 220 | Azure Elder Great Sword I |
| 08100040 | W_GreatSword_064 | 08100012 | G_Swd057 | 221 | Azure Elder Great Sword II |
| 08100041 | W_GreatSword_065 | 08100012 | G_Swd057 | 222 | Abyssal Galeblade |
| 08100042 | W_GreatSword_066 | 08100013 | G_Swd058 | 224 | Thunderbolt Great Sword I |
| 08100043 | W_GreatSword_067 | 08100013 | G_Swd058 | 225 | Abyssal Storm Cleaver |
| 08100044 | W_GreatSword_068 | 0810002A | G_Swd084 | 239 | Redwing Claymore I |
| 08100045 | W_GreatSword_069 | 0810002A | G_Swd084 | 240 | Reddnaught Claymore |
| 08100046 | W_GreatSword_070 | 0810001B | G_Swd066 | 198 | Snowclad I |
| 08100047 | W_GreatSword_071 | 0810001B | G_Swd066 | 199 | Snowclad II |
| 08100048 | W_GreatSword_072 | 0810001B | G_Swd066 | 200 | Lagombi Charlotte |
| 08100049 | W_GreatSword_073 | 0810001D | G_Swd068 | 189 | Cataclysm Sword I |
| 0810004A | W_GreatSword_074 | 0810001D | G_Swd068 | 190 | Cataclysm Sword II |
| 0810004B | W_GreatSword_075 | 0810001D | G_Swd068 | 191 | Cataclysm Blade |
| 0810004C | W_GreatSword_076 | 0810001E | G_Swd069 | 33 | Carapace Sword I |
| 0810004D | W_GreatSword_077 | 0810001E | G_Swd069 | 34 | Carapace Sword II |
| 0810004E | W_GreatSword_078 | 0810001E | G_Swd069 | 35 | Carapace Blade |
| 0810004F | W_GreatSword_079 | 0810001F | G_Swd070 | 45 | Khezu Shock Sword I |
| 08100050 | W_GreatSword_080 | 0810001F | G_Swd070 | 46 | Khezu Shock Sword II |
| 08100051 | W_GreatSword_081 | 0810001F | G_Swd070 | 47 | Khezu Shock Blade |
| 08100052 | W_GreatSword_082 | 08100020 | G_Swd071 | 56 | Deadly Serpentblade I |
| 08100053 | W_GreatSword_083 | 08100020 | G_Swd071 | 57 | Deadly Serpentblade II |
| 08100054 | W_GreatSword_084 | 08100020 | G_Swd071 | 58 | Poison Serpentblade |
| 08100055 | W_GreatSword_085 | 0810000A | G_Swd030 | 95 | Pukei Edge I |
| 08100056 | W_GreatSword_086 | 0810000A | G_Swd030 | 96 | Pukei Edge II |
| 08100057 | W_GreatSword_087 | 0810000A | G_Swd030 | 97 | Datura Cleaver |
| 08100058 | W_GreatSword_088 | 0810002B | G_Swd085 | 155 | Jyura Mudblade I |
| 08100059 | W_GreatSword_089 | 0810002B | G_Swd085 | 156 | Jyura Mudblade II |
| 0810005A | W_GreatSword_090 | 0810002B | G_Swd085 | 157 | Terracutter |
| 0810005B | W_GreatSword_091 | 08100021 | G_Swd072 | 145 | Valkyrie Blade I |
| 0810005C | W_GreatSword_092 | 08100021 | G_Swd072 | 146 | Valkyrie Blade II |
| 0810005D | W_GreatSword_093 | 08100021 | G_Swd072 | 147 | Sieglinde |
| 0810005E | W_GreatSword_094 | 08100003 | G_Swd011 | 101 | Icicle Fang I |
| 0810005F | W_GreatSword_095 | 08100003 | G_Swd011 | 102 | Icicle Fang II |
| 08100060 | W_GreatSword_096 | 08100003 | G_Swd011 | 103 | Paladire |
| 08100061 | W_GreatSword_097 | 08100002 | G_Swd005 | 178 | Flammenzahn I |
| 08100062 | W_GreatSword_098 | 08100002 | G_Swd005 | 179 | Flammenzahn II |
| 08100063 | W_GreatSword_099 | 08100002 | G_Swd005 | 180 | Gnashing Flammenzahn |
| 08100064 | W_GreatSword_100 | 08100022 | G_Swd074 | 61 | Hidden Blade I |
| 08100065 | W_GreatSword_101 | 08100022 | G_Swd074 | 62 | Hidden Blade II |
| 08100066 | W_GreatSword_102 | 08100022 | G_Swd074 | 63 | Dark of Night |
| 08100067 | W_GreatSword_103 | 08100023 | G_Swd075 | 23 | Hanayako Yohino I |
| 08100068 | W_GreatSword_104 | 08100023 | G_Swd075 | 24 | Hanayako Yohino II |
| 08100069 | W_GreatSword_105 | 08100023 | G_Swd075 | 25 | Akanesasu |
| 0810006A | W_GreatSword_106 | 08100001 | G_Swd003 | 161 | Red Wing I |
| 0810006B | W_GreatSword_107 | 08100001 | G_Swd003 | 162 | Red Wing II |
| 0810006C | W_GreatSword_108 | 08100001 | G_Swd003 | 163 | Rathalos Firesword |
| 0810006D | W_GreatSword_109 | 08100024 | G_Swd076 | 184 | Usurper's Storm I |
| 0810006E | W_GreatSword_110 | 08100024 | G_Swd076 | 185 | Usurper's Storm II |
| 0810006F | W_GreatSword_111 | 08100024 | G_Swd076 | 186 | Despot's Blackstorm |
| 08100070 | W_GreatSword_112 | 08100004 | G_Swd015 | 39 | Tiger Jawblade I |
| 08100071 | W_GreatSword_113 | 08100004 | G_Swd015 | 40 | Tiger Jawblade II |
| 08100072 | W_GreatSword_114 | 08100004 | G_Swd015 | 41 | Tigrex Great Sword |
| 08100073 | W_GreatSword_115 | 08100025 | G_Swd078 | 167 | Quarrel Hornsword I |
| 08100074 | W_GreatSword_116 | 08100025 | G_Swd078 | 168 | Quarrel Hornsword II |
| 08100075 | W_GreatSword_117 | 08100025 | G_Swd078 | 169 | Feud Hornsword |
| 08100076 | W_GreatSword_118 | 08100000 | G_Swd001 | 227 | Icesteel Edge I |
| 08100077 | W_GreatSword_119 | 08100000 | G_Swd001 | 228 | Daora's Decimator |
| 08100078 | W_GreatSword_120 | 08100026 | G_Swd079 | 231 | Teostra Blade I |
| 08100079 | W_GreatSword_121 | 08100026 | G_Swd079 | 232 | King Teostra Blade |
| 0810007A | W_GreatSword_122 | 08100027 | G_Swd080 | 235 | Grand Shamshir I |
| 0810007B | W_GreatSword_123 | 08100027 | G_Swd080 | 236 | Foreboding Shamshir |
| 0810007C | W_GreatSword_124 | 08100028 | G_Swd081 | 214 | Demon Rod I |
| 0810007D | W_GreatSword_125 | 08100028 | G_Swd081 | 215 | Demon Rod II |
| 0810007E | W_GreatSword_126 | 08100028 | G_Swd081 | 216 | Great Demon Rod |
| 0810007F | W_GreatSword_127 | 0810001C | G_Swd067 | 173 | Hack Blade I |
| 08100080 | W_GreatSword_128 | 0810001C | G_Swd067 | 174 | Hack Blade II |
| 08100081 | W_GreatSword_129 | 0810001C | G_Swd067 | 175 | Jaggi Greatblade |
| 08100082 | W_GreatSword_130 | 0810002C | G_Swd086 | 274 | Rampage Cleaver IV |
| 08100083 | W_GreatSword_131 | 0810002C | G_Swd086 | 275 | Rampage Cleaver V |
| 08100084 | W_GreatSword_132 | 0810002E | G_Swd088 | 1 | Defender Great Sword I |
| 08100085 | W_GreatSword_133 | 0810002E | G_Swd088 | 2 | Champion Great Sword |
| 0810012C | W_GreatSword_300 | 0810002F | G_Swd100 | 12 | Kamura Warrior Cleaver |
| 0810012D | W_GreatSword_301 | 0810002F | G_Swd100 | 13 | Kamura Warrior Cleaver+ |
| 0810012E | W_GreatSword_302 | 0810002F | G_Swd100 | 14 | Fine Kamura Cleaver |
| 0810012F | W_GreatSword_303 | 08100011 | G_Swd056 | 20 | Abominable Snowblade |
| 08100130 | W_GreatSword_304 | 08100011 | G_Swd056 | 21 | Abominable Snowblade+ |
| 08100131 | W_GreatSword_305 | 08100011 | G_Swd056 | 22 | Abominable Frostblade |
| 08100132 | W_GreatSword_306 | 08100023 | G_Swd075 | 26 | Akanesasu+ |
| 08100133 | W_GreatSword_307 | 08100023 | G_Swd075 | 27 | Akanesasu Divider |
| 08100134 | W_GreatSword_308 | 08100023 | G_Swd075 | 28 | Akanesasu Divider+ |
| 08100135 | W_GreatSword_309 | 08100039 | G_Swd110 | 29 | Unknown |
| 08100139 | W_GreatSword_313 | 0810001E | G_Swd069 | 36 | Carapace Buster |
| 0810013A | W_GreatSword_314 | 0810001E | G_Swd069 | 37 | Carapace Buster+ |
| 0810013B | W_GreatSword_315 | 0810001E | G_Swd069 | 38 | Barroth Smasher |
| 0810013C | W_GreatSword_316 | 08100004 | G_Swd015 | 42 | Tigrex Great Sword+ |
| 0810013D | W_GreatSword_317 | 08100004 | G_Swd015 | 43 | Tigrex Supreme Sword |
| 0810013E | W_GreatSword_318 | 08100004 | G_Swd015 | 44 | Tigrex Supreme Sword+ |
| 0810013F | W_GreatSword_319 | 0810001F | G_Swd070 | 48 | Khezu Shock Blade+ |
| 08100140 | W_GreatSword_320 | 0810001F | G_Swd070 | 49 | Khezu Shock Full |
| 08100141 | W_GreatSword_321 | 0810001F | G_Swd070 | 50 | Khezu Shock Full+ |
| 08100142 | W_GreatSword_322 | 0810000C | G_Swd051 | 54 | Snapper Blade+ |
| 08100143 | W_GreatSword_323 | 0810000C | G_Swd051 | 55 | Blower's Blade |
| 08100144 | W_GreatSword_324 | 08100020 | G_Swd071 | 59 | Poison Serpentblade+ |
| 08100145 | W_GreatSword_325 | 08100020 | G_Swd071 | 60 | Snakesmaw |
| 08100146 | W_GreatSword_326 | 08100022 | G_Swd074 | 64 | Gloom of Night |
| 08100147 | W_GreatSword_327 | 08100022 | G_Swd074 | 65 | Gloom of Night+ |
| 08100148 | W_GreatSword_328 | 08100022 | G_Swd074 | 66 | Avidya Great Sword |
| 08100149 | W_GreatSword_329 | 0810000F | G_Swd054 | 71 | Illusory Frilled Blade+ |
| 0810014A | W_GreatSword_330 | 0810000F | G_Swd054 | 72 | Nightmare Frilled Blade |
| 0810014B | W_GreatSword_331 | 0810000F | G_Swd054 | 73 | Nightmare Frilled Blade+ |
| 0810014C | W_GreatSword_332 | 0810003B | G_Swd112 | 74 | Bloom Snow Blade |
| 0810014D | W_GreatSword_333 | 0810003B | G_Swd112 | 75 | Bloom Snow Blade+ |
| 0810014E | W_GreatSword_334 | 0810003B | G_Swd112 | 76 | Flicker Blizzard Blade |
| 0810014F | W_GreatSword_335 | 08100015 | G_Swd060 | 83 | Chrome Hell |
| 08100150 | W_GreatSword_336 | 08100015 | G_Swd060 | 84 | Chrome Hell+ |
| 08100151 | W_GreatSword_337 | 08100015 | G_Swd060 | 85 | Chrome Heaven |
| 08100152 | W_GreatSword_338 | 08100038 | G_Swd109 | 86 | Astalos Crashblade |
| 08100153 | W_GreatSword_339 | 08100038 | G_Swd109 | 87 | Astalos Crashblade+ |
| 08100154 | W_GreatSword_340 | 08100038 | G_Swd109 | 88 | Astalos Arcblade |
| 08100155 | W_GreatSword_341 | 08100017 | G_Swd062 | 92 | Inferno Goat |
| 08100156 | W_GreatSword_342 | 08100017 | G_Swd062 | 93 | Inferno Goat+ |
| 08100157 | W_GreatSword_343 | 08100017 | G_Swd062 | 94 | Blood Baph |
| 08100158 | W_GreatSword_344 | 0810000A | G_Swd030 | 98 | Datura Cleaver+ |
| 08100159 | W_GreatSword_345 | 0810000A | G_Swd030 | 99 | Datura Slasher |
| 0810015A | W_GreatSword_346 | 0810000A | G_Swd030 | 100 | Datura Slasher+ |
| 0810015B | W_GreatSword_347 | 08100003 | G_Swd011 | 104 | Glaciator |
| 0810015C | W_GreatSword_348 | 08100003 | G_Swd011 | 105 | Glaciator+ |
| 0810015D | W_GreatSword_349 | 08100003 | G_Swd011 | 106 | Blizzard Biter |
| 0810015E | W_GreatSword_350 | 0810003D | G_Swd114 | 107 | Sword of Winter Moon |
| 0810015F | W_GreatSword_351 | 0810003D | G_Swd114 | 108 | Sword of Winter Moon+ |
| 08100160 | W_GreatSword_352 | 0810003D | G_Swd114 | 109 | Vadel Frostedge |
| 08100161 | W_GreatSword_353 | 0810000D | G_Swd052 | 113 | Dawnmoon Cleaver |
| 08100162 | W_GreatSword_354 | 0810000D | G_Swd052 | 114 | Dawnmoon Cleaver+ |
| 08100163 | W_GreatSword_355 | 0810000D | G_Swd052 | 115 | Dawnmoon Hopebeam |
| 08100164 | W_GreatSword_356 | 0810000E | G_Swd053 | 119 | Tetranadon Cutter+ |
| 08100165 | W_GreatSword_357 | 0810000E | G_Swd053 | 120 | True Tetranadon Cutter |
| 08100166 | W_GreatSword_358 | 0810000E | G_Swd053 | 121 | True Tetranadon Cutter+ |
| 08100167 | W_GreatSword_359 | 08100009 | G_Swd028 | 128 | Great Wyvern Fang+ |
| 08100168 | W_GreatSword_360 | 08100009 | G_Swd028 | 129 | Wyvern Gnasher |
| 08100169 | W_GreatSword_361 | 08100009 | G_Swd028 | 130 | Wyvern Gnasher+ |
| 0810016A | W_GreatSword_362 | 08100031 | G_Swd102 | 131 | Red Pincer |
| 0810016B | W_GreatSword_363 | 08100031 | G_Swd102 | 132 | Red Pincer+ |
| 0810016C | W_GreatSword_364 | 08100031 | G_Swd102 | 133 | Great Pincer |
| 0810016D | W_GreatSword_365 | 08100032 | G_Swd103 | 134 | Ceanataur Blade |
| 0810016E | W_GreatSword_366 | 08100032 | G_Swd103 | 135 | Ceanataur Blade+ |
| 0810016F | W_GreatSword_367 | 08100032 | G_Swd103 | 136 | Killer's Scythe |
| 08100170 | W_GreatSword_368 | 08100007 | G_Swd026 | 139 | Blade of Talos+ |
| 08100171 | W_GreatSword_369 | 08100007 | G_Swd026 | 140 | Blade of Tartarus |
| 08100172 | W_GreatSword_370 | 08100007 | G_Swd026 | 141 | Blade of Tartarus+ |
| 08100173 | W_GreatSword_371 | 08100037 | G_Swd108 | 142 | Cheda Blade |
| 08100174 | W_GreatSword_372 | 08100037 | G_Swd108 | 143 | Cheda Blade+ |
| 08100175 | W_GreatSword_373 | 08100037 | G_Swd108 | 144 | Impudent Cheda |
| 08100176 | W_GreatSword_374 | 08100021 | G_Swd072 | 148 | Sieglinde+ |
| 08100177 | W_GreatSword_375 | 08100021 | G_Swd072 | 149 | High Sieglinde |
| 08100178 | W_GreatSword_376 | 08100021 | G_Swd072 | 150 | High Sieglinde+ |
| 08100179 | W_GreatSword_377 | 08100040 | G_Swd117 | 151 | Rosenbrett |
| 0810017A | W_GreatSword_378 | 08100040 | G_Swd117 | 152 | Rosenbrett+ |
| 0810017B | W_GreatSword_379 | 08100040 | G_Swd117 | 153 | Rosenkraft |
| 0810017C | W_GreatSword_380 | 0810002B | G_Swd085 | 158 | Terracutter+ |
| 0810017D | W_GreatSword_381 | 0810002B | G_Swd085 | 159 | Valtos Rapier |
| 0810017E | W_GreatSword_382 | 0810002B | G_Swd085 | 160 | Valtos Rapier+ |
| 0810017F | W_GreatSword_383 | 08100001 | G_Swd003 | 164 | Rathalos Firesword+ |
| 08100180 | W_GreatSword_384 | 08100001 | G_Swd003 | 165 | Rathalos Shriekedge |
| 08100181 | W_GreatSword_385 | 08100025 | G_Swd078 | 170 | Feud Hornsword+ |
| 08100182 | W_GreatSword_386 | 08100025 | G_Swd078 | 171 | Vendetta Hornsword |
| 08100183 | W_GreatSword_387 | 08100025 | G_Swd078 | 172 | Vendetta Hornsword+ |
| 08100184 | W_GreatSword_388 | 0810001C | G_Swd067 | 176 | Jaggi Greatblade+ |
| 08100185 | W_GreatSword_389 | 0810001C | G_Swd067 | 177 | Avallo Blade |
| 08100186 | W_GreatSword_390 | 08100002 | G_Swd005 | 181 | Gnashing Flammenzahn+ |
| 08100187 | W_GreatSword_391 | 08100002 | G_Swd005 | 182 | Lohenzahn |
| 08100188 | W_GreatSword_392 | 08100002 | G_Swd005 | 183 | Lohenzahn+ |
| 08100189 | W_GreatSword_393 | 08100024 | G_Swd076 | 187 | Despot's Blackstorm+ |
| 0810018A | W_GreatSword_394 | 08100024 | G_Swd076 | 188 | Oppressor's Forger |
| 0810018B | W_GreatSword_395 | 0810001D | G_Swd068 | 192 | Cataclysm Blade+ |
| 0810018C | W_GreatSword_396 | 0810001D | G_Swd068 | 193 | Aquatic Cataclysm |
| 0810018D | W_GreatSword_397 | 0810001D | G_Swd068 | 194 | Aquatic Cataclysm+ |
| 0810018E | W_GreatSword_398 | 0810003E | G_Swd115 | 195 | Golm Blade |
| 0810018F | W_GreatSword_399 | 0810003E | G_Swd115 | 196 | Golm Blade+ |
| 08100190 | W_GreatSword_400 | 0810003E | G_Swd115 | 197 | Great Gorgigas |
| 08100191 | W_GreatSword_401 | 0810001B | G_Swd066 | 201 | Lagombi Charlotte+ |
| 08100192 | W_GreatSword_402 | 0810001B | G_Swd066 | 202 | Lagombi Decider |
| 08100193 | W_GreatSword_403 | 08100010 | G_Swd055 | 206 | Sinister Shadowblade+ |
| 08100194 | W_GreatSword_404 | 08100010 | G_Swd055 | 207 | Mighty Soulquencher |
| 08100195 | W_GreatSword_405 | 0810003A | G_Swd111 | 208 | Azure Blaze Great Sword |
| 08100196 | W_GreatSword_406 | 08100028 | G_Swd081 | 217 | Great Demon Rod+ |
| 08100197 | W_GreatSword_407 | 08100028 | G_Swd081 | 218 | Great Demon Hot Rod |
| 08100198 | W_GreatSword_408 | 08100012 | G_Swd057 | 223 | Skysplit Hurricane |
| 0810019A | W_GreatSword_410 | 08100013 | G_Swd058 | 226 | Skysplit Thunderstorm |
| 0810019C | W_GreatSword_412 | 08100000 | G_Swd001 | 229 | Daora's Decimator+ |
| 0810019D | W_GreatSword_413 | 08100000 | G_Swd001 | 230 | Daora's Tughril Beg |
| 0810019E | W_GreatSword_414 | 08100026 | G_Swd079 | 233 | King Teostra Blade+ |
| 0810019F | W_GreatSword_415 | 08100026 | G_Swd079 | 234 | Teostra del Sol |
| 081001A0 | W_GreatSword_416 | 08100027 | G_Swd080 | 237 | Foreboding Shamshir+ |
| 081001A1 | W_GreatSword_417 | 08100027 | G_Swd080 | 238 | Dreaded Shamshir |
| 081001A2 | W_GreatSword_418 | 0810002A | G_Swd084 | 241 | Crimson Vastwing |
| 081001A3 | W_GreatSword_419 | 08100035 | G_Swd106 | 209 | Schattenstolz |
| 081001A4 | W_GreatSword_420 | 08100035 | G_Swd106 | 210 | Schattenstolz+ |
| 081001A5 | W_GreatSword_421 | 08100035 | G_Swd106 | 211 | Verhängnisstolz |
| 081001A6 | W_GreatSword_422 | 08100036 | G_Swd107 | 212 | L'Apothéose |
| 081001A7 | W_GreatSword_423 | 08100036 | G_Swd107 | 213 | L'Origine |
| 081001A8 | W_GreatSword_424 | 0810003F | G_Swd116 | 242 | Abyssal Eruption |
| 081001A9 | W_GreatSword_425 | 08100033 | G_Swd104 | 219 | Demonlord Goldrod |
| 081001AA | W_GreatSword_426 | 08100019 | G_Swd064 | 246 | Roguish Deathcap+ |
| 081001AB | W_GreatSword_427 | 08100019 | G_Swd064 | 247 | Lordly Deathcap |
| 081001AC | W_GreatSword_428 | 08100029 | G_Swd083 | 251 | Soporific Shellblade+ |
| 081001AD | W_GreatSword_429 | 08100029 | G_Swd083 | 252 | Dreamdiver |
| 081001AE | W_GreatSword_430 | 08100018 | G_Swd063 | 256 | Freezer Speartuna+ |
| 081001AF | W_GreatSword_431 | 08100018 | G_Swd063 | 257 | Xiphias Gladius |
| 081001B0 | W_GreatSword_432 | 0810002D | G_Swd087 | 261 | Dragondance Parasol |
| 081001B1 | W_GreatSword_433 | 0810002D | G_Swd087 | 262 | Dragondance Parasol+ |
| 081001B2 | W_GreatSword_434 | 0810001A | G_Swd065 | 266 | Cat's Curse+ |
| 081001B3 | W_GreatSword_435 | 0810001A | G_Swd065 | 267 | Cat's King |
| 081001B4 | W_GreatSword_436 | 08100042 | G_Swd119 | 268 | Royal Order's Great Sword |
| 081001B6 | W_GreatSword_438 | 08100042 | G_Swd119 | 269 | Royal Order's Great Sword+ |
| 081001B7 | W_GreatSword_439 | 08100043 | G_Swd120 | 270 | Antique Machina GS |
| 081001B8 | W_GreatSword_440 | 0810003C | G_Swd113 | 15 | Duke's Claymore |
| 081001B9 | W_GreatSword_441 | 0810003C | G_Swd113 | 16 | Decapitator Schneiden |
| 081001BA | W_GreatSword_442 | 08100041 | G_Swd118 | 154 | Unknown |
| 081001BB | W_GreatSword_443 | 08100030 | G_Swd101 | 166 | Rathalos Gleamsword |
| 081001BD | W_GreatSword_445 | 08100034 | G_Swd105 | 67 | Merak's Asterism |
| 081001C7 | W_GreatSword_455 | 0810002E | G_Swd088 | 3 | Champion Great Sword II |
| 081001C8 | W_GreatSword_456 | 0810002E | G_Swd088 | 4 | Champion Great Sword III |
| 081001C9 | W_GreatSword_457 | 0810002E | G_Swd088 | 5 | Guardian Great Sword |
| 081001CD | W_GreatSword_461 | 08100044 | G_Swd121 | 290 | Unknown |

# Sword & Shield
| Weapon ID | Enum Name | Model ID | Model Name | Sort ID | Weapon Name |
| --- | --- | --- | --- | --- | --- |
| 08200000 | W_ShortSword_000 | 08200005 | S_Swd018 | 74 | Hunter's Knife I |
| 08200001 | W_ShortSword_001 | 08200005 | S_Swd018 | 75 | Hunter's Knife II |
| 08200002 | W_ShortSword_002 | 08200005 | S_Swd018 | 76 | Fighter Sword |
| 08200003 | W_ShortSword_003 | 08200012 | S_Swd058 | 65 | Frost Edge I |
| 08200004 | W_ShortSword_004 | 08200012 | S_Swd058 | 66 | Frost Edge II |
| 08200005 | W_ShortSword_005 | 08200012 | S_Swd058 | 67 | Hi Frost Edge |
| 08200006 | W_ShortSword_006 | 08200006 | S_Swd019 | 77 | Iron Beater I |
| 08200007 | W_ShortSword_007 | 08200006 | S_Swd019 | 78 | Iron Beater II |
| 08200008 | W_ShortSword_008 | 08200006 | S_Swd019 | 79 | Smithy's Pride |
| 08200009 | W_ShortSword_009 | 08200013 | S_Swd059 | 268 | Ninja Sword I |
| 0820000A | W_ShortSword_010 | 08200013 | S_Swd059 | 269 | Hi Ninja Sword |
| 0820000B | W_ShortSword_011 | 08200014 | S_Swd060 | 88 | Odyssey Blade I |
| 0820000C | W_ShortSword_012 | 08200014 | S_Swd060 | 89 | Odyssey Blade II |
| 0820000D | W_ShortSword_013 | 08200014 | S_Swd060 | 90 | Master Odyssey |
| 0820000E | W_ShortSword_014 | 08200007 | S_Swd021 | 129 | Bone Kukri I |
| 0820000F | W_ShortSword_015 | 08200007 | S_Swd021 | 130 | Bone Kukri II |
| 08200010 | W_ShortSword_016 | 08200007 | S_Swd021 | 131 | Chief Kukri |
| 08200011 | W_ShortSword_017 | 08200008 | S_Swd022 | 132 | Bone Barong I |
| 08200012 | W_ShortSword_018 | 08200008 | S_Swd022 | 133 | Bone Barong II |
| 08200013 | W_ShortSword_019 | 08200008 | S_Swd022 | 134 | Grand Barong |
| 08200014 | W_ShortSword_020 | 08200015 | S_Swd061 | 152 | Bone Tabar I |
| 08200015 | W_ShortSword_021 | 08200015 | S_Swd061 | 153 | Bone Tabar II |
| 08200016 | W_ShortSword_022 | 08200015 | S_Swd061 | 154 | Ragdos Tabar |
| 08200017 | W_ShortSword_023 | 0820000A | S_Swd050 | 6 | Kamura Sword I |
| 08200018 | W_ShortSword_024 | 0820000A | S_Swd050 | 7 | Kamura Sword II |
| 08200019 | W_ShortSword_025 | 0820000A | S_Swd050 | 8 | Kamura Sword III |
| 0820001A | W_ShortSword_026 | 0820000A | S_Swd050 | 9 | Kamura Sword IV |
| 0820001B | W_ShortSword_027 | 0820000A | S_Swd050 | 10 | Kamura Sword V |
| 0820001C | W_ShortSword_028 | 0820000A | S_Swd050 | 11 | Kamura Ninja Sword |
| 0820001D | W_ShortSword_029 | 0820002E | S_Swd089 | 275 | Rampage Sword I |
| 0820001E | W_ShortSword_030 | 0820002E | S_Swd089 | 276 | Rampage Sword II |
| 0820001F | W_ShortSword_031 | 0820002E | S_Swd089 | 277 | Rampage Sword III |
| 08200020 | W_ShortSword_032 | 0820002E | S_Swd089 | 280 | Rampage Sword S |
| 08200021 | W_ShortSword_033 | 08200016 | S_Swd063 | 263 | Catspaw I |
| 08200022 | W_ShortSword_034 | 08200016 | S_Swd063 | 264 | Catspaw II |
| 08200023 | W_ShortSword_035 | 08200016 | S_Swd063 | 265 | Catburglar |
| 08200024 | W_ShortSword_036 | 0820002D | S_Swd088 | 258 | Sleepy Shellsword I |
| 08200025 | W_ShortSword_037 | 0820002D | S_Swd088 | 259 | Sleepy Shellsword II |
| 08200026 | W_ShortSword_038 | 0820002D | S_Swd088 | 260 | Waking Nightmare |
| 08200027 | W_ShortSword_039 | 0820000B | S_Swd051 | 188 | Izuchi Sickle I |
| 08200028 | W_ShortSword_040 | 0820000B | S_Swd051 | 189 | Izuchi Sickle II |
| 08200029 | W_ShortSword_041 | 0820000B | S_Swd051 | 190 | Snapper Sickle |
| 0820002A | W_ShortSword_042 | 0820000C | S_Swd052 | 112 | Cunning Riposte I |
| 0820002B | W_ShortSword_043 | 0820000C | S_Swd052 | 113 | Cunning Riposte II |
| 0820002C | W_ShortSword_044 | 0820000C | S_Swd052 | 114 | Guard Breaker |
| 0820002D | W_ShortSword_045 | 0820000D | S_Swd053 | 31 | Exorcising Sword I |
| 0820002E | W_ShortSword_046 | 0820000D | S_Swd053 | 32 | Exorcising Sword II |
| 0820002F | W_ShortSword_047 | 0820000D | S_Swd053 | 33 | Shaucha Pureblade |
| 08200030 | W_ShortSword_048 | 0820000E | S_Swd054 | 222 | Sinister Sword I |
| 08200031 | W_ShortSword_049 | 0820000E | S_Swd054 | 223 | Sinister Sword II |
| 08200032 | W_ShortSword_050 | 0820000E | S_Swd054 | 224 | Sinister Shadekeeper |
| 08200033 | W_ShortSword_051 | 0820000F | S_Swd055 | 182 | Mincing Blade I |
| 08200034 | W_ShortSword_052 | 0820000F | S_Swd055 | 183 | Mincing Blade II |
| 08200035 | W_ShortSword_053 | 0820000F | S_Swd055 | 184 | Chef's Knife |
| 08200036 | W_ShortSword_054 | 08200010 | S_Swd056 | 239 | Azure Elder Sword I |
| 08200037 | W_ShortSword_055 | 08200010 | S_Swd056 | 240 | Azure Elder Sword II |
| 08200038 | W_ShortSword_056 | 08200010 | S_Swd056 | 241 | Abyssal Gale Shredder |
| 08200039 | W_ShortSword_057 | 08200011 | S_Swd057 | 243 | Thunderbolt Sword I |
| 0820003A | W_ShortSword_058 | 08200011 | S_Swd057 | 244 | Abyssal Storm Shredder |
| 0820003B | W_ShortSword_059 | 0820002C | S_Swd087 | 254 | Redwing Swiftblade I |
| 0820003C | W_ShortSword_060 | 0820002C | S_Swd087 | 255 | Vermilion Orgul |
| 0820003D | W_ShortSword_061 | 08200017 | S_Swd064 | 173 | Brash Buddies I |
| 0820003E | W_ShortSword_062 | 08200017 | S_Swd064 | 174 | Brash Buddies II |
| 0820003F | W_ShortSword_063 | 08200017 | S_Swd064 | 175 | Cocky Comrades |
| 08200040 | W_ShortSword_064 | 08200018 | S_Swd065 | 198 | Secta Nulo I |
| 08200041 | W_ShortSword_065 | 08200018 | S_Swd065 | 199 | Secta Unu |
| 08200042 | W_ShortSword_066 | 0820001C | S_Swd069 | 217 | Secta Nulo Red I |
| 08200043 | W_ShortSword_067 | 0820001C | S_Swd069 | 218 | Secta Nulo Red II |
| 08200044 | W_ShortSword_068 | 0820001C | S_Swd069 | 219 | Secta Unu Red |
| 08200045 | W_ShortSword_069 | 0820001A | S_Swd067 | 213 | Secta Nulo Yellow I |
| 08200046 | W_ShortSword_070 | 0820001A | S_Swd067 | 214 | Secta Unu Yellow |
| 08200047 | W_ShortSword_071 | 0820001B | S_Swd068 | 200 | Secta Nulo White I |
| 08200048 | W_ShortSword_072 | 0820001B | S_Swd068 | 201 | Secta Unu White |
| 08200049 | W_ShortSword_073 | 08200019 | S_Swd066 | 209 | Secta Nulo Green I |
| 0820004A | W_ShortSword_074 | 08200019 | S_Swd066 | 210 | Secta Unu Green |
| 0820004B | W_ShortSword_075 | 0820001D | S_Swd070 | 204 | Secta Nulo Black I |
| 0820004C | W_ShortSword_076 | 0820001D | S_Swd070 | 205 | Secta Nulo Black II |
| 0820004D | W_ShortSword_077 | 0820001D | S_Swd070 | 206 | Secta Unu Black |
| 0820004E | W_ShortSword_078 | 0820001E | S_Swd071 | 124 | Hypnos Knife I |
| 0820004F | W_ShortSword_079 | 0820001E | S_Swd071 | 125 | Hypnos Knife II |
| 08200050 | W_ShortSword_080 | 0820001E | S_Swd071 | 126 | Morpheus Knife |
| 08200051 | W_ShortSword_081 | 0820001F | S_Swd072 | 83 | Soldier's Dagger I |
| 08200052 | W_ShortSword_082 | 0820001F | S_Swd072 | 84 | Soldier's Dagger II |
| 08200053 | W_ShortSword_083 | 0820001F | S_Swd072 | 85 | Commander's Dagger |
| 08200054 | W_ShortSword_084 | 08200020 | S_Swd073 | 45 | Dirty Baron I |
| 08200055 | W_ShortSword_085 | 08200020 | S_Swd073 | 46 | Dirty Baron II |
| 08200056 | W_ShortSword_086 | 08200020 | S_Swd073 | 47 | Dirty Marquis |
| 08200057 | W_ShortSword_087 | 08200021 | S_Swd074 | 50 | Royal Claw I |
| 08200058 | W_ShortSword_088 | 08200021 | S_Swd074 | 51 | Royal Claw II |
| 08200059 | W_ShortSword_089 | 08200021 | S_Swd074 | 52 | Royal Ludroth Claw |
| 0820005A | W_ShortSword_090 | 08200022 | S_Swd075 | 161 | Carapace Mace I |
| 0820005B | W_ShortSword_091 | 08200022 | S_Swd075 | 162 | Carapace Mace II |
| 0820005C | W_ShortSword_092 | 08200022 | S_Swd075 | 163 | Barroth Club |
| 0820005D | W_ShortSword_093 | 08200023 | S_Swd076 | 118 | Khezu Razor I |
| 0820005E | W_ShortSword_094 | 08200023 | S_Swd076 | 119 | Khezu Razor II |
| 0820005F | W_ShortSword_095 | 08200023 | S_Swd076 | 120 | Painful Razor |
| 08200060 | W_ShortSword_096 | 08200024 | S_Swd077 | 193 | Lava Pick I |
| 08200061 | W_ShortSword_097 | 08200024 | S_Swd077 | 194 | Lava Pick II |
| 08200062 | W_ShortSword_098 | 08200024 | S_Swd077 | 195 | Burly Beak |
| 08200063 | W_ShortSword_099 | 08200009 | S_Swd030 | 94 | Pukei Sword I |
| 08200064 | W_ShortSword_100 | 08200009 | S_Swd030 | 95 | Pukei Sword II |
| 08200065 | W_ShortSword_101 | 08200009 | S_Swd030 | 96 | Venomedge |
| 08200066 | W_ShortSword_102 | 08200001 | S_Swd003 | 141 | Princess Rapier I |
| 08200067 | W_ShortSword_103 | 08200001 | S_Swd003 | 142 | Princess Rapier II |
| 08200068 | W_ShortSword_104 | 08200001 | S_Swd003 | 143 | Queen Rapier |
| 08200069 | W_ShortSword_105 | 08200025 | S_Swd078 | 106 | Icicle Spike I |
| 0820006A | W_ShortSword_106 | 08200025 | S_Swd078 | 107 | Icicle Spike II |
| 0820006B | W_ShortSword_107 | 08200025 | S_Swd078 | 108 | Nardebosche |
| 0820006C | W_ShortSword_108 | 08200002 | S_Swd006 | 176 | Flammensucher I |
| 0820006D | W_ShortSword_109 | 08200002 | S_Swd006 | 177 | Flammensucher II |
| 0820006E | W_ShortSword_110 | 08200002 | S_Swd006 | 178 | Gnashing Flammensucher |
| 0820006F | W_ShortSword_111 | 08200004 | S_Swd014 | 17 | Hidden Edge I |
| 08200070 | W_ShortSword_112 | 08200004 | S_Swd014 | 18 | Hidden Edge II |
| 08200071 | W_ShortSword_113 | 08200004 | S_Swd014 | 19 | Flash in the Night |
| 08200072 | W_ShortSword_114 | 08200026 | S_Swd080 | 24 | Hana no Nagoriwo I |
| 08200073 | W_ShortSword_115 | 08200026 | S_Swd080 | 25 | Hana no Nagoriwo II |
| 08200074 | W_ShortSword_116 | 08200026 | S_Swd080 | 26 | Kurenawi Ougi |
| 08200075 | W_ShortSword_117 | 08200027 | S_Swd081 | 100 | Djinn I |
| 08200076 | W_ShortSword_118 | 08200027 | S_Swd081 | 101 | Djinn II |
| 08200077 | W_ShortSword_119 | 08200027 | S_Swd081 | 102 | Blazing Falchion |
| 08200078 | W_ShortSword_120 | 08200028 | S_Swd082 | 40 | Usurper's Firebolt I |
| 08200079 | W_ShortSword_121 | 08200028 | S_Swd082 | 41 | Usurper's Firebolt II |
| 0820007A | W_ShortSword_122 | 08200028 | S_Swd082 | 42 | Despot's Crookbolt |
| 0820007B | W_ShortSword_123 | 08200003 | S_Swd010 | 59 | Rex Talon I |
| 0820007C | W_ShortSword_124 | 08200003 | S_Swd010 | 60 | Rex Talon II |
| 0820007D | W_ShortSword_125 | 08200003 | S_Swd010 | 61 | Tigrex Sword |
| 0820007E | W_ShortSword_126 | 08200029 | S_Swd084 | 167 | Studded Club I |
| 0820007F | W_ShortSword_127 | 08200029 | S_Swd084 | 168 | Studded Club II |
| 08200080 | W_ShortSword_128 | 08200029 | S_Swd084 | 169 | Spiked Bat |
| 08200081 | W_ShortSword_129 | 0820002A | S_Swd085 | 246 | Icesteel Dagger I |
| 08200082 | W_ShortSword_130 | 0820002A | S_Swd085 | 247 | Daora's Razor |
| 08200083 | W_ShortSword_131 | 08200000 | S_Swd001 | 250 | Teostra's Spada I |
| 08200084 | W_ShortSword_132 | 08200000 | S_Swd001 | 251 | Teostra's Emblem |
| 08200085 | W_ShortSword_133 | 0820002B | S_Swd086 | 233 | Rajang Club I |
| 08200086 | W_ShortSword_134 | 0820002B | S_Swd086 | 234 | Rajang Club II |
| 08200087 | W_ShortSword_135 | 0820002B | S_Swd086 | 235 | Banned Rajang Club |
| 08200088 | W_ShortSword_136 | 0820002E | S_Swd089 | 278 | Rampage Sword IV |
| 08200089 | W_ShortSword_137 | 0820002E | S_Swd089 | 279 | Rampage Sword V |
| 0820008A | W_ShortSword_138 | 08200030 | S_Swd091 | 1 | Defender Sword I |
| 0820008B | W_ShortSword_139 | 08200030 | S_Swd091 | 2 | Champion Sword |
| 0820012C | W_ShortSword_300 | 08200031 | S_Swd100 | 12 | Kamura Warrior Sword |
| 0820012D | W_ShortSword_301 | 08200031 | S_Swd100 | 13 | Kamura Warrior Sword+ |
| 0820012E | W_ShortSword_302 | 08200031 | S_Swd100 | 14 | Fine Kamura Sword |
| 0820012F | W_ShortSword_303 | 08200004 | S_Swd014 | 20 | Nightbloom |
| 08200130 | W_ShortSword_304 | 08200004 | S_Swd014 | 21 | Nightbloom+ |
| 08200131 | W_ShortSword_305 | 08200004 | S_Swd014 | 22 | Avidya Edge |
| 08200132 | W_ShortSword_306 | 08200026 | S_Swd080 | 27 | Kurenawi Ougi+ |
| 08200133 | W_ShortSword_307 | 08200026 | S_Swd080 | 28 | Kurenawi Kunpuu |
| 08200134 | W_ShortSword_308 | 08200026 | S_Swd080 | 29 | Kurenawi Kunpuu+ |
| 08200135 | W_ShortSword_309 | 0820003B | S_Swd110 | 30 | Unknown |
| 08200136 | W_ShortSword_310 | 0820000D | S_Swd053 | 34 | Crown of the Protector |
| 08200137 | W_ShortSword_311 | 0820000D | S_Swd053 | 35 | Crown of the Protector+ |
| 08200138 | W_ShortSword_312 | 0820000D | S_Swd053 | 36 | Heavenly King's Sword |
| 08200139 | W_ShortSword_313 | 0820003D | S_Swd112 | 37 | Shaucha Gloryblade |
| 0820013A | W_ShortSword_314 | 0820003D | S_Swd112 | 38 | Shaucha Gloryblade+ |
| 0820013B | W_ShortSword_315 | 0820003D | S_Swd112 | 39 | Shaucha Divine Gloryblade |
| 0820013C | W_ShortSword_316 | 08200028 | S_Swd082 | 43 | Despot's Crookbolt+ |
| 0820013D | W_ShortSword_317 | 08200028 | S_Swd082 | 44 | Oppressor's Bounty |
| 0820013E | W_ShortSword_318 | 08200020 | S_Swd073 | 48 | Dirty Marquis+ |
| 0820013F | W_ShortSword_319 | 08200020 | S_Swd073 | 49 | Dirty Graf |
| 08200140 | W_ShortSword_320 | 08200021 | S_Swd074 | 53 | Royal Ludroth Claw+ |
| 08200141 | W_ShortSword_321 | 08200021 | S_Swd074 | 54 | Royal Waterclaw |
| 08200142 | W_ShortSword_322 | 08200021 | S_Swd074 | 55 | Royal Waterclaw+ |
| 08200143 | W_ShortSword_323 | 08200040 | S_Swd115 | 56 | Golm Sword |
| 08200144 | W_ShortSword_324 | 08200040 | S_Swd115 | 57 | Golm Sword+ |
| 08200145 | W_ShortSword_325 | 08200040 | S_Swd115 | 58 | Giant's Sword "Goltsneit" |
| 08200146 | W_ShortSword_326 | 08200003 | S_Swd010 | 62 | Tigrex Sword+ |
| 08200147 | W_ShortSword_327 | 08200003 | S_Swd010 | 63 | Great Tigrex Sword |
| 08200148 | W_ShortSword_328 | 08200003 | S_Swd010 | 64 | Great Tigrex Sword+ |
| 08200149 | W_ShortSword_329 | 08200012 | S_Swd058 | 68 | Crystallized Edge |
| 0820014A | W_ShortSword_330 | 08200012 | S_Swd058 | 69 | Crystallized Edge+ |
| 0820014B | W_ShortSword_331 | 08200012 | S_Swd058 | 70 | Permafrost Edge |
| 0820014C | W_ShortSword_332 | 0820003F | S_Swd114 | 71 | Frostmoon Hatchet |
| 0820014D | W_ShortSword_333 | 0820003F | S_Swd114 | 72 | Frostmoon Hatchet+ |
| 0820014E | W_ShortSword_334 | 0820003F | S_Swd114 | 73 | Winter's Feast Hatchet |
| 08200152 | W_ShortSword_338 | 0820003A | S_Swd109 | 80 | Sarganas Rapier |
| 08200153 | W_ShortSword_339 | 0820003A | S_Swd109 | 81 | Sarganas Rapier+ |
| 08200154 | W_ShortSword_340 | 0820003A | S_Swd109 | 82 | Astalos Rapier |
| 08200155 | W_ShortSword_341 | 0820003E | S_Swd113 | 15 | Duke's Baselard |
| 08200156 | W_ShortSword_342 | 0820003E | S_Swd113 | 16 | Bloodlust Blade |
| 08200157 | W_ShortSword_343 | 0820001F | S_Swd072 | 86 | Commander's Dagger+ |
| 08200158 | W_ShortSword_344 | 0820001F | S_Swd072 | 87 | Elite Dagger |
| 08200159 | W_ShortSword_345 | 08200014 | S_Swd060 | 91 | Oresteia |
| 0820015A | W_ShortSword_346 | 08200014 | S_Swd060 | 92 | Oresteia+ |
| 0820015B | W_ShortSword_347 | 08200014 | S_Swd060 | 93 | Agamemnon |
| 0820015C | W_ShortSword_348 | 08200009 | S_Swd030 | 97 | Venomedge+ |
| 0820015D | W_ShortSword_349 | 08200009 | S_Swd030 | 98 | Datura Splitter |
| 0820015E | W_ShortSword_350 | 08200009 | S_Swd030 | 99 | Datura Splitter+ |
| 0820015F | W_ShortSword_351 | 08200027 | S_Swd081 | 103 | Blazing Falchion+ |
| 08200160 | W_ShortSword_352 | 08200027 | S_Swd081 | 104 | Enspirited Ifrit |
| 08200161 | W_ShortSword_353 | 08200025 | S_Swd078 | 109 | Nardeglacon |
| 08200162 | W_ShortSword_354 | 08200025 | S_Swd078 | 110 | Nardeglacon+ |
| 08200163 | W_ShortSword_355 | 08200025 | S_Swd078 | 111 | Never Event |
| 08200164 | W_ShortSword_356 | 0820000C | S_Swd052 | 115 | Guard Breaker+ |
| 08200165 | W_ShortSword_357 | 0820000C | S_Swd052 | 116 | True Guard Breaker |
| 08200166 | W_ShortSword_358 | 0820000C | S_Swd052 | 117 | True Guard Breaker+ |
| 08200167 | W_ShortSword_359 | 08200023 | S_Swd076 | 121 | Painful Razor+ |
| 08200168 | W_ShortSword_360 | 08200023 | S_Swd076 | 122 | Dread Razor |
| 08200169 | W_ShortSword_361 | 08200023 | S_Swd076 | 123 | Dread Razor+ |
| 0820016A | W_ShortSword_362 | 0820001E | S_Swd071 | 127 | Morpheus Knife+ |
| 0820016B | W_ShortSword_363 | 0820001E | S_Swd071 | 128 | Karmanight |
| 0820016C | W_ShortSword_364 | 08200008 | S_Swd022 | 135 | Grand Barong+ |
| 0820016D | W_ShortSword_365 | 08200008 | S_Swd022 | 136 | Barong Kutot |
| 0820016E | W_ShortSword_366 | 08200008 | S_Swd022 | 137 | Barong Kutot+ |
| 0820016F | W_ShortSword_367 | 08200034 | S_Swd103 | 138 | Dual Carapace |
| 08200170 | W_ShortSword_368 | 08200034 | S_Swd103 | 139 | Dual Carapace+ |
| 08200171 | W_ShortSword_369 | 08200034 | S_Swd103 | 140 | Dual Scissors |
| 08200172 | W_ShortSword_370 | 08200001 | S_Swd003 | 144 | Queen Rapier+ |
| 08200173 | W_ShortSword_371 | 08200001 | S_Swd003 | 145 | Empress Rapier |
| 08200174 | W_ShortSword_372 | 08200001 | S_Swd003 | 146 | Empress Rapier+ |
| 08200175 | W_ShortSword_373 | 08200042 | S_Swd117 | 148 | Rosenmesser |
| 08200176 | W_ShortSword_374 | 08200042 | S_Swd117 | 149 | Rosenmesser+ |
| 08200177 | W_ShortSword_375 | 08200042 | S_Swd117 | 150 | Rosengedien |
| 08200178 | W_ShortSword_376 | 08200015 | S_Swd061 | 155 | Ragdos Tabar+ |
| 08200179 | W_ShortSword_377 | 08200015 | S_Swd061 | 156 | Bonebreaker Tabar |
| 0820017A | W_ShortSword_378 | 08200015 | S_Swd061 | 157 | Bonebreaker Tabar+ |
| 0820017B | W_ShortSword_379 | 08200039 | S_Swd108 | 158 | Naab Sword |
| 0820017C | W_ShortSword_380 | 08200039 | S_Swd108 | 159 | Naab Sword+ |
| 0820017D | W_ShortSword_381 | 08200039 | S_Swd108 | 160 | Feral Fangs |
| 0820017E | W_ShortSword_382 | 08200022 | S_Swd075 | 164 | Barrotherang |
| 0820017F | W_ShortSword_383 | 08200022 | S_Swd075 | 165 | Barrotherang+ |
| 08200180 | W_ShortSword_384 | 08200022 | S_Swd075 | 166 | Pneumatic Drillblade |
| 08200181 | W_ShortSword_385 | 08200029 | S_Swd084 | 170 | Spiked Bat+ |
| 08200182 | W_ShortSword_386 | 08200029 | S_Swd084 | 171 | Barbarian Terror |
| 08200183 | W_ShortSword_387 | 08200029 | S_Swd084 | 172 | Barbarian Terror+ |
| 08200184 | W_ShortSword_388 | 08200002 | S_Swd006 | 179 | Gnashing Flammensucher+ |
| 08200185 | W_ShortSword_389 | 08200002 | S_Swd006 | 180 | Lohensieger |
| 08200186 | W_ShortSword_390 | 08200002 | S_Swd006 | 181 | Lohensieger+ |
| 08200187 | W_ShortSword_391 | 0820000F | S_Swd055 | 185 | Chef's Best Knife |
| 08200188 | W_ShortSword_392 | 0820000F | S_Swd055 | 186 | Chef's Best Knife+ |
| 08200189 | W_ShortSword_393 | 0820000F | S_Swd055 | 187 | Chef's Ultimate Knife |
| 0820018A | W_ShortSword_394 | 0820000B | S_Swd051 | 191 | Snapper Sickle+ |
| 0820018B | W_ShortSword_395 | 0820000B | S_Swd051 | 192 | Blower's Scythes |
| 0820018C | W_ShortSword_396 | 08200024 | S_Swd077 | 196 | Burly Beak+ |
| 0820018D | W_ShortSword_397 | 08200024 | S_Swd077 | 197 | Bruising Beak |
| 0820018E | W_ShortSword_398 | 0820001B | S_Swd068 | 202 | Secta Du White |
| 0820018F | W_ShortSword_399 | 0820001B | S_Swd068 | 203 | Secta Tre White |
| 08200190 | W_ShortSword_400 | 0820001D | S_Swd070 | 207 | Secta Du Black |
| 08200191 | W_ShortSword_401 | 0820001D | S_Swd070 | 208 | Secta Tre Black |
| 08200192 | W_ShortSword_402 | 08200019 | S_Swd066 | 211 | Secta Du Green |
| 08200193 | W_ShortSword_403 | 08200019 | S_Swd066 | 212 | Secta Tre Green |
| 08200194 | W_ShortSword_404 | 0820001A | S_Swd067 | 215 | Secta Du Yellow |
| 08200195 | W_ShortSword_405 | 0820001A | S_Swd067 | 216 | Secta Tre Yellow |
| 08200196 | W_ShortSword_406 | 0820001C | S_Swd069 | 220 | Secta Du Red |
| 08200197 | W_ShortSword_407 | 0820001C | S_Swd069 | 221 | Secta Tre Red |
| 08200198 | W_ShortSword_408 | 0820000E | S_Swd054 | 225 | Sinister Shadekeeper+ |
| 08200199 | W_ShortSword_409 | 0820000E | S_Swd054 | 226 | Tormented Shadekeeper |
| 0820019A | W_ShortSword_410 | 0820003C | S_Swd111 | 227 | Spirit Stealer |
| 0820019B | W_ShortSword_411 | 0820002B | S_Swd086 | 236 | Banned Rajang Club+ |
| 0820019C | W_ShortSword_412 | 0820002B | S_Swd086 | 237 | Cursed Rajang Club |
| 0820019D | W_ShortSword_413 | 08200010 | S_Swd056 | 242 | Windchaser |
| 0820019F | W_ShortSword_415 | 08200011 | S_Swd057 | 245 | Atomic Mind |
| 082001A1 | W_ShortSword_417 | 0820002A | S_Swd085 | 248 | Daora's Razor+ |
| 082001A2 | W_ShortSword_418 | 0820002A | S_Swd085 | 249 | Daora's Maelstrom |
| 082001A3 | W_ShortSword_419 | 08200000 | S_Swd001 | 252 | Teostra's Emblem+ |
| 082001A4 | W_ShortSword_420 | 08200000 | S_Swd001 | 253 | Teostra's Medal |
| 082001A5 | W_ShortSword_421 | 0820002C | S_Swd087 | 256 | Gates of Heaven |
| 082001A6 | W_ShortSword_422 | 08200037 | S_Swd106 | 228 | Sucher-Ankh |
| 082001A7 | W_ShortSword_423 | 08200037 | S_Swd106 | 229 | Sucher-Ankh+ |
| 082001A8 | W_ShortSword_424 | 08200037 | S_Swd106 | 230 | Sieger-Ankh |
| 082001A9 | W_ShortSword_425 | 08200038 | S_Swd107 | 231 | Le Détecteur |
| 082001AA | W_ShortSword_426 | 08200038 | S_Swd107 | 232 | Le Limier |
| 082001AB | W_ShortSword_427 | 08200041 | S_Swd116 | 257 | Abyssal Sunburst |
| 082001AC | W_ShortSword_428 | 08200035 | S_Swd104 | 238 | Demonlord Bludgeon |
| 082001AD | W_ShortSword_429 | 0820002D | S_Swd088 | 261 | Waking Nightmare+ |
| 082001AE | W_ShortSword_430 | 0820002D | S_Swd088 | 262 | Dreamwaver |
| 082001AF | W_ShortSword_431 | 08200016 | S_Swd063 | 266 | Catburglar+ |
| 082001B0 | W_ShortSword_432 | 08200016 | S_Swd063 | 267 | Catlike Tread |
| 082001B1 | W_ShortSword_433 | 08200013 | S_Swd059 | 270 | Hi Ninja Sword+ |
| 082001B2 | W_ShortSword_434 | 08200013 | S_Swd059 | 271 | Ninja Master Sword |
| 082001B3 | W_ShortSword_435 | 08200044 | S_Swd119 | 272 | Royal Order's Sword |
| 082001B5 | W_ShortSword_437 | 08200044 | S_Swd119 | 273 | Royal Order's Sword+ |
| 082001B6 | W_ShortSword_438 | 08200045 | S_Swd120 | 274 | Antique Machina SS |
| 082001B7 | W_ShortSword_439 | 08200043 | S_Swd118 | 151 | Unknown |
| 082001B8 | W_ShortSword_440 | 08200033 | S_Swd102 | 105 | Shining Wyvern Blade |
| 082001B9 | W_ShortSword_441 | 08200032 | S_Swd101 | 147 | Lunatic Rose |
| 082001BB | W_ShortSword_443 | 08200036 | S_Swd105 | 23 | Phecda's Asterism |
| 082001C2 | W_ShortSword_450 | 08200030 | S_Swd091 | 3 | Champion Sword II |
| 082001C3 | W_ShortSword_451 | 08200030 | S_Swd091 | 4 | Champion Sword III |
| 082001C4 | W_ShortSword_452 | 08200030 | S_Swd091 | 5 | Guardian Sword |
| 082001C8 | W_ShortSword_456 | 08200046 | S_Swd121 | 291 | Unknown |

# Hammer
| Weapon ID | Enum Name | Model ID | Model Name | Sort ID | Weapon Name |
| --- | --- | --- | --- | --- | --- |
| 08300000 | W_Hammer_000 | 08300004 | Ham019 | 59 | Iron Hammer I |
| 08300001 | W_Hammer_001 | 08300004 | Ham019 | 60 | Iron Devil |
| 08300002 | W_Hammer_002 | 08300003 | Ham018 | 61 | War Hammer I |
| 08300003 | W_Hammer_003 | 08300003 | Ham018 | 62 | War Mace |
| 08300004 | W_Hammer_004 | 08300013 | Ham059 | 53 | Gun Hammer I |
| 08300005 | W_Hammer_005 | 08300013 | Ham059 | 54 | Gun Hammer II |
| 08300006 | W_Hammer_006 | 08300013 | Ham059 | 55 | Deadeye Revolver |
| 08300007 | W_Hammer_007 | 08300014 | Ham060 | 68 | Great Nova I |
| 08300008 | W_Hammer_008 | 08300014 | Ham060 | 69 | Great Nova II |
| 08300009 | W_Hammer_009 | 08300014 | Ham060 | 70 | Super Nova |
| 0830000A | W_Hammer_010 | 08300001 | Ham007 | 123 | Frozen Core I |
| 0830000B | W_Hammer_011 | 08300001 | Ham007 | 124 | Frozen Core II |
| 0830000C | W_Hammer_012 | 08300001 | Ham007 | 125 | Cocytus |
| 0830000D | W_Hammer_013 | 08300015 | Ham061 | 97 | Devil Masher I |
| 0830000E | W_Hammer_014 | 08300015 | Ham061 | 98 | Devil Masher II |
| 0830000F | W_Hammer_015 | 08300015 | Ham061 | 99 | Iron Devil's Soul |
| 08300010 | W_Hammer_016 | 08300016 | Ham062 | 63 | War Stamp I |
| 08300011 | W_Hammer_017 | 08300016 | Ham062 | 64 | War Basher |
| 08300012 | W_Hammer_018 | 08300017 | Ham063 | 132 | Bone Hammer I |
| 08300013 | W_Hammer_019 | 08300017 | Ham063 | 133 | Bone Hammer II |
| 08300014 | W_Hammer_020 | 08300017 | Ham063 | 134 | Hard Bone Hammer |
| 08300015 | W_Hammer_021 | 08300018 | Ham064 | 144 | Cyclo-Hammer I |
| 08300016 | W_Hammer_022 | 08300018 | Ham064 | 145 | Cyclo-Hammer II |
| 08300017 | W_Hammer_023 | 08300018 | Ham064 | 146 | Atlas Hammer |
| 08300018 | W_Hammer_024 | 08300005 | Ham020 | 135 | Bone Bludgeon I |
| 08300019 | W_Hammer_025 | 08300005 | Ham020 | 136 | Bone Bludgeon II |
| 0830001A | W_Hammer_026 | 08300005 | Ham020 | 137 | Heavy Bone Bludgeon |
| 0830001B | W_Hammer_027 | 0830000A | Ham050 | 6 | Kamura Hammer I |
| 0830001C | W_Hammer_028 | 0830000A | Ham050 | 7 | Kamura Hammer II |
| 0830001D | W_Hammer_029 | 0830000A | Ham050 | 8 | Kamura Hammer III |
| 0830001E | W_Hammer_030 | 0830000A | Ham050 | 9 | Kamura Hammer IV |
| 0830001F | W_Hammer_031 | 0830000A | Ham050 | 10 | Kamura Hammer V |
| 08300020 | W_Hammer_032 | 0830000A | Ham050 | 11 | Kamura Ninja Hammer |
| 08300021 | W_Hammer_033 | 0830002E | Ham089 | 283 | Rampage Hammer I |
| 08300022 | W_Hammer_034 | 0830002E | Ham089 | 284 | Rampage Hammer II |
| 08300023 | W_Hammer_035 | 0830002E | Ham089 | 285 | Rampage Hammer III |
| 08300024 | W_Hammer_036 | 0830002E | Ham089 | 288 | Rampage Hammer S |
| 08300025 | W_Hammer_037 | 08300019 | Ham065 | 264 | Teddybear I |
| 08300026 | W_Hammer_038 | 08300019 | Ham065 | 265 | Teddybear II |
| 08300027 | W_Hammer_039 | 08300019 | Ham065 | 266 | Sleepy Bear |
| 08300028 | W_Hammer_040 | 0830001B | Ham068 | 269 | Graceful Death I |
| 08300029 | W_Hammer_041 | 0830001B | Ham068 | 270 | Graceful Death II |
| 0830002A | W_Hammer_042 | 0830001B | Ham068 | 271 | Graceful Death III |
| 0830002B | W_Hammer_043 | 0830001B | Ham068 | 272 | Yadora Morte |
| 0830002C | W_Hammer_044 | 0830001A | Ham066 | 275 | Pumpking I |
| 0830002D | W_Hammer_045 | 0830001A | Ham066 | 276 | Pumpking II |
| 0830002E | W_Hammer_046 | 0830001A | Ham066 | 277 | Jack-'o-lantern King |
| 0830002F | W_Hammer_047 | 0830000B | Ham051 | 201 | Izuchi Hammer I |
| 08300030 | W_Hammer_048 | 0830000B | Ham051 | 202 | Izuchi Hammer II |
| 08300031 | W_Hammer_049 | 0830000B | Ham051 | 203 | Snapper Hammer |
| 08300032 | W_Hammer_050 | 0830000C | Ham052 | 39 | Five-Pronged Hammer I |
| 08300033 | W_Hammer_051 | 0830000C | Ham052 | 40 | Five-Pronged Hammer II |
| 08300034 | W_Hammer_052 | 0830000C | Ham052 | 41 | Great Pronged Hammer |
| 08300035 | W_Hammer_053 | 0830000D | Ham053 | 108 | Frilled Blow I |
| 08300036 | W_Hammer_054 | 0830000D | Ham053 | 109 | Frilled Blow II |
| 08300037 | W_Hammer_055 | 0830000D | Ham053 | 110 | Illusory Frilled Blow |
| 08300038 | W_Hammer_056 | 0830000E | Ham054 | 219 | Sinister Hammer I |
| 08300039 | W_Hammer_057 | 0830000E | Ham054 | 220 | Sinister Hammer II |
| 0830003A | W_Hammer_058 | 0830000E | Ham054 | 221 | Sinister Shade Hammer |
| 0830003B | W_Hammer_059 | 0830000F | Ham055 | 175 | Yeti Hammer I |
| 0830003C | W_Hammer_060 | 0830000F | Ham055 | 176 | Yeti Hammer II |
| 0830003D | W_Hammer_061 | 0830000F | Ham055 | 177 | Yeti Hammer III |
| 0830003E | W_Hammer_062 | 0830000F | Ham055 | 178 | Abominable Hammer |
| 0830003F | W_Hammer_063 | 08300010 | Ham056 | 30 | Almudron Hammer I |
| 08300040 | W_Hammer_064 | 08300010 | Ham056 | 31 | Almudron Hammer II |
| 08300041 | W_Hammer_065 | 08300010 | Ham056 | 32 | Doom Bringer Hammer |
| 08300042 | W_Hammer_066 | 08300011 | Ham057 | 241 | Azure Elder Hammer I |
| 08300043 | W_Hammer_067 | 08300011 | Ham057 | 242 | Azure Elder Hammer II |
| 08300044 | W_Hammer_068 | 08300011 | Ham057 | 243 | Abyssal Gale Mauler |
| 08300045 | W_Hammer_069 | 08300012 | Ham058 | 245 | Thunderbolt Hammer I |
| 08300046 | W_Hammer_070 | 08300012 | Ham058 | 246 | Abyssal Storm Mauler |
| 08300047 | W_Hammer_071 | 0830002D | Ham088 | 260 | Redwing Drill I |
| 08300048 | W_Hammer_072 | 0830002D | Ham088 | 261 | Reddnaught Hammer |
| 08300049 | W_Hammer_073 | 0830001C | Ham069 | 230 | Egg Hammer I |
| 0830004A | W_Hammer_074 | 0830001C | Ham069 | 231 | Egg Hammer II |
| 0830004B | W_Hammer_075 | 0830001C | Ham069 | 232 | Gargwa Hammer |
| 0830004C | W_Hammer_076 | 0830001D | Ham070 | 103 | Unbearable Hammer I |
| 0830004D | W_Hammer_077 | 0830001D | Ham070 | 104 | Unbearable Hammer II |
| 0830004E | W_Hammer_078 | 0830001D | Ham070 | 105 | Barbearic Hammer |
| 0830004F | W_Hammer_079 | 0830001E | Ham071 | 48 | Wroggi Hammer I |
| 08300050 | W_Hammer_080 | 0830001E | Ham071 | 49 | Wroggi Hammer II |
| 08300051 | W_Hammer_081 | 0830001E | Ham071 | 50 | Dirty Hammer |
| 08300052 | W_Hammer_082 | 08300006 | Ham027 | 92 | Kulu Bludgeon I |
| 08300053 | W_Hammer_083 | 08300006 | Ham027 | 93 | Kulu Bludgeon II |
| 08300054 | W_Hammer_084 | 08300006 | Ham027 | 94 | Kulu Crusher |
| 08300055 | W_Hammer_085 | 0830001F | Ham072 | 192 | Droth Splashhammer I |
| 08300056 | W_Hammer_086 | 0830001F | Ham072 | 193 | Droth Splashhammer II |
| 08300057 | W_Hammer_087 | 0830001F | Ham072 | 194 | Ludroth Dousehammer |
| 08300058 | W_Hammer_088 | 08300020 | Ham073 | 213 | Carapace Hammer I |
| 08300059 | W_Hammer_089 | 08300020 | Ham073 | 214 | Carapace Hammer II |
| 0830005A | W_Hammer_090 | 08300020 | Ham073 | 215 | Barroth Hammer |
| 0830005B | W_Hammer_091 | 08300021 | Ham074 | 117 | Bag o' Horrors I |
| 0830005C | W_Hammer_092 | 08300021 | Ham074 | 118 | Bag o' Horrors II |
| 0830005D | W_Hammer_093 | 08300021 | Ham074 | 119 | Bag o' Thunder |
| 0830005E | W_Hammer_094 | 08300022 | Ham075 | 187 | Calamitous Portent I |
| 0830005F | W_Hammer_095 | 08300022 | Ham075 | 188 | Calamitous Portent II |
| 08300060 | W_Hammer_096 | 08300022 | Ham075 | 189 | Catastrophic Portent |
| 08300061 | W_Hammer_097 | 08300023 | Ham076 | 24 | Binding Bludgeon I |
| 08300062 | W_Hammer_098 | 08300023 | Ham076 | 25 | Binding Bludgeon II |
| 08300063 | W_Hammer_099 | 08300023 | Ham076 | 26 | Armored Gogue |
| 08300064 | W_Hammer_100 | 08300007 | Ham028 | 156 | Pukei Hammer I |
| 08300065 | W_Hammer_101 | 08300007 | Ham028 | 157 | Pukei Hammer II |
| 08300066 | W_Hammer_102 | 08300007 | Ham028 | 158 | Datura Club |
| 08300067 | W_Hammer_103 | 08300024 | Ham077 | 162 | Basarios Blow I |
| 08300068 | W_Hammer_104 | 08300024 | Ham077 | 163 | Basarios Blow II |
| 08300069 | W_Hammer_105 | 08300024 | Ham077 | 164 | Basarios Bash |
| 0830006A | W_Hammer_106 | 08300009 | Ham043 | 86 | Glacial Bash I |
| 0830006B | W_Hammer_107 | 08300009 | Ham043 | 87 | Glacial Bash II |
| 0830006C | W_Hammer_108 | 08300009 | Ham043 | 88 | Glacial Crunch |
| 0830006D | W_Hammer_109 | 08300008 | Ham030 | 80 | Flaming Fury I |
| 0830006E | W_Hammer_110 | 08300008 | Ham030 | 81 | Flaming Fury II |
| 0830006F | W_Hammer_111 | 08300008 | Ham030 | 82 | Phoenix Fury |
| 08300070 | W_Hammer_112 | 08300002 | Ham012 | 206 | Hidden Breaker I |
| 08300071 | W_Hammer_113 | 08300002 | Ham012 | 207 | Hidden Breaker II |
| 08300072 | W_Hammer_114 | 08300002 | Ham012 | 208 | Night Eternal |
| 08300073 | W_Hammer_115 | 08300025 | Ham079 | 17 | Purity Hammer I |
| 08300074 | W_Hammer_116 | 08300025 | Ham079 | 18 | Purity Hammer II |
| 08300075 | W_Hammer_117 | 08300025 | Ham079 | 19 | Sinter Hammer |
| 08300076 | W_Hammer_118 | 08300026 | Ham080 | 165 | Red Bludgeon I |
| 08300077 | W_Hammer_119 | 08300026 | Ham080 | 166 | Red Bludgeon II |
| 08300078 | W_Hammer_120 | 08300026 | Ham080 | 167 | Huracan Hammer |
| 08300079 | W_Hammer_121 | 08300027 | Ham081 | 182 | Usurper's Thunder I |
| 0830007A | W_Hammer_122 | 08300027 | Ham081 | 183 | Usurper's Thunder II |
| 0830007B | W_Hammer_123 | 08300027 | Ham081 | 184 | Despot's Crackle |
| 0830007C | W_Hammer_124 | 08300028 | Ham082 | 74 | Striped Striker I |
| 0830007D | W_Hammer_125 | 08300028 | Ham082 | 75 | Striped Striker II |
| 0830007E | W_Hammer_126 | 08300028 | Ham082 | 76 | Tigrex Hammer |
| 0830007F | W_Hammer_127 | 08300029 | Ham083 | 138 | Diablos Hammer I |
| 08300080 | W_Hammer_128 | 08300029 | Ham083 | 139 | Diablos Hammer II |
| 08300081 | W_Hammer_129 | 08300029 | Ham083 | 140 | Diablos Tail |
| 08300082 | W_Hammer_130 | 08300000 | Ham001 | 248 | Icesteel Hammer I |
| 08300083 | W_Hammer_131 | 08300000 | Ham001 | 249 | Daora's Colossus |
| 08300084 | W_Hammer_132 | 0830002A | Ham084 | 252 | Teostra Cratermaker I |
| 08300085 | W_Hammer_133 | 0830002A | Ham084 | 253 | Teostra Cratergouger |
| 08300086 | W_Hammer_134 | 0830002B | Ham085 | 256 | Genie's Expanse I |
| 08300087 | W_Hammer_135 | 0830002B | Ham085 | 257 | Diamalto's Dream |
| 08300088 | W_Hammer_136 | 0830002C | Ham086 | 235 | Mane Malice I |
| 08300089 | W_Hammer_137 | 0830002C | Ham086 | 236 | Mane Malice II |
| 0830008A | W_Hammer_138 | 0830002C | Ham086 | 237 | Mane Malice Rajang |
| 0830008B | W_Hammer_139 | 0830002E | Ham089 | 286 | Rampage Hammer IV |
| 0830008C | W_Hammer_140 | 0830002E | Ham089 | 287 | Rampage Hammer V |
| 0830008D | W_Hammer_141 | 0830002F | Ham090 | 1 | Defender Hammer I |
| 0830008E | W_Hammer_142 | 0830002F | Ham090 | 2 | Champion Hammer |
| 0830012C | W_Hammer_300 | 08300030 | Ham100 | 12 | Kamura Warrior Hammer |
| 0830012D | W_Hammer_301 | 08300030 | Ham100 | 13 | Kamura Warrior Hammer+ |
| 0830012E | W_Hammer_302 | 08300030 | Ham100 | 14 | Fine Kamura Hammer |
| 0830012F | W_Hammer_303 | 0830003E | Ham114 | 15 | Duke Smiter |
| 08300130 | W_Hammer_304 | 0830003E | Ham114 | 16 | Tooth Grinder |
| 08300131 | W_Hammer_305 | 08300025 | Ham079 | 20 | Sinter Hammer+ |
| 08300132 | W_Hammer_306 | 08300025 | Ham079 | 21 | Enlightenment Hammer |
| 08300133 | W_Hammer_307 | 08300025 | Ham079 | 22 | Enlightenment Hammer+ |
| 08300134 | W_Hammer_308 | 08300039 | Ham109 | 23 | Unknown |
| 08300135 | W_Hammer_309 | 08300023 | Ham076 | 27 | Armored Gogue+ |
| 08300136 | W_Hammer_310 | 08300023 | Ham076 | 28 | Armored Megagogue |
| 08300137 | W_Hammer_311 | 08300023 | Ham076 | 29 | Armored Megagogue+ |
| 08300138 | W_Hammer_312 | 08300010 | Ham056 | 33 | Hell Bringer Hammer |
| 08300139 | W_Hammer_313 | 08300010 | Ham056 | 34 | Hell Bringer Hammer+ |
| 0830013A | W_Hammer_314 | 08300010 | Ham056 | 35 | Doomsday Hammer |
| 0830013B | W_Hammer_315 | 0830003D | Ham113 | 36 | Magma Masher |
| 0830013C | W_Hammer_316 | 0830003D | Ham113 | 38 | Volcanic Impact |
| 0830013D | W_Hammer_317 | 0830000C | Ham052 | 42 | Mighty Pronged Hammer |
| 0830013E | W_Hammer_318 | 0830000C | Ham052 | 43 | Mighty Pronged Hammer+ |
| 0830013F | W_Hammer_319 | 0830000C | Ham052 | 44 | Hallowed Pronged Hammer |
| 08300140 | W_Hammer_320 | 0830003B | Ham111 | 45 | Higher Pronged Hammer |
| 08300141 | W_Hammer_321 | 0830003B | Ham111 | 46 | Higher Pronged Hammer+ |
| 08300142 | W_Hammer_322 | 0830003B | Ham111 | 47 | Peak Pronged Hammer |
| 08300143 | W_Hammer_323 | 0830001E | Ham071 | 51 | Dirty Hammer+ |
| 08300144 | W_Hammer_324 | 0830001E | Ham071 | 52 | Heavy Hammer |
| 08300145 | W_Hammer_325 | 08300013 | Ham059 | 56 | Break Revolver |
| 08300146 | W_Hammer_326 | 08300013 | Ham059 | 57 | Break Revolver+ |
| 08300147 | W_Hammer_327 | 08300013 | Ham059 | 58 | Burst Revolver |
| 08300148 | W_Hammer_328 | 08300014 | Ham060 | 71 | Super Nova+ |
| 08300149 | W_Hammer_329 | 08300014 | Ham060 | 72 | Hyper Nova |
| 0830014A | W_Hammer_330 | 08300014 | Ham060 | 73 | Hyper Nova+ |
| 0830014B | W_Hammer_331 | 08300038 | Ham108 | 65 | Astalos Sparkler |
| 0830014C | W_Hammer_332 | 08300038 | Ham108 | 66 | Astalos Sparkler+ |
| 0830014D | W_Hammer_333 | 08300038 | Ham108 | 67 | Astalos Striker |
| 0830014E | W_Hammer_334 | 08300028 | Ham082 | 77 | Tigrex Hammer+ |
| 0830014F | W_Hammer_335 | 08300028 | Ham082 | 78 | Huge Tigrex Hammer |
| 08300150 | W_Hammer_336 | 08300028 | Ham082 | 79 | Huge Tigrex Hammer+ |
| 08300151 | W_Hammer_337 | 08300008 | Ham030 | 83 | Phoenix Fury+ |
| 08300152 | W_Hammer_338 | 08300008 | Ham030 | 84 | Phoenix Testament |
| 08300153 | W_Hammer_339 | 08300008 | Ham030 | 85 | Phoenix Testament+ |
| 08300154 | W_Hammer_340 | 08300009 | Ham043 | 89 | Glacial Blanche |
| 08300155 | W_Hammer_341 | 08300009 | Ham043 | 90 | Glacial Blanche+ |
| 08300156 | W_Hammer_342 | 08300009 | Ham043 | 91 | Avalanche Ritter |
| 08300157 | W_Hammer_343 | 08300006 | Ham027 | 95 | Kulu Crusher+ |
| 08300158 | W_Hammer_344 | 08300006 | Ham027 | 96 | Kulu Katolos Stick |
| 08300159 | W_Hammer_345 | 08300015 | Ham061 | 100 | Iron Devil's Respect |
| 0830015A | W_Hammer_346 | 08300015 | Ham061 | 101 | Iron Devil's Respect+ |
| 0830015B | W_Hammer_347 | 08300015 | Ham061 | 102 | Iron Giant's Soul |
| 0830015C | W_Hammer_348 | 0830001D | Ham070 | 106 | Barbearic Hammer+ |
| 0830015D | W_Hammer_349 | 0830001D | Ham070 | 107 | Bearly Eyhammer |
| 0830015E | W_Hammer_350 | 0830000D | Ham053 | 111 | Illusory Frilled Blow+ |
| 0830015F | W_Hammer_351 | 0830000D | Ham053 | 112 | Nightmare Frilled Blow |
| 08300160 | W_Hammer_352 | 0830000D | Ham053 | 113 | Nightmare Frilled Blow+ |
| 08300161 | W_Hammer_353 | 0830003C | Ham112 | 114 | Bloom Snow Blow |
| 08300162 | W_Hammer_354 | 0830003C | Ham112 | 115 | Bloom Snow Blow+ |
| 08300163 | W_Hammer_355 | 0830003C | Ham112 | 116 | Flicker Blizzard Blow |
| 08300164 | W_Hammer_356 | 08300021 | Ham074 | 120 | Bag o' Thunder+ |
| 08300165 | W_Hammer_357 | 08300021 | Ham074 | 121 | Bag o' Booms |
| 08300166 | W_Hammer_358 | 08300021 | Ham074 | 122 | Bag o' Booms+ |
| 08300167 | W_Hammer_359 | 08300001 | Ham007 | 126 | Niflheim |
| 08300168 | W_Hammer_360 | 08300001 | Ham007 | 127 | Niflheim+ |
| 08300169 | W_Hammer_361 | 08300001 | Ham007 | 128 | Pykrete Punisher |
| 0830016A | W_Hammer_362 | 0830003F | Ham115 | 129 | Hammer of Winter Moon |
| 0830016B | W_Hammer_363 | 0830003F | Ham115 | 130 | Hammer of Winter Moon+ |
| 0830016C | W_Hammer_364 | 0830003F | Ham115 | 131 | Hammer of Snowfallen |
| 0830016D | W_Hammer_365 | 08300032 | Ham102 | 150 | Ceanataur Head Axe |
| 0830016E | W_Hammer_366 | 08300032 | Ham102 | 151 | Ceanataur Head Axe+ |
| 0830016F | W_Hammer_367 | 08300032 | Ham102 | 152 | Big Blue Chopper |
| 08300170 | W_Hammer_368 | 08300029 | Ham083 | 141 | Diablos Maul+ |
| 08300171 | W_Hammer_369 | 08300029 | Ham083 | 142 | Finishing Hammer |
| 08300172 | W_Hammer_370 | 08300029 | Ham083 | 143 | Finishing Hammer+ |
| 08300173 | W_Hammer_371 | 08300018 | Ham064 | 147 | Atlas Hammer+ |
| 08300174 | W_Hammer_372 | 08300018 | Ham064 | 148 | Atlas Crusher |
| 08300175 | W_Hammer_373 | 08300018 | Ham064 | 149 | Atlas Crusher+ |
| 08300176 | W_Hammer_374 | 08300037 | Ham107 | 153 | Matraca Hammer |
| 08300177 | W_Hammer_375 | 08300037 | Ham107 | 154 | Matraca Hammer+ |
| 08300178 | W_Hammer_376 | 08300037 | Ham107 | 155 | Argyl Hammer |
| 08300179 | W_Hammer_377 | 08300007 | Ham028 | 159 | Datura Club+ |
| 0830017A | W_Hammer_378 | 08300007 | Ham028 | 160 | Datura Pounder |
| 0830017B | W_Hammer_379 | 08300007 | Ham028 | 161 | Datura Pounder+ |
| 0830017C | W_Hammer_380 | 08300026 | Ham080 | 168 | Huracan Hammer+ |
| 0830017D | W_Hammer_381 | 08300026 | Ham080 | 169 | Rathalos Cosh |
| 0830017E | W_Hammer_382 | 08300042 | Ham118 | 171 | Rosenhammer |
| 0830017F | W_Hammer_383 | 08300042 | Ham118 | 172 | Rosenhammer+ |
| 08300180 | W_Hammer_384 | 08300042 | Ham118 | 173 | Rosenunwetter |
| 08300181 | W_Hammer_385 | 0830000F | Ham055 | 179 | Abominable Buster |
| 08300182 | W_Hammer_386 | 0830000F | Ham055 | 180 | Abominable Buster+ |
| 08300183 | W_Hammer_387 | 0830000F | Ham055 | 181 | Abominable Avalanche |
| 08300184 | W_Hammer_388 | 08300027 | Ham081 | 185 | Despot's Crackle+ |
| 08300185 | W_Hammer_389 | 08300027 | Ham081 | 186 | Oppressor's Sway |
| 08300186 | W_Hammer_390 | 08300022 | Ham075 | 190 | Catastrophic Portent+ |
| 08300187 | W_Hammer_391 | 08300022 | Ham075 | 191 | Cataclysmic Portent |
| 08300188 | W_Hammer_392 | 0830001F | Ham072 | 195 | Ludroth Dousehammer+ |
| 08300189 | W_Hammer_393 | 0830001F | Ham072 | 196 | Lorelei |
| 0830018A | W_Hammer_394 | 0830001F | Ham072 | 197 | Lorelei+ |
| 0830018B | W_Hammer_395 | 08300040 | Ham116 | 198 | Golm Gavel |
| 0830018C | W_Hammer_396 | 08300040 | Ham116 | 199 | Golm Gavel+ |
| 0830018D | W_Hammer_397 | 08300040 | Ham116 | 200 | Gornir |
| 0830018E | W_Hammer_398 | 0830000B | Ham051 | 204 | Snapper Hammer+ |
| 0830018F | W_Hammer_399 | 0830000B | Ham051 | 205 | Blower's Hammer |
| 08300190 | W_Hammer_400 | 08300002 | Ham012 | 209 | Endless Eternia |
| 08300191 | W_Hammer_401 | 08300002 | Ham012 | 210 | Endless Eternia+ |
| 08300192 | W_Hammer_402 | 08300002 | Ham012 | 211 | Avidya Breaker |
| 08300193 | W_Hammer_403 | 08300020 | Ham073 | 216 | Barroth Charger |
| 08300194 | W_Hammer_404 | 08300020 | Ham073 | 217 | Barroth Charger+ |
| 08300195 | W_Hammer_405 | 08300020 | Ham073 | 218 | Barroth Momentum |
| 08300196 | W_Hammer_406 | 0830000E | Ham054 | 222 | Sinister Shade Hammer+ |
| 08300197 | W_Hammer_407 | 0830000E | Ham054 | 223 | Mighty Souldevourer |
| 08300198 | W_Hammer_408 | 0830003A | Ham110 | 224 | Devil's Die |
| 08300199 | W_Hammer_409 | 0830001C | Ham069 | 233 | Gargwa Hammer+ |
| 0830019A | W_Hammer_410 | 0830001C | Ham069 | 234 | Gargegg Hammer |
| 0830019B | W_Hammer_411 | 0830002C | Ham086 | 238 | Mane Malice Rajang+ |
| 0830019C | W_Hammer_412 | 0830002C | Ham086 | 239 | Mane Master Rajang |
| 0830019D | W_Hammer_413 | 08300011 | Ham057 | 244 | Skyfold Boldblow |
| 0830019E | W_Hammer_414 | 08300012 | Ham058 | 247 | Skyfold Furyflash |
| 0830019F | W_Hammer_415 | 08300000 | Ham001 | 250 | Daora's Colossus+ |
| 083001A0 | W_Hammer_416 | 08300000 | Ham001 | 251 | Daora's Hyperborea |
| 083001A1 | W_Hammer_417 | 0830002A | Ham084 | 254 | Teostra Cratergouger+ |
| 083001A2 | W_Hammer_418 | 0830002A | Ham084 | 255 | Teostra de la Torre |
| 083001A3 | W_Hammer_419 | 0830002B | Ham085 | 258 | Diamalto's Dream+ |
| 083001A4 | W_Hammer_420 | 0830002B | Ham085 | 259 | Diamgolgo's Phantasm |
| 083001A5 | W_Hammer_421 | 0830002D | Ham088 | 262 | Crimson Forcewing |
| 083001A6 | W_Hammer_422 | 08300035 | Ham105 | 225 | Wuchtblick |
| 083001A7 | W_Hammer_423 | 08300035 | Ham105 | 226 | Wuchtblick+ |
| 083001A8 | W_Hammer_424 | 08300035 | Ham105 | 227 | Ächtungsblick |
| 083001A9 | W_Hammer_425 | 08300036 | Ham106 | 228 | Le Jugement |
| 083001AA | W_Hammer_426 | 08300036 | Ham106 | 229 | La Terre |
| 083001AB | W_Hammer_427 | 08300041 | Ham117 | 263 | Abyssal Windstorm |
| 083001AC | W_Hammer_428 | 08300033 | Ham103 | 240 | Demonlord Sledge |
| 083001AD | W_Hammer_429 | 08300019 | Ham065 | 267 | Sleepy Bear+ |
| 083001AE | W_Hammer_430 | 08300019 | Ham065 | 268 | Dreamy Bear |
| 083001AF | W_Hammer_431 | 0830001B | Ham068 | 273 | Yadora Morte+ |
| 083001B0 | W_Hammer_432 | 0830001B | Ham068 | 274 | Dark Morte |
| 083001B1 | W_Hammer_433 | 0830001A | Ham066 | 278 | Jack-'o-lantern King+ |
| 083001B2 | W_Hammer_434 | 0830001A | Ham066 | 279 | Magic Pumpking |
| 083001B3 | W_Hammer_435 | 08300044 | Ham120 | 280 | Royal Order's Bludgeon |
| 083001B4 | W_Hammer_436 | 08300044 | Ham120 | 281 | Royal Order's Bludgeon+ |
| 083001B5 | W_Hammer_437 | 08300045 | Ham121 | 282 | Antique Machina H |
| 083001B6 | W_Hammer_438 | 08300043 | Ham119 | 174 | Unknown |
| 083001B7 | W_Hammer_439 | 08300031 | Ham101 | 170 | Leonid Starcrusher |
| 083001B9 | W_Hammer_441 | 08300034 | Ham104 | 212 | Ascella's Asterism |
| 083001C0 | W_Hammer_448 | 0830002F | Ham090 | 3 | Champion Hammer II |
| 083001C1 | W_Hammer_449 | 0830002F | Ham090 | 4 | Champion Hammer III |
| 083001C2 | W_Hammer_450 | 0830002F | Ham090 | 5 | Guardian Hammer |
| 083001C3 | W_Hammer_451 | 0830003D | Ham113 | 37 | Magma Masher+ |
| 083001C7 | W_Hammer_455 | 08300046 | Ham122 | 299 | Unknown |

# Lance
| Weapon ID | Enum Name | Model ID | Model Name | Sort ID | Weapon Name |
| --- | --- | --- | --- | --- | --- |
| 08400000 | W_Lance_000 | 08400005 | Lan018 | 51 | Iron Lance I |
| 08400001 | W_Lance_001 | 08400005 | Lan018 | 52 | Iron Lance II |
| 08400002 | W_Lance_002 | 08400005 | Lan018 | 53 | Millennial Lance |
| 08400003 | W_Lance_003 | 08400012 | Lan058 | 54 | Paladin Lance I |
| 08400004 | W_Lance_004 | 08400012 | Lan058 | 55 | Paladin Lance II |
| 08400005 | W_Lance_005 | 08400012 | Lan058 | 56 | Rampart |
| 08400006 | W_Lance_006 | 08400006 | Lan020 | 106 | Drill Lance I |
| 08400007 | W_Lance_007 | 08400006 | Lan020 | 107 | Drill Lance II |
| 08400008 | W_Lance_008 | 08400006 | Lan020 | 108 | Gigadrill Lance |
| 08400009 | W_Lance_009 | 0840002B | Lan086 | 121 | Heat Lance I |
| 0840000A | W_Lance_010 | 0840002B | Lan086 | 122 | Heat Lance II |
| 0840000B | W_Lance_011 | 0840002B | Lan086 | 123 | Heatstinger |
| 0840000C | W_Lance_012 | 08400003 | Lan007 | 60 | Babel Spear I |
| 0840000D | W_Lance_013 | 08400003 | Lan007 | 61 | Babel Spear II |
| 0840000E | W_Lance_014 | 08400003 | Lan007 | 62 | Elder Babel Spear |
| 0840000F | W_Lance_015 | 08400013 | Lan059 | 81 | Growling Wyvern I |
| 08400010 | W_Lance_016 | 08400013 | Lan059 | 82 | Growling Wyvern II |
| 08400011 | W_Lance_017 | 08400013 | Lan059 | 83 | Roaring Wyvern |
| 08400012 | W_Lance_018 | 08400007 | Lan021 | 126 | Bone Lance I |
| 08400013 | W_Lance_019 | 08400007 | Lan021 | 127 | Hard Bone Lance |
| 08400014 | W_Lance_020 | 08400014 | Lan060 | 128 | Longhorn Spear I |
| 08400015 | W_Lance_021 | 08400014 | Lan060 | 129 | Longtusk Spear |
| 08400016 | W_Lance_022 | 08400015 | Lan061 | 130 | Barbarian Tusk I |
| 08400017 | W_Lance_023 | 08400015 | Lan061 | 131 | Barbarian Fang |
| 08400018 | W_Lance_024 | 0840000A | Lan050 | 6 | Kamura Spear I |
| 08400019 | W_Lance_025 | 0840000A | Lan050 | 7 | Kamura Spear II |
| 0840001A | W_Lance_026 | 0840000A | Lan050 | 8 | Kamura Spear III |
| 0840001B | W_Lance_027 | 0840000A | Lan050 | 9 | Kamura Spear IV |
| 0840001C | W_Lance_028 | 0840000A | Lan050 | 10 | Kamura Spear V |
| 0840001D | W_Lance_029 | 0840000A | Lan050 | 11 | Kamura Ninja Spear |
| 0840001E | W_Lance_030 | 0840002A | Lan085 | 268 | Rampage Spear I |
| 0840001F | W_Lance_031 | 0840002A | Lan085 | 269 | Rampage Spear II |
| 08400020 | W_Lance_032 | 0840002A | Lan085 | 270 | Rampage Spear III |
| 08400021 | W_Lance_033 | 0840002A | Lan085 | 273 | Rampage Spear S |
| 08400022 | W_Lance_034 | 08400029 | Lan084 | 46 | Sharktooth Spear I |
| 08400023 | W_Lance_035 | 08400029 | Lan084 | 47 | Sharktooth Spear II |
| 08400024 | W_Lance_036 | 08400029 | Lan084 | 48 | Razortooth Spear |
| 08400025 | W_Lance_037 | 08400017 | Lan063 | 249 | Plegis Needle I |
| 08400026 | W_Lance_038 | 08400017 | Lan063 | 250 | Plegis Needle II |
| 08400027 | W_Lance_039 | 08400017 | Lan063 | 251 | Mighty Plegis |
| 08400028 | W_Lance_040 | 08400018 | Lan064 | 254 | Alacrantze I |
| 08400029 | W_Lance_041 | 08400018 | Lan064 | 255 | Alacrantze II |
| 0840002A | W_Lance_042 | 08400018 | Lan064 | 256 | Alacrantze III |
| 0840002B | W_Lance_043 | 08400018 | Lan064 | 257 | Scorpion Lance |
| 0840002C | W_Lance_044 | 08400016 | Lan062 | 260 | Fragrance I |
| 0840002D | W_Lance_045 | 08400016 | Lan062 | 261 | Fragrance II |
| 0840002E | W_Lance_046 | 08400016 | Lan062 | 262 | Classy Fragrance |
| 0840002F | W_Lance_047 | 0840000B | Lan051 | 41 | Wind Thief Lance I |
| 08400030 | W_Lance_048 | 0840000B | Lan051 | 42 | Wind Thief Lance II |
| 08400031 | W_Lance_049 | 0840000B | Lan051 | 43 | Gale Lance |
| 08400032 | W_Lance_050 | 0840000C | Lan052 | 93 | Aknosom Lance I |
| 08400033 | W_Lance_051 | 0840000C | Lan052 | 94 | Aknosom Lance II |
| 08400034 | W_Lance_052 | 0840000C | Lan052 | 95 | Aknosom Lance III |
| 08400035 | W_Lance_053 | 0840000C | Lan052 | 96 | Dawnbreaker Lance |
| 08400036 | W_Lance_054 | 0840000D | Lan053 | 35 | Distension I |
| 08400037 | W_Lance_055 | 0840000D | Lan053 | 36 | Distension II |
| 08400038 | W_Lance_056 | 0840000D | Lan053 | 37 | Croaker |
| 08400039 | W_Lance_057 | 0840000E | Lan054 | 205 | Sinister Spear I |
| 0840003A | W_Lance_058 | 0840000E | Lan054 | 206 | Sinister Spear II |
| 0840003B | W_Lance_059 | 0840000E | Lan054 | 207 | Sinister Shadespear |
| 0840003C | W_Lance_060 | 0840000F | Lan055 | 17 | Goss Lance I |
| 0840003D | W_Lance_061 | 0840000F | Lan055 | 18 | Goss Lance II |
| 0840003E | W_Lance_062 | 0840000F | Lan055 | 19 | Abominable Lance |
| 0840003F | W_Lance_063 | 08400010 | Lan056 | 222 | Azure Elder Spear I |
| 08400040 | W_Lance_064 | 08400010 | Lan056 | 223 | Azure Elder Spear II |
| 08400041 | W_Lance_065 | 08400010 | Lan056 | 224 | Abyssal Gale Lance |
| 08400042 | W_Lance_066 | 08400011 | Lan057 | 226 | Thunderbolt Spear I |
| 08400043 | W_Lance_067 | 08400011 | Lan057 | 227 | Abyssal Storm Lance |
| 08400044 | W_Lance_068 | 08400028 | Lan083 | 242 | Redwing Spear I |
| 08400045 | W_Lance_069 | 08400028 | Lan083 | 243 | Reddnaught Spear |
| 08400046 | W_Lance_070 | 08400019 | Lan065 | 199 | Azure Crest I |
| 08400047 | W_Lance_071 | 08400019 | Lan065 | 200 | Azure Crest II |
| 08400048 | W_Lance_072 | 08400019 | Lan065 | 201 | Azure Crest III |
| 08400049 | W_Lance_073 | 08400019 | Lan065 | 202 | Great Azure |
| 0840004A | W_Lance_074 | 0840001A | Lan067 | 178 | Ploshasta I |
| 0840004B | W_Lance_075 | 0840001A | Lan067 | 179 | Ploshasta II |
| 0840004C | W_Lance_076 | 0840001A | Lan067 | 180 | Rhenohasta |
| 0840004D | W_Lance_077 | 08400008 | Lan029 | 189 | Kulu Spear I |
| 0840004E | W_Lance_078 | 08400008 | Lan029 | 190 | Kulu Spear II |
| 0840004F | W_Lance_079 | 08400008 | Lan029 | 191 | Kulu Skewer |
| 08400050 | W_Lance_080 | 0840001B | Lan068 | 169 | Spiral Lance I |
| 08400051 | W_Lance_081 | 0840001B | Lan068 | 170 | Spiral Lance II |
| 08400052 | W_Lance_082 | 0840001B | Lan068 | 171 | Spiral Splash |
| 08400053 | W_Lance_083 | 0840001C | Lan069 | 100 | Rugged Lance I |
| 08400054 | W_Lance_084 | 0840001C | Lan069 | 101 | Rugged Lance II |
| 08400055 | W_Lance_085 | 0840001C | Lan069 | 102 | Barroth Carver |
| 08400056 | W_Lance_086 | 0840001D | Lan070 | 30 | Naag Serpentblade I |
| 08400057 | W_Lance_087 | 0840001D | Lan070 | 31 | Naag Serpentblade II |
| 08400058 | W_Lance_088 | 0840001D | Lan070 | 32 | Devta Serpentblade |
| 08400059 | W_Lance_089 | 0840001E | Lan071 | 115 | Volvi Stroke I |
| 0840005A | W_Lance_090 | 0840001E | Lan071 | 116 | Volvi Stroke II |
| 0840005B | W_Lance_091 | 0840001E | Lan071 | 117 | Volvi Sweep |
| 0840005C | W_Lance_092 | 08400009 | Lan030 | 153 | Pukei Spear I |
| 0840005D | W_Lance_093 | 08400009 | Lan030 | 154 | Pukei Spear II |
| 0840005E | W_Lance_094 | 08400009 | Lan030 | 155 | Datura Spear |
| 0840005F | W_Lance_095 | 0840001F | Lan072 | 69 | Venom Lance I |
| 08400060 | W_Lance_096 | 0840001F | Lan072 | 70 | Venom Lance II |
| 08400061 | W_Lance_097 | 0840001F | Lan072 | 71 | Basarios Venom Spear |
| 08400062 | W_Lance_098 | 08400020 | Lan073 | 147 | Tusk Lance I |
| 08400063 | W_Lance_099 | 08400020 | Lan073 | 148 | Tusk Lance II |
| 08400064 | W_Lance_100 | 08400020 | Lan073 | 149 | Sabertooth |
| 08400065 | W_Lance_101 | 08400021 | Lan074 | 87 | Kadachi Lance I |
| 08400066 | W_Lance_102 | 08400021 | Lan074 | 88 | Kadachi Lance II |
| 08400067 | W_Lance_103 | 08400021 | Lan074 | 89 | Shockspear |
| 08400068 | W_Lance_104 | 08400022 | Lan075 | 74 | Hidden Stinger I |
| 08400069 | W_Lance_105 | 08400022 | Lan075 | 75 | Hidden Stinger II |
| 0840006A | W_Lance_106 | 08400022 | Lan075 | 76 | Night Rains Black |
| 0840006B | W_Lance_107 | 08400023 | Lan076 | 23 | Hana Mo Hana Nare I |
| 0840006C | W_Lance_108 | 08400023 | Lan076 | 24 | Hana Mo Hana Nare II |
| 0840006D | W_Lance_109 | 08400023 | Lan076 | 25 | Kimi Ga Kiru |
| 0840006E | W_Lance_110 | 08400000 | Lan001 | 159 | Red Tail I |
| 0840006F | W_Lance_111 | 08400000 | Lan001 | 160 | Red Tail II |
| 08400070 | W_Lance_112 | 08400000 | Lan001 | 161 | Spear of Prominence |
| 08400071 | W_Lance_113 | 08400024 | Lan077 | 194 | Usurper's Coming I |
| 08400072 | W_Lance_114 | 08400024 | Lan077 | 195 | Usurper's Coming II |
| 08400073 | W_Lance_115 | 08400024 | Lan077 | 196 | Despot's Cacophony |
| 08400074 | W_Lance_116 | 08400004 | Lan013 | 141 | Tiger Stinger I |
| 08400075 | W_Lance_117 | 08400004 | Lan013 | 142 | Tiger Stinger II |
| 08400076 | W_Lance_118 | 08400004 | Lan013 | 143 | Tigrex Lance |
| 08400077 | W_Lance_119 | 08400025 | Lan079 | 183 | Diablos Lance I |
| 08400078 | W_Lance_120 | 08400025 | Lan079 | 184 | Diablos Lance II |
| 08400079 | W_Lance_121 | 08400025 | Lan079 | 185 | Diablos Spear |
| 0840007A | W_Lance_122 | 08400001 | Lan002 | 234 | Icesteel Spear I |
| 0840007B | W_Lance_123 | 08400001 | Lan002 | 235 | Daora's Fang |
| 0840007C | W_Lance_124 | 08400026 | Lan080 | 238 | Teostra's Howl I |
| 0840007D | W_Lance_125 | 08400026 | Lan080 | 239 | Teostra's Roar |
| 0840007E | W_Lance_126 | 08400027 | Lan081 | 216 | Demon Lance I |
| 0840007F | W_Lance_127 | 08400027 | Lan081 | 217 | Demon Lance II |
| 08400080 | W_Lance_128 | 08400027 | Lan081 | 218 | Great Demon Lance |
| 08400081 | W_Lance_129 | 08400002 | Lan006 | 229 | Rookslayer Lance I |
| 08400082 | W_Lance_130 | 08400002 | Lan006 | 230 | Rookslayer Lance II |
| 08400083 | W_Lance_131 | 08400002 | Lan006 | 231 | Bazel Myniad Lance |
| 08400084 | W_Lance_132 | 0840002A | Lan085 | 271 | Rampage Spear IV |
| 08400085 | W_Lance_133 | 0840002A | Lan085 | 272 | Rampage Spear V |
| 08400086 | W_Lance_134 | 0840002C | Lan087 | 1 | Defender Lance I |
| 08400087 | W_Lance_135 | 0840002C | Lan087 | 2 | Champion Lance |
| 0840012C | W_Lance_300 | 0840002D | Lan100 | 12 | Kamura Warrior Spear |
| 0840012D | W_Lance_301 | 0840002D | Lan100 | 13 | Kamura Warrior Spear+ |
| 0840012E | W_Lance_302 | 0840002D | Lan100 | 14 | Fine Kamura Spear |
| 0840012F | W_Lance_303 | 0840003A | Lan113 | 15 | Duke's Impaler |
| 08400130 | W_Lance_304 | 0840003A | Lan113 | 16 | Mastlayer |
| 08400131 | W_Lance_305 | 0840000F | Lan055 | 20 | Abominable Spear |
| 08400132 | W_Lance_306 | 0840000F | Lan055 | 21 | Abominable Spear+ |
| 08400133 | W_Lance_307 | 0840000F | Lan055 | 22 | Abominable Spike |
| 08400134 | W_Lance_308 | 08400023 | Lan076 | 26 | Kimi Ga Kiru+ |
| 08400135 | W_Lance_309 | 08400023 | Lan076 | 27 | Kimi Ga Kiru Kasa |
| 08400136 | W_Lance_310 | 08400023 | Lan076 | 28 | Kimi Ga Kiru Kasa+ |
| 08400137 | W_Lance_311 | 08400037 | Lan110 | 29 | Unknown |
| 08400138 | W_Lance_312 | 0840001D | Lan070 | 33 | Devta Serpentblade+ |
| 08400139 | W_Lance_313 | 0840001D | Lan070 | 34 | Ouroboros Serpentblade |
| 0840013A | W_Lance_314 | 0840000D | Lan053 | 38 | Croaker+ |
| 0840013B | W_Lance_315 | 0840000D | Lan053 | 39 | Peeper |
| 0840013C | W_Lance_316 | 0840000D | Lan053 | 40 | Peeper+ |
| 0840013D | W_Lance_317 | 0840000B | Lan051 | 44 | Gale Lance+ |
| 0840013E | W_Lance_318 | 0840000B | Lan051 | 45 | Great Gale Lance |
| 0840013F | W_Lance_319 | 08400029 | Lan084 | 49 | Razortooth Spear+ |
| 08400140 | W_Lance_320 | 08400029 | Lan084 | 50 | Spinetooth Spear |
| 08400141 | W_Lance_321 | 08400012 | Lan058 | 57 | Rampart+ |
| 08400142 | W_Lance_322 | 08400012 | Lan058 | 58 | Watchtower |
| 08400143 | W_Lance_323 | 08400012 | Lan058 | 59 | Watchtower+ |
| 08400144 | W_Lance_324 | 08400003 | Lan007 | 63 | Elder Babel Spear+ |
| 08400145 | W_Lance_325 | 08400003 | Lan007 | 64 | Lost Babel |
| 08400147 | W_Lance_327 | 08400003 | Lan007 | 65 | Lost Babel+ |
| 08400148 | W_Lance_328 | 0840003B | Lan114 | 66 | Frostmoon Spirilance |
| 08400149 | W_Lance_329 | 0840003B | Lan114 | 67 | Frostmoon Spirilance+ |
| 0840014A | W_Lance_330 | 0840003B | Lan114 | 68 | Lunarcry |
| 0840014B | W_Lance_331 | 0840001F | Lan072 | 72 | Basarios Venom Spear+ |
| 0840014E | W_Lance_334 | 0840001F | Lan072 | 73 | Basalt Venom |
| 0840014F | W_Lance_335 | 08400022 | Lan075 | 77 | Purple Darklance |
| 08400150 | W_Lance_336 | 08400022 | Lan075 | 78 | Purple Darklance+ |
| 08400151 | W_Lance_337 | 08400022 | Lan075 | 79 | Avidya Lance |
| 08400152 | W_Lance_338 | 08400013 | Lan059 | 84 | Roaring Wyvern+ |
| 08400153 | W_Lance_339 | 08400013 | Lan059 | 85 | Raging Wyvern |
| 08400154 | W_Lance_340 | 08400013 | Lan059 | 86 | Raging Wyvern+ |
| 08400155 | W_Lance_341 | 08400021 | Lan074 | 90 | Shockspear+ |
| 08400156 | W_Lance_342 | 08400021 | Lan074 | 91 | Thunderlance |
| 08400157 | W_Lance_343 | 08400021 | Lan074 | 92 | Thunderlance+ |
| 08400158 | W_Lance_344 | 0840000C | Lan052 | 97 | Dawnmoon Lance |
| 08400159 | W_Lance_345 | 0840000C | Lan052 | 98 | Dawnmoon Lance+ |
| 0840015A | W_Lance_346 | 0840000C | Lan052 | 99 | Dawnmoon Piercer |
| 0840015B | W_Lance_347 | 0840001C | Lan069 | 103 | Niter Spear |
| 0840015C | W_Lance_348 | 0840001C | Lan069 | 104 | Niter Spear+ |
| 0840015D | W_Lance_349 | 0840001C | Lan069 | 105 | Barroth Borer |
| 0840015E | W_Lance_350 | 08400006 | Lan020 | 109 | Gigadrill Lance+ |
| 0840015F | W_Lance_351 | 08400006 | Lan020 | 110 | Exadrill Lance |
| 08400160 | W_Lance_352 | 08400006 | Lan020 | 111 | Exadrill Lance+ |
| 08400161 | W_Lance_353 | 08400036 | Lan109 | 112 | Veil of Lightning |
| 08400162 | W_Lance_354 | 08400036 | Lan109 | 113 | Veil of Lightning+ |
| 08400163 | W_Lance_355 | 08400036 | Lan109 | 114 | Verdant Lightning |
| 08400164 | W_Lance_356 | 0840001E | Lan071 | 118 | Volvi Sweep+ |
| 08400165 | W_Lance_357 | 0840001E | Lan071 | 119 | Volvi Swindler |
| 08400166 | W_Lance_358 | 0840001E | Lan071 | 120 | Volvi Swindler+ |
| 08400167 | W_Lance_359 | 0840002B | Lan086 | 124 | Heatstinger+ |
| 08400169 | W_Lance_361 | 0840002B | Lan086 | 125 | Heat Impaler |
| 0840016D | W_Lance_365 | 08400035 | Lan108 | 132 | Harbah Lance |
| 0840016E | W_Lance_366 | 08400035 | Lan108 | 133 | Harbah Lance+ |
| 0840016F | W_Lance_367 | 08400035 | Lan108 | 134 | Turbulent Lance |
| 08400170 | W_Lance_368 | 0840002F | Lan102 | 135 | Bone Claw Lance |
| 08400171 | W_Lance_369 | 0840002F | Lan102 | 136 | Bone Claw Lance+ |
| 08400172 | W_Lance_370 | 0840002F | Lan102 | 137 | Red Lord Lance |
| 08400173 | W_Lance_371 | 08400030 | Lan103 | 138 | Ceanataur Stinger |
| 08400174 | W_Lance_372 | 08400030 | Lan103 | 139 | Ceanataur Stinger+ |
| 08400175 | W_Lance_373 | 08400030 | Lan103 | 140 | Ceanataur Piercer |
| 08400176 | W_Lance_374 | 08400004 | Lan013 | 144 | Tigrex Lance+ |
| 08400177 | W_Lance_375 | 08400004 | Lan013 | 145 | Great Tigrex Lance |
| 08400178 | W_Lance_376 | 08400004 | Lan013 | 146 | Great Tigrex Lance+ |
| 08400179 | W_Lance_377 | 08400020 | Lan073 | 150 | Frosttooth |
| 0840017A | W_Lance_378 | 08400020 | Lan073 | 151 | Frosttooth+ |
| 0840017B | W_Lance_379 | 08400020 | Lan073 | 152 | Ivory Ice |
| 0840017C | W_Lance_380 | 08400009 | Lan030 | 156 | Datura Spear+ |
| 0840017D | W_Lance_381 | 08400009 | Lan030 | 157 | Datura Stellaspear |
| 0840017E | W_Lance_382 | 08400009 | Lan030 | 158 | Datura Stellaspear+ |
| 0840017F | W_Lance_383 | 08400000 | Lan001 | 162 | Spear of Prominence+ |
| 08400180 | W_Lance_384 | 08400000 | Lan001 | 163 | Lejeu Prominence |
| 08400181 | W_Lance_385 | 0840003E | Lan117 | 165 | Rosenranze |
| 08400182 | W_Lance_386 | 0840003E | Lan117 | 166 | Rosenranze+ |
| 08400183 | W_Lance_387 | 0840003E | Lan117 | 167 | Rosenbegierde |
| 08400184 | W_Lance_388 | 0840001B | Lan068 | 172 | Spiral Splash+ |
| 08400185 | W_Lance_389 | 0840001B | Lan068 | 173 | Spiral Vortex |
| 08400186 | W_Lance_390 | 0840001B | Lan068 | 174 | Spiral Vortex+ |
| 08400187 | W_Lance_391 | 0840003C | Lan115 | 175 | Golm Tower |
| 08400188 | W_Lance_392 | 0840003C | Lan115 | 176 | Golm Tower+ |
| 08400189 | W_Lance_393 | 0840003C | Lan115 | 177 | Gorkotos |
| 0840018A | W_Lance_394 | 0840001A | Lan067 | 181 | Rhenohasta+ |
| 0840018B | W_Lance_395 | 0840001A | Lan067 | 182 | Rhenoplos Spear |
| 0840018C | W_Lance_396 | 08400025 | Lan079 | 186 | Diablos Spear+ |
| 0840018D | W_Lance_397 | 08400025 | Lan079 | 187 | Cera Creos |
| 0840018E | W_Lance_398 | 08400025 | Lan079 | 188 | Cera Creos+ |
| 0840018F | W_Lance_399 | 08400008 | Lan029 | 192 | Kulu Skewer+ |
| 08400190 | W_Lance_400 | 08400008 | Lan029 | 193 | Kulu Katolos Spear |
| 08400191 | W_Lance_401 | 08400024 | Lan077 | 197 | Despot's Cacophony+ |
| 08400192 | W_Lance_402 | 08400024 | Lan077 | 198 | Oppressor's Genesis |
| 08400193 | W_Lance_403 | 08400019 | Lan065 | 203 | Great Azure+ |
| 08400195 | W_Lance_405 | 08400019 | Lan065 | 204 | Bandera Azul |
| 08400196 | W_Lance_406 | 0840000E | Lan054 | 208 | Sinister Shadespear+ |
| 08400197 | W_Lance_407 | 0840000E | Lan054 | 209 | Mighty Soulscreamer |
| 08400198 | W_Lance_408 | 08400038 | Lan111 | 210 | Devil's Deliverance |
| 08400199 | W_Lance_409 | 08400027 | Lan081 | 219 | Great Demon Lance+ |
| 0840019A | W_Lance_410 | 08400027 | Lan081 | 220 | Raging Demon Lance |
| 0840019B | W_Lance_411 | 08400010 | Lan056 | 225 | Skybore Twister |
| 0840019D | W_Lance_413 | 08400002 | Lan006 | 232 | Bazel Myniad Queentaker |
| 0840019E | W_Lance_414 | 08400039 | Lan112 | 233 | Bazel Rocket Rooksearer |
| 0840019F | W_Lance_415 | 08400011 | Lan057 | 228 | Skybore Discharge |
| 084001A1 | W_Lance_417 | 08400001 | Lan002 | 236 | Daora's Fang+ |
| 084001A2 | W_Lance_418 | 08400001 | Lan002 | 237 | Daora's Regulus |
| 084001A3 | W_Lance_419 | 08400026 | Lan080 | 240 | Teostra's Roar+ |
| 084001A4 | W_Lance_420 | 08400026 | Lan080 | 241 | Teostra's Fire |
| 084001A5 | W_Lance_421 | 08400028 | Lan083 | 244 | Crimson Sharpwing |
| 084001A6 | W_Lance_422 | 08400033 | Lan106 | 211 | Eiferschild |
| 084001A7 | W_Lance_423 | 08400033 | Lan106 | 212 | Eiferschild+ |
| 084001A8 | W_Lance_424 | 08400033 | Lan106 | 213 | Zornesschild |
| 084001A9 | W_Lance_425 | 08400034 | Lan107 | 214 | L'Égide |
| 084001AA | W_Lance_426 | 08400034 | Lan107 | 215 | Le Paladin |
| 084001AB | W_Lance_427 | 0840003D | Lan116 | 245 | Abyssal Icicle |
| 084001AC | W_Lance_428 | 08400031 | Lan104 | 221 | Demonlord Rajang |
| 084001AD | W_Lance_429 | 08400017 | Lan063 | 252 | Mighty Plegis+ |
| 084001AF | W_Lance_431 | 08400017 | Lan063 | 253 | Mycetic Stupor |
| 084001B0 | W_Lance_432 | 08400018 | Lan064 | 258 | Scorpion Lance+ |
| 084001B1 | W_Lance_433 | 08400018 | Lan064 | 259 | Hadrurus Lance |
| 084001B2 | W_Lance_434 | 08400016 | Lan062 | 263 | Classy Fragrance+ |
| 084001B4 | W_Lance_436 | 08400016 | Lan062 | 264 | Elegant Fragrance |
| 084001B5 | W_Lance_437 | 08400040 | Lan119 | 265 | Royal Order's Guard |
| 084001B7 | W_Lance_439 | 08400040 | Lan119 | 266 | Royal Order's Guard+ |
| 084001B8 | W_Lance_440 | 08400041 | Lan120 | 267 | Antique Machina L |
| 084001B9 | W_Lance_441 | 08400042 | Lan121 | 246 | Dark Lance |
| 084001BA | W_Lance_442 | 08400042 | Lan121 | 247 | Dark Lance+ |
| 084001BB | W_Lance_443 | 08400042 | Lan121 | 248 | Dark Spear |
| 084001BC | W_Lance_444 | 0840003F | Lan118 | 168 | Unknown |
| 084001BD | W_Lance_445 | 0840002E | Lan101 | 164 | Silver Prominence |
| 084001BF | W_Lance_447 | 08400032 | Lan105 | 80 | Dubhe's Asterism |
| 084001C6 | W_Lance_454 | 0840002C | Lan087 | 3 | Champion Lance II |
| 084001C7 | W_Lance_455 | 0840002C | Lan087 | 4 | Champion Lance III |
| 084001C8 | W_Lance_456 | 0840002C | Lan087 | 5 | Guardian Lance |
| 084001CC | W_Lance_460 | 08400043 | Lan122 | 284 | Unknown |

# Long Sword
| Weapon ID | Enum Name | Model ID | Model Name | Sort ID | Weapon Name |
| --- | --- | --- | --- | --- | --- |
| 08500000 | W_LongSword_000 | 08500005 | L_Swd019 | 59 | Iron Katana I |
| 08500001 | W_LongSword_001 | 08500005 | L_Swd019 | 60 | Iron Katana II |
| 08500002 | W_LongSword_002 | 08500005 | L_Swd019 | 61 | Iron Gospel |
| 08500003 | W_LongSword_003 | 08500014 | L_Swd059 | 88 | Eager Cleaver I |
| 08500004 | W_LongSword_004 | 08500014 | L_Swd059 | 89 | Eager Cleaver II |
| 08500005 | W_LongSword_005 | 08500014 | L_Swd059 | 90 | Devil Slicer |
| 08500006 | W_LongSword_006 | 08500015 | L_Swd060 | 33 | Guardian Sword I |
| 08500007 | W_LongSword_007 | 08500015 | L_Swd060 | 34 | Guardian Sword II |
| 08500008 | W_LongSword_008 | 08500015 | L_Swd060 | 35 | Imperial Sword |
| 08500009 | W_LongSword_009 | 08500016 | L_Swd061 | 99 | Chillblade I |
| 0850000A | W_LongSword_010 | 08500016 | L_Swd061 | 100 | Chillblade II |
| 0850000B | W_LongSword_011 | 08500016 | L_Swd061 | 101 | Rimeblossom |
| 0850000C | W_LongSword_012 | 08500006 | L_Swd021 | 62 | Keen Edge I |
| 0850000D | W_LongSword_013 | 08500006 | L_Swd021 | 63 | Keen Edge II |
| 0850000E | W_LongSword_014 | 08500006 | L_Swd021 | 64 | Julienne Blade |
| 0850000F | W_LongSword_015 | 08500007 | L_Swd024 | 162 | Bone Scythe I |
| 08500010 | W_LongSword_016 | 08500007 | L_Swd024 | 163 | Bone Scythe II |
| 08500011 | W_LongSword_017 | 08500007 | L_Swd024 | 164 | Bone Reaper |
| 08500012 | W_LongSword_018 | 08500017 | L_Swd062 | 211 | Dark Scythe I |
| 08500013 | W_LongSword_019 | 08500017 | L_Swd062 | 212 | Tormentor |
| 08500014 | W_LongSword_020 | 08500018 | L_Swd063 | 125 | Serrated Jaw I |
| 08500015 | W_LongSword_021 | 08500018 | L_Swd063 | 126 | Serrated Jaw II |
| 08500016 | W_LongSword_022 | 08500018 | L_Swd063 | 127 | Serrated Maw |
| 08500017 | W_LongSword_023 | 08500019 | L_Swd064 | 222 | Scythe of Menace I |
| 08500018 | W_LongSword_024 | 08500019 | L_Swd064 | 223 | Scythe of Menace II |
| 08500019 | W_LongSword_025 | 08500019 | L_Swd064 | 224 | Big Menacing Scythe |
| 0850001A | W_LongSword_026 | 0850000C | L_Swd050 | 6 | Kamura Blade I |
| 0850001B | W_LongSword_027 | 0850000C | L_Swd050 | 7 | Kamura Blade II |
| 0850001C | W_LongSword_028 | 0850000C | L_Swd050 | 8 | Kamura Blade III |
| 0850001D | W_LongSword_029 | 0850000C | L_Swd050 | 9 | Kamura Blade IV |
| 0850001E | W_LongSword_030 | 0850000C | L_Swd050 | 10 | Kamura Blade V |
| 0850001F | W_LongSword_031 | 0850000C | L_Swd050 | 11 | Kamura Ninja Blade |
| 08500020 | W_LongSword_032 | 0850002D | L_Swd089 | 287 | Rampage Blade I |
| 08500021 | W_LongSword_033 | 0850002D | L_Swd089 | 288 | Rampage Blade II |
| 08500022 | W_LongSword_034 | 0850002D | L_Swd089 | 289 | Rampage Blade III |
| 08500023 | W_LongSword_035 | 0850002D | L_Swd089 | 292 | Rampage Blade S |
| 08500024 | W_LongSword_036 | 0850002C | L_Swd088 | 279 | Hand-Me-Down Sword I |
| 08500025 | W_LongSword_037 | 0850002C | L_Swd088 | 280 | Hand-Me-Down Sword II |
| 08500026 | W_LongSword_038 | 0850002C | L_Swd088 | 281 | Kamura's Inheritance |
| 08500027 | W_LongSword_039 | 0850001A | L_Swd067 | 273 | Cawscythe I |
| 08500028 | W_LongSword_040 | 0850001A | L_Swd067 | 274 | Cawscythe II |
| 08500029 | W_LongSword_041 | 0850001A | L_Swd067 | 275 | Cawscythe III |
| 0850002A | W_LongSword_042 | 0850001A | L_Swd067 | 276 | Squawkscythe |
| 0850002B | W_LongSword_043 | 0850000D | L_Swd051 | 206 | Wind Thief Scimitar I |
| 0850002C | W_LongSword_044 | 0850000D | L_Swd051 | 207 | Wind Thief Scimitar II |
| 0850002D | W_LongSword_045 | 0850000D | L_Swd051 | 208 | Gale Scimitar |
| 0850002E | W_LongSword_046 | 0850000E | L_Swd052 | 22 | Aknosom Sabre I |
| 0850002F | W_LongSword_047 | 0850000E | L_Swd052 | 23 | Aknosom Sabre II |
| 08500030 | W_LongSword_048 | 0850000E | L_Swd052 | 24 | Daybreak Blade |
| 08500031 | W_LongSword_049 | 0850000F | L_Swd053 | 183 | Frilled Slash I |
| 08500032 | W_LongSword_050 | 0850000F | L_Swd053 | 184 | Frilled Slash II |
| 08500033 | W_LongSword_051 | 0850000F | L_Swd053 | 185 | Illusory Frilled Slash |
| 08500034 | W_LongSword_052 | 08500010 | L_Swd054 | 228 | Sinister Long Sword I |
| 08500035 | W_LongSword_053 | 08500010 | L_Swd054 | 229 | Sinister Long Sword II |
| 08500036 | W_LongSword_054 | 08500010 | L_Swd054 | 230 | Sinister Shade Sword |
| 08500037 | W_LongSword_055 | 08500011 | L_Swd055 | 50 | Almudron Blade I |
| 08500038 | W_LongSword_056 | 08500011 | L_Swd055 | 51 | Almudron Blade II |
| 08500039 | W_LongSword_057 | 08500011 | L_Swd055 | 52 | Doom Bringer Blade |
| 0850003A | W_LongSword_058 | 08500012 | L_Swd056 | 245 | Azure Elder Long Sword I |
| 0850003B | W_LongSword_059 | 08500012 | L_Swd056 | 246 | Azure Elder Long Sword II |
| 0850003C | W_LongSword_060 | 08500012 | L_Swd056 | 247 | Abyssal Gale Sword |
| 0850003D | W_LongSword_061 | 08500013 | L_Swd057 | 249 | Thunderbolt Long Sword I |
| 0850003E | W_LongSword_062 | 08500013 | L_Swd057 | 250 | Abyssal Storm Sword |
| 0850003F | W_LongSword_063 | 0850002B | L_Swd087 | 269 | Redwing Long Sword I |
| 08500040 | W_LongSword_064 | 0850002B | L_Swd087 | 270 | Reddnaught Blade |
| 08500041 | W_LongSword_065 | 0850001B | L_Swd068 | 177 | Anteka Blade I |
| 08500042 | W_LongSword_066 | 0850001B | L_Swd068 | 178 | Anteka Blade II |
| 08500043 | W_LongSword_067 | 0850001B | L_Swd068 | 179 | Anteka Rack |
| 08500044 | W_LongSword_068 | 0850001C | L_Swd069 | 201 | Arzuros Naginata I |
| 08500045 | W_LongSword_069 | 0850001C | L_Swd069 | 202 | Arzuros Naginata II |
| 08500046 | W_LongSword_070 | 0850001C | L_Swd069 | 203 | Arzuros Strikequill |
| 08500047 | W_LongSword_071 | 0850001D | L_Swd070 | 157 | Ananta Blade I |
| 08500048 | W_LongSword_072 | 0850001D | L_Swd070 | 158 | Ananta Blade II |
| 08500049 | W_LongSword_073 | 0850001D | L_Swd070 | 159 | Shadow Slasher |
| 0850004A | W_LongSword_074 | 0850001E | L_Swd071 | 28 | Ivory Rabbit I |
| 0850004B | W_LongSword_075 | 0850001E | L_Swd071 | 29 | Ivory Rabbit II |
| 0850004C | W_LongSword_076 | 0850001E | L_Swd071 | 30 | Iced Rabbit |
| 0850004D | W_LongSword_077 | 0850001F | L_Swd072 | 128 | Canine Katana I |
| 0850004E | W_LongSword_078 | 0850001F | L_Swd072 | 129 | Canine Katana II |
| 0850004F | W_LongSword_079 | 0850001F | L_Swd072 | 130 | Gnash Katana |
| 08500050 | W_LongSword_080 | 08500020 | L_Swd073 | 152 | Wroggi Sword I |
| 08500051 | W_LongSword_081 | 08500020 | L_Swd073 | 153 | Wroggi Sword II |
| 08500052 | W_LongSword_082 | 08500020 | L_Swd073 | 154 | Poison Barb |
| 08500053 | W_LongSword_083 | 08500008 | L_Swd030 | 94 | Kulu Katana I |
| 08500054 | W_LongSword_084 | 08500008 | L_Swd030 | 95 | Kulu Katana II |
| 08500055 | W_LongSword_085 | 08500008 | L_Swd030 | 96 | Kulu Slicer |
| 08500056 | W_LongSword_086 | 08500021 | L_Swd074 | 192 | Drowning Shaft I |
| 08500057 | W_LongSword_087 | 08500021 | L_Swd074 | 193 | Drowning Shaft II |
| 08500058 | W_LongSword_088 | 08500021 | L_Swd074 | 194 | Douser Bardiche |
| 08500059 | W_LongSword_089 | 08500022 | L_Swd075 | 39 | Castello Saif I |
| 0850005A | W_LongSword_090 | 08500022 | L_Swd075 | 40 | Castello Saif II |
| 0850005B | W_LongSword_091 | 08500022 | L_Swd075 | 41 | Castellum Long Sword |
| 0850005C | W_LongSword_092 | 08500009 | L_Swd031 | 171 | Jyura Saber I |
| 0850005D | W_LongSword_093 | 08500009 | L_Swd031 | 172 | Jyura Saber II |
| 0850005E | W_LongSword_094 | 08500009 | L_Swd031 | 173 | Jyura Reaver |
| 0850005F | W_LongSword_095 | 08500023 | L_Swd076 | 45 | Gigant Makra I |
| 08500060 | W_LongSword_096 | 08500023 | L_Swd076 | 46 | Gigant Makra II |
| 08500061 | W_LongSword_097 | 08500023 | L_Swd076 | 47 | Titanic Makra |
| 08500062 | W_LongSword_098 | 08500002 | L_Swd007 | 108 | Wyvern Blade Verde I |
| 08500063 | W_LongSword_099 | 08500002 | L_Swd007 | 109 | Wyvern Blade Verde II |
| 08500064 | W_LongSword_100 | 08500002 | L_Swd007 | 110 | Wyvern Blade Holly |
| 08500065 | W_LongSword_101 | 08500024 | L_Swd077 | 146 | Bastine Edge I |
| 08500066 | W_LongSword_102 | 08500024 | L_Swd077 | 147 | Bastine Edge II |
| 08500067 | W_LongSword_103 | 08500024 | L_Swd077 | 148 | Bastizan Edge |
| 08500068 | W_LongSword_104 | 0850000A | L_Swd032 | 165 | Spark Slicer I |
| 08500069 | W_LongSword_105 | 0850000A | L_Swd032 | 166 | Spark Slicer II |
| 0850006A | W_LongSword_106 | 0850000A | L_Swd032 | 167 | Shocking Slicer |
| 0850006B | W_LongSword_107 | 0850000B | L_Swd033 | 140 | Flammenschwert I |
| 0850006C | W_LongSword_108 | 0850000B | L_Swd033 | 141 | Flammenschwert II |
| 0850006D | W_LongSword_109 | 0850000B | L_Swd033 | 142 | Fervid Flammenschwert |
| 0850006E | W_LongSword_110 | 08500004 | L_Swd015 | 81 | Hidden Saber I |
| 0850006F | W_LongSword_111 | 08500004 | L_Swd015 | 82 | Hidden Saber II |
| 08500070 | W_LongSword_112 | 08500004 | L_Swd015 | 83 | Deepest Night |
| 08500071 | W_LongSword_113 | 08500025 | L_Swd079 | 74 | Kakaru Kumo Naki I |
| 08500072 | W_LongSword_114 | 08500025 | L_Swd079 | 75 | Kakaru Kumo Naki II |
| 08500073 | W_LongSword_115 | 08500025 | L_Swd079 | 76 | Tamonowo |
| 08500074 | W_LongSword_116 | 08500000 | L_Swd003 | 119 | Wyvern Blade Blood I |
| 08500075 | W_LongSword_117 | 08500000 | L_Swd003 | 120 | Wyvern Blade Blood II |
| 08500076 | W_LongSword_118 | 08500000 | L_Swd003 | 121 | Wyvern Blade Maple |
| 08500077 | W_LongSword_119 | 08500026 | L_Swd080 | 17 | Usurper Boltslicer I |
| 08500078 | W_LongSword_120 | 08500026 | L_Swd080 | 18 | Usurper Boltslicer II |
| 08500079 | W_LongSword_121 | 08500026 | L_Swd080 | 19 | Despot Boltbreaker |
| 0850007A | W_LongSword_122 | 08500003 | L_Swd014 | 68 | Tigrine Edge I |
| 0850007B | W_LongSword_123 | 08500003 | L_Swd014 | 69 | Tigrine Edge II |
| 0850007C | W_LongSword_124 | 08500003 | L_Swd014 | 70 | Tigrine Need |
| 0850007D | W_LongSword_125 | 08500027 | L_Swd082 | 257 | Icesteel Blade I |
| 0850007E | W_LongSword_126 | 08500027 | L_Swd082 | 258 | Daora's Raid |
| 0850007F | W_LongSword_127 | 08500028 | L_Swd083 | 261 | Imperial Saber I |
| 08500080 | W_LongSword_128 | 08500028 | L_Swd083 | 262 | Imperial Shimmer |
| 08500081 | W_LongSword_129 | 08500029 | L_Swd084 | 265 | Mirage Finsword I |
| 08500082 | W_LongSword_130 | 08500029 | L_Swd084 | 266 | Phantom Mirage |
| 08500083 | W_LongSword_131 | 0850002A | L_Swd085 | 239 | Demon Halberd I |
| 08500084 | W_LongSword_132 | 0850002A | L_Swd085 | 240 | Demon Halberd II |
| 08500085 | W_LongSword_133 | 0850002A | L_Swd085 | 241 | Great Demon Halberd |
| 08500086 | W_LongSword_134 | 08500001 | L_Swd006 | 252 | Rookslayer Saber I |
| 08500087 | W_LongSword_135 | 08500001 | L_Swd006 | 253 | Rookslayer Saber II |
| 08500088 | W_LongSword_136 | 08500001 | L_Swd006 | 254 | Bazel Varga Rookslayer |
| 08500089 | W_LongSword_137 | 0850002D | L_Swd089 | 290 | Rampage Blade IV |
| 0850008A | W_LongSword_138 | 0850002D | L_Swd089 | 291 | Rampage Blade V |
| 0850008B | W_LongSword_139 | 0850002F | L_Swd091 | 1 | Defender Long Sword I |
| 0850008C | W_LongSword_140 | 0850002F | L_Swd091 | 2 | Champion Long Sword |
| 0850008D | W_LongSword_141 | 0850002E | L_Swd090 | 293 | Azure Star Blade I |
| 0850008E | W_LongSword_142 | 0850002E | L_Swd090 | 294 | Azure Star "Dragon Dance" |
| 0850012C | W_LongSword_300 | 08500030 | L_Swd100 | 12 | Kamura Warrior Rapier |
| 0850012D | W_LongSword_301 | 08500030 | L_Swd100 | 13 | Kamura Warrior Rapier+ |
| 0850012E | W_LongSword_302 | 08500030 | L_Swd100 | 14 | Fine Kamura Rapier |
| 0850012F | W_LongSword_303 | 08500026 | L_Swd080 | 20 | Despot Boltbreaker+ |
| 08500130 | W_LongSword_304 | 08500026 | L_Swd080 | 21 | Oppressor's Abyss |
| 08500131 | W_LongSword_305 | 0850000E | L_Swd052 | 25 | Dayspring Blade |
| 08500132 | W_LongSword_306 | 0850000E | L_Swd052 | 26 | Dayspring Blade+ |
| 08500133 | W_LongSword_307 | 0850000E | L_Swd052 | 27 | Dawnlight Blade |
| 08500134 | W_LongSword_308 | 0850001E | L_Swd071 | 31 | Iced Rabbit+ |
| 08500135 | W_LongSword_309 | 0850001E | L_Swd071 | 32 | Inaba's Thorns |
| 08500136 | W_LongSword_310 | 08500015 | L_Swd060 | 36 | Imperial Sword II |
| 08500137 | W_LongSword_311 | 08500015 | L_Swd060 | 37 | Imperial Sword III |
| 08500138 | W_LongSword_312 | 08500015 | L_Swd060 | 38 | Adamantine Lodestar |
| 08500139 | W_LongSword_313 | 08500040 | L_Swd116 | 15 | Duke's Sinclair |
| 0850013A | W_LongSword_314 | 08500040 | L_Swd116 | 16 | Fissureforce |
| 0850013B | W_LongSword_315 | 08500022 | L_Swd075 | 42 | Barroth Castillo |
| 0850013C | W_LongSword_316 | 08500022 | L_Swd075 | 43 | Barroth Castillo+ |
| 0850013D | W_LongSword_317 | 08500022 | L_Swd075 | 44 | Barroth Velberg |
| 0850013E | W_LongSword_318 | 08500023 | L_Swd076 | 48 | Titanic Makra+ |
| 0850013F | W_LongSword_319 | 08500023 | L_Swd076 | 49 | Makra's Basalt |
| 08500140 | W_LongSword_320 | 08500011 | L_Swd055 | 53 | Death Bringer Blade |
| 08500141 | W_LongSword_321 | 08500011 | L_Swd055 | 54 | Death Bringer Blade+ |
| 08500142 | W_LongSword_322 | 08500011 | L_Swd055 | 55 | Abyss Bringer Blade |
| 08500143 | W_LongSword_323 | 0850003E | L_Swd114 | 56 | Magma Disaster |
| 08500144 | W_LongSword_324 | 0850003E | L_Swd114 | 58 | Volcanic Apocalypse |
| 08500148 | W_LongSword_328 | 0850003A | L_Swd110 | 65 | Wyvern Blade "Peridot" |
| 08500149 | W_LongSword_329 | 0850003A | L_Swd110 | 66 | Wyvern Blade "Peridot"+ |
| 0850014A | W_LongSword_330 | 0850003A | L_Swd110 | 67 | Wyvern Blade "Alexa" |
| 0850014B | W_LongSword_331 | 08500003 | L_Swd014 | 71 | Tigrine Need+ |
| 0850014C | W_LongSword_332 | 08500003 | L_Swd014 | 72 | Desperate Roar |
| 0850014D | W_LongSword_333 | 08500003 | L_Swd014 | 73 | Desperate Roar+ |
| 0850014E | W_LongSword_334 | 08500025 | L_Swd079 | 77 | Tamonowo+ |
| 0850014F | W_LongSword_335 | 08500025 | L_Swd079 | 78 | Tamonowo Zekkarei |
| 08500150 | W_LongSword_336 | 08500025 | L_Swd079 | 79 | Tamonowo Zekkarei+ |
| 08500151 | W_LongSword_337 | 0850003B | L_Swd111 | 80 | Unknown |
| 08500152 | W_LongSword_338 | 08500004 | L_Swd015 | 84 | Darkest Night |
| 08500153 | W_LongSword_339 | 08500004 | L_Swd015 | 85 | Darkest Night+ |
| 08500154 | W_LongSword_340 | 08500004 | L_Swd015 | 86 | Avidya Saber |
| 08500155 | W_LongSword_341 | 08500014 | L_Swd059 | 91 | Devil Slicer+ |
| 08500156 | W_LongSword_342 | 08500014 | L_Swd059 | 92 | True Devil Slicer |
| 08500157 | W_LongSword_343 | 08500014 | L_Swd059 | 93 | True Devil Slicer+ |
| 08500158 | W_LongSword_344 | 08500008 | L_Swd030 | 97 | Kulu Slicer+ |
| 08500159 | W_LongSword_345 | 08500008 | L_Swd030 | 98 | Kulu Katolos Seif |
| 0850015A | W_LongSword_346 | 08500016 | L_Swd061 | 102 | Icebloom |
| 0850015B | W_LongSword_347 | 08500016 | L_Swd061 | 103 | Icebloom+ |
| 0850015C | W_LongSword_348 | 08500016 | L_Swd061 | 104 | Frostveldt |
| 0850015D | W_LongSword_349 | 08500041 | L_Swd117 | 105 | Frostmoon Paleblade |
| 0850015E | W_LongSword_350 | 08500041 | L_Swd117 | 106 | Frostmoon Paleblade+ |
| 0850015F | W_LongSword_351 | 08500041 | L_Swd117 | 107 | Moonbrand "Lua Cheia" |
| 08500160 | W_LongSword_352 | 08500002 | L_Swd007 | 111 | Wyvern Blade Holly+ |
| 08500161 | W_LongSword_353 | 08500002 | L_Swd007 | 112 | Wyvern Blade "Jade" |
| 08500162 | W_LongSword_354 | 08500002 | L_Swd007 | 113 | Wyvern Blade "Jade"+ |
| 08500163 | W_LongSword_355 | 08500044 | L_Swd120 | 115 | Rosenfader |
| 08500164 | W_LongSword_356 | 08500044 | L_Swd120 | 116 | Rosenfader+ |
| 08500165 | W_LongSword_357 | 08500044 | L_Swd120 | 117 | Rosenhimmel |
| 08500166 | W_LongSword_358 | 08500000 | L_Swd003 | 122 | Wyvern Blade "Maple"+ |
| 08500167 | W_LongSword_359 | 08500000 | L_Swd003 | 123 | Wyvern Blade "Scarlet" |
| 08500168 | W_LongSword_360 | 0850001F | L_Swd072 | 131 | Gnash Katana+ |
| 08500169 | W_LongSword_361 | 0850001F | L_Swd072 | 132 | Sunderer |
| 0850016A | W_LongSword_362 | 0850001F | L_Swd072 | 133 | Sunderer+ |
| 0850016B | W_LongSword_363 | 08500039 | L_Swd109 | 134 | Khanga Edge |
| 0850016C | W_LongSword_364 | 08500039 | L_Swd109 | 135 | Khanga Edge+ |
| 0850016D | W_LongSword_365 | 08500039 | L_Swd109 | 136 | Khanga Rebellion |
| 0850016E | W_LongSword_366 | 08500048 | L_Swd124 | 137 | Black Katana Mk.I |
| 0850016F | W_LongSword_367 | 08500048 | L_Swd124 | 138 | Black Katana Mk.I+ |
| 08500170 | W_LongSword_368 | 08500048 | L_Swd124 | 139 | Final Black Katana |
| 08500171 | W_LongSword_369 | 0850000B | L_Swd033 | 143 | Fervid Flammenschwert+ |
| 08500172 | W_LongSword_370 | 0850000B | L_Swd033 | 144 | Lohenschwert |
| 08500173 | W_LongSword_371 | 0850000B | L_Swd033 | 145 | Lohenschwert+ |
| 08500174 | W_LongSword_372 | 08500024 | L_Swd077 | 149 | Bastiana Saber |
| 08500175 | W_LongSword_373 | 08500024 | L_Swd077 | 150 | Bastiana Saber+ |
| 08500176 | W_LongSword_374 | 08500024 | L_Swd077 | 151 | Amberfang Gelfidall |
| 08500177 | W_LongSword_375 | 08500020 | L_Swd073 | 155 | Poison Barb+ |
| 08500178 | W_LongSword_376 | 08500020 | L_Swd073 | 156 | Belladonna's Bite |
| 08500179 | W_LongSword_377 | 0850001D | L_Swd070 | 160 | Shadow Slasher+ |
| 0850017A | W_LongSword_378 | 0850001D | L_Swd070 | 161 | Spiritbinder |
| 0850017B | W_LongSword_379 | 0850000A | L_Swd032 | 168 | Shocking Slicer+ |
| 0850017C | W_LongSword_380 | 0850000A | L_Swd032 | 169 | Shockstrike |
| 0850017D | W_LongSword_381 | 0850000A | L_Swd032 | 170 | Shockstrike+ |
| 0850017E | W_LongSword_382 | 08500009 | L_Swd031 | 174 | Jyura Reaver+ |
| 0850017F | W_LongSword_383 | 08500009 | L_Swd031 | 175 | Valtos Slough |
| 08500180 | W_LongSword_384 | 08500009 | L_Swd031 | 176 | Valtos Slough+ |
| 08500181 | W_LongSword_385 | 0850001B | L_Swd068 | 180 | Great Anteka Blade |
| 08500182 | W_LongSword_386 | 0850001B | L_Swd068 | 181 | Great Anteka Blade+ |
| 08500183 | W_LongSword_387 | 0850001B | L_Swd068 | 182 | King Anteka Blade |
| 08500184 | W_LongSword_388 | 0850000F | L_Swd053 | 186 | Illusory Frilled Slash+ |
| 08500185 | W_LongSword_389 | 0850000F | L_Swd053 | 187 | Nightmare Frilled Slash |
| 08500186 | W_LongSword_390 | 0850000F | L_Swd053 | 188 | Nightmare Frilled Slash+ |
| 08500187 | W_LongSword_391 | 0850003D | L_Swd113 | 189 | Bloom Snow Slash |
| 08500188 | W_LongSword_392 | 0850003D | L_Swd113 | 190 | Bloom Snow Slash+ |
| 08500189 | W_LongSword_393 | 0850003D | L_Swd113 | 191 | Flicker Blizzard Slash |
| 0850018A | W_LongSword_394 | 08500021 | L_Swd074 | 195 | Douser Bardiche+ |
| 0850018B | W_LongSword_395 | 08500021 | L_Swd074 | 196 | Wasserfallis |
| 0850018C | W_LongSword_396 | 08500021 | L_Swd074 | 197 | Wasserfallis+ |
| 0850018D | W_LongSword_397 | 08500042 | L_Swd118 | 198 | Golm Cutter |
| 0850018E | W_LongSword_398 | 08500042 | L_Swd118 | 199 | Golm Cutter+ |
| 0850018F | W_LongSword_399 | 08500042 | L_Swd118 | 200 | Titanfeller |
| 08500190 | W_LongSword_400 | 0850001C | L_Swd069 | 204 | Arzuros Strikequill+ |
| 08500191 | W_LongSword_401 | 0850001C | L_Swd069 | 205 | Arzuros Telltail |
| 08500192 | W_LongSword_402 | 0850000D | L_Swd051 | 209 | Gale Scimitar+ |
| 08500193 | W_LongSword_403 | 0850000D | L_Swd051 | 210 | Reaper Blade Boldus |
| 08500194 | W_LongSword_404 | 08500017 | L_Swd062 | 213 | Tormentor+ |
| 08500195 | W_LongSword_405 | 08500017 | L_Swd062 | 214 | Darkness Within |
| 08500196 | W_LongSword_406 | 08500017 | L_Swd062 | 215 | Darkness Within+ |
| 08500197 | W_LongSword_407 | 08500033 | L_Swd103 | 216 | Crab Cutter |
| 08500198 | W_LongSword_408 | 08500033 | L_Swd103 | 217 | Crab Cutter+ |
| 08500199 | W_LongSword_409 | 08500033 | L_Swd103 | 218 | Daimyo Cutter |
| 0850019A | W_LongSword_410 | 08500034 | L_Swd104 | 219 | Ceanataur Cutter |
| 0850019B | W_LongSword_411 | 08500034 | L_Swd104 | 220 | Ceanataur Cutter+ |
| 0850019C | W_LongSword_412 | 08500034 | L_Swd104 | 221 | Killer's Sickle |
| 0850019D | W_LongSword_413 | 08500019 | L_Swd064 | 225 | Jinxmonger |
| 0850019E | W_LongSword_414 | 08500019 | L_Swd064 | 226 | Jinxmonger+ |
| 085001A0 | W_LongSword_416 | 08500019 | L_Swd064 | 227 | Malicemonger |
| 085001A1 | W_LongSword_417 | 08500010 | L_Swd054 | 231 | Sinister Shade Sword+ |
| 085001A2 | W_LongSword_418 | 08500010 | L_Swd054 | 232 | Tormented Shade Sword |
| 085001A3 | W_LongSword_419 | 0850003C | L_Swd112 | 233 | Devil's Deal |
| 085001A4 | W_LongSword_420 | 0850002A | L_Swd085 | 242 | Great Demon Halberd+ |
| 085001A5 | W_LongSword_421 | 0850002A | L_Swd085 | 243 | Evil Demon Halberd |
| 085001A6 | W_LongSword_422 | 08500012 | L_Swd056 | 248 | Pandemonium |
| 085001A8 | W_LongSword_424 | 08500001 | L_Swd006 | 255 | Bazel Jarre Blazer |
| 085001A9 | W_LongSword_425 | 0850003F | L_Swd115 | 256 | Bazel Prozio Rooksearer |
| 085001AA | W_LongSword_426 | 08500013 | L_Swd057 | 251 | Torrential Hail |
| 085001AC | W_LongSword_428 | 08500027 | L_Swd082 | 259 | Daora's Raid+ |
| 085001AD | W_LongSword_429 | 08500027 | L_Swd082 | 260 | Daora's Storm |
| 085001AE | W_LongSword_430 | 08500028 | L_Swd083 | 263 | Imperial Shimmer+ |
| 085001AF | W_LongSword_431 | 08500028 | L_Swd083 | 264 | Imperial Flickerflame |
| 085001B0 | W_LongSword_432 | 08500029 | L_Swd084 | 267 | Phantom Mirage+ |
| 085001B1 | W_LongSword_433 | 08500029 | L_Swd084 | 268 | Skulduggery |
| 085001B2 | W_LongSword_434 | 0850002B | L_Swd087 | 271 | Red Flash |
| 085001B3 | W_LongSword_435 | 08500037 | L_Swd107 | 234 | Stahlfakt |
| 085001B4 | W_LongSword_436 | 08500037 | L_Swd107 | 235 | Stahlfakt+ |
| 085001B5 | W_LongSword_437 | 08500037 | L_Swd107 | 236 | Stahlurteil |
| 085001B6 | W_LongSword_438 | 08500038 | L_Swd108 | 237 | La Justicière |
| 085001B7 | W_LongSword_439 | 08500038 | L_Swd108 | 238 | Le Décalogue |
| 085001B8 | W_LongSword_440 | 08500043 | L_Swd119 | 272 | Abyssal Flicker |
| 085001B9 | W_LongSword_441 | 08500035 | L_Swd105 | 244 | Demonlord Halberd |
| 085001BA | W_LongSword_442 | 0850001A | L_Swd067 | 277 | Squawkscythe+ |
| 085001BC | W_LongSword_444 | 0850001A | L_Swd067 | 278 | Screakscythe |
| 085001BD | W_LongSword_445 | 0850002C | L_Swd088 | 282 | Kamura's Inheritance+ |
| 085001BF | W_LongSword_447 | 0850002C | L_Swd088 | 283 | Kamura's Legacy |
| 085001C0 | W_LongSword_448 | 08500046 | L_Swd122 | 284 | Royal Order's Claymore |
| 085001C2 | W_LongSword_450 | 08500046 | L_Swd122 | 285 | Royal Order's Claymore+ |
| 085001C3 | W_LongSword_451 | 08500047 | L_Swd123 | 286 | Antique Machina LS |
| 085001C4 | W_LongSword_452 | 08500045 | L_Swd121 | 118 | Unknown |
| 085001C5 | W_LongSword_453 | 08500032 | L_Swd102 | 124 | Wyvern Blade "Pale" |
| 085001C6 | W_LongSword_454 | 08500031 | L_Swd101 | 114 | Wyvern Blade "Luna" |
| 085001C8 | W_LongSword_456 | 08500036 | L_Swd106 | 87 | Megrez's Asterism |
| 085001CF | W_LongSword_463 | 0850002F | L_Swd091 | 3 | Champion Long Sword II |
| 085001D0 | W_LongSword_464 | 0850002F | L_Swd091 | 4 | Champion Long Sword III |
| 085001D1 | W_LongSword_465 | 0850002F | L_Swd091 | 5 | Guardian Long Sword |
| 085001D2 | W_LongSword_466 | 0850003E | L_Swd114 | 57 | Magma Disaster+ |
| 085001D6 | W_LongSword_470 | 08500049 | L_Swd125 | 306 | Unknown |

# Switch Axe
| Weapon ID | Enum Name | Model ID | Model Name | Sort ID | Weapon Name |
| --- | --- | --- | --- | --- | --- |
| 08600000 | W_SlashAxe_000 | 08600010 | S_Axe057 | 66 | Elite Switch Axe I |
| 08600001 | W_SlashAxe_001 | 08600010 | S_Axe057 | 67 | Elite Switch Axe II |
| 08600002 | W_SlashAxe_002 | 08600010 | S_Axe057 | 68 | Czar Switch Axe |
| 08600003 | W_SlashAxe_003 | 08600011 | S_Axe058 | 98 | The Shredder I |
| 08600004 | W_SlashAxe_004 | 08600011 | S_Axe058 | 99 | The Shredder II |
| 08600005 | W_SlashAxe_005 | 08600011 | S_Axe058 | 100 | The Power Shredder |
| 08600006 | W_SlashAxe_006 | 08600012 | S_Axe059 | 107 | Ash Drache I |
| 08600007 | W_SlashAxe_007 | 08600012 | S_Axe059 | 108 | Ash Drache II |
| 08600008 | W_SlashAxe_008 | 08600012 | S_Axe059 | 109 | Fall Drache |
| 08600009 | W_SlashAxe_009 | 08600005 | S_Axe017 | 63 | Proto Iron Axe I |
| 0860000A | W_SlashAxe_010 | 08600005 | S_Axe017 | 64 | Proto Iron Axe II |
| 0860000B | W_SlashAxe_011 | 08600005 | S_Axe017 | 65 | Improved Steel Axe |
| 0860000C | W_SlashAxe_012 | 08600013 | S_Axe060 | 92 | General's Strongaxe I |
| 0860000D | W_SlashAxe_013 | 08600013 | S_Axe060 | 93 | General's Strongaxe II |
| 0860000E | W_SlashAxe_014 | 08600013 | S_Axe060 | 94 | Conqueress |
| 0860000F | W_SlashAxe_015 | 08600006 | S_Axe019 | 141 | Bone Axe I |
| 08600010 | W_SlashAxe_016 | 08600006 | S_Axe019 | 142 | Bone Axe II |
| 08600011 | W_SlashAxe_017 | 08600006 | S_Axe019 | 143 | Daidalos Axe |
| 08600012 | W_SlashAxe_018 | 08600014 | S_Axe061 | 144 | Power Gasher I |
| 08600013 | W_SlashAxe_019 | 08600014 | S_Axe061 | 145 | Power Gasher II |
| 08600014 | W_SlashAxe_020 | 08600014 | S_Axe061 | 146 | Maximal Gasher |
| 08600015 | W_SlashAxe_021 | 08600009 | S_Axe050 | 6 | Kamura Iron Axe I |
| 08600016 | W_SlashAxe_022 | 08600009 | S_Axe050 | 7 | Kamura Iron Axe II |
| 08600017 | W_SlashAxe_023 | 08600009 | S_Axe050 | 8 | Kamura Iron Axe III |
| 08600018 | W_SlashAxe_024 | 08600009 | S_Axe050 | 9 | Kamura Iron Axe IV |
| 08600019 | W_SlashAxe_025 | 08600009 | S_Axe050 | 10 | Kamura Iron Axe V |
| 0860001A | W_SlashAxe_026 | 08600009 | S_Axe050 | 11 | Kamura Ninja Axe |
| 0860001B | W_SlashAxe_027 | 0860002B | S_Axe087 | 281 | Rampage Slicer I |
| 0860001C | W_SlashAxe_028 | 0860002B | S_Axe087 | 282 | Rampage Slicer II |
| 0860001D | W_SlashAxe_029 | 0860002B | S_Axe087 | 283 | Rampage Slicer III |
| 0860001E | W_SlashAxe_030 | 0860002B | S_Axe087 | 286 | Rampage Slicer S |
| 0860001F | W_SlashAxe_031 | 0860002A | S_Axe086 | 258 | Origami Axe I |
| 08600020 | W_SlashAxe_032 | 0860002A | S_Axe086 | 259 | Origami Axe II |
| 08600021 | W_SlashAxe_033 | 0860002A | S_Axe086 | 260 | Petal Cloud |
| 08600022 | W_SlashAxe_034 | 08600015 | S_Axe062 | 263 | Grim Cat I |
| 08600023 | W_SlashAxe_035 | 08600015 | S_Axe062 | 264 | Grim Cat II |
| 08600024 | W_SlashAxe_036 | 08600015 | S_Axe062 | 265 | Grimmige Katze |
| 08600025 | W_SlashAxe_037 | 08600016 | S_Axe063 | 268 | Infernal Axe I |
| 08600026 | W_SlashAxe_038 | 08600016 | S_Axe063 | 269 | Infernal Axe II |
| 08600027 | W_SlashAxe_039 | 08600016 | S_Axe063 | 270 | Hellish Edge |
| 08600028 | W_SlashAxe_040 | 08600029 | S_Axe085 | 273 | Sleepy Shellslice I |
| 08600029 | W_SlashAxe_041 | 08600029 | S_Axe085 | 274 | Sleepy Shellslice II |
| 0860002A | W_SlashAxe_042 | 08600029 | S_Axe085 | 275 | Schale Batis |
| 0860002B | W_SlashAxe_043 | 0860000A | S_Axe051 | 122 | Axenosom I |
| 0860002C | W_SlashAxe_044 | 0860000A | S_Axe051 | 123 | Axenosom II |
| 0860002D | W_SlashAxe_045 | 0860000A | S_Axe051 | 124 | Axenosom III |
| 0860002E | W_SlashAxe_046 | 0860000A | S_Axe051 | 125 | Daybreak Silvaris |
| 0860002F | W_SlashAxe_047 | 0860000B | S_Axe052 | 31 | Wheel Axe I |
| 08600030 | W_SlashAxe_048 | 0860000B | S_Axe052 | 32 | Wheel Axe II |
| 08600031 | W_SlashAxe_049 | 0860000B | S_Axe052 | 33 | Axe of Wisdom |
| 08600032 | W_SlashAxe_050 | 0860000C | S_Axe053 | 213 | Sinister Axe I |
| 08600033 | W_SlashAxe_051 | 0860000C | S_Axe053 | 214 | Sinister Axe II |
| 08600034 | W_SlashAxe_052 | 0860000C | S_Axe053 | 215 | Sinister Shadowslice |
| 08600035 | W_SlashAxe_053 | 0860000D | S_Axe054 | 113 | Almudron Axe I |
| 08600036 | W_SlashAxe_054 | 0860000D | S_Axe054 | 114 | Almudron Axe II |
| 08600037 | W_SlashAxe_055 | 0860000D | S_Axe054 | 115 | Doom Bringer Axe |
| 08600038 | W_SlashAxe_056 | 0860000E | S_Axe055 | 230 | Azure Elder Axe I |
| 08600039 | W_SlashAxe_057 | 0860000E | S_Axe055 | 231 | Azure Elder Axe II |
| 0860003A | W_SlashAxe_058 | 0860000E | S_Axe055 | 232 | Abyssal Gale Axe |
| 0860003B | W_SlashAxe_059 | 0860000F | S_Axe056 | 234 | Thunderbolt Axe I |
| 0860003C | W_SlashAxe_060 | 0860000F | S_Axe056 | 235 | Abyssal Storm Axe |
| 0860003D | W_SlashAxe_061 | 08600028 | S_Axe084 | 254 | Redwing Switch Axe I |
| 0860003E | W_SlashAxe_062 | 08600028 | S_Axe084 | 255 | Reddnaught Dunat |
| 0860003F | W_SlashAxe_063 | 08600017 | S_Axe064 | 51 | Arzuros Axe I |
| 08600040 | W_SlashAxe_064 | 08600017 | S_Axe064 | 52 | Arzuros Axe II |
| 08600041 | W_SlashAxe_065 | 08600017 | S_Axe064 | 53 | Arzuros Revelax |
| 08600042 | W_SlashAxe_066 | 08600018 | S_Axe065 | 135 | Snowfall Axe I |
| 08600043 | W_SlashAxe_067 | 08600018 | S_Axe065 | 136 | Snowfall Axe II |
| 08600044 | W_SlashAxe_068 | 08600018 | S_Axe065 | 137 | Snowfall Axe III |
| 08600045 | W_SlashAxe_069 | 08600018 | S_Axe065 | 138 | Dewdrop Dream |
| 08600046 | W_SlashAxe_070 | 08600019 | S_Axe066 | 207 | Longear Axe I |
| 08600047 | W_SlashAxe_071 | 08600019 | S_Axe066 | 208 | Longear Axe II |
| 08600048 | W_SlashAxe_072 | 08600019 | S_Axe066 | 209 | Longear Axe III |
| 08600049 | W_SlashAxe_073 | 08600019 | S_Axe066 | 210 | Longear Weiss |
| 0860004A | W_SlashAxe_074 | 0860001A | S_Axe067 | 40 | Delex Sail I |
| 0860004B | W_SlashAxe_075 | 0860001A | S_Axe067 | 41 | Delex Sail II |
| 0860004C | W_SlashAxe_076 | 0860001A | S_Axe067 | 42 | Delex Cleaver |
| 0860004D | W_SlashAxe_077 | 0860001B | S_Axe068 | 193 | Ludroth Axe I |
| 0860004E | W_SlashAxe_078 | 0860001B | S_Axe068 | 194 | Ludroth Axe II |
| 0860004F | W_SlashAxe_079 | 0860001B | S_Axe068 | 195 | Splish Splax |
| 08600050 | W_SlashAxe_080 | 0860001C | S_Axe069 | 129 | Assault Axe I |
| 08600051 | W_SlashAxe_081 | 0860001C | S_Axe069 | 130 | Assault Axe II |
| 08600052 | W_SlashAxe_082 | 0860001C | S_Axe069 | 131 | Blitzkrieg |
| 08600053 | W_SlashAxe_083 | 0860001D | S_Axe070 | 45 | Khezu Axe I |
| 08600054 | W_SlashAxe_084 | 0860001D | S_Axe070 | 46 | Khezu Axe II |
| 08600055 | W_SlashAxe_085 | 0860001D | S_Axe070 | 47 | Khezu Cleaver |
| 08600056 | W_SlashAxe_086 | 0860001E | S_Axe071 | 174 | Venom Hatchet I |
| 08600057 | W_SlashAxe_087 | 0860001E | S_Axe071 | 175 | Venom Hatchet II |
| 08600058 | W_SlashAxe_088 | 0860001E | S_Axe071 | 176 | Mortal Serpent |
| 08600059 | W_SlashAxe_089 | 0860001F | S_Axe072 | 186 | Binding Roller I |
| 0860005A | W_SlashAxe_090 | 0860001F | S_Axe072 | 187 | Binding Roller II |
| 0860005B | W_SlashAxe_091 | 0860001F | S_Axe072 | 188 | Binding Roller III |
| 0860005C | W_SlashAxe_092 | 0860001F | S_Axe072 | 189 | Vermilingua |
| 0860005D | W_SlashAxe_093 | 08600007 | S_Axe027 | 75 | Limus Os I |
| 0860005E | W_SlashAxe_094 | 08600007 | S_Axe027 | 76 | Limus Os II |
| 0860005F | W_SlashAxe_095 | 08600007 | S_Axe027 | 77 | Luto Ascia |
| 08600060 | W_SlashAxe_096 | 08600020 | S_Axe073 | 81 | Dragonmaiden Axe I |
| 08600061 | W_SlashAxe_097 | 08600020 | S_Axe073 | 82 | Dragonmaiden Axe II |
| 08600062 | W_SlashAxe_098 | 08600020 | S_Axe073 | 83 | Gríðr's Landmaker |
| 08600063 | W_SlashAxe_099 | 08600003 | S_Axe012 | 56 | Amber Slash I |
| 08600064 | W_SlashAxe_100 | 08600003 | S_Axe012 | 57 | Amber Slash II |
| 08600065 | W_SlashAxe_101 | 08600003 | S_Axe012 | 58 | Amber Slash III |
| 08600066 | W_SlashAxe_102 | 08600003 | S_Axe012 | 59 | Amber Hoarfrost |
| 08600067 | W_SlashAxe_103 | 08600002 | S_Axe005 | 156 | Flammenbeil I |
| 08600068 | W_SlashAxe_104 | 08600002 | S_Axe005 | 157 | Flammenbeil II |
| 08600069 | W_SlashAxe_105 | 08600002 | S_Axe005 | 158 | Gnashing Flammenbeil |
| 0860006A | W_SlashAxe_106 | 08600004 | S_Axe013 | 179 | Hidden Axe I |
| 0860006B | W_SlashAxe_107 | 08600004 | S_Axe013 | 180 | Hidden Axe II |
| 0860006C | W_SlashAxe_108 | 08600004 | S_Axe013 | 181 | Night's Crescent |
| 0860006D | W_SlashAxe_109 | 08600021 | S_Axe076 | 17 | Fond Farewell I |
| 0860006E | W_SlashAxe_110 | 08600021 | S_Axe076 | 18 | Fond Farewell II |
| 0860006F | W_SlashAxe_111 | 08600021 | S_Axe076 | 19 | Parting Slice |
| 08600070 | W_SlashAxe_112 | 08600022 | S_Axe077 | 24 | Rath Flamesplitter I |
| 08600071 | W_SlashAxe_113 | 08600022 | S_Axe077 | 25 | Rath Flamesplitter II |
| 08600072 | W_SlashAxe_114 | 08600022 | S_Axe077 | 26 | Rath Flamesplitter III |
| 08600073 | W_SlashAxe_115 | 08600022 | S_Axe077 | 27 | Rath Blaze Splitter |
| 08600074 | W_SlashAxe_116 | 08600023 | S_Axe078 | 202 | Usurper's Downpour I |
| 08600075 | W_SlashAxe_117 | 08600023 | S_Axe078 | 203 | Usurper's Downpour II |
| 08600076 | W_SlashAxe_118 | 08600023 | S_Axe078 | 204 | Despot's Cloudburst |
| 08600077 | W_SlashAxe_119 | 08600024 | S_Axe079 | 162 | Rex Slasher I |
| 08600078 | W_SlashAxe_120 | 08600024 | S_Axe079 | 163 | Rex Slasher II |
| 08600079 | W_SlashAxe_121 | 08600024 | S_Axe079 | 164 | Rex Gnasher |
| 0860007A | W_SlashAxe_122 | 08600001 | S_Axe003 | 168 | Axe Semper Tyrannis I |
| 0860007B | W_SlashAxe_123 | 08600001 | S_Axe003 | 169 | Axe Semper Tyrannis II |
| 0860007C | W_SlashAxe_124 | 08600001 | S_Axe003 | 170 | Grand Chaos |
| 0860007D | W_SlashAxe_125 | 08600025 | S_Axe080 | 242 | Daora's Farasa I |
| 0860007E | W_SlashAxe_126 | 08600025 | S_Axe080 | 243 | Daora's Janah |
| 0860007F | W_SlashAxe_127 | 08600000 | S_Axe001 | 246 | Teostra's Arx I |
| 08600080 | W_SlashAxe_128 | 08600000 | S_Axe001 | 247 | Teostra's Castle |
| 08600081 | W_SlashAxe_129 | 08600026 | S_Axe081 | 250 | Waxglare Wand I |
| 08600082 | W_SlashAxe_130 | 08600026 | S_Axe081 | 251 | Balor's Mirage |
| 08600083 | W_SlashAxe_131 | 08600027 | S_Axe082 | 224 | Undying Axe I |
| 08600084 | W_SlashAxe_132 | 08600027 | S_Axe082 | 225 | Undying Axe II |
| 08600085 | W_SlashAxe_133 | 08600027 | S_Axe082 | 226 | Undying Light |
| 08600086 | W_SlashAxe_134 | 08600008 | S_Axe037 | 237 | Rookslayer Axe I |
| 08600087 | W_SlashAxe_135 | 08600008 | S_Axe037 | 238 | Rookslayer Axe II |
| 08600088 | W_SlashAxe_136 | 08600008 | S_Axe037 | 239 | Bazelrush Rookslayer |
| 08600089 | W_SlashAxe_137 | 0860002B | S_Axe087 | 284 | Rampage Slicer IV |
| 0860008A | W_SlashAxe_138 | 0860002B | S_Axe087 | 285 | Rampage Slicer V |
| 0860008B | W_SlashAxe_139 | 0860002C | S_Axe088 | 1 | Defender Switch Axe I |
| 0860008C | W_SlashAxe_140 | 0860002C | S_Axe088 | 2 | Champion Switch Axe |
| 0860012C | W_SlashAxe_300 | 0860002D | S_Axe100 | 12 | Kamura Warrior Battleaxe |
| 0860012D | W_SlashAxe_301 | 0860002D | S_Axe100 | 13 | Kamura Warrior Battleaxe+ |
| 0860012E | W_SlashAxe_302 | 0860002D | S_Axe100 | 14 | Fine Kamura Battleaxe |
| 0860012F | W_SlashAxe_303 | 0860003C | S_Axe115 | 15 | Duke's Axe |
| 08600130 | W_SlashAxe_304 | 0860003C | S_Axe115 | 16 | Fracturing Falter |
| 08600131 | W_SlashAxe_305 | 08600021 | S_Axe076 | 20 | Parting Slice+ |
| 08600132 | W_SlashAxe_306 | 08600021 | S_Axe076 | 21 | Leave-Taker |
| 08600133 | W_SlashAxe_307 | 08600021 | S_Axe076 | 22 | Leave-Taker+ |
| 08600134 | W_SlashAxe_308 | 08600037 | S_Axe110 | 23 | Unknown |
| 08600135 | W_SlashAxe_309 | 08600022 | S_Axe077 | 28 | Rath Blaze Splitter+ |
| 08600136 | W_SlashAxe_310 | 08600022 | S_Axe077 | 29 | High Rubillion |
| 08600137 | W_SlashAxe_311 | 0860000B | S_Axe052 | 34 | Axe of Righteousness |
| 08600138 | W_SlashAxe_312 | 0860000B | S_Axe052 | 35 | Axe of Righteousness+ |
| 08600139 | W_SlashAxe_313 | 0860000B | S_Axe052 | 36 | Battleaxe of Kings |
| 0860013A | W_SlashAxe_314 | 08600039 | S_Axe112 | 37 | Axe of Glory |
| 0860013B | W_SlashAxe_315 | 08600039 | S_Axe112 | 38 | Axe of Glory+ |
| 0860013C | W_SlashAxe_316 | 08600039 | S_Axe112 | 39 | Axe of Virtue |
| 0860013D | W_SlashAxe_317 | 0860001A | S_Axe067 | 43 | Delex Cleaver+ |
| 0860013E | W_SlashAxe_318 | 0860001A | S_Axe067 | 44 | Delex Hatchet |
| 0860013F | W_SlashAxe_319 | 0860001D | S_Axe070 | 48 | Khezu Cleaver+ |
| 08600140 | W_SlashAxe_320 | 0860001D | S_Axe070 | 49 | Fullmark |
| 08600141 | W_SlashAxe_321 | 0860001D | S_Axe070 | 50 | Fullmark+ |
| 08600142 | W_SlashAxe_322 | 08600017 | S_Axe064 | 54 | Arzuros Revelax+ |
| 08600143 | W_SlashAxe_323 | 08600017 | S_Axe064 | 55 | Arzuros Jubilax |
| 08600144 | W_SlashAxe_324 | 08600003 | S_Axe012 | 60 | Amber Snapfrost |
| 08600145 | W_SlashAxe_325 | 08600003 | S_Axe012 | 61 | Amber Snapfrost+ |
| 08600146 | W_SlashAxe_326 | 08600003 | S_Axe012 | 62 | Amber Permafrost |
| 08600147 | W_SlashAxe_327 | 08600010 | S_Axe057 | 69 | Czar Switch Axe II |
| 08600148 | W_SlashAxe_328 | 08600010 | S_Axe057 | 70 | Czar Switch Axe III |
| 08600149 | W_SlashAxe_329 | 08600010 | S_Axe057 | 71 | Valor Switch Axe |
| 0860014A | W_SlashAxe_330 | 0860003D | S_Axe116 | 72 | Frostmoon Eclipser |
| 0860014B | W_SlashAxe_331 | 0860003D | S_Axe116 | 73 | Frostmoon Eclipser+ |
| 0860014C | W_SlashAxe_332 | 0860003D | S_Axe116 | 74 | Purnima Icechopper |
| 0860014D | W_SlashAxe_333 | 08600007 | S_Axe027 | 78 | Luto Ascia+ |
| 0860014E | W_SlashAxe_334 | 08600007 | S_Axe027 | 79 | Valtos Claw |
| 0860014F | W_SlashAxe_335 | 08600007 | S_Axe027 | 80 | Valtos Claw+ |
| 08600150 | W_SlashAxe_336 | 08600020 | S_Axe073 | 84 | Gríðr's Landmaker+ |
| 08600151 | W_SlashAxe_337 | 08600020 | S_Axe073 | 85 | Gríðr's Landforger |
| 08600152 | W_SlashAxe_338 | 08600020 | S_Axe073 | 86 | Gríðr's Landforger+ |
| 08600153 | W_SlashAxe_339 | 08600040 | S_Axe119 | 88 | Rosenacanta |
| 08600154 | W_SlashAxe_340 | 08600040 | S_Axe119 | 89 | Rosenacanta+ |
| 08600155 | W_SlashAxe_341 | 08600040 | S_Axe119 | 90 | Rosenprion |
| 08600156 | W_SlashAxe_342 | 08600013 | S_Axe060 | 95 | Conqueress II |
| 08600157 | W_SlashAxe_343 | 08600013 | S_Axe060 | 96 | Conqueress III |
| 08600158 | W_SlashAxe_344 | 08600013 | S_Axe060 | 97 | Reconqueress |
| 08600159 | W_SlashAxe_345 | 08600011 | S_Axe058 | 101 | The Power Shredder+ |
| 0860015A | W_SlashAxe_346 | 08600011 | S_Axe058 | 102 | The Lightning Shredder |
| 0860015B | W_SlashAxe_347 | 08600011 | S_Axe058 | 103 | The Lightning Shredder+ |
| 0860015C | W_SlashAxe_348 | 08600036 | S_Axe109 | 104 | High Raijard |
| 0860015D | W_SlashAxe_349 | 08600036 | S_Axe109 | 105 | High Raijard+ |
| 0860015E | W_SlashAxe_350 | 08600036 | S_Axe109 | 106 | Voltaic Load |
| 0860015F | W_SlashAxe_351 | 08600012 | S_Axe059 | 110 | Fall Drache+ |
| 08600160 | W_SlashAxe_352 | 08600012 | S_Axe059 | 111 | Revived Drache |
| 08600161 | W_SlashAxe_353 | 08600012 | S_Axe059 | 112 | Revived Drache+ |
| 08600162 | W_SlashAxe_354 | 0860000D | S_Axe054 | 116 | Night Bringer Axe |
| 08600163 | W_SlashAxe_355 | 0860000D | S_Axe054 | 117 | Night Bringer Axe+ |
| 08600164 | W_SlashAxe_356 | 0860000D | S_Axe054 | 118 | Void Bringer Axe |
| 08600165 | W_SlashAxe_357 | 0860003A | S_Axe113 | 119 | Magma Switch |
| 08600166 | W_SlashAxe_358 | 0860003A | S_Axe113 | 121 | Volcanic Switch |
| 08600167 | W_SlashAxe_359 | 0860000A | S_Axe051 | 126 | Lunadawn Sirja |
| 08600168 | W_SlashAxe_360 | 0860000A | S_Axe051 | 127 | Lunadawn Sirja+ |
| 08600169 | W_SlashAxe_361 | 0860000A | S_Axe051 | 128 | Dawnbreaker Simorgh |
| 0860016A | W_SlashAxe_362 | 0860001C | S_Axe069 | 132 | Battlebuster |
| 0860016B | W_SlashAxe_363 | 0860001C | S_Axe069 | 133 | Battlebuster+ |
| 0860016C | W_SlashAxe_364 | 0860001C | S_Axe069 | 134 | Bastion Blitz |
| 0860016D | W_SlashAxe_365 | 08600018 | S_Axe065 | 139 | Dewdrop Dream+ |
| 0860016F | W_SlashAxe_367 | 08600018 | S_Axe065 | 140 | Spirit Perplaxer |
| 08600170 | W_SlashAxe_368 | 08600014 | S_Axe061 | 147 | Maximal Gasher+ |
| 08600171 | W_SlashAxe_369 | 08600014 | S_Axe061 | 148 | Powerhouse Gasher |
| 08600172 | W_SlashAxe_370 | 08600014 | S_Axe061 | 149 | Powerhouse Gasher+ |
| 08600173 | W_SlashAxe_371 | 08600035 | S_Axe108 | 150 | Aksa Switch |
| 08600174 | W_SlashAxe_372 | 08600035 | S_Axe108 | 151 | Aksa Switch+ |
| 08600175 | W_SlashAxe_373 | 08600035 | S_Axe108 | 152 | Baran Defiance |
| 08600176 | W_SlashAxe_374 | 08600030 | S_Axe103 | 153 | Scissor Axe |
| 08600177 | W_SlashAxe_375 | 08600030 | S_Axe103 | 154 | Scissor Axe+ |
| 08600178 | W_SlashAxe_376 | 08600030 | S_Axe103 | 155 | Megatalon Shears |
| 08600179 | W_SlashAxe_377 | 08600002 | S_Axe005 | 159 | Gnashing Flammenbeil+ |
| 0860017A | W_SlashAxe_378 | 08600002 | S_Axe005 | 160 | Lohenbeil |
| 0860017B | W_SlashAxe_379 | 08600002 | S_Axe005 | 161 | Lohenbeil+ |
| 0860017C | W_SlashAxe_380 | 08600024 | S_Axe079 | 165 | Rex Gnasher+ |
| 0860017D | W_SlashAxe_381 | 08600024 | S_Axe079 | 166 | Rex Thrasher |
| 0860017E | W_SlashAxe_382 | 08600024 | S_Axe079 | 167 | Rex Thrasher+ |
| 0860017F | W_SlashAxe_383 | 08600001 | S_Axe003 | 171 | Grand Chaos+ |
| 08600180 | W_SlashAxe_384 | 08600001 | S_Axe003 | 172 | Axe of Gaia |
| 08600181 | W_SlashAxe_385 | 0860001E | S_Axe071 | 177 | Mortal Serpent+ |
| 08600182 | W_SlashAxe_386 | 0860001E | S_Axe071 | 178 | Thanatos Serpent |
| 08600183 | W_SlashAxe_387 | 08600004 | S_Axe013 | 182 | Crescent Moon |
| 08600184 | W_SlashAxe_388 | 08600004 | S_Axe013 | 183 | Crescent Moon+ |
| 08600185 | W_SlashAxe_389 | 08600004 | S_Axe013 | 184 | Avidya Axe |
| 08600186 | W_SlashAxe_390 | 0860001F | S_Axe072 | 190 | Vermilingua+ |
| 08600187 | W_SlashAxe_391 | 0860001F | S_Axe072 | 191 | Vermilion Bloodaxe |
| 08600188 | W_SlashAxe_392 | 0860001F | S_Axe072 | 192 | Vermilion Bloodaxe+ |
| 08600189 | W_SlashAxe_393 | 0860001B | S_Axe068 | 196 | Splish Splax+ |
| 0860018A | W_SlashAxe_394 | 0860001B | S_Axe068 | 197 | Ludroth Drencher |
| 0860018B | W_SlashAxe_395 | 0860001B | S_Axe068 | 198 | Ludroth Drencher+ |
| 0860018C | W_SlashAxe_396 | 0860003E | S_Axe117 | 199 | Golm Axe |
| 0860018D | W_SlashAxe_397 | 0860003E | S_Axe117 | 200 | Golm Axe+ |
| 0860018E | W_SlashAxe_398 | 0860003E | S_Axe117 | 201 | Great Gorgon Battleaxe |
| 0860018F | W_SlashAxe_399 | 08600023 | S_Axe078 | 205 | Despot's Cloudburst+ |
| 08600190 | W_SlashAxe_400 | 08600023 | S_Axe078 | 206 | Oppressor's Torrent |
| 08600191 | W_SlashAxe_401 | 08600019 | S_Axe066 | 211 | Longear Weiss+ |
| 08600192 | W_SlashAxe_402 | 08600019 | S_Axe066 | 212 | Splitear Weiss |
| 08600193 | W_SlashAxe_403 | 0860000C | S_Axe053 | 216 | Sinister Shadowslice+ |
| 08600194 | W_SlashAxe_404 | 0860000C | S_Axe053 | 217 | Tormented Shadowslice |
| 08600195 | W_SlashAxe_405 | 08600038 | S_Axe111 | 218 | Vengeful Fellcleave |
| 08600196 | W_SlashAxe_406 | 08600027 | S_Axe082 | 227 | Undying Light+ |
| 08600197 | W_SlashAxe_407 | 08600027 | S_Axe082 | 228 | Undying Purity |
| 08600198 | W_SlashAxe_408 | 0860000E | S_Axe055 | 233 | Skyfall |
| 0860019A | W_SlashAxe_410 | 08600008 | S_Axe037 | 240 | Bazelava Rookslayer |
| 0860019B | W_SlashAxe_411 | 0860003B | S_Axe114 | 241 | Bazelheart |
| 0860019C | W_SlashAxe_412 | 0860000F | S_Axe056 | 236 | Thunderclap |
| 0860019E | W_SlashAxe_414 | 08600025 | S_Axe080 | 244 | Daora's Janah+ |
| 0860019F | W_SlashAxe_415 | 08600025 | S_Axe080 | 245 | Daora's Ajniha |
| 086001A0 | W_SlashAxe_416 | 08600000 | S_Axe001 | 248 | Teostra's Castle+ |
| 086001A1 | W_SlashAxe_417 | 08600000 | S_Axe001 | 249 | Teostra's Hellebarde |
| 086001A2 | W_SlashAxe_418 | 08600026 | S_Axe081 | 252 | Balor's Mirage+ |
| 086001A3 | W_SlashAxe_419 | 08600026 | S_Axe081 | 253 | Zariella's Phantasm |
| 086001A4 | W_SlashAxe_420 | 08600028 | S_Axe084 | 256 | Wing of Sanctity |
| 086001A5 | W_SlashAxe_421 | 08600033 | S_Axe106 | 219 | Eisenleib |
| 086001A6 | W_SlashAxe_422 | 08600033 | S_Axe106 | 220 | Eisenleib+ |
| 086001A7 | W_SlashAxe_423 | 08600033 | S_Axe106 | 221 | Eisenherz |
| 086001A8 | W_SlashAxe_424 | 08600034 | S_Axe107 | 222 | La Guillotine |
| 086001A9 | W_SlashAxe_425 | 08600034 | S_Axe107 | 223 | La Conclusion |
| 086001AA | W_SlashAxe_426 | 0860003F | S_Axe118 | 257 | Abyssal Torrent |
| 086001AB | W_SlashAxe_427 | 08600031 | S_Axe104 | 229 | Demonlord Edge |
| 086001AC | W_SlashAxe_428 | 0860002A | S_Axe086 | 261 | Blossom Fall |
| 086001AE | W_SlashAxe_430 | 0860002A | S_Axe086 | 262 | Full Bloom Axe |
| 086001AF | W_SlashAxe_431 | 08600015 | S_Axe062 | 266 | Grimmige Katze+ |
| 086001B1 | W_SlashAxe_433 | 08600015 | S_Axe062 | 267 | Felyne Fatality |
| 086001B2 | W_SlashAxe_434 | 08600016 | S_Axe063 | 271 | Hellish Edge+ |
| 086001B3 | W_SlashAxe_435 | 08600016 | S_Axe063 | 272 | Calamitous Axe |
| 086001B4 | W_SlashAxe_436 | 08600029 | S_Axe085 | 276 | Schale Batis+ |
| 086001B5 | W_SlashAxe_437 | 08600029 | S_Axe085 | 277 | Dreamcrusher |
| 086001B6 | W_SlashAxe_438 | 08600042 | S_Axe121 | 278 | Royal Order's Axe |
| 086001B8 | W_SlashAxe_440 | 08600042 | S_Axe121 | 279 | Royal Order's Axe+ |
| 086001B9 | W_SlashAxe_441 | 08600043 | S_Axe122 | 280 | Antique Machina SA |
| 086001BA | W_SlashAxe_442 | 08600041 | S_Axe120 | 91 | Unknown |
| 086001BB | W_SlashAxe_443 | 0860002F | S_Axe102 | 30 | Rathsplicer |
| 086001BC | W_SlashAxe_444 | 0860002E | S_Axe101 | 87 | Golden Crescent |
| 086001BE | W_SlashAxe_446 | 08600032 | S_Axe105 | 185 | Mizar's Asterism |
| 086001C5 | W_SlashAxe_453 | 08600001 | S_Axe003 | 173 | Axe of Gaia+ |
| 086001C6 | W_SlashAxe_454 | 0860002C | S_Axe088 | 3 | Champion Switch Axe II |
| 086001C7 | W_SlashAxe_455 | 0860002C | S_Axe088 | 4 | Champion Switch Axe III |
| 086001C8 | W_SlashAxe_456 | 0860002C | S_Axe088 | 5 | Guardian Switch Axe |
| 086001C9 | W_SlashAxe_457 | 0860003A | S_Axe113 | 120 | Magma Switch+ |
| 086001CD | W_SlashAxe_461 | 08600044 | S_Axe123 | 297 | Unknown |

# Gunlance
| Weapon ID | Enum Name | Model ID | Model Name | Sort ID | Weapon Name |
| --- | --- | --- | --- | --- | --- |
| 08700000 | W_GunLance_000 | 08700011 | G_Lan057 | 60 | Striker's Gunlance I |
| 08700001 | W_GunLance_001 | 08700011 | G_Lan057 | 61 | Striker's Gunlance II |
| 08700002 | W_GunLance_002 | 08700011 | G_Lan057 | 62 | Imperial Guardlance |
| 08700003 | W_GunLance_003 | 08700006 | G_Lan018 | 57 | Iron Gunlance I |
| 08700004 | W_GunLance_004 | 08700006 | G_Lan018 | 58 | Iron Gunlance II |
| 08700005 | W_GunLance_005 | 08700006 | G_Lan018 | 59 | Eizenlitter |
| 08700006 | W_GunLance_006 | 08700012 | G_Lan058 | 69 | General's Arbalance I |
| 08700007 | W_GunLance_007 | 08700012 | G_Lan058 | 70 | General's Arbalance II |
| 08700008 | W_GunLance_008 | 08700012 | G_Lan058 | 71 | Admiral's Arbalance |
| 08700009 | W_GunLance_009 | 08700007 | G_Lan021 | 130 | Bone Gunlance I |
| 0870000A | W_GunLance_010 | 08700007 | G_Lan021 | 131 | Bone Gunlance II |
| 0870000B | W_GunLance_011 | 08700007 | G_Lan021 | 132 | Wyvern Bone Gunlance |
| 0870000C | W_GunLance_012 | 08700013 | G_Lan059 | 133 | Golem Gunlance I |
| 0870000D | W_GunLance_013 | 08700013 | G_Lan059 | 134 | Golem Gunlance II |
| 0870000E | W_GunLance_014 | 08700013 | G_Lan059 | 135 | Behemoth Gunlance |
| 0870000F | W_GunLance_015 | 0870000A | G_Lan050 | 6 | Kamura Gunlance I |
| 08700010 | W_GunLance_016 | 0870000A | G_Lan050 | 7 | Kamura Gunlance II |
| 08700011 | W_GunLance_017 | 0870000A | G_Lan050 | 8 | Kamura Gunlance III |
| 08700012 | W_GunLance_018 | 0870000A | G_Lan050 | 9 | Kamura Gunlance IV |
| 08700013 | W_GunLance_019 | 0870000A | G_Lan050 | 10 | Kamura Gunlance V |
| 08700014 | W_GunLance_020 | 0870000A | G_Lan050 | 11 | Kamura Ninja Gunlance |
| 08700015 | W_GunLance_021 | 0870002A | G_Lan084 | 273 | Rampage Gunlance I |
| 08700016 | W_GunLance_022 | 0870002A | G_Lan084 | 274 | Rampage Gunlance II |
| 08700017 | W_GunLance_023 | 0870002A | G_Lan084 | 275 | Rampage Gunlance III |
| 08700018 | W_GunLance_024 | 0870002A | G_Lan084 | 278 | Rampage Gunlance S |
| 08700019 | W_GunLance_025 | 08700029 | G_Lan083 | 255 | Canyne Cannon I |
| 0870001A | W_GunLance_026 | 08700029 | G_Lan083 | 256 | Canyne Cannon II |
| 0870001B | W_GunLance_027 | 08700029 | G_Lan083 | 257 | Howlitzer |
| 0870001C | W_GunLance_028 | 08700014 | G_Lan060 | 260 | Cornpopper I |
| 0870001D | W_GunLance_029 | 08700014 | G_Lan060 | 261 | Cornpopper II |
| 0870001E | W_GunLance_030 | 08700014 | G_Lan060 | 262 | Mighty Cornpopper |
| 0870001F | W_GunLance_031 | 08700027 | G_Lan081 | 265 | Sleepy Shellgun I |
| 08700020 | W_GunLance_032 | 08700027 | G_Lan081 | 266 | Sleepy Shellgun II |
| 08700021 | W_GunLance_033 | 08700027 | G_Lan081 | 267 | Soporific Shellgun |
| 08700022 | W_GunLance_034 | 0870000B | G_Lan051 | 90 | Aknosom Gunlance I |
| 08700023 | W_GunLance_035 | 0870000B | G_Lan051 | 91 | Aknosom Gunlance II |
| 08700024 | W_GunLance_036 | 0870000B | G_Lan051 | 92 | Aknosom Gunlance III |
| 08700025 | W_GunLance_037 | 0870000B | G_Lan051 | 93 | Dawnbreaker Gunlance |
| 08700026 | W_GunLance_038 | 0870000C | G_Lan052 | 214 | Sinister Gunlance I |
| 08700027 | W_GunLance_039 | 0870000C | G_Lan052 | 215 | Sinister Gunlance II |
| 08700028 | W_GunLance_040 | 0870000C | G_Lan052 | 216 | Sinister Shadowshot |
| 08700029 | W_GunLance_041 | 0870000D | G_Lan053 | 97 | Almudron Gunlance I |
| 0870002A | W_GunLance_042 | 0870000D | G_Lan053 | 98 | Almudron Gunlance II |
| 0870002B | W_GunLance_043 | 0870000D | G_Lan053 | 99 | Doombringer Gunlance |
| 0870002C | W_GunLance_044 | 0870000E | G_Lan054 | 190 | Rakna Gunlance I |
| 0870002D | W_GunLance_045 | 0870000E | G_Lan054 | 191 | Rakna Gunlance II |
| 0870002E | W_GunLance_046 | 0870000E | G_Lan054 | 192 | Araknalance |
| 0870002F | W_GunLance_047 | 0870000F | G_Lan055 | 231 | Azure Elder Gunlance I |
| 08700030 | W_GunLance_048 | 0870000F | G_Lan055 | 232 | Azure Elder Gunlance II |
| 08700031 | W_GunLance_049 | 0870000F | G_Lan055 | 233 | Abyssal Gale Gunlance |
| 08700032 | W_GunLance_050 | 08700010 | G_Lan056 | 235 | Thunderbolt Gunlance I |
| 08700033 | W_GunLance_051 | 08700010 | G_Lan056 | 236 | Abyssal Storm Gunlance |
| 08700034 | W_GunLance_052 | 08700028 | G_Lan082 | 251 | Redwing Gunlance I |
| 08700035 | W_GunLance_053 | 08700028 | G_Lan082 | 252 | Reddnaught Gunlance |
| 08700036 | W_GunLance_054 | 08700015 | G_Lan061 | 187 | Fiore Nulo I |
| 08700037 | W_GunLance_055 | 08700015 | G_Lan061 | 188 | Fiore Nulo II |
| 08700038 | W_GunLance_056 | 08700015 | G_Lan061 | 189 | Fiore Unu |
| 08700039 | W_GunLance_057 | 08700017 | G_Lan063 | 204 | Fiore Nulo White I |
| 0870003A | W_GunLance_058 | 08700017 | G_Lan063 | 205 | Fiore Nulo White II |
| 0870003B | W_GunLance_059 | 08700017 | G_Lan063 | 206 | Fiore Unu White |
| 0870003C | W_GunLance_060 | 08700016 | G_Lan062 | 209 | Fiore Nulo Green I |
| 0870003D | W_GunLance_061 | 08700016 | G_Lan062 | 210 | Fiore Nulo Green II |
| 0870003E | W_GunLance_062 | 08700016 | G_Lan062 | 211 | Fiore Unu Green |
| 0870003F | W_GunLance_063 | 08700018 | G_Lan064 | 199 | Fiore Nulo Black I |
| 08700040 | W_GunLance_064 | 08700018 | G_Lan064 | 200 | Fiore Nulo Black II |
| 08700041 | W_GunLance_065 | 08700018 | G_Lan064 | 201 | Fiore Unu Black |
| 08700042 | W_GunLance_066 | 08700019 | G_Lan065 | 118 | Baggi Gunlance I |
| 08700043 | W_GunLance_067 | 08700019 | G_Lan065 | 119 | Baggi Gunlance II |
| 08700044 | W_GunLance_068 | 08700019 | G_Lan065 | 120 | Baggi Gunlance III |
| 08700045 | W_GunLance_069 | 08700019 | G_Lan065 | 121 | Lullabyte Sleeplance |
| 08700046 | W_GunLance_070 | 0870001A | G_Lan066 | 171 | Lagomberator I |
| 08700047 | W_GunLance_071 | 0870001A | G_Lan066 | 172 | Lagomberator II |
| 08700048 | W_GunLance_072 | 0870001A | G_Lan066 | 173 | Lagomberator III |
| 08700049 | W_GunLance_073 | 0870001A | G_Lan066 | 174 | Lagomberatrix |
| 0870004A | W_GunLance_074 | 08700026 | G_Lan080 | 41 | Delex Harpoon I |
| 0870004B | W_GunLance_075 | 08700026 | G_Lan080 | 42 | Delex Harpoon II |
| 0870004C | W_GunLance_076 | 08700026 | G_Lan080 | 43 | Sand Blaster Gunlance |
| 0870004D | W_GunLance_077 | 0870001B | G_Lan067 | 177 | Ludroth Harpoon I |
| 0870004E | W_GunLance_078 | 0870001B | G_Lan067 | 178 | Ludroth Harpoon II |
| 0870004F | W_GunLance_079 | 0870001B | G_Lan067 | 179 | Ludroth Harpoon III |
| 08700050 | W_GunLance_080 | 0870001B | G_Lan067 | 180 | Ludroth Shellbreaker |
| 08700051 | W_GunLance_081 | 0870001C | G_Lan068 | 159 | Barroth Loader I |
| 08700052 | W_GunLance_082 | 0870001C | G_Lan068 | 160 | Barroth Loader II |
| 08700053 | W_GunLance_083 | 0870001C | G_Lan068 | 161 | Rugged Loader |
| 08700054 | W_GunLance_084 | 0870001D | G_Lan069 | 106 | Full Voltage I |
| 08700055 | W_GunLance_085 | 0870001D | G_Lan069 | 107 | Full Voltage II |
| 08700056 | W_GunLance_086 | 0870001D | G_Lan069 | 108 | High Volt Gunlance |
| 08700057 | W_GunLance_087 | 0870001E | G_Lan070 | 112 | Shattershot I |
| 08700058 | W_GunLance_088 | 0870001E | G_Lan070 | 113 | Shattershot II |
| 08700059 | W_GunLance_089 | 0870001E | G_Lan070 | 114 | Shatter God |
| 0870005A | W_GunLance_090 | 0870001F | G_Lan071 | 78 | Pukei Gunlance I |
| 0870005B | W_GunLance_091 | 0870001F | G_Lan071 | 79 | Pukei Gunlance II |
| 0870005C | W_GunLance_092 | 0870001F | G_Lan071 | 80 | Datura Gunlance |
| 0870005D | W_GunLance_093 | 08700000 | G_Lan001 | 24 | Princess Panoply I |
| 0870005E | W_GunLance_094 | 08700000 | G_Lan001 | 25 | Princess Panoply II |
| 0870005F | W_GunLance_095 | 08700000 | G_Lan001 | 26 | Ortlinde |
| 08700060 | W_GunLance_096 | 08700004 | G_Lan013 | 51 | Twinfang I |
| 08700061 | W_GunLance_097 | 08700004 | G_Lan013 | 52 | Twinfang II |
| 08700062 | W_GunLance_098 | 08700004 | G_Lan013 | 53 | Ambermarch |
| 08700063 | W_GunLance_099 | 08700003 | G_Lan005 | 124 | Kadachi Striker I |
| 08700064 | W_GunLance_100 | 08700003 | G_Lan005 | 125 | Kadachi Striker II |
| 08700065 | W_GunLance_101 | 08700003 | G_Lan005 | 126 | Mythic Kadachi Striker |
| 08700066 | W_GunLance_102 | 08700008 | G_Lan032 | 152 | Flaming Gunlance I |
| 08700067 | W_GunLance_103 | 08700008 | G_Lan032 | 153 | Flaming Gunlance II |
| 08700068 | W_GunLance_104 | 08700008 | G_Lan032 | 154 | Flaming Gunlance III |
| 08700069 | W_GunLance_105 | 08700008 | G_Lan032 | 155 | Barbarous Firelance |
| 0870006A | W_GunLance_106 | 08700020 | G_Lan072 | 145 | Hidden Gunlance I |
| 0870006B | W_GunLance_107 | 08700020 | G_Lan072 | 146 | Hidden Gunlance II |
| 0870006C | W_GunLance_108 | 08700020 | G_Lan072 | 147 | Fading Night |
| 0870006D | W_GunLance_109 | 08700021 | G_Lan073 | 17 | Ukiyo no Yamiwo I |
| 0870006E | W_GunLance_110 | 08700021 | G_Lan073 | 18 | Ukiyo no Yamiwo II |
| 0870006F | W_GunLance_111 | 08700021 | G_Lan073 | 19 | Mizumori |
| 08700070 | W_GunLance_112 | 08700001 | G_Lan002 | 35 | Red Rook I |
| 08700071 | W_GunLance_113 | 08700001 | G_Lan002 | 36 | Red Rook II |
| 08700072 | W_GunLance_114 | 08700001 | G_Lan002 | 37 | Crimson Rook |
| 08700073 | W_GunLance_115 | 08700022 | G_Lan074 | 46 | Usurper's Roar I |
| 08700074 | W_GunLance_116 | 08700022 | G_Lan074 | 47 | Usurper's Roar II |
| 08700075 | W_GunLance_117 | 08700022 | G_Lan074 | 48 | Despot's Phlogiston |
| 08700076 | W_GunLance_118 | 08700005 | G_Lan014 | 165 | Tiger Blast I |
| 08700077 | W_GunLance_119 | 08700005 | G_Lan014 | 166 | Tiger Blast II |
| 08700078 | W_GunLance_120 | 08700005 | G_Lan014 | 167 | Tigrex Gunlance |
| 08700079 | W_GunLance_121 | 08700023 | G_Lan076 | 84 | Diablos Gunlance I |
| 0870007A | W_GunLance_122 | 08700023 | G_Lan076 | 85 | Diablos Gunlance II |
| 0870007B | W_GunLance_123 | 08700023 | G_Lan076 | 86 | Diablos Cannon |
| 0870007C | W_GunLance_124 | 08700002 | G_Lan003 | 243 | Icesteel Gunlance I |
| 0870007D | W_GunLance_125 | 08700002 | G_Lan003 | 244 | Daora's Brigia |
| 0870007E | W_GunLance_126 | 08700024 | G_Lan077 | 247 | Venomous Cologne I |
| 0870007F | W_GunLance_127 | 08700024 | G_Lan077 | 248 | Venomous Attar |
| 08700080 | W_GunLance_128 | 08700025 | G_Lan078 | 225 | Demon Gunlance I |
| 08700081 | W_GunLance_129 | 08700025 | G_Lan078 | 226 | Demon Gunlance II |
| 08700082 | W_GunLance_130 | 08700025 | G_Lan078 | 227 | Great Demon Gunlance |
| 08700083 | W_GunLance_131 | 08700009 | G_Lan040 | 238 | Bazel Buster I |
| 08700084 | W_GunLance_132 | 08700009 | G_Lan040 | 239 | Bazel Buster II |
| 08700085 | W_GunLance_133 | 08700009 | G_Lan040 | 240 | Bazel Destroyer |
| 08700086 | W_GunLance_134 | 0870002A | G_Lan084 | 276 | Rampage Gunlance IV |
| 08700087 | W_GunLance_135 | 0870002A | G_Lan084 | 277 | Rampage Gunlance V |
| 08700088 | W_GunLance_136 | 0870002B | G_Lan085 | 1 | Defender Gunlance I |
| 08700089 | W_GunLance_137 | 0870002B | G_Lan085 | 2 | Champion Gunlance |
| 0870012C | W_GunLance_300 | 0870002C | G_Lan100 | 12 | Kamura Warrior Gunlance |
| 0870012D | W_GunLance_301 | 0870002C | G_Lan100 | 13 | Kamura Warrior Gunlance+ |
| 0870012E | W_GunLance_302 | 0870002C | G_Lan100 | 14 | Fine Kamura Gunlance |
| 0870012F | W_GunLance_303 | 0870003B | G_Lan115 | 15 | Duke's Bayonet |
| 08700130 | W_GunLance_304 | 0870003B | G_Lan115 | 16 | Scorched Schleien |
| 08700131 | W_GunLance_305 | 08700021 | G_Lan073 | 20 | Mizumori+ |
| 08700132 | W_GunLance_306 | 08700021 | G_Lan073 | 21 | Harae no Toboshi |
| 08700133 | W_GunLance_307 | 08700021 | G_Lan073 | 22 | Harae no Toboshi+ |
| 08700134 | W_GunLance_308 | 08700036 | G_Lan110 | 23 | Unknown |
| 08700135 | W_GunLance_309 | 08700000 | G_Lan001 | 27 | Ortlinde+ |
| 08700136 | W_GunLance_310 | 08700000 | G_Lan001 | 28 | Great Ortlinde |
| 08700137 | W_GunLance_311 | 08700000 | G_Lan001 | 29 | Great Ortlinde+ |
| 08700138 | W_GunLance_312 | 0870003F | G_Lan119 | 31 | Rosenkanone |
| 08700139 | W_GunLance_313 | 0870003F | G_Lan119 | 32 | Rosenkanone+ |
| 0870013A | W_GunLance_314 | 0870003F | G_Lan119 | 33 | Rosenherrlich |
| 0870013B | W_GunLance_315 | 08700001 | G_Lan002 | 38 | Crimson Rook+ |
| 0870013C | W_GunLance_316 | 08700001 | G_Lan002 | 39 | Etince Chariot |
| 0870013D | W_GunLance_317 | 08700026 | G_Lan080 | 44 | Sand Blaster Gunlance+ |
| 0870013E | W_GunLance_318 | 08700026 | G_Lan080 | 45 | Sandspear |
| 0870013F | W_GunLance_319 | 08700022 | G_Lan074 | 49 | Despot's Phlogiston+ |
| 08700140 | W_GunLance_320 | 08700022 | G_Lan074 | 50 | Oppressor's Skyfall |
| 08700141 | W_GunLance_321 | 08700004 | G_Lan013 | 54 | Amberift |
| 08700142 | W_GunLance_322 | 08700004 | G_Lan013 | 55 | Amberift+ |
| 08700143 | W_GunLance_323 | 08700004 | G_Lan013 | 56 | Amber Pike Ne'erthaw |
| 08700144 | W_GunLance_324 | 08700011 | G_Lan057 | 63 | Imperial Guardlance+ |
| 08700145 | W_GunLance_325 | 08700011 | G_Lan057 | 64 | Praetorian Guardlance |
| 08700146 | W_GunLance_326 | 08700011 | G_Lan057 | 65 | Praetorian Guardlance+ |
| 08700147 | W_GunLance_327 | 0870003C | G_Lan116 | 66 | Frostmoon Gunlance |
| 08700148 | W_GunLance_328 | 0870003C | G_Lan116 | 67 | Frostmoon Gunlance+ |
| 08700149 | W_GunLance_329 | 0870003C | G_Lan116 | 68 | Pleniunio Frostpike |
| 0870014A | W_GunLance_330 | 08700012 | G_Lan058 | 72 | Admiral's Arbalance+ |
| 0870014B | W_GunLance_331 | 08700012 | G_Lan058 | 73 | Imperial Swornlance |
| 0870014C | W_GunLance_332 | 08700012 | G_Lan058 | 74 | Imperial Swornlance+ |
| 0870014D | W_GunLance_333 | 08700035 | G_Lan109 | 75 | Dark Chariot |
| 0870014E | W_GunLance_334 | 08700035 | G_Lan109 | 76 | Dark Chariot+ |
| 0870014F | W_GunLance_335 | 08700035 | G_Lan109 | 77 | Zaram Chariot |
| 08700150 | W_GunLance_336 | 0870001F | G_Lan071 | 81 | Datura Gunlance+ |
| 08700151 | W_GunLance_337 | 0870001F | G_Lan071 | 82 | Datura Grimbarb |
| 08700152 | W_GunLance_338 | 0870001F | G_Lan071 | 83 | Datura Grimbarb+ |
| 08700153 | W_GunLance_339 | 08700023 | G_Lan076 | 87 | Diablos Cannon+ |
| 08700154 | W_GunLance_340 | 08700023 | G_Lan076 | 88 | Diablos Horncannon |
| 08700155 | W_GunLance_341 | 0870000B | G_Lan051 | 94 | Dawnmoon Gunlance |
| 08700156 | W_GunLance_342 | 0870000B | G_Lan051 | 95 | Dawnmoon Gunlance+ |
| 08700157 | W_GunLance_343 | 0870000B | G_Lan051 | 96 | Dawnmoon Detonator |
| 08700158 | W_GunLance_344 | 0870000D | G_Lan053 | 100 | Hellbringer Gunlance |
| 08700159 | W_GunLance_345 | 0870000D | G_Lan053 | 101 | Hellbringer Gunlance+ |
| 0870015A | W_GunLance_346 | 0870000D | G_Lan053 | 102 | Endbringer Cataclysm |
| 0870015B | W_GunLance_347 | 08700039 | G_Lan113 | 103 | Flamebringer Gunlance |
| 0870015C | W_GunLance_348 | 08700039 | G_Lan113 | 105 | Burnbringer Eruption |
| 0870015D | W_GunLance_349 | 0870001D | G_Lan069 | 109 | High Volt Gunlance+ |
| 0870015E | W_GunLance_350 | 0870001D | G_Lan069 | 110 | Giga Volt Gunlance |
| 0870015F | W_GunLance_351 | 0870001D | G_Lan069 | 111 | Giga Volt Gunlance+ |
| 08700160 | W_GunLance_352 | 0870001E | G_Lan070 | 115 | Shatter God+ |
| 08700161 | W_GunLance_353 | 0870001E | G_Lan070 | 116 | Shattercannon |
| 08700162 | W_GunLance_354 | 0870001E | G_Lan070 | 117 | Shattercannon+ |
| 08700163 | W_GunLance_355 | 08700019 | G_Lan065 | 122 | Lullabyte Sleeplance+ |
| 08700165 | W_GunLance_357 | 08700019 | G_Lan065 | 123 | Baggi Pike Cradle |
| 08700166 | W_GunLance_358 | 08700003 | G_Lan005 | 127 | Mythic Kadachi Striker+ |
| 08700167 | W_GunLance_359 | 08700003 | G_Lan005 | 129 | Thundering Striker+ |
| 08700168 | W_GunLance_360 | 08700013 | G_Lan059 | 136 | Behemoth Gunlance+ |
| 08700169 | W_GunLance_361 | 08700013 | G_Lan059 | 137 | Gargantua Gunlance |
| 0870016A | W_GunLance_362 | 08700013 | G_Lan059 | 138 | Gargantua Gunlance+ |
| 0870016B | W_GunLance_363 | 08700034 | G_Lan108 | 139 | Jaya Gunlance |
| 0870016C | W_GunLance_364 | 08700034 | G_Lan108 | 140 | Jaya Gunlance+ |
| 0870016D | W_GunLance_365 | 08700034 | G_Lan108 | 141 | Riotous Gunlance |
| 0870016E | W_GunLance_366 | 0870002F | G_Lan103 | 142 | Scissor Gunlance |
| 0870016F | W_GunLance_367 | 0870002F | G_Lan103 | 143 | Scissor Gunlance+ |
| 08700170 | W_GunLance_368 | 0870002F | G_Lan103 | 144 | Scissor Cannon |
| 08700171 | W_GunLance_369 | 08700020 | G_Lan072 | 148 | New Moon |
| 08700172 | W_GunLance_370 | 08700020 | G_Lan072 | 149 | New Moon+ |
| 08700173 | W_GunLance_371 | 08700020 | G_Lan072 | 150 | Avidya Gunlance |
| 08700174 | W_GunLance_372 | 08700008 | G_Lan032 | 156 | Barbarous Firelance+ |
| 08700175 | W_GunLance_373 | 08700008 | G_Lan032 | 157 | Pyre Pike |
| 08700176 | W_GunLance_374 | 08700008 | G_Lan032 | 158 | Pyre Pike+ |
| 08700177 | W_GunLance_375 | 0870001C | G_Lan068 | 162 | Barroth Hellraiser |
| 08700178 | W_GunLance_376 | 0870001C | G_Lan068 | 163 | Barroth Hellraiser+ |
| 08700179 | W_GunLance_377 | 0870001C | G_Lan068 | 164 | Barroth Reloader |
| 0870017A | W_GunLance_378 | 08700005 | G_Lan014 | 168 | Tigrex Gunlance+ |
| 0870017B | W_GunLance_379 | 08700005 | G_Lan014 | 169 | Great Tigrex Gunlance |
| 0870017C | W_GunLance_380 | 08700005 | G_Lan014 | 170 | Great Tigrex Gunlance+ |
| 0870017D | W_GunLance_381 | 0870001A | G_Lan066 | 175 | Lagomberatrix+ |
| 0870017F | W_GunLance_383 | 0870001A | G_Lan066 | 176 | Lagombalanche |
| 08700180 | W_GunLance_384 | 0870001B | G_Lan067 | 181 | Ludroth Shellbreaker+ |
| 08700181 | W_GunLance_385 | 0870001B | G_Lan067 | 182 | Droth Romeo |
| 08700182 | W_GunLance_386 | 0870001B | G_Lan067 | 183 | Droth Romeo+ |
| 08700183 | W_GunLance_387 | 0870003D | G_Lan117 | 184 | Golm Benedictus |
| 08700184 | W_GunLance_388 | 0870003D | G_Lan117 | 185 | Golm Benedictus+ |
| 08700185 | W_GunLance_389 | 0870003D | G_Lan117 | 186 | Resounding Gortrass |
| 08700186 | W_GunLance_390 | 0870000E | G_Lan054 | 193 | Araknablazer |
| 08700187 | W_GunLance_391 | 0870000E | G_Lan054 | 194 | Araknablazer+ |
| 08700188 | W_GunLance_392 | 0870000E | G_Lan054 | 195 | Shadow Silencer |
| 08700189 | W_GunLance_393 | 08700038 | G_Lan112 | 196 | Scarlet Lamplance |
| 0870018A | W_GunLance_394 | 08700038 | G_Lan112 | 197 | Scarlet Lamplance+ |
| 0870018B | W_GunLance_395 | 08700038 | G_Lan112 | 198 | Torci Da Lavater |
| 0870018C | W_GunLance_396 | 08700018 | G_Lan064 | 202 | Fiore Du Black |
| 0870018D | W_GunLance_397 | 08700018 | G_Lan064 | 203 | Fiore Tre Black |
| 0870018E | W_GunLance_398 | 08700017 | G_Lan063 | 207 | Fiore Du White |
| 0870018F | W_GunLance_399 | 08700017 | G_Lan063 | 208 | Fiore Tre White |
| 08700190 | W_GunLance_400 | 08700016 | G_Lan062 | 212 | Fiore Du Green |
| 08700191 | W_GunLance_401 | 08700016 | G_Lan062 | 213 | Fiore Tre Green |
| 08700192 | W_GunLance_402 | 0870000C | G_Lan052 | 217 | Sinister Shadowshot+ |
| 08700193 | W_GunLance_403 | 0870000C | G_Lan052 | 218 | Mighty Soulsacker |
| 08700194 | W_GunLance_404 | 08700037 | G_Lan111 | 219 | Devil's Destiny |
| 08700195 | W_GunLance_405 | 08700025 | G_Lan078 | 228 | Great Demon Gunlance+ |
| 08700196 | W_GunLance_406 | 08700025 | G_Lan078 | 229 | Dragon Gunlance |
| 08700197 | W_GunLance_407 | 0870000F | G_Lan055 | 234 | Skyrift Tempest |
| 08700199 | W_GunLance_409 | 08700009 | G_Lan040 | 241 | Bazel Kingtopper |
| 0870019A | W_GunLance_410 | 0870003A | G_Lan114 | 242 | Bazelpride |
| 0870019B | W_GunLance_411 | 08700010 | G_Lan056 | 237 | Skyrift Thunderstorm |
| 0870019D | W_GunLance_413 | 08700002 | G_Lan003 | 245 | Daora's Brigia+ |
| 0870019E | W_GunLance_414 | 08700002 | G_Lan003 | 246 | Daora's Tempest |
| 0870019F | W_GunLance_415 | 08700024 | G_Lan077 | 249 | Venomous Attar+ |
| 087001A0 | W_GunLance_416 | 08700024 | G_Lan077 | 250 | Venomous Perfume |
| 087001A1 | W_GunLance_417 | 08700028 | G_Lan082 | 253 | Crimson Furywing |
| 087001A2 | W_GunLance_418 | 08700032 | G_Lan106 | 220 | Tyrannenarm |
| 087001A3 | W_GunLance_419 | 08700032 | G_Lan106 | 221 | Tyrannenarm+ |
| 087001A4 | W_GunLance_420 | 08700032 | G_Lan106 | 222 | Hochmutsarm |
| 087001A5 | W_GunLance_421 | 08700033 | G_Lan107 | 223 | L'Onde |
| 087001A6 | W_GunLance_422 | 08700033 | G_Lan107 | 224 | La Forteresse |
| 087001A7 | W_GunLance_423 | 0870003E | G_Lan118 | 254 | Abyssal Rockslide |
| 087001A8 | W_GunLance_424 | 08700030 | G_Lan104 | 230 | Demonlord Gunlance |
| 087001A9 | W_GunLance_425 | 08700029 | G_Lan083 | 258 | Howlitzer+ |
| 087001AB | W_GunLance_427 | 08700029 | G_Lan083 | 259 | Roar of the Canyne |
| 087001AC | W_GunLance_428 | 08700014 | G_Lan060 | 263 | Mighty Cornpopper+ |
| 087001AE | W_GunLance_430 | 08700014 | G_Lan060 | 264 | Crunchy Cornpopper |
| 087001AF | W_GunLance_431 | 08700027 | G_Lan081 | 268 | Soporific Shellgun+ |
| 087001B0 | W_GunLance_432 | 08700027 | G_Lan081 | 269 | Dreamsniper |
| 087001B1 | W_GunLance_433 | 08700041 | G_Lan121 | 270 | Royal Order's Pledge |
| 087001B3 | W_GunLance_435 | 08700041 | G_Lan121 | 271 | Royal Order's Pledge+ |
| 087001B4 | W_GunLance_436 | 08700042 | G_Lan122 | 272 | Antique Machina GL |
| 087001B5 | W_GunLance_437 | 08700040 | G_Lan120 | 34 | Unknown |
| 087001B6 | W_GunLance_438 | 0870002E | G_Lan102 | 40 | Silver Rook |
| 087001B7 | W_GunLance_439 | 0870002D | G_Lan101 | 30 | Queen's Panoply |
| 087001B9 | W_GunLance_441 | 08700031 | G_Lan105 | 151 | Alioth's Asterism |
| 087001C0 | W_GunLance_448 | 08700003 | G_Lan005 | 128 | Thundering Striker |
| 087001C1 | W_GunLance_449 | 08700023 | G_Lan076 | 89 | Diablos Horncannon+ |
| 087001C4 | W_GunLance_452 | 0870002B | G_Lan085 | 3 | Champion Gunlance II |
| 087001C5 | W_GunLance_453 | 0870002B | G_Lan085 | 4 | Champion Gunlance III |
| 087001C6 | W_GunLance_454 | 0870002B | G_Lan085 | 5 | Guardian Gunlance |
| 087001D3 | W_GunLance_467 | 08700039 | G_Lan113 | 104 | Flamebringer Gunlance+ |
| 087001DD | W_GunLance_477 | 08700043 | G_Lan123 | 309 | Unknown |

# Dual Blades
| Weapon ID | Enum Name | Model ID | Model Name | Sort ID | Weapon Name |
| --- | --- | --- | --- | --- | --- |
| 08800000 | W_DualBlades_000 | 08800004 | D_Bld017 | 48 | Matched Slicers I |
| 08800001 | W_DualBlades_001 | 08800004 | D_Bld017 | 49 | Matched Slicers II |
| 08800002 | W_DualBlades_002 | 08800004 | D_Bld017 | 50 | Dual Daggers |
| 08800003 | W_DualBlades_003 | 08800013 | D_Bld057 | 51 | Hurricane I |
| 08800004 | W_DualBlades_004 | 08800013 | D_Bld057 | 52 | Hurricane II |
| 08800005 | W_DualBlades_005 | 08800013 | D_Bld057 | 53 | Cyclone |
| 08800006 | W_DualBlades_006 | 08800005 | D_Bld018 | 103 | Dual Hatchets I |
| 08800007 | W_DualBlades_007 | 08800005 | D_Bld018 | 104 | Dual Hatchets II |
| 08800008 | W_DualBlades_008 | 08800005 | D_Bld018 | 105 | Dual Cleavers |
| 08800009 | W_DualBlades_009 | 08800001 | D_Bld003 | 255 | Sworn Rapiers I |
| 0880000A | W_DualBlades_010 | 08800001 | D_Bld003 | 256 | Sworn Rapiers II |
| 0880000B | W_DualBlades_011 | 08800001 | D_Bld003 | 257 | Holy Sabers |
| 0880000C | W_DualBlades_012 | 08800014 | D_Bld058 | 260 | Altair I |
| 0880000D | W_DualBlades_013 | 08800014 | D_Bld058 | 261 | Altair II |
| 0880000E | W_DualBlades_014 | 08800014 | D_Bld058 | 262 | Fortis Gran |
| 0880000F | W_DualBlades_015 | 08800006 | D_Bld019 | 97 | Twin Chainsaws I |
| 08800010 | W_DualBlades_016 | 08800006 | D_Bld019 | 98 | Twin Chainsaws II |
| 08800011 | W_DualBlades_017 | 08800006 | D_Bld019 | 99 | Guillotines |
| 08800012 | W_DualBlades_018 | 08800015 | D_Bld059 | 81 | Gelid Mind I |
| 08800013 | W_DualBlades_019 | 08800015 | D_Bld059 | 82 | Gelid Mind II |
| 08800014 | W_DualBlades_020 | 08800015 | D_Bld059 | 83 | Gelid Soul |
| 08800015 | W_DualBlades_021 | 08800007 | D_Bld021 | 120 | Bone Hatchets I |
| 08800016 | W_DualBlades_022 | 08800007 | D_Bld021 | 121 | Bone Hatchets II |
| 08800017 | W_DualBlades_023 | 08800007 | D_Bld021 | 122 | Wild Hatchets |
| 08800018 | W_DualBlades_024 | 08800016 | D_Bld060 | 123 | Talon Carvers I |
| 08800019 | W_DualBlades_025 | 08800016 | D_Bld060 | 124 | Talon Carvers II |
| 0880001A | W_DualBlades_026 | 08800016 | D_Bld060 | 125 | Talon Twins |
| 0880001B | W_DualBlades_027 | 08800017 | D_Bld061 | 166 | Blazeblades I |
| 0880001C | W_DualBlades_028 | 08800017 | D_Bld061 | 167 | Blazeblades II |
| 0880001D | W_DualBlades_029 | 08800017 | D_Bld061 | 168 | Infernal Furies |
| 0880001E | W_DualBlades_030 | 0880000C | D_Bld050 | 6 | Kamura Glintblades I |
| 0880001F | W_DualBlades_031 | 0880000C | D_Bld050 | 7 | Kamura Glintblades II |
| 08800020 | W_DualBlades_032 | 0880000C | D_Bld050 | 8 | Kamura Glintblades III |
| 08800021 | W_DualBlades_033 | 0880000C | D_Bld050 | 9 | Kamura Glintblades IV |
| 08800022 | W_DualBlades_034 | 0880000C | D_Bld050 | 10 | Kamura Glintblades V |
| 08800023 | W_DualBlades_035 | 0880000C | D_Bld050 | 11 | Kamura Ninja Blades |
| 08800024 | W_DualBlades_036 | 0880002A | D_Bld083 | 275 | Rampage Twinblades I |
| 08800025 | W_DualBlades_037 | 0880002A | D_Bld083 | 276 | Rampage Twinblades II |
| 08800026 | W_DualBlades_038 | 0880002A | D_Bld083 | 277 | Rampage Twinblades III |
| 08800027 | W_DualBlades_039 | 0880002A | D_Bld083 | 280 | Rampage Twinblades S |
| 08800028 | W_DualBlades_040 | 0880002B | D_Bld0843 | 265 | Stealth Dango I |
| 08800029 | W_DualBlades_041 | 0880002B | D_Bld0843 | 266 | Stealth Dango II |
| 0880002A | W_DualBlades_042 | 0880002B | D_Bld0843 | 267 | Perfected Dango |
| 0880002B | W_DualBlades_043 | 08800019 | D_Bld064 | 240 | Felyne Claws I |
| 0880002C | W_DualBlades_044 | 08800019 | D_Bld064 | 241 | Felyne Claws II |
| 0880002D | W_DualBlades_045 | 08800019 | D_Bld064 | 242 | Raging Claws |
| 0880002E | W_DualBlades_046 | 08800029 | D_Bld082 | 245 | Rainy Jelly I |
| 0880002F | W_DualBlades_047 | 08800029 | D_Bld082 | 246 | Rainy Jelly II |
| 08800030 | W_DualBlades_048 | 08800029 | D_Bld082 | 247 | Rain of Gore |
| 08800031 | W_DualBlades_049 | 08800018 | D_Bld063 | 250 | Qornu Waga I |
| 08800032 | W_DualBlades_050 | 08800018 | D_Bld063 | 251 | Qornu Waga II |
| 08800033 | W_DualBlades_051 | 08800018 | D_Bld063 | 252 | Ro Waga |
| 08800034 | W_DualBlades_052 | 0880000D | D_Bld051 | 70 | Schirmscorn I |
| 08800035 | W_DualBlades_053 | 0880000D | D_Bld051 | 71 | Schirmscorn II |
| 08800036 | W_DualBlades_054 | 0880000D | D_Bld051 | 72 | Daybreak Daggers |
| 08800037 | W_DualBlades_055 | 0880000E | D_Bld052 | 181 | Frilled Claw I |
| 08800038 | W_DualBlades_056 | 0880000E | D_Bld052 | 182 | Frilled Claw II |
| 08800039 | W_DualBlades_057 | 0880000E | D_Bld052 | 183 | Illusory Frilled Claw |
| 0880003A | W_DualBlades_058 | 0880000F | D_Bld053 | 195 | Sinister Blades I |
| 0880003B | W_DualBlades_059 | 0880000F | D_Bld053 | 196 | Sinister Blades II |
| 0880003C | W_DualBlades_060 | 0880000F | D_Bld053 | 197 | Sinister Famineblades |
| 0880003D | W_DualBlades_061 | 08800010 | D_Bld054 | 17 | Mud Ripper I |
| 0880003E | W_DualBlades_062 | 08800010 | D_Bld054 | 18 | Mud Ripper II |
| 0880003F | W_DualBlades_063 | 08800010 | D_Bld054 | 19 | Mud Twister |
| 08800040 | W_DualBlades_064 | 08800011 | D_Bld055 | 212 | Azure Elder Blades I |
| 08800041 | W_DualBlades_065 | 08800011 | D_Bld055 | 213 | Azure Elder Blades II |
| 08800042 | W_DualBlades_066 | 08800011 | D_Bld055 | 214 | Abyssal Gale Blades |
| 08800043 | W_DualBlades_067 | 08800012 | D_Bld056 | 221 | Thunderbolt Blades I |
| 08800044 | W_DualBlades_068 | 08800012 | D_Bld056 | 222 | Abyssal Storm Blades |
| 08800045 | W_DualBlades_069 | 08800028 | D_Bld081 | 236 | Redwing Blades I |
| 08800046 | W_DualBlades_070 | 08800028 | D_Bld081 | 237 | Reddnaught Dragon Wing |
| 08800047 | W_DualBlades_071 | 0880001A | D_Bld065 | 109 | Cerulean Axes I |
| 08800048 | W_DualBlades_072 | 0880001A | D_Bld065 | 110 | Cerulean Axes II |
| 08800049 | W_DualBlades_073 | 0880001A | D_Bld065 | 111 | Ashigara Axes |
| 0880004A | W_DualBlades_074 | 0880001B | D_Bld066 | 190 | Snow Slicers I |
| 0880004B | W_DualBlades_075 | 0880001B | D_Bld066 | 191 | Snow Slicers II |
| 0880004C | W_DualBlades_076 | 0880001B | D_Bld066 | 192 | Snow Sisters |
| 0880004D | W_DualBlades_077 | 0880001C | D_Bld067 | 37 | Desperado I |
| 0880004E | W_DualBlades_078 | 0880001C | D_Bld067 | 38 | Desperado II |
| 0880004F | W_DualBlades_079 | 0880001C | D_Bld067 | 39 | The Kid |
| 08800050 | W_DualBlades_080 | 08800008 | D_Bld028 | 76 | Kulu's Peck I |
| 08800051 | W_DualBlades_081 | 08800008 | D_Bld028 | 77 | Kulu's Peck II |
| 08800052 | W_DualBlades_082 | 08800008 | D_Bld028 | 78 | Kulu's Lasher |
| 08800053 | W_DualBlades_083 | 0880001D | D_Bld068 | 172 | Ludroth Pair I |
| 08800054 | W_DualBlades_084 | 0880001D | D_Bld068 | 173 | Ludroth Pair II |
| 08800055 | W_DualBlades_085 | 0880001D | D_Bld068 | 174 | Double Droth |
| 08800056 | W_DualBlades_086 | 0880001E | D_Bld069 | 42 | Khezu Daggers I |
| 08800057 | W_DualBlades_087 | 0880001E | D_Bld069 | 43 | Khezu Daggers II |
| 08800058 | W_DualBlades_088 | 0880001E | D_Bld069 | 44 | Khezu Skards |
| 08800059 | W_DualBlades_089 | 08800009 | D_Bld029 | 154 | Jyura Duo I |
| 0880005A | W_DualBlades_090 | 08800009 | D_Bld029 | 155 | Jyura Duo II |
| 0880005B | W_DualBlades_091 | 08800009 | D_Bld029 | 156 | Jyura Pulverizers |
| 0880005C | W_DualBlades_092 | 08800003 | D_Bld012 | 31 | Blizzarioths I |
| 0880005D | W_DualBlades_093 | 08800003 | D_Bld012 | 32 | Blizzarioths II |
| 0880005E | W_DualBlades_094 | 08800003 | D_Bld012 | 33 | Mountain Blizzarioths |
| 0880005F | W_DualBlades_095 | 0880000A | D_Bld030 | 160 | Kadachi Twinblades I |
| 08800060 | W_DualBlades_096 | 0880000A | D_Bld030 | 161 | Kadachi Twinblades II |
| 08800061 | W_DualBlades_097 | 0880000A | D_Bld030 | 162 | Shockblades |
| 08800062 | W_DualBlades_098 | 0880000B | D_Bld031 | 114 | Flammenschild I |
| 08800063 | W_DualBlades_099 | 0880000B | D_Bld031 | 115 | Flammenschild II |
| 08800064 | W_DualBlades_100 | 0880000B | D_Bld031 | 116 | Gnashing Flammenschild |
| 08800065 | W_DualBlades_101 | 08800020 | D_Bld072 | 90 | Hidden Gemini I |
| 08800066 | W_DualBlades_102 | 08800020 | D_Bld072 | 91 | Hidden Gemini II |
| 08800067 | W_DualBlades_103 | 08800020 | D_Bld072 | 92 | Night Wings |
| 08800068 | W_DualBlades_104 | 08800021 | D_Bld073 | 63 | Morning Dawn I |
| 08800069 | W_DualBlades_105 | 08800021 | D_Bld073 | 64 | Morning Dawn II |
| 0880006A | W_DualBlades_106 | 08800021 | D_Bld073 | 65 | Evening Dusk |
| 0880006B | W_DualBlades_107 | 0880001F | D_Bld070 | 138 | Twin Flames I |
| 0880006C | W_DualBlades_108 | 0880001F | D_Bld070 | 139 | Twin Flames II |
| 0880006D | W_DualBlades_109 | 0880001F | D_Bld070 | 140 | Wyvern Lovers |
| 0880006E | W_DualBlades_110 | 08800022 | D_Bld074 | 26 | Usurper's Fulgur I |
| 0880006F | W_DualBlades_111 | 08800022 | D_Bld074 | 27 | Usurper's Fulgur II |
| 08800070 | W_DualBlades_112 | 08800022 | D_Bld074 | 28 | Despot's Blitz |
| 08800071 | W_DualBlades_113 | 08800023 | D_Bld075 | 57 | Rex Slicers I |
| 08800072 | W_DualBlades_114 | 08800023 | D_Bld075 | 58 | Rex Slicers II |
| 08800073 | W_DualBlades_115 | 08800023 | D_Bld075 | 59 | Tigrex Claws |
| 08800074 | W_DualBlades_116 | 08800024 | D_Bld076 | 148 | Diablos Bashers I |
| 08800075 | W_DualBlades_117 | 08800024 | D_Bld076 | 149 | Diablos Bashers II |
| 08800076 | W_DualBlades_118 | 08800024 | D_Bld076 | 150 | Diablos Mashers |
| 08800077 | W_DualBlades_119 | 08800025 | D_Bld077 | 224 | Icesteel Fang I |
| 08800078 | W_DualBlades_120 | 08800025 | D_Bld077 | 225 | Daora's Hook |
| 08800079 | W_DualBlades_121 | 08800000 | D_Bld001 | 228 | Twin Nails I |
| 0880007A | W_DualBlades_122 | 08800000 | D_Bld001 | 229 | Fire and Ice |
| 0880007B | W_DualBlades_123 | 08800026 | D_Bld078 | 232 | Rouge Flames I |
| 0880007C | W_DualBlades_124 | 08800026 | D_Bld078 | 233 | Dual Chameleos |
| 0880007D | W_DualBlades_125 | 08800027 | D_Bld079 | 206 | Suzuka Takamaru I |
| 0880007E | W_DualBlades_126 | 08800027 | D_Bld079 | 207 | Suzuka Takamaru II |
| 0880007F | W_DualBlades_127 | 08800027 | D_Bld079 | 208 | Suzuka Otakemaru |
| 08800080 | W_DualBlades_128 | 08800002 | D_Bld006 | 216 | Rookslayer Handaxes I |
| 08800081 | W_DualBlades_129 | 08800002 | D_Bld006 | 217 | Rookslayer Handaxes II |
| 08800082 | W_DualBlades_130 | 08800002 | D_Bld006 | 218 | Bazelhawk Rookslayer |
| 08800083 | W_DualBlades_131 | 0880002A | D_Bld083 | 278 | Rampage Twinblades IV |
| 08800084 | W_DualBlades_132 | 0880002A | D_Bld083 | 279 | Rampage Twinblades V |
| 08800085 | W_DualBlades_133 | 0880002C | D_Bld085 | 1 | Defender Dual Blades I |
| 08800086 | W_DualBlades_134 | 0880002C | D_Bld085 | 2 | Champion Dual Blades |
| 0880012C | W_DualBlades_300 | 0880002D | D_Bld100 | 12 | Kamura Warrior Blades |
| 0880012D | W_DualBlades_301 | 0880002D | D_Bld100 | 13 | Kamura Warrior Blades+ |
| 0880012E | W_DualBlades_302 | 0880002D | D_Bld100 | 14 | Fine Kamura Blades |
| 0880012F | W_DualBlades_303 | 0880003C | D_Bld115 | 15 | Duke's Cleavers |
| 08800130 | W_DualBlades_304 | 0880003C | D_Bld115 | 16 | Bloody Nails Wunde |
| 08800131 | W_DualBlades_305 | 08800010 | D_Bld054 | 20 | Mud Slicers |
| 08800132 | W_DualBlades_306 | 08800010 | D_Bld054 | 21 | Mud Slicers+ |
| 08800133 | W_DualBlades_307 | 08800010 | D_Bld054 | 22 | Mud Shredders |
| 08800134 | W_DualBlades_308 | 0880003A | D_Bld113 | 23 | Magma Slicers |
| 08800135 | W_DualBlades_309 | 0880003A | D_Bld113 | 25 | Magma Shredders |
| 08800136 | W_DualBlades_310 | 08800022 | D_Bld074 | 29 | Despot's Blitz+ |
| 08800137 | W_DualBlades_311 | 08800022 | D_Bld074 | 30 | Oppressor's Miracle |
| 08800138 | W_DualBlades_312 | 08800003 | D_Bld012 | 34 | Flame Blizzard |
| 08800139 | W_DualBlades_313 | 08800003 | D_Bld012 | 35 | Flame Blizzard+ |
| 0880013A | W_DualBlades_314 | 08800003 | D_Bld012 | 36 | Raider's Icecarvers |
| 0880013B | W_DualBlades_315 | 0880001C | D_Bld067 | 40 | The Kid+ |
| 0880013C | W_DualBlades_316 | 0880001C | D_Bld067 | 41 | The Legend |
| 0880013D | W_DualBlades_317 | 0880001E | D_Bld069 | 45 | Khezu Skards+ |
| 0880013E | W_DualBlades_318 | 0880001E | D_Bld069 | 46 | Blood Wind Skards |
| 0880013F | W_DualBlades_319 | 0880001E | D_Bld069 | 47 | Blood Wind Skards+ |
| 08800140 | W_DualBlades_320 | 08800013 | D_Bld057 | 54 | Cyclone+ |
| 08800141 | W_DualBlades_321 | 08800013 | D_Bld057 | 55 | Supercell |
| 08800142 | W_DualBlades_322 | 08800013 | D_Bld057 | 56 | Supercell+ |
| 08800143 | W_DualBlades_323 | 08800023 | D_Bld075 | 60 | Tigrex Claws+ |
| 08800144 | W_DualBlades_324 | 08800023 | D_Bld075 | 61 | Huge Tigrex Claws |
| 08800145 | W_DualBlades_325 | 08800023 | D_Bld075 | 62 | Huge Tigrex Claws+ |
| 08800146 | W_DualBlades_326 | 08800021 | D_Bld073 | 66 | Evening Dusk+ |
| 08800147 | W_DualBlades_327 | 08800021 | D_Bld073 | 67 | Dark Aurora |
| 08800148 | W_DualBlades_328 | 08800021 | D_Bld073 | 68 | Dark Aurora+ |
| 08800149 | W_DualBlades_329 | 08800037 | D_Bld110 | 69 | Unknown |
| 0880014A | W_DualBlades_330 | 0880000D | D_Bld051 | 73 | Dawnmoon Daggers |
| 0880014B | W_DualBlades_331 | 0880000D | D_Bld051 | 74 | Dawnmoon Daggers+ |
| 0880014C | W_DualBlades_332 | 0880000D | D_Bld051 | 75 | Dawnmoon Disrupters |
| 0880014D | W_DualBlades_333 | 08800008 | D_Bld028 | 79 | Kulu's Lasher+ |
| 0880014E | W_DualBlades_334 | 08800008 | D_Bld028 | 80 | Kulu Katolos Blades |
| 0880014F | W_DualBlades_335 | 08800015 | D_Bld059 | 84 | Gelid Spirit |
| 08800150 | W_DualBlades_336 | 08800015 | D_Bld059 | 85 | Gelid Spirit+ |
| 08800151 | W_DualBlades_337 | 08800015 | D_Bld059 | 86 | Gelid Heart |
| 08800152 | W_DualBlades_338 | 0880003D | D_Bld116 | 87 | Frostmoon Bloodclaws |
| 08800153 | W_DualBlades_339 | 0880003D | D_Bld116 | 88 | Frostmoon Bloodclaws+ |
| 08800154 | W_DualBlades_340 | 0880003D | D_Bld116 | 89 | Fengul Frostclaws |
| 08800155 | W_DualBlades_341 | 08800020 | D_Bld072 | 93 | Midnight Wings |
| 08800156 | W_DualBlades_342 | 08800020 | D_Bld072 | 94 | Midnight Wings+ |
| 08800157 | W_DualBlades_343 | 08800020 | D_Bld072 | 95 | Avidya Blades |
| 08800158 | W_DualBlades_344 | 08800006 | D_Bld019 | 100 | Guillotines+ |
| 08800159 | W_DualBlades_345 | 08800006 | D_Bld019 | 101 | Final Chainsaws |
| 0880015A | W_DualBlades_346 | 08800006 | D_Bld019 | 102 | Final Chainsaws+ |
| 0880015E | W_DualBlades_350 | 08800036 | D_Bld109 | 106 | Twin Wyvern Beams |
| 0880015F | W_DualBlades_351 | 08800036 | D_Bld109 | 107 | Twin Wyvern Beams+ |
| 08800160 | W_DualBlades_352 | 08800036 | D_Bld109 | 108 | Twin Wyvern Bolts |
| 08800161 | W_DualBlades_353 | 0880001A | D_Bld065 | 112 | Ashigara Axes+ |
| 08800162 | W_DualBlades_354 | 0880001A | D_Bld065 | 113 | Oeyama Axes |
| 08800163 | W_DualBlades_355 | 0880000B | D_Bld031 | 117 | Gnashing Flammenschild+ |
| 08800164 | W_DualBlades_356 | 0880000B | D_Bld031 | 118 | Lohenschild |
| 08800165 | W_DualBlades_357 | 0880000B | D_Bld031 | 119 | Lohenschild+ |
| 08800166 | W_DualBlades_358 | 08800016 | D_Bld060 | 126 | Talon Twins+ |
| 08800167 | W_DualBlades_359 | 08800016 | D_Bld060 | 127 | Talon Gemini |
| 08800168 | W_DualBlades_360 | 08800016 | D_Bld060 | 128 | Talon Gemini+ |
| 08800169 | W_DualBlades_361 | 08800035 | D_Bld108 | 129 | Zakun Twins |
| 0880016A | W_DualBlades_362 | 08800035 | D_Bld108 | 130 | Zakun Twins+ |
| 0880016B | W_DualBlades_363 | 08800035 | D_Bld108 | 131 | Terrible Twins |
| 0880016C | W_DualBlades_364 | 0880002F | D_Bld102 | 132 | Crab Horns |
| 0880016D | W_DualBlades_365 | 0880002F | D_Bld102 | 133 | Crab Horns+ |
| 0880016E | W_DualBlades_366 | 0880002F | D_Bld102 | 134 | Lobster Piercers |
| 0880016F | W_DualBlades_367 | 08800030 | D_Bld103 | 135 | Bladed Edges |
| 08800170 | W_DualBlades_368 | 08800030 | D_Bld103 | 136 | Bladed Edges+ |
| 08800171 | W_DualBlades_369 | 08800030 | D_Bld103 | 137 | Limb Cutter |
| 08800172 | W_DualBlades_370 | 0880001F | D_Bld070 | 141 | Wyvern Lovers+ |
| 08800173 | W_DualBlades_371 | 0880001F | D_Bld070 | 142 | Flaming Wyvern Lovers |
| 08800174 | W_DualBlades_372 | 08800040 | D_Bld119 | 144 | Rosenzahn |
| 08800175 | W_DualBlades_373 | 08800040 | D_Bld119 | 145 | Rosenzahn+ |
| 08800176 | W_DualBlades_374 | 08800040 | D_Bld119 | 146 | Rosenehrgeiz |
| 08800177 | W_DualBlades_375 | 08800024 | D_Bld076 | 151 | Diablos Mashers+ |
| 08800178 | W_DualBlades_376 | 08800024 | D_Bld076 | 152 | Diablos Smashers |
| 08800179 | W_DualBlades_377 | 08800024 | D_Bld076 | 153 | Diablos Smashers+ |
| 0880017A | W_DualBlades_378 | 08800009 | D_Bld029 | 157 | Jyura Pulverizers+ |
| 0880017B | W_DualBlades_379 | 08800009 | D_Bld029 | 158 | Valtos Os |
| 0880017C | W_DualBlades_380 | 08800009 | D_Bld029 | 159 | Valtos Os+ |
| 0880017D | W_DualBlades_381 | 0880000A | D_Bld030 | 163 | Shockblades+ |
| 0880017E | W_DualBlades_382 | 0880000A | D_Bld030 | 164 | Thunderblades |
| 0880017F | W_DualBlades_383 | 0880000A | D_Bld030 | 165 | Thunderblades+ |
| 08800180 | W_DualBlades_384 | 0880001D | D_Bld068 | 175 | Double Droth+ |
| 08800181 | W_DualBlades_385 | 0880001D | D_Bld068 | 176 | Double Droth Flood |
| 08800182 | W_DualBlades_386 | 0880001D | D_Bld068 | 177 | Double Droth Flood+ |
| 08800183 | W_DualBlades_387 | 0880003E | D_Bld117 | 178 | Golm Golm |
| 08800184 | W_DualBlades_388 | 0880003E | D_Bld117 | 179 | Golm Golm+ |
| 08800185 | W_DualBlades_389 | 0880003E | D_Bld117 | 180 | Binary Gorgoth |
| 08800186 | W_DualBlades_390 | 0880000E | D_Bld052 | 184 | Illusory Frilled Claw+ |
| 08800187 | W_DualBlades_391 | 0880000E | D_Bld052 | 185 | Nightmare Frilled Claws |
| 08800188 | W_DualBlades_392 | 0880000E | D_Bld052 | 186 | Nightmare Frilled Claws+ |
| 08800189 | W_DualBlades_393 | 08800039 | D_Bld112 | 187 | Bloom Snow Claws |
| 0880018A | W_DualBlades_394 | 08800039 | D_Bld112 | 188 | Bloom Snow Claws+ |
| 0880018B | W_DualBlades_395 | 08800039 | D_Bld112 | 189 | Glistening Snow Claws |
| 0880018C | W_DualBlades_396 | 08800017 | D_Bld061 | 169 | Infernal Fury Nova |
| 0880018D | W_DualBlades_397 | 08800017 | D_Bld061 | 170 | Infernal Fury Nova+ |
| 0880018E | W_DualBlades_398 | 08800017 | D_Bld061 | 171 | Unquenchable Flames |
| 0880018F | W_DualBlades_399 | 0880001B | D_Bld066 | 193 | Snow Sisters+ |
| 08800190 | W_DualBlades_400 | 0880001B | D_Bld066 | 194 | Snow Ravines |
| 08800191 | W_DualBlades_401 | 0880000F | D_Bld053 | 198 | Sinister Famineblades+ |
| 08800192 | W_DualBlades_402 | 0880000F | D_Bld053 | 199 | Mighty Soulchoker |
| 08800193 | W_DualBlades_403 | 08800038 | D_Bld111 | 200 | Blue Blaze Blades |
| 08800194 | W_DualBlades_404 | 08800027 | D_Bld079 | 209 | Suzuka Otakemaru+ |
| 08800195 | W_DualBlades_405 | 08800027 | D_Bld079 | 210 | Suzuka Akurou |
| 08800196 | W_DualBlades_406 | 08800011 | D_Bld055 | 215 | Twin Twisters |
| 08800198 | W_DualBlades_408 | 08800002 | D_Bld006 | 219 | Bazelhound Rookslayer |
| 08800199 | W_DualBlades_409 | 0880003B | D_Bld114 | 220 | Bazel Bombers |
| 0880019A | W_DualBlades_410 | 08800012 | D_Bld056 | 223 | Double Discharge |
| 0880019C | W_DualBlades_412 | 08800025 | D_Bld077 | 226 | Daora's Hook+ |
| 0880019D | W_DualBlades_413 | 08800025 | D_Bld077 | 227 | Daora's Ventus |
| 0880019E | W_DualBlades_414 | 08800000 | D_Bld001 | 230 | Fire and Ice+ |
| 0880019F | W_DualBlades_415 | 08800000 | D_Bld001 | 231 | Blizzard and Blaze |
| 088001A0 | W_DualBlades_416 | 08800026 | D_Bld078 | 234 | Dual Chameleos+ |
| 088001A1 | W_DualBlades_417 | 08800026 | D_Bld078 | 235 | Chameleos Blades |
| 088001A2 | W_DualBlades_418 | 08800028 | D_Bld081 | 238 | Crimson Twinwing |
| 088001A3 | W_DualBlades_419 | 08800033 | D_Bld106 | 201 | Fledderklauen |
| 088001A4 | W_DualBlades_420 | 08800033 | D_Bld106 | 202 | Fledderklauen+ |
| 088001A5 | W_DualBlades_421 | 08800033 | D_Bld106 | 203 | Aasklauen |
| 088001A6 | W_DualBlades_422 | 08800034 | D_Bld107 | 204 | Les Apôtres |
| 088001A7 | W_DualBlades_423 | 08800034 | D_Bld107 | 205 | Le Shangri-La |
| 088001A8 | W_DualBlades_424 | 0880003F | D_Bld118 | 239 | Abyssal Celestials |
| 088001A9 | W_DualBlades_425 | 08800031 | D_Bld104 | 211 | Demonlord Fist |
| 088001AA | W_DualBlades_426 | 08800019 | D_Bld064 | 243 | Raging Claws+ |
| 088001AB | W_DualBlades_427 | 08800019 | D_Bld064 | 244 | Raging Paws |
| 088001AC | W_DualBlades_428 | 08800029 | D_Bld082 | 248 | Rain of Gore+ |
| 088001AD | W_DualBlades_429 | 08800029 | D_Bld082 | 249 | Elegant Jelly |
| 088001AE | W_DualBlades_430 | 08800018 | D_Bld063 | 253 | Ro Waga+ |
| 088001B0 | W_DualBlades_432 | 08800018 | D_Bld063 | 254 | Gila Ro Waga |
| 088001B1 | W_DualBlades_433 | 08800001 | D_Bld003 | 258 | Holy Sabers+ |
| 088001B4 | W_DualBlades_436 | 08800001 | D_Bld003 | 259 | Sacred Espadas |
| 088001B5 | W_DualBlades_437 | 08800014 | D_Bld058 | 263 | Fortis Gran+ |
| 088001B6 | W_DualBlades_438 | 08800014 | D_Bld058 | 264 | Auditore Glam |
| 088001B7 | W_DualBlades_439 | 0880002B | D_Bld0843 | 268 | Stealth Dango Supreme |
| 088001B8 | W_DualBlades_440 | 0880002B | D_Bld0843 | 269 | Stealth Dango Ultimate |
| 088001B9 | W_DualBlades_441 | 08800042 | D_Bld121 | 272 | Royal Order's Rapiers |
| 088001BB | W_DualBlades_443 | 08800042 | D_Bld121 | 273 | Royal Order's Rapiers+ |
| 088001BC | W_DualBlades_444 | 08800043 | D_Bld122 | 274 | Antique Machina DB |
| 088001BD | W_DualBlades_445 | 08800041 | D_Bld120 | 147 | Unknown |
| 088001BE | W_DualBlades_446 | 0880002E | D_Bld101 | 143 | Wyvern Strife |
| 088001C0 | W_DualBlades_448 | 08800032 | D_Bld105 | 96 | Alkaid's Asterism |
| 088001D3 | W_DualBlades_467 | 08800044 | D_Bld123 | 270 | Elder Fugen's Blades |
| 088001D4 | W_DualBlades_468 | 08800044 | D_Bld123 | 271 | Elder Fugen's Blades+ |
| 088001D5 | W_DualBlades_469 | 0880002C | D_Bld085 | 3 | Champion Dual Blades II |
| 088001D6 | W_DualBlades_470 | 0880002C | D_Bld085 | 4 | Champion Dual Blades III |
| 088001D7 | W_DualBlades_471 | 0880002C | D_Bld085 | 5 | Guardian Dual Blades |
| 088001D8 | W_DualBlades_472 | 0880003A | D_Bld113 | 24 | Magma Slicers+ |
| 088001DC | W_DualBlades_476 | 08800045 | D_Bld124 | 303 | Unknown |

# Hunting Horn
| Weapon ID | Enum Name | Model ID | Model Name | Sort ID | Weapon Name |
| --- | --- | --- | --- | --- | --- |
| 08900000 | W_Horn_000 | 08900005 | Hrn018 | 71 | Metal Bagpipe I |
| 08900001 | W_Horn_001 | 08900005 | Hrn018 | 72 | Great Bagpipe |
| 08900002 | W_Horn_002 | 08900012 | Hrn058 | 69 | Iron Horn I |
| 08900003 | W_Horn_003 | 08900012 | Hrn058 | 70 | Wind Horn |
| 08900004 | W_Horn_004 | 08900013 | Hrn059 | 73 | Heavy Bagpipe I |
| 08900005 | W_Horn_005 | 08900013 | Hrn059 | 74 | Fortissimo |
| 08900006 | W_Horn_006 | 08900006 | Hrn020 | 140 | Bone Horn I |
| 08900007 | W_Horn_007 | 08900006 | Hrn020 | 141 | Bone Horn II |
| 08900008 | W_Horn_008 | 08900006 | Hrn020 | 142 | Hardened Bone Horn |
| 08900009 | W_Horn_009 | 08900014 | Hrn060 | 143 | Hunter's Horn I |
| 0890000A | W_Horn_010 | 08900014 | Hrn060 | 144 | Native's Horn |
| 0890000B | W_Horn_011 | 0890000A | Hrn050 | 6 | Kamura Chorus I |
| 0890000C | W_Horn_012 | 0890000A | Hrn050 | 7 | Kamura Chorus II |
| 0890000D | W_Horn_013 | 0890000A | Hrn050 | 8 | Kamura Chorus III |
| 0890000E | W_Horn_014 | 0890000A | Hrn050 | 9 | Kamura Chorus IV |
| 0890000F | W_Horn_015 | 0890000A | Hrn050 | 10 | Kamura Chorus V |
| 08900010 | W_Horn_016 | 0890000A | Hrn050 | 11 | Kamura Ninja Horn |
| 08900011 | W_Horn_017 | 0890002C | Hrn087 | 270 | Rampage Agitato I |
| 08900012 | W_Horn_018 | 0890002C | Hrn087 | 271 | Rampage Agitato II |
| 08900013 | W_Horn_019 | 0890002C | Hrn087 | 272 | Rampage Agitato III |
| 08900014 | W_Horn_020 | 0890002C | Hrn087 | 275 | Rampage Agitato S |
| 08900015 | W_Horn_021 | 0890002B | Hrn086 | 262 | Grass Flute I |
| 08900016 | W_Horn_022 | 0890002B | Hrn086 | 263 | Grass Flute II |
| 08900017 | W_Horn_023 | 0890002B | Hrn086 | 264 | Bombadgy's Cry |
| 08900018 | W_Horn_024 | 08900015 | Hrn061 | 251 | Magia Charm I |
| 08900019 | W_Horn_025 | 08900015 | Hrn061 | 252 | Magia Charm II |
| 0890001A | W_Horn_026 | 08900015 | Hrn061 | 253 | Magia Charm III |
| 0890001B | W_Horn_027 | 08900015 | Hrn061 | 254 | Magia Charmbell |
| 0890001C | W_Horn_028 | 08900016 | Hrn062 | 246 | Poison Fungasax I |
| 0890001D | W_Horn_029 | 08900016 | Hrn062 | 247 | Poison Fungasax II |
| 0890001E | W_Horn_030 | 08900016 | Hrn062 | 248 | Toxic Fungasax |
| 0890001F | W_Horn_031 | 08900017 | Hrn063 | 257 | Cornupion I |
| 08900020 | W_Horn_032 | 08900017 | Hrn063 | 258 | Cornupion II |
| 08900021 | W_Horn_033 | 08900017 | Hrn063 | 259 | Webbed Cornupion |
| 08900022 | W_Horn_034 | 0890000B | Hrn051 | 126 | Wind Thief Horn I |
| 08900023 | W_Horn_035 | 0890000B | Hrn051 | 127 | Wind Thief Horn II |
| 08900024 | W_Horn_036 | 0890000B | Hrn051 | 128 | Gale Horn |
| 08900025 | W_Horn_037 | 0890000C | Hrn052 | 120 | Frog Flute I |
| 08900026 | W_Horn_038 | 0890000C | Hrn052 | 121 | Frog Flute II |
| 08900027 | W_Horn_039 | 0890000C | Hrn052 | 122 | Amphibia Allargando |
| 08900028 | W_Horn_040 | 0890000D | Hrn053 | 60 | Frilled Flute I |
| 08900029 | W_Horn_041 | 0890000D | Hrn053 | 61 | Frilled Flute II |
| 0890002A | W_Horn_042 | 0890000D | Hrn053 | 62 | Illusory Flute |
| 0890002B | W_Horn_043 | 0890000E | Hrn054 | 201 | Sinister Strum I |
| 0890002C | W_Horn_044 | 0890000E | Hrn054 | 202 | Sinister Strum II |
| 0890002D | W_Horn_045 | 0890000E | Hrn054 | 203 | Sinister Shadestrum |
| 0890002E | W_Horn_046 | 0890000F | Hrn055 | 24 | Sublime Bell I |
| 0890002F | W_Horn_047 | 0890000F | Hrn055 | 25 | Sublime Bell II |
| 08900030 | W_Horn_048 | 0890000F | Hrn055 | 26 | Araknahorn |
| 08900031 | W_Horn_049 | 08900010 | Hrn056 | 218 | Azure Elder Horn I |
| 08900032 | W_Horn_050 | 08900010 | Hrn056 | 219 | Azure Elder Horn II |
| 08900033 | W_Horn_051 | 08900010 | Hrn056 | 220 | Abyssal Gale Horn |
| 08900034 | W_Horn_052 | 08900011 | Hrn057 | 222 | Thunderbolt Horn I |
| 08900035 | W_Horn_053 | 08900011 | Hrn057 | 223 | Abyssal Storm Horn |
| 08900036 | W_Horn_054 | 0890002A | Hrn084 | 242 | Redwing Flute I |
| 08900037 | W_Horn_055 | 0890002A | Hrn084 | 243 | Reddnaught Ritmico |
| 08900038 | W_Horn_056 | 08900018 | Hrn064 | 160 | Bull Grunt I |
| 08900039 | W_Horn_057 | 08900018 | Hrn064 | 161 | Bull Grunt II |
| 0890003A | W_Horn_058 | 08900018 | Hrn064 | 162 | Wild Grunt |
| 0890003B | W_Horn_059 | 08900019 | Hrn065 | 182 | Vicello Nulo I |
| 0890003C | W_Horn_060 | 08900019 | Hrn065 | 183 | Vicello Nulo II |
| 0890003D | W_Horn_061 | 08900019 | Hrn065 | 184 | Vicello Unu |
| 0890003E | W_Horn_062 | 0890001B | Hrn067 | 196 | Vicello Nulo White I |
| 0890003F | W_Horn_063 | 0890001B | Hrn067 | 197 | Vicello Nulo White II |
| 08900040 | W_Horn_064 | 0890001B | Hrn067 | 198 | Vicello Unu White |
| 08900041 | W_Horn_065 | 0890001A | Hrn066 | 191 | Vicello Nulo Green I |
| 08900042 | W_Horn_066 | 0890001A | Hrn066 | 192 | Vicello Nulo Green II |
| 08900043 | W_Horn_067 | 0890001A | Hrn066 | 193 | Vicello Unu Green |
| 08900044 | W_Horn_068 | 0890001C | Hrn068 | 185 | Vicello Nulo Black I |
| 08900045 | W_Horn_069 | 0890001C | Hrn068 | 186 | Vicello Nulo Black II |
| 08900046 | W_Horn_070 | 0890001C | Hrn068 | 187 | Vicello Uno Black |
| 08900047 | W_Horn_071 | 0890001D | Hrn069 | 43 | Zurogong Primo I |
| 08900048 | W_Horn_072 | 0890001D | Hrn069 | 44 | Zurogong Primo II |
| 08900049 | W_Horn_073 | 0890001D | Hrn069 | 45 | Zurogong Secundo |
| 0890004A | W_Horn_074 | 08900007 | Hrn029 | 171 | Kulu Mosso I |
| 0890004B | W_Horn_075 | 08900007 | Hrn029 | 172 | Kulu Mosso II |
| 0890004C | W_Horn_076 | 08900007 | Hrn029 | 173 | Kulu Grosso |
| 0890004D | W_Horn_077 | 0890001E | Hrn070 | 131 | Droth Drone I |
| 0890004E | W_Horn_078 | 0890001E | Hrn070 | 132 | Droth Drone II |
| 0890004F | W_Horn_079 | 0890001E | Hrn070 | 133 | Droth Roar |
| 08900050 | W_Horn_080 | 0890001F | Hrn071 | 114 | Sandpipe I |
| 08900051 | W_Horn_081 | 0890001F | Hrn071 | 115 | Sandpipe II |
| 08900052 | W_Horn_082 | 0890001F | Hrn071 | 116 | Sandcrier |
| 08900053 | W_Horn_083 | 08900020 | Hrn072 | 176 | Khezu Horn I |
| 08900054 | W_Horn_084 | 08900020 | Hrn072 | 177 | Khezu Horn II |
| 08900055 | W_Horn_085 | 08900020 | Hrn072 | 178 | Khezu Flute |
| 08900056 | W_Horn_086 | 08900008 | Hrn031 | 91 | Pukei Bagpipe I |
| 08900057 | W_Horn_087 | 08900008 | Hrn031 | 92 | Pukei Bagpipe II |
| 08900058 | W_Horn_088 | 08900008 | Hrn031 | 93 | Datura Lurr |
| 08900059 | W_Horn_089 | 08900021 | Hrn073 | 33 | Basarios Rock I |
| 0890005A | W_Horn_090 | 08900021 | Hrn073 | 34 | Basarios Rock Mk.II |
| 0890005B | W_Horn_091 | 08900021 | Hrn073 | 35 | Gigant Rock |
| 0890005C | W_Horn_092 | 08900001 | Hrn002 | 103 | Valkyrie Chordmaker I |
| 0890005D | W_Horn_093 | 08900001 | Hrn002 | 104 | Valkyrie Chordmaker II |
| 0890005E | W_Horn_094 | 08900001 | Hrn002 | 105 | Queen Chordmaker |
| 0890005F | W_Horn_095 | 08900022 | Hrn074 | 54 | Bariguiro I |
| 08900060 | W_Horn_096 | 08900022 | Hrn074 | 55 | Bariguiro II |
| 08900061 | W_Horn_097 | 08900022 | Hrn074 | 56 | Algiguiro |
| 08900062 | W_Horn_098 | 08900009 | Hrn034 | 97 | Flammenkornett I |
| 08900063 | W_Horn_099 | 08900009 | Hrn034 | 98 | Flammenkornett II |
| 08900064 | W_Horn_100 | 08900009 | Hrn034 | 99 | Forte Flammenkornett |
| 08900065 | W_Horn_101 | 08900004 | Hrn013 | 84 | Hidden Harmonic I |
| 08900066 | W_Horn_102 | 08900004 | Hrn013 | 85 | Hidden Harmonic II |
| 08900067 | W_Horn_103 | 08900004 | Hrn013 | 86 | Cry in the Night |
| 08900068 | W_Horn_104 | 08900023 | Hrn076 | 17 | Poetic Bell I |
| 08900069 | W_Horn_105 | 08900023 | Hrn076 | 18 | Poetic Bell II |
| 0890006A | W_Horn_106 | 08900023 | Hrn076 | 19 | Summoning Bell |
| 0890006B | W_Horn_107 | 08900024 | Hrn077 | 166 | Flame Feroce I |
| 0890006C | W_Horn_108 | 08900024 | Hrn077 | 167 | Flame Feroce II |
| 0890006D | W_Horn_109 | 08900024 | Hrn077 | 168 | Rathalos Feroce |
| 0890006E | W_Horn_110 | 08900025 | Hrn078 | 38 | Usurper's Growl I |
| 0890006F | W_Horn_111 | 08900025 | Hrn078 | 39 | Usurper's Growl II |
| 08900070 | W_Horn_112 | 08900025 | Hrn078 | 40 | Despot's Thunderclap |
| 08900071 | W_Horn_113 | 08900003 | Hrn012 | 48 | Striped Dragonga I |
| 08900072 | W_Horn_114 | 08900003 | Hrn012 | 49 | Striped Dragonga II |
| 08900073 | W_Horn_115 | 08900003 | Hrn012 | 50 | Tigrex Horn |
| 08900074 | W_Horn_116 | 08900026 | Hrn080 | 154 | Duo Horn I |
| 08900075 | W_Horn_117 | 08900026 | Hrn080 | 155 | Duo Horn II |
| 08900076 | W_Horn_118 | 08900026 | Hrn080 | 156 | Duo Risoluto |
| 08900077 | W_Horn_119 | 08900027 | Hrn081 | 230 | Daora's Taus I |
| 08900078 | W_Horn_120 | 08900027 | Hrn081 | 231 | Daora's Baphophone |
| 08900079 | W_Horn_121 | 08900000 | Hrn001 | 234 | Teostra's Tiple I |
| 0890007A | W_Horn_122 | 08900000 | Hrn001 | 235 | Teostra's Orphée |
| 0890007B | W_Horn_123 | 08900028 | Hrn082 | 238 | Blessed Ocarina I |
| 0890007C | W_Horn_124 | 08900028 | Hrn082 | 239 | Cursed Ocarina |
| 0890007D | W_Horn_125 | 08900029 | Hrn083 | 212 | Denden Daiko I |
| 0890007E | W_Horn_126 | 08900029 | Hrn083 | 213 | Denden Daiko II |
| 0890007F | W_Horn_127 | 08900029 | Hrn083 | 214 | Denden Doomsounder |
| 08900080 | W_Horn_128 | 08900002 | Hrn006 | 225 | Rookslayer Drum I |
| 08900081 | W_Horn_129 | 08900002 | Hrn006 | 226 | Rookslayer Drum II |
| 08900082 | W_Horn_130 | 08900002 | Hrn006 | 227 | Bazelreid Rookslayer |
| 08900083 | W_Horn_131 | 0890002C | Hrn087 | 273 | Rampage Agitato IV |
| 08900084 | W_Horn_132 | 0890002C | Hrn087 | 274 | Rampage Agitato V |
| 08900085 | W_Horn_133 | 0890002D | Hrn088 | 1 | Defender Horn I |
| 08900086 | W_Horn_134 | 0890002D | Hrn088 | 2 | Champion Horn |
| 0890012C | W_Horn_300 | 0890002E | Hrn100 | 12 | Kamura Warrior Flute |
| 0890012D | W_Horn_301 | 0890002E | Hrn100 | 13 | Kamura Warrior Flute+ |
| 0890012E | W_Horn_302 | 0890002E | Hrn100 | 14 | Fine Kamura Flute |
| 0890012F | W_Horn_303 | 0890003C | Hrn114 | 15 | Duke's Grail |
| 08900130 | W_Horn_304 | 0890003C | Hrn114 | 16 | Magician's Allure |
| 08900131 | W_Horn_305 | 08900023 | Hrn076 | 20 | Summoning Bell+ |
| 08900132 | W_Horn_306 | 08900023 | Hrn076 | 21 | Sublime Bell |
| 08900133 | W_Horn_307 | 08900023 | Hrn076 | 22 | Sublime Bell+ |
| 08900134 | W_Horn_308 | 08900037 | Hrn109 | 23 | Unknown |
| 08900135 | W_Horn_309 | 0890000F | Hrn055 | 27 | Araknatootle |
| 08900136 | W_Horn_310 | 0890000F | Hrn055 | 28 | Araknatootle+ |
| 08900137 | W_Horn_311 | 0890000F | Hrn055 | 29 | Doomed Bell |
| 08900138 | W_Horn_312 | 0890003A | Hrn112 | 30 | Garance Toll |
| 08900139 | W_Horn_313 | 0890003A | Hrn112 | 31 | Garance Toll+ |
| 0890013A | W_Horn_314 | 0890003A | Hrn112 | 32 | Kampa Da Lavater |
| 0890013B | W_Horn_315 | 08900021 | Hrn073 | 36 | Gigant Rock+ |
| 0890013C | W_Horn_316 | 08900021 | Hrn073 | 37 | Titan's Rock |
| 0890013D | W_Horn_317 | 08900025 | Hrn078 | 41 | Despot's Thunderclap+ |
| 0890013E | W_Horn_318 | 08900025 | Hrn078 | 42 | Oppressor's Boon |
| 0890013F | W_Horn_319 | 0890001D | Hrn069 | 46 | Zurogong Secundo+ |
| 08900140 | W_Horn_320 | 0890001D | Hrn069 | 47 | Zurogong Tertio |
| 08900141 | W_Horn_321 | 08900003 | Hrn012 | 51 | Tigrex Horn+ |
| 08900142 | W_Horn_322 | 08900003 | Hrn012 | 52 | Tigrex Roar |
| 08900143 | W_Horn_323 | 08900003 | Hrn012 | 53 | Tigrex Roar+ |
| 08900144 | W_Horn_324 | 08900022 | Hrn074 | 57 | Guiro Frula |
| 08900145 | W_Horn_325 | 08900022 | Hrn074 | 58 | Guiro Frula+ |
| 08900146 | W_Horn_326 | 08900022 | Hrn074 | 59 | Frigiguiro |
| 08900147 | W_Horn_327 | 0890000D | Hrn053 | 63 | Illusory Flute+ |
| 08900148 | W_Horn_328 | 0890000D | Hrn053 | 64 | Nightmare Flute |
| 08900149 | W_Horn_329 | 0890000D | Hrn053 | 65 | Nightmare Flute+ |
| 0890014A | W_Horn_330 | 08900039 | Hrn111 | 66 | Bloom Snow Flute |
| 0890014B | W_Horn_331 | 08900039 | Hrn111 | 67 | Bloom Snow Flute+ |
| 0890014C | W_Horn_332 | 08900039 | Hrn111 | 68 | Flicker Blizzard Flute |
| 0890014D | W_Horn_333 | 08900013 | Hrn059 | 75 | Fortissimo+ |
| 0890014E | W_Horn_334 | 08900013 | Hrn059 | 76 | Rinforzato |
| 0890014F | W_Horn_335 | 08900013 | Hrn059 | 77 | Rinforzato+ |
| 08900150 | W_Horn_336 | 08900036 | Hrn108 | 78 | Grundner Flap |
| 08900151 | W_Horn_337 | 08900036 | Hrn108 | 79 | Grundner Flap+ |
| 08900152 | W_Horn_338 | 08900036 | Hrn108 | 80 | Grünlicht Flap |
| 08900153 | W_Horn_339 | 0890003D | Hrn115 | 81 | Frostmoon Wailer |
| 08900154 | W_Horn_340 | 0890003D | Hrn115 | 82 | Frostmoon Wailer+ |
| 08900155 | W_Horn_341 | 0890003D | Hrn115 | 83 | Harmonic Resonance |
| 08900156 | W_Horn_342 | 08900004 | Hrn013 | 87 | Horn of Deprivation |
| 08900157 | W_Horn_343 | 08900004 | Hrn013 | 88 | Horn of Deprivation+ |
| 08900158 | W_Horn_344 | 08900004 | Hrn013 | 89 | Avidya Harmonic |
| 08900159 | W_Horn_345 | 08900008 | Hrn031 | 94 | Datura Lurr+ |
| 0890015A | W_Horn_346 | 08900008 | Hrn031 | 95 | Datura Accelerando |
| 0890015B | W_Horn_347 | 08900008 | Hrn031 | 96 | Datura Accelerando+ |
| 0890015C | W_Horn_348 | 08900009 | Hrn034 | 100 | Forte Flammenkornett+ |
| 0890015D | W_Horn_349 | 08900009 | Hrn034 | 101 | Horn of the Indomitable |
| 0890015E | W_Horn_350 | 08900009 | Hrn034 | 102 | Horn of the Indomitable+ |
| 0890015F | W_Horn_351 | 08900001 | Hrn002 | 106 | Queen Chordmaker+ |
| 08900160 | W_Horn_352 | 08900001 | Hrn002 | 107 | Queen's Harmonium |
| 08900161 | W_Horn_353 | 08900001 | Hrn002 | 108 | Queen's Harmonium+ |
| 08900162 | W_Horn_354 | 08900040 | Hrn118 | 110 | Rosengitarre |
| 08900163 | W_Horn_355 | 08900040 | Hrn118 | 111 | Rosengitarre+ |
| 08900164 | W_Horn_356 | 08900040 | Hrn118 | 112 | Rosenseele |
| 08900165 | W_Horn_357 | 0890001F | Hrn071 | 117 | Sandcrier+ |
| 08900166 | W_Horn_358 | 0890001F | Hrn071 | 118 | Sandscreecher |
| 08900167 | W_Horn_359 | 0890001F | Hrn071 | 119 | Sandscreecher+ |
| 08900168 | W_Horn_360 | 0890000C | Hrn052 | 123 | Amphibia Allargando+ |
| 08900169 | W_Horn_361 | 0890000C | Hrn052 | 124 | Amphibia Larghetto |
| 0890016A | W_Horn_362 | 0890000C | Hrn052 | 125 | Amphibia Larghetto+ |
| 0890016B | W_Horn_363 | 0890000B | Hrn051 | 129 | Gale Horn+ |
| 0890016C | W_Horn_364 | 0890000B | Hrn051 | 130 | Great Gale Horn |
| 0890016D | W_Horn_365 | 0890001E | Hrn070 | 134 | Droth Roar+ |
| 0890016E | W_Horn_366 | 0890001E | Hrn070 | 135 | Echoing Droth Roar |
| 0890016F | W_Horn_367 | 0890001E | Hrn070 | 136 | Echoing Droth Roar+ |
| 08900170 | W_Horn_368 | 0890003E | Hrn116 | 137 | Golm Drum |
| 08900171 | W_Horn_369 | 0890003E | Hrn116 | 138 | Golm Drum+ |
| 08900172 | W_Horn_370 | 0890003E | Hrn116 | 139 | Seismic Pauken |
| 08900176 | W_Horn_374 | 08900030 | Hrn102 | 148 | Shell Castanet |
| 08900177 | W_Horn_375 | 08900030 | Hrn102 | 149 | Shell Castanet+ |
| 08900178 | W_Horn_376 | 08900030 | Hrn102 | 150 | Colored Castanet |
| 08900179 | W_Horn_377 | 08900035 | Hrn107 | 151 | Vadya Muse |
| 0890017A | W_Horn_378 | 08900035 | Hrn107 | 152 | Vadya Muse+ |
| 0890017B | W_Horn_379 | 08900035 | Hrn107 | 153 | Allysyl Muse |
| 0890017C | W_Horn_380 | 08900026 | Hrn080 | 157 | Duo Risoluto+ |
| 0890017D | W_Horn_381 | 08900026 | Hrn080 | 158 | Horned Tyrant's Horn |
| 0890017E | W_Horn_382 | 08900026 | Hrn080 | 159 | Horned Tyrant's Horn+ |
| 0890017F | W_Horn_383 | 08900018 | Hrn064 | 163 | Feral Grunt |
| 08900180 | W_Horn_384 | 08900018 | Hrn064 | 164 | Feral Grunt+ |
| 08900181 | W_Horn_385 | 08900018 | Hrn064 | 165 | Barbarian Grunt |
| 08900182 | W_Horn_386 | 08900044 | Hrn122 | 145 | Sonic Glass |
| 08900183 | W_Horn_387 | 08900044 | Hrn122 | 146 | Sonic Glass+ |
| 08900184 | W_Horn_388 | 08900044 | Hrn122 | 147 | Glass Queen |
| 08900185 | W_Horn_389 | 08900024 | Hrn077 | 169 | Rathalos Feroce+ |
| 08900186 | W_Horn_390 | 08900024 | Hrn077 | 170 | Ophelia's Grace |
| 08900187 | W_Horn_391 | 08900007 | Hrn029 | 174 | Kulu Grosso+ |
| 08900188 | W_Horn_392 | 08900007 | Hrn029 | 175 | Kulu Katolos Mosso |
| 08900189 | W_Horn_393 | 08900020 | Hrn072 | 179 | Khezu Flute+ |
| 0890018A | W_Horn_394 | 08900020 | Hrn072 | 180 | Khezu Keen |
| 0890018B | W_Horn_395 | 08900020 | Hrn072 | 181 | Khezu Keen+ |
| 0890018C | W_Horn_396 | 0890001C | Hrn068 | 188 | Vicello Du Black |
| 0890018D | W_Horn_397 | 0890001C | Hrn068 | 189 | Vicello Tre Black |
| 0890018E | W_Horn_398 | 0890001C | Hrn068 | 190 | Vicello Kvar Black |
| 0890018F | W_Horn_399 | 0890001A | Hrn066 | 194 | Vicello Du Green |
| 08900190 | W_Horn_400 | 0890001A | Hrn066 | 195 | Vicello Tre Green |
| 08900191 | W_Horn_401 | 0890001B | Hrn067 | 199 | Vicello Du White |
| 08900192 | W_Horn_402 | 0890001B | Hrn067 | 200 | Vicello Tre White |
| 08900193 | W_Horn_403 | 0890000E | Hrn054 | 204 | Sinister Shadestrum+ |
| 08900194 | W_Horn_404 | 0890000E | Hrn054 | 205 | Mighty Souleraser |
| 08900195 | W_Horn_405 | 08900038 | Hrn110 | 206 | Devil's Lute |
| 08900196 | W_Horn_406 | 08900029 | Hrn083 | 215 | Denden Doomsounder+ |
| 08900197 | W_Horn_407 | 08900029 | Hrn083 | 216 | Denden Delugesong |
| 08900198 | W_Horn_408 | 08900010 | Hrn056 | 221 | Skytremor Typhoon |
| 0890019A | W_Horn_410 | 08900002 | Hrn006 | 228 | Baselsium Rookslayer |
| 0890019B | W_Horn_411 | 0890003B | Hrn113 | 229 | Bazel Valdi Rooksearer |
| 0890019C | W_Horn_412 | 08900011 | Hrn057 | 224 | Skytremor Rumble |
| 0890019E | W_Horn_414 | 08900027 | Hrn081 | 232 | Daora's Baphophone+ |
| 0890019F | W_Horn_415 | 08900027 | Hrn081 | 233 | Daora's Diabassoon |
| 089001A0 | W_Horn_416 | 08900000 | Hrn001 | 236 | Teostra's Orphée+ |
| 089001A1 | W_Horn_417 | 08900000 | Hrn001 | 237 | Teostra's Musica |
| 089001A2 | W_Horn_418 | 08900028 | Hrn082 | 240 | Cursed Ocarina+ |
| 089001A3 | W_Horn_419 | 08900028 | Hrn082 | 241 | Genie's Ocarina |
| 089001A4 | W_Horn_420 | 0890002A | Hrn084 | 244 | Crimson Clearwing |
| 089001A5 | W_Horn_421 | 08900033 | Hrn105 | 207 | Kummerklang |
| 089001A6 | W_Horn_422 | 08900033 | Hrn105 | 208 | Kummerklang+ |
| 089001A7 | W_Horn_423 | 08900033 | Hrn105 | 209 | Trauerklang |
| 089001A8 | W_Horn_424 | 08900034 | Hrn106 | 210 | La Sépulture |
| 089001A9 | W_Horn_425 | 08900034 | Hrn106 | 211 | Le Grégorien |
| 089001AA | W_Horn_426 | 0890003F | Hrn117 | 245 | Abyssal Hollow |
| 089001AB | W_Horn_427 | 08900031 | Hrn103 | 217 | Demonlord Djembe |
| 089001AC | W_Horn_428 | 08900016 | Hrn062 | 249 | Toxic Fungasax+ |
| 089001AE | W_Horn_430 | 08900016 | Hrn062 | 250 | Mycotoxic Fungasax |
| 089001AF | W_Horn_431 | 08900015 | Hrn061 | 255 | Magia Charmbell+ |
| 089001B1 | W_Horn_433 | 08900015 | Hrn061 | 256 | Bell of Laertes |
| 089001B2 | W_Horn_434 | 08900017 | Hrn063 | 260 | Hamlet's Horn |
| 089001B4 | W_Horn_436 | 08900017 | Hrn063 | 261 | Gossamer Cornupion |
| 089001B5 | W_Horn_437 | 0890002B | Hrn086 | 265 | Bombadgy's Cry+ |
| 089001B6 | W_Horn_438 | 0890002B | Hrn086 | 266 | Raccoon Dog Auldhorn |
| 089001B7 | W_Horn_439 | 08900042 | Hrn120 | 267 | Royal Order's Horn |
| 089001B9 | W_Horn_441 | 08900042 | Hrn120 | 268 | Royal Order's Horn+ |
| 089001BA | W_Horn_442 | 08900043 | Hrn121 | 269 | Antique Machina HH |
| 089001BB | W_Horn_443 | 08900041 | Hrn119 | 113 | Unknown |
| 089001BC | W_Horn_444 | 0890002F | Hrn101 | 109 | Gold Chordmaker |
| 089001BE | W_Horn_446 | 08900032 | Hrn104 | 90 | Namalsadirah's Asterism |
| 089001C5 | W_Horn_453 | 0890002D | Hrn088 | 3 | Champion Horn II |
| 089001C6 | W_Horn_454 | 0890002D | Hrn088 | 4 | Champion Horn III |
| 089001C7 | W_Horn_455 | 0890002D | Hrn088 | 5 | Guardian Horn |
| 089001CB | W_Horn_459 | 08900045 | Hrn123 | 292 | Unknown |

# Insect Glaive
| Weapon ID | Enum Name | Model ID | Model Name | Sort ID | Weapon Name |
| --- | --- | --- | --- | --- | --- |
| 08A00000 | W_InsectGlaive_000 | 08A00011 | I_Gla058 | 55 | Iron Bayonet I |
| 08A00001 | W_InsectGlaive_001 | 08A00011 | I_Gla058 | 56 | Iron Bayonet II |
| 08A00002 | W_InsectGlaive_002 | 08A00011 | I_Gla058 | 57 | Hiten Blade |
| 08A00003 | W_InsectGlaive_003 | 08A00004 | I_Gla018 | 52 | Iron Blade I |
| 08A00004 | W_InsectGlaive_004 | 08A00004 | I_Gla018 | 53 | Iron Blade II |
| 08A00005 | W_InsectGlaive_005 | 08A00004 | I_Gla018 | 54 | Steel Blade |
| 08A00006 | W_InsectGlaive_006 | 08A00005 | I_Gla020 | 111 | Bone Staff I |
| 08A00007 | W_InsectGlaive_007 | 08A00005 | I_Gla020 | 112 | Bone Staff II |
| 08A00008 | W_InsectGlaive_008 | 08A00005 | I_Gla020 | 113 | Aerial Glaive |
| 08A00009 | W_InsectGlaive_009 | 08A00012 | I_Gla059 | 114 | Sturdy Glaive I |
| 08A0000A | W_InsectGlaive_010 | 08A00012 | I_Gla059 | 115 | Sturdy Glaive II |
| 08A0000B | W_InsectGlaive_011 | 08A00012 | I_Gla059 | 116 | Sturdy Glaive Redux |
| 08A0000C | W_InsectGlaive_012 | 08A00013 | I_Gla060 | 126 | Sky-High Glaive I |
| 08A0000D | W_InsectGlaive_013 | 08A00013 | I_Gla060 | 127 | Sky-High Glaive II |
| 08A0000E | W_InsectGlaive_014 | 08A00013 | I_Gla060 | 128 | Highest of Glaives |
| 08A0000F | W_InsectGlaive_015 | 08A00009 | I_Gla050 | 6 | Kamura Glaive I |
| 08A00010 | W_InsectGlaive_016 | 08A00009 | I_Gla050 | 7 | Kamura Glaive II |
| 08A00011 | W_InsectGlaive_017 | 08A00009 | I_Gla050 | 8 | Kamura Glaive III |
| 08A00012 | W_InsectGlaive_018 | 08A00009 | I_Gla050 | 9 | Kamura Glaive IV |
| 08A00013 | W_InsectGlaive_019 | 08A00009 | I_Gla050 | 10 | Kamura Glaive V |
| 08A00014 | W_InsectGlaive_020 | 08A00009 | I_Gla050 | 11 | Kamura Ninja Glaive |
| 08A00015 | W_InsectGlaive_021 | 08A00029 | I_Gla083 | 261 | Rampage Glaive I |
| 08A00016 | W_InsectGlaive_022 | 08A00029 | I_Gla083 | 262 | Rampage Glaive II |
| 08A00017 | W_InsectGlaive_023 | 08A00029 | I_Gla083 | 263 | Rampage Glaive III |
| 08A00018 | W_InsectGlaive_024 | 08A00029 | I_Gla083 | 266 | Rampage Glaive S |
| 08A00019 | W_InsectGlaive_025 | 08A00028 | I_Gla082 | 253 | Brush Glaive I |
| 08A0001A | W_InsectGlaive_026 | 08A00028 | I_Gla082 | 254 | Brush Glaive II |
| 08A0001B | W_InsectGlaive_027 | 08A00028 | I_Gla082 | 255 | Watercolor Glaive |
| 08A0001C | W_InsectGlaive_028 | 08A00014 | I_Gla061 | 247 | Magia Pitareen I |
| 08A0001D | W_InsectGlaive_029 | 08A00014 | I_Gla061 | 248 | Magia Pitareen II |
| 08A0001E | W_InsectGlaive_030 | 08A00014 | I_Gla061 | 249 | Magia Pitareen III |
| 08A0001F | W_InsectGlaive_031 | 08A00014 | I_Gla061 | 250 | Magia Crescent |
| 08A00020 | W_InsectGlaive_032 | 08A00015 | I_Gla063 | 242 | Deathport Staff I |
| 08A00021 | W_InsectGlaive_033 | 08A00015 | I_Gla063 | 243 | Deathport Staff II |
| 08A00022 | W_InsectGlaive_034 | 08A00015 | I_Gla063 | 244 | Garamorse |
| 08A00023 | W_InsectGlaive_035 | 08A0000A | I_Gla051 | 89 | Aknosom Pike I |
| 08A00024 | W_InsectGlaive_036 | 08A0000A | I_Gla051 | 90 | Aknosom Pike II |
| 08A00025 | W_InsectGlaive_037 | 08A0000A | I_Gla051 | 91 | Daybreak Glaive |
| 08A00026 | W_InsectGlaive_038 | 08A0000B | I_Gla052 | 46 | Leaping Glaive I |
| 08A00027 | W_InsectGlaive_039 | 08A0000B | I_Gla052 | 47 | Leaping Glaive II |
| 08A00028 | W_InsectGlaive_040 | 08A0000B | I_Gla052 | 48 | Leapfrog |
| 08A00029 | W_InsectGlaive_041 | 08A0000C | I_Gla053 | 31 | Frilled Jab I |
| 08A0002A | W_InsectGlaive_042 | 08A0000C | I_Gla053 | 32 | Frilled Jab II |
| 08A0002B | W_InsectGlaive_043 | 08A0000C | I_Gla053 | 33 | Illusory Frilled Jab |
| 08A0002C | W_InsectGlaive_044 | 08A0000D | I_Gla054 | 206 | Sinister Staff I |
| 08A0002D | W_InsectGlaive_045 | 08A0000D | I_Gla054 | 207 | Sinister Staff II |
| 08A0002E | W_InsectGlaive_046 | 08A0000D | I_Gla054 | 208 | Sinister Shadowstaff |
| 08A0002F | W_InsectGlaive_047 | 08A0000E | I_Gla055 | 144 | Gossglaive I |
| 08A00030 | W_InsectGlaive_048 | 08A0000E | I_Gla055 | 145 | Gossglaive II |
| 08A00031 | W_InsectGlaive_049 | 08A0000E | I_Gla055 | 146 | Abominable Glaive |
| 08A00032 | W_InsectGlaive_050 | 08A0000F | I_Gla056 | 223 | Azure Elder Glaive I |
| 08A00033 | W_InsectGlaive_051 | 08A0000F | I_Gla056 | 224 | Azure Elder Glaive II |
| 08A00034 | W_InsectGlaive_052 | 08A0000F | I_Gla056 | 225 | Abyssal Gale Glaive |
| 08A00035 | W_InsectGlaive_053 | 08A00010 | I_Gla057 | 227 | Thunderbolt Glaive I |
| 08A00036 | W_InsectGlaive_054 | 08A00010 | I_Gla057 | 228 | Abyssal Storm Glaive |
| 08A00037 | W_InsectGlaive_055 | 08A00026 | I_Gla080 | 238 | Redwing Glaive I |
| 08A00038 | W_InsectGlaive_056 | 08A00026 | I_Gla080 | 239 | Reddnaught Shuma |
| 08A00039 | W_InsectGlaive_057 | 08A00016 | I_Gla064 | 182 | Rielle Nulo I |
| 08A0003A | W_InsectGlaive_058 | 08A00016 | I_Gla064 | 183 | Rielle Nulo II |
| 08A0003B | W_InsectGlaive_059 | 08A00016 | I_Gla064 | 184 | Rielle Unu |
| 08A0003C | W_InsectGlaive_060 | 08A00019 | I_Gla067 | 185 | Rielle Nulo Red I |
| 08A0003D | W_InsectGlaive_061 | 08A00019 | I_Gla067 | 186 | Rielle Nulo Red II |
| 08A0003E | W_InsectGlaive_062 | 08A00019 | I_Gla067 | 187 | Rielle Vermiglio |
| 08A0003F | W_InsectGlaive_063 | 08A00018 | I_Gla066 | 196 | Rielle Nulo White I |
| 08A00040 | W_InsectGlaive_064 | 08A00018 | I_Gla066 | 197 | Rielle Nulo White II |
| 08A00041 | W_InsectGlaive_065 | 08A00018 | I_Gla066 | 198 | Rielle Unu White |
| 08A00042 | W_InsectGlaive_066 | 08A00017 | I_Gla065 | 201 | Rielle Nulo Green I |
| 08A00043 | W_InsectGlaive_067 | 08A00017 | I_Gla065 | 202 | Rielle Nulo Green II |
| 08A00044 | W_InsectGlaive_068 | 08A00017 | I_Gla065 | 203 | Rielle Unu Green |
| 08A00045 | W_InsectGlaive_069 | 08A0001A | I_Gla068 | 191 | Rielle Nulo Black I |
| 08A00046 | W_InsectGlaive_070 | 08A0001A | I_Gla068 | 192 | Rielle Nulo Black II |
| 08A00047 | W_InsectGlaive_071 | 08A0001A | I_Gla068 | 193 | Rielle Nerissimo |
| 08A00048 | W_InsectGlaive_072 | 08A0001B | I_Gla069 | 176 | Hortadent I |
| 08A00049 | W_InsectGlaive_073 | 08A0001B | I_Gla069 | 177 | Hortadent II |
| 08A0004A | W_InsectGlaive_074 | 08A0001B | I_Gla069 | 178 | Hortadent Brada |
| 08A0004B | W_InsectGlaive_075 | 08A0001C | I_Gla070 | 106 | Lagombaglaive I |
| 08A0004C | W_InsectGlaive_076 | 08A0001C | I_Gla070 | 107 | Lagombaglaive II |
| 08A0004D | W_InsectGlaive_077 | 08A0001C | I_Gla070 | 108 | Lagombavarice |
| 08A0004E | W_InsectGlaive_078 | 08A00006 | I_Gla027 | 95 | Kulu Glaive I |
| 08A0004F | W_InsectGlaive_079 | 08A00006 | I_Gla027 | 96 | Kulu Glaive II |
| 08A00050 | W_InsectGlaive_080 | 08A00006 | I_Gla027 | 97 | Kulu Pike |
| 08A00051 | W_InsectGlaive_081 | 08A0001D | I_Gla071 | 162 | Royal Bloom I |
| 08A00052 | W_InsectGlaive_082 | 08A0001D | I_Gla071 | 163 | Royal Bloom II |
| 08A00053 | W_InsectGlaive_083 | 08A0001D | I_Gla071 | 164 | Bloom Royale |
| 08A00054 | W_InsectGlaive_084 | 08A0001E | I_Gla072 | 73 | Bolt Chamber I |
| 08A00055 | W_InsectGlaive_085 | 08A0001E | I_Gla072 | 74 | Bolt Chamber II |
| 08A00056 | W_InsectGlaive_086 | 08A0001E | I_Gla072 | 75 | Full Bolt Chamber |
| 08A00057 | W_InsectGlaive_087 | 08A00007 | I_Gla028 | 150 | Pukei Rod I |
| 08A00058 | W_InsectGlaive_088 | 08A00007 | I_Gla028 | 151 | Pukei Rod II |
| 08A00059 | W_InsectGlaive_089 | 08A00007 | I_Gla028 | 152 | Datura Pike |
| 08A0005A | W_InsectGlaive_090 | 08A0001F | I_Gla073 | 79 | Princess Regalia I |
| 08A0005B | W_InsectGlaive_091 | 08A0001F | I_Gla073 | 80 | Princess Regalia II |
| 08A0005C | W_InsectGlaive_092 | 08A0001F | I_Gla073 | 81 | Queen Regalia |
| 08A0005D | W_InsectGlaive_093 | 08A00003 | I_Gla012 | 156 | Amber Piton I |
| 08A0005E | W_InsectGlaive_094 | 08A00003 | I_Gla012 | 157 | Amber Piton II |
| 08A0005F | W_InsectGlaive_095 | 08A00003 | I_Gla012 | 158 | Fenrir Storm |
| 08A00060 | W_InsectGlaive_096 | 08A00008 | I_Gla029 | 100 | Kadachi Glaive I |
| 08A00061 | W_InsectGlaive_097 | 08A00008 | I_Gla029 | 101 | Kadachi Glaive II |
| 08A00062 | W_InsectGlaive_098 | 08A00008 | I_Gla029 | 102 | Shocking Pike |
| 08A00063 | W_InsectGlaive_099 | 08A00002 | I_Gla005 | 138 | Flammenkaefer I |
| 08A00064 | W_InsectGlaive_100 | 08A00002 | I_Gla005 | 139 | Flammenkaefer II |
| 08A00065 | W_InsectGlaive_101 | 08A00002 | I_Gla005 | 140 | Gnashing Flammenkaefer |
| 08A00066 | W_InsectGlaive_102 | 08A00020 | I_Gla074 | 17 | Hidden Scythe I |
| 08A00067 | W_InsectGlaive_103 | 08A00020 | I_Gla074 | 18 | Hidden Scythe II |
| 08A00068 | W_InsectGlaive_104 | 08A00020 | I_Gla074 | 19 | Evening Calm |
| 08A00069 | W_InsectGlaive_105 | 08A00021 | I_Gla075 | 24 | Fox Halberd I |
| 08A0006A | W_InsectGlaive_106 | 08A00021 | I_Gla075 | 25 | Fox Halberd II |
| 08A0006B | W_InsectGlaive_107 | 08A00021 | I_Gla075 | 26 | Curved Naganagi |
| 08A0006C | W_InsectGlaive_108 | 08A00001 | I_Gla003 | 67 | Rathmaul I |
| 08A0006D | W_InsectGlaive_109 | 08A00001 | I_Gla003 | 68 | Rathmaul II |
| 08A0006E | W_InsectGlaive_110 | 08A00001 | I_Gla003 | 69 | Firedance Rathmaul |
| 08A0006F | W_InsectGlaive_111 | 08A00027 | I_Gla081 | 171 | Royal Bolt Scepter I |
| 08A00070 | W_InsectGlaive_112 | 08A00027 | I_Gla081 | 172 | Royal Bolt Scepter II |
| 08A00071 | W_InsectGlaive_113 | 08A00027 | I_Gla081 | 173 | Despot's Twinbolt |
| 08A00072 | W_InsectGlaive_114 | 08A00022 | I_Gla076 | 40 | Tigrex Kaina I |
| 08A00073 | W_InsectGlaive_115 | 08A00022 | I_Gla076 | 41 | Tigrex Kaina II |
| 08A00074 | W_InsectGlaive_116 | 08A00022 | I_Gla076 | 42 | Tigerclaw Glaive |
| 08A00075 | W_InsectGlaive_117 | 08A00023 | I_Gla077 | 132 | Diablos Rod I |
| 08A00076 | W_InsectGlaive_118 | 08A00023 | I_Gla077 | 133 | Diablos Rod II |
| 08A00077 | W_InsectGlaive_119 | 08A00023 | I_Gla077 | 134 | Tyrant Rod |
| 08A00078 | W_InsectGlaive_120 | 08A00000 | I_Gla002 | 230 | Daora's Entom I |
| 08A00079 | W_InsectGlaive_121 | 08A00000 | I_Gla002 | 231 | Daora's Tethidine |
| 08A0007A | W_InsectGlaive_122 | 08A00024 | I_Gla078 | 234 | Caster's Rod I |
| 08A0007B | W_InsectGlaive_123 | 08A00024 | I_Gla078 | 235 | Hazy Caster |
| 08A0007C | W_InsectGlaive_124 | 08A00025 | I_Gla079 | 217 | Metal Mauler I |
| 08A0007D | W_InsectGlaive_125 | 08A00025 | I_Gla079 | 218 | Metal Mauler II |
| 08A0007E | W_InsectGlaive_126 | 08A00025 | I_Gla079 | 219 | Metalmangler |
| 08A0007F | W_InsectGlaive_127 | 08A00029 | I_Gla083 | 264 | Rampage Glaive IV |
| 08A00080 | W_InsectGlaive_128 | 08A00029 | I_Gla083 | 265 | Rampage Glaive V |
| 08A00081 | W_InsectGlaive_129 | 08A0002A | I_Gla084 | 1 | Defender Glaive I |
| 08A00082 | W_InsectGlaive_130 | 08A0002A | I_Gla084 | 2 | Champion Glaive |
| 08A0012C | W_InsectGlaive_300 | 08A0002B | I_Gla100 | 12 | Kamura Warrior Glaive |
| 08A0012D | W_InsectGlaive_301 | 08A0002B | I_Gla100 | 13 | Kamura Warrior Glaive+ |
| 08A0012E | W_InsectGlaive_302 | 08A0002B | I_Gla100 | 14 | Fine Kamura Glaive |
| 08A0012F | W_InsectGlaive_303 | 08A00037 | I_Gla112 | 15 | Duke's Scepter |
| 08A00130 | W_InsectGlaive_304 | 08A00037 | I_Gla112 | 16 | Whiplash Stock |
| 08A00131 | W_InsectGlaive_305 | 08A00020 | I_Gla074 | 20 | Twilight Repose |
| 08A00132 | W_InsectGlaive_306 | 08A00020 | I_Gla074 | 21 | Twilight Repose+ |
| 08A00133 | W_InsectGlaive_307 | 08A00020 | I_Gla074 | 22 | Avidya Scythe |
| 08A00134 | W_InsectGlaive_308 | 08A00021 | I_Gla075 | 27 | Curved Naganagi+ |
| 08A00135 | W_InsectGlaive_309 | 08A00021 | I_Gla075 | 28 | Eventide Kazanagi |
| 08A00136 | W_InsectGlaive_310 | 08A00021 | I_Gla075 | 29 | Eventide Kazanagi+ |
| 08A00137 | W_InsectGlaive_311 | 08A00034 | I_Gla109 | 30 | Unknown |
| 08A00138 | W_InsectGlaive_312 | 08A0000C | I_Gla053 | 34 | Illusory Frilled Jab+ |
| 08A00139 | W_InsectGlaive_313 | 08A0000C | I_Gla053 | 35 | Nightmare Frilled Jab |
| 08A0013A | W_InsectGlaive_314 | 08A0000C | I_Gla053 | 36 | Nightmare Frilled Jab+ |
| 08A0013B | W_InsectGlaive_315 | 08A00036 | I_Gla111 | 37 | Bloom Snow Jab |
| 08A0013C | W_InsectGlaive_316 | 08A00036 | I_Gla111 | 38 | Bloom Snow Jab+ |
| 08A0013D | W_InsectGlaive_317 | 08A00036 | I_Gla111 | 39 | Flicker Blizzard Jab |
| 08A0013E | W_InsectGlaive_318 | 08A00022 | I_Gla076 | 43 | Tigerclaw Glaive+ |
| 08A0013F | W_InsectGlaive_319 | 08A00022 | I_Gla076 | 44 | Great Tigerclaw Glaive |
| 08A00140 | W_InsectGlaive_320 | 08A00022 | I_Gla076 | 45 | Great Tigerclaw Glaive+ |
| 08A00141 | W_InsectGlaive_321 | 08A0000B | I_Gla052 | 49 | Leapfrog+ |
| 08A00142 | W_InsectGlaive_322 | 08A0000B | I_Gla052 | 50 | True Leapfrog |
| 08A00143 | W_InsectGlaive_323 | 08A0000B | I_Gla052 | 51 | True Leapfrog+ |
| 08A00144 | W_InsectGlaive_324 | 08A00011 | I_Gla058 | 58 | Dauntless Bayonet |
| 08A00145 | W_InsectGlaive_325 | 08A00011 | I_Gla058 | 59 | Dauntless Bayonet+ |
| 08A00146 | W_InsectGlaive_326 | 08A00011 | I_Gla058 | 60 | Steel Dauntless Bayonet |
| 08A00147 | W_InsectGlaive_327 | 08A00038 | I_Gla113 | 61 | Frostmoon Razorglaive |
| 08A00148 | W_InsectGlaive_328 | 08A00038 | I_Gla113 | 62 | Frostmoon Razorglaive+ |
| 08A00149 | W_InsectGlaive_329 | 08A00038 | I_Gla113 | 63 | Iceberg Tunggul |
| 08A0014A | W_InsectGlaive_330 | 08A00033 | I_Gla108 | 64 | Thunder Tusk |
| 08A0014B | W_InsectGlaive_331 | 08A00033 | I_Gla108 | 65 | Thunder Tusk+ |
| 08A0014C | W_InsectGlaive_332 | 08A00033 | I_Gla108 | 66 | Thunder Dragon |
| 08A0014D | W_InsectGlaive_333 | 08A00001 | I_Gla003 | 70 | Firedance Rathmaul+ |
| 08A0014E | W_InsectGlaive_334 | 08A00001 | I_Gla003 | 71 | Fiery Rath |
| 08A0014F | W_InsectGlaive_335 | 08A0001E | I_Gla072 | 76 | Full Bolt Chamber+ |
| 08A00150 | W_InsectGlaive_336 | 08A0001E | I_Gla072 | 77 | Surge Chamber |
| 08A00151 | W_InsectGlaive_337 | 08A0001E | I_Gla072 | 78 | Surge Chamber+ |
| 08A00152 | W_InsectGlaive_338 | 08A0001F | I_Gla073 | 82 | Queen Regalia+ |
| 08A00153 | W_InsectGlaive_339 | 08A0001F | I_Gla073 | 83 | Empress Regalia |
| 08A00154 | W_InsectGlaive_340 | 08A0001F | I_Gla073 | 84 | Empress Regalia+ |
| 08A00155 | W_InsectGlaive_341 | 08A0003B | I_Gla116 | 85 | Rosenstange |
| 08A00156 | W_InsectGlaive_342 | 08A0003B | I_Gla116 | 86 | Rosenstange+ |
| 08A00157 | W_InsectGlaive_343 | 08A0003B | I_Gla116 | 87 | Rosenspringen |
| 08A00158 | W_InsectGlaive_344 | 08A0000A | I_Gla051 | 92 | Dawnmoon Glaive |
| 08A00159 | W_InsectGlaive_345 | 08A0000A | I_Gla051 | 94 | Dawnmoon Beambreak |
| 08A0015A | W_InsectGlaive_346 | 08A00006 | I_Gla027 | 98 | Kulu Pike+ |
| 08A0015B | W_InsectGlaive_347 | 08A00006 | I_Gla027 | 99 | Kulu Katolos Pike |
| 08A0015C | W_InsectGlaive_348 | 08A00008 | I_Gla029 | 103 | Shocking Pike+ |
| 08A0015D | W_InsectGlaive_349 | 08A00008 | I_Gla029 | 104 | Thundering Pike |
| 08A0015E | W_InsectGlaive_350 | 08A00008 | I_Gla029 | 105 | Thundering Pike+ |
| 08A0015F | W_InsectGlaive_351 | 08A0001C | I_Gla070 | 109 | Lagombavarice+ |
| 08A00160 | W_InsectGlaive_352 | 08A0001C | I_Gla070 | 110 | Sawtooth |
| 08A00161 | W_InsectGlaive_353 | 08A00012 | I_Gla059 | 117 | Sturdy Glaive Redux+ |
| 08A00162 | W_InsectGlaive_354 | 08A00012 | I_Gla059 | 118 | Stalwart Glaive |
| 08A00163 | W_InsectGlaive_355 | 08A00012 | I_Gla059 | 119 | Stalwart Glaive+ |
| 08A00164 | W_InsectGlaive_356 | 08A00032 | I_Gla107 | 120 | Altair |
| 08A00165 | W_InsectGlaive_357 | 08A00032 | I_Gla107 | 121 | Altair+ |
| 08A00166 | W_InsectGlaive_358 | 08A00032 | I_Gla107 | 122 | Alteal |
| 08A00167 | W_InsectGlaive_359 | 08A0002D | I_Gla102 | 123 | Shell Intoner |
| 08A00168 | W_InsectGlaive_360 | 08A0002D | I_Gla102 | 124 | Shell Intoner+ |
| 08A00169 | W_InsectGlaive_361 | 08A0002D | I_Gla102 | 125 | Crab Intoner |
| 08A0016A | W_InsectGlaive_362 | 08A00013 | I_Gla060 | 129 | Highest of Glaives+ |
| 08A0016B | W_InsectGlaive_363 | 08A00013 | I_Gla060 | 130 | Stratosphere Glaive |
| 08A0016C | W_InsectGlaive_364 | 08A00013 | I_Gla060 | 131 | Stratosphere Glaive+ |
| 08A0016D | W_InsectGlaive_365 | 08A00023 | I_Gla077 | 135 | Tyrant Rod+ |
| 08A0016E | W_InsectGlaive_366 | 08A00023 | I_Gla077 | 136 | Horned Tyrant |
| 08A0016F | W_InsectGlaive_367 | 08A00002 | I_Gla005 | 141 | Gnashing Flammenkaefer+ |
| 08A00170 | W_InsectGlaive_368 | 08A00002 | I_Gla005 | 142 | Lohenspire |
| 08A00171 | W_InsectGlaive_369 | 08A00002 | I_Gla005 | 143 | Lohenspire+ |
| 08A00172 | W_InsectGlaive_370 | 08A0000E | I_Gla055 | 147 | Abominable Snowpole |
| 08A00173 | W_InsectGlaive_371 | 08A0000E | I_Gla055 | 148 | Abominable Snowpole+ |
| 08A00174 | W_InsectGlaive_372 | 08A0000E | I_Gla055 | 149 | Far North Pole |
| 08A00175 | W_InsectGlaive_373 | 08A00007 | I_Gla028 | 153 | Datura Pike+ |
| 08A00176 | W_InsectGlaive_374 | 08A00007 | I_Gla028 | 154 | Datura Plume |
| 08A00177 | W_InsectGlaive_375 | 08A00007 | I_Gla028 | 155 | Datura Plume+ |
| 08A00178 | W_InsectGlaive_376 | 08A00003 | I_Gla012 | 159 | Midgard Storm |
| 08A00179 | W_InsectGlaive_377 | 08A00003 | I_Gla012 | 160 | Midgard Storm+ |
| 08A0017A | W_InsectGlaive_378 | 08A00003 | I_Gla012 | 161 | Pure Helltone |
| 08A0017B | W_InsectGlaive_379 | 08A0001D | I_Gla071 | 165 | Bloom Royale+ |
| 08A0017C | W_InsectGlaive_380 | 08A0001D | I_Gla071 | 166 | Waterspout Bloom |
| 08A0017D | W_InsectGlaive_381 | 08A0001D | I_Gla071 | 167 | Waterspout Bloom+ |
| 08A0017E | W_InsectGlaive_382 | 08A00039 | I_Gla114 | 168 | Golm Glaive |
| 08A0017F | W_InsectGlaive_383 | 08A00039 | I_Gla114 | 169 | Golm Glaive+ |
| 08A00180 | W_InsectGlaive_384 | 08A00039 | I_Gla114 | 170 | Maneater |
| 08A00181 | W_InsectGlaive_385 | 08A00027 | I_Gla081 | 174 | Despot's Twinbolt+ |
| 08A00182 | W_InsectGlaive_386 | 08A00027 | I_Gla081 | 175 | Despot's Twindart |
| 08A00183 | W_InsectGlaive_387 | 08A0001B | I_Gla069 | 179 | Hortadent Brada+ |
| 08A00184 | W_InsectGlaive_388 | 08A0001B | I_Gla069 | 180 | Altaroth Trident |
| 08A00185 | W_InsectGlaive_389 | 08A0001B | I_Gla069 | 181 | Altaroth Trident+ |
| 08A00186 | W_InsectGlaive_390 | 08A00019 | I_Gla067 | 188 | Rielle Du Red |
| 08A00187 | W_InsectGlaive_391 | 08A00019 | I_Gla067 | 189 | Rielle Tre Red |
| 08A00188 | W_InsectGlaive_392 | 08A00019 | I_Gla067 | 190 | Rielle Kvar Red |
| 08A00189 | W_InsectGlaive_393 | 08A0001A | I_Gla068 | 194 | Rielle Du Black |
| 08A0018A | W_InsectGlaive_394 | 08A0001A | I_Gla068 | 195 | Rielle Tre Black |
| 08A0018B | W_InsectGlaive_395 | 08A00018 | I_Gla066 | 199 | Rielle Du White |
| 08A0018C | W_InsectGlaive_396 | 08A00018 | I_Gla066 | 200 | Rielle Tre White |
| 08A0018D | W_InsectGlaive_397 | 08A00017 | I_Gla065 | 204 | Rielle Du Green |
| 08A0018E | W_InsectGlaive_398 | 08A00017 | I_Gla065 | 205 | Rielle Tre Green |
| 08A0018F | W_InsectGlaive_399 | 08A0000D | I_Gla054 | 209 | Sinister Shadowstaff+ |
| 08A00190 | W_InsectGlaive_400 | 08A0000D | I_Gla054 | 210 | Mighty Soulromancer |
| 08A00191 | W_InsectGlaive_401 | 08A00035 | I_Gla110 | 211 | Devil's Halberd |
| 08A00192 | W_InsectGlaive_402 | 08A00025 | I_Gla079 | 220 | Metalmangler+ |
| 08A00193 | W_InsectGlaive_403 | 08A00025 | I_Gla079 | 221 | Metal Mutilator |
| 08A00194 | W_InsectGlaive_404 | 08A0000F | I_Gla056 | 226 | Skysoar Hurricane |
| 08A00196 | W_InsectGlaive_406 | 08A00010 | I_Gla057 | 229 | Skysoar Flash |
| 08A00198 | W_InsectGlaive_408 | 08A00000 | I_Gla002 | 232 | Daora's Tethidine+ |
| 08A00199 | W_InsectGlaive_409 | 08A00000 | I_Gla002 | 233 | Daora's Samudra |
| 08A0019A | W_InsectGlaive_410 | 08A00024 | I_Gla078 | 236 | Hazy Caster+ |
| 08A0019B | W_InsectGlaive_411 | 08A00024 | I_Gla078 | 237 | Veil Caster |
| 08A0019C | W_InsectGlaive_412 | 08A00026 | I_Gla080 | 240 | Crimson Springwing |
| 08A0019D | W_InsectGlaive_413 | 08A00030 | I_Gla105 | 212 | Leumundslist |
| 08A0019E | W_InsectGlaive_414 | 08A00030 | I_Gla105 | 213 | Leumundslist+ |
| 08A0019F | W_InsectGlaive_415 | 08A00030 | I_Gla105 | 214 | Leumundsbruch |
| 08A001A0 | W_InsectGlaive_416 | 08A00031 | I_Gla106 | 215 | Le Traqueur |
| 08A001A1 | W_InsectGlaive_417 | 08A00031 | I_Gla106 | 216 | Le Miracle |
| 08A001A2 | W_InsectGlaive_418 | 08A0003A | I_Gla115 | 241 | Abyssal Insectoid |
| 08A001A3 | W_InsectGlaive_419 | 08A0002E | I_Gla103 | 222 | Demonlord Cudgel |
| 08A001A4 | W_InsectGlaive_420 | 08A00015 | I_Gla063 | 245 | Garamorse+ |
| 08A001A6 | W_InsectGlaive_422 | 08A00015 | I_Gla063 | 246 | Darkmorse |
| 08A001A7 | W_InsectGlaive_423 | 08A00014 | I_Gla061 | 251 | Magia Crescent+ |
| 08A001A9 | W_InsectGlaive_425 | 08A00014 | I_Gla061 | 252 | Staff of Laertes |
| 08A001AA | W_InsectGlaive_426 | 08A00028 | I_Gla082 | 256 | New World Brush Glaive |
| 08A001AC | W_InsectGlaive_428 | 08A00028 | I_Gla082 | 257 | Poet's Brush Glaive |
| 08A001AD | W_InsectGlaive_429 | 08A0003D | I_Gla118 | 258 | Royal Order's Glaive |
| 08A001AF | W_InsectGlaive_431 | 08A0003D | I_Gla118 | 259 | Royal Order's Glaive+ |
| 08A001B0 | W_InsectGlaive_432 | 08A0003E | I_Gla119 | 260 | Antique Machina IG |
| 08A001B1 | W_InsectGlaive_433 | 08A0003C | I_Gla117 | 88 | Unknown |
| 08A001B2 | W_InsectGlaive_434 | 08A0002C | I_Gla101 | 72 | Heaven's Rath Glaive |
| 08A001B4 | W_InsectGlaive_436 | 08A0002F | I_Gla104 | 23 | Aoul al Sadirah's Asterism |
| 08A001BD | W_InsectGlaive_445 | 08A0000A | I_Gla051 | 93 | Dawnmoon Glaive+ |
| 08A001BE | W_InsectGlaive_446 | 08A00023 | I_Gla077 | 137 | Horned Tyrant+ |
| 08A001BF | W_InsectGlaive_447 | 08A0002A | I_Gla084 | 3 | Champion Glaive II |
| 08A001C0 | W_InsectGlaive_448 | 08A0002A | I_Gla084 | 4 | Champion Glaive III |
| 08A001C1 | W_InsectGlaive_449 | 08A0002A | I_Gla084 | 5 | Guardian Glaive |
| 08A001C6 | W_InsectGlaive_454 | 08A0003F | I_Gla120 | 279 | Unknown |

# Charge Blade
| Weapon ID | Enum Name | Model ID | Model Name | Sort ID | Weapon Name |
| --- | --- | --- | --- | --- | --- |
| 08B00000 | W_ChargeAxe_000 | 08B00004 | C_Axe018 | 58 | Hyperguard I |
| 08B00001 | W_ChargeAxe_001 | 08B00004 | C_Axe018 | 59 | Hyperguard II |
| 08B00002 | W_ChargeAxe_002 | 08B00004 | C_Axe018 | 60 | Regas Hyper |
| 08B00003 | W_ChargeAxe_003 | 08B00012 | C_Axe059 | 61 | Elite Blade I |
| 08B00004 | W_ChargeAxe_004 | 08B00012 | C_Axe059 | 62 | Elite Blade II |
| 08B00005 | W_ChargeAxe_005 | 08B00012 | C_Axe059 | 63 | Kaiser Blade |
| 08B00006 | W_ChargeAxe_006 | 08B00013 | C_Axe060 | 70 | K. Captain's Blade I |
| 08B00007 | W_ChargeAxe_007 | 08B00013 | C_Axe060 | 71 | K. Captain's Blade II |
| 08B00008 | W_ChargeAxe_008 | 08B00013 | C_Axe060 | 72 | Die Walküre |
| 08B00009 | W_ChargeAxe_009 | 08B00006 | C_Axe021 | 122 | Bone Blade I |
| 08B0000A | W_ChargeAxe_010 | 08B00006 | C_Axe021 | 123 | Bone Blade II |
| 08B0000B | W_ChargeAxe_011 | 08B00006 | C_Axe021 | 124 | Bonesilt Veil |
| 08B0000C | W_ChargeAxe_012 | 08B00005 | C_Axe020 | 119 | Bone Strongarm I |
| 08B0000D | W_ChargeAxe_013 | 08B00005 | C_Axe020 | 120 | Bone Strongarm II |
| 08B0000E | W_ChargeAxe_014 | 08B00005 | C_Axe020 | 121 | Hard Bone Strongarm |
| 08B0000F | W_ChargeAxe_015 | 08B00014 | C_Axe061 | 155 | Poisonous Veil I |
| 08B00010 | W_ChargeAxe_016 | 08B00014 | C_Axe061 | 156 | Poisonous Veil II |
| 08B00011 | W_ChargeAxe_017 | 08B00014 | C_Axe061 | 157 | Infected Veil |
| 08B00012 | W_ChargeAxe_018 | 08B00015 | C_Axe062 | 161 | Dragon Veil I |
| 08B00013 | W_ChargeAxe_019 | 08B00015 | C_Axe062 | 162 | Dragon Veil II |
| 08B00014 | W_ChargeAxe_020 | 08B00015 | C_Axe062 | 163 | Dragonsong |
| 08B00015 | W_ChargeAxe_021 | 08B00009 | C_Axe050 | 6 | Kamura C. Blade I |
| 08B00016 | W_ChargeAxe_022 | 08B00009 | C_Axe050 | 7 | Kamura C. Blade II |
| 08B00017 | W_ChargeAxe_023 | 08B00009 | C_Axe050 | 8 | Kamura C. Blade III |
| 08B00018 | W_ChargeAxe_024 | 08B00009 | C_Axe050 | 9 | Kamura C. Blade IV |
| 08B00019 | W_ChargeAxe_025 | 08B00009 | C_Axe050 | 10 | Kamura C. Blade V |
| 08B0001A | W_ChargeAxe_026 | 08B00009 | C_Axe050 | 11 | Kamura Ninja C. Blade |
| 08B0001B | W_ChargeAxe_027 | 08B00026 | C_Axe081 | 251 | Rampage C. Blade I |
| 08B0001C | W_ChargeAxe_028 | 08B00026 | C_Axe081 | 252 | Rampage C. Blade II |
| 08B0001D | W_ChargeAxe_029 | 08B00026 | C_Axe081 | 253 | Rampage C. Blade III |
| 08B0001E | W_ChargeAxe_030 | 08B00026 | C_Axe081 | 256 | Rampage C. Blade S |
| 08B0001F | W_ChargeAxe_031 | 08B00025 | C_Axe080 | 228 | Ricebane I |
| 08B00020 | W_ChargeAxe_032 | 08B00025 | C_Axe080 | 229 | Ricebane II |
| 08B00021 | W_ChargeAxe_033 | 08B00025 | C_Axe080 | 230 | Pounder of Rice |
| 08B00022 | W_ChargeAxe_034 | 08B00018 | C_Axe065 | 233 | Cuddly Cat I |
| 08B00023 | W_ChargeAxe_035 | 08B00018 | C_Axe065 | 234 | Cuddly Cat II |
| 08B00024 | W_ChargeAxe_036 | 08B00018 | C_Axe065 | 235 | Felyne Fancy |
| 08B00025 | W_ChargeAxe_037 | 08B00017 | C_Axe064 | 238 | Mandible Blade I |
| 08B00026 | W_ChargeAxe_038 | 08B00017 | C_Axe064 | 239 | Mandible Blade II |
| 08B00027 | W_ChargeAxe_039 | 08B00017 | C_Axe064 | 240 | Maxilla Edge |
| 08B00028 | W_ChargeAxe_040 | 08B00016 | C_Axe063 | 243 | Vaik Veil I |
| 08B00029 | W_ChargeAxe_041 | 08B00016 | C_Axe063 | 244 | Vaik Veil II |
| 08B0002A | W_ChargeAxe_042 | 08B00016 | C_Axe063 | 245 | Shieldraad |
| 08B0002B | W_ChargeAxe_043 | 08B0000A | C_Axe051 | 107 | Wind Thief Sickle I |
| 08B0002C | W_ChargeAxe_044 | 08B0000A | C_Axe051 | 108 | Wind Thief Sickle II |
| 08B0002D | W_ChargeAxe_045 | 08B0000A | C_Axe051 | 109 | Gale Sickle |
| 08B0002E | W_ChargeAxe_046 | 08B0000B | C_Axe052 | 40 | Shovedown Blade I |
| 08B0002F | W_ChargeAxe_047 | 08B0000B | C_Axe052 | 41 | Shovedown Blade II |
| 08B00030 | W_ChargeAxe_048 | 08B0000B | C_Axe052 | 42 | Spinning Takedown |
| 08B00031 | W_ChargeAxe_049 | 08B0000C | C_Axe053 | 146 | Bellowing Blow I |
| 08B00032 | W_ChargeAxe_050 | 08B0000C | C_Axe053 | 147 | Bellowing Blow II |
| 08B00033 | W_ChargeAxe_051 | 08B0000C | C_Axe053 | 148 | Illusory Frilled Wail |
| 08B00034 | W_ChargeAxe_052 | 08B0000D | C_Axe054 | 188 | Sinister Slasher I |
| 08B00035 | W_ChargeAxe_053 | 08B0000D | C_Axe054 | 189 | Sinister Slasher II |
| 08B00036 | W_ChargeAxe_054 | 08B0000D | C_Axe054 | 190 | Sinister Shade Axe |
| 08B00037 | W_ChargeAxe_055 | 08B0000E | C_Axe055 | 52 | Surprise Axe I |
| 08B00038 | W_ChargeAxe_056 | 08B0000E | C_Axe055 | 53 | Surprise Axe II |
| 08B00039 | W_ChargeAxe_057 | 08B0000E | C_Axe055 | 54 | Stunning Axe |
| 08B0003A | W_ChargeAxe_058 | 08B0000F | C_Axe056 | 79 | Biting Edge I |
| 08B0003B | W_ChargeAxe_059 | 08B0000F | C_Axe056 | 80 | Biting Edge II |
| 08B0003C | W_ChargeAxe_060 | 08B0000F | C_Axe056 | 81 | Araknablade |
| 08B0003D | W_ChargeAxe_061 | 08B00010 | C_Axe057 | 205 | Azure Elder Blade I |
| 08B0003E | W_ChargeAxe_062 | 08B00010 | C_Axe057 | 206 | Azure Elder Blade II |
| 08B0003F | W_ChargeAxe_063 | 08B00010 | C_Axe057 | 207 | Abyssal Gale Ward |
| 08B00040 | W_ChargeAxe_064 | 08B00011 | C_Axe058 | 209 | Thunderbolt Sawtooth I |
| 08B00041 | W_ChargeAxe_065 | 08B00011 | C_Axe058 | 210 | Abyssal Storm Ward |
| 08B00042 | W_ChargeAxe_066 | 08B00023 | C_Axe077 | 224 | Redwing Edge I |
| 08B00043 | W_ChargeAxe_067 | 08B00023 | C_Axe077 | 225 | Skaltecore |
| 08B00044 | W_ChargeAxe_068 | 08B00019 | C_Axe066 | 167 | Barroth Anchor I |
| 08B00045 | W_ChargeAxe_069 | 08B00019 | C_Axe066 | 168 | Barroth Anchor II |
| 08B00046 | W_ChargeAxe_070 | 08B00019 | C_Axe066 | 169 | Rugged Anchor |
| 08B00047 | W_ChargeAxe_071 | 08B0001A | C_Axe067 | 182 | Rough Roller I |
| 08B00048 | W_ChargeAxe_072 | 08B0001A | C_Axe067 | 183 | Rough Roller II |
| 08B00049 | W_ChargeAxe_073 | 08B0001A | C_Axe067 | 184 | Rotaxion |
| 08B0004A | W_ChargeAxe_074 | 08B00007 | C_Axe028 | 134 | Jyura Silt I |
| 08B0004B | W_ChargeAxe_075 | 08B00007 | C_Axe028 | 135 | Jyura Silt II |
| 08B0004C | W_ChargeAxe_076 | 08B00007 | C_Axe028 | 136 | Clutch of the Deep |
| 08B0004D | W_ChargeAxe_077 | 08B0001B | C_Axe068 | 46 | Giga Grips I |
| 08B0004E | W_ChargeAxe_078 | 08B0001B | C_Axe068 | 47 | Giga Grips II |
| 08B0004F | W_ChargeAxe_079 | 08B0001B | C_Axe068 | 48 | Giga Grips III |
| 08B00050 | W_ChargeAxe_080 | 08B0001B | C_Axe068 | 49 | Titan's Vise |
| 08B00051 | W_ChargeAxe_081 | 08B00001 | C_Axe002 | 17 | Dear Lutemis I |
| 08B00052 | W_ChargeAxe_082 | 08B00001 | C_Axe002 | 18 | Dear Lutemis II |
| 08B00053 | W_ChargeAxe_083 | 08B00001 | C_Axe002 | 19 | Dear Lutemia |
| 08B00054 | W_ChargeAxe_084 | 08B00003 | C_Axe012 | 28 | Weissritter I |
| 08B00055 | W_ChargeAxe_085 | 08B00003 | C_Axe012 | 29 | Weissritter II |
| 08B00056 | W_ChargeAxe_086 | 08B00003 | C_Axe012 | 30 | Weissritter III |
| 08B00057 | W_ChargeAxe_087 | 08B00003 | C_Axe012 | 31 | Pavadira |
| 08B00058 | W_ChargeAxe_088 | 08B00008 | C_Axe029 | 101 | Kadachi Slasher I |
| 08B00059 | W_ChargeAxe_089 | 08B00008 | C_Axe029 | 102 | Kadachi Slasher II |
| 08B0005A | W_ChargeAxe_090 | 08B00008 | C_Axe029 | 103 | Kadachi Otenta |
| 08B0005B | W_ChargeAxe_091 | 08B0001C | C_Axe070 | 112 | Hidden Arsenal I |
| 08B0005C | W_ChargeAxe_092 | 08B0001C | C_Axe070 | 113 | Hidden Arsenal II |
| 08B0005D | W_ChargeAxe_093 | 08B0001C | C_Axe070 | 114 | Scream in the Night |
| 08B0005E | W_ChargeAxe_094 | 08B0001D | C_Axe071 | 94 | Mizuniya Drill I |
| 08B0005F | W_ChargeAxe_095 | 08B0001D | C_Axe071 | 95 | Mizuniya Drill II |
| 08B00060 | W_ChargeAxe_096 | 08B0001D | C_Axe071 | 96 | Final Fieldblade |
| 08B00061 | W_ChargeAxe_097 | 08B00002 | C_Axe003 | 140 | Axelion Blade I |
| 08B00062 | W_ChargeAxe_098 | 08B00002 | C_Axe003 | 141 | Axelion Blade II |
| 08B00063 | W_ChargeAxe_099 | 08B00002 | C_Axe003 | 142 | Bardichion Blade |
| 08B00064 | W_ChargeAxe_100 | 08B00024 | C_Axe079 | 35 | Usurper's Lightning I |
| 08B00065 | W_ChargeAxe_101 | 08B00024 | C_Axe079 | 36 | Usurper's Lightning II |
| 08B00066 | W_ChargeAxe_102 | 08B00024 | C_Axe079 | 37 | Despot's Thundergale |
| 08B00067 | W_ChargeAxe_103 | 08B0001E | C_Axe072 | 88 | Tigrex Divide I |
| 08B00068 | W_ChargeAxe_104 | 08B0001E | C_Axe072 | 89 | Tigrex Divide II |
| 08B00069 | W_ChargeAxe_105 | 08B0001E | C_Axe072 | 90 | Tigrex Blade |
| 08B0006A | W_ChargeAxe_106 | 08B0001F | C_Axe073 | 176 | Diablos Strongarm I |
| 08B0006B | W_ChargeAxe_107 | 08B0001F | C_Axe073 | 177 | Diablos Strongarm II |
| 08B0006C | W_ChargeAxe_108 | 08B0001F | C_Axe073 | 178 | Cera Strongarm |
| 08B0006D | W_ChargeAxe_109 | 08B00000 | C_Axe001 | 212 | Daora's Casca I |
| 08B0006E | W_ChargeAxe_110 | 08B00000 | C_Axe001 | 213 | Daora's Thwartoise |
| 08B0006F | W_ChargeAxe_111 | 08B00020 | C_Axe074 | 216 | Teostra's Striker I |
| 08B00070 | W_ChargeAxe_112 | 08B00020 | C_Axe074 | 217 | Teostra's Nova |
| 08B00071 | W_ChargeAxe_113 | 08B00021 | C_Axe075 | 220 | Arcane Draw I |
| 08B00072 | W_ChargeAxe_114 | 08B00021 | C_Axe075 | 221 | Etherward |
| 08B00073 | W_ChargeAxe_115 | 08B00022 | C_Axe076 | 199 | Undying Blade I |
| 08B00074 | W_ChargeAxe_116 | 08B00022 | C_Axe076 | 200 | Undying Blade II |
| 08B00075 | W_ChargeAxe_117 | 08B00022 | C_Axe076 | 201 | Ikaji Immortal |
| 08B00076 | W_ChargeAxe_118 | 08B00026 | C_Axe081 | 254 | Rampage C. Blade IV |
| 08B00077 | W_ChargeAxe_119 | 08B00026 | C_Axe081 | 255 | Rampage C. Blade V |
| 08B00078 | W_ChargeAxe_120 | 08B00027 | C_Axe082 | 1 | Defender Charge Blade I |
| 08B00079 | W_ChargeAxe_121 | 08B00027 | C_Axe082 | 2 | Champion Charge Blade |
| 08B0012C | W_ChargeAxe_300 | 08B00028 | C_Axe100 | 12 | Kamura Warrior C. Blade |
| 08B0012D | W_ChargeAxe_301 | 08B00028 | C_Axe100 | 13 | Kamura Warrior C. Blade+ |
| 08B0012E | W_ChargeAxe_302 | 08B00028 | C_Axe100 | 14 | Kamura Fine C. Blade |
| 08B0012F | W_ChargeAxe_303 | 08B00036 | C_Axe114 | 15 | Duke's Shield |
| 08B00130 | W_ChargeAxe_304 | 08B00036 | C_Axe114 | 16 | Bloodeagle Adler |
| 08B00131 | W_ChargeAxe_305 | 08B00001 | C_Axe002 | 20 | Dear Lutemia+ |
| 08B00132 | W_ChargeAxe_306 | 08B00001 | C_Axe002 | 21 | Dear Lutemineva |
| 08B00133 | W_ChargeAxe_307 | 08B00001 | C_Axe002 | 22 | Dear Lutemineva+ |
| 08B00134 | W_ChargeAxe_308 | 08B0003A | C_Axe118 | 24 | Rosenrupe |
| 08B00135 | W_ChargeAxe_309 | 08B0003A | C_Axe118 | 25 | Rosenrupe+ |
| 08B00136 | W_ChargeAxe_310 | 08B0003A | C_Axe118 | 26 | Rosenemolgia |
| 08B00137 | W_ChargeAxe_311 | 08B00003 | C_Axe012 | 32 | Frostrail |
| 08B00138 | W_ChargeAxe_312 | 08B00003 | C_Axe012 | 33 | Frostrail+ |
| 08B00139 | W_ChargeAxe_313 | 08B00003 | C_Axe012 | 34 | Dreadfeller |
| 08B0013A | W_ChargeAxe_314 | 08B00024 | C_Axe079 | 38 | Despot's Thundergale+ |
| 08B0013B | W_ChargeAxe_315 | 08B00024 | C_Axe079 | 39 | Oppressor's Thunderclap |
| 08B0013C | W_ChargeAxe_316 | 08B0000B | C_Axe052 | 43 | Spinning Takedown+ |
| 08B0013D | W_ChargeAxe_317 | 08B0000B | C_Axe052 | 44 | Whirling Takedown |
| 08B0013E | W_ChargeAxe_318 | 08B0000B | C_Axe052 | 45 | Whirling Takedown+ |
| 08B0013F | W_ChargeAxe_319 | 08B0001B | C_Axe068 | 50 | Titan's Vise+ |
| 08B00141 | W_ChargeAxe_321 | 08B0001B | C_Axe068 | 51 | Goliath Arms |
| 08B00142 | W_ChargeAxe_322 | 08B0000E | C_Axe055 | 55 | Striking Axe |
| 08B00143 | W_ChargeAxe_323 | 08B0000E | C_Axe055 | 56 | Striking Axe+ |
| 08B00144 | W_ChargeAxe_324 | 08B0000E | C_Axe055 | 57 | Shocking Axe |
| 08B00145 | W_ChargeAxe_325 | 08B00012 | C_Axe059 | 64 | Kaiser Blade+ |
| 08B00146 | W_ChargeAxe_326 | 08B00012 | C_Axe059 | 65 | Kaiser Kommandant |
| 08B00147 | W_ChargeAxe_327 | 08B00012 | C_Axe059 | 66 | Kaiser Kommandant+ |
| 08B00148 | W_ChargeAxe_328 | 08B00037 | C_Axe115 | 67 | Frostmoon Icecutioner |
| 08B00149 | W_ChargeAxe_329 | 08B00037 | C_Axe115 | 68 | Frostmoon Icecutioner+ |
| 08B0014A | W_ChargeAxe_330 | 08B00037 | C_Axe115 | 69 | Gluttonous Glacier |
| 08B0014B | W_ChargeAxe_331 | 08B00013 | C_Axe060 | 73 | Die Walküre+ |
| 08B0014C | W_ChargeAxe_332 | 08B00013 | C_Axe060 | 74 | Tristan and Isolde |
| 08B0014D | W_ChargeAxe_333 | 08B00013 | C_Axe060 | 75 | Tristan and Isolde+ |
| 08B0014E | W_ChargeAxe_334 | 08B00031 | C_Axe109 | 76 | Vajraklex Blade |
| 08B0014F | W_ChargeAxe_335 | 08B00031 | C_Axe109 | 77 | Amagarex Blade |
| 08B00150 | W_ChargeAxe_336 | 08B00031 | C_Axe109 | 78 | Amagarex Blade+ |
| 08B00151 | W_ChargeAxe_337 | 08B0000F | C_Axe056 | 82 | Araknasmasher |
| 08B00152 | W_ChargeAxe_338 | 08B0000F | C_Axe056 | 83 | Araknasmasher+ |
| 08B00153 | W_ChargeAxe_339 | 08B0000F | C_Axe056 | 84 | Crawling Crusher |
| 08B00154 | W_ChargeAxe_340 | 08B00035 | C_Axe113 | 85 | Roujatov Gate |
| 08B00155 | W_ChargeAxe_341 | 08B00035 | C_Axe113 | 86 | Roujatov Gate+ |
| 08B00156 | W_ChargeAxe_342 | 08B00035 | C_Axe113 | 87 | Ent Da Lavater |
| 08B00157 | W_ChargeAxe_343 | 08B0001E | C_Axe072 | 91 | Tigrex Blade+ |
| 08B00158 | W_ChargeAxe_344 | 08B0001E | C_Axe072 | 92 | Huge Tigrex Blade |
| 08B00159 | W_ChargeAxe_345 | 08B0001E | C_Axe072 | 93 | Huge Tigrex Blade+ |
| 08B0015A | W_ChargeAxe_346 | 08B0001D | C_Axe071 | 97 | Final Fieldblade+ |
| 08B0015B | W_ChargeAxe_347 | 08B0001D | C_Axe071 | 98 | Divine Fieldblade |
| 08B0015C | W_ChargeAxe_348 | 08B0001D | C_Axe071 | 99 | Divine Fieldblade+ |
| 08B0015D | W_ChargeAxe_349 | 08B00032 | C_Axe110 | 100 | Unknown |
| 08B0015E | W_ChargeAxe_350 | 08B00008 | C_Axe029 | 104 | Kadachi Otenta+ |
| 08B0015F | W_ChargeAxe_351 | 08B00008 | C_Axe029 | 105 | Thunderclap Otenta |
| 08B00160 | W_ChargeAxe_352 | 08B00008 | C_Axe029 | 106 | Thunderclap Otenta+ |
| 08B00161 | W_ChargeAxe_353 | 08B0000A | C_Axe051 | 110 | Gale Sickle+ |
| 08B00162 | W_ChargeAxe_354 | 08B0000A | C_Axe051 | 111 | Reaper Axe Helliot |
| 08B00163 | W_ChargeAxe_355 | 08B0001C | C_Axe070 | 115 | Howl in the Rain |
| 08B00164 | W_ChargeAxe_356 | 08B0001C | C_Axe070 | 116 | Howl in the Rain+ |
| 08B00165 | W_ChargeAxe_357 | 08B0001C | C_Axe070 | 117 | Avidya Charger |
| 08B00166 | W_ChargeAxe_358 | 08B00006 | C_Axe021 | 125 | Bonesilt Veil+ |
| 08B00167 | W_ChargeAxe_359 | 08B00006 | C_Axe021 | 126 | Bonebreaker Veil |
| 08B00168 | W_ChargeAxe_360 | 08B00006 | C_Axe021 | 127 | Bonebreaker Veil+ |
| 08B00169 | W_ChargeAxe_361 | 08B00030 | C_Axe108 | 128 | Aslat Charger |
| 08B0016A | W_ChargeAxe_362 | 08B00030 | C_Axe108 | 129 | Aslat Charger+ |
| 08B0016B | W_ChargeAxe_363 | 08B00030 | C_Axe108 | 130 | Rebellious Charger |
| 08B0016C | W_ChargeAxe_364 | 08B0002B | C_Axe103 | 131 | Guardian Blade |
| 08B0016D | W_ChargeAxe_365 | 08B0002B | C_Axe103 | 132 | Guardian Blade+ |
| 08B0016E | W_ChargeAxe_366 | 08B0002B | C_Axe103 | 133 | Nadegiri |
| 08B0016F | W_ChargeAxe_367 | 08B00007 | C_Axe028 | 137 | Clutch of the Deep+ |
| 08B00170 | W_ChargeAxe_368 | 08B00007 | C_Axe028 | 138 | Valtos Bow |
| 08B00171 | W_ChargeAxe_369 | 08B00007 | C_Axe028 | 139 | Valtos Bow+ |
| 08B00172 | W_ChargeAxe_370 | 08B00002 | C_Axe003 | 143 | Bardichion Blade+ |
| 08B00173 | W_ChargeAxe_371 | 08B00002 | C_Axe003 | 144 | Flamlion Blade |
| 08B00174 | W_ChargeAxe_372 | 08B0000C | C_Axe053 | 149 | Illusory Frilled Wail+ |
| 08B00175 | W_ChargeAxe_373 | 08B0000C | C_Axe053 | 150 | Nightmare Frilled Wail |
| 08B00176 | W_ChargeAxe_374 | 08B0000C | C_Axe053 | 151 | Nightmare Frilled Wail+ |
| 08B00177 | W_ChargeAxe_375 | 08B00034 | C_Axe112 | 152 | Bloom Snow Wail |
| 08B00178 | W_ChargeAxe_376 | 08B00034 | C_Axe112 | 153 | Bloom Snow Wail+ |
| 08B00179 | W_ChargeAxe_377 | 08B00034 | C_Axe112 | 154 | Flicker Blizzard Wail |
| 08B0017A | W_ChargeAxe_378 | 08B00014 | C_Axe061 | 158 | Infected Veil+ |
| 08B0017B | W_ChargeAxe_379 | 08B00014 | C_Axe061 | 159 | Malefico Veil |
| 08B0017C | W_ChargeAxe_380 | 08B00014 | C_Axe061 | 160 | Malefico Veil+ |
| 08B0017D | W_ChargeAxe_381 | 08B00015 | C_Axe062 | 164 | Dragonsong+ |
| 08B0017E | W_ChargeAxe_382 | 08B00015 | C_Axe062 | 165 | Draquila Reaver |
| 08B0017F | W_ChargeAxe_383 | 08B00015 | C_Axe062 | 166 | Draquila Reaver+ |
| 08B00180 | W_ChargeAxe_384 | 08B00019 | C_Axe066 | 170 | Barroth Guardian |
| 08B00181 | W_ChargeAxe_385 | 08B00019 | C_Axe066 | 172 | Barroth Reanchor |
| 08B00182 | W_ChargeAxe_386 | 08B00038 | C_Axe116 | 173 | Golm Heart |
| 08B00183 | W_ChargeAxe_387 | 08B00038 | C_Axe116 | 174 | Golm Heart+ |
| 08B00184 | W_ChargeAxe_388 | 08B00038 | C_Axe116 | 175 | Grand Gordlock |
| 08B00185 | W_ChargeAxe_389 | 08B0001F | C_Axe073 | 179 | Cera Strongarm+ |
| 08B00186 | W_ChargeAxe_390 | 08B0001F | C_Axe073 | 180 | Cera Cediment |
| 08B00187 | W_ChargeAxe_391 | 08B0001A | C_Axe067 | 185 | Rotaxion+ |
| 08B00188 | W_ChargeAxe_392 | 08B0001A | C_Axe067 | 186 | Vortax |
| 08B00189 | W_ChargeAxe_393 | 08B0001A | C_Axe067 | 187 | Vortax+ |
| 08B0018A | W_ChargeAxe_394 | 08B0000D | C_Axe054 | 191 | Sinister Shade Axe+ |
| 08B0018B | W_ChargeAxe_395 | 08B0000D | C_Axe054 | 192 | Mighty Soulcrusher |
| 08B0018C | W_ChargeAxe_396 | 08B00033 | C_Axe111 | 193 | Vengeful Broadfeller |
| 08B0018D | W_ChargeAxe_397 | 08B00022 | C_Axe076 | 202 | Ikaji Immortal+ |
| 08B0018E | W_ChargeAxe_398 | 08B00022 | C_Axe076 | 203 | Unyielding Honor |
| 08B0018F | W_ChargeAxe_399 | 08B00010 | C_Axe057 | 208 | Asylum Bellow |
| 08B00191 | W_ChargeAxe_401 | 08B00011 | C_Axe058 | 211 | Asylum Peal |
| 08B00193 | W_ChargeAxe_403 | 08B00000 | C_Axe001 | 214 | Daora's Thwartoise+ |
| 08B00194 | W_ChargeAxe_404 | 08B00000 | C_Axe001 | 215 | Daora's Worldbearer |
| 08B00195 | W_ChargeAxe_405 | 08B00020 | C_Axe074 | 218 | Teostra's Nova+ |
| 08B00196 | W_ChargeAxe_406 | 08B00020 | C_Axe074 | 219 | Teostra's Redeemer |
| 08B00197 | W_ChargeAxe_407 | 08B00021 | C_Axe075 | 222 | Etherward+ |
| 08B00198 | W_ChargeAxe_408 | 08B00021 | C_Axe075 | 223 | Phantom Providence |
| 08B00199 | W_ChargeAxe_409 | 08B00023 | C_Axe077 | 226 | Crimson Mechwing |
| 08B0019A | W_ChargeAxe_410 | 08B0002E | C_Axe106 | 194 | Elendskraft |
| 08B0019B | W_ChargeAxe_411 | 08B0002E | C_Axe106 | 195 | Elendskraft+ |
| 08B0019C | W_ChargeAxe_412 | 08B0002E | C_Axe106 | 196 | Unheilskraft |
| 08B0019D | W_ChargeAxe_413 | 08B0002F | C_Axe107 | 197 | L'Oppresseur |
| 08B0019E | W_ChargeAxe_414 | 08B0002F | C_Axe107 | 198 | Le Salut |
| 08B0019F | W_ChargeAxe_415 | 08B00039 | C_Axe117 | 227 | Abyssal Splitter |
| 08B001A0 | W_ChargeAxe_416 | 08B0002C | C_Axe104 | 204 | Demonlord Blade |
| 08B001A1 | W_ChargeAxe_417 | 08B00025 | C_Axe080 | 231 | Pounder of Rice+ |
| 08B001A2 | W_ChargeAxe_418 | 08B00025 | C_Axe080 | 232 | Ricebane Emperor |
| 08B001A3 | W_ChargeAxe_419 | 08B00018 | C_Axe065 | 236 | Felyne Fancy+ |
| 08B001A4 | W_ChargeAxe_420 | 08B00018 | C_Axe065 | 237 | Ominous Puss |
| 08B001A5 | W_ChargeAxe_421 | 08B00017 | C_Axe064 | 241 | Maxilla Edge+ |
| 08B001A6 | W_ChargeAxe_422 | 08B00017 | C_Axe064 | 242 | Skull Edge |
| 08B001A7 | W_ChargeAxe_423 | 08B00016 | C_Axe063 | 246 | Shieldraad+ |
| 08B001A8 | W_ChargeAxe_424 | 08B00016 | C_Axe063 | 247 | Armordraad |
| 08B001A9 | W_ChargeAxe_425 | 08B0003C | C_Axe120 | 248 | Royal Order's Battleaxe |
| 08B001AB | W_ChargeAxe_427 | 08B0003C | C_Axe120 | 249 | Royal Order's Battleaxe+ |
| 08B001AC | W_ChargeAxe_428 | 08B0003D | C_Axe121 | 250 | Antique Machina CB |
| 08B001AD | W_ChargeAxe_429 | 08B0003B | C_Axe119 | 27 | Unknown |
| 08B001AE | W_ChargeAxe_430 | 08B00029 | C_Axe101 | 23 | Luna Eostre |
| 08B001AF | W_ChargeAxe_431 | 08B0002A | C_Axe102 | 145 | Hellsire Blade |
| 08B001B1 | W_ChargeAxe_433 | 08B0002D | C_Axe105 | 118 | Nunki's Asterism |
| 08B001B8 | W_ChargeAxe_440 | 08B00019 | C_Axe066 | 171 | Barroth Guardian+ |
| 08B001B9 | W_ChargeAxe_441 | 08B0001F | C_Axe073 | 181 | Cera Cediment+ |
| 08B001BA | W_ChargeAxe_442 | 08B00027 | C_Axe082 | 3 | Champion Charge Blade II |
| 08B001BB | W_ChargeAxe_443 | 08B00027 | C_Axe082 | 4 | Champion Charge Blade III |
| 08B001BC | W_ChargeAxe_444 | 08B00027 | C_Axe082 | 5 | Guardian Charge Blade |
| 08B001C0 | W_ChargeAxe_448 | 08B0003E | C_Axe122 | 267 | Unknown |

# Light Bowgun
| Weapon ID | Enum Name | Model ID | Model Name | Sort ID | Weapon Name |
| --- | --- | --- | --- | --- | --- |
| 08C00000 | W_LightBowgun_000 | 08C0000F | L_Bg059 | 68 | Hunter's Rifle I |
| 08C00001 | W_LightBowgun_001 | 08C0000F | L_Bg059 | 69 | Hunter's Rifle II |
| 08C00002 | W_LightBowgun_002 | 08C0000F | L_Bg059 | 70 | Sniper Shot |
| 08C00003 | W_LightBowgun_003 | 08C00010 | L_Bg060 | 71 | Jaeger I |
| 08C00004 | W_LightBowgun_004 | 08C00010 | L_Bg060 | 72 | Jaeger II |
| 08C00005 | W_LightBowgun_005 | 08C00010 | L_Bg060 | 73 | Jaeger Prime |
| 08C00006 | W_LightBowgun_006 | 08C00001 | L_Bg007 | 132 | Cross Bowgun I |
| 08C00007 | W_LightBowgun_007 | 08C00001 | L_Bg007 | 133 | Cross Bowgun II |
| 08C00008 | W_LightBowgun_008 | 08C00001 | L_Bg007 | 134 | Cross Blitz |
| 08C00009 | W_LightBowgun_009 | 08C00011 | L_Bg061 | 135 | Yakt Shooter I |
| 08C0000A | W_LightBowgun_010 | 08C00011 | L_Bg061 | 136 | Yakt Shooter II |
| 08C0000B | W_LightBowgun_011 | 08C00011 | L_Bg061 | 137 | Wyvern Chaser |
| 08C0000C | W_LightBowgun_012 | 08C00006 | L_Bg050 | 6 | Kamura L. Bowgun I |
| 08C0000D | W_LightBowgun_013 | 08C00006 | L_Bg050 | 7 | Kamura L. Bowgun II |
| 08C0000E | W_LightBowgun_014 | 08C00006 | L_Bg050 | 8 | Kamura L. Bowgun III |
| 08C0000F | W_LightBowgun_015 | 08C00006 | L_Bg050 | 9 | Kamura L. Bowgun IV |
| 08C00010 | W_LightBowgun_016 | 08C00006 | L_Bg050 | 10 | Kamura L. Bowgun V |
| 08C00011 | W_LightBowgun_017 | 08C00006 | L_Bg050 | 11 | Kamura Ninja L. Bowgun |
| 08C00012 | W_LightBowgun_018 | 08C00024 | L_Bg084 | 247 | Rampage L. Bowgun I |
| 08C00013 | W_LightBowgun_019 | 08C00024 | L_Bg084 | 248 | Rampage L. Bowgun II |
| 08C00014 | W_LightBowgun_020 | 08C00024 | L_Bg084 | 249 | Rampage L. Bowgun III |
| 08C00015 | W_LightBowgun_021 | 08C00024 | L_Bg084 | 252 | Rampage L. Bowgun S |
| 08C00016 | W_LightBowgun_022 | 08C00023 | L_Bg083 | 234 | Wooden Dog Bowgun I |
| 08C00017 | W_LightBowgun_023 | 08C00023 | L_Bg083 | 235 | Wooden Dog Bowgun II |
| 08C00018 | W_LightBowgun_024 | 08C00023 | L_Bg083 | 236 | Watchdog's Howl |
| 08C00019 | W_LightBowgun_025 | 08C00012 | L_Bg062 | 239 | Springnight Shot I |
| 08C0001A | W_LightBowgun_026 | 08C00012 | L_Bg062 | 240 | Springnight Shot II |
| 08C0001B | W_LightBowgun_027 | 08C00012 | L_Bg062 | 241 | Springnight Spawn |
| 08C0001C | W_LightBowgun_028 | 08C00007 | L_Bg051 | 109 | Wind Thief L. Bowgun I |
| 08C0001D | W_LightBowgun_029 | 08C00007 | L_Bg051 | 110 | Wind Thief L. Bowgun II |
| 08C0001E | W_LightBowgun_030 | 08C00007 | L_Bg051 | 111 | Wind Thief L. Bowgun III |
| 08C0001F | W_LightBowgun_031 | 08C00007 | L_Bg051 | 112 | Gale Bowgun |
| 08C00020 | W_LightBowgun_032 | 08C00008 | L_Bg052 | 33 | Lotus Bowgun I |
| 08C00021 | W_LightBowgun_033 | 08C00008 | L_Bg052 | 34 | Lotus Bowgun II |
| 08C00022 | W_LightBowgun_034 | 08C00008 | L_Bg052 | 35 | Great Lotus Bowgun |
| 08C00023 | W_LightBowgun_035 | 08C00009 | L_Bg053 | 189 | Sinister Bowgun I |
| 08C00024 | W_LightBowgun_036 | 08C00009 | L_Bg053 | 190 | Sinister Bowgun II |
| 08C00025 | W_LightBowgun_037 | 08C00009 | L_Bg053 | 191 | Sinister Shadow Bolt |
| 08C00026 | W_LightBowgun_038 | 08C0000A | L_Bg054 | 61 | Gossgun I |
| 08C00027 | W_LightBowgun_039 | 08C0000A | L_Bg054 | 62 | Gossgun II |
| 08C00028 | W_LightBowgun_040 | 08C0000A | L_Bg054 | 63 | Gossgun III |
| 08C00029 | W_LightBowgun_041 | 08C0000A | L_Bg054 | 64 | Abominable Bowgun |
| 08C0002A | W_LightBowgun_042 | 08C0000B | L_Bg055 | 88 | Almudron Bowgun I |
| 08C0002B | W_LightBowgun_043 | 08C0000B | L_Bg055 | 89 | Almudron Bowgun II |
| 08C0002C | W_LightBowgun_044 | 08C0000B | L_Bg055 | 90 | Doom Bringer Bowgun |
| 08C0002D | W_LightBowgun_045 | 08C0000C | L_Bg056 | 24 | Lumier Bowgun I |
| 08C0002E | W_LightBowgun_046 | 08C0000C | L_Bg056 | 25 | Lumier Bowgun II |
| 08C0002F | W_LightBowgun_047 | 08C0000C | L_Bg056 | 26 | Araknabolt |
| 08C00030 | W_LightBowgun_048 | 08C0000D | L_Bg057 | 206 | Azure Elder Bowgun I |
| 08C00031 | W_LightBowgun_049 | 08C0000D | L_Bg057 | 207 | Azure Elder Bowgun II |
| 08C00032 | W_LightBowgun_050 | 08C0000D | L_Bg057 | 208 | Abyssal Gale Bolt |
| 08C00033 | W_LightBowgun_051 | 08C0000E | L_Bg058 | 215 | Thunderbolt Bowgun I |
| 08C00034 | W_LightBowgun_052 | 08C0000E | L_Bg058 | 216 | Abyssal Storm Bolt |
| 08C00035 | W_LightBowgun_053 | 08C00022 | L_Bg082 | 230 | Redwing Shooter I |
| 08C00036 | W_LightBowgun_054 | 08C00022 | L_Bg082 | 231 | Reddnaught Bowgun |
| 08C00037 | W_LightBowgun_055 | 08C00013 | L_Bg065 | 180 | Royal Launcher I |
| 08C00038 | W_LightBowgun_056 | 08C00013 | L_Bg065 | 181 | Royal Launcher II |
| 08C00039 | W_LightBowgun_057 | 08C00013 | L_Bg065 | 182 | Royal Torrent |
| 08C0003A | W_LightBowgun_058 | 08C00014 | L_Bg066 | 55 | Barro Barrel I |
| 08C0003B | W_LightBowgun_059 | 08C00014 | L_Bg066 | 56 | Barro Barrel II |
| 08C0003C | W_LightBowgun_060 | 08C00014 | L_Bg066 | 57 | Barro Blaster |
| 08C0003D | W_LightBowgun_061 | 08C00015 | L_Bg067 | 42 | Khezu Syringe I |
| 08C0003E | W_LightBowgun_062 | 08C00015 | L_Bg067 | 43 | Khezu Syringe II |
| 08C0003F | W_LightBowgun_063 | 08C00015 | L_Bg067 | 44 | Khezu Syringe III |
| 08C00040 | W_LightBowgun_064 | 08C00015 | L_Bg067 | 45 | Khezu Hypo |
| 08C00041 | W_LightBowgun_065 | 08C00016 | L_Bg068 | 49 | Shotgun (Viper) I |
| 08C00042 | W_LightBowgun_066 | 08C00016 | L_Bg068 | 50 | Shotgun (Viper) II |
| 08C00043 | W_LightBowgun_067 | 08C00016 | L_Bg068 | 51 | Shotgun (Viper) III |
| 08C00044 | W_LightBowgun_068 | 08C00016 | L_Bg068 | 52 | Bullet Rain (Viper) |
| 08C00045 | W_LightBowgun_069 | 08C00017 | L_Bg069 | 97 | Scale Tornado I |
| 08C00046 | W_LightBowgun_070 | 08C00017 | L_Bg069 | 98 | Scale Tornado II |
| 08C00047 | W_LightBowgun_071 | 08C00017 | L_Bg069 | 99 | Uroktor Vortex |
| 08C00048 | W_LightBowgun_072 | 08C00003 | L_Bg030 | 150 | Wishing Star I |
| 08C00049 | W_LightBowgun_073 | 08C00003 | L_Bg030 | 151 | Wishing Star II |
| 08C0004A | W_LightBowgun_074 | 08C00003 | L_Bg030 | 152 | Comet Bolt |
| 08C0004B | W_LightBowgun_075 | 08C00018 | L_Bg070 | 168 | Grenade Launcher I |
| 08C0004C | W_LightBowgun_076 | 08C00018 | L_Bg070 | 169 | Grenade Launcher II |
| 08C0004D | W_LightBowgun_077 | 08C00018 | L_Bg070 | 170 | Grenade Launcher III |
| 08C0004E | W_LightBowgun_078 | 08C00018 | L_Bg070 | 171 | Grenade Revolver |
| 08C0004F | W_LightBowgun_079 | 08C00019 | L_Bg071 | 121 | Valkyrie Fire I |
| 08C00050 | W_LightBowgun_080 | 08C00019 | L_Bg071 | 122 | Valkyrie Fire II |
| 08C00051 | W_LightBowgun_081 | 08C00019 | L_Bg071 | 123 | Valkyrie Blaze |
| 08C00052 | W_LightBowgun_082 | 08C00002 | L_Bg012 | 162 | Blizzard Cannon I |
| 08C00053 | W_LightBowgun_083 | 08C00002 | L_Bg012 | 163 | Blizzard Cannon II |
| 08C00054 | W_LightBowgun_084 | 08C00002 | L_Bg012 | 164 | Blizzard Volley |
| 08C00055 | W_LightBowgun_085 | 08C00004 | L_Bg033 | 115 | Flammengewehr I |
| 08C00056 | W_LightBowgun_086 | 08C00004 | L_Bg033 | 116 | Flammengewehr II |
| 08C00057 | W_LightBowgun_087 | 08C00004 | L_Bg033 | 117 | Furious Flammengewehr |
| 08C00058 | W_LightBowgun_088 | 08C0001A | L_Bg073 | 17 | Hidden Eye I |
| 08C00059 | W_LightBowgun_089 | 08C0001A | L_Bg073 | 18 | Hidden Eye II |
| 08C0005A | W_LightBowgun_090 | 08C0001A | L_Bg073 | 19 | Night Owl |
| 08C0005B | W_LightBowgun_091 | 08C0001B | L_Bg074 | 102 | Desolate Mist I |
| 08C0005C | W_LightBowgun_092 | 08C0001B | L_Bg074 | 103 | Desolate Mist II |
| 08C0005D | W_LightBowgun_093 | 08C0001B | L_Bg074 | 104 | Nifl Mist |
| 08C0005E | W_LightBowgun_094 | 08C0001C | L_Bg075 | 156 | Rathling Gun I |
| 08C0005F | W_LightBowgun_095 | 08C0001C | L_Bg075 | 157 | Rathling Gun II |
| 08C00060 | W_LightBowgun_096 | 08C0001C | L_Bg075 | 158 | Rathling Phoenix |
| 08C00061 | W_LightBowgun_097 | 08C0001D | L_Bg076 | 83 | Usurper's Crime I |
| 08C00062 | W_LightBowgun_098 | 08C0001D | L_Bg076 | 84 | Usurper's Crime II |
| 08C00063 | W_LightBowgun_099 | 08C0001D | L_Bg076 | 85 | Despot's Wildfire |
| 08C00064 | W_LightBowgun_100 | 08C0001E | L_Bg077 | 174 | Tigrex Tank I |
| 08C00065 | W_LightBowgun_101 | 08C0001E | L_Bg077 | 175 | Tigrex Tank II |
| 08C00066 | W_LightBowgun_102 | 08C0001E | L_Bg077 | 176 | Tigrex Wargun |
| 08C00067 | W_LightBowgun_103 | 08C00000 | L_Bg003 | 222 | Icesteel Wasp I |
| 08C00068 | W_LightBowgun_104 | 08C00000 | L_Bg003 | 223 | Daora's Hornet |
| 08C00069 | W_LightBowgun_105 | 08C0001F | L_Bg078 | 218 | Teostra's Dart I |
| 08C0006A | W_LightBowgun_106 | 08C0001F | L_Bg078 | 219 | Teostra's Flamebolt |
| 08C0006B | W_LightBowgun_107 | 08C00020 | L_Bg079 | 226 | Blessed Lamp I |
| 08C0006C | W_LightBowgun_108 | 08C00020 | L_Bg079 | 227 | Cursed Lamp |
| 08C0006D | W_LightBowgun_109 | 08C00021 | L_Bg080 | 200 | Rajang Barrage I |
| 08C0006E | W_LightBowgun_110 | 08C00021 | L_Bg080 | 201 | Rajang Barrage II |
| 08C0006F | W_LightBowgun_111 | 08C00021 | L_Bg080 | 202 | Ten Thousand Volts |
| 08C00070 | W_LightBowgun_112 | 08C00005 | L_Bg034 | 210 | Rookslayer Bowgun I |
| 08C00071 | W_LightBowgun_113 | 08C00005 | L_Bg034 | 211 | Rookslayer Bowgun II |
| 08C00072 | W_LightBowgun_114 | 08C00005 | L_Bg034 | 212 | Bazelfetter Rookslayer |
| 08C00073 | W_LightBowgun_115 | 08C00024 | L_Bg084 | 250 | Rampage L. Bowgun IV |
| 08C00074 | W_LightBowgun_116 | 08C00024 | L_Bg084 | 251 | Rampage L. Bowgun V |
| 08C00075 | W_LightBowgun_117 | 08C00025 | L_Bg085 | 1 | Defender Light Bowgun I |
| 08C00076 | W_LightBowgun_118 | 08C00025 | L_Bg085 | 2 | Champion Light Bowgun |
| 08C0012C | W_LightBowgun_300 | 08C00026 | L_Bg100 | 12 | Kamura Warrior Crossbow |
| 08C0012D | W_LightBowgun_301 | 08C00026 | L_Bg100 | 13 | Kamura Warrior Crossbow+ |
| 08C0012E | W_LightBowgun_302 | 08C00026 | L_Bg100 | 14 | Fine Kamura Crossbow |
| 08C0012F | W_LightBowgun_303 | 08C00036 | L_Bg116 | 15 | Duke's Arquebus |
| 08C00130 | W_LightBowgun_304 | 08C00036 | L_Bg116 | 16 | Vigil Kugel |
| 08C00131 | W_LightBowgun_305 | 08C0001A | L_Bg073 | 20 | Nightstrix |
| 08C00132 | W_LightBowgun_306 | 08C0001A | L_Bg073 | 21 | Nightstrix+ |
| 08C00133 | W_LightBowgun_307 | 08C0001A | L_Bg073 | 22 | Avidya Eye |
| 08C00134 | W_LightBowgun_308 | 08C0000C | L_Bg056 | 27 | Araknablaster |
| 08C00135 | W_LightBowgun_309 | 08C0000C | L_Bg056 | 28 | Araknablaster+ |
| 08C00136 | W_LightBowgun_310 | 08C0000C | L_Bg056 | 29 | Ceaseless Shadow |
| 08C00137 | W_LightBowgun_311 | 08C00033 | L_Bg113 | 30 | Carmin Lantern |
| 08C00138 | W_LightBowgun_312 | 08C00033 | L_Bg113 | 32 | Luci Da Lavater |
| 08C00139 | W_LightBowgun_313 | 08C00008 | L_Bg052 | 36 | Redeemer's Lotus |
| 08C0013A | W_LightBowgun_314 | 08C00008 | L_Bg052 | 37 | Redeemer's Lotus+ |
| 08C0013B | W_LightBowgun_315 | 08C00008 | L_Bg052 | 38 | Lord Redeemer's Iron |
| 08C0013C | W_LightBowgun_316 | 08C00032 | L_Bg112 | 39 | Glory Lotus Bowgun |
| 08C0013D | W_LightBowgun_317 | 08C00032 | L_Bg112 | 40 | Glory Lotus Bowgun+ |
| 08C0013E | W_LightBowgun_318 | 08C00032 | L_Bg112 | 41 | Savior's Lotus |
| 08C0013F | W_LightBowgun_319 | 08C00015 | L_Bg067 | 46 | Khezu Hypo+ |
| 08C00140 | W_LightBowgun_320 | 08C00015 | L_Bg067 | 47 | Hypodermic Miracle |
| 08C00141 | W_LightBowgun_321 | 08C00015 | L_Bg067 | 48 | Hypodermic Miracle+ |
| 08C00142 | W_LightBowgun_322 | 08C00016 | L_Bg068 | 53 | Bullet Rain (Viper)+ |
| 08C00143 | W_LightBowgun_323 | 08C00016 | L_Bg068 | 54 | Bullet Storm (Viper) |
| 08C00144 | W_LightBowgun_324 | 08C00014 | L_Bg066 | 58 | Barro Blaster+ |
| 08C00145 | W_LightBowgun_325 | 08C00014 | L_Bg066 | 60 | Barrozooka+ |
| 08C00146 | W_LightBowgun_326 | 08C0000A | L_Bg054 | 65 | Gross Gossgun |
| 08C00147 | W_LightBowgun_327 | 08C0000A | L_Bg054 | 66 | Gross Gossgun+ |
| 08C00148 | W_LightBowgun_328 | 08C0000A | L_Bg054 | 67 | Abominable Snowshot |
| 08C00149 | W_LightBowgun_329 | 08C00010 | L_Bg060 | 74 | Jaeger Prime II |
| 08C0014A | W_LightBowgun_330 | 08C00010 | L_Bg060 | 75 | Jaeger Prime III |
| 08C0014B | W_LightBowgun_331 | 08C00010 | L_Bg060 | 76 | Ironclad Jaeger |
| 08C0014C | W_LightBowgun_332 | 08C00037 | L_Bg117 | 77 | Frostbiter |
| 08C0014D | W_LightBowgun_333 | 08C00037 | L_Bg117 | 78 | Frostbiter+ |
| 08C0014E | W_LightBowgun_334 | 08C00037 | L_Bg117 | 79 | Icecloak Bowgun |
| 08C0014F | W_LightBowgun_335 | 08C0002F | L_Bg109 | 80 | Astalos Joltrender |
| 08C00150 | W_LightBowgun_336 | 08C0002F | L_Bg109 | 81 | Astalos Joltrender+ |
| 08C00151 | W_LightBowgun_337 | 08C0002F | L_Bg109 | 82 | Astalos Flashblaster |
| 08C00152 | W_LightBowgun_338 | 08C0001D | L_Bg076 | 86 | Despot's Wildfire+ |
| 08C00153 | W_LightBowgun_339 | 08C0001D | L_Bg076 | 87 | Oppressor's Rift |
| 08C00154 | W_LightBowgun_340 | 08C0000B | L_Bg055 | 91 | Fatal Bringer Bowgun |
| 08C00155 | W_LightBowgun_341 | 08C0000B | L_Bg055 | 92 | Fatal Bringer Bowgun+ |
| 08C00156 | W_LightBowgun_342 | 08C0000B | L_Bg055 | 93 | Peace Bringer |
| 08C00157 | W_LightBowgun_343 | 08C00034 | L_Bg114 | 94 | Magma Weaver |
| 08C00158 | W_LightBowgun_344 | 08C00034 | L_Bg114 | 96 | Magma Flare |
| 08C00159 | W_LightBowgun_345 | 08C00017 | L_Bg069 | 100 | Uroktor Vortex+ |
| 08C0015A | W_LightBowgun_346 | 08C00017 | L_Bg069 | 101 | Uroktor Tempest |
| 08C0015B | W_LightBowgun_347 | 08C0001B | L_Bg074 | 105 | Nifl Mist+ |
| 08C0015C | W_LightBowgun_348 | 08C0001B | L_Bg074 | 106 | Encroaching Mist |
| 08C0015D | W_LightBowgun_349 | 08C0001B | L_Bg074 | 107 | Encroaching Mist+ |
| 08C0015E | W_LightBowgun_350 | 08C00030 | L_Bg110 | 108 | Unknown |
| 08C0015F | W_LightBowgun_351 | 08C00007 | L_Bg051 | 113 | Gale Bowgun+ |
| 08C00160 | W_LightBowgun_352 | 08C00007 | L_Bg051 | 114 | Great Gale Bowgun |
| 08C00161 | W_LightBowgun_353 | 08C00004 | L_Bg033 | 118 | Furious Flammenkanone+ |
| 08C00162 | W_LightBowgun_354 | 08C00004 | L_Bg033 | 119 | Hellfire Harbinger |
| 08C00164 | W_LightBowgun_356 | 08C00004 | L_Bg033 | 120 | Hellfire Harbinger+ |
| 08C00165 | W_LightBowgun_357 | 08C00019 | L_Bg071 | 124 | Valkyrie Blaze+ |
| 08C00166 | W_LightBowgun_358 | 08C00019 | L_Bg071 | 125 | Fierce Moss Green |
| 08C00167 | W_LightBowgun_359 | 08C00019 | L_Bg071 | 126 | Fierce Moss Green+ |
| 08C00168 | W_LightBowgun_360 | 08C0003A | L_Bg120 | 128 | Rosengewehr |
| 08C00169 | W_LightBowgun_361 | 08C0003A | L_Bg120 | 129 | Rosengewehr+ |
| 08C0016A | W_LightBowgun_362 | 08C0003A | L_Bg120 | 130 | Rosensiegen |
| 08C0016B | W_LightBowgun_363 | 08C00011 | L_Bg061 | 138 | Wyvern Chaser+ |
| 08C0016C | W_LightBowgun_364 | 08C00011 | L_Bg061 | 139 | Dark Hunter |
| 08C0016D | W_LightBowgun_365 | 08C00011 | L_Bg061 | 140 | Dark Hunter+ |
| 08C0016E | W_LightBowgun_366 | 08C0002E | L_Bg108 | 141 | Rasasa Bowgun |
| 08C0016F | W_LightBowgun_367 | 08C0002E | L_Bg108 | 142 | Rasasa Bowgun+ |
| 08C00170 | W_LightBowgun_368 | 08C0002E | L_Bg108 | 143 | Rebel Stopper |
| 08C00171 | W_LightBowgun_369 | 08C00029 | L_Bg103 | 144 | Striped Shell |
| 08C00172 | W_LightBowgun_370 | 08C00029 | L_Bg103 | 145 | Striped Shell+ |
| 08C00173 | W_LightBowgun_371 | 08C00029 | L_Bg103 | 146 | Daimyo Pincer |
| 08C00174 | W_LightBowgun_372 | 08C00003 | L_Bg030 | 153 | Comet Bolt+ |
| 08C00175 | W_LightBowgun_373 | 08C00003 | L_Bg030 | 154 | Valtos Gill |
| 08C00176 | W_LightBowgun_374 | 08C00003 | L_Bg030 | 155 | Valtos Gill+ |
| 08C00177 | W_LightBowgun_375 | 08C0001C | L_Bg075 | 159 | Rathling Phoenix+ |
| 08C00178 | W_LightBowgun_376 | 08C0001C | L_Bg075 | 160 | Seering Rathling Phoenix |
| 08C00179 | W_LightBowgun_377 | 08C00002 | L_Bg012 | 165 | Blizzard Squall |
| 08C0017A | W_LightBowgun_378 | 08C00002 | L_Bg012 | 166 | Blizzard Squall+ |
| 08C0017B | W_LightBowgun_379 | 08C00002 | L_Bg012 | 167 | Tabula Blizzara |
| 08C0017C | W_LightBowgun_380 | 08C00018 | L_Bg070 | 172 | Grenade Revolver+ |
| 08C0017E | W_LightBowgun_382 | 08C00018 | L_Bg070 | 173 | Gaia Eater |
| 08C0017F | W_LightBowgun_383 | 08C0001E | L_Bg077 | 177 | Tigrex Wargun+ |
| 08C00180 | W_LightBowgun_384 | 08C0001E | L_Bg077 | 178 | Great Tigrex Wargun |
| 08C00181 | W_LightBowgun_385 | 08C0001E | L_Bg077 | 179 | Great Tigrex Wargun+ |
| 08C00182 | W_LightBowgun_386 | 08C00013 | L_Bg065 | 183 | Royal Torrent+ |
| 08C00183 | W_LightBowgun_387 | 08C00013 | L_Bg065 | 184 | Royal Tempest |
| 08C00184 | W_LightBowgun_388 | 08C00013 | L_Bg065 | 185 | Royal Tempest+ |
| 08C00185 | W_LightBowgun_389 | 08C00038 | L_Bg118 | 186 | Golm Assaulter |
| 08C00186 | W_LightBowgun_390 | 08C00038 | L_Bg118 | 187 | Golm Assaulter+ |
| 08C00187 | W_LightBowgun_391 | 08C00038 | L_Bg118 | 188 | Grand Cross |
| 08C00188 | W_LightBowgun_392 | 08C00009 | L_Bg053 | 192 | Sinister Shadow Bolt+ |
| 08C00189 | W_LightBowgun_393 | 08C00009 | L_Bg053 | 193 | Tormented Shadow Bolt |
| 08C0018A | W_LightBowgun_394 | 08C00031 | L_Bg111 | 194 | Blue Blaze Bolt |
| 08C0018B | W_LightBowgun_395 | 08C00021 | L_Bg080 | 203 | Ten Thousand Volts+ |
| 08C0018C | W_LightBowgun_396 | 08C00021 | L_Bg080 | 204 | Ten Million Volts |
| 08C0018D | W_LightBowgun_397 | 08C0000D | L_Bg057 | 209 | Shearing Wind |
| 08C0018F | W_LightBowgun_399 | 08C00005 | L_Bg034 | 213 | Bazelvalor Rookslayer |
| 08C00190 | W_LightBowgun_400 | 08C00035 | L_Bg115 | 214 | Bazelcore |
| 08C00191 | W_LightBowgun_401 | 08C0000E | L_Bg058 | 217 | Cascading Thunder |
| 08C00193 | W_LightBowgun_403 | 08C00000 | L_Bg003 | 224 | Daora's Hornet+ |
| 08C00194 | W_LightBowgun_404 | 08C00000 | L_Bg003 | 225 | Daora's Yellowjacket |
| 08C00195 | W_LightBowgun_405 | 08C0001F | L_Bg078 | 220 | Teostra's Flamebolt+ |
| 08C00196 | W_LightBowgun_406 | 08C0001F | L_Bg078 | 221 | Teostra's Flamepiercer |
| 08C00197 | W_LightBowgun_407 | 08C00020 | L_Bg079 | 228 | Cursed Lamp+ |
| 08C00198 | W_LightBowgun_408 | 08C00020 | L_Bg079 | 229 | Genie's Lamp |
| 08C00199 | W_LightBowgun_409 | 08C00022 | L_Bg082 | 232 | Elder's Grace |
| 08C0019A | W_LightBowgun_410 | 08C0002C | L_Bg106 | 195 | Fäulnisschleuder |
| 08C0019B | W_LightBowgun_411 | 08C0002C | L_Bg106 | 196 | Fäulnisschleuder+ |
| 08C0019C | W_LightBowgun_412 | 08C0002C | L_Bg106 | 197 | Teufelsschleuder |
| 08C0019D | W_LightBowgun_413 | 08C0002D | L_Bg107 | 198 | La Lumière |
| 08C0019E | W_LightBowgun_414 | 08C0002D | L_Bg107 | 199 | La Vertu |
| 08C0019F | W_LightBowgun_415 | 08C00039 | L_Bg119 | 233 | Abyssal Hailstorm |
| 08C001A0 | W_LightBowgun_416 | 08C0002A | L_Bg104 | 205 | Demonlord Cannon |
| 08C001A1 | W_LightBowgun_417 | 08C00023 | L_Bg083 | 237 | Watchdog's Howl+ |
| 08C001A3 | W_LightBowgun_419 | 08C00023 | L_Bg083 | 238 | Roaring Bowgun |
| 08C001A4 | W_LightBowgun_420 | 08C00012 | L_Bg062 | 242 | Springnight Spawn+ |
| 08C001A5 | W_LightBowgun_421 | 08C00012 | L_Bg062 | 243 | Springnight Finshot |
| 08C001A6 | W_LightBowgun_422 | 08C0003C | L_Bg122 | 244 | Royal Order's Crossbow |
| 08C001A8 | W_LightBowgun_424 | 08C0003C | L_Bg122 | 245 | Royal Order's Crossbow+ |
| 08C001A9 | W_LightBowgun_425 | 08C0003D | L_Bg123 | 246 | Antique Machina LB |
| 08C001AA | W_LightBowgun_426 | 08C0003E | L_Bg124 | 147 | Hornet Gun |
| 08C001AB | W_LightBowgun_427 | 08C0003E | L_Bg124 | 148 | Hornet Gun+ |
| 08C001AC | W_LightBowgun_428 | 08C0003E | L_Bg124 | 149 | Carapace Cannon |
| 08C001AD | W_LightBowgun_429 | 08C0003B | L_Bg121 | 131 | Unknown |
| 08C001AE | W_LightBowgun_430 | 08C00028 | L_Bg102 | 161 | Silver Spartacus |
| 08C001AF | W_LightBowgun_431 | 08C00027 | L_Bg101 | 127 | Gold Valkyrie |
| 08C001B1 | W_LightBowgun_433 | 08C0002B | L_Bg105 | 23 | Kaus Borealis's Asterism |
| 08C001BA | W_LightBowgun_442 | 08C00014 | L_Bg066 | 59 | Barrozooka |
| 08C001BB | W_LightBowgun_443 | 08C00025 | L_Bg085 | 3 | Champion Light Bowgun II |
| 08C001BC | W_LightBowgun_444 | 08C00025 | L_Bg085 | 4 | Champion Light Bowgun III |
| 08C001BD | W_LightBowgun_445 | 08C00025 | L_Bg085 | 5 | Guardian Light Bowgun |
| 08C001C4 | W_LightBowgun_452 | 08C00033 | L_Bg113 | 31 | Carmin Lantern+ |
| 08C001C5 | W_LightBowgun_453 | 08C00034 | L_Bg114 | 95 | Magma Weaver+ |
| 08C001CC | W_LightBowgun_460 | 08C0003F | L_Bg125 | 274 | Unknown |

# Heavy Bowgun
| Weapon ID | Enum Name | Model ID | Model Name | Sort ID | Weapon Name |
| --- | --- | --- | --- | --- | --- |
| 08D00000 | W_HeavyBowgun_000 | 08D00005 | H_Bg020 | 64 | Iron Assault I |
| 08D00001 | W_HeavyBowgun_001 | 08D00005 | H_Bg020 | 65 | Iron Assault II |
| 08D00002 | W_HeavyBowgun_002 | 08D00005 | H_Bg020 | 66 | Steel Assault |
| 08D00003 | W_HeavyBowgun_003 | 08D00011 | H_Bg058 | 82 | Meteor Bazooka I |
| 08D00004 | W_HeavyBowgun_004 | 08D00011 | H_Bg058 | 83 | Meteor Bazooka II |
| 08D00005 | W_HeavyBowgun_005 | 08D00011 | H_Bg058 | 84 | Meteor Cannon |
| 08D00006 | W_HeavyBowgun_006 | 08D00012 | H_Bg060 | 67 | Striker's Bowgun I |
| 08D00007 | W_HeavyBowgun_007 | 08D00012 | H_Bg060 | 68 | Striker's Bowgun II |
| 08D00008 | W_HeavyBowgun_008 | 08D00012 | H_Bg060 | 69 | Elite Bowgun |
| 08D00009 | W_HeavyBowgun_009 | 08D00006 | H_Bg021 | 126 | Bone Shooter I |
| 08D0000A | W_HeavyBowgun_010 | 08D00006 | H_Bg021 | 127 | Bone Shooter II |
| 08D0000B | W_HeavyBowgun_011 | 08D00006 | H_Bg021 | 128 | Bone Buster |
| 08D0000C | W_HeavyBowgun_012 | 08D00009 | H_Bg050 | 6 | Kamura H. Bowgun I |
| 08D0000D | W_HeavyBowgun_013 | 08D00009 | H_Bg050 | 7 | Kamura H. Bowgun II |
| 08D0000E | W_HeavyBowgun_014 | 08D00009 | H_Bg050 | 8 | Kamura H. Bowgun III |
| 08D0000F | W_HeavyBowgun_015 | 08D00009 | H_Bg050 | 9 | Kamura H. Bowgun IV |
| 08D00010 | W_HeavyBowgun_016 | 08D00009 | H_Bg050 | 10 | Kamura H. Bowgun V |
| 08D00011 | W_HeavyBowgun_017 | 08D00009 | H_Bg050 | 11 | Kamura Ninja H. Bowgun |
| 08D00012 | W_HeavyBowgun_018 | 08D00026 | H_Bg083 | 253 | Rampage H. Bowgun I |
| 08D00013 | W_HeavyBowgun_019 | 08D00026 | H_Bg083 | 254 | Rampage H. Bowgun II |
| 08D00014 | W_HeavyBowgun_020 | 08D00026 | H_Bg083 | 255 | Rampage H. Bowgun III |
| 08D00015 | W_HeavyBowgun_021 | 08D00026 | H_Bg083 | 258 | Rampage H. Bowgun S |
| 08D00016 | W_HeavyBowgun_022 | 08D00013 | H_Bg061 | 237 | Ladybug Cannon I |
| 08D00017 | W_HeavyBowgun_023 | 08D00013 | H_Bg061 | 238 | Ladybug Cannon II |
| 08D00018 | W_HeavyBowgun_024 | 08D00013 | H_Bg061 | 239 | Ladybug Mortar |
| 08D00019 | W_HeavyBowgun_025 | 08D00015 | H_Bg063 | 242 | Felyne Bowgun I |
| 08D0001A | W_HeavyBowgun_026 | 08D00015 | H_Bg063 | 243 | Felyne Bowgun II |
| 08D0001B | W_HeavyBowgun_027 | 08D00015 | H_Bg063 | 244 | Felyne Cannon |
| 08D0001C | W_HeavyBowgun_028 | 08D00024 | H_Bg081 | 232 | Journey Jelly I |
| 08D0001D | W_HeavyBowgun_029 | 08D00024 | H_Bg081 | 233 | Journey Jelly II |
| 08D0001E | W_HeavyBowgun_030 | 08D00024 | H_Bg081 | 234 | Guiding Light |
| 08D0001F | W_HeavyBowgun_031 | 08D00014 | H_Bg062 | 227 | Carrozza Bazooka I |
| 08D00020 | W_HeavyBowgun_032 | 08D00014 | H_Bg062 | 228 | Carrozza Bazooka II |
| 08D00021 | W_HeavyBowgun_033 | 08D00014 | H_Bg062 | 229 | Cendrillon |
| 08D00022 | W_HeavyBowgun_034 | 08D0000A | H_Bg051 | 111 | Wind Thief Crossbow I |
| 08D00023 | W_HeavyBowgun_035 | 08D0000A | H_Bg051 | 112 | Wind Thief Crossbow II |
| 08D00024 | W_HeavyBowgun_036 | 08D0000A | H_Bg051 | 113 | Wind Thief Crossbow III |
| 08D00025 | W_HeavyBowgun_037 | 08D0000A | H_Bg051 | 114 | Gale Crossbow |
| 08D00026 | W_HeavyBowgun_038 | 08D0000B | H_Bg052 | 30 | Reversal Shot I |
| 08D00027 | W_HeavyBowgun_039 | 08D0000B | H_Bg052 | 31 | Reversal Shot II |
| 08D00028 | W_HeavyBowgun_040 | 08D0000B | H_Bg052 | 32 | Reversal Shot III |
| 08D00029 | W_HeavyBowgun_041 | 08D0000B | H_Bg052 | 33 | Reversal Barrage |
| 08D0002A | W_HeavyBowgun_042 | 08D0000C | H_Bg053 | 173 | Highpriest Bowgun I |
| 08D0002B | W_HeavyBowgun_043 | 08D0000C | H_Bg053 | 174 | Highpriest Bowgun II |
| 08D0002C | W_HeavyBowgun_044 | 08D0000C | H_Bg053 | 175 | Bishaten's Grace |
| 08D0002D | W_HeavyBowgun_045 | 08D0000D | H_Bg054 | 187 | Sinister Volley I |
| 08D0002E | W_HeavyBowgun_046 | 08D0000D | H_Bg054 | 188 | Sinister Volley II |
| 08D0002F | W_HeavyBowgun_047 | 08D0000D | H_Bg054 | 189 | Sinister Dreadvolley |
| 08D00030 | W_HeavyBowgun_048 | 08D0000E | H_Bg055 | 117 | Fulgent Shot I |
| 08D00031 | W_HeavyBowgun_049 | 08D0000E | H_Bg055 | 118 | Fulgent Shot II |
| 08D00032 | W_HeavyBowgun_050 | 08D0000E | H_Bg055 | 119 | Araknamortar |
| 08D00033 | W_HeavyBowgun_051 | 08D0000F | H_Bg056 | 204 | Azure Elder Cannon I |
| 08D00034 | W_HeavyBowgun_052 | 08D0000F | H_Bg056 | 205 | Azure Elder Cannon II |
| 08D00035 | W_HeavyBowgun_053 | 08D0000F | H_Bg056 | 206 | Abyssal Gale Barrage |
| 08D00036 | W_HeavyBowgun_054 | 08D00010 | H_Bg057 | 208 | Thunderbolt Cannon I |
| 08D00037 | W_HeavyBowgun_055 | 08D00010 | H_Bg057 | 209 | Abyssal Storm Barrage |
| 08D00038 | W_HeavyBowgun_056 | 08D00023 | H_Bg080 | 223 | Redwing Cannon I |
| 08D00039 | W_HeavyBowgun_057 | 08D00023 | H_Bg080 | 224 | Diabolica |
| 08D0003A | W_HeavyBowgun_058 | 08D00016 | H_Bg064 | 155 | Rapidcaster I |
| 08D0003B | W_HeavyBowgun_059 | 08D00016 | H_Bg064 | 156 | Rapidcaster II |
| 08D0003C | W_HeavyBowgun_060 | 08D00016 | H_Bg064 | 157 | Cyclecaster |
| 08D0003D | W_HeavyBowgun_061 | 08D00017 | H_Bg065 | 138 | Anteka Burst I |
| 08D0003E | W_HeavyBowgun_062 | 08D00017 | H_Bg065 | 139 | Anteka Burst II |
| 08D0003F | W_HeavyBowgun_063 | 08D00017 | H_Bg065 | 140 | Anteka Blaster |
| 08D00040 | W_HeavyBowgun_064 | 08D00018 | H_Bg066 | 54 | Arzuros Gun I |
| 08D00041 | W_HeavyBowgun_065 | 08D00018 | H_Bg066 | 55 | Arzuros Gun II |
| 08D00042 | W_HeavyBowgun_066 | 08D00018 | H_Bg066 | 56 | Arzuros Fishergun |
| 08D00043 | W_HeavyBowgun_067 | 08D00019 | H_Bg067 | 182 | Spheniscine Slayer I |
| 08D00044 | W_HeavyBowgun_068 | 08D00019 | H_Bg067 | 183 | Spheniscine Slayer II |
| 08D00045 | W_HeavyBowgun_069 | 08D00019 | H_Bg067 | 184 | Spheniscine Ruler |
| 08D00046 | W_HeavyBowgun_070 | 08D0001A | H_Bg068 | 96 | Marino Burst I |
| 08D00047 | W_HeavyBowgun_071 | 08D0001A | H_Bg068 | 97 | Marino Burst II |
| 08D00048 | W_HeavyBowgun_072 | 08D0001A | H_Bg068 | 98 | Marino Cannon |
| 08D00049 | W_HeavyBowgun_073 | 08D0001B | H_Bg069 | 105 | Carom Shot I |
| 08D0004A | W_HeavyBowgun_074 | 08D0001B | H_Bg069 | 106 | Carom Shot II |
| 08D0004B | W_HeavyBowgun_075 | 08D0001B | H_Bg069 | 107 | Rebound Shot |
| 08D0004C | W_HeavyBowgun_076 | 08D00007 | H_Bg033 | 129 | Pukei Launcher I |
| 08D0004D | W_HeavyBowgun_077 | 08D00007 | H_Bg033 | 130 | Pukei Launcher II |
| 08D0004E | W_HeavyBowgun_078 | 08D00007 | H_Bg033 | 131 | Venomhail |
| 08D0004F | W_HeavyBowgun_079 | 08D0001C | H_Bg070 | 91 | Rock Eater I |
| 08D00050 | W_HeavyBowgun_080 | 08D0001C | H_Bg070 | 92 | Rock Eater II |
| 08D00051 | W_HeavyBowgun_081 | 08D0001C | H_Bg070 | 93 | Earth Eater |
| 08D00052 | W_HeavyBowgun_082 | 08D0001D | H_Bg071 | 37 | Queen's Longfire I |
| 08D00053 | W_HeavyBowgun_083 | 08D0001D | H_Bg071 | 38 | Queen's Longfire II |
| 08D00054 | W_HeavyBowgun_084 | 08D0001D | H_Bg071 | 39 | Queen's Farflier |
| 08D00055 | W_HeavyBowgun_085 | 08D0001E | H_Bg072 | 48 | Guerrera Cannon I |
| 08D00056 | W_HeavyBowgun_086 | 08D0001E | H_Bg072 | 49 | Guerrera Cannon II |
| 08D00057 | W_HeavyBowgun_087 | 08D0001E | H_Bg072 | 50 | Thorn Cannon |
| 08D00058 | W_HeavyBowgun_088 | 08D00008 | H_Bg035 | 149 | Kadachi Cannon I |
| 08D00059 | W_HeavyBowgun_089 | 08D00008 | H_Bg035 | 150 | Kadachi Cannon II |
| 08D0005A | W_HeavyBowgun_090 | 08D00008 | H_Bg035 | 151 | Kadachi Raijodo |
| 08D0005B | W_HeavyBowgun_091 | 08D00002 | H_Bg005 | 76 | Flammenkanone I |
| 08D0005C | W_HeavyBowgun_092 | 08D00002 | H_Bg005 | 77 | Flammenkanone II |
| 08D0005D | W_HeavyBowgun_093 | 08D00002 | H_Bg005 | 78 | Gnashing Flammenkanone |
| 08D0005E | W_HeavyBowgun_094 | 08D00004 | H_Bg014 | 166 | Hidden Gambit I |
| 08D0005F | W_HeavyBowgun_095 | 08D00004 | H_Bg014 | 167 | Hidden Gambit II |
| 08D00060 | W_HeavyBowgun_096 | 08D00004 | H_Bg014 | 168 | Baleful Night |
| 08D00061 | W_HeavyBowgun_097 | 08D0001F | H_Bg074 | 23 | Cirrus Blaster I |
| 08D00062 | W_HeavyBowgun_098 | 08D0001F | H_Bg074 | 24 | Cirrus Blaster II |
| 08D00063 | W_HeavyBowgun_099 | 08D0001F | H_Bg074 | 25 | Mountainous Roar |
| 08D00064 | W_HeavyBowgun_100 | 08D00020 | H_Bg075 | 59 | Usurper's Tremor I |
| 08D00065 | W_HeavyBowgun_101 | 08D00020 | H_Bg075 | 60 | Usurper's Tremor II |
| 08D00066 | W_HeavyBowgun_102 | 08D00020 | H_Bg075 | 61 | Despot's Paroxysm |
| 08D00067 | W_HeavyBowgun_103 | 08D00003 | H_Bg013 | 17 | Tigrex Howl I |
| 08D00068 | W_HeavyBowgun_104 | 08D00003 | H_Bg013 | 18 | Tigrex Howl II |
| 08D00069 | W_HeavyBowgun_105 | 08D00003 | H_Bg013 | 19 | Tigrex Skull |
| 08D0006A | W_HeavyBowgun_106 | 08D00001 | H_Bg002 | 143 | Dual Threat I |
| 08D0006B | W_HeavyBowgun_107 | 08D00001 | H_Bg002 | 144 | Dual Threat II |
| 08D0006C | W_HeavyBowgun_108 | 08D00001 | H_Bg002 | 145 | Diablazooka |
| 08D0006D | W_HeavyBowgun_109 | 08D00021 | H_Bg077 | 211 | Daora's Delphinidae I |
| 08D0006E | W_HeavyBowgun_110 | 08D00021 | H_Bg077 | 212 | Daora Grande |
| 08D0006F | W_HeavyBowgun_111 | 08D00000 | H_Bg001 | 215 | Teostra's Artillery I |
| 08D00070 | W_HeavyBowgun_112 | 08D00000 | H_Bg001 | 216 | Teostra's Flames |
| 08D00071 | W_HeavyBowgun_113 | 08D00022 | H_Bg078 | 219 | Kamaeleon I |
| 08D00072 | W_HeavyBowgun_114 | 08D00022 | H_Bg078 | 220 | Veiled Kamaeleon |
| 08D00073 | W_HeavyBowgun_115 | 08D00025 | H_Bg082 | 198 | Rajang Shooter I |
| 08D00074 | W_HeavyBowgun_116 | 08D00025 | H_Bg082 | 199 | Rajang Shooter II |
| 08D00075 | W_HeavyBowgun_117 | 08D00025 | H_Bg082 | 200 | Rajang's Rage |
| 08D00076 | W_HeavyBowgun_118 | 08D00026 | H_Bg083 | 256 | Rampage H. Bowgun IV |
| 08D00077 | W_HeavyBowgun_119 | 08D00026 | H_Bg083 | 257 | Rampage H. Bowgun V |
| 08D00078 | W_HeavyBowgun_120 | 08D00027 | H_Bg084 | 1 | Defender Heavy Bowgun I |
| 08D00079 | W_HeavyBowgun_121 | 08D00027 | H_Bg084 | 2 | Champion Heavy Bowgun |
| 08D0012C | W_HeavyBowgun_300 | 08D00028 | H_Bg100 | 12 | Kamura Warrior Ballista |
| 08D0012D | W_HeavyBowgun_301 | 08D00028 | H_Bg100 | 13 | Kamura Warrior Ballista+ |
| 08D0012E | W_HeavyBowgun_302 | 08D00028 | H_Bg100 | 14 | Fine Kamura Ballista |
| 08D0012F | W_HeavyBowgun_303 | 08D00036 | H_Bg114 | 15 | Duke's Cannon |
| 08D00130 | W_HeavyBowgun_304 | 08D00036 | H_Bg114 | 16 | Chalice of Desire |
| 08D00131 | W_HeavyBowgun_305 | 08D00003 | H_Bg013 | 20 | Tigrex Skull+ |
| 08D00132 | W_HeavyBowgun_306 | 08D00003 | H_Bg013 | 21 | Huge Tigrex Skull |
| 08D00133 | W_HeavyBowgun_307 | 08D00003 | H_Bg013 | 22 | Huge Tigrex Skull+ |
| 08D00134 | W_HeavyBowgun_308 | 08D0001F | H_Bg074 | 26 | Mountainous Roar+ |
| 08D00135 | W_HeavyBowgun_309 | 08D0001F | H_Bg074 | 27 | Mountainous Torrent |
| 08D00136 | W_HeavyBowgun_310 | 08D0001F | H_Bg074 | 28 | Mountainous Torrent+ |
| 08D00137 | W_HeavyBowgun_311 | 08D00032 | H_Bg110 | 29 | Unknown |
| 08D00138 | W_HeavyBowgun_312 | 08D0000B | H_Bg052 | 34 | Reversal Barrage+ |
| 08D00139 | W_HeavyBowgun_313 | 08D0000B | H_Bg052 | 35 | Grand Reversal Barrage |
| 08D0013A | W_HeavyBowgun_314 | 08D0000B | H_Bg052 | 36 | Grand Reversal Barrage+ |
| 08D0013B | W_HeavyBowgun_315 | 08D0001D | H_Bg071 | 40 | Queen's Farflier+ |
| 08D0013C | W_HeavyBowgun_316 | 08D0001D | H_Bg071 | 41 | Queen's Scionfire |
| 08D0013D | W_HeavyBowgun_317 | 08D0001D | H_Bg071 | 42 | Queen's Scionfire+ |
| 08D0013E | W_HeavyBowgun_318 | 08D0003A | H_Bg118 | 44 | Rosenkugel |
| 08D0013F | W_HeavyBowgun_319 | 08D0003A | H_Bg118 | 45 | Rosenkugel+ |
| 08D00140 | W_HeavyBowgun_320 | 08D0003A | H_Bg118 | 46 | Rosenprima |
| 08D00141 | W_HeavyBowgun_321 | 08D0001E | H_Bg072 | 51 | Guerrera Herald |
| 08D00142 | W_HeavyBowgun_322 | 08D0001E | H_Bg072 | 52 | Guerrera Herald+ |
| 08D00143 | W_HeavyBowgun_323 | 08D0001E | H_Bg072 | 53 | Valía Cannon |
| 08D00144 | W_HeavyBowgun_324 | 08D00018 | H_Bg066 | 57 | Arzuros Fishergun+ |
| 08D00145 | W_HeavyBowgun_325 | 08D00018 | H_Bg066 | 58 | Arbearalest |
| 08D00146 | W_HeavyBowgun_326 | 08D00020 | H_Bg075 | 62 | Despot's Paroxysm+ |
| 08D00147 | W_HeavyBowgun_327 | 08D00020 | H_Bg075 | 63 | Oppressor's Making |
| 08D00148 | W_HeavyBowgun_328 | 08D00012 | H_Bg060 | 70 | Elite Bowgun+ |
| 08D00149 | W_HeavyBowgun_329 | 08D00012 | H_Bg060 | 71 | Imperial Bowgun |
| 08D0014B | W_HeavyBowgun_331 | 08D00012 | H_Bg060 | 72 | Imperial Bowgun+ |
| 08D0014C | W_HeavyBowgun_332 | 08D00031 | H_Bg109 | 73 | Wyvern Assault |
| 08D0014D | W_HeavyBowgun_333 | 08D00031 | H_Bg109 | 74 | Wyvern Assault+ |
| 08D0014E | W_HeavyBowgun_334 | 08D00031 | H_Bg109 | 75 | Wyvern Crasher |
| 08D0014F | W_HeavyBowgun_335 | 08D00002 | H_Bg005 | 79 | Gnashing Flammenkanone+ |
| 08D00150 | W_HeavyBowgun_336 | 08D00002 | H_Bg005 | 80 | Thermablaster |
| 08D00152 | W_HeavyBowgun_338 | 08D00002 | H_Bg005 | 81 | Thermablaster+ |
| 08D00153 | W_HeavyBowgun_339 | 08D00011 | H_Bg058 | 85 | Meteor Cannon II |
| 08D00154 | W_HeavyBowgun_340 | 08D00011 | H_Bg058 | 86 | Meteor Cannon III |
| 08D00155 | W_HeavyBowgun_341 | 08D00011 | H_Bg058 | 87 | Galaxy Cannon |
| 08D00156 | W_HeavyBowgun_342 | 08D00037 | H_Bg115 | 88 | Frostmoon Howlitzer |
| 08D00157 | W_HeavyBowgun_343 | 08D00037 | H_Bg115 | 89 | Frostmoon Howlitzer+ |
| 08D00158 | W_HeavyBowgun_344 | 08D00037 | H_Bg115 | 90 | Egil |
| 08D00159 | W_HeavyBowgun_345 | 08D0001C | H_Bg070 | 94 | Earth Eater+ |
| 08D0015B | W_HeavyBowgun_347 | 08D0001C | H_Bg070 | 95 | Volarevolver |
| 08D0015C | W_HeavyBowgun_348 | 08D0001A | H_Bg068 | 99 | Marino Cannon+ |
| 08D0015D | W_HeavyBowgun_349 | 08D0001A | H_Bg068 | 100 | Purple October |
| 08D0015E | W_HeavyBowgun_350 | 08D0001A | H_Bg068 | 101 | Purple October+ |
| 08D0015F | W_HeavyBowgun_351 | 08D00038 | H_Bg116 | 102 | Golm Cannon |
| 08D00160 | W_HeavyBowgun_352 | 08D00038 | H_Bg116 | 103 | Golm Cannon+ |
| 08D00161 | W_HeavyBowgun_353 | 08D00038 | H_Bg116 | 104 | Golclops |
| 08D00162 | W_HeavyBowgun_354 | 08D0001B | H_Bg069 | 108 | Rebound Shot+ |
| 08D00163 | W_HeavyBowgun_355 | 08D0001B | H_Bg069 | 109 | Red-Hot Rebound Shot |
| 08D00164 | W_HeavyBowgun_356 | 08D0001B | H_Bg069 | 110 | Red-Hot Rebound Shot+ |
| 08D00165 | W_HeavyBowgun_357 | 08D0000A | H_Bg051 | 115 | Gale Crossbow+ |
| 08D00166 | W_HeavyBowgun_358 | 08D0000A | H_Bg051 | 116 | Reaper Ballista Notus |
| 08D00167 | W_HeavyBowgun_359 | 08D0000E | H_Bg055 | 120 | Araknaboom |
| 08D00168 | W_HeavyBowgun_360 | 08D0000E | H_Bg055 | 121 | Araknaboom+ |
| 08D00169 | W_HeavyBowgun_361 | 08D0000E | H_Bg055 | 122 | Forlorn Firestorm |
| 08D0016A | W_HeavyBowgun_362 | 08D00035 | H_Bg113 | 123 | Bordeaux Candlestick |
| 08D0016B | W_HeavyBowgun_363 | 08D00035 | H_Bg113 | 125 | Lampa Da Lavater |
| 08D0016C | W_HeavyBowgun_364 | 08D00007 | H_Bg033 | 132 | Venomhail+ |
| 08D0016D | W_HeavyBowgun_365 | 08D00007 | H_Bg033 | 133 | Venomsurge |
| 08D0016E | W_HeavyBowgun_366 | 08D00007 | H_Bg033 | 134 | Venomsurge+ |
| 08D0016F | W_HeavyBowgun_367 | 08D00030 | H_Bg108 | 135 | Sayyad Cannon |
| 08D00170 | W_HeavyBowgun_368 | 08D00030 | H_Bg108 | 136 | Sayyad Cannon+ |
| 08D00171 | W_HeavyBowgun_369 | 08D00030 | H_Bg108 | 137 | Insurrection Cannon |
| 08D00172 | W_HeavyBowgun_370 | 08D00017 | H_Bg065 | 141 | Anteka Blaster+ |
| 08D00173 | W_HeavyBowgun_371 | 08D00017 | H_Bg065 | 142 | Flidaismaker |
| 08D00174 | W_HeavyBowgun_372 | 08D00001 | H_Bg002 | 146 | Diablazooka+ |
| 08D00175 | W_HeavyBowgun_373 | 08D00001 | H_Bg002 | 147 | Horned Demonica |
| 08D00176 | W_HeavyBowgun_374 | 08D00008 | H_Bg035 | 152 | Kadachi Raijodo+ |
| 08D00177 | W_HeavyBowgun_375 | 08D00008 | H_Bg035 | 153 | Thunderballista |
| 08D00178 | W_HeavyBowgun_376 | 08D00008 | H_Bg035 | 154 | Thunderballista+ |
| 08D00179 | W_HeavyBowgun_377 | 08D00016 | H_Bg064 | 158 | Hypercaster |
| 08D0017B | W_HeavyBowgun_379 | 08D00016 | H_Bg064 | 159 | Torrentcaster |
| 08D0017C | W_HeavyBowgun_380 | 08D0002A | H_Bg102 | 160 | Crab Buster |
| 08D0017D | W_HeavyBowgun_381 | 08D0002A | H_Bg102 | 161 | Crab Buster+ |
| 08D0017E | W_HeavyBowgun_382 | 08D0002A | H_Bg102 | 162 | Heavy Crab Buster |
| 08D0017F | W_HeavyBowgun_383 | 08D0002B | H_Bg103 | 163 | Piercing Crab |
| 08D00180 | W_HeavyBowgun_384 | 08D0002B | H_Bg103 | 164 | Piercing Crab+ |
| 08D00181 | W_HeavyBowgun_385 | 08D0002B | H_Bg103 | 165 | Ceanataur Blaster |
| 08D00182 | W_HeavyBowgun_386 | 08D00004 | H_Bg014 | 169 | Nirvana Ascension |
| 08D00183 | W_HeavyBowgun_387 | 08D00004 | H_Bg014 | 170 | Nirvana Ascension+ |
| 08D00184 | W_HeavyBowgun_388 | 08D00004 | H_Bg014 | 171 | Avidya Gambit |
| 08D00185 | W_HeavyBowgun_389 | 08D0000C | H_Bg053 | 176 | Six Paths Blessing |
| 08D00186 | W_HeavyBowgun_390 | 08D0000C | H_Bg053 | 177 | Six Paths Blessing+ |
| 08D00187 | W_HeavyBowgun_391 | 08D0000C | H_Bg053 | 178 | Six Paths Arblast |
| 08D00188 | W_HeavyBowgun_392 | 08D00034 | H_Bg112 | 179 | Bishaten's Glory |
| 08D00189 | W_HeavyBowgun_393 | 08D00034 | H_Bg112 | 180 | Bishaten's Glory+ |
| 08D0018A | W_HeavyBowgun_394 | 08D00034 | H_Bg112 | 181 | Six Paths Crossing |
| 08D0018B | W_HeavyBowgun_395 | 08D00019 | H_Bg067 | 185 | Spheniscine Ruler+ |
| 08D0018C | W_HeavyBowgun_396 | 08D00019 | H_Bg067 | 186 | Spheniscine God |
| 08D0018D | W_HeavyBowgun_397 | 08D0000D | H_Bg054 | 190 | Sinister Dreadvolley+ |
| 08D0018E | W_HeavyBowgun_398 | 08D0000D | H_Bg054 | 191 | Mighty Soulstriker |
| 08D0018F | W_HeavyBowgun_399 | 08D00033 | H_Bg111 | 192 | Devil's Conduit |
| 08D00190 | W_HeavyBowgun_400 | 08D00025 | H_Bg082 | 201 | Rajang's Rage+ |
| 08D00191 | W_HeavyBowgun_401 | 08D00025 | H_Bg082 | 202 | Rajang Cyclone |
| 08D00192 | W_HeavyBowgun_402 | 08D0000F | H_Bg056 | 207 | Skyshot Windstorm |
| 08D00194 | W_HeavyBowgun_404 | 08D00010 | H_Bg057 | 210 | Skyshot Thunderstorm |
| 08D00196 | W_HeavyBowgun_406 | 08D00021 | H_Bg077 | 213 | Daora Grande+ |
| 08D00197 | W_HeavyBowgun_407 | 08D00021 | H_Bg077 | 214 | Daora's Ceti |
| 08D00198 | W_HeavyBowgun_408 | 08D00000 | H_Bg001 | 217 | Teostra's Flames+ |
| 08D00199 | W_HeavyBowgun_409 | 08D00000 | H_Bg001 | 218 | Teostra's Firestorm |
| 08D0019A | W_HeavyBowgun_410 | 08D00022 | H_Bg078 | 221 | Veiled Kamaeleon+ |
| 08D0019B | W_HeavyBowgun_411 | 08D00022 | H_Bg078 | 222 | Invisible Kamaeleon |
| 08D0019C | W_HeavyBowgun_412 | 08D00023 | H_Bg080 | 225 | Crimson Geyserwing |
| 08D0019D | W_HeavyBowgun_413 | 08D0002E | H_Bg106 | 193 | Tödlicher Abzug |
| 08D0019E | W_HeavyBowgun_414 | 08D0002E | H_Bg106 | 194 | Tödlicher Abzug+ |
| 08D0019F | W_HeavyBowgun_415 | 08D0002E | H_Bg106 | 195 | Gemetzel Abzug |
| 08D001A0 | W_HeavyBowgun_416 | 08D0002F | H_Bg107 | 196 | Le Désastre |
| 08D001A1 | W_HeavyBowgun_417 | 08D0002F | H_Bg107 | 197 | Le Déluge |
| 08D001A2 | W_HeavyBowgun_418 | 08D00039 | H_Bg117 | 226 | Abyssal Nova |
| 08D001A3 | W_HeavyBowgun_419 | 08D0002C | H_Bg104 | 203 | Demonlord Thunder |
| 08D001A4 | W_HeavyBowgun_420 | 08D00014 | H_Bg062 | 230 | Cendrillon+ |
| 08D001A5 | W_HeavyBowgun_421 | 08D00014 | H_Bg062 | 231 | Bibidi Babidi Boom |
| 08D001A6 | W_HeavyBowgun_422 | 08D00024 | H_Bg081 | 235 | Sacred Radiance |
| 08D001A7 | W_HeavyBowgun_423 | 08D00024 | H_Bg081 | 236 | Death Penalty |
| 08D001A9 | W_HeavyBowgun_425 | 08D00013 | H_Bg061 | 240 | Ladybug Launcher |
| 08D001AA | W_HeavyBowgun_426 | 08D00013 | H_Bg061 | 241 | Great Ladybug Launcher |
| 08D001AC | W_HeavyBowgun_428 | 08D00015 | H_Bg063 | 245 | Felyne Cannon+ |
| 08D001AD | W_HeavyBowgun_429 | 08D00015 | H_Bg063 | 246 | Felyne Artillery |
| 08D001AE | W_HeavyBowgun_430 | 08D0003C | H_Bg120 | 250 | Royal Order's Bowgun |
| 08D001B0 | W_HeavyBowgun_432 | 08D0003C | H_Bg120 | 251 | Royal Order's Bowgun+ |
| 08D001B1 | W_HeavyBowgun_433 | 08D0003D | H_Bg121 | 252 | Antique Machina HB |
| 08D001B2 | W_HeavyBowgun_434 | 08D0003E | H_Bg122 | 247 | Injector Cannon |
| 08D001B3 | W_HeavyBowgun_435 | 08D0003E | H_Bg122 | 248 | Injector Cannon+ |
| 08D001B4 | W_HeavyBowgun_436 | 08D0003E | H_Bg122 | 249 | Zect Injector |
| 08D001B5 | W_HeavyBowgun_437 | 08D0003B | H_Bg119 | 47 | Unknown |
| 08D001B7 | W_HeavyBowgun_439 | 08D0002D | H_Bg105 | 172 | Polis's Asterism |
| 08D001C0 | W_HeavyBowgun_448 | 08D00001 | H_Bg002 | 148 | Horned Demonica+ |
| 08D001C1 | W_HeavyBowgun_449 | 08D00027 | H_Bg084 | 3 | Champion Heavy Bowgun II |
| 08D001C2 | W_HeavyBowgun_450 | 08D00027 | H_Bg084 | 4 | Champion Heavy Bowgun III |
| 08D001C3 | W_HeavyBowgun_451 | 08D00027 | H_Bg084 | 5 | Guardian Heavy Bowgun |
| 08D001C4 | W_HeavyBowgun_452 | 08D00035 | H_Bg113 | 124 | Bordeaux Candlestick+ |
| 08D001C8 | W_HeavyBowgun_456 | 08D00029 | H_Bg101 | 43 | Moonlight Sparkflier |

# Bow
| Weapon ID | Enum Name | Model ID | Model Name | Sort ID | Weapon Name |
| --- | --- | --- | --- | --- | --- |
| 08E00000 | W_Bow_000 | 08E00011 | Bow057 | 76 | Hunter's Stoutbow I |
| 08E00001 | W_Bow_001 | 08E00011 | Bow057 | 77 | Hunter's Stoutbow II |
| 08E00002 | W_Bow_002 | 08E00011 | Bow057 | 78 | Hunter's Proudbow |
| 08E00003 | W_Bow_003 | 08E00012 | Bow058 | 94 | Crystalline Flower I |
| 08E00004 | W_Bow_004 | 08E00012 | Bow058 | 95 | Crystalline Flower II |
| 08E00005 | W_Bow_005 | 08E00012 | Bow058 | 96 | Heaven's Glaze |
| 08E00006 | W_Bow_006 | 08E00005 | Bow019 | 73 | Iron Bow I |
| 08E00007 | W_Bow_007 | 08E00005 | Bow019 | 74 | Iron Bow II |
| 08E00008 | W_Bow_008 | 08E00005 | Bow019 | 75 | Steel Bow |
| 08E00009 | W_Bow_009 | 08E00013 | Bow059 | 85 | Yekla Arc I |
| 08E0000A | W_Bow_010 | 08E00013 | Bow059 | 86 | Yekla Arc II |
| 08E0000B | W_Bow_011 | 08E00013 | Bow059 | 87 | Herald's Battlebow |
| 08E0000C | W_Bow_012 | 08E00003 | Bow007 | 143 | Hunter's Bow I |
| 08E0000D | W_Bow_013 | 08E00003 | Bow007 | 144 | Hunter's Bow II |
| 08E0000E | W_Bow_014 | 08E00003 | Bow007 | 145 | Master Hunter's Bow |
| 08E0000F | W_Bow_015 | 08E00006 | Bow022 | 140 | Bone Gun I |
| 08E00010 | W_Bow_016 | 08E00006 | Bow022 | 141 | Bone Gun II |
| 08E00011 | W_Bow_017 | 08E00006 | Bow022 | 142 | Hyper Bone Gun |
| 08E00012 | W_Bow_018 | 08E0000A | Bow050 | 6 | Kamura Iron Bow I |
| 08E00013 | W_Bow_019 | 08E0000A | Bow050 | 7 | Kamura Iron Bow II |
| 08E00014 | W_Bow_020 | 08E0000A | Bow050 | 8 | Kamura Iron Bow III |
| 08E00015 | W_Bow_021 | 08E0000A | Bow050 | 9 | Kamura Iron Bow IV |
| 08E00016 | W_Bow_022 | 08E0000A | Bow050 | 10 | Kamura Iron Bow V |
| 08E00017 | W_Bow_023 | 08E0000A | Bow050 | 11 | Kamura Ninja Bow |
| 08E00018 | W_Bow_024 | 08E0002E | Bow088 | 300 | Rampage Bow I |
| 08E00019 | W_Bow_025 | 08E0002E | Bow088 | 301 | Rampage Bow II |
| 08E0001A | W_Bow_026 | 08E0002E | Bow088 | 302 | Rampage Bow III |
| 08E0001B | W_Bow_027 | 08E0002E | Bow088 | 305 | Rampage Bow S |
| 08E0001C | W_Bow_028 | 08E00014 | Bow060 | 272 | Morsel Bowfish I |
| 08E0001D | W_Bow_029 | 08E00014 | Bow060 | 273 | Morsel Bowfish II |
| 08E0001E | W_Bow_030 | 08E00014 | Bow060 | 274 | Ample Bowfish |
| 08E0001F | W_Bow_031 | 08E00016 | Bow062 | 277 | Felyne Bow I |
| 08E00020 | W_Bow_032 | 08E00016 | Bow062 | 278 | Felyne Bow II |
| 08E00021 | W_Bow_033 | 08E00016 | Bow062 | 279 | Felyne Trickbow |
| 08E00022 | W_Bow_034 | 08E00015 | Bow061 | 282 | Chaos Bow I |
| 08E00023 | W_Bow_035 | 08E00015 | Bow061 | 283 | Chaos Bow II |
| 08E00024 | W_Bow_036 | 08E00015 | Bow061 | 284 | Chaotic Rapture |
| 08E00025 | W_Bow_037 | 08E0002D | Bow087 | 287 | Ivory Bow I |
| 08E00026 | W_Bow_038 | 08E0002D | Bow087 | 288 | Ivory Bow II |
| 08E00027 | W_Bow_039 | 08E0002D | Bow087 | 289 | Frozen Bow |
| 08E00028 | W_Bow_040 | 08E00017 | Bow063 | 292 | Arachnid Bow I |
| 08E00029 | W_Bow_041 | 08E00017 | Bow063 | 293 | Arachnid Bow II |
| 08E0002A | W_Bow_042 | 08E00017 | Bow063 | 294 | Arachnid Silverstring |
| 08E0002B | W_Bow_043 | 08E0000B | Bow051 | 33 | Dawn Ray Bow I |
| 08E0002C | W_Bow_044 | 08E0000B | Bow051 | 34 | Dawn Ray Bow II |
| 08E0002D | W_Bow_045 | 08E0000B | Bow051 | 35 | Summit's Grand Glow |
| 08E0002E | W_Bow_046 | 08E0000C | Bow052 | 227 | Sinister Bow I |
| 08E0002F | W_Bow_047 | 08E0000C | Bow052 | 228 | Sinister Bow II |
| 08E00030 | W_Bow_048 | 08E0000C | Bow052 | 229 | Sinister Soulpiercer |
| 08E00031 | W_Bow_049 | 08E0000D | Bow053 | 103 | Mud Shot I |
| 08E00032 | W_Bow_050 | 08E0000D | Bow053 | 104 | Mud Shot II |
| 08E00033 | W_Bow_051 | 08E0000D | Bow053 | 105 | Hail of Mud |
| 08E00034 | W_Bow_052 | 08E0000E | Bow054 | 17 | Weaver of Flame I |
| 08E00035 | W_Bow_053 | 08E0000E | Bow054 | 18 | Weaver of Flame II |
| 08E00036 | W_Bow_054 | 08E0000E | Bow054 | 19 | Araknatorch |
| 08E00037 | W_Bow_055 | 08E0000F | Bow055 | 249 | Azure Elder Bow I |
| 08E00038 | W_Bow_056 | 08E0000F | Bow055 | 250 | Azure Elder Bow II |
| 08E00039 | W_Bow_057 | 08E0000F | Bow055 | 251 | Abyssal Gale Bow |
| 08E0003A | W_Bow_058 | 08E00010 | Bow056 | 253 | Thunderbolt Bow I |
| 08E0003B | W_Bow_059 | 08E00010 | Bow056 | 254 | Abyssal Storm Bow |
| 08E0003C | W_Bow_060 | 08E0002C | Bow086 | 268 | Redwing Bow I |
| 08E0003D | W_Bow_061 | 08E0002C | Bow086 | 269 | Reddnaught Dragon Arc |
| 08E0003E | W_Bow_062 | 08E00018 | Bow064 | 202 | Arko Nulo I |
| 08E0003F | W_Bow_063 | 08E00018 | Bow064 | 203 | Arko Nulo II |
| 08E00040 | W_Bow_064 | 08E00018 | Bow064 | 204 | Arko Unu |
| 08E00041 | W_Bow_065 | 08E0001B | Bow067 | 215 | Arko Nulo Red I |
| 08E00042 | W_Bow_066 | 08E0001B | Bow067 | 216 | Arko Nulo Red II |
| 08E00043 | W_Bow_067 | 08E0001B | Bow067 | 217 | Arko Unu Red |
| 08E00044 | W_Bow_068 | 08E00019 | Bow065 | 210 | Arko Nulo Yellow I |
| 08E00045 | W_Bow_069 | 08E00019 | Bow065 | 211 | Arko Nulo Yellow II |
| 08E00046 | W_Bow_070 | 08E00019 | Bow065 | 212 | Arko Unu Yellow |
| 08E00047 | W_Bow_071 | 08E0001A | Bow066 | 221 | Arko Nulo White I |
| 08E00048 | W_Bow_072 | 08E0001A | Bow066 | 222 | Arko Nulo White II |
| 08E00049 | W_Bow_073 | 08E0001A | Bow066 | 223 | Arko Unu White |
| 08E0004A | W_Bow_074 | 08E0001C | Bow068 | 205 | Arko Nulo Black I |
| 08E0004B | W_Bow_075 | 08E0001C | Bow068 | 206 | Arko Nulo Black II |
| 08E0004C | W_Bow_076 | 08E0001C | Bow068 | 207 | Arko Unu Black |
| 08E0004D | W_Bow_077 | 08E0001D | Bow069 | 238 | Kelbi Stingshot I |
| 08E0004E | W_Bow_078 | 08E0001D | Bow069 | 239 | Kelbi Stingshot II |
| 08E0004F | W_Bow_079 | 08E0001D | Bow069 | 240 | Kelbi Strongshot |
| 08E00050 | W_Bow_080 | 08E0001E | Bow070 | 68 | Arzuros Bow I |
| 08E00051 | W_Bow_081 | 08E0001E | Bow070 | 69 | Arzuros Bow II |
| 08E00052 | W_Bow_082 | 08E0001E | Bow070 | 70 | Arzuros' Honeypot |
| 08E00053 | W_Bow_083 | 08E0001F | Bow071 | 197 | Baggi Bow I |
| 08E00054 | W_Bow_084 | 08E0001F | Bow071 | 198 | Baggi Bow II |
| 08E00055 | W_Bow_085 | 08E0001F | Bow071 | 199 | Hypnoshot |
| 08E00056 | W_Bow_086 | 08E00020 | Bow072 | 63 | Wroggi Revolver I |
| 08E00057 | W_Bow_087 | 08E00020 | Bow072 | 64 | Wroggi Revolver II |
| 08E00058 | W_Bow_088 | 08E00020 | Bow072 | 65 | Hoodwinker's Revolver |
| 08E00059 | W_Bow_089 | 08E00007 | Bow032 | 129 | Kulu's Flight I |
| 08E0005A | W_Bow_090 | 08E00007 | Bow032 | 130 | Kulu's Flight II |
| 08E0005B | W_Bow_091 | 08E00007 | Bow032 | 131 | Kulu Piercer |
| 08E0005C | W_Bow_092 | 08E00021 | Bow073 | 187 | Spongia Bow I |
| 08E0005D | W_Bow_093 | 08E00021 | Bow073 | 188 | Spongia Bow II |
| 08E0005E | W_Bow_094 | 08E00021 | Bow073 | 189 | Spongia Bow III |
| 08E0005F | W_Bow_095 | 08E00021 | Bow073 | 190 | Porifera Bow |
| 08E00060 | W_Bow_096 | 08E00022 | Bow074 | 134 | Khezu Bow I |
| 08E00061 | W_Bow_097 | 08E00022 | Bow074 | 135 | Khezu Bow II |
| 08E00062 | W_Bow_098 | 08E00022 | Bow074 | 136 | Galvanized Core |
| 08E00063 | W_Bow_099 | 08E00008 | Bow035 | 175 | Pukei Bow I |
| 08E00064 | W_Bow_100 | 08E00008 | Bow035 | 176 | Pukei Bow II |
| 08E00065 | W_Bow_101 | 08E00008 | Bow035 | 177 | Venomtongue Strike |
| 08E00066 | W_Bow_102 | 08E00023 | Bow075 | 112 | Queen Blaster I |
| 08E00067 | W_Bow_103 | 08E00023 | Bow075 | 113 | Queen Blaster II |
| 08E00068 | W_Bow_104 | 08E00023 | Bow075 | 114 | Queen's Melody |
| 08E00069 | W_Bow_105 | 08E00024 | Bow076 | 56 | Ice Crest I |
| 08E0006A | W_Bow_106 | 08E00024 | Bow076 | 57 | Ice Crest II |
| 08E0006B | W_Bow_107 | 08E00024 | Bow076 | 58 | Ice Crest III |
| 08E0006C | W_Bow_108 | 08E00024 | Bow076 | 59 | Edelweiss |
| 08E0006D | W_Bow_109 | 08E00002 | Bow006 | 49 | Kadachi Strikebow I |
| 08E0006E | W_Bow_110 | 08E00002 | Bow006 | 50 | Kadachi Strikebow II |
| 08E0006F | W_Bow_111 | 08E00002 | Bow006 | 51 | Kadachi Strikebow III |
| 08E00070 | W_Bow_112 | 08E00002 | Bow006 | 52 | Flying Kadachi Striker |
| 08E00071 | W_Bow_113 | 08E00009 | Bow038 | 181 | Flammenbogen I |
| 08E00072 | W_Bow_114 | 08E00009 | Bow038 | 182 | Flammenbogen II |
| 08E00073 | W_Bow_115 | 08E00009 | Bow038 | 183 | Flaming Rage Bow |
| 08E00074 | W_Bow_116 | 08E00004 | Bow014 | 42 | Hidden Bow I |
| 08E00075 | W_Bow_117 | 08E00004 | Bow014 | 43 | Hidden Bow II |
| 08E00076 | W_Bow_118 | 08E00004 | Bow014 | 44 | Night Flight |
| 08E00077 | W_Bow_119 | 08E00025 | Bow078 | 26 | Blessed Rain I |
| 08E00078 | W_Bow_120 | 08E00025 | Bow078 | 27 | Blessed Rain II |
| 08E00079 | W_Bow_121 | 08E00025 | Bow078 | 28 | Heaven's Manna |
| 08E0007A | W_Bow_122 | 08E00026 | Bow079 | 123 | Prominence Bow I |
| 08E0007B | W_Bow_123 | 08E00026 | Bow079 | 124 | Prominence Bow II |
| 08E0007C | W_Bow_124 | 08E00026 | Bow079 | 125 | Dark Filament |
| 08E0007D | W_Bow_125 | 08E00027 | Bow080 | 170 | Usurper's Rumble I |
| 08E0007E | W_Bow_126 | 08E00027 | Bow080 | 171 | Usurper's Rumble II |
| 08E0007F | W_Bow_127 | 08E00027 | Bow080 | 172 | Despot's Earlybolt |
| 08E00080 | W_Bow_128 | 08E00028 | Bow081 | 158 | Tigrex Archer I |
| 08E00081 | W_Bow_129 | 08E00028 | Bow081 | 159 | Tigrex Archer II |
| 08E00082 | W_Bow_130 | 08E00028 | Bow081 | 160 | Tigrex Whisker |
| 08E00083 | W_Bow_131 | 08E00001 | Bow002 | 164 | Diablos Coilbender I |
| 08E00084 | W_Bow_132 | 08E00001 | Bow002 | 165 | Diablos Coilbender II |
| 08E00085 | W_Bow_133 | 08E00001 | Bow002 | 166 | Tyrant Bow |
| 08E00086 | W_Bow_134 | 08E00000 | Bow001 | 256 | Icesteel Bow I |
| 08E00087 | W_Bow_135 | 08E00000 | Bow001 | 257 | Daora's Sagittarii |
| 08E00088 | W_Bow_136 | 08E00029 | Bow082 | 260 | Bow of Hope & Valor I |
| 08E00089 | W_Bow_137 | 08E00029 | Bow082 | 261 | Bow of Light & Courage |
| 08E0008A | W_Bow_138 | 08E0002A | Bow083 | 264 | Genie's Grimoire I |
| 08E0008B | W_Bow_139 | 08E0002A | Bow083 | 265 | Demon's Guidance |
| 08E0008C | W_Bow_140 | 08E0002B | Bow084 | 243 | Beast Thunderbow I |
| 08E0008D | W_Bow_141 | 08E0002B | Bow084 | 244 | Beast Thunderbow II |
| 08E0008E | W_Bow_142 | 08E0002B | Bow084 | 245 | Beastking Thunderbow |
| 08E0008F | W_Bow_143 | 08E0002E | Bow088 | 303 | Rampage Bow IV |
| 08E00090 | W_Bow_144 | 08E0002E | Bow088 | 304 | Rampage Bow V |
| 08E00091 | W_Bow_145 | 08E00030 | Bow090 | 1 | Defender Bow I |
| 08E00092 | W_Bow_146 | 08E00030 | Bow090 | 2 | Champion Bow |
| 08E00093 | W_Bow_147 | 08E0002F | Bow089 | 306 | Azure Era Wyrmbow I |
| 08E00094 | W_Bow_148 | 08E0002F | Bow089 | 307 | Azure Era "Soaring Dragon" |
| 08E0012C | W_Bow_300 | 08E00031 | Bow100 | 12 | Kamura Warrior Bow |
| 08E0012D | W_Bow_301 | 08E00031 | Bow100 | 13 | Kamura Warrior Bow+ |
| 08E0012E | W_Bow_302 | 08E00031 | Bow100 | 14 | Fine Kamura Bow |
| 08E0012F | W_Bow_303 | 08E00041 | Bow116 | 15 | Duke's Bloodwings |
| 08E00130 | W_Bow_304 | 08E00041 | Bow116 | 16 | Ravenous Vampire |
| 08E00131 | W_Bow_305 | 08E0000E | Bow054 | 20 | Araknabuster |
| 08E00132 | W_Bow_306 | 08E0000E | Bow054 | 21 | Araknabuster+ |
| 08E00133 | W_Bow_307 | 08E0000E | Bow054 | 22 | Creeping Darkness |
| 08E00134 | W_Bow_308 | 08E0003F | Bow114 | 23 | Koraeil Mesmerbow |
| 08E00135 | W_Bow_309 | 08E0003F | Bow114 | 25 | Cuore Da Lavater |
| 08E00136 | W_Bow_310 | 08E00025 | Bow078 | 29 | Heaven's Manna+ |
| 08E00137 | W_Bow_311 | 08E00025 | Bow078 | 30 | Elysian Manna |
| 08E00138 | W_Bow_312 | 08E00025 | Bow078 | 31 | Elysian Manna+ |
| 08E00139 | W_Bow_313 | 08E0003C | Bow111 | 32 | Unknown |
| 08E0013A | W_Bow_314 | 08E0000B | Bow051 | 36 | Grand Glowing Oath |
| 08E0013B | W_Bow_315 | 08E0000B | Bow051 | 37 | Grand Glowing Oath+ |
| 08E0013C | W_Bow_316 | 08E0000B | Bow051 | 38 | Exalted Vow |
| 08E0013D | W_Bow_317 | 08E0003E | Bow113 | 39 | Summit's Glory Glow |
| 08E0013E | W_Bow_318 | 08E0003E | Bow113 | 40 | Summit's Glory Glow+ |
| 08E0013F | W_Bow_319 | 08E0003E | Bow113 | 41 | Six Glowing Oaths |
| 08E00140 | W_Bow_320 | 08E00004 | Bow014 | 45 | Shade Raid |
| 08E00141 | W_Bow_321 | 08E00004 | Bow014 | 46 | Shade Raid+ |
| 08E00142 | W_Bow_322 | 08E00004 | Bow014 | 47 | Avidya Bow |
| 08E00143 | W_Bow_323 | 08E00002 | Bow006 | 53 | Flying Kadachi Striker+ |
| 08E00144 | W_Bow_324 | 08E00002 | Bow006 | 54 | Thundering Strikebow |
| 08E00145 | W_Bow_325 | 08E00002 | Bow006 | 55 | Thundering Strikebow+ |
| 08E00146 | W_Bow_326 | 08E00024 | Bow076 | 60 | Edelmorden |
| 08E00147 | W_Bow_327 | 08E00024 | Bow076 | 61 | Edelmorden+ |
| 08E00148 | W_Bow_328 | 08E00024 | Bow076 | 62 | Amber Arc Valanga |
| 08E00149 | W_Bow_329 | 08E00020 | Bow072 | 66 | Hoodwinker's Revolver+ |
| 08E0014A | W_Bow_330 | 08E00020 | Bow072 | 67 | Spith & Venom |
| 08E0014B | W_Bow_331 | 08E0001E | Bow070 | 71 | Arzuros' Honeypot+ |
| 08E0014C | W_Bow_332 | 08E0001E | Bow070 | 72 | Arzuros' Sweetscent |
| 08E0014D | W_Bow_333 | 08E00011 | Bow057 | 79 | Hunter's Proudbow+ |
| 08E0014E | W_Bow_334 | 08E00011 | Bow057 | 80 | Hunter's Bravebow |
| 08E0014F | W_Bow_335 | 08E00011 | Bow057 | 81 | Hunter's Bravebow+ |
| 08E00150 | W_Bow_336 | 08E0003B | Bow110 | 82 | Thunderstroke Tonnerre |
| 08E00151 | W_Bow_337 | 08E0003B | Bow110 | 83 | Thunderstroke Tonnerre+ |
| 08E00152 | W_Bow_338 | 08E0003B | Bow110 | 84 | Perkunas |
| 08E00153 | W_Bow_339 | 08E00013 | Bow059 | 88 | Herald's Battlebow+ |
| 08E00154 | W_Bow_340 | 08E00013 | Bow059 | 89 | Harbinger's Battlebow |
| 08E00156 | W_Bow_342 | 08E00013 | Bow059 | 90 | Harbinger's Battlebow+ |
| 08E00157 | W_Bow_343 | 08E00012 | Bow058 | 97 | Diamond Dust Bow |
| 08E00158 | W_Bow_344 | 08E00012 | Bow058 | 98 | Diamond Dust Bow+ |
| 08E00159 | W_Bow_345 | 08E00012 | Bow058 | 99 | Heaven's Breath |
| 08E0015A | W_Bow_346 | 08E00042 | Bow117 | 100 | Frostmoon Crescentbow |
| 08E0015B | W_Bow_347 | 08E00042 | Bow117 | 101 | Frostmoon Crescentbow+ |
| 08E0015C | W_Bow_348 | 08E00042 | Bow117 | 102 | Lunoloony Frostbow |
| 08E0015D | W_Bow_349 | 08E0000D | Bow053 | 106 | Storm of Mud |
| 08E0015E | W_Bow_350 | 08E0000D | Bow053 | 107 | Storm of Mud+ |
| 08E0015F | W_Bow_351 | 08E0000D | Bow053 | 108 | Tornado of Mud |
| 08E00160 | W_Bow_352 | 08E00040 | Bow115 | 109 | Welding Rust |
| 08E00161 | W_Bow_353 | 08E00040 | Bow115 | 111 | Welded Trinity |
| 08E00162 | W_Bow_354 | 08E00023 | Bow075 | 115 | Queen's Melody+ |
| 08E00163 | W_Bow_355 | 08E00023 | Bow075 | 116 | Queen's Rhapsody |
| 08E00164 | W_Bow_356 | 08E00023 | Bow075 | 117 | Queen's Rhapsody+ |
| 08E00165 | W_Bow_357 | 08E00045 | Bow120 | 119 | Rosenbogen |
| 08E00166 | W_Bow_358 | 08E00045 | Bow120 | 120 | Rosenbogen+ |
| 08E00167 | W_Bow_359 | 08E00045 | Bow120 | 121 | Rosenzichel |
| 08E00168 | W_Bow_360 | 08E00026 | Bow079 | 126 | Dark Filament+ |
| 08E00169 | W_Bow_361 | 08E00026 | Bow079 | 127 | Flamestroke Flam |
| 08E0016A | W_Bow_362 | 08E00007 | Bow032 | 132 | Kulu Piercer+ |
| 08E0016B | W_Bow_363 | 08E00007 | Bow032 | 133 | Kulu Katolos Piercer |
| 08E0016C | W_Bow_364 | 08E00022 | Bow074 | 137 | Galvanized Core+ |
| 08E0016D | W_Bow_365 | 08E00022 | Bow074 | 138 | Khezu Que C'est |
| 08E0016E | W_Bow_366 | 08E00022 | Bow074 | 139 | Khezu Que C'est+ |
| 08E0016F | W_Bow_367 | 08E00003 | Bow007 | 146 | Master Hunter's Bow+ |
| 08E00170 | W_Bow_368 | 08E00003 | Bow007 | 147 | Sharpshooter |
| 08E00171 | W_Bow_369 | 08E00003 | Bow007 | 148 | Sharpshooter+ |
| 08E00172 | W_Bow_370 | 08E0003A | Bow109 | 149 | Shalya Bow |
| 08E00173 | W_Bow_371 | 08E0003A | Bow109 | 150 | Shalya Bow+ |
| 08E00174 | W_Bow_372 | 08E0003A | Bow109 | 151 | Insurgent Bow |
| 08E00175 | W_Bow_373 | 08E00034 | Bow103 | 152 | Daimyo's Warbow |
| 08E00176 | W_Bow_374 | 08E00034 | Bow103 | 153 | Daimyo's Warbow+ |
| 08E00177 | W_Bow_375 | 08E00034 | Bow103 | 154 | Chelae Warbow |
| 08E00178 | W_Bow_376 | 08E00035 | Bow104 | 155 | Blue Blade Bow |
| 08E00179 | W_Bow_377 | 08E00035 | Bow104 | 156 | Blue Blade Bow+ |
| 08E0017A | W_Bow_378 | 08E00035 | Bow104 | 157 | Showroom Model |
| 08E0017B | W_Bow_379 | 08E00028 | Bow081 | 161 | Tigrex Whisker+ |
| 08E0017C | W_Bow_380 | 08E00028 | Bow081 | 162 | Tigrex Vibrissa |
| 08E0017D | W_Bow_381 | 08E00028 | Bow081 | 163 | Tigrex Vibrissa+ |
| 08E0017E | W_Bow_382 | 08E00001 | Bow002 | 167 | Tyrant Bow+ |
| 08E0017F | W_Bow_383 | 08E00001 | Bow002 | 168 | The Terrible |
| 08E00180 | W_Bow_384 | 08E00027 | Bow080 | 173 | Despot's Earlybolt+ |
| 08E00181 | W_Bow_385 | 08E00027 | Bow080 | 174 | Oppressor's Answer |
| 08E00182 | W_Bow_386 | 08E00008 | Bow035 | 178 | Venomtongue Strike+ |
| 08E00183 | W_Bow_387 | 08E00008 | Bow035 | 180 | Venomtongue Absolute+ |
| 08E00184 | W_Bow_388 | 08E00009 | Bow038 | 184 | Flaming Rage Bow+ |
| 08E00185 | W_Bow_389 | 08E00009 | Bow038 | 185 | Lohenbogen |
| 08E00186 | W_Bow_390 | 08E00009 | Bow038 | 186 | Lohenbogen+ |
| 08E00187 | W_Bow_391 | 08E00021 | Bow073 | 191 | Porifera Bow+ |
| 08E00188 | W_Bow_392 | 08E00021 | Bow073 | 192 | Drothdymion |
| 08E00189 | W_Bow_393 | 08E00021 | Bow073 | 193 | Drothdymion+ |
| 08E0018A | W_Bow_394 | 08E00043 | Bow118 | 194 | Golm Bone Bow |
| 08E0018B | W_Bow_395 | 08E00043 | Bow118 | 195 | Golm Bone Bow+ |
| 08E0018C | W_Bow_396 | 08E00043 | Bow118 | 196 | Gorboza Bow |
| 08E0018D | W_Bow_397 | 08E0001F | Bow071 | 200 | Hypnoshot+ |
| 08E0018E | W_Bow_398 | 08E0001F | Bow071 | 201 | Grand Deepdraw |
| 08E0018F | W_Bow_399 | 08E0001C | Bow068 | 208 | Arko Du Black |
| 08E00190 | W_Bow_400 | 08E0001C | Bow068 | 209 | Arko Tre Black |
| 08E00191 | W_Bow_401 | 08E00019 | Bow065 | 213 | Arko Du Yellow |
| 08E00192 | W_Bow_402 | 08E00019 | Bow065 | 214 | Arko Tre Yellow |
| 08E00193 | W_Bow_403 | 08E0001B | Bow067 | 218 | Arko Du Red |
| 08E00194 | W_Bow_404 | 08E0001B | Bow067 | 219 | Arko Tre Red |
| 08E00195 | W_Bow_405 | 08E0001B | Bow067 | 220 | Arko Kvar Red |
| 08E00196 | W_Bow_406 | 08E0001A | Bow066 | 224 | Arko Du White |
| 08E00197 | W_Bow_407 | 08E0001A | Bow066 | 225 | Arko Tre White |
| 08E00198 | W_Bow_408 | 08E0001A | Bow066 | 226 | Arko Kvar White |
| 08E00199 | W_Bow_409 | 08E0000C | Bow052 | 230 | Sinister Soulpiercer+ |
| 08E0019A | W_Bow_410 | 08E0000C | Bow052 | 231 | Mighty Soulpiercer |
| 08E0019B | W_Bow_411 | 08E0003D | Bow112 | 232 | Mail Soulpiercer |
| 08E0019C | W_Bow_412 | 08E0001D | Bow069 | 241 | Kelbi Deershot |
| 08E0019E | W_Bow_414 | 08E0001D | Bow069 | 242 | Great Kelbi Deershot |
| 08E0019F | W_Bow_415 | 08E0002B | Bow084 | 246 | Beastking Thunderbow+ |
| 08E001A0 | W_Bow_416 | 08E0002B | Bow084 | 247 | Beastczar Thunderbow |
| 08E001A1 | W_Bow_417 | 08E0000F | Bow055 | 252 | Skyriven Nightfall |
| 08E001A3 | W_Bow_419 | 08E00010 | Bow056 | 255 | Skyriven Dawn |
| 08E001A5 | W_Bow_421 | 08E00000 | Bow001 | 258 | Daora's Sagittarii+ |
| 08E001A6 | W_Bow_422 | 08E00000 | Bow001 | 259 | Daora's Toxotes |
| 08E001A7 | W_Bow_423 | 08E00029 | Bow082 | 262 | Bow of Light & Courage+ |
| 08E001A8 | W_Bow_424 | 08E00029 | Bow082 | 263 | Bow of Want & Blood |
| 08E001A9 | W_Bow_425 | 08E0002A | Bow083 | 266 | Demon's Guidance+ |
| 08E001AA | W_Bow_426 | 08E0002A | Bow083 | 267 | Devil's Counsel |
| 08E001AB | W_Bow_427 | 08E0002C | Bow086 | 270 | Crimson Plume |
| 08E001AC | W_Bow_428 | 08E00038 | Bow107 | 233 | Entbehrung |
| 08E001AD | W_Bow_429 | 08E00038 | Bow107 | 234 | Entbehrung+ |
| 08E001AE | W_Bow_430 | 08E00038 | Bow107 | 235 | Untergang |
| 08E001AF | W_Bow_431 | 08E00039 | Bow108 | 236 | Le Ravisseur |
| 08E001B0 | W_Bow_432 | 08E00039 | Bow108 | 237 | L'Innocence |
| 08E001B1 | W_Bow_433 | 08E00044 | Bow119 | 271 | Abyssal Void |
| 08E001B2 | W_Bow_434 | 08E00036 | Bow105 | 248 | Archbeast Avatar |
| 08E001B3 | W_Bow_435 | 08E00014 | Bow060 | 275 | Ample Bowfish+ |
| 08E001B5 | W_Bow_437 | 08E00014 | Bow060 | 276 | Viand Bowfish |
| 08E001B6 | W_Bow_438 | 08E00016 | Bow062 | 280 | Felyne Trickbow+ |
| 08E001B7 | W_Bow_439 | 08E00016 | Bow062 | 281 | Hoodwynk |
| 08E001B8 | W_Bow_440 | 08E00015 | Bow061 | 285 | Chaotic Rapture+ |
| 08E001B9 | W_Bow_441 | 08E00015 | Bow061 | 286 | Chaotic Thrall |
| 08E001BA | W_Bow_442 | 08E0002D | Bow087 | 290 | Frozen Bow+ |
| 08E001BB | W_Bow_443 | 08E0002D | Bow087 | 291 | Frozen Solstice |
| 08E001BC | W_Bow_444 | 08E00017 | Bow063 | 295 | Arachnid Sheerstrike |
| 08E001BE | W_Bow_446 | 08E00017 | Bow063 | 296 | Arachnid Silksong |
| 08E001BF | W_Bow_447 | 08E00049 | Bow124 | 91 | Sonic Bow |
| 08E001C0 | W_Bow_448 | 08E00049 | Bow124 | 92 | Sonic Bow+ |
| 08E001C1 | W_Bow_449 | 08E00049 | Bow124 | 93 | Sonic Resonator |
| 08E001C2 | W_Bow_450 | 08E00047 | Bow122 | 297 | Royal Order's Bow |
| 08E001C4 | W_Bow_452 | 08E00047 | Bow122 | 298 | Royal Order's Bow+ |
| 08E001C5 | W_Bow_453 | 08E00048 | Bow123 | 299 | Antique Machina B |
| 08E001C6 | W_Bow_454 | 08E00046 | Bow121 | 122 | Unknown |
| 08E001C7 | W_Bow_455 | 08E00033 | Bow102 | 128 | Hyperion |
| 08E001C8 | W_Bow_456 | 08E00032 | Bow101 | 118 | Selene Moonbroken |
| 08E001CA | W_Bow_458 | 08E00037 | Bow106 | 48 | Polaris's Guidance |
| 08E001D1 | W_Bow_465 | 08E00008 | Bow035 | 179 | Venomtongue Absolute |
| 08E001D4 | W_Bow_468 | 08E00001 | Bow002 | 169 | The Terrible+ |
| 08E001D5 | W_Bow_469 | 08E00030 | Bow090 | 3 | Champion Bow II |
| 08E001D6 | W_Bow_470 | 08E00030 | Bow090 | 4 | Champion Bow III |
| 08E001D7 | W_Bow_471 | 08E00030 | Bow090 | 5 | Guardian Bow |
| 08E001E4 | W_Bow_484 | 08E0003F | Bow114 | 24 | Koraeil Mesmerbow+ |
| 08E001E5 | W_Bow_485 | 08E00040 | Bow115 | 110 | Welding Rust+ |
| 08E001EF | W_Bow_495 | 08E0004A | Bow125 | 339 | Unknown |

# Kinsect
| Weapon ID | Enum Name | Model ID | Model Name | Sort ID | Weapon Name |
| --- | --- | --- | --- | --- | --- |
| 08F00000 | W_Insect_000 | 08F00000 | IG_Ins001 | 0 | Culldrone |
| 08F00001 | W_Insect_001 | 08F0000B | IG_Ins012 | 1 | Mauldrone |
| 08F00002 | W_Insect_002 | 08F00002 | IG_Ins003 | 2 | Alucanid |
| 08F00003 | W_Insect_003 | 08F0000D | IG_Ins014 | 3 | Foebeetle |
| 08F00004 | W_Insect_004 | 08F00005 | IG_Ins006 | 4 | Rigiprayne |
| 08F00005 | W_Insect_005 | 08F00010 | IG_Ins017 | 5 | Ladytarge |
| 08F00006 | W_Insect_006 | 08F00008 | IG_Ins009 | 6 | Windchopper |
| 08F00007 | W_Insect_007 | 08F00013 | IG_Ins020 | 7 | Gullshad |
| 08F00008 | W_Insect_008 | 08F00003 | IG_Ins004 | 8 | Monarch Alucanid |
| 08F00009 | W_Insect_009 | 08F0000E | IG_Ins015 | 9 | Carnage Beetle |
| 08F0000A | W_Insect_010 | 08F00004 | IG_Ins005 | 10 | Empresswing |
| 08F0000B | W_Insect_011 | 08F0000F | IG_Ins016 | 11 | Bonnetfille |
| 08F0000C | W_Insect_012 | 08F00006 | IG_Ins007 | 12 | Cancadaman |
| 08F0000D | W_Insect_013 | 08F00011 | IG_Ins018 | 13 | Ladypavise |
| 08F0000E | W_Insect_014 | 08F00007 | IG_Ins008 | 14 | Fiddlebrix |
| 08F0000F | W_Insect_015 | 08F00012 | IG_Ins019 | 15 | Arkmaiden |
| 08F00010 | W_Insect_016 | 08F00009 | IG_Ins010 | 16 | Grancathar |
| 08F00011 | W_Insect_017 | 08F00014 | IG_Ins021 | 17 | Bullshroud |
| 08F00012 | W_Insect_018 | 08F0000A | IG_Ins011 | 18 | Pseudocath |
| 08F00013 | W_Insect_019 | 08F00015 | IG_Ins022 | 19 | Whispervesp |