+++
title = "Sega GT Online"
type = "native-port"
weight = 1
aliases = ["/projects/sega-gt-online/"]
date = 2026-12-02
description = "Sega GT Online for Windows & Linux: standalone native PC recompilation with Direct3D 12 & Vulkan rendering, PBR, HDR, DLSS/FSR/XeSS, frame generation, optional HD texture pack, DualSense, wheel support, and System Link."
image = "/media/ports/sega-gt-online/compare-showroom-on.png"
heroEyebrow = "PC Recompilation"
lead = "The complete Xbox game, natively recompiled for Windows & Linux."
summary = "Original Xbox game logic statically recompiled into C++, paired with a native Direct3D 12 & Vulkan renderer, frame generation, spatial audio, DualSense & wheel support, and System Link — all in one self-updating executable."
status = "Complete"
updated = "6 December 2026"
platform = "Windows & Linux"
origin = "Xbox"
originalPublisher = "SEGA"
heroLines = ["SEGA GT", "ONLINE"]
identity = "sega-gt"
rendererLabel = "Direct3D 12 / Vulkan"
hero = "/media/ports/sega-gt-online/compare-showroom-on.png"
heroAlt = "Mitsubishi Lancer Evolution VI in the Sega GT Online showroom running natively on PC"
cardTags = ["Windows & Linux", "DX12 / Vulkan", "HDR & DLSS", "Self-Updating"]
releaseEyebrow = "Download & Updates"
readyTitle = "Download for Windows & Linux"
setupHeading = "How to run it"
requirements = "Windows 10/11 (x64, DX12/Vulkan) or Linux (x64, Vulkan) · Your own legally owned European Xbox ISO required"
faqEyebrow = "Questions"
comparisonNav = "Before / After"
galleryLead = "Captured directly from the native PC build."
videosLead = "Gameplay and showcase videos from the community."

[legal]
  eyebrow = "Legal notice"
  body = "This project does not include Sega GT Online, any disc image, or any original game assets. It provides only standalone Windows and Linux executables to run your own legally owned European Xbox copy on PC. Not affiliated with SEGA or WOW Entertainment."

[intro]
  eyebrow = "How it works"
  title = "Original game logic, native PC hardware"
  paragraphs = [
    "The original European Xbox executable is statically translated into C++ and compiled natively for Windows and Linux, keeping exact physics, AI, rules, menus, and career progression.",
    "Everything else runs natively on SDL3: Direct3D 12 & Vulkan rendering, modern lighting and post-processing, HRTF 3D audio, DualSense & wheel input, local saves, and System Link. Everything ships in one self-updating binary — point it at your own European ISO and play."
  ]

[release]
  url = "https://github.com/PanosK92/sega_gt_online_recompilation/releases/latest"
  repo = "https://github.com/PanosK92/sega_gt_online_recompilation"
  issues = "https://github.com/PanosK92/sega_gt_online_recompilation/issues"
  hdTexturesUrl = "https://www.dropbox.com/scl/fi/ftibrjxyeoxjjx9vdenf7/sega_gt_online_hd_textures.zip?rlkey=lp341sw8mdpdwcmwkfj6cd6i8&dl=1"
  hdTexturesLabel = "Optional HD Texture Pack (775 MB)"
  buttonLabel = "Download on GitHub Releases"
  heading = "Download for Windows & Linux"
  note = "Single standalone binary per platform (sega_gt_online_windows.exe or sega_gt_online_linux) with launcher, shaders, patched SDL3, and runtime libraries bundled inside."
  highlights = [
    "Windows & Linux: DX12 & Vulkan on Windows (with DLSS/FSR/XeSS and 2× Frame Generation), native Vulkan on Linux.",
    "Optional HD texture pack: extract textures/ from sega_gt_online_hd_textures.zip next to the executable to unlock Graphics → HD textures automatically.",
    "Self-updating: checks GitHub Releases on launch, verifies SHA-256, updates in place, and relaunches automatically.",
    "Built-in crash reporter: saves dumps in crashdumps/ with a one-click dialog to report issues on GitHub."
  ]

[[setup]]
  title = "Download once"
  body = "Grab sega_gt_online_windows.exe (Windows) or sega_gt_online_linux (Linux, chmod +x) from GitHub Releases and drop it in any writable folder."
[[setup]]
  title = "Select your European Xbox ISO"
  body = "Launch the app and select your own legally owned European Sega GT Online ISO. Your ISO is never modified."
