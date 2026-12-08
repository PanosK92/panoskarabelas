+++
title = "Sega GT Online"
type = "native-port"
weight = 1
aliases = ["/projects/sega-gt-online/"]
date = 2026-12-07
description = "Sega GT Online for Windows & Linux: standalone native PC recompilation with Direct3D 12 & Vulkan rendering, PBR, HDR, DLSS/FSR/XeSS, frame generation, Photo Mode, Paint Studio, Parts Shop Dyno, Career Randomizer, optional HD texture pack, DualSense, wheels, and System Link."
image = "/media/ports/sega-gt-online/compare-dof-on.png"
heroEyebrow = "Native PC Recompilation"
lead = "The complete Xbox racer, natively recompiled for Windows & Linux."
summary = "Original European Xbox game logic statically translated into C++, paired with a Direct3D 12 & Vulkan renderer, PBR lighting, Photo Mode, Paint Studio, DualSense & wheel rigs, and System Link — all in one self-updating binary."
status = "Complete"
updated = "7 December 2026"
platform = "Windows & Linux"
origin = "Xbox"
originalPublisher = "SEGA"
heroLines = ["SEGA GT", "ONLINE"]
identity = "sega-gt"
rendererLabel = "Direct3D 12 & Vulkan"
hero = "/media/ports/sega-gt-online/compare-dof-on.png"
heroAlt = "Classic sports cars racing down Buffalo Hill with optical bokeh depth of field in the Sega GT Online PC recompilation"
cardTags = ["Windows & Linux x64", "DX12 & Vulkan", "PBR · HDR · DLSS · 2× FG", "Self-Updating"]
releaseEyebrow = "Download & Setup"
readyTitle = "Download for Windows & Linux"
setupHeading = "Up and running in 3 steps"
requirements = "Windows 10/11 (x64, DX12/Vulkan) or Linux (x64, Vulkan) · Your own legally owned European Xbox ISO required"
faqEyebrow = "Questions"
comparisonNav = "Before / After"
galleryLead = "Captured directly from the native PC renderer at 1080p."
videosLead = "Gameplay and showcase videos from the community."

[legal]
  eyebrow = "Legal notice"
  body = "This project does not include Sega GT Online, any disc image, or any original game assets. It provides only standalone Windows and Linux executables to run your own legally owned European Xbox copy on PC. Not affiliated with SEGA or WOW Entertainment."

[intro]
  eyebrow = "How it works"
  title = "Original game logic, modern PC hardware"
  paragraphs = [
    "The original European Xbox executable is statically translated into C++ and compiled natively for Windows and Linux, preserving exact physics, AI, rules, menus, and career progression.",
    "Everything else runs natively on SDL3: Direct3D 12 & Vulkan rendering, modern lighting and post-processing, HRTF 3D audio, DualSense & wheel input, local saves, and System Link — all bundled into one self-updating executable."
  ]

[release]
  url = "https://github.com/PanosK92/sega_gt_online_recompilation/releases/latest"
  repo = "https://github.com/PanosK92/sega_gt_online_recompilation"
  issues = "https://github.com/PanosK92/sega_gt_online_recompilation/issues"
  hdTexturesUrl = "https://www.dropbox.com/scl/fi/ftibrjxyeoxjjx9vdenf7/sega_gt_online_hd_textures.zip?rlkey=lp341sw8mdpdwcmwkfj6cd6i8&dl=1"
  hdTexturesLabel = "Optional HD Texture Pack (1.25 GB)"
  hdTexturesShort = "HD Texture Pack (1.25 GB)"
  buttonLabel = "Download on GitHub Releases"
  heading = "Download for Windows & Linux"
  note = "Single standalone executable per platform with launcher, shaders, patched SDL3, and runtime libraries bundled inside."
  highlights = [
    "Windows & Linux: DX12 & Vulkan on Windows (with DLSS/FSR/XeSS and 2× Frame Generation), native Vulkan on Linux.",
    "Optional HD Texture Pack: extract textures/ from sega_gt_online_hd_textures.zip next to the executable to unlock Graphics → HD textures automatically.",
    "Self-updating: checks GitHub Releases on launch, verifies SHA-256, updates in place, and relaunches automatically.",
    "Built-in crash reporter: writes dumps to crashdumps/ with a one-click dialog to open a GitHub issue."
  ]

[[platforms]]
  name = "Windows (x64)"
  icon = "windows"
  binary = "sega_gt_online_windows.exe"
