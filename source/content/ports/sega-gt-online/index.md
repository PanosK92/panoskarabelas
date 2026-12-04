+++
title = "Sega GT Online"
type = "native-port"
weight = 1
aliases = ["/projects/sega-gt-online/"]
date = 2026-12-02
description = "Sega GT Online for Windows & Linux: a complete standalone PC recompilation with native Direct3D 12 & Vulkan rendering, PBR, IBL, CORTAO SSAO + indirect bounce, HDR, DLSS/FSR/XeSS, frame generation, windowed/borderless/fullscreen display modes, DualSense, wheel support, System Link, auto-updater, and crash reporting."
image = "/media/ports/sega-gt-online/compare-showroom-on.png"
heroEyebrow = "PC Recompilation"
lead = "The complete Xbox game, natively recompiled for Windows & Linux."
summary = "Original Xbox game logic statically translated to C++, paired with a native Direct3D 12 & Vulkan renderer, frame generation, spatial audio, DualSense & steering wheel support, and System Link multiplayer — all in one self-updating executable for Windows and Linux."
status = "Complete"
updated = "4 December 2026"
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

[legal]
  eyebrow = "Legal notice"
  body = "This project does not include Sega GT Online, any disc image, or any original game files, artwork, or audio. It provides only standalone Windows and Linux executables — an unofficial, non-commercial tool that lets you run your own legally owned European Xbox copy on PC. Not affiliated with or endorsed by SEGA or WOW Entertainment; all original trademarks and assets belong to their respective owners."

[intro]
  eyebrow = "How it works"
  title = "Original game logic, native PC hardware"
  paragraphs = [
    "The original European Xbox executable is statically translated ahead of time into C++ and compiled into a native Windows or Linux binary. Keeping the original instructions preserves exact handling, physics, AI, rules, menus, and career progression at negligible CPU cost.",
    "Everything else runs natively on SDL3: Direct3D 12 & Vulkan rendering, PBR lighting and post-processing, spatial 3D audio, DualSense & sim-wheel input, local saves, and System Link networking. Everything ships inside one self-updating standalone binary per platform — grab it once and point it at your own European ISO."
  ]

[release]
  url = "https://github.com/PanosK92/sega_gt_online_recompilation/releases/latest"
  repo = "https://github.com/PanosK92/sega_gt_online_recompilation"
  issues = "https://github.com/PanosK92/sega_gt_online_recompilation/issues"
  hdTexturesUrl = "https://www.dropbox.com/scl/fi/ftibrjxyeoxjjx9vdenf7/sega_gt_online_hd_textures.zip?rlkey=lp341sw8mdpdwcmwkfj6cd6i8&dl=1"
  hdTexturesLabel = "Optional HD Texture Pack (112 MB)"
  buttonLabel = "Download on GitHub Releases"
  heading = "Download for Windows & Linux"
  note = "Single standalone binary per platform (sega_gt_online_windows.exe or sega_gt_online_linux) with the launcher, compiled shaders, patched SDL3, and platform runtime bundled inside."
  highlights = [
    "Windows & Linux: download sega_gt_online_windows.exe on Windows (DX12 & Vulkan, DLSS/FSR/XeSS, 2× Frame Generation) or sega_gt_online_linux on Linux (native Vulkan with full graphics upgrades).",
    "Optional HD texture pack: grab sega_gt_online_hd_textures.zip and extract textures/ next to the executable to unlock Graphics → HD textures automatically in the launcher.",
    "Self-updating: checks GitHub Releases on launch, downloads new builds with SHA-256 verification, updates in place, and relaunches automatically — grab it once.",
    "Built-in crash reporter: if anything crashes, it saves a crash report and opens a dialog to inspect the dump folder and report it on GitHub.",
    "Bugs or ideas? Open an issue anytime on GitHub Issues with your crash dump or feature suggestion."
  ]

[[setup]]
  title = "Download once"
  body = "Grab sega_gt_online_windows.exe (Windows) or sega_gt_online_linux (Linux, then chmod +x sega_gt_online_linux) from GitHub Releases and place it in any writable folder. No installer or extra DLLs needed — future updates install themselves."
