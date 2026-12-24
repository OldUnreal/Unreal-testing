# Unreal Release Notes

## General Information

### Official Unreal Tournament Web Sites

* [Epic Games Home Page](https://epicgames.com)
* [Unreal Engine Technology Page](https://www.unrealengine.com)

### Independent Unreal Tournament Web Sites

* [OldUnreal](https://www.oldunreal.com)

## Unreal Version 227k Release Notes (Coming Soon!)

### Notes
Epic finally gave us permission to release Unreal on macOS. We already had a partial port up and running internally, but it wasn't really playable. SDLDrv was extremely broken, our PhysX code didn't work, the game crashed randomly, XOpenGLDrv had major performance issues, and OpenGLDrv downright didn't work. Obviously, we did what all sensible developers would do: we went on a good ol' debugging spree to fix all stability problems, backported a bunch of fixes from Unreal Tournament 469, and we improved the rendering performance by writing a new Apple Metal-based renderer from scratch. The result is a highly experimental, but feature-complete patch that should work on all Intel and Apple Silicon Macs running macOS 10.9 or later.

Since this is the first time native Mac build of Unreal in a long long time, you should expect lots of issues. Please use our GitHub issue tracker to report them and be patient while we fix your problems. We have a lot on our plate :)

### MacOS version

* Screenshots should now work properly with the metal renderer (Apr 6, 2024)
* Save game preview images should now also show up properly (Apr 6, 2024)
* The game should no longer crash when loading a save game (Apr 6, 2024)
* The game should no longer crash when clicking the "Restart" button in the settings menu (Apr 6, 2024)
* Fixed an issue that could cause the game to crash mid-game randomly (Apr 6, 2024)
* The metal renderer should now work on slightly older mac systems (Apr 6, 2024)
* Flickering and Strobing lights should now flicker at a framerate-independent rate. This change should reduce (or even eliminate) the weird black bars some people were seeing at high frame rates (Apr 7, 2024)
* The Metal renderer will now suspend itself when the game window is forced to the background while it was in fullscreen mode. This fixes a problem where the entire system would lock up just a few seconds after Cmd+Tab'ing out of the game (Apr 7, 2024)
* Fixed an issue that made the Metal renderer crash when trying to render a mesh with a detail or macro texture on it. This crash also occurred when starting the Return To Na Pali campaign (Apr 7, 2024)
* If you play with the Metal renderer, you can now disable gamma correction by setting UseGammaCorrection to False in the [FruCoRe.FruCoReRenderDevice] section of ~/Library/Application Support/Unreal/System/UnrealOSX.ini (Apr 9, 2024)
* The ShinySurfaces option is now true by default for users of the Metal renderer. If you have already played with the Metal renderer, you will have to set this option to true manually (in the same in section mentioned above) (Apr 9, 2024)
* We have fixed an issue that made the Metal renderer fill the entire screen with violet pixels when zooming in with the Sniper Rifle or when opening the player setup menu with the UseAA option set to True (Apr 9, 2024)
* We fixed a bug that made the shiny surfaces (such as the bridge in one of the intro maps) render incorrectly with the Metal renderer (Apr 10, 2024)
* We fixed a bug that made the Metal renderer use incorrect viewport dimensions after resizing the game window (Apr 10, 2024)

### Patch highlights
* Our Unreal patches now include Metallicafan212's ICBINDx11Drv. This is a great-looking Direct3D 11 renderer with lots of features! (227k_12)
* The Linux patch is now available as a tarball (227k_12)
* Lots of localization fixes, as well as five new languages. More on that in the Localization section.
* Our Linux and macOS clients now use SDL3 (227k_13)
* We replaced Unreal's (unmaintained) OpenGLDrv with the OpenGL renderer Higor/CacoFFF wrote for the Unreal Tournament 469 patches (227k_13)

### Stability improvements

#### Unreal Editor

* We fixed a bug that made the PNG exporter crash when exporting very small P8 textures (227k_12)
* We fixed a bug that made Unreal Editor crash when you selected multiple actors and then examined their LightColor in the properties window (227k_12)
* We fixed a bug that made the editor crash while building lighting for static meshes (227k_13)

#### Audio and 3D Rendering

* We fixed a bug that made SoftDrv crash when attempting to render a surface, mesh, or tile with a compressed texture (227k_12)
* We fixed a bug that made the base renderer crash when it attempted to render a static mesh that was illuminated by a deleted light actor (227k_12)

#### Networking and Netcode

* We fixed a bug that made the game crash when executing the "CRACKURL" console command (227k_13)

#### Miscellaneous

* We fixed a bug that made the game crash after pressing the reload button in the in-game video settings menu (227k_12)
* We fixed a bug that could make the Linux and macOS clients crash while loading a saved game (227k_12)

### Bug Fixes

#### GUI

* Fixed LadderFonts.utx

#### Unreal Editor

* The bottom bar button that disables vertex snapping should now work as expected (227k_12)
* We fixed a bug that gave vertices of imported brushes incorrect UV coordinates (227k_12)
* We fixed a bug that made Unreal Editor flag moveable light actors as static lights (227k_12)
* We fixed a bug that made the BSP builder inadvertently form narrow void gaps (227k_12)
* We fixed a bug that made TriggerLights not build static lightmaps (227k_12)
* We fixed a bug that broke rendering of skeletal weapon bones in the editor (227k_13)
* We fixed a bug that could make other viewports glitch when switching away from an OpenGL renderer in one of the editor viewports (227k_13)
* We fixed a bug in the BSP surface copy-pasting code (227k_14)
* Fixed several bugs in the root motion calculations for skeletal mesh animations (227k_15)
* The UnrealEd snapped brush scaling tool should now be more responsive than before (227k_15)
* The EdGUI.AddComponent function should now respect position and scaling parameters (227k_15)
* We fixed a bug that increased the package size and compilation time every time you rebuilt a package from UnrealEd (227k_15)
* We fixed a bug that crashed the editor when undoing a delete operation on BSP (227k_15)
* We fixed a compiler bug that made automatic casting of iterator parameters not work as expected (227k_15)
* We fixed a Kismet bug that made it impossible to unlink variables (227k_15)

#### UnrealScript

* We fixed a bug that could prevent sitting scripted pawns from flying when they focus on a new enemy (227k_12)
* We fixed a bug that made servers restore inventory you had already lost/discarded (227k_12)
* We fixed a bug that made inventory not travel if their owner had zero health (227k_12)
* We adjusted some incorrect friction values for physics prop decorations (227k_12)
* We fixed a bug that made it impossible to import text into a map property (227k_13)

#### Physics and Player Movement

* PhysX hinge joint motors should now rotate at the intended speed (227k_13)
* PhysX movers should now spawn in the correct state when bStartupRigidBody is enabled (227k_13)
* The PhysX contact fallback should, once again, work as expected (227k_14)

#### Audio and 3D Rendering

* Skybox selection with the D3D9Drv and OpenGLDrv renderers should now work as expected (227k_12)
* Vertical Sprites and Rope Sprites with scaled textures should now render correctly (227k_12)
* The game will now automatically disable delete lights that are still refered to by the level (e.g., in Dug) (227k_12)
* Dynamic Coronas should now render in the correct phase of the rendering pipeline (227k_12)
* We fixed a memory leak in the terrain mesh code (227k_13)
* We fixed an issue that resulted in bones having an incorrect orientation when playing a skeletal mesh animation (227k_13)
* We fixed a bug that made the game crash when rendering an LE_CloudCast light (227k_13)
* We fixed a bug that could make meshes disappear when they were partially behind the camera (227k_13)
* ICBINDx11Drv will now render fog maps correctly (227k_13)

#### Maps

* DmBeyondTheSun: Sky fix applied by Shivaxi.
* EntryIII:
    * Patrolling Brute removed.
    * Mercenary and Brute sounds removed and set them to ignore.
    * Level origin point (0,0,0) moved inside of the level.
    * Applied code update by Marco.
    * Other texture and bsp changes.

#### Input and Windowing

* We fixed several bugs in the volumetric fog rendering code (227k_14)
* We fixed some bugs in OpenGLDrv's context detection code (227k_15)
* Distance fog should now work as expected with OpenGLDrv (227k_15)
* Detail textures no longer flicker with D3D9Drv (227k_15)
* Detail textures should now fade in and out correctly with D3D9Drv (227k_15)
* D3D9Drv can now, once again, render detail textures in fog zones (227k_15)
* D3D9Drv now renders detail textures on meshes correctly (227k_15)
* We fixed an XOpenGLDrv bug that made hit testing in UnrealEd extremely unreliable if you enabled UseAA (227k_15)
* We fixed a bug that could make BSP surfaces flicker in XOpenGLDrv (227k_15)
* We fixed a bug that could make XOpenGLDrv select the wrong variant of a texture when you rendered that texture as both masked/translucent and not masked/translucent within the same scene (227k_15)
* OpenGLDrv should now render alphablended tiles and BSP surfaces correctly (227k_15)
* We fixed various problems that caused truncated crash logs on Linux and macOS (227k_16)
* We fixed several bugs that made the vertex editor behave erratically when clicking vertices while holding down the CTRL key (227k_16)

#### Networking and Netcode

* We fixed a bug that made the server listenport change after switching maps, making it impossible to connect to the server again (227k_14)

#### Miscellaneous

* Array property importing should now work as expected (227k_12)
* We restored several fonts that had mysteriously vanished from the UWindowFonts texture (227k_12)
* The Linux patch tarball now contains the necessary symlinks for libSDL3 and libSDL3-ttf (227k_14)
* We fixed an SDLDrv bug that broke keyboard input for Wayland users (227k_15)
* We removed an unnecessary debug message in IpServer.UdpServerQuery (227k_16)
* Restarting the game on Linux will now work as expected (#27) (227k_16)
* We fixed a packaging bug that prevented the game from launching on Apple Silicon Macs (#433) (227k_16)
* The Windows .exe installer now, once again, installs all necessary dependencies for ALAudio (227k_16)

### Enhancements

#### Networking and Netcode

* We added a new Engine.NetDriver.HibernateSeconds setting. When set to a non-negative value, the server will automatically pause the game after HibernateSeconds seconds have passed without any human players present (227k_12)
* We added a new Engine.NetDriver.DeadlockSeconds settings. When set to a positive value, the server will automatically shut down if the game has not advanced for DeadlockSeconds seconds (227k_12)
* Network connections will now persist across map changes (227k_13)

#### Unreal Editor

* The sheering tool will now permanently transform your selected brush after you finish the sheering operation. This allows you to then sheer again along a different axis (227k_12)
* The Convert/Compress to context menu in the texture browser will now show you which format the texture is currently stored in (227k_12)
* The in-editor texture conversion utilities will now correctly handle Masked and AlphaBlended textures (227k_12)
* You can now open a persistent properties window from the actor right-click dropdown menu. These persistent properties windows remain attached to the originally selected actor, rather than the currently selected actor (227k_12)
* By default, the brugh pivot will no longer move when you select vertices (227k_12)
* Selecting vertices in an ortho viewport will now select all vertices that overlap with the viewport axis, rather than just one random overlapping vertex (227k_12)
* We added a right-click menu option to snap selected vertices to the grid (227k_12)
* You can now undo and redo vertex snapping operations (227k_12)
* We added a single-viewport configuration to the viewport layout selection window (227k_12)
* We added an "extractall" option to the UCC updateumod commandlet. This option will extract all files in the umod package (227k_12)
* You can now see and edit individual PolyFlags in editor property menus (227k_12)
* The Kismet editor now allows you to add specialized sccripted trigger types that filter out specific actions (227k_12)
* The Kismet editor can now pre-setup some trigger sequences (227k_12)
* UnrealScript defaultproperties can now import objects that cross-reference each other (227k_12)
* You can now copy the current Kismet trigger to the clipboard (227k_12)
* The Kismet editor can now visualize triggers declared in UnrealScript defaultproperties. You can customize the visualization by overriding the ScriptedAI.EditorDrawFrame event (227k_12)
* FlashLightBeams should now be placeable in levels again (227k_12)
* You can now place AntiPortal actors in your level, similar to the ones used in Unreal Engine 2 games (227k_12)
* The Kismet editor now allows you to delete groups (227k_12)
* The Kismet editor now allows you to choose a color for each group (227k_12)
* We added two new options to the [Editor.EditorEngine] section of the game's ini file:
    * bSaveMapConfirm (default: true): You can set this option to false to disable user confirmation dialogues warning about unsaved map changes (227k_13)
    * bSaveMiscConfirm (default: true): You can set this option to false to disable user confirmation dialogues warning about unsaved changes to other packages (227k_13)
* The brush builder BSP error debugger now has next/prev buttons allowing you to scroll through the BSP errors (227k_13)
* We added a new world grid size option that allows you to build much larger maps (227k_13)
* The light builder now supports specular reflection (227k_13)
* We fixed a bug that broke texture importing in the Linux and macOS versions of UCC (227k_13)
* The grass decoration school generator now allows you to set a grass decoration template and a fixed random seed (227k_15)
* The UnrealEd BSP polygon merge tool can now deal with larger sets of polygons (227k_15)
* We added an UnrealEd surface menu option to force merging of the selected polygons (227k_15)
* We added an UnrealEd vertex editing tool that can merge selected vertices (227k_15)
* We added an UnrealEd vertex editing tool that can align the selected vertices along the same axis (227k_15)
* The UnrealEd OBJ importer now supports absolute path names for material textures (227k_15)
* The UnrealEd vertex editing context menu now has a new tool that splits the selected vertices off into a new brush (227k_15)
* The editor and game now automatically repair broken dynamic BSP (227k_15)
* The UnrealEd actor context menu now has a tool to mirror all BSP faces of the selected actor (227k_15)
* You can now call the Size function on UnrealScript maps (227k_15)
* The UnrealEd snapped brush scaling tool now has scaling arrows (227k_15)
* The UnrealScript compiler now generates an error if you do not pass a second parameter for the Array.Remove operation (227k_15)
* We added a bCoronaByLight option to Engine.Actor. When set to true, the corona opacity will be scaled by the LightEffect brightness (227k_15)
* The base renderer code will now treat the CloudCast light effect as a type of sunlight (227k_15)
* You can now paste properties into the properties window (227k_15)
* The properties window now has a context menu that allows you to choose between copying the full properties or copying just the properties belonging to the selected category (227k_15)
* UnrealEd now has a new tool that can generate a simple collision box for static meshes (227k_15)
* You can now unselect selected vertices by left-clicking them while holding down the CTRL key (227k_16)

#### UnrealScript

* We removed the password selection option from the classic game menu. Instead, you will now see a password popup when trying to join a passworded server (227k_12)
* The game will now show you more descriptive error messages when it fails to connect to a game server (227k_12)
* We backported the high-resolution GUI scaling options from the Unreal Tournament 469 patches. With these options, the game menu will look much better on high-resolution displays (227k_12)
* The game now shows an error message when it fails to save a game (227k_12)
* The game now calls the Engine.Actor.SkeletalRootMotion event when the Actor is about to perform a root motion while playing a skeletal animation (227k_12)
* We added a FontScale option to ScriptedAI.HUD_DrawText (227k_12)
* CreatureCarcasses will now use all MultiSkins of their dying pawns (227k_12)
* MaterialTriggers now warn you if they have no sequence assigned to them (227k_12)
* The Engine.Actor.IsAnimating and Engine.Actor.FinishAnim functions now have an optional int parameter which allows you to specify the root bone you want to check or finish the current animation for. (227k_13)
* This new parameter has no effect for non-skeletal meshes (227k_13)
* We added a new function, Engine.Actor.GetAnimChannel, which allows you to retrieve animation information from specific skeletal mesh bones (227k_13)
* We added a new map variable, Engine.GameInfo.TravelMapData, in which you can store information that will persist across level changes (227k_13)
* The mid-game actor cleanup mechanism will now also clean up deleted non-actor objects (227k_13)
* We implemented several new actions for ScriptedAI: travel data, int bit flags, and level changes (227k_13)

#### Physics and Player Movement

* PhysX repulsors now use contact constraints instead of custom forces (227k_12)
* Bots will no longer consider paths with an ExtraCost of over 1 million (227k_12)
* We implemented wheel physics in the Engine.PX_VehicleWheel class (227k_13)
* Bots can now navigate through pain zones (227k_13)
* Rope physics and ground friction simulation should now work as expected (227k_13)
* PhysX flat convex shapes can no longer fall through the level (227k_15)
* PhysX rigid bodies (Engine.PX_RigidBodyData) now have a PhysicsMassScale property that scales the Engine.Actor.Mass value (227k_16)

#### Input and Windowing

* We added two new options to the [WinDrv.WindowsClient] section of the game's ini file:
    * StartupBorderless (default: false): You can set this option to true to make the game use a borderless window (227k_13)
    * UseDirectDrawBorderlessFullscreen (default: false): You can set this option to true to enable the StartupBorderless option when UseDirectDraw is enabled (227k_13)
* The Windows client now has a "SetScreenMode" console command which you can use to switch to fullscreen mode (SetScreenMode Fullscreen), windowed mode (SetScreenMode Windowed), or borderless windowed mode (SetScreenMode Borderless) (227k_13)
* Strobe and flicker light effects now animate at a frame rate-independent rate (227k_15)
* XOpenGLDrv now disables bindless textures on AMD cards because our implementation triggers a really slow driver path for these players (227k_15)
* XOpenGLDrv now supports toggling MSAA while in-game (227k_15)
* You can now set ReduceMouseLag to true in the [XOpenGLDrv.XOpenGLRenderDevice] section of the ini. Doing so will make XOpenGLDrv render using a DXGI swapchain. This should substantially reduce input lag, but also lower the frame rate (227k_15)
* The Linux and macOS clients now use a borderless window for fullscreen mode, preventing monitor display mode changes. To revert to true fullscreen mode switching, set UseVirtualModeSwitching to True under [SDLDrv.SDLClient] in your game's .ini file (227k_15)
* The OpenAL-Soft library we include with the patch now has EAX support enabled on all platforms (227k_16)

#### Audio and 3D Rendering

* We improved the accuracy of light maps for static mesh actors that have a custom ScaleGlow value (227k_12)
* Most renderers will no longer apply gamma correction to screenshots that are not saved to disk (e.g., save game previews) (227k_12)
* ICBINDx11Drv:
    * Now supports 227's distance fog and custom Z-testing features (227k_13)
    * Now supports various new texture types (227k_13)
    * Will no longer apply alpha blending to tiles we render without PF_AlphaBlend (227k_13)
* Galaxy is now available in the Windows 64-bit version of Unreal (227k_15)

#### Miscellaneous

* Setup.exe can now handle command line arguments that contain spaces (227k_13)
* The openal-soft libraries we ship with the Linux version of the game now, once again, support pipewire and pulseaudio (227k_15)
* The C++ SDK is now, once again, available (227k_15)
* UnrealShare.UnrealIPlayer.SetMultiSkin now supports the [Package]T.[SkinName][TeamColor] format for skin names. If a skin with that name is not available, it falls back to the original skin name format (227k_15)
* Autosaves now use a unique save slot (227k_15)
* The game/server will now, once again, use the preferences directory as its default output/ini directory on Linux and macOS. If you prefer the current 227k_15 behavior, you can simply start the game with the -nohomedir command line parameter (#259) (227k_16)

### Localization

* The game will now attempt to load localization files from SystemLocalized before looking in System. This fixes various issues for people that patched original installations (from the original CD, Steam, GoG) with our patch. Examples of such issues include missing campaigns in the start new game window, missing controls in the configure controls menu, a broken server browser, etc. Note: none of these issues occurred for people that installed the game with our installer (227k_16)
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