[[platforms]]
  name = "Linux (x64)"
  icon = "linux"
  binary = "sega_gt_online_linux"

[[setup]]
  title = "Download the standalone binary"
  body = "Grab sega_gt_online_windows.exe (Windows) or sega_gt_online_linux (Linux, chmod +x) from GitHub Releases and place it in any writable folder."
[[setup]]
  title = "Point it at your European Xbox ISO"
  body = "Launch the app and select your legally owned European Sega GT Online ISO. Your disc image is read-only and never modified."
[[setup]]
  title = "Tune settings & drive"
  body = "Pick your renderer, FOV, controls, or wheel calibration and hit Play. Extract optional textures/ next to the binary for 2K PBR & 4× UI, and press Ctrl+G anytime in-game to compare original vs. enhanced visuals live."

[[highlights]]
  value = "Win & Linux"
  label = "Single self-updating binary"
[[highlights]]
  value = "DX12 & Vulkan"
  label = "PBR, CORTAO, SSGI & HDR"
[[highlights]]
  value = "Up to 12×"
  label = "Scale + DLSS, FSR, XeSS & 2× FG"
[[highlights]]
  value = "1000 FPS"
  label = "Unlocked rendering, 60 Hz physics"

[[features]]
  number = "01"
  label = "Renderer & Ctrl+G"
  anchor = "renderer"
  title = "Modern renderer, every effect optional"
  body = "Native Direct3D 12 and Vulkan replacement for Xbox Direct3D 8. Toggle individual passes in the launcher or press Ctrl+G mid-frame to compare directly against the untouched original look."
  comparisonEyebrow = "Interactive Before / After"
  comparisonTitle = "Compare original Xbox vs. native PC"
  comparisonIntro = "Switch scenes below and drag the divider (or use arrow keys when focused) to inspect PBR paint, shadows, sun shafts, and optical bokeh at full width."
  comparisonNote = "Still SDR captures cannot show 16-bit HDR highlight headroom or radial wheel motion blur in motion."
  comparisons = [
    { tab = "Showroom PBR", title = "Car showroom — PBR metallic paint & SSR floor", before = "/media/ports/sega-gt-online/compare-showroom-off.png", after = "/media/ports/sega-gt-online/compare-showroom-on.png", caption = "Mitsubishi Lancer Evolution VI (Ctrl+G off vs. on): true metallic clear-coat PBR, live IBL, CORTAO ambient occlusion, and grounded screen-space floor reflections." },
    { tab = "Optical Bokeh DoF", title = "Buffalo Hill — Linear-HDR circular bokeh", before = "/media/ports/sega-gt-online/compare-dof-off.png", after = "/media/ports/sega-gt-online/compare-dof-on.png", beforeLabel = "Depth of field off", afterLabel = "Depth of field on", caption = "Optical thin-lens circular bokeh locked onto your car, keeping nearby rivals and tarmac tack-sharp while softly melting the pit wall and horizon." },
    { tab = "In-Game Lighting", title = "Track lighting — sun shafts, shadows & GT7 tone map", before = "/media/ports/sega-gt-online/compare-race-off.png", after = "/media/ports/sega-gt-online/compare-race-on.png", caption = "Toyota Celica 1600GT (Ctrl+G off vs. on): volumetric sun shafts, cascaded track & car shadows, 2K PBR tarmac, and GT7 highlight tone mapping." }
  ]
  items = [
    { name = "PBR & Clear-Coat", tag = "Default ON", desc = "Metallic clear-coat car paint, inferred PBR materials, per-pixel track lighting, dynamic headlights, and live environment IBL." },
    { name = "OEM Factory Car Paints", tag = "Default ON", desc = "All 813 paint slots across 175 cars upgraded to authentic manufacturer colors with per-paint PBR finishes (Solid Gloss, Classic Enamel, Metallic, Pearlescent, Deep Metallic, Polished Alloy) and live Car Shop paint name labels beside the color swatch." },
    { name = "CORTAO, SSGI & RTGI", tag = "DX12 / VK", desc = "Grounded CORTAO ambient occlusion with one diffuse indirect bounce (SSGI), plus experimental DXR 1.1 path-traced GI (WIP)." },
    { name = "Shadows & SSR", tag = "Default ON", desc = "Cascaded sun shadows, dedicated player-car shadow map, headlight shadows, contact shadows, and screen-space reflections." },
    { name = "Volumetrics, HDR & Post", tag = "Default ON", desc = "Sun shafts, 16-bit HDR + GT7 tone mapping, auto-exposure, bloom, curved radial wheel motion blur, optical bokeh DoF, and FidelityFX CAS." },
    { name = "HD Texture Pack (1.25 GB)", tag = "Optional", desc = "Curated PBR roads, curbs, shoulders, grass, gravel, snow, showroom, garage & tires (~500 sets) plus 2,368 remastered core UI/HUD/menu sprites in BC7/BC5. Auto-detected in textures/." },
    { name = "Live Ctrl+G Toggle", tag = "Live", desc = "Flip all visual upgrades on or off instantaneously during gameplay, replays, or showroom to verify faithfulness against original Xbox output." }
  ]