[[setup]]
  title = "Configure & play"
  body = "Adjust graphics, camera & FOV, controls, or wheel calibration and hit Play. For HD textures, extract textures/ next to the executable to unlock Graphics → HD textures. Press Ctrl+G anytime in-game to toggle visual upgrades live."

[[highlights]]
  value = "Win / Linux"
  label = "Standalone & self-updating"
[[highlights]]
  value = "DX12 / VK"
  label = "PBR, IBL, SSGI & HDR"
[[highlights]]
  value = "Up to 12×"
  label = "Render scale + DLSS/FSR/XeSS"
[[highlights]]
  value = "1000 FPS"
  label = "Unlocked rendering, 60 Hz logic"

[[features]]
  number = "01"
  label = "Graphics"
  title = "Modern renderer, every effect optional"
  body = "Native Direct3D 12 and Vulkan replacement for Xbox Direct3D 8. Toggle individual effects in the launcher or press Ctrl+G mid-game."
  items = [
    { name = "Enhanced graphics (Ctrl+G)", desc = "Live toggle comparing enhanced visuals against the untouched original look." },
    { name = "PBR & lighting", desc = "Clear-coat car paint, inferred PBR materials, per-pixel track lighting, dynamic headlights, and live IBL." },
    { name = "AO & indirect bounce", desc = "CORTAO ambient occlusion with one diffuse indirect light bounce (SSGI)." },
    { name = "Shadows & SSR", desc = "Cascaded sun shadows, player-car shadow map, headlight shadows, contact shadows, and screen-space reflections." },
    { name = "Post-processing", desc = "Volumetric sun shafts, 16-bit HDR + GT7 tone mapping, auto-exposure, bloom, radial wheel motion blur, optical bokeh DoF, and FidelityFX CAS." },
    { name = "Filtering", desc = "16× anisotropic filtering on 3D surfaces and smooth UI filtering." }
  ]
  comparisons = [
    { title = "Car showroom — PBR paint & reflections", before = "/media/ports/sega-gt-online/compare-showroom-off.png", after = "/media/ports/sega-gt-online/compare-showroom-on.png", caption = "Mitsubishi Lancer Evolution VI (Ctrl+G off vs on): restores true metallic paint color with clear-coat PBR, live IBL, CORTAO ambient occlusion, and grounded floor reflections." },
    { title = "In-game — sun shafts, shadows & tone mapping", before = "/media/ports/sega-gt-online/compare-race-off.png", after = "/media/ports/sega-gt-online/compare-race-on.png", caption = "Toyota Celica 1600GT (Ctrl+G off vs on): volumetric sun shafts, cascaded track and car shadows, PBR materials, and GT7 tone mapping." },
    { title = "Depth of field", before = "/media/ports/sega-gt-online/compare-dof-off.png", after = "/media/ports/sega-gt-online/compare-dof-on.png", beforeLabel = "Original", afterLabel = "Depth of field", caption = "Buffalo Hill (off vs on): linear-HDR circular bokeh focused on your car, keeping nearby cars and track sharp while softly blurring the background." }
  ]
  comparisonEyebrow = "Before & After"
  comparisonTitle = "Compare with Ctrl+G"
  comparisonIntro = "Drag the divider (or use arrow keys when focused) to compare original Xbox visuals against the enhanced PC renderer."
  comparisonNote = "Still SDR captures cannot show 16-bit HDR headroom or motion blur in motion."

[[features]]
  number = "02"
  label = "HD Texture Pack"
  anchor = "hd-textures"
  title = "Optional 2K PBR surfaces & 4× UI"
  body = "Curated optional download upgrading the textures you see most — rebuilt with full PBR maps for 3D surfaces and 4× remastered UI artwork, compressed in hardware BC7/BC5."
  image = "/media/ports/sega-gt-online/hd-textures-showcase.png"
  alt = "Remastered 4x UI panels, logos, and license badges from the optional HD texture pack"
  items = [
    { name = "2K PBR 3D surfaces", desc = "Roads, curbs, grass, gravel, snow, showroom, garage, and shared car tires rebuilt with albedo, tangent normal, and roughness/metalness (ORM) maps." },
    { name = "4× remastered UI", desc = "Title screen, menus, buttons, license badges, logos, and HUD panels upscaled cleanly for high-DPI displays." },
    { name = "Auto-detected", desc = "Extract textures/ from sega_gt_online_hd_textures.zip next to the executable and Graphics → HD textures unlocks automatically." }
  ]

