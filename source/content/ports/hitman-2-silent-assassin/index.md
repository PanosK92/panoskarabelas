+++
title = "Hitman 2: Silent Assassin"
type = "native-port"
weight = 2
date = 2026-12-30
description = "Play the 2002 PC game natively on Windows and Linux with optional lighting, modern controls and restored dialogue. Requires the English Steam edition."
image = "/media/ports/hitman-2-silent-assassin/anathema-enhanced.png"
heroEyebrow = "Native PC Recompilation"
lead = "Return to Sicily in the 2002 stealth classic."
summary = "Run the original PC missions natively on 64-bit Windows and Linux. Switch lighting in real time, move independently of the camera and hear five missing lines from the confession at Gontranno."
status = "Released"
updated = "31 December 2026"
platform = "Windows & Linux"
origin = "PC · 2002"
originalPublisher = "IO Interactive"
heroLines = ["HITMAN 2", "SILENT ASSASSIN"]
identity = "hitman-2"
rendererLabel = "Direct3D 12 & Vulkan"
hero = "/media/ports/hitman-2-silent-assassin/anathema-enhanced.png"
heroAlt = "The view across the villa grounds at the start of Anathema in Sicily"
cardTags = ["Windows & Linux x64", "4K & HDR", "DLSS · FSR · XeSS", "Cut content"]
releaseEyebrow = "Download & Setup"
readyTitle = "Download for Windows & Linux"
setupHeading = "How to play"
requirements = "Windows x64 with Direct3D 12 or Vulkan, or Linux x64 with Vulkan · English Steam edition of Hitman 2: Silent Assassin (2002), version 1.02"
faqEyebrow = "Questions"
buildInstructions = '''
To compile the Windows x64 version, clone the [GitHub repository](https://github.com/PanosK92/hitman_2_silent_assassin). Install Visual Studio 2026 with **Desktop development with C++** and the x86 and x64 MSVC tools, CMake, the Windows SDK, the Vulkan SDK and Python 3.13.

Extract the [SDL 3.4.18 development package for Visual C++](https://github.com/libsdl-org/SDL/releases/tag/release-3.4.18) into `.local/SDL3-3.4.18` in the repository. Install the English Steam version of Hitman 2 (1.02) and keep Steam running. Open PowerShell at the repository root and run these commands.

```powershell
py -3.13 -m pip install capstone==5.0.7 unicorn==2.1.4
./tools/build_sdl.ps1
./tools/build.ps1
```

The first script builds the patched SDL library. The second reads your Steam installation and builds `../binaries/hitman_2_silent_assassin.exe`. For Linux, and for more detail, see the [full build instructions in the README](https://github.com/PanosK92/hitman_2_silent_assassin#building-from-source).
'''

[legal]
  body = "This unofficial project requires your own copy of Hitman 2: Silent Assassin. The executable carries the original Gurdwara restoration files. The rest of the original game is not included. IO Interactive developed the 2002 game and Eidos Interactive published it. This project is independent of both companies."

[intro]
  title = "What runs under the hood?"
  paragraphs = [
    "The original Windows game ran on 32-bit x86 processors. I translated its instructions into C++ ahead of time and compiled them into a 64-bit executable. The original code still drives mission scripts, guard patrols and campaign progression.",
    "A new platform layer handles rendering, sound and input through SDL3. The launcher lets you choose which changes to use. You can keep the original lighting and use the new controls, or switch on the advanced renderer and keep the original controls."
  ]