[[setup]]
  title = "Select your European Xbox ISO"
  body = "Run the executable and point the launcher to your own legally owned European Sega GT Online ISO. First run validates the disc and prepares a local cache without modifying your ISO."
[[setup]]
  title = "Configure & play"
  body = "Pick your resolution, graphics upgrades, controls, or wheel calibration in the launcher and hit Play. Want sharper track surfaces and menus? Extract the optional sega_gt_online_hd_textures.zip (textures/ folder) next to the executable and Graphics → HD textures unlocks automatically. Press Ctrl+G anytime in-game to toggle all visual upgrades live."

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
  body = "Native Direct3D 12 and Vulkan replacement for Xbox Direct3D 8. Toggle individual effects in the launcher or press Ctrl+G mid-game to compare instantly against the original look."
  items = [
    { name = "Enhanced graphics (Ctrl+G)", desc = "Master live toggle comparing the enhanced renderer against untouched original visuals." },
    { name = "PBR & car paint", desc = "Inferred roughness/metalness, clear-coated car paint, per-pixel course lighting, and dynamic headlights." },
    { name = "HD texture pack (optional)", desc = "Curated bang-for-buck pack focused on the textures you see most — 2K PBR track, showroom & tire materials (albedo, tangent normal, Toksvig ORM) plus 4× remastered title screen, menus, badges & HUD. Compressed in hardware BC7/BC5 and auto-detected by the launcher when textures/ is extracted next to the executable." },
    { name = "Image-based lighting (IBL)", desc = "Live sky & environment cube-map lighting and real-time car reflection updates." },
    { name = "SSAO & indirect bounce", desc = "CORTAO screen-space ambient occlusion with one diffuse indirect light bounce (SSGI)." },
    { name = "Shadows", desc = "Cascaded sun shadow maps, dedicated player-car shadow map, headlight shadows, and screen-space contact shadows." },
    { name = "Reflections (SSR)", desc = "Live car environment reflections plus screen-space reflections of track scenery and nearby cars." },
    { name = "Volumetric sun shafts", desc = "Filtered, shadowed volumetric sunlight shafts during races." },
    { name = "HDR & GT7 tone mapping", desc = "16-bit linear HDR rendering & Windows HDR output, Gran Turismo 7 highlight roll-off curve, and percentile auto-exposure." },
    { name = "Bloom & motion blur", desc = "Multiscale glow on headlights/highlights plus depth-aware camera/car motion blur and curved radial wheel motion blur around each spinning wheel's 3D hub (keeping tires, fenders, calipers, and HUD sharp)." },
    { name = "Depth of field", desc = "5-pass linear-HDR optical circular bokeh DoF across the whole game, automatically focused on your car with a wide focal range, halo-free car silhouettes, and a live graphics toggle." },
    { name = "Sharpening & filtering", desc = "AMD FidelityFX CAS sharpening, 16× anisotropic filtering on 3D surfaces, and smooth UI filtering." }
  ]
  comparisons = [
    { title = "Car showroom — true paint color, clear-coat PBR & IBL", before = "/media/ports/sega-gt-online/compare-showroom-off.png", after = "/media/ports/sega-gt-online/compare-showroom-on.png", caption = "Mitsubishi Lancer Evolution VI in the showroom (Ctrl+G off vs on): look at the selected violet-blue swatch on the left — the original renderer washes the car out into dull slate-teal, while our PBR renderer restores its true intended metallic paint color alongside clear-coat highlights, live IBL, CORTAO ambient occlusion with indirect bounce, and grounded floor reflections." },
    { title = "Starting grid — volumetric sun shafts, cascaded shadows & GT7 tone mapping", before = "/media/ports/sega-gt-online/compare-race-off.png", after = "/media/ports/sega-gt-online/compare-race-on.png", caption = "Toyota Celica 1600GT on the starting grid (Ctrl+G off vs on): volumetric sunset sun shafts, full-track cascaded sun shadows, PBR car paint & chrome reflections, and GT7 highlight roll-off." },
    { title = "Depth of field — optical circular bokeh", before = "/media/ports/sega-gt-online/compare-dof-off.png", after = "/media/ports/sega-gt-online/compare-dof-on.png", beforeLabel = "Original", afterLabel = "Optical bokeh DoF", caption = "Buffalo Hill (depth of field off vs on): 5-pass linear-HDR thin-lens circular bokeh focused on your car across the whole game, with a wide focal range that keeps the cars and surrounding track tack-sharp while smoothly defocusing foreground edges and distant scenery with zero silhouette halos." }
  ]
  comparisonEyebrow = "Before & After"
  comparisonTitle = "Compare with Ctrl+G"
  comparisonIntro = "Drag the divider (or use arrow keys when focused) to compare original Xbox visuals against the enhanced PC renderer."
  comparisonNote = "Still SDR captures cannot show 16-bit HDR headroom or motion blur in motion."