[[features]]
  number = "03"
  label = "Photo Mode"
  anchor = "photo-mode"
  title = "Freeze any 3D scene & shoot lossless stills"
  body = "Press P on keyboard or L3+R3 on controller anytime in a race, replay, showroom, or garage to freeze the 3D scene and audio, hide the game HUD, and compose shots with real-time optics and color grading."
  image = "/media/ports/sega-gt-online/photo-mode.png"
  alt = "Photo Mode in Sega GT Online showing Orbit Car framing, Rule of Thirds grid, and real-time color grading controls"
  items = [
    { name = "Free Cam & Orbit Car", desc = "Smooth 6-DoF Free Cam (WASD / mouse drag / sticks) or car-locked Orbit mode (C / Triangle), with adjustable focal length (18°–90°), camera roll (±45°), and move speed." },
    { name = "Optical depth of field", desc = "Auto-focus on the car, manual focus distance (0.5–150 m), f/1.4–f/16 aperture, and bokeh intensity using the linear-HDR circular bokeh pass." },
    { name = "Real-time color grading", desc = "6 filter presets (Cinematic, Warm Sunset, Cool Drift, Classic Film, B&W Noir, Vintage 2002) plus EV exposure, contrast, saturation, temperature, optical vignette, and film grain." },
    { name = "Framing & lossless PNGs", desc = "Rule of Thirds, Golden Ratio, and Crosshair grids, optional 2.39:1 / 16:9 letterbox, hide-UI preview (H), and clean HUD-less PNG captures saved to cache/userdata/photos/." }
  ]

[[features]]
  number = "04"
  label = "Display & Audio"
  title = "Upscaling, frame generation & 3D sound"
  items = [
    { name = "Graphics API & display", desc = "Direct3D 12 (default) or Vulkan; Windowed, Borderless, or Fullscreen (Alt+Enter)." },
    { name = "Scale & upscaling", desc = "Up to 12× render scale (7680×5760), 1×–8× mirror scale, DLSS/DLAA, FSR, XeSS, and 2× Frame Generation (DX12)." },
    { name = "Aspect & frame rate", desc = "4:3, 16:9, or 21:9 with auto-anchored HUD; 30–1000 FPS cap (or uncapped) while physics stay at 60 Hz." },
    { name = "Fonts & audio", desc = "4× re-rasterized HD bitmap fonts, HRTF 3D spatial audio, and Xbox custom soundtrack (MUSIC / ST.DB) support." }
  ]

[[features]]
  number = "05"
  label = "Controls"
  anchor = "input"
  title = "DualSense, steering wheels & modern layouts"
  items = [
    { name = "Modern & classic layouts", desc = "GT7-style triggers and shifting or classic Xbox controls." },
    { name = "PS5 DualSense", desc = "Adaptive trigger resistance, grip-loss pulses, enhanced haptics, and PlayStation prompts." },
    { name = "Steering wheels & rigs", desc = "Built-in calibration for wheels, USB pedals, clutch, handbrake, paddles, H-shifters, and force feedback." }
  ]

[[features]]
  number = "06"
  label = "Game, Online & QoL"
  title = "Every mode, restored content & quality of life"
  items = [
    { name = "Complete game", desc = "SEGA GT 2002 career, Quick Battle (1–4P split-screen & Watch), Chronicle, Gathering, Time Attack, and Replay Studio." },
    { name = "Restored Xbox Live content", desc = "All 9 Xbox Live prize cars and 7 online upgrade parts integrated into Career by default (both toggleable)." },
    { name = "Mods (optional, default off)", desc = "Custom Car Paint & Finish Studio in the Garage (K / X / Square: live HSV color, 12 swatches, 7 PBR finishes from Gloss & Pearlescent to Satin/Matte/Chrome, $1,500 per respray, free factory restore), expanded Career grids (8–16 cars on Official & circuit Event Races with spline-following starting grids), independent Career cash prize multiplier (1.5×–3×), extra race laps (+1 to +20), Quick Battle 6-car opponent picker, 11 cut disc cars (Unreleased & Unfinished maker), unrestricted Parts Shop upgrades, and race cheats." },
    { name = "Career randomizer (live, seeded)", desc = "All cars buyable in Car Shop, shuffled car prices with Day-1 starter protection, randomized Career prize cars (Shuffle or Any car), randomized Career AI rivals (Class-matched or Any car), random New Career starter car (Starter tier <= $20k or Any car), and custom New Career starting cash ($13,000 to $1,000,000) driven by a shared seed." },
    { name = "Camera & FOV (live)", desc = "Adjustable driving FOV (40°–85°), dynamic speed FOV (+0°–15°), chase camera distance (-2.0 m to +3.0 m), height (-0.4 m to +1.2 m), yaw stiffness (original loose to rigid), look-to-apex (0°–15°), hood camera, and 360° right-stick orbit." },
    { name = "Showroom & garage", desc = "Showroom inspect/zoom/hide-UI, stock spec comparison, 360° parts preview, live Parts Shop torque-curve dyno & chassis stat card (comparing current vs. preview RPM curves, grip, braking, suspension stiffness/ride height, and GT/Works Spec trade-offs), and garage sorting & favourites." },
    { name = "QoL & multiplayer", desc = "Live km/h ↔ MPH toggle, quick retry, AI difficulty, Skip Intro, rotating save backups, Sega GT 2002 save import, UDP System Link (up to 6 PCs, port 37680), and 7 languages (6 original + Greek)." }
  ]