[[features]]
  number = "02"
  label = "Photo Mode"
  anchor = "photo-mode"
  title = "Freeze any 3D scene & shoot lossless stills"
  body = "Press P on keyboard or L3+R3 on controller anytime in a race, replay, showroom, or garage to freeze the scene and audio, hide HUD, and compose shots with real-time optics and film grading."
  image = "/media/ports/sega-gt-online/photo-mode.png"
  alt = "Photo Mode in Sega GT Online showing Orbit Car framing, Rule of Thirds grid, and real-time color grading controls"
  items = [
    { name = "Free Cam & Orbit Car", tag = "P / L3+R3", desc = "Full 6-DoF Free Cam (WASD / mouse drag / sticks) or car-locked Orbit Car (C / Triangle) with 18°–90° focal length, ±45° roll, and move speed." },
    { name = "Optical Thin-Lens DoF", desc = "Auto-focus on the car or manual focus distance (0.5–150 m), f/1.4–f/16 aperture, and bokeh intensity via the linear-HDR circular bokeh pass." },
    { name = "6 Color Presets & Grading", desc = "Cinematic, Warm Sunset, Cool Drift, Classic Film, B&W Noir, and Vintage 2002 plus live EV exposure, contrast, saturation, temperature, vignette, and grain." },
    { name = "Composition & Lossless PNG", desc = "Rule of Thirds, Golden Ratio, and Crosshair grids, 2.39:1 / 16:9 letterbox, hide-UI preview (H), and clean HUD-less PNGs saved to cache/userdata/photos/." }
  ]

[[features]]
  number = "03"
  label = "Garage & Tuning"
  anchor = "garage"
  title = "Live dyno telemetry, Paint Studio & restored parts"
  body = "Deep showroom, garage, and tuning upgrades — including real-time dyno curves, a full PBR respray studio, restored Xbox Live content, and retail bug fixes."
  items = [
    { name = "Parts Shop Live Dyno", tag = "Default ON", desc = "Real-time torque/HP curves vs. preview RPM alongside grip, braking, suspension stiffness/ride height, and GT/Works Spec trade-off readouts." },
    { name = "Custom Paint & Finish Studio", tag = "Optional Mod", desc = "Respray any Garage car (K / X / Square) with live HSV color, 12 automotive swatches, and 7 PBR finishes from Gloss & Pearlescent to Satin, Matte & Chrome ($1,500; free factory restore)." },
    { name = "Restored Xbox Live Content", tag = "Default ON", desc = "All 9 discontinued Xbox Live prize cars and 7 online upgrade parts integrated into SEGA GT 2002 Career (with retroactive unlocks and clear motorsport tier names)." },
    { name = "Showroom Inspect & 360° Preview", tag = "Default ON", desc = "Rotate, zoom, pause turntable, hide UI, compare specs against your active car, and inspect parts in 360°." },
    { name = "Garage Sorting & Favourites", tag = "Default ON", desc = "Sort owned cars cleanly, pin favourites, and switch km/h ↔ MPH live anywhere in-game." },
    { name = "Photo-Finish Tie Bug Fix", tag = "Default ON", desc = "Fixes the retail Xbox integer 60 Hz tick bug that awarded duplicate 1st places — close finishes now resolve by continuous track progress past the line." }
  ]

