+++
title = "Sega GT Online"
type = "native-port"
weight = 1
aliases = ["/projects/sega-gt-online/"]
date = 2026-11-30
description = "Sega GT Online for Windows: a complete hybrid static recompilation with native Direct3D 12 & Vulkan rendering, HDR, DLSS/FSR/XeSS, DualSense, wheel support and System Link multiplayer."
image = "/media/ports/sega-gt-online/compare-race-on.png"
heroEyebrow = "Hybrid recompilation"
lead = "The complete Xbox game, recompiled for Windows."
summary = "Original game logic translated ahead of time into C++, paired with a native Direct3D 12 and Vulkan renderer, native audio, DualSense and steering wheel support, and System Link multiplayer."
status = "Complete"
updated = "30 November 2026"
platform = "Windows PC"
origin = "Xbox"
originalPublisher = "SEGA"
heroLines = ["SEGA GT", "ONLINE"]
identity = "sega-gt"
rendererLabel = "Direct3D 12 / Vulkan"
hero = "/media/ports/sega-gt-online/compare-race-on.png"
heroAlt = "An Acura NSX on the Turquoise Sea Park starting grid in Sega GT Online on PC"
cardTags = ["Hybrid recompilation", "DX12 / Vulkan", "HDR & DLSS", "Complete"]
releaseEyebrow = "Release"
readyTitle = "Release links coming soon"
setupHeading = "How to run it"
requirements = "Windows PC · Direct3D 12 or Vulkan GPU · Your own legally owned European Xbox ISO required"
faqEyebrow = "Questions"
comparisonNav = "Comparison"
galleryLead = "Captured from the native Windows renderer. More high-resolution screenshots will be added shortly."

[legal]
  eyebrow = "Legal notice"
  body = "This project does not distribute Sega GT Online, any disc image, or any original game files, artwork, or audio. It provides only a standalone Windows executable — an unofficial, non-commercial tool that lets you run and get more out of your own legally owned European Xbox copy on PC. Not affiliated with or endorsed by SEGA or WOW Entertainment; all original trademarks and game assets belong to their respective owners."

[intro]
  eyebrow = "Hybrid architecture"
  title = "Original game logic, native Windows hardware"
  paragraphs = [
    "The original European Xbox executable is translated ahead of time into C++ and compiled into the PC binary. Game logic costs very little to run on a modern CPU, and keeping the original instructions ensures the physics, AI, rules, menus, and progression behave like the real game.",
    "Everything expensive is native Windows code on SDL3: Direct3D 12 and Vulkan rendering, lighting and post-processing, audio mixing, controller and wheel input, storage, and System Link networking. The entire game is complete, fast, and ships in one self-contained executable with a built-in launcher."
  ]

[release]
  url = ""
  heading = "Release links coming soon"
  version = ""
  size = ""
  sha256 = ""
  label = "GitHub and download links will be added shortly"
  note = "The recompilation is finished. Links to the GitHub repository and Windows executable will appear here once published."

[[setup]]
  title = "Put the executable in a folder"
  body = "Place sega_gt_online.exe in any writable folder. The launcher, shaders, and upscaler runtimes are bundled inside."
[[setup]]
  title = "Select your European Xbox ISO"
  body = "Launch the executable and point it to your own legally owned European Sega GT Online disc image. First launch validates the disc and builds a local cache without modifying your ISO."
[[setup]]
  title = "Configure and play"
  body = "Adjust graphics, aspect ratio, controls, wheel calibration, or System Link peers in the launcher and start the game. Press Ctrl+G anytime in-game to toggle visual upgrades on or off."

[[highlights]]
  value = "Hybrid"
  label = "Translated logic, native platform"
[[highlights]]
  value = "Complete"
  label = "Full career, modes & System Link"
[[highlights]]
  value = "Up to 12×"
  label = "Render scale + HDR & DLSS"
[[highlights]]
  value = "1000 FPS"
  label = "Unlocked rendering, 60 Hz logic"

[[features]]
  number = "01"
  label = "Rendering"
  title = "Modern graphics pipeline, completely optional"
  body = "A native Direct3D 12 and Vulkan renderer replaces Xbox Direct3D 8 while keeping all original meshes and textures on the GPU. Every effect has its own switch in the launcher, and most update live."
  points = [
    "PBR materials with inferred roughness and metalness, clear-coated car paint, and live car reflection updates.",
    "CORTAO ambient occlusion from Spartan Engine, screen-space global illumination (SSGI), screen-space reflections (SSR), and directional contact shadows.",
    "Volumetric sun shafts during races, recovered per-pixel track lighting, and projected headlight beams at evening and night.",
    "Linear HDR display output, percentile-histogram auto exposure, GT7-style tone mapping, multiscale bloom, and depth-aware motion blur with a sharp HUD.",
    "Press Ctrl+G mid-game to compare the enhanced renderer against the untouched original look without losing your settings."
  ]
  comparisons = [
    { title = "Car showroom", before = "/media/ports/sega-gt-online/compare-showroom-off.png", after = "/media/ports/sega-gt-online/compare-showroom-on.png", caption = "Acura NSX in the showroom with Enhanced Graphics off vs on." },
    { title = "Starting grid", before = "/media/ports/sega-gt-online/compare-race-off.png", after = "/media/ports/sega-gt-online/compare-race-on.png", caption = "Turquoise Sea Park grid with Enhanced Graphics off vs on." }
  ]
  comparisonEyebrow = "Before and after"
  comparisonTitle = "Compare with Ctrl+G"
  comparisonIntro = "Drag the divider, or use the arrow keys when focused, to compare original visuals against the enhanced renderer."
  comparisonNote = "Captured directly from the native renderer. Still SDR screenshots cannot demonstrate HDR headroom or motion blur."

