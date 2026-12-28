# panoskarabelas.com

Personal site for [Panos Karabelas](https://panoskarabelas.com/).

Built with Hugo Extended 0.164.0. Custom layouts and styling live in `layouts/` and `assets/`; Hermit-V2 remains the fallback theme. GitHub Pages serves the generated files in the repository root.

## Edit and preview

1. Open a terminal in `source/`.
2. Run `run.bat` to preview at http://localhost:1313/.
3. Edit Markdown and front matter under `content/`.

The homepage content, featured scenes, and shipped titles are in `content/_index.md`. Career details live in `content/projects.md`; engine specifications live in `content/engine.md`.

## Design and behavior

- `assets/scss/_tokens.scss`: shared colors, typography, and spacing.
- `assets/scss/_portfolio.scss`: editorial homepage, gallery, and shared visual refinements.
- `assets/js/site.js`: navigation, scene switching, image viewer, video facades, and code copying. No JavaScript dependencies.
- Images are generated as responsive WebP assets by Hugo. Fonts are hosted locally. Videos load their player only after a click.
- Engine gallery images open in a native dialog, with arrow-key navigation and Escape to close. Without JavaScript, the images remain ordinary links.
- Reduced-motion preferences are respected; content remains readable without JavaScript.

## Publish

1. Run `build.bat` from `source/` to generate the site into the repository root.
2. Commit the source changes and generated files, then push `master`.

The Hugo executable is included as `hugo_extended_0.164.0.exe`.

## Live engine demo

The engine page embeds the Human portrait in WebGPU and WebAssembly. Hugo publishes `static/engine/live/` at `/engine/live/`. The text and poster come from `[live]` in `content/engine.md`. Without WebGPU the poster stays visible. The iframe accepts input after `spartan-world-ready`. Drag to guide the gaze, press H to toggle the controls and press R to reset.

Build from a separate copy of Spartan with `python tools/web_build.py engine --world human_example.world --game`. The website uses a portrait-only Lua script with compact controls, the idle clip, a lighter hair groom and web-sized textures. Include the shared face, clothing and ground textures referenced by the model and materials. A stock Human build restores the camera modes and walking. The packaged script can be read in the running demo with `Module.FS.readFile("/project/human_example_resources/scripts/human_example.lua", { encoding: "utf8" })`.

The browser build runs rendering on the main thread, skips background cache maintenance, shares the WebAssembly heap between C and C++ and copies animated vertices through an intermediate WebGPU buffer. Bake matching shaders before packaging. Copy `binaries/web/spartan.js`, `spartan.wasm` and `spartan.data` together into `static/engine/live/`, and `spartan.html` as `index.html`. Verify dragging, the portrait controls and reset in the embed and full window before publishing.

## Recompilations

The recompilations live at `/ports/` (`content/ports/_index.md`, `layouts/ports/list.html`), which is also the URL opened by the shared Windows launcher. The main menu includes a Recompilations entry, and the homepage shows the section cards through `layouts/_partials/native-ports.html`, which ranges over the section's pages by `weight`. The old `/projects/sega-gt-online/` address is kept as an alias.

Sega GT Online lives at `/ports/sega-gt-online/`. The reusable page layout is `layouts/native-port/single.html`; its styles are in `assets/scss/_native-ports.scss`. The game's descriptions, feature groups, FAQ and release state live in `content/ports/sega-gt-online/index.md`.

A feature can carry before/after sliders: `comparisons` (each with `title`, `before`, `after`, `caption` and optional `beforeLabel`/`afterLabel`, default "Upgrades off"/"Upgrades on") plus `comparisonEyebrow`, `comparisonTitle`, `comparisonIntro` and `comparisonNote`. The page nav links to the first such feature, labelled by the page's `comparisonNav`. Sliders use the page's `--port-aspect`.

To enable a public download, fill the `[release]` `url`, `version`, `size` and `sha256` fields, and update `note` to describe that release. An empty URL shows the coming-soon state.

For another recompilation, create a bundle under `content/ports/` with `type = "native-port"`, a `weight` for its position and equivalent front matter. The layout takes the cover lines, original platform and publisher from that page; the category and cards pick it up automatically.

### Renderer comparisons

The first Sega GT Online comparison uses two gameplay captures of the Supra on
the pit straight, cropped to the game viewport with the HUD intact. The timer
and minimap differ because the captures were taken at different points in the race.

For automated showroom and grid comparisons, run the game with
`--profile-graphics <directory> --profile-scene 0|1 --profile-only baseline`.
The executable creates hidden SDL windows and captures the renderer output without
desktop input. Both sides use the same frame sequence, scene and settings except
`graphics_upgrades` (the master controlled by Ctrl+G). Capture settings: Direct3D 12,
16:9, 3× scene resolution, SDR, temporal upscaler off; saved output is 640×360.
Hugo generates responsive WebP copies at quality 95 from the source PNGs.
Both sides use the native PC renderer. Replace both images
of a pair together when updating the renderer. Motion blur and HDR need motion
and a compatible display to assess; still SDR images do not demonstrate them.