[[features]]
  number = "04"
  label = "Mods & Randomizer"
  anchor = "mods"
  title = "Expanded 16-car grids, cut cars & seeded runs"
  body = "Every gameplay mod is off by default so vanilla Career stays 100% authentic — flip them on whenever you want bigger packs, custom grids, or fresh seeded randomizer runs."
  images = [
    { src = "/media/ports/sega-gt-online/handpick-opponents.png", alt = "6-car grid picker in Quick Battle Single Race", caption = "Handpick Opponents — Choose all 5 AI cars, paint colors, Light Tuned setups, or Career Garage builds" },
    { src = "/media/ports/sega-gt-online/unreleased-cars.png", alt = "11 cut original car models in Car Maker Select", caption = "11 Cut Disc Cars — Optional Unreleased & Unfinished maker restoring models left on the Xbox disc" }
  ]
  items = [
    { name = "Expanded 8–16 Car Grids", tag = "Optional Mod", desc = "Scale Official & circuit Event Races up to 16 cars with spline-following starting grids." },
    { name = "Prize Multiplier & Extra Laps", tag = "Optional Mod", desc = "Independent 1.5×–3× Career cash prize multiplier and +1 to +20 extra laps on any race." },
    { name = "Seeded Career Randomizer", tag = "Live · Seeded", desc = "Shared-seed shuffles for Car Shop availability & prices (with Day-1 protection), prize cars, AI rivals, starter car, and custom starting cash ($13k–$1M)." },
    { name = "Handpick 6-Car Grids", tag = "Optional Mod", desc = "Turns Quick Battle Single Race into a 6-car grid picker — pick every rival model, color, tune, or Garage build." },
    { name = "11 Cut Disc Cars Restored", tag = "Optional Mod", desc = "Adds the Unreleased & Unfinished car maker unlocking 11 cut models left inside the retail disc data." },
    { name = "Unrestricted Upgrades & Cheats", tag = "Optional Mod", desc = "Lift Parts Shop class/part restrictions and toggle optional race cheats for sandbox builds." }
  ]

[[features]]
  number = "05"
  label = "Display, Camera & Audio"
  anchor = "display"
  title = "High-refresh widescreen, DLSS, live camera & 3D audio"
  body = "Run up to 12× internal resolution and 1000 FPS with modern upscalers, live driving camera tuning, crisp 4× fonts, HRTF spatial sound, and UDP System Link."
  images = [
    { src = "/media/ports/sega-gt-online/hood-camera.png", alt = "Chassis-mounted hood camera with shadows, sun shafts, and high-res mirror", caption = "Hood Camera & High-Res Mirror — Chassis-mounted view with cascaded bridge shadows and independent 1×–8× mirror scaling" },
    { src = "/media/ports/sega-gt-online/race-action.png", alt = "Lotus Exige overtaking a Toyota MR2 at 121 km/h in 16:9 widescreen", caption = "16:9 Widescreen & 4× HD Fonts — Unlocked high-refresh racing with auto-anchored HUD and 60 Hz Xbox physics" }
  ]
  items = [
    { name = "Direct3D 12 & Vulkan", tag = "Win / Linux", desc = "Native DX12 (default on Windows) and Vulkan (Windows & Linux); Windowed, Borderless, or Fullscreen (Alt+Enter)." },
    { name = "Up to 12× Scale & 2× FG", desc = "Up to 7680×5760 internal scale, independent 1×–8× mirror scale, DLSS/DLAA, FSR, XeSS, and 2× Frame Generation (DX12)." },
    { name = "Widescreen & 1000 FPS", desc = "4:3, 16:9, or 21:9 with auto-anchored HUD; 30–1000 FPS cap (or uncapped) while simulation physics remain at 60 Hz." },
    { name = "Live Camera, FOV & Hood Cam", tag = "Live", desc = "Driving FOV (40°–85°), dynamic speed FOV (+0°–15°), chase distance/height/yaw stiffness, look-to-apex (0°–15°), hood cam, and 360° orbit." },
    { name = "4× HD Fonts & HRTF Audio", desc = "Re-rasterized 4× bitmap fonts, 16× anisotropic filtering, HRTF 3D spatial sound, and Xbox custom soundtrack (MUSIC / ST.DB) support." },
    { name = "All Modes, 7 Languages & LAN", desc = "SEGA GT 2002 Career, 1–4P split-screen, Chronicle, Gathering, Time Attack, Replay Studio, Greek + 6 original languages, save import, and 6-PC UDP System Link." }
  ]