[release]
  repo = "https://github.com/PanosK92/hitman_2_silent_assassin"
  issues = "https://github.com/PanosK92/hitman_2_silent_assassin/issues"
  releases = "https://github.com/PanosK92/hitman_2_silent_assassin/releases"
  url = "https://github.com/PanosK92/hitman_2_silent_assassin/releases/latest"
  buttonLabel = "Download on GitHub Releases"
  heading = "Download for Windows & Linux"
  note = "There is one program for each platform. It includes the launcher and runtime libraries. Choose any of the optional packs below to add the remastered assets shown here."
  packs = [
    { name = "Textures (21 GB)", url = "https://www.dropbox.com/scl/fi/nb1chbyi345pq4864qn0l/hitman_2_textures.zip?rlkey=q4i7uneswxl8rf1sywjec5wft&dl=1", folder = "textures/", option = "Graphics → Load custom textures" },
    { name = "Weapons (826 MB)", url = "https://www.dropbox.com/scl/fi/85p3tektu8uuvj50o41ro/hitman_2_weapons.zip?rlkey=jmn4vvce4vr7u80gmtlhmm5wr&dl=1", folder = "weapons/", option = "Mods → Remastered weapons" },
    { name = "Props (53 MB)", url = "https://www.dropbox.com/scl/fi/ochlubulnyi60psgjeb21/hitman_2_props.zip?rlkey=h8u9dx9y8kmn4duuwoe9pjp30&dl=1", folder = "props/", option = "Mods → Remaster props" }
  ]
  highlights = [
    "The Linux version is new and draws with Vulkan. DLSS, FSR, XeSS, frame generation and Aether GI need Direct3D 12, so they are only on Windows.",
    "The launcher checks GitHub for updates. If you accept one, it verifies the SHA-256 checksum, installs the update and restarts.",
    "The crash dialog has buttons to open the report folder and GitHub Issues. You choose what to share."
  ]

[[platforms]]
  name = "Windows (x64)"
  icon = "windows"
  binary = "hitman_2_silent_assassin_windows.exe"
[[platforms]]
  name = "Linux (x64)"
  icon = "linux"
  binary = "hitman_2_silent_assassin_linux"

[[setup]]
  title = "Install the original game"
  body = "Install the English Steam edition of Hitman 2: Silent Assassin (2002), version 1.02. Keep Steam running and sign in with the account that owns the game so setup can verify your copy. On Linux, choose a Proton version under Properties → Compatibility so Steam will download the game. The recompilation itself does not use Proton."
[[setup]]
  title = "Open the recompilation"
  body = "Download hitman_2_silent_assassin_windows.exe or hitman_2_silent_assassin_linux and run it from its own writable folder, separate from the Steam installation. On Linux, run chmod +x on the file first and have Python 3 installed."
[[setup]]
  title = "Install any optional packs"
  body = "Close the game and extract each ZIP into the folder containing the executable. Check that textures/, weapons/ or props/ sits directly beside the executable. Enable the matching option in the launcher."
[[setup]]
  title = "Check the game path and press Play"
  body = "The launcher looks for the Steam installation. If the path is blank, select hitman2.exe in the original game folder. Choose your settings and press Play."

[[highlights]]
  value = "4K"
  label = "Up to 21:9 widescreen"
[[highlights]]
  value = "Ctrl+G"
  label = "Switch renderers in game"
[[highlights]]
  value = "Tab"
  label = "Open the equipment wheel"
[[highlights]]
  value = "F10"
  label = "Save a PNG screenshot"

