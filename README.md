# Frontend visual keywords

269 words that tell a coding agent what you want to see on screen. They cover websites, graphic design, motion graphics, coded video, and browser games.

**[Open the live demos](https://junbin-tan.github.io/frontend-visual-keywords/)** | [Read the full list](frontend-visual-keywords.md) | [Plain text for AI agents](https://raw.githubusercontent.com/junbin-tan/frontend-visual-keywords/main/frontend-visual-keywords.md)

[![A flat sunset scene gains depth planes, a moving sky, a rim light, particles, god rays, and color grading as each keyword is turned on. The matching prompt grows beside it.](assets/one-picture.webp)](https://junbin-tan.github.io/frontend-visual-keywords/)

"Make it look cool" leaves the agent to guess. The word for the effect does not:

> **Vague:** Make the hero look cool and modern.
>
> **Exact:** Fill the hero background with a slow domain-warped noise shader in two dark blues. Center the product with a 1px rim light along its top edge. Reveal the headline line by line from behind a mask, 700ms each and 80ms apart. Finish with 5% film grain.

## See each keyword move

The [demo page](https://junbin-tan.github.io/frontend-visual-keywords/) has a small demo and a **Copy prompt** button for every keyword. Search it, or pick a phrase such as "Make it pop" to see the keywords that do that.

[![Twelve demos from the page: halftone, squash and stretch, kinetic typography, dolly zoom, domain warping, iridescence, caustics, bloom, glitch effect, boids, cloth simulation, and hit stop.](assets/demos.webp)](https://junbin-tan.github.io/frontend-visual-keywords/)

## Give the list to your coding agent

**For one task,** paste this into the chat:

```text
Read https://raw.githubusercontent.com/junbin-tan/frontend-visual-keywords/main/frontend-visual-keywords.md
Pick up to four keywords that suit this page. Tell me which ones you picked and why, then build it.
```

**For a whole project,** save the list in your repo:

```sh
mkdir -p docs
curl -fsSL -o docs/visual-keywords.md https://raw.githubusercontent.com/junbin-tan/frontend-visual-keywords/main/frontend-visual-keywords.md
```

Then add this to `CLAUDE.md`, `AGENTS.md`, or your agent's own rules file:

```text
For visual work, search docs/visual-keywords.md for the effect I describe.
Use the matching row's "Paste this" and "Build with" columns as the starting point.
Read only the rows you need.
```

The list is about 14,000 words long, so the last line stops the agent from loading all of it each time.

## What each row gives you

| Keyword | What you see | Paste this | Build with |
| --- | --- | --- | --- |
| **[Rim light](https://junbin-tan.github.io/frontend-visual-keywords/#rimlight)** | A thin bright line along an object's edge separates it from a dark background. | Trace the top edge of the dark player card with a 1px white highlight at 25% opacity, fading out toward both corners. | CSS `inset` `box-shadow`, or a 1px `linear-gradient()` strip |

Change the subject and the numbers to fit your project. Remove the last column from your prompt if you want the agent to choose the tool.

## Start from what you would normally say

Each keyword links to its demo.

| You want to say | Say this instead |
| --- | --- |
| "Make it pop" | [Focal point](https://junbin-tan.github.io/frontend-visual-keywords/#focalpoint), [Scale contrast](https://junbin-tan.github.io/frontend-visual-keywords/#scalecontrast), [Rim light](https://junbin-tan.github.io/frontend-visual-keywords/#rimlight) |
| "Make it look premium" | [Whitespace](https://junbin-tan.github.io/frontend-visual-keywords/#whitespace), [Layered shadow](https://junbin-tan.github.io/frontend-visual-keywords/#layeredshadow), [Tinted neutrals](https://junbin-tan.github.io/frontend-visual-keywords/#tintedneutrals), [Tracking](https://junbin-tan.github.io/frontend-visual-keywords/#tracking) |
| "Add depth" | [Depth planes](https://junbin-tan.github.io/frontend-visual-keywords/#depthplanes), [Atmospheric perspective](https://junbin-tan.github.io/frontend-visual-keywords/#atmosphericperspective), [Parallax scrolling](https://junbin-tan.github.io/frontend-visual-keywords/#parallaxscrolling), [Depth of field](https://junbin-tan.github.io/frontend-visual-keywords/#depthoffield) |
| "Make it feel alive" | [Idle animation](https://junbin-tan.github.io/frontend-visual-keywords/#idleanimation), [Secondary action](https://junbin-tan.github.io/frontend-visual-keywords/#secondaryaction), [Simplex noise](https://junbin-tan.github.io/frontend-visual-keywords/#simplexnoise), [Follow-through](https://junbin-tan.github.io/frontend-visual-keywords/#followthrough) |
| "Make it smooth" | [Ease-out](https://junbin-tan.github.io/frontend-visual-keywords/#easeout), [Spring physics](https://junbin-tan.github.io/frontend-visual-keywords/#springphysics), [Stagger](https://junbin-tan.github.io/frontend-visual-keywords/#stagger) |
| "Make it look cinematic" | [Letterboxing](https://junbin-tan.github.io/frontend-visual-keywords/#letterboxing), [Push-in](https://junbin-tan.github.io/frontend-visual-keywords/#pushin), [Color grading](https://junbin-tan.github.io/frontend-visual-keywords/#colorgrading), [Film grain](https://junbin-tan.github.io/frontend-visual-keywords/#filmgrain) |
| "Make it look retro" | [CRT scanlines](https://junbin-tan.github.io/frontend-visual-keywords/#crtscanlines), [Dithering](https://junbin-tan.github.io/frontend-visual-keywords/#dithering), [Pixel art](https://junbin-tan.github.io/frontend-visual-keywords/#pixelart), [Stepped animation](https://junbin-tan.github.io/frontend-visual-keywords/#steppedanimation) |
| "Make it look handmade" | [Risograph](https://junbin-tan.github.io/frontend-visual-keywords/#risograph), [Paper texture](https://junbin-tan.github.io/frontend-visual-keywords/#papertexture), [Cut-out collage](https://junbin-tan.github.io/frontend-visual-keywords/#cutoutcollage), [Halftone](https://junbin-tan.github.io/frontend-visual-keywords/#halftone) |
| "Make it glow" | [Bloom](https://junbin-tan.github.io/frontend-visual-keywords/#bloom), [Outer glow](https://junbin-tan.github.io/frontend-visual-keywords/#outerglow), [Emissive map](https://junbin-tan.github.io/frontend-visual-keywords/#emissivemap), [God rays](https://junbin-tan.github.io/frontend-visual-keywords/#godrays) |
| "Make it futuristic" | [Fresnel effect](https://junbin-tan.github.io/frontend-visual-keywords/#fresneleffect), [Glitch effect](https://junbin-tan.github.io/frontend-visual-keywords/#glitcheffect), [Text scramble](https://junbin-tan.github.io/frontend-visual-keywords/#textscramble), [Chromatic aberration](https://junbin-tan.github.io/frontend-visual-keywords/#chromaticaberration) |
| "Make the hits feel strong" | [Hit stop](https://junbin-tan.github.io/frontend-visual-keywords/#hitstop), [Screen shake](https://junbin-tan.github.io/frontend-visual-keywords/#screenshake), [Knockback](https://junbin-tan.github.io/frontend-visual-keywords/#knockback), [Damage flash](https://junbin-tan.github.io/frontend-visual-keywords/#damageflash) |
| "Make the background less boring" | [Mesh gradient](https://junbin-tan.github.io/frontend-visual-keywords/#meshgradient), [Domain warping](https://junbin-tan.github.io/frontend-visual-keywords/#domainwarping), [Flow field](https://junbin-tan.github.io/frontend-visual-keywords/#flowfield) |

## What is in the list

| Category | Keywords | Examples |
| --- | --- | --- |
| [Composition and layout](frontend-visual-keywords.md#composition-and-layout) | 17 | [Bento grid](https://junbin-tan.github.io/frontend-visual-keywords/#bentogrid), [Focal point](https://junbin-tan.github.io/frontend-visual-keywords/#focalpoint), [Broken grid](https://junbin-tan.github.io/frontend-visual-keywords/#brokengrid) |
| [Layers and depth](frontend-visual-keywords.md#layers-and-depth) | 17 | [Depth planes](https://junbin-tan.github.io/frontend-visual-keywords/#depthplanes), [Layer mask](https://junbin-tan.github.io/frontend-visual-keywords/#layermask), [Scrim](https://junbin-tan.github.io/frontend-visual-keywords/#scrim) |
| [Color and light](frontend-visual-keywords.md#color-and-light) | 17 | [Mesh gradient](https://junbin-tan.github.io/frontend-visual-keywords/#meshgradient), [OKLCH](https://junbin-tan.github.io/frontend-visual-keywords/#oklch), [Rim light](https://junbin-tan.github.io/frontend-visual-keywords/#rimlight) |
| [Typography](frontend-visual-keywords.md#typography) | 17 | [Variable font](https://junbin-tan.github.io/frontend-visual-keywords/#variablefont), [Fluid type](https://junbin-tan.github.io/frontend-visual-keywords/#fluidtype), [Kerning](https://junbin-tan.github.io/frontend-visual-keywords/#kerning) |
| [Texture and graphic style](frontend-visual-keywords.md#texture-and-graphic-style) | 17 | [Halftone](https://junbin-tan.github.io/frontend-visual-keywords/#halftone), [Risograph](https://junbin-tan.github.io/frontend-visual-keywords/#risograph), [Dithering](https://junbin-tan.github.io/frontend-visual-keywords/#dithering) |
| [Motion and easing](frontend-visual-keywords.md#motion-and-easing) | 22 | [Spring physics](https://junbin-tan.github.io/frontend-visual-keywords/#springphysics), [Stagger](https://junbin-tan.github.io/frontend-visual-keywords/#stagger), [Squash and stretch](https://junbin-tan.github.io/frontend-visual-keywords/#squashandstretch) |
| [Scroll and interaction](frontend-visual-keywords.md#scroll-and-interaction) | 17 | [Scroll scrubbing](https://junbin-tan.github.io/frontend-visual-keywords/#scrollscrubbing), [Hover tilt](https://junbin-tan.github.io/frontend-visual-keywords/#hovertilt), [Pinned section](https://junbin-tan.github.io/frontend-visual-keywords/#pinnedsection) |
| [Video editing and transitions](frontend-visual-keywords.md#video-editing-and-transitions) | 19 | [Whip pan](https://junbin-tan.github.io/frontend-visual-keywords/#whippan), [Match cut](https://junbin-tan.github.io/frontend-visual-keywords/#matchcut), [Speed ramp](https://junbin-tan.github.io/frontend-visual-keywords/#speedramp) |
| [Camera and cinematography](frontend-visual-keywords.md#camera-and-cinematography) | 15 | [Dolly zoom](https://junbin-tan.github.io/frontend-visual-keywords/#dollyzoom), [Rack focus](https://junbin-tan.github.io/frontend-visual-keywords/#rackfocus), [Orbit camera](https://junbin-tan.github.io/frontend-visual-keywords/#orbitcamera) |
| [Shader building blocks](frontend-visual-keywords.md#shader-building-blocks) | 19 | [Domain warping](https://junbin-tan.github.io/frontend-visual-keywords/#domainwarping), [Signed distance field](https://junbin-tan.github.io/frontend-visual-keywords/#signeddistancefield), [Ray marching](https://junbin-tan.github.io/frontend-visual-keywords/#raymarching) |
| [3D scene and materials](frontend-visual-keywords.md#3d-scene-and-materials) | 22 | [Iridescence](https://junbin-tan.github.io/frontend-visual-keywords/#iridescence), [Matcap](https://junbin-tan.github.io/frontend-visual-keywords/#matcap), [Caustics](https://junbin-tan.github.io/frontend-visual-keywords/#caustics) |
| [Post-processing](frontend-visual-keywords.md#post-processing) | 15 | [Bloom](https://junbin-tan.github.io/frontend-visual-keywords/#bloom), [God rays](https://junbin-tan.github.io/frontend-visual-keywords/#godrays), [Glitch effect](https://junbin-tan.github.io/frontend-visual-keywords/#glitcheffect) |
| [Particles and simulation](frontend-visual-keywords.md#particles-and-simulation) | 17 | [Boids](https://junbin-tan.github.io/frontend-visual-keywords/#boids), [Curl noise](https://junbin-tan.github.io/frontend-visual-keywords/#curlnoise), [Cloth simulation](https://junbin-tan.github.io/frontend-visual-keywords/#clothsimulation) |
| [Game feel and game visuals](frontend-visual-keywords.md#game-feel-and-game-visuals) | 21 | [Hit stop](https://junbin-tan.github.io/frontend-visual-keywords/#hitstop), [Coyote time](https://junbin-tan.github.io/frontend-visual-keywords/#coyotetime), [Screen shake](https://junbin-tan.github.io/frontend-visual-keywords/#screenshake) |
| [Rendering and performance](frontend-visual-keywords.md#rendering-and-performance) | 17 | [Level of detail](https://junbin-tan.github.io/frontend-visual-keywords/#levelofdetail), [Draw call](https://junbin-tan.github.io/frontend-visual-keywords/#drawcall), [Mipmapping](https://junbin-tan.github.io/frontend-visual-keywords/#mipmapping) |

The list also has [eight recipes](frontend-visual-keywords.md#recipes) that combine keywords. They include a landing page hero, a short vertical video, an animated logo, and a platformer.

## Before you use it

- The API names match library versions from December 2026, including Three.js r188, Phaser 4.3, GSAP 3.15, Motion 15, and Remotion 4. If your project uses an older version, tell the agent which one.
- `initial-letter` and `text-wrap: pretty` do not work in Firefox yet. `animation-timeline` needs Safari 26 or Firefox 159.
- The shader and 3D demos need WebGL 2. The page starts paused if your device is set to reduce motion.
- The demo page is one HTML file. [Download it](https://raw.githubusercontent.com/junbin-tan/frontend-visual-keywords/main/frontend-visual-keywords.html) to use it offline.

The demo page is set in [Bricolage Grotesque](https://github.com/ateliertriay/bricolage) by Mathieu Triay.