[[features]]
  number = "06"
  label = "Controls & Wheels"
  anchor = "input"
  title = "DualSense haptics, steering wheels & modern layouts"
  body = "Play with modern trigger layouts, full PlayStation 5 DualSense adaptive triggers, or a dedicated sim-racing wheel and pedal rig."
  items = [
    { name = "Modern & Classic Layouts", desc = "Switch freely between GT7-style analog triggers and shifting or original Xbox button mappings." },
    { name = "PS5 DualSense", desc = "Adaptive trigger resistance for throttle and braking, grip-loss pulses, enhanced haptics, and native PlayStation prompts." },
    { name = "Steering Wheels & Rigs", desc = "Built-in Wheel > Calibrate controls wizard for wheel bases, USB pedals, clutch, handbrake, paddles, H-shifters, and force feedback." }
  ]

[[gallery]]
  src = "/media/ports/sega-gt-online/compare-showroom-on.png"
  alt = "Mitsubishi Lancer Evolution VI in the Sega GT Online showroom with PBR paint and reflections"
  caption = "Showroom PBR — Metallic clear-coat paint, live IBL, and grounded SSR floor reflections"
[[gallery]]
  src = "/media/ports/sega-gt-online/race-action.png"
  alt = "Lotus Exige overtaking a Toyota MR2 at 121 km/h with shadows and 4x HD HUD"
  caption = "In-Game Racing — Lotus Exige vs. MR2 in 16:9 widescreen with cascaded shadows and 4× HD fonts"
[[gallery]]
  src = "/media/ports/sega-gt-online/compare-race-on.png"
  alt = "Toyota Celica 1600GT in-game with volumetric sunlight, shadows, and PBR lighting"
  caption = "Volumetric Lighting — Sunset sun shafts, cascaded track shadows, and GT7 tone mapping"
[[gallery]]
  src = "/media/ports/sega-gt-online/radial-wheel-motion-blur.png"
  alt = "Toyota Celica 1600GT in motion with curved radial wheel motion blur"
  caption = "Radial Wheel Blur — Curved spoke blur and depth-aware camera motion blur keeping tires and HUD sharp"
[[gallery]]
  src = "/media/ports/sega-gt-online/online-upgrade-parts.png"
  alt = "Parts Shop showing restored online upgrades and cleaned-up tier names"
  caption = "Restored Online Parts — All 7 Xbox Live upgrades integrated into Career with clean motorsport tier names"
[[gallery]]
  src = "/media/ports/sega-gt-online/language-greek.png"
  alt = "Greek localization and 4x HD fonts in SEGA GT 2002 career menu"
  caption = "Greek Localization — Full Greek translation alongside all 6 original European languages"

[[videos]]
  id = "8ikKN8Wbc_0"
  title = "Sega GT Online PC Port 4K 120FPS"
  caption = "By PC RECOMPS"

[[faq]]
  question = "How does the optional HD texture pack work?"
  answer = "It upgrades the textures you see most — 2K PBR roads, grass, curbs, showroom, garage, and tires plus 4× remastered menus, badges, and UI in hardware BC7/BC5. Extract textures/ next to the executable and Graphics → HD textures unlocks automatically."
[[faq]]
  question = "Are any original game files included?"
  answer = "No. You must supply your own legally owned European Sega GT Online Xbox ISO."
[[faq]]
  question = "How do updates work?"
  answer = "Both Windows and Linux builds check GitHub Releases on launch, verify SHA-256, update in place, and relaunch automatically."
[[faq]]
  question = "Are mods enabled by default?"
  answer = "No — gameplay mods (Paint Studio, 8–16 car grids, prize multipliers, extra laps, cut cars, opponent picker, randomizer) default to off so Career plays authentically out of the box. Restored Xbox Live prize cars and online upgrade parts are on by default and toggleable."
[[faq]]
  question = "What if the game crashes or I find a bug?"
  answer = "Crash dumps are saved in crashdumps/ and a built-in dialog links straight to GitHub Issues."
[[faq]]
  question = "Does multiplayer work?"
  answer = "Yes — add peer IPv4 addresses under Online > System Link peers (or use a room directory server) for up to 6 PCs over UDP port 37680."
+++

Sega GT Online for Windows & Linux: standalone native PC recompilation with Direct3D 12 & Vulkan rendering, PBR, HDR, DLSS/FSR/XeSS, frame generation, Photo Mode, Paint Studio, Parts Shop Dyno, Career Randomizer, optional HD texture pack, DualSense, wheel support, System Link, and auto-updating. [View details](/ports/sega-gt-online/).