[[features]]
  number = "01"
  anchor = "graphics"
  label = "Graphics"
  title = "Compare the lighting as you play"
  body = "Press Ctrl+G to switch renderers during play. The enhanced view also uses optional assets for the cypress trees and terrain. The launcher controls these separately through Remaster props and Load custom textures."
  comparisonEyebrow = "Sicily"
  comparisonTitle = "The road to the villa"
  comparisonIntro = "Drag the divider or use the arrow keys to compare the same view with the graphics options off and on."
  comparisons = [
    { title = "Anathema", before = "/media/ports/hitman-2-silent-assassin/anathema-original.png", after = "/media/ports/hitman-2-silent-assassin/anathema-enhanced.png", beforeLabel = "Graphics off", afterLabel = "Graphics on", caption = "Both shots were taken in 4K with a 90° field of view and the camera 3 metres behind 47.", fullSize = true }
  ]
  comparisonNote = "The executable does not include the remastered weapons, replacement textures or other optional assets shown here."
  items = [
    { name = "Advanced renderer", desc = "The master switch enables deferred shading, per-pixel motion vectors and compressed texture caching. It also breaks up repeating texture patterns. Compatible material maps add physically based shading and parallax." },
    { name = "Terrain", desc = "Grass adds individual blades to grassy surfaces. Tessellation smooths the outline of selected cliffs in Sicily." },
    { name = "Light and shadow", desc = "Real-time shadows follow moving objects. Enable volumetric lighting to see shafts of sunlight between the cypress trees. Aether GI adds bounced light on Direct3D 12 GPUs with DXR 1.1. Ambient occlusion darkens corners and places where surfaces meet. Screen-space shadows add fine contact shadows." },
    { name = "Upscaling", desc = "Choose DLSS, FSR or XeSS on supported Direct3D 12 hardware. Modes range from native antialiasing to Ultra Performance. Unsupported selections fall back to native resolution." },
    { name = "Frame generation", desc = "Coming in the next release. The upscaler you chose adds pictures between the drawn ones. DLSS reaches 6× on RTX 50 cards and 2× on RTX 40. XeSS reaches 4× on Intel GPUs and 2× on others. FSR offers 2×. Auto picks a multiplier that fills your monitor’s refresh rate. It needs Direct3D 12 and the advanced renderer. DLSS also needs Hardware-accelerated GPU scheduling in Windows. Motion looks smoother, but controls do not respond faster." },
    { name = "Motion blur", desc = "Moving objects and camera pans blur independently. The HUD and menus stay sharp." },
    { name = "Display and text", desc = "Choose the original 4:3 view or switch to 16:10, 16:9 or 21:9. HD fonts redraw menu text, subtitles and the HUD at high resolution. F10 saves a numbered PNG beside the executable, converting HDR to sRGB." },
    { name = "Window and frame rate", desc = "Play in a window, borderless or fullscreen, with VSync, an FPS limit and gamma control. Skip intros goes straight to the main menu. Alt+Enter switches between the window and fullscreen." },
    { name = "Camera and detail", desc = "Set the field of view from 50° to 120° and the camera distance from 1.5 to 10 metres. You can also adjust draw distance, object detail, texture filtering, weather and blood." },
    { name = "Sound", desc = "EAX room effects add echo that fits the room and muffle sounds behind walls. Up to 64 sounds can play at once, compared with 16 in the original. Effects, music and speech have separate volumes." }
  ]

[[features]]
  number = "02"
  anchor = "widescreen"
  label = "Widescreen"
  title = "From the main menu to the mission"
  body = "I used AI to extend both sides of all 20 loading pictures and the mission briefing background. The original 4:3 artwork stays in the centre and fills the screen from top to bottom without stretching. Wider displays reveal more of the scene on either side."
  comparisonNote = "Choose 16:10, 16:9 or 21:9 in the launcher and the game uses the extended artwork automatically. You don’t need a separate setting or texture pack. The redrawn main menu logo and portrait appear at every aspect ratio, including 4:3."
  comparisonEyebrow = "In-game captures"
  comparisonTitle = "Before and after"
  comparisonIntro = "Drag the divider or use the arrow keys. The loading screen and briefing show both versions at 21:9. The main menu compares the 4:3 and 16:9 layouts."
  comparisons = [
    { tab = "Loading screen", title = "Anathema", aspect = [21, 9], before = "/media/ports/hitman-2-silent-assassin/widescreen-loading-before.png", after = "/media/ports/hitman-2-silent-assassin/widescreen-loading-after.png", beforeLabel = "Before", afterLabel = "After", caption = "The rosary beads are round again, and you can see more of the desk. The red progress bar stays inside its frame.", fullSize = true },
    { tab = "Mission briefing", title = "St. Petersburg Stakeout", aspect = [21, 9], before = "/media/ports/hitman-2-silent-assassin/widescreen-briefing-before.png", after = "/media/ports/hitman-2-silent-assassin/widescreen-briefing-after.png", beforeLabel = "Before", afterLabel = "After", caption = "The briefing and objectives sit on the left, with the files and Continue on the right. The clickable areas move with the buttons.", fullSize = true },
    { tab = "Main menu", title = "Main menu at 2560 × 1440", before = "/media/ports/hitman-2-silent-assassin/widescreen-menu-before.png", after = "/media/ports/hitman-2-silent-assassin/widescreen-menu-after.png", beforeLabel = "Original 4:3", afterLabel = "Redrawn 16:9", caption = "The original 640 × 480 menu sits in the centre at 3× scale with its low-resolution textures. The 16:9 layout moves the redrawn logo and 47’s portrait out to the sides.", fullSize = true }
  ]

