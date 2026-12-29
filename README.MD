# OoT Reloaded

Ocarina of Time Reloaded is an Ultra HD texture pack for GLideN64, [Dolphin](https://github.com/GhostlyDark/OoT-Reloaded-Dolphin), rt64 and Ship of Harkinian.

> [!IMPORTANT]
> Release files can be found over at [evilgames.eu](https://evilgames.eu/texture-packs/oot-reloaded.htm) and [GitHub Releases](https://github.com/GhostlyDark/OoT-Reloaded/releases/latest).

![](/oot-reloaded.jpg)



## Porting scripts

> [!Tip]
> This repository contains scripts for automated porting of textures to supported platforms. They require bash v4 and a native Linux environment. On Windows, it is recommended to use WSL2 from within the `wsl.localhost` file system. The scripts will also work using MSYS2, but file operations are going to run much slower. Currently available is `ship.sh`.

Make script executable and run it:

```
chmod u+x ship.sh
```

```
./ship.sh
```

Ported files will be available inside `_build`.



## Texture rescaling

The `oot.tdb` file contains information about the original texture sizes, which can be used by [Bighead's Custom Texture Tool](https://forums.dolphin-emu.org/Thread-custom-texture-tool-ps-v52-5) to rescale them to a new upscale ratio. This way, an HD replacement for a 32x32 texture can be rescaled to 8x the original resolution (256x256), down from however big the given HD texture might be.



## GLideN64

> [!NOTE]
> Latest [WIP build](https://github.com/gonetz/GLideN64/releases/github-actions) required. Use `PJ64Legacy-Qt-x86` if Project64 is your emulator of choice.

Pre-compiled `.hts` files are `cache` files and have to be located inside:

- Project64: `Project64/Plugin/GFX/cache`
- RMG: `RMG/Cache/cache`
- mupen64plus:
-- Windows: `%appdata%/mupen64plus/cache`
-- Linux: `~/.cache/mupen64plus/cache`
-- macOS: `~/Library/Application Support/Mupen64plus/cache`
- mupen64plus-nx (RetroArch): `RetroArch/system/Mupen64plus/cache`


**Only for advanced users:** HTS cache can be generated from the source PNG textures:

- Project64: `Project64/Plugin/GFX/hires_texture/THE LEGEND OF ZELDA`
- RMG: `RMG/Data/hires_texture/THE LEGEND OF ZELDA`
- mupen64plus:
-- Windows: `%appdata%/mupen64plus/hires_texture/THE LEGEND OF ZELDA`
-- Linux: `~/.local/share/mupen64plus/hires_texture/THE LEGEND OF ZELDA`
-- macOS: `~/Library/Application Support/Mupen64plus/hires_texture/THE LEGEND OF ZELDA`
- mupen64plus-nx (RetroArch): `RetroArch/system/Mupen64plus/hires_texture/THE LEGEND OF ZELDA`


Required graphics settings (named differently depending on emulator):

- Change background mode: `one piece` | `backgroundsMode: 0`
- Set texture pack usage: `Use texture pack` | `txHiresEnable` | `Use High-Res textures` to **On**
- Set use of full alpha: `Use full transparencies` | `txHiresFullAlphaChannel` | `Use High-Res Full Alpha Channel` to **On**
- Set use of HTS over HTC: `Use file storage instead of memory cache` | `txHiresTextureFileStorage` | `Use enhanced Hi-Res Storage` to **On**


Optional (but recommended) settings:

- Set cache compression: `Compress texture cache` | `txCacheCompression` | `Use High-Res Texture Cache Compression` to **Off**
- Fix black lines: `Fix black lines between 2D elements: For adjacent 2D elements` | `CorrectTexrectCoords: 1 (Auto)` | `Continuous texrect coords: Auto`
- Set mip-mapping: `Enable N64-style mip-mapping` | `EnableLOD` | `LOD Emulation` to **On**



## Dolphin

> [!NOTE]
> Download a recent [release build](https://dolphin-emu.org/download). DDS textures for playing are highly recommended.

- Click `File --> Open User Folder` and copy the texture folder into `Load/Textures`
- Open `Graphics --> Advanced` and activate `Load Custom Textures`



## Ship of Harkinian

> [!NOTE]
> O2R files go into the `mods` directory. The order in which mods are loaded can be modified by changing file names. Release files have the `alt/` path prepended, which requires unhiding the menu pressing `Escape` and enabling `Use Alternate Assets` while in-game. Alternatively, press `Tab` to toggle the textures.

If you wish to generate ready to use textures from source, you are required to download and run [retro](https://github.com/HarbourMasters/retro/releases/latest).



### Optional: Update manifest.json

This repo contains a `manifest.json`, which may be required to be updated when a new Ghostship build is released.

1. Install Ghostship by generating as many `.o2r` files as possible using supported ROMs. Check the Ghostship readme for supported versions.
2. Using retro, click `Create OTR / O2R --> Replace Textures --> No`, then select all available `.o2r` files at the same time. This will extract the textures from all archives and generates a `manifest.json`.
3. The compiled `manifest.json` needs to be copied into the directory that contains HD textures, mirroring the file structure of the extracted files.



### Optional: Convert textures

1. Inside retro, choose `Create OTR / O2R --> Replace Textures --> Yes` and select the folder containing HD textures.
2. Keep files uncompressed to reduce stuttering. It is recommended to prepend `alt/` before staging textures, which allows assets to be toggled on-the-fly. Click `Stage Textures` to continue.
3. Click `Finalize OTR / O2R` and `Generate OTR / O2R` as the final step.



## Credits

Sources:

- [Art-Does-Not-Compute's Link Skin Pack](https://gamebanana.com/skins/175701)
- [BLUEamnesiac's Artwork](https://www.deviantart.com/blueamnesiac/gallery/30516496/cg-art)
- [Djipi's OoT 3DS](http://www.emutalk.net/threads/56438-2016-OOT-3DS-Pack-for-GlideN64)
- [Djipi's OoT Celda](http://www.emutalk.net/threads/56436-2016-OOT-Cel-Pack-for-GlideN64)
- [Federelli's OoT Pack](http://www.emutalk.net/threads/26320-Federelli-s-Retexture-Pack-for-Zelda-OOT-and-MQ)
- [Nerrel's MM N64HD](http://www.emutalk.net/threads/56677-Majora-s-Mask-N64HD-Project)
- [OoT Community Retexture](http://www.emutalk.net/threads/55307-Zelda-Ocarina-of-time-Community-Retexture-Project-V7)
- [p3st's Mario 64 HD Texture Project](https://github.com/p3st-textures/p3st-Texture_pack)
- [Phantom7's OoT Pack](http://www.emutalk.net/threads/51255-Phantom7-s-Ocarina-of-Time-Hi-Res-Texture-Pack)
- [Pietschie & Bad Randolph's Super Smash Bros. HD](http://www.emutalk.net/threads/44911-Pietschie-amp-Bad-Randolphs-Super-Smash-Bros-HD)
- [PokeHeadroom's Render96 HD](https://github.com/pokeheadroom/RENDER96-HD-TEXTURE-PACK)
- [SM64 Redrawn](https://github.com/TechieAndroid/sm64redrawn)
- [tao's Zelda Games Japanese HD Fonts for Dolphin](https://forums.dolphin-emu.org/Thread-zelda-games-japanese-hd-fonts)
- [Velgasor's OoT 3D Pack](https://www.tapatalk.com/groups/zelda64/oot-zelda-ocarina-of-time-3d-texture-pack-project--t194.html)
- [Zeth Alkar's Pack](https://emulationking.com/zeth-alkars-ocarina-time-texture-pack)

Other sources:

- Community: Chinese text typed out by [Kaoffie](https://github.com/Kaoffie)
- Community: Chinese text quality control by [Darth-Koopa](https://github.com/Darth-Koopa)
- Icon: [Blue Flame](https://www.psdgraphics.com/psd/blue-flame-icon-psd/) (used for custom model Kristin)
- Icon: [Fire Medallion Vector](https://www.deviantart.com/albaturd/art/Zelda-Ocarina-of-Time-medallion-vectors-441312034)
- Icon: [Gerudo Symbols](https://zelda.fandom.com/wiki/Crest_of_the_Gerudo)
- Logo: [Nintendo](https://logos-download.com/7890-nintendo-logo-download.html)
- Font: Chiaro Std B
- Font: KokinEdo Std EB
- Font: RocknRoll Std Semi-Bold
- Font: RodinPro B
- Font: [Source Han Sans](https://github.com/adobe-fonts/source-han-sans)
- Font: [Source Han Serif](https://github.com/adobe-fonts/source-han-serif)
- Texture: 3DS Magic Bar, HUD Buttons and Hearts, Text Box Background by **Pizza**
- Texture: Abello World Atlas by [Syeo](https://www.deviantart.com/syeo/art/Abello-World-Atlas-864142992)
- Texture: Amara's Shield, custom Hylian Shield and Master Sword by [Skilar](https://skilarmbabcock.wixsite.com/skilarmodding)
- Texture: Custom chests, crates and pots by **Asra**
- Texture: Custom Link hair by **Third M**
- Texture: Custom Shields by [SanguinettiMods](https://sites.google.com/site/sanguinettimods/zelda-modding/textures/shields)
- Texture: Lake Hylia, Inside the Deku Tree, Inside Ganon's Castle, NPCs (Link, Ganondorf, Kokiri, Ruto, Market NPCs...), Shadow Temple, Water Temple textures and many more by [Lii](https://github.com/Lii-117)
- Texture: Dungeon Map (pause screen background) by [turpinator](https://www.emutalk.net/threads/zelda-ocarina-of-time-community-retexture-project-v7.55307/page-14#post-466721)
- Texture: Environmental textures by **GlennianHeroes**
- Texture: Forest Temple sky by **Evanlyn**
- Texture: Gerudo Training Ground door by **YaBoiMikey**
- Texture: Gerudo Training Ground wall symbol by **Christopher**
- Texture: Golden chest edit by **Bighead**
- Texture: Grayscale water texture by **toonjoey**
- Texture: Inside Ganon's Castle carpet, Prescription and Zelda's Letter by **GabiShy**
- Texture: Item icons and environmental textures by **Batts**
- Texture: iQue UI by [Darth-Koopa](https://github.com/Darth-Koopa)
- Texture: Kokiri Sword handle and sheath by **Kooloo-Limpah!**
- Texture: OoT logo by **apz_freak**
- Texture: Roc's Feather icon by **CGWolf**
- Texture: Shadow Temple face by **CYB3RTR0N**
- Texture: Shadow Temple skull walls by **intermissionfb**
- Texture: The Missing Link pause screen background by [Juan Jesus Tovar](https://www.youtube.com/@juanjesustovar3466)
- Texture: Triforce Hunt icon by **James**
- Texture: Water Temple door advice by **Raw Deer**
- Texture: Widescreen backgrounds (vanilla) by **CYB3RTR0N** and **ShadowOne333**
- Texture: Wii Home Menu textures by **Matteoki**

Special thanks:

- [Admentus](https://forums.dolphin-emu.org/User-admentus): Providing textures and quality control
- [Lii](https://github.com/Lii-117): Numerous texture redraws
- [Nerrel](http://www.emutalk.net/members/116669-Nerrel): Texture pack base
