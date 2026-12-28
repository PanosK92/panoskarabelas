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
summary = "Play from a European or American (US) Xbox ISO. The native PC version includes Direct3D 12 and Vulkan rendering, PBR lighting, Photo Mode, Paint Studio, DualSense and wheel support, and System Link."
status = "Complete"
updated = "19 December 2026"
platform = "Windows & Linux"
origin = "Xbox"
originalPublisher = "SEGA"
heroLines = ["SEGA GT", "ONLINE"]
identity = "sega-gt"
rendererLabel = "Direct3D 12 & Vulkan"
hero = "/media/ports/sega-gt-online/compare-dof-on.png"
heroAlt = "Gold 2002 Ford GT Concept with black racing stripes in front of the blurred trackside signs at Blue Steel Speedway"
cardTags = ["Windows & Linux x64", "DX12 & Vulkan", "PBR · HDR · DLSS · 2× FG", "Self-Updating"]
releaseEyebrow = "Download & Setup"
readyTitle = "Download for Windows & Linux"
setupHeading = "Up and running in 3 steps"
requirements = "Windows 10/11 (x64, DX12/Vulkan) or Linux (x64, Vulkan) · Requires your own European or American (US) Xbox ISO"
faqEyebrow = "Questions"
comparisonNav = "Before / After"
galleryLead = "Captured directly from the native PC renderer at 1080p."
videosLead = "Gameplay and showcase videos from the community."

[legal]
  eyebrow = "Legal notice"
  body = "This project does not include Sega GT Online, any disc image, or any original game assets. Use your own legally owned European or American (US) Xbox copy with the standalone Windows or Linux executable. Not affiliated with SEGA or WOW Entertainment."