[[features]]
  number = "03"
  anchor = "weapons"
  label = "Weapon remasters"
  title = "A closer look at the weapons"
  body = "Look at the revolver’s cylinder and grip, then the wood on the AK. I captured each pair in Anathema using the classic inventory and the same lighting."
  images = [
    { src = "/media/ports/hitman-2-silent-assassin/weapon-revolver-original.png", alt = "Revolver in the classic inventory with the original model", caption = "Revolver · original" },
    { src = "/media/ports/hitman-2-silent-assassin/weapon-revolver-remastered.png", alt = "Revolver in the classic inventory with the remastered model", caption = "Revolver · remastered" },
    { src = "/media/ports/hitman-2-silent-assassin/weapon-ak-original.png", alt = "AK assault rifle in the classic inventory with the original model", caption = "AK assault rifle · original" },
    { src = "/media/ports/hitman-2-silent-assassin/weapon-ak-remastered.png", alt = "AK assault rifle in the classic inventory with the remastered model", caption = "AK assault rifle · remastered" },
    { src = "/media/ports/hitman-2-silent-assassin/weapon-deagle-original.png", alt = "Deagle .50 in the classic inventory with the original model", caption = "Deagle .50 · original" },
    { src = "/media/ports/hitman-2-silent-assassin/weapon-deagle-remastered.png", alt = "Deagle .50 in the classic inventory with the remastered model", caption = "Deagle .50 · remastered" }
  ]

[[features]]
  number = "04"
  anchor = "controls"
  label = "Controls & mods"
  title = "Look around without turning 47"
  body = "With modern controls enabled, the mouse orbits the camera while WASD moves 47 relative to your view. Press S to run toward the camera, even with a weapon drawn."
  image = "/media/ports/hitman-2-silent-assassin/weapon-wheel.png"
  alt = "The equipment wheel in Anathema with the 9mm Pistol SD selected"
  items = [
    { name = "Controller", desc = "Connect a gamepad before launch or during play. Move with the left stick and look with the right. With Xbox button names, LT aims, RT fires, A interacts and RB opens the inventory. In menus, either stick moves the pointer." },
    { name = "Hold to aim", desc = "Hold the right mouse button to raise a firearm and zoom in slightly. Left click fires. Disable this option to restore the right-click inventory." },
    { name = "Modern sneaking", desc = "Move 80% faster while sneaking or crouching. The transition into a lower stance is gradual, and pressing Run while sneaking keeps your footsteps quiet." },
    { name = "Restrained guard response", desc = "Walk past a guard unarmed and he may investigate before opening fire. Threats, lingering in a restricted area and existing alerts can still provoke an attack." },
    { name = "Fair night vision", desc = "In the original Hidden Valley and At the Gates, most guards have up to 25 times normal night vision, so hiding in the dark does nothing. This mod gives them the same eyesight as guards in other missions. It starts enabled. Turn it off for the original challenge and restart the game after changing it." },
    { name = "Shoulder carry", desc = "Use Drag Body to lift someone onto 47’s shoulder and move at walking speed. Choose Drop Body to put them down." },
    { name = "Modern inventory", desc = "Press Tab to slow time and open the equipment wheel. Point at an item or scroll to it, then click or press Enter to equip it. Press Esc to cancel." },
    { name = "Modern animations", desc = "Stand sideways on the slope at the start of Anathema. The uphill foot sits higher and 47 bends his knees to keep his balance. This option starts enabled. Restart the game after changing it." },
    { name = "Focus interactions", desc = "Look at a nearby item or character to see what you can do. Hold Action and scroll to choose between prompts, then release to confirm." },
    { name = "Weapon sling", desc = "Carry a second long gun on your back and switch between the two in your inventory. Finish with both to bring eligible weapons back to the shed." },
    { name = "Hit effects", desc = "With Blood enabled, Dismemberment allows direct hits from certain weapons to sever a hand or lower leg on compatible models. With the advanced renderer, you can also enable Persistent hit decals to keep marks on moving characters." }
  ]