[[features]]
  number = "07"
  label = "Original Bug Fixes"
  anchor = "bug-fixes"
  title = "Fixing retail Xbox bugs"
  items = [
    { name = "Same-frame photo-finish ties", desc = "Original Xbox ranked finishers by integer 60 Hz ticks, awarding duplicate 1st places on same-frame finishes. Ties are now resolved by continuous track progress past the line." }
  ]

[[features]]
  number = "08"
  label = "Platforms"
  anchor = "platforms"
  title = "Windows & Linux"
  items = [
    { name = "Windows (x64)", icon = "windows", desc = "sega_gt_online_windows.exe" },
    { name = "Linux (x64)", icon = "linux", desc = "sega_gt_online_linux" }
  ]

[[gallery]]
  src = "/media/ports/sega-gt-online/photo-mode.png"
  alt = "Photo Mode in Sega GT Online showing Orbit Car framing, Rule of Thirds grid, and real-time color grading controls"
  caption = "Photo Mode — Freeze any 3D scene with Free Cam / Orbit Car, thin-lens bokeh DoF, real-time color grading, and lossless PNG export"
[[gallery]]
  src = "/media/ports/sega-gt-online/hood-camera.png"
  alt = "Chassis-mounted hood camera with shadows, sun shafts, and high-res mirror"
  caption = "Hood Camera & High-Res Mirror — Chassis-mounted view with cascaded shadows, sun shafts, and scaled mirror"
[[gallery]]
  src = "/media/ports/sega-gt-online/radial-wheel-motion-blur.png"
  alt = "Toyota Celica 1600GT in motion with curved radial wheel motion blur"
  caption = "Motion Blur & Spinning Wheels — Depth-aware blur with curved radial blur on spinning wheel spokes"
[[gallery]]
  src = "/media/ports/sega-gt-online/compare-race-on.png"
  alt = "Toyota Celica 1600GT in-game with volumetric sunlight, shadows, and PBR lighting"
  caption = "In-Game Lighting — Sun shafts, cascaded shadows, PBR materials, and GT7 tone mapping in 16:9"
[[gallery]]
  src = "/media/ports/sega-gt-online/handpick-opponents.png"
  alt = "6-car grid picker in Quick Battle Single Race"
  caption = "Handpick Opponents — Pick all 5 AI cars, paint colors, Light Tuned setups, or Career Garage builds"
[[gallery]]
  src = "/media/ports/sega-gt-online/online-upgrade-parts.png"
  alt = "Parts Shop showing restored online upgrades and cleaned-up tier names"
  caption = "Restored Online Parts — All 7 Xbox Live parts integrated across Career with clean motorsport tier names"
[[gallery]]
  src = "/media/ports/sega-gt-online/unreleased-cars.png"
  alt = "11 cut original car models in Car Maker Select"
  caption = "11 Cut Cars Restored — Optional Unreleased & Unfinished maker unlocking cut disc models"
[[gallery]]
  src = "/media/ports/sega-gt-online/language-greek.png"
  alt = "Greek localization and 4x HD fonts in SEGA GT 2002 career menu"
  caption = "Greek Localization & 4× HD Fonts — Full Greek translation alongside the 6 original languages"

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
  question = "What if the game crashes or I find a bug?"
  answer = "Crash dumps are saved in crashdumps/ and a dialog links straight to GitHub Issues."
[[faq]]
  question = "Does multiplayer work?"
  answer = "Yes — add peer IPv4 addresses under Online > System Link peers (or use a room directory server) for up to 6 PCs over UDP port 37680."
+++

Sega GT Online for Windows & Linux: standalone native PC recompilation with Direct3D 12 & Vulkan rendering, PBR, HDR, DLSS/FSR/XeSS, frame generation, optional HD texture pack, DualSense, wheel support, System Link, and auto-updating. [View details](/ports/sega-gt-online/).
