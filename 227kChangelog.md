# Unreal Release Notes

## General Information

### Official Unreal Tournament Web Sites

* [Epic Games Home Page](https://epicgames.com)
* [Unreal Engine Technology Page](https://www.unrealengine.com)

### Independent Unreal Tournament Web Sites

* [OldUnreal](https://www.oldunreal.com)

## Unreal Version 227k Release Notes (Coming Soon!)

### GUI
* Fixed LadderFonts.utx

### Maps

* DmBeyondTheSun: Sky fix applied by Shivaxi.
* EntryIII:
    * Other texture and bsp changes.
    * Patrolling Brute removed.
    * Mercenary and Brute sounds removed and set them to ignore.
    * Level origin point (0,0,0) moved inside of the level.
    * Applied code update by Marco.

### Localization

* New languages: Czech, Hungarian, Japanese, Norwegian and Swedish.
* All languages updated to the latest lines (227k_15).
* Overall:
    * All device names shortened to just their names (e.g. "Support for OpenAL 3D" -> "OpenAL 3D").
    * Crashsite2.\*: Subtitles synchronized across all languages.
    * Dig.\*: Applied mapfix as reported by igorpupkinable in OldUnreal/Unreal-testing as well as the Unreal Wiki on Fandom.
    * D3DDrv.\*: Now unavailable for Win64.
    * D3D9Drv.\*: The renderer can now be selected in UnrealEd.
    * DmStomp.\*: Fixed Title.
    * Editor.\*:
        * By consensus (sigh), the Commandlets will be left untranslated.
        * CompareInt commandlet removed as it was fused with DumpInt. Updated description in DumpInt.
    * Engine.\*:
        * "Standard Console" now has a short name for the Classic Menu.
        * Console name renamed: ''"Standard Unreal Console"'' -> ''"Standard (Deprecated)"''.
        * General file layout updated in all languages.
        * By consensus (sigh), the Commandlets will be left untranslated.
    * Galaxy.\*: Enabled for Win64 in all languages.
    * harobed.\*: Fixed filename case issue.
    * IpDrv.\*: Commandlets across all languages are left untranslated.
    * NaliBoat.\*: Applied mapfix as reported by the Unreal Wiki on Fandom.
    * NaliC.\*: Applied mapfix as reported by the Unreal Wiki on Fandom.
    * ScriptedAI.\*: Added most recent lines.
    * SetupUnrealPatch.\*: Removed UED version number.
    * UBrowser.\*: Console name renamed: "Unreal Browser Console" -> "Classic Menu"
    * UMenu.\*:
        * Added and localized all the newest lines in all languages.
        * Inverted Mouse now has a proper description (inverts the Y axis rather than X axis).
        * Tweaked descriptions of HUD Scaling, Specular Lights, Sky Fogging, Lightmap LOD and Shadow Draw Distance.
        * Changed in Shadow Draw Distance: "Low" -> "Short"
        * New Game Menu: Improved message that shows whenever Extreme/Nightmare/Ultra-UNREAL are chosen as difficulty settings.
        * Console name renamed: "UMenu Browser Console" -> "UMenu (Windows-Like)"
        * "Console" -> "Menu Design"
    * UnrealShare.\*:
        * Unreal logo missed from the Unreal campaign.
        * Tweaked descriptions of HUD Scaling and Sky Fogging.
        * "Console" -> "Menu Design"
    * UPak.\*: Console name renamed: "Unreal Gold Console" -> "Unreal Gold (Deprecated)"
* German:
    * Minor changes by hosterholz to Setup.det and UMenu.det.
    * Fixed encoding in SetupUnrealPatch.det.
    * Fixed formatting in Inter1.det and Inter12.det.
    * Fixed filename casing in OpenGLDrv.det.
* French:
    * OldWeapons' strings synced with UnrealI and UnrealShare.
    * Fixed formatting in DmLocke.frt, DmVilla.frt and DmVilla2.frt.
    * Fixed filename casing in Crashsite.frt, Crashsite1.frt, Crashsite2.frt, DmSunSpeak.frt, Nalic2.frt, OpenGLDrv.frt and Upack.frt.
* Spanish:
    * Localized Viewport in SDL2Drv.est and WinDrv.est.
    * Localized untranslated LevelEnterText in SkyTown.est.
    * Removed "Video" portion from XMesaGLDrv.est's name.
    * Minor fixes to Startup.est and UMenu.est.
    * All instances of "You got/picked up..." got streamlined into "Has recogido..."
    * Added localization for FruCoRe.est and FruCoRe_Settings.est.
* Italian: Fixed filename casing in OpenGLDrv.itt.
* Polish:
    * Engine.plt: Replaced fonts.
    * Small corrections to Dark.plt, UGCredits.plt, UMenu.plt and UnrealShare.plt. (Thanks, yrex!)
    * Fixed filename casing in OpenGLDrv.plt.
    * Fixed title formatting in ExtremeDark.plt, Glathriel1.ptt, Glathriel2.ptt, SpireVillage.ptt.
* Portuguese:
    * Full revision of the language by BIr4.
    * Fixed map title in IsvKran4.ptt.
    * Fixed wrong symbol in UMenu.ptt.
* Russian: (Thanks to Reborn for noting the changes)
    * Added all the localization fixes by arctic0cat.
    * Engine.rut: Replaced fonts.
    * UMenu.rut:
        * Better lines, enlarged area in [UMenuOptionsWindow].
        * Revision of the entire file by Aryss/_Lynx.
    * UnrealShare.rut: Better lines for Controls menu.
    * Fixed filename casing in Nyleve.frt
* Dutch:
    * Implemented fixes to Core.nlt, Engine.nlt and UMenu.nlt by Hyper<NL> on the forums.
    * Fixed ISV-Kran => ISV-KRAN in IsvKran32.nlt.

## Old Release Notes

The release notes for older patches released by Epic and UTPG can be found in the Help/ReleaseNotes.htm file which is included in the patch.