[[features]]
  number = "05"
  anchor = "cut-content"
  label = "Cut content"
  title = "47’s rosary"
  body = "The original inventory files still have a name and description for a rosary. Turn on Rosary beads under Cut Content and 47 uses it in place of the fibre wire. The beads and cross follow his hands throughout the animation. The model is built in and works with Remastered weapons off."
  image = "/media/ports/hitman-2-silent-assassin/rosary.png"
  alt = "47 raises the rosary between his gloved hands behind a guard in Kuala Lumpur."
  items = [
    { name = "Restored confession", desc = "The English game files contain thirteen recordings for the confession at Gontranno. The scene plays only eight. Father Vittorio’s missing reply still had a subtitle. I transcribed the other four lines and extended the camera pan by about 33 seconds so the conversation can finish." },
    { name = "Opening monologue", desc = "An unused recording and subtitle place a line from 47 in the opening scene. I chose a moment for it at the end of his prayer because the original cue is missing." },
    { name = "Poison syringe", desc = "The syringe’s name also survived in the inventory files. It uses the game’s unused injection animations. Its model comes with the optional weapons pack." },
    { name = "Diana’s training tips", desc = "Diana can now explain why the laptop flashes and beeps. Two more unused recordings guide you through picking up equipment and trying it out." },
    { name = "Hidden Valley Gauntlet", desc = "The game retains a shared title and numbered terrain sections across two maps. This reconstruction links Hidden Valley and At the Gates, carrying health, remaining saves and statistics into the second mission. You still load the second map, then see one results screen at the castle." },
    { name = "Kirov Park Meeting", desc = "Two soldiers now supply their missing uniforms. Three bodyguards give you the suits they actually wear, using disguises already present in the mission." },
    { name = "Uncensored", desc = "Steam’s version 1.02 edits the three Gurdwara missions. This brings back the original scenes, including five female cult members and the Kali lines in Temple City Ambush, the original posters in The Death of Hannelore and the Hindu carvings in Terminal Hospitality. Only those three missions change. A save made inside one keeps the version it was made in. The executable carries the files these missions need." }
  ]

[[features]]
  number = "06"
  anchor = "fixes"
  label = "Bug fixes & cheats"
  title = "Change how a mission plays"
  body = "Both bullet fixes start enabled. Cheats start off and can be switched on individually during play. The fixes marked Fixed need no option."
  items = [
    { name = "Bullet physics", desc = "Realistic bullet speed makes projectiles travel faster according to the weapon. Reduce bullet knockback keeps bodies closer to where they fell without changing damage or explosions." },
    { name = "Explore the map", desc = "Press Ctrl+N to fly through walls. Use WASD to move, Space to rise, Ctrl to descend and Shift to speed up. Return to open ground before switching it off." },
    { name = "Test a route", desc = "Try silent footsteps, double speed or guards who ignore you. Scripted events can still happen. You can also grant weapons, prevent damage, keep unlimited ammunition or skip reloading." },
    { name = "Finish mission", desc = "With this cheat enabled, F8 completes a mission with your current statistics and saves campaign progress. It excludes training and the sanctuary hub." },
    { name = "Fixed: sniper scope", desc = "Firing and switching views through the scope no longer crashes the game." },
    { name = "Fixed: mission loadout", desc = "Weapons no longer flicker, lose parts or look washed out on the pre-mission screen." },
    { name = "Fixed: menu pointer", desc = "The pointer reaches every button at any mouse speed, and clicks land where it points." },
    { name = "Fixed: widescreen menus", desc = "The gun smoke in the main menu is no longer cut off at its edge." },
    { name = "Fixed: shadows", desc = "The original game only draws the rooms you can see, so sunlight leaked through roofs and walls that were out of view. With real-time shadows, solid geometry across the whole level now casts its shadow. This was easy to see in St. Petersburg." },
    { name = "Fixed: character lighting", desc = "With the advanced renderer, characters are lit by the lamps the original game picks for them. This removes the false shine on heads, the thin lines of sunlight on faces indoors and the glare on dark clothing." },
    { name = "Fixed: startup errors", desc = "Windows and driver messages in other languages now appear correctly in the launcher." }
  ]

