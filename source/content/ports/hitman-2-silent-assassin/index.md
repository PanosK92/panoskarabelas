+++
title = "Hitman 2: Silent Assassin"
type = "native-port"
weight = 2
date = 2026-12-30
description = "Play the 2002 PC game on Windows x64 with optional lighting, modern controls and restored dialogue. Requires the English Steam edition."
image = "/media/ports/hitman-2-silent-assassin/anathema-enhanced.png"
heroEyebrow = "Native PC Recompilation"
lead = "Return to Sicily in the 2002 stealth classic."
summary = "Run the original PC missions on 64-bit Windows. Switch lighting in real time, move independently of the camera and hear five missing lines from the confession at Gontranno."
status = "Released"
updated = "30 December 2026"
platform = "Windows x64"
origin = "PC · 2002"
originalPublisher = "IO Interactive"
heroLines = ["HITMAN 2", "SILENT ASSASSIN"]
identity = "hitman-2"
rendererLabel = "Direct3D 12 & Vulkan"
hero = "/media/ports/hitman-2-silent-assassin/anathema-enhanced.png"
heroAlt = "The view across the villa grounds at the start of Anathema in Sicily"
cardTags = ["Windows x64", "4K & HDR", "DLSS · FSR · XeSS", "Cut content"]
releaseEyebrow = "Download & Setup"
readyTitle = "Download for Windows"
setupHeading = "How to play"
requirements = "Windows x64 · Direct3D 12 or Vulkan · English Steam edition of Hitman 2: Silent Assassin (2002), version 1.02"
faqEyebrow = "Questions"

[legal]
  body = "This unofficial project requires your own copy of Hitman 2: Silent Assassin. The original game, its levels, artwork and recordings are not included. IO Interactive developed the 2002 game and Eidos Interactive published it. This project is independent of both companies."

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
  url = "https://github.com/PanosK92/hitman_2_silent_assassin/releases/latest/download/hitman_2_silent_assassin_windows.exe"
  buttonLabel = "Download Windows executable"
  note = "The executable includes the launcher and runtime libraries. Choose any of the optional packs below to add the remastered assets shown here."
  packs = [
    { name = "Textures (21 GB)", url = "https://www.dropbox.com/scl/fi/nb1chbyi345pq4864qn0l/hitman_2_textures.zip?rlkey=q4i7uneswxl8rf1sywjec5wft&dl=1", folder = "textures/", option = "Graphics → Load custom textures" },
    { name = "Weapons (826 MB)", url = "https://www.dropbox.com/scl/fi/85p3tektu8uuvj50o41ro/hitman_2_weapons.zip?rlkey=jmn4vvce4vr7u80gmtlhmm5wr&dl=1", folder = "weapons/", option = "Mods → Remastered weapons" },
    { name = "Props (53 MB)", url = "https://www.dropbox.com/scl/fi/ochlubulnyi60psgjeb21/hitman_2_props.zip?rlkey=h8u9dx9y8kmn4duuwoe9pjp30&dl=1", folder = "props/", option = "Mods → Remaster props" }
  ]
  highlights = [
    "The launcher checks GitHub for updates. If you accept one, it verifies the SHA-256 checksum, installs the update and restarts.",
    "The crash dialog has buttons to open the report folder and GitHub Issues. You choose what to share."
  ]

[[platforms]]
  name = "Windows (x64)"
  icon = "windows"
  binary = "hitman_2_silent_assassin_windows.exe"

[[setup]]
  title = "Install the original game"
  body = "Install the English Steam edition of Hitman 2: Silent Assassin (2002), version 1.02. Keep Steam running and sign in with the account that owns the game so setup can verify your copy."
[[setup]]
  title = "Open the recompilation"
  body = "Download hitman_2_silent_assassin_windows.exe and run it from its own writable folder, separate from the Steam installation."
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
    { name = "Light and shadow", desc = "Real-time shadows follow moving objects. Enable volumetric lighting to see shafts of sunlight between the cypress trees. Aether GI adds bounced light on Direct3D 12 GPUs with DXR 1.1." },
    { name = "Upscaling", desc = "Choose DLSS, FSR or XeSS on supported Direct3D 12 hardware. Modes range from native antialiasing to Ultra Performance. Unsupported selections fall back to native resolution." },
    { name = "Motion blur", desc = "Moving objects and camera pans blur independently. The HUD and menus stay sharp." },
    { name = "Display and text", desc = "Choose the original 4:3 view or switch to 16:10, 16:9 or 21:9. HD fonts redraw menu text, subtitles and the HUD at high resolution. F10 saves a numbered PNG beside the executable, converting HDR to sRGB." }
  ]

[[features]]
  number = "02"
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
  number = "03"
  anchor = "controls"
  label = "Controls & mods"
  title = "Look around without turning 47"
  body = "With modern controls enabled, the mouse orbits the camera while WASD moves 47 relative to your view. Press S to run toward the camera, even with a weapon drawn."
  image = "/media/ports/hitman-2-silent-assassin/weapon-wheel.png"
  alt = "The equipment wheel in Anathema with the 9mm Pistol SD selected"
  items = [
    { name = "Hold to aim", desc = "Hold the right mouse button to raise a firearm and zoom in slightly. Left click fires. Disable this option to restore the right-click inventory." },
    { name = "Modern sneaking", desc = "Move 80% faster while sneaking or crouching. The transition into a lower stance is gradual, and pressing Run while sneaking keeps your footsteps quiet." },
    { name = "Restrained guard response", desc = "Walk past a guard unarmed and he may investigate before opening fire. Threats, lingering in a restricted area and existing alerts can still provoke an attack." },
    { name = "Shoulder carry", desc = "Use Drag Body to lift someone onto 47’s shoulder and move at walking speed. Choose Drop Body to put them down." },
    { name = "Modern inventory", desc = "Press Tab to slow time and open the equipment wheel. Point at an item or scroll to it, then click or press Enter to equip it. Press Esc to cancel." },
    { name = "Focus interactions", desc = "Look at a nearby item or character to see what you can do. Hold Action and scroll to choose between prompts, then release to confirm." },
    { name = "Weapon sling", desc = "Carry a second long gun on your back and switch between the two in your inventory. Finish with both to bring eligible weapons back to the shed." },
    { name = "Hit effects", desc = "With Blood enabled, Dismemberment allows direct hits from certain weapons to sever a hand or lower leg on compatible models. With the advanced renderer, you can also enable Persistent hit decals to keep marks on moving characters." }
  ]

