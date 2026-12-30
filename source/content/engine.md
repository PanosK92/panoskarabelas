+++
title = "Spartan Engine"
type = "engine"
description = "Spartan Engine: open-source C++ game engine developed solo over 12 years. Streams a 33 × 25 km island with 11M+ foliage instances at 200+ km/h, real-time path-traced GI, hardware ray tracing, and 1,000 Hz vehicle physics."
image = "/media/engine/showcase_ferrari.jpg"

[hero]
  lead = "Open-source C++ game engine developed solo over 12 years. Streams a 33 × 25 km island with 11M+ instanced trees, undergrowth, and rocks at 200+ km/h without traversal stutters, with real-time path tracing, GPU-driven virtualized geometry, and 1,000 Hz vehicle physics."

[live]
  title = "WebGPU demo"
  lead = "Drag across the portrait to guide the eyes and head. Release to bring the gaze back to the camera. Press H to hide or show the controls."
  src = "/engine/live/"
  poster = "/media/engine/showcase_human_close.jpg"
  alt = "Close-up of the Human example rendered in Spartan Engine"
  caption = "Spartan Engine in WebAssembly · About 80 MB on first load"
  fallback = "WebGPU is not available in this browser; showing a screenshot instead. Open this page in a recent Chrome, Edge, or Safari to run it live."

[[stats]]
  value = "live-stars"
  label = "GitHub stars"

[[stats]]
  value = "600+"
  label = "Discord members"

[[stats]]
  value = "272"
  label = "Forks"

[[stats]]
  value = "Free"
  label = "Up to $1M revenue"

[principle]
  title = "GPU-driven open worlds"
  body = "Spartan moves scene management onto the GPU using persistent bindless buffers, virtualized geometry, Hi-Z occlusion culling, and asynchronous streaming. This keeps large open worlds at 60+ FPS even at high vehicle speeds, using real-time dynamic lighting instead of baked data."

[[groups]]
  name = "Streaming & scale"
  items = [
    "33 × 25 km worlds streamed at 200+ km/h with zero hitching",
    "11M+ instanced trees, scrub and rocks (7.5M+ full-3D trees)",
  ]

[[groups]]
  name = "Rendering pipeline"
  items = [
    "Virtualized geometry with GPU meshlet & Hi-Z culling",
    "Bindless zero-binding draw path, one indirect draw per pass",
  ]

[[groups]]
  name = "Lighting"
  items = [
    "ReSTIR path-traced global illumination (no probes or lightmaps)",
    "Hardware RT reflections & shadows, volumetric clouds & FFT ocean",
  ]

[[groups]]
  name = "Simulation & tools"
  items = [
    "1,000 Hz PhysX simulation, brush and Pacejka tires & live traffic",
    "Editor, Lua 5.4 + visual scripting, game builder, WebGPU & Steam",
  ]

[[usedby]]
  name = "Godot Engine"
  note = "Uses Spartan's temporal anti-aliasing resolve."
  url = "https://github.com/godotengine/godot/blob/37d51d2cb7f6e47bef8329887e9e1740a914dc4e/servers/rendering/renderer_rd/shaders/effects/taa_resolve.glsl#L2"

[[usedby]]
  name = "S.T.A.L.K.E.R. Anomaly"
  note = "Rendering addon based on Spartan's source code."
  url = "https://www.moddb.com/mods/stalker-anomaly/addons/screen-space-shaders"

[[usedby]]
  name = "Programming book (Jesse Guerrero)"
  note = "Features Spartan's code and community."
  url = "https://www.amazon.com/dp/B0CXG1CMNK"

[[usedby]]
  name = "University of Thessaly"
  note = "Started here as a university thesis and portfolio project."
  url = "https://en.wikipedia.org/wiki/University_of_Thessaly"

[[galleries]]
  id = "racing-game"
  title = "I’m building a game with Spartan"
  lead = "It’s an open-world racing game set on the Greek island of Zakynthos. The island used to ship with Spartan and is now part of a separate, private project."

[[galleries.images]]
  src = "/media/engine/showcase_island_drive.jpg"
  alt = "Chase view of an orange Ferrari rounding a bend in the Zakynthos countryside"
  caption = "Chase camera in the Zakynthos countryside"

[[galleries.images]]
  src = "/media/engine/showcase_island_cockpit.jpg"
  alt = "View from the Ferrari’s cockpit down a sunlit street in Zakynthos"
  caption = "Cockpit view in town"

[[galleries]]
  id = "sample-worlds"
  title = "Sample worlds"
  lead = "Included scenes covering open-world streaming, path-traced interiors, vehicles, procedural rooms, and GPU particles."

[[galleries.images]]
  src = "/media/engine/showcase_ferrari.jpg"
  alt = "Ferrari LaFerrari on a mirror-black turntable inside the Maranello Atelier showroom, with ray-traced reflections and architectural lighting"
  caption = "ferrari_showroom — LaFerrari on a reflective turntable with ray-traced reflections"

[[galleries.images]]
  src = "/media/engine/showcase_ferrari_close.jpg"
  alt = "Close-up of the LaFerrari's hood, headlight and metallic clearcoat reflecting the showroom lights"
  caption = "car paint — layered clearcoat with ray-traced reflections"

[[galleries.images]]
  src = "/media/engine/showcase_liminal.jpg"
  alt = "Yellow-papered liminal office rooms under a fluorescent ceiling panel"
  caption = "liminal_space — procedural rooms, path-traced bounce light"

[[galleries.images]]
  src = "/media/engine/showcase_sponza.jpg"
  alt = "The Sponza atrium with curtains and ivy, lit by path-traced global illumination"
  caption = "sponza — Sponza atrium with path-traced global illumination"

[[galleries.images]]
  src = "/media/engine/world_dreamcore.jpg"
  alt = "Surreal red-tiled arches, floating planets and glowing portals over a reflective floor at dusk"
  caption = "dreamcore — reflective floor, emissive portals, and geometric arches"

[[galleries.images]]
  src = "/media/engine/world_roads.jpg"
  alt = "Spline-authored asphalt roads curving across grassy terrain with vehicles under a cloudy sky"
  caption = "roads — procedural spline road networks and traffic"

[[galleries.images]]
  src = "/media/engine/world_particles.jpg"
  alt = "GPU particle systems showing fire, smoke, steam, sparks, embers, magic, snow and a waterfall at dusk"
  caption = "particles — fire, smoke, sparks, snow and fluid splashes on the GPU"
+++

## Background

I started Spartan Engine to build a portfolio strong enough to get hired at a game studio abroad. I worked 100-hour weeks for a year to get it to a presentable state, got the job, and kept developing it.

Twelve years later it is still the same codebase, with most systems rewritten multiple times. Each rewrite ended up simpler than the previous one.

It is a personal R&D project, not a commercial product, with no fixed roadmap or official support. The long-term plan is documented in the repository.