[[features]]
  number = "02"
  label = "Display & Audio"
  title = "Display modes, upscaling, frame generation & 3D sound"
  items = [
    { name = "Graphics API", desc = "Direct3D 12 (default) or Vulkan." },
    { name = "Display modes", desc = "Windowed, Borderless Windowed, and Fullscreen — switchable live in the launcher or toggled anytime with Alt+Enter." },
    { name = "Render & mirror scale", desc = "Scale 3D rendering up to 12× (7680×5760) plus independent 1×–8× rear-view mirror scaling." },
    { name = "Upscalers", desc = "NVIDIA DLSS / DLAA, AMD FSR, and Intel XeSS on Direct3D 12 (Quality–Ultra Performance / Native)." },
    { name = "Frame generation", desc = "Vendor-agnostic 2× FPS doubling on Direct3D 12 across NVIDIA, AMD, and Intel GPUs with HUD-less separation." },
    { name = "Aspect ratio", desc = "4:3 original, 16:9 widescreen, and 21:9 ultrawide with automatic HUD and menu anchoring." },
    { name = "Frame rate & V-Sync", desc = "Global limit from 30 to 1000 FPS (or 0 = uncapped) with live V-Sync; simulation stays locked at 60 Hz." },
    { name = "HD fonts", desc = "4× traced and re-rasterized bitmap UI fonts for crisp high-DPI text." },
    { name = "Spatial 3D audio", desc = "Native SDL3 audio mixer with HRTF 3D spatialization and Xbox custom soundtrack (MUSIC / ST.DB) support." }
  ]

[[features]]
  number = "03"
  label = "Controls"
  anchor = "input"
  title = "DualSense, steering wheels & modern layouts"
  items = [
    { name = "Modern controls", desc = "Gran Turismo 7-style gamepad layout (RT gas, LT brake/auto-reverse, quick camera & shifting) or classic Xbox layout." },
    { name = "PS5 DualSense", desc = "Adaptive trigger throttle/brake resistance, grip-loss trigger pulses, enhanced haptics, and PlayStation glass button icons." },
    { name = "Steering wheel & sim rig", desc = "Built-in calibration for wheels, separate USB pedals, clutch, analog handbrake, paddles, and H-pattern shifters across mixed USB devices." },
    { name = "Force feedback & tuning", desc = "Wheel force feedback driven by Xbox motor commands, adjustable gain, deadzone, linearity, and full wheel menu navigation." },
    { name = "Keyboard & gamepads", desc = "Standard XInput/DirectInput controllers and keyboard work out of the box." }
  ]

