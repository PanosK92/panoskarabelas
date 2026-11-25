+++
title = "Spartan Engine"
type = "engine"
description = "Spartan Engine: built solo over twelve years in C++ for AAA-scale worlds — streaming a 33 × 25 km island with 11M+ foliage instances at 200+ km/h, real-time path-traced GI, hardware ray tracing and 200 Hz vehicle physics."
image = "/media/engine/showcase_ferrari.jpg"

[hero]
  lead = "Built solo over twelve years, and not your typical open-source engine. Streams a seamless 33 × 25 km island carpeted in 11+ million instanced trees, undergrowth and rocks at 200+ km/h with zero traversal stutters — backed by real-time path tracing, GPU-driven virtualized geometry and 200 Hz vehicle physics."

[live]
  title = "Live in your browser"
  lead = "The engine, compiled to WebAssembly and rendering a photoscanned head on your GPU through WebGPU."
  src = "/engine/live/"
  poster = "/media/engine/showcase_human_close.jpg"
  alt = "Close-up of a photoscanned head rendered in Spartan Engine"
  caption = "About 60 MB on first load"
  fallback = "Your browser doesn't expose WebGPU yet, so this is a screenshot. Open the page in a recent Chrome, Edge or Safari to see it live."

[[stats]]
  value = "live-stars"
  label = "GitHub stars"

[[stats]]
  value = "600+"
  label = "Engineers on Discord"

[[stats]]
  value = "272"
  label = "Forks"

[[stats]]
  value = "Free"
  label = "Until your game earns $1M"

[principle]
  title = "Not another demo-room engine"
  body = "Most open-source engines break down the moment you leave a small test scene. Spartan moves scene management onto the GPU — persistent bindless buffers, virtualized geometry, Hi-Z occlusion culling and async streaming — so full open worlds stay locked at 60+ FPS even at highway speeds. Real-time over baked, dynamic over static, modern over safe."

[[groups]]
  name = "Open-world scale"
  items = [
    "33 × 25 km worlds streamed at 200+ km/h with zero hitching",
    "11M+ instanced trees, scrub and rocks (7.5M+ full-3D trees)",
  ]

[[groups]]
  name = "Architecture"
  items = [
    "Virtualized geometry with GPU meshlet & Hi-Z culling",
    "Bindless zero-binding draw path, one indirect draw per pass",
  ]

[[groups]]
  name = "Lighting"
  items = [
    "ReSTIR path-traced GI — no probes, no lightmaps, no bake",
    "Hardware RT reflections & shadows, volumetric clouds & FFT ocean",
  ]

[[groups]]
  name = "Beyond rendering"
  items = [
    "200 Hz Pacejka vehicle dynamics, PhysX physics & live traffic",
    "Editor, Lua 5.4 + visual scripting, game builder, WebGPU & Steam",
  ]

[[usedby]]
  name = "Godot Engine"
  note = "Ships Spartan's temporal anti-aliasing resolve."
  url = "https://github.com/godotengine/godot/blob/37d51d2cb7f6e47bef8329887e9e1740a914dc4e/servers/rendering/renderer_rd/shaders/effects/taa_resolve.glsl#L2"

[[usedby]]
  name = "S.T.A.L.K.E.R. Anomaly"
  note = "A rendering addon built on Spartan's source."
  url = "https://www.moddb.com/mods/stalker-anomaly/addons/screen-space-shaders"

[[usedby]]
  name = "A published programming book"
  note = "Jesse Guerrero's beginner book features Spartan's code and community."
  url = "https://www.amazon.com/dp/B0CXG1CMNK"

[[usedby]]
  name = "University of Thessaly"
  note = "Where it began, as a thesis and portfolio piece."
  url = "https://en.wikipedia.org/wiki/University_of_Thessaly"

[[gallery]]
  src = "/media/engine/showcase_ferrari.jpg"
  alt = "Ferrari LaFerrari on a mirror-black turntable inside the Maranello Atelier showroom, with ray-traced reflections and architectural lighting"
  caption = "ferrari_showroom — LaFerrari on a mirror-black turntable inside a dark architectural atelier"

[[gallery]]
  src = "/media/engine/showcase_island_town.jpg"
  alt = "Aerial golden-hour view over Zakynthos: 11+ million instanced pines, cypresses and undergrowth carpeting mountain ridges down to the Ionian Sea in Spartan Engine"
  caption = "zakynthos — 33 × 25 km island, 11M+ foliage instances, streamed at 200+ km/h at 60+ FPS"

[[gallery]]
  src = "/media/engine/showcase_ferrari_close.jpg"
  alt = "Close-up of the LaFerrari's hood, headlight and metallic clearcoat reflecting the showroom lights"
  caption = "car paint — layered clearcoat with ray-traced reflections"

[[gallery]]
  src = "/media/engine/showcase_liminal.jpg"
  alt = "Yellow-papered liminal office rooms under a fluorescent ceiling panel"
  caption = "liminal_space — procedural rooms, path-traced bounce light"

[[gallery]]
  src = "/media/engine/showcase_sponza.jpg"
  alt = "The Sponza atrium with curtains and ivy, lit by path-traced global illumination"
  caption = "sponza — the classic atrium, no probes and no bake"

[[gallery]]
  src = "/media/engine/world_dreamcore.jpg"
  alt = "Surreal red-tiled arches, floating planets and glowing portals over a reflective floor at dusk"
  caption = "dreamcore — surreal arches, glowing portals and reflections"

[[gallery]]
  src = "/media/engine/world_roads.jpg"
  alt = "Spline-authored asphalt roads curving across grassy terrain with vehicles under a cloudy sky"
  caption = "roads — procedural spline road networks and traffic"

[[gallery]]
  src = "/media/engine/world_particles.jpg"
  alt = "GPU particle systems showing fire, smoke, steam, sparks, embers, magic, snow and a waterfall at dusk"
  caption = "particles — fire, smoke, sparks, snow and fluid splashes on the GPU"
+++

## Why it exists

I had to "finish" this project inside a year so I could use it as a ticket out of Greece and into a
studio that would have me. To get there I worked 100-hour weeks. It worked. It also never stopped.

Twelve years later it is still the same codebase, and I have rewritten almost every system in it
multiple times. Every single rewrite came out **simpler** than what it replaced. It is the most
useful thing I have learned from building this.

It is a personal R&D engine, not a commercial product. No roadmap promises, no support queue. There
is a destination that gives all of this a purpose — the plan is in the repository if you are curious.