[[features]]
  number = "04"
  anchor = "cut-content"
  label = "Cut content"
  title = "Five missing lines in the confessional"
  body = "The English game files contain thirteen recordings for the confession at Gontranno. The scene plays only eight. The Cut Content section lets you hear the full exchange and explore other discoveries, one at a time."
  items = [
    { name = "Restored confession", desc = "Father Vittorio’s missing reply still had a subtitle. I transcribed the other four lines and extended the camera pan by about 33 seconds so the conversation can finish." },
    { name = "Opening monologue", desc = "An unused recording and subtitle place a line from 47 in the opening scene. I chose a moment for it at the end of his prayer because the original cue is missing." },
    { name = "Rosary and poison syringe", desc = "Both names survived in the inventory files. I reconstructed the rosary using the fibre wire slot and brought back the syringe using unused injection animations. Their original placement remains unknown. The new models require separate assets." },
    { name = "Diana’s training tips", desc = "Diana can now explain why the laptop flashes and beeps. Two more unused recordings guide you through picking up equipment and trying it out." },
    { name = "Hidden Valley Gauntlet", desc = "The game retains a shared title and numbered terrain sections across two maps. This reconstruction links Hidden Valley and At the Gates, carrying health, remaining saves and statistics into the second mission. You still load the second map, then see one results screen at the castle." },
    { name = "Kirov Park Meeting", desc = "Two soldiers now supply their missing uniforms. Three bodyguards give you the suits they actually wear, using disguises already present in the mission." }
  ]

[[features]]
  number = "05"
  anchor = "fixes"
  label = "Bug fixes & cheats"
  title = "Change how a mission plays"
  body = "Both bullet fixes start enabled. Cheats start off and can be switched on individually during play."
  items = [
    { name = "Bullet physics", desc = "Realistic bullet speed makes projectiles travel faster according to the weapon. Reduce bullet knockback keeps bodies closer to where they fell without changing damage or explosions." },
    { name = "Explore the map", desc = "Press Ctrl+N to fly through walls. Use WASD to move, Space to rise, Ctrl to descend and Shift to speed up. Return to open ground before switching it off." },
    { name = "Test a route", desc = "Try silent footsteps, double speed or guards who ignore you. Scripted events can still happen. You can also grant weapons, prevent damage, keep unlimited ammunition or skip reloading." },
    { name = "Finish mission", desc = "With this cheat enabled, F8 completes a mission with your current statistics and saves campaign progress. It excludes training and the sanctuary hub." }
  ]

[[features]]
  number = "06"
  anchor = "version-1-2"
  label = "Release notes"
  title = "What’s new in version 1.2"
  body = "The main menu opens while the game prepares installed weapon and scenery models, lighting and upscaling. If you start a mission straight away, the game finishes that work as the mission loads."
  items = [
    { name = "Mouse controls", desc = "Gameplay uses raw mouse input for camera movement. Press Ctrl+M to free the pointer, then left click inside the game to resume without firing. Menus leave the pointer free automatically." },
    { name = "Widescreen menus", desc = "The main menu buttons and their clickable areas now move together on wide displays. The cursor stays sharp at high resolutions. Changing mouse sensitivity affects camera movement and leaves every menu button within reach." },
    { name = "Weapon previews", desc = "All remastered weapons now rotate at a consistent resolution in the mission loadout. The whole model fits between the list and the buttons without flashing or clipping." },
    { name = "Mission loading", desc = "The game decodes several textures at once and uploads them in batches. When video memory runs low, it uses smaller versions of replacement materials or keeps the original textures." }
  ]

[[features]]
  number = "07"
  anchor = "version-1-1"
  label = "Release notes"
  title = "What’s new in version 1.1"
  body = "This update fixes a sniper scope crash, improves how 47 stands on uneven ground and brings experimental support for Proton."
  items = [
    { name = "Sniper scope", desc = "Fixed a crash that could occur when firing a sniper rifle and switching views." },
    { name = "Modern animations", desc = "On a slope, 47 adjusts his hips and bends each knee to plant his feet on the ground. This option under Mods applies to 47 during gameplay. Other characters and scripted scenes keep their original poses." },
    { name = "Weapon previews", desc = "The rotating weapon in the mission briefing now uses separate lighting. This keeps mission fog and extra brightness from washing out remastered models." },
    { name = "Linux and Steam Deck", desc = "Experimental Proton support helps the launcher find the original game in Steam libraries on Linux. The recompilation still runs as a Windows executable through Proton." }
  ]

[[faq]]
  question = "Which Hitman game do I need?"
  answer = "You need version 1.02 of the English Steam edition of Hitman 2: Silent Assassin, released in 2002. HITMAN 2 from 2018 is a different game."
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

Hitman 2: Silent Assassin for Windows x64, with optional lighting, modern controls and restored dialogue from the English Steam edition. [View details](/ports/hitman-2-silent-assassin/).