[[features]]
  number = "04"
  label = "Game, Online & QoL"
  title = "Every mode, unreleased cars & quality of life"
  items = [
    { name = "Complete game", desc = "Full SEGA GT 2002 career (38 Official Events, 5 licenses, 29 makers, 148 showroom cars, My Garage, ending), Quick Battle (1–4P split-screen & Watch), Chronicle (66 stages), Gathering (30 challenges), Time Attack with ghosts, and Replay Studio." },
    { name = "9 Xbox Live prize cars", desc = "The 9 cars originally locked behind discontinued Xbox Live competitions (Mustang GT Coupe Concept, Corvette C1, '69 Camaro Z28, Silvia Spec.R S15, Lancer Evo VIII GSR, Alfa Romeo 156 GTA, Mercedes-Benz SSK, Jaguar XKR, and Firebird Trans Am Ram Air) are now purchasable inside their original retail manufacturers by default (toggleable live in the launcher)." },
    { name = "Online upgrade parts", desc = "Enabled by default (live toggle): rebalances all 7 discontinued Xbox Live upgrade parts alongside the 12 classic Career unlocks across First & Second Season Official Races (with retroactive unlocks for existing saves), replaces placeholder Custom1/Custom2 and Engrish labels with clear motorsport names (GT Spec, Works Spec, Circuit Spec, Stage 1–4, Close-Ratio/Long-Ratio), and rewrites part descriptions." },
    { name = "11 unreleased cars", desc = "Optional toggle unlocking 11 cut cars in the shop (press U / X / Square on the manufacturer list to browse Unreleased & unfinished)." },
    { name = "Handpick opponents", desc = "Optional Gameplay toggle (off by default) turning Quick Battle Single Race into a 6-car grid picker — choose every AI opponent's model, paint color, Light Tuned setup, or Career Garage build with full tuning & cosmetics while driving Car 1 with AT/MT." },
    { name = "Cameras", desc = "Chassis-mounted hood camera added to the camera cycle plus smooth 360° right-stick exterior orbit." },
    { name = "Showroom & garage", desc = "Car shop turntable, pause/rotate/zoom/hide-UI inspect controls, stock spec comparison, 360° goods previews, garage sorting & favourites, and idle UI auto-hide." },
    { name = "Race & career QoL", desc = "Live km/h ↔ MPH speedometer toggle (using the disc's original mph HUD sprite), quick race retry from results, adjustable AI difficulty (Auto or 1–5), Skip Intro, 3-slot rotating save backups, Sega GT 2002 save import, and optional developer race cheats." },
    { name = "System Link multiplayer", desc = "UDP multiplayer (port 37680) for up to 6 PCs over LAN, direct IPv4 peers, or an optional room directory server." },
    { name = "Languages", desc = "All 6 original European languages plus Greek localization." }
  ]

[[features]]
  number = "05"
  label = "Original Bug Fixes"
  anchor = "bug-fixes"
  title = "Patching bugs from the original Xbox release"
  body = "Alongside graphics and quality-of-life upgrades, the recompilation patches bugs present in the original retail Xbox game while preserving authentic physics and rules."
  items = [
    { name = "Same-frame photo-finish ties", desc = "On original Xbox hardware, finish order was ranked solely by integer 60 Hz frame ticks, awarding duplicate 1st places (and skipping 2nd) when two cars crossed the finish line on the same 1/60 s frame. Same-frame finishes are now broken by each car's exact floating-point track progress past the finish line." }
  ]

[[features]]
  number = "06"
  label = "Platforms"
  anchor = "platforms"
  title = "Windows & Linux"
  items = [
    { name = "Windows (x64)", icon = "windows", desc = "sega_gt_online_windows.exe" },
    { name = "Linux (x64)", icon = "linux", desc = "sega_gt_online_linux" }
  ]

[[gallery]]
  src = "/media/ports/sega-gt-online/hood-camera.png"
  alt = "New chassis-mounted hood camera showing cascaded overpass shadows, volumetric sun shafts, and high-res rear-view mirror"
  caption = "New Hood Camera — Chassis-mounted hood view added to the camera cycle, with cascaded bridge/tree shadows, volumetric sun shafts, and scaled rear-view mirror"
[[gallery]]
  src = "/media/ports/sega-gt-online/radial-wheel-motion-blur.png"
  alt = "Toyota Celica 1600GT in motion showing depth-aware motion blur with curved radial blur on both spinning wheels"
  caption = "Motion Blur (Even Radial for Wheels) — Depth-aware camera and object motion blur with curved radial sampling around each spinning wheel's 3D hub, keeping tires, fenders, calipers, and HUD sharp"