[intro]
  eyebrow = "How it works"
  title = "Original game logic, modern PC hardware"
  paragraphs = [
    "Both European and American (US) Xbox ISOs are supported. The PC version uses the game logic translated from the European executable into C++ and loads game data from your own disc image.",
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
  title = "Select your European or American Xbox ISO"
  body = "Use v1.80 or later for US disc support. Choose your Sega GT Online Xbox ISO in the launcher and press Play. The launcher detects the region and leaves the ISO unchanged."
[[setup]]
  title = "Tune settings & drive"
  body = "Pick your renderer, FOV, controls, or wheel calibration and hit Play. Extract optional textures/ next to the binary for 2K PBR & 4× UI, and press Ctrl+G anytime in-game to compare original vs. enhanced visuals live."

[[highlights]]
  value = "Win & Linux"
  label = "Single self-updating binary"
[[highlights]]
  value = "DX12 & Vulkan"
  label = "PBR, CORTAO & HDR"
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
  comparisonTitle = "Compare lighting and depth of field"
  comparisonIntro = "Choose a scene and drag the divider, or focus it and use the arrow keys. The Supra and Skyline show what changes when you toggle graphics upgrades with Ctrl+G. Photo Mode isolates depth of field."
  comparisonNote = "Both sides of each comparison come from the native PC renderer in SDR."
  comparisons = [
    { tab = "Pit Straight", title = "Toyota Supra 2.5 GT Twin Turbo on the pit straight", before = "/media/ports/sega-gt-online/compare-supra-off.png", after = "/media/ports/sega-gt-online/compare-supra-on.png", caption = "Look at the shadows under the grandstand roof, the reflections in the Supra's rear window and the texture of the asphalt." },
    { tab = "Photo Mode", title = "2002 Ford GT Concept at Blue Steel Speedway", before = "/media/ports/sega-gt-online/compare-dof-off.png", after = "/media/ports/sega-gt-online/compare-dof-on.png", beforeLabel = "Depth of field off", afterLabel = "Depth of field on", caption = "At f/4, the black stripes on the hood stay sharp as the trackside signs fall out of focus. Only the lens blur changes. Both shots use the same camera and Aether GI." },
    { tab = "Race", title = "Nissan Skyline GT-R V-spec II (R34) at Iron City Circuit", before = "/media/ports/sega-gt-online/compare-race-off.png", after = "/media/ports/sega-gt-online/compare-race-on.png", caption = "Look for the sunset reflected on the roof and the long shadow across the track. The Skyline stayed still while the race timer and minimap advanced between captures." }
  ]
  items = [
    { name = "PBR & Clear-Coat", tag = "Default ON", desc = "Metallic clear-coat car paint, inferred PBR materials, per-pixel track lighting, dynamic headlights, and live environment IBL." },
    { name = "OEM Factory Car Paints", tag = "Default ON", desc = "All 813 paint slots across 175 cars upgraded to authentic manufacturer colors with per-paint PBR finishes (Solid Gloss, Classic Enamel, Metallic, Pearlescent, Deep Metallic, Polished Alloy) and live Car Shop paint name labels beside the color swatch." },
    { name = "Aether GI", tag = "Optional · DXR 1.1", desc = "Multi-bounce global illumination reuses light from earlier frames to carry color between surfaces. Aether GI replaces screen-space reflections with ray-traced reflections. Enable it under Graphics → Materials and lighting on Windows with Direct3D 12 and DXR 1.1." },
    { name = "Ambient occlusion & shadows", tag = "DX12 / VK", desc = "CORTAO darkens creases and contact areas independently of Aether GI and shadows. Enhanced shadows include cascaded sun shadows, a dedicated player-car shadow map, headlight shadows and contact shadows." },
    { name = "Volumetrics, HDR & Post", tag = "Optional", desc = "Sun shafts, 16-bit HDR + GT7 tone mapping, auto-exposure, bloom, curved radial wheel motion blur, optical bokeh DoF, and FidelityFX CAS." },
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
  alt = "Rear view of the gold Ford GT Concept in Photo Mode with Orbit Car, the Cinematic filter and a rule-of-thirds grid"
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
    { name = "Restored Xbox Live Content", tag = "Default ON", desc = "All 9 Xbox Live prize cars and 7 upgrade parts return to Career, with credit for past wins. Two prices looked like placeholders. The Mustang GT Concept cost just $10,000, less than your $13,000 starting cash. It now costs $49,000, and the Jaguar XKR costs $95,000." },
    { name = "Showroom Inspect & 360° Preview", tag = "Default ON", desc = "Rotate, zoom, pause turntable, hide UI, compare specs against your active car, and inspect parts in 360°." },
    { name = "Garage Sorting & Favourites", tag = "Default ON", desc = "Sort owned cars cleanly, pin favourites, and switch km/h ↔ MPH live anywhere in-game." },
    { name = "Photo-Finish Tie Bug Fix", tag = "Default ON", desc = "Fixes the retail Xbox integer 60 Hz tick bug that awarded duplicate 1st places — close finishes now resolve by continuous track progress past the line." }
  ]

[[features]]
  number = "04"
  label = "Mods & Randomizer"
  anchor = "mods"
  title = "Expanded 16-car grids, cut cars & seeded runs"
  body = "Choose bigger grids, pick your opponents, or start a seeded Career. We used comparable cars in the original dealerships to rebalance nine prices across the Xbox Live and cut car lineups."
  images = [
    { src = "/media/ports/sega-gt-online/handpick-opponents.png", alt = "Five cars selected on the Quick Battle grid with Dodge highlighted for the sixth slot", caption = "Handpick opponents — A Viper, Skyline, Corvette, Mustang and NSX are on the grid. Choose the sixth car." },
    { src = "/media/ports/sega-gt-online/unreleased-cars.png", alt = "The X badge highlighted beside Opel on the Car Maker Select screen", caption = "Unreleased cars — Find nine models under X and two more under Opel." }
  ]
  items = [
    { name = "Expanded 8–16 Car Grids", tag = "Optional Mod", desc = "Scale Official & circuit Event Races up to 16 cars with spline-following starting grids." },
    { name = "Prize Multiplier & Extra Laps", tag = "Optional Mod", desc = "Independent 1.5×–3× Career cash prize multiplier and +1 to +20 extra laps on any race." },
    { name = "Seeded Career Randomizer", tag = "Live · Seeded", desc = "Use a shared seed to shuffle dealer stock and prices, prizes, rivals, and your starter car. New careers start with the original $13,000 unless you enter another amount from $0 to $9,999,999." },
    { name = "Handpick 6-Car Grids", tag = "Optional Mod", desc = "Turns Quick Battle Single Race into a 6-car grid picker — pick every rival model, color, tune, or Garage build." },
    { name = "11 Cut Disc Cars Restored", tag = "Optional Mod", desc = "Find nine cars under Unreleased & Unfinished (X) and two at Opel. Seven had apparent placeholder prices. Their new prices range from $15,000 for the Celica Liftback to $600,000 for the A.K.I.O." },
    { name = "Unrestricted Upgrades & Cheats", tag = "Optional Mod", desc = "Lift Parts Shop class/part restrictions and toggle optional race cheats for sandbox builds." }
  ]

[[features]]
  number = "05"
  label = "Christmas Mode"
  anchor = "holiday-drive"
  title = "Holiday Drive returns to Christmas Fort Raceway"
  body = "Official Xbox Magazine Demo Disc 14 came with a Christmas version of Sega GT 2002 called Holiday Drive. Both the US and European Sega GT Online discs contain the decorated course, the Wind and Dragon liveries, and A.K.I.O.’s original selection artwork. You can race all three cars without a Career save."
  images = [
    { src = "/media/ports/sega-gt-online/holiday-drive-race.png", alt = "A blue Mustang heads toward the Christmas Fort Raceway sign between giant candy canes", caption = "Christmas Fort Raceway — Fireworks above the starting straight." },
    { src = "/media/ports/sega-gt-online/holiday-drive-akio.png", alt = "The white A.K.I.O. selected with its Ground Effect badge and thumbnail", caption = "A.K.I.O. — Its original badge and thumbnail are back in Car Select." },
    { src = "/media/ports/sega-gt-online/holiday-drive-wind.png", alt = "Ford Mustang GT390 in blue and white with sweeping graphics along the sides", caption = "Wind — Ford Mustang GT390" },
    { src = "/media/ports/sega-gt-online/holiday-drive-dragon.png", alt = "Dodge Charger R/T with orange flames sweeping across black bodywork", caption = "Dragon — Dodge Charger R/T" }
  ]
  items = [
    { name = "Christmas mode", tag = "Optional Mod", desc = "Enable Christmas mode in Mods → Cars and parts, restart and open Quick Battle → Single Race. Pick a car and choose the first course, Green Castle Pass Reverse, for the holiday circuit." }
  ]
  note = "While enabled, the liveries appear throughout the game and the three-car picker takes priority over Handpick opponents. The retail disc omits the demo music, so you’ll hear a song from the regular race soundtrack."

[[features]]
  number = "06"
  label = "Display, Camera & Audio"
  anchor = "display"
  title = "High-refresh widescreen, DLSS, live camera & 3D audio"
  body = "Run up to 12× internal resolution and 1000 FPS with modern upscalers, live driving camera tuning, crisp 4× fonts, HRTF spatial sound, and UDP System Link."
  images = [
    { src = "/media/ports/sega-gt-online/hood-camera.png", alt = "View over the Dodge Viper GTS/R hood as it follows a red rival into a right turn at 144 km/h", caption = "Hood camera — Chasing the leader in second place at Wild Country Circuit, with the pack in the rearview mirror" },
    { src = "/media/ports/sega-gt-online/race-action.png", alt = "Red Dodge Viper GTS/R passing a blue Subaru Impreza at 118 km/h on Wild Country Circuit", caption = "Widescreen chase camera — The Viper pulls alongside the Impreza on the straight at Wild Country Circuit" }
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
  number = "07"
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
  alt = "Red Ford Mustang GT reflected in the showroom floor"
  caption = "Ford Mustang GT — Clear-coat paint, Aether GI and ray-traced reflections"
[[gallery]]
  src = "/media/ports/sega-gt-online/hd-textures-showcase.png"
  alt = "Yellow 2002 Ford GT Concept on the tiled showroom floor in Car Select"
  caption = "HD Texture Pack — The Ford GT Concept in Car Select with remastered showroom and menu textures"
[[gallery]]
  src = "/media/ports/sega-gt-online/compare-race-on.png"
  alt = "Blue Nissan Skyline GT-R V-spec II (R34) on the starting straight at sunset"
  caption = "Iron City Circuit — The setting sun catches the roof of the Skyline and casts a long shadow on the asphalt"
[[gallery]]
  src = "/media/ports/sega-gt-online/radial-wheel-motion-blur.png"
  alt = "Side view of an orange 2002 Honda NSX Type S at 149 km/h on Iron City Circuit"
  caption = "Radial wheel blur — The spokes of the NSX blur in an arc while the bodywork and gauges stay sharp"
[[gallery]]
  src = "/media/ports/sega-gt-online/online-upgrade-parts.png"
  alt = "GT Spec tires selected for a Skyline GT-R in the Parts Shop, showing 76% grip and 91% stability"
  caption = "Restored online parts — Preview grip and stability before buying GT Spec tires"
[[gallery]]
  src = "/media/ports/sega-gt-online/language-greek.png"
  alt = "Official Races highlighted in the Greek SEGA GT 2002 Career menu"
  caption = "Greek localization — Official Races (Επίσημοι Αγώνες) and its description in Greek"

[[videos]]
  id = "8ikKN8Wbc_0"
  title = "Sega GT Online PC Port 4K 120FPS"
  caption = "By PC RECOMPS"

[[faq]]
  question = "How does the optional HD texture pack work?"
  answer = "It upgrades the textures you see most — 2K PBR roads, grass, curbs, showroom, garage, and tires plus 4× remastered menus, badges, and UI in hardware BC7/BC5. Extract textures/ next to the executable and Graphics → HD textures unlocks automatically."
[[faq]]
  question = "Are any original game files included?"
  answer = "No. You need your own legally owned Sega GT Online Xbox ISO. A European or American (US) disc image works on its own."
[[faq]]
  question = "How do updates work?"
  answer = "Both Windows and Linux builds check GitHub Releases on launch, verify SHA-256, update in place, and relaunch automatically."
[[faq]]
  question = "Are mods enabled by default?"
  answer = "Xbox Live prize cars and upgrade parts are on by default. Cut cars, custom grids, the randomizer and other optional gameplay mods start off. Each car group’s price changes apply only while it’s enabled. The new prices also carry through to resale and the price randomizer."
[[faq]]
  question = "What if the game crashes or I find a bug?"
  answer = "Crash dumps are saved in crashdumps/ and a built-in dialog links straight to GitHub Issues."
[[faq]]
  question = "Does multiplayer work?"
  answer = "Yes — add peer IPv4 addresses under Online > System Link peers (or use a room directory server) for up to 6 PCs over UDP port 37680."
+++

Sega GT Online for Windows & Linux: standalone native PC recompilation with Direct3D 12 & Vulkan rendering, PBR, HDR, DLSS/FSR/XeSS, frame generation, Photo Mode, Paint Studio, Parts Shop Dyno, Career Randomizer, optional HD texture pack, DualSense, wheel support, System Link, and auto-updating. [View details](/ports/sega-gt-online/).