[[features]]
  number = "02"
  label = "Display & clarity"
  title = "High resolution, widescreen, and unlocked frame rates"
  body = "Run the game cleanly on modern high-refresh and ultrawide monitors while keeping the HUD, menus, and text legible."
  points = [
    "Scale the 640×480 render buffer up to 12× (7680×5760), plus separate 1× to 8× resolution scaling for the rear-view mirror.",
    "4:3 original framing, 16:9 widescreen, and 21:9 ultrawide with automatic HUD and menu anchoring.",
    "Global frame limit from 30 to 1000 FPS (or 0 for uncapped) and live V-Sync; game simulation stays locked at 60 Hz.",
    "NVIDIA DLSS/DLAA, AMD FSR (4.x where supported, 3.1 fallback), and Intel XeSS on Direct3D 12, plus FXAA, AMD CAS sharpening, 16× anisotropic filtering, and 4× re-rasterized crisp fonts."
  ]
  note = "DLSS, FSR, and XeSS require Direct3D 12 (DLSS requires an NVIDIA RTX GPU). Vulkan uses spatial anti-aliasing and CAS."

[[features]]
  number = "03"
  label = "Controls"
  anchor = "input"
  title = "DualSense, steering wheels, and gamepads"
  body = "Supports standard controllers, PlayStation 5 DualSense features, and multi-device sim rigs out of the box."
  points = [
    "Native PS5 DualSense support with adaptive trigger resistance for throttle and brake, grip-loss trigger pulses, enhanced vibration, and PlayStation button icons.",
    "Built-in wheel calibration (Wheel > Calibrate controls) for steering wheels, separate USB pedals, clutch, analog handbrake, paddles, and H-pattern shifters across mixed USB devices.",
    "Configurable steering deadzone and linearity, wheel menu navigation bindings, and force feedback driven by the game's original Xbox motor commands.",
    "Keyboard and standard gamepads always work alongside or as fallback."
  ]

[[features]]
  number = "04"
  label = "Game & extras"
  title = "Complete game with quality-of-life options"
  body = "Every mode from the European Xbox release is playable from start to finish, alongside a collection of optional extras in the launcher."
  points = [
    "Full SEGA GT 2002 career (all 38 Official Events, 5 licenses, Event Races, 29 manufacturers, 148 showroom cars, My Garage, and ending), plus Quick Battle (1–4 player split-screen and Watch), Chronicle (66 stages), Gathering (30 challenges), Time Attack with ghosts, and Replay Studio.",
    "System Link multiplayer over UDP (port 37680) for up to 6 PCs, all 6 European languages, custom Xbox soundtracks (MUSIC / ST.DB), and Sega GT 2002 save import.",
    "Optional unlocks and cameras: 11 unreleased cars cut from the original shop, chassis-mounted hood camera, and smooth 360° right-stick camera orbit.",
    "Showroom and race polish: car shop turntable, showroom inspection controls, idle UI hiding, stock car comparison, garage sorting and favourites, quick race retry, adjustable AI difficulty, grounded road markings, Skip Intro, and automatic 3-slot save backups."
  ]

[[gallery]]
  src = "/media/ports/sega-gt-online/compare-race-on.png"
  alt = "Six-car starting grid at Turquoise Sea Park with enhanced lighting"
  caption = "Turquoise Sea Park / Starting grid"
[[gallery]]
  src = "/media/ports/sega-gt-online/compare-showroom-on.png"
  alt = "Acura NSX in the Car Shop showroom"
  caption = "Car Shop / Showroom"

[[faq]]
  question = "Are any original game files included?"
  answer = "No. This project does not distribute Sega GT Online, any ISO, or any original game files, artwork, or audio. It provides only a standalone Windows executable so you can run your own legally owned European Xbox copy on PC."
[[faq]]
  question = "What is a hybrid recompilation?"
  answer = "The original Xbox executable is translated ahead of time into C++ and compiled into the Windows binary, so game logic runs with authentic behaviour at very low CPU cost. The heavy subsystems — Direct3D 12/Vulkan graphics, audio mixing, input, storage, and networking — are native Windows code."
[[faq]]
  question = "Do I need an emulator or extra tools?"
  answer = "No. Everything needed to launch, prepare your disc cache, and play is packed into the single sega_gt_online.exe binary."
[[faq]]
  question = "Does multiplayer work?"
  answer = "Yes. Enter peer IPv4 addresses under Online > System Link peers in the launcher to connect up to 6 PCs over UDP port 37680 through the game's original System Link lobbies."
[[faq]]
  question = "How do saves and Sega GT 2002 import work?"
  answer = "Saves live locally under cache/userdata/ with optional 3-slot backup rotation selectable from Load Game. For the Sega GT 2002 bonus, place your original UDATA/4947002c save and matching console key on the virtual Xbox disk and use the in-game import option."
+++

Sega GT Online for Windows: a complete hybrid static recompilation with native Direct3D 12 & Vulkan rendering, HDR, DLSS/FSR/XeSS, DualSense, steering wheel support, and System Link multiplayer. [View details](/ports/sega-gt-online/).