[[gallery]]
  src = "/media/ports/sega-gt-online/compare-race-on.png"
  alt = "Toyota Celica 1600GT on the golden-hour starting grid with volumetric sunlight, cascaded shadows, and PBR lighting"
  caption = "Enhanced Race Lighting — Volumetric sun shafts, cascaded shadows, PBR materials, and GT7 tone mapping at 16:9 widescreen"
[[gallery]]
  src = "/media/ports/sega-gt-online/handpick-opponents.png"
  alt = "6-car grid picker in Quick Battle Single Race allowing handpicked opponent cars, paint colors, Light Tuned setups, and Career Garage builds"
  caption = "Handpick Single Race Opponents — Optional Gameplay toggle (off by default) letting you pick all 5 AI opponent cars, paint colors, Light Tuned setups, or tuned Career Garage builds in Quick Battle Single Race"
[[gallery]]
  src = "/media/ports/sega-gt-online/online-upgrade-parts.png"
  alt = "Parts Shop showing newly renamed and unlocked upgrades alongside classic tiers"
  caption = "Online Upgrade Parts & Rebalanced Career — Enabled by default: integrates all 7 Xbox Live upgrade parts progressively across SEGA GT 2002 Official Races with retroactive unlocks, clearer motorsport tier names (GT Spec, Works Spec, Circuit Spec, Stage 1–4), and rewritten descriptions"
[[gallery]]
  src = "/media/ports/sega-gt-online/unreleased-cars.png"
  alt = "Unreleased & Unfinished maker icon unlocking 11 cut original car models in Car Maker Select"
  caption = "11 Unreleased Cars Restored — Optional Unreleased & Unfinished manufacturer unlocking 11 cut original models left on the Xbox disc"
[[gallery]]
  src = "/media/ports/sega-gt-online/language-greek.png"
  alt = "Full Greek localization and 4x HD fonts in the SEGA GT 2002 career menu"
  caption = "Greek Localization & 4× HD Fonts — Full Greek language translation added alongside all 6 original European languages, rendered with crisp 4× re-rasterized UI fonts"

[[faq]]
  question = "How does the optional HD texture pack work?"
  answer = "Instead of bloating the download with thousands of low-impact textures, the pack takes a curated bang-for-buck approach — upgrading the textures you see constantly (2K PBR track asphalt, curbs, grass, showroom floors/walls, shared car tires, plus 4× remastered title screen, menus, badges, and UI) in hardware BC7/BC5 DDS. Extract the textures/ folder next to the executable and the launcher automatically detects and enables Graphics → HD textures (otherwise it stays greyed out)."
[[faq]]
  question = "Are any original game files included?"
  answer = "No. You must supply your own legally owned European Sega GT Online Xbox ISO. Zero copyrighted game assets are distributed."
[[faq]]
  question = "How do updates work?"
  answer = "Both Windows and Linux binaries are self-updating. On launch they check GitHub Releases, prompt if a newer version is available, download and SHA-256 verify the matching build, replace the binary in place, and relaunch automatically."
[[faq]]
  question = "What if the game crashes or I find a bug?"
  answer = "If it crashes, a crash dialog lets you open the crash dump folder and jump straight to GitHub Issues. Attach the dump/report files — or open an issue anytime for bugs and feature suggestions."
[[faq]]
  question = "Does multiplayer work?"
  answer = "Yes. Add peer IPv4 addresses under Online > System Link peers in the launcher (or point to a room directory server) to race up to 6 PCs over UDP port 37680."
+++

Sega GT Online for Windows & Linux: a complete standalone PC recompilation with native Direct3D 12 & Vulkan rendering, PBR, IBL, CORTAO SSAO + indirect bounce, HDR, DLSS/FSR/XeSS, frame generation, windowed/borderless/fullscreen display modes, DualSense, steering wheel support, System Link multiplayer, and in-app auto-updating. [View details](/ports/sega-gt-online/).