[[features]]
  number = "07"
  anchor = "all-features"
  label = "All features"
  title = "Everything in one place"
  body = "Most of these are options in the launcher, so you can mix the original game with the changes you like."
  items = [
    { name = "Modern display", desc = "4K, HDR, an adjustable field of view, a sharper main menu, text and cursor. Widescreen support up to 21:9 includes the loading artwork and mission briefings." },
    { name = "Advanced renderer", desc = "Real-time shadows, volumetric light, path traced bounce light, motion blur, 3D grass and characters lit by the lamps around them." },
    { name = "Upscaling and frame generation", desc = "DLSS, FSR and XeSS for higher frame rates and smoother motion." },
    { name = "Direct3D 12 and Vulkan", desc = "Linux always uses Vulkan. On Windows, if Direct3D 12 fails as the game starts, the launcher tries again with Vulkan." },
    { name = "Controller support", desc = "Play with a gamepad, including the menus and the equipment wheel." },
    { name = "Modern controls", desc = "Free camera, raw mouse input, hold to aim, an equipment wheel and faster sneaking. Ctrl+M frees the pointer." },
    { name = "Fairer guards", desc = "Guards investigate before they shoot, and Fair night vision stops them spotting you from nowhere in Hidden Valley and At the Gates." },
    { name = "Modern animations", desc = "47 plants his feet on slopes and carries bodies on his shoulder." },
    { name = "Remastered assets", desc = "Optional packs replace weapons, scenery and textures." },
    { name = "Restored content", desc = "The full confession, 47’s opening monologue, Diana’s training tips, the rosary and the poison syringe." },
    { name = "Uncensored", desc = "The three Gurdwara missions as they were before version 1.02 edited them." },
    { name = "Sound", desc = "EAX room effects and up to 64 sounds at once." },
    { name = "Bug fixes and cheats", desc = "Sniper scope crash fixed, realistic bullet speed, less knockback, free flight, silent footsteps, unlimited ammunition and more." },
    { name = "Faster loading", desc = "Textures load in parallel, and models and lighting prepare while you are in the main menu." },
    { name = "Launcher with updates", desc = "Every setting in one window, with checked updates from GitHub and crash reports you choose to share." },
    { name = "Windows and Linux", desc = "A native program for each, with the same launcher, saves and options." }
  ]

[[faq]]
  question = "Which Hitman game do I need?"
  answer = "You need version 1.02 of the English Steam edition of Hitman 2: Silent Assassin, released in 2002. HITMAN 2 from 2018 is a different game. A downgraded copy will not start. Keep 1.02 installed and use the Uncensored option for the original Gurdwara missions."
[[faq]]
  question = "Can I play with the original settings?"
  answer = "The advanced renderer starts off. Check Mods, Cut Content and Bug fixes before you play, since several changes start enabled. For the original camera, choose 4:3, a 67° field of view and a distance of 3 metres."
[[faq]]
  question = "Where are my saves?"
  answer = "The recompilation stores its own saves and settings in the cache folder beside the executable. Back up that folder before using Clear in the launcher. Clear deletes your saves and settings."
[[faq]]
  question = "What should I send if the game crashes?"
  answer = "Choose Open crash folder. Review the .txt report and .dmp memory dump with matching timestamps, as they may contain personal information. If you are comfortable sharing them, put both in one ZIP. If only the text report was saved, use that file. Choose Report on GitHub, attach the report and describe the mission and what you did just before the crash. Nothing uploads automatically."
+++

Hitman 2: Silent Assassin for Windows and Linux, with optional lighting, modern controls and restored dialogue from the English Steam edition. [View details](/ports/hitman-2-silent-assassin/).
