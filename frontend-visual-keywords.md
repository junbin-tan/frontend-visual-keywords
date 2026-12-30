# Frontend visual keywords

269 words for directing a coding agent on websites, graphic design, motion graphics, coded video, and browser games.

Each row has four parts:

- **Keyword.** The term that designers and developers use.
- **What you see.** The effect in plain words.
- **Paste this.** A prompt line to copy. Change the subject and the numbers to fit your project.
- **Build with.** The API or library that does it. Leave it in the prompt when you want that tool.

The API names match the library versions current in December 2026, including Three.js r188, Phaser 4.3, GSAP 3.15, Motion 15, and Remotion 4. If your project uses an older version, tell the agent which one.

Two CSS features in the tables do not work in Firefox yet: `initial-letter` and `text-wrap: pretty`. Scroll-driven animation with `animation-timeline` needs Safari 26 or Firefox 159, so ask for a fallback.

## Contents

- [Composition and layout](#composition-and-layout) (17)
- [Layers and depth](#layers-and-depth) (17)
- [Color and light](#color-and-light) (17)
- [Typography](#typography) (17)
- [Texture and graphic style](#texture-and-graphic-style) (17)
- [Motion and easing](#motion-and-easing) (22)
- [Scroll and interaction](#scroll-and-interaction) (17)
- [Video editing and transitions](#video-editing-and-transitions) (19)
- [Camera and cinematography](#camera-and-cinematography) (15)
- [Shader building blocks](#shader-building-blocks) (19)
- [3D scene and materials](#3d-scene-and-materials) (22)
- [Post-processing](#post-processing) (15)
- [Particles and simulation](#particles-and-simulation) (17)
- [Game feel and game visuals](#game-feel-and-game-visuals) (21)
- [Rendering and performance](#rendering-and-performance) (17)

## How to write a visual prompt

Name five things: the subject, the layers, the light, the motion, and the limits.

> **Weak:** Make the hero look cool and modern.
>
> **Strong:** Build a hero with three layers: a slow domain-warped noise gradient at the back, a product render in the middle, and the headline in front. Light the product with a rim light from the top left. Stagger the headline words in by 60ms each with an ease-out curve. Add 6% film grain. Hold 60 fps on a mid-range phone, and show a still frame when the user prefers reduced motion.

Four habits help more than extra adjectives:

1. Give numbers. "Move 24px over 400ms" leaves less to guess than "move a little".
2. Pick up to four visual effects for each scene. Ten effects at once hide the subject.
3. Say what stays still. Motion reads better against something at rest.
4. Ask for a screenshot or a recording, then correct one thing at a time.

## Swap vague words for exact ones

| When you want to say | Try these keywords |
| --- | --- |
| Make it pop | Focal point, Scale contrast, Rim light |
| Make it look premium | Whitespace, Layered shadow, Tinted neutrals, Tracking |
| Add depth | Depth planes, Atmospheric perspective, Parallax scrolling, Depth of field |
| Make it feel alive | Idle animation, Secondary action, Simplex noise, Follow-through |
| Make it smooth | Ease-out, Spring physics, Stagger |
| Make it look cinematic | Letterboxing, Push-in, Color grading, Film grain |
| Make it look retro | CRT scanlines, Dithering, Pixel art, Stepped animation |
| Make it look handmade | Risograph, Paper texture, Cut-out collage, Halftone |
| Make it glow | Bloom, Outer glow, Emissive map, God rays |
| Make it futuristic | Fresnel effect, Glitch effect, Text scramble, Chromatic aberration |
| Make the hits feel strong | Hit stop, Screen shake, Knockback, Damage flash |
| Make the background less boring | Mesh gradient, Domain warping, Flow field |

## Recipes

Each recipe combines keywords from the tables below.

**Landing page hero.** Domain warping, Rim light, Mask reveal, Film grain.

> Fill the hero background with a slow domain-warped noise shader in two dark blues. Center the product with a 1px rim light along its top edge. Reveal the headline line by line from behind a mask, 700ms each and 80ms apart. Finish with 5% film grain.

**Scroll story for a product.** Pinned section, Scroll scrubbing, Dolly shot, HDRI environment.

> Pin the product section for 2400px of scroll. Scrub a camera dolly from 8 to 4 units while the model turns 120 degrees. Light it with a studio HDRI. Show one callout at 25%, 50% and 75% of the scroll.

**Music or event poster in motion.** Duotone, Halftone, Kinetic typography, Audio-reactive animation.

> Turn the singer's photo into a red and cream duotone with an 8px halftone. Bring the event name in letter by letter, 30ms apart. Scale the halftone dots by up to 20% with the bass below 150Hz.

**Short vertical video.** Title card, Word-by-word captions, Whip pan, Safe area.

> Make a 1080x1920 video at 30 fps. Open on a 1.5s title card, then join three clips with 220ms whip pans. Add word-by-word captions and keep them inside the safe area.

**Animated logo.** Line drawing, Overshoot, Perfect loop.

> Draw the logo outline over 1.2s, fill it over 300ms, then scale it to 1.06 and settle at 1. Hold for 2s and reverse the steps so the clip loops without a jump.

**Platformer that feels good.** Coyote time, Input buffering, Squash and stretch, Camera follow deadzone, Hit stop.

> Give the jump 110ms of coyote time and a 120ms input buffer. Squash the player to 1.15 by 0.85 for 80ms on landing. Use a 120x80px camera deadzone. Freeze the game for 60ms on each enemy hit.

**Glowing particle scene.** Curl noise, Instancing, Bloom, Dynamic resolution.

> Move 20000 instanced points through a curl noise field at a slow, even speed. Color them from violet to white by speed. Add bloom at strength 0.6. Lower the render scale when frames take longer than 20ms.

**Retro game look.** Pixel art, Dithering, CRT scanlines, Stepped animation.

> Render the game at 320x180 and enlarge it by whole numbers with crisp edges. Limit the palette to 16 colors and dither the sky. Animate sprites at 8 frames per second. Overlay 1px scanlines at 15% opacity.

## Composition and layout

| # | Keyword | What you see | Paste this | Build with |
| --- | --- | --- | --- | --- |
| 1 | **Visual hierarchy** | Size, weight and contrast show the viewer what to read first, second and third. | Rank the landing page in three levels: a 72px headline, a 20px summary at 80% opacity, then one filled button. | `font-size`, `font-weight` and `color` values stored as CSS variables |
| 2 | **Focal point** | One spot stands out clearly from everything else and catches the eye first. | Keep the watch as the only saturated object on the page, 50% of the viewport height, with everything else in gray. | CSS `object-position` for crops, plus size and color contrast |
| 3 | **Column grid** | Invisible vertical columns keep the edges of text, images and buttons lined up. | Place the case study on 12 columns with 24px gutters and a 1200px maximum width, with body text spanning columns 3 to 8. | CSS `grid-template-columns: repeat(12, 1fr)` with `gap` |
| 4 | **Modular grid** | Rows and columns form equal boxes, and content fills one or more of them. | Arrange the photo archive in 200px square modules with 16px gaps, letting every fifth picture span two by two. | CSS `grid-auto-rows` with `grid-column: span 2` and `grid-row: span 2` |
| 5 | **Bento grid** | Rounded tiles of mixed sizes pack into one neat block, like a lunch box. | Show the six app features as tiles in a four-column block, 20px radius, 16px gaps, with one tile twice as wide. | CSS `grid-template-areas` |
| 6 | **Whitespace (negative space)** | Empty area around content gives it room and makes it feel more important. | Leave 160px of empty space above and below the quote section and limit its text to 640px wide. | CSS `padding-block`, `gap` and `max-width` |
| 7 | **Asymmetrical balance** | The two sides differ in size or shape but still feel equal in visual weight. | Set the about page with a large portrait across 7 columns on the left, balanced by a small dark text block across 3. | CSS `grid-template-columns` with unequal `fr` values |
| 8 | **Full bleed** | An image or color runs right to the screen edges with no margin. | Run the desert photograph across the entire viewport width at 80vh tall, while the caption keeps the 24px page margin. | CSS grid breakout columns with `grid-column: 1 / -1`, plus `object-fit: cover` |
| 9 | **Rule of thirds** | The picture is divided into nine boxes, and the subject sits where lines cross. | Position the lighthouse one third from the right and its lamp one third from the top of the 16:9 banner. | CSS `object-position`, or canvas coordinates at `width * 2 / 3` |
| 10 | **Broken grid** | Some items deliberately step out of the column lines, giving a loose editorial feel. | Shift every second project thumbnail 72px down and 40px past its column edge, while captions stay aligned. | CSS `translate` on `:nth-child(even)` grid items |
| 11 | **Optical alignment** | Items are nudged until they look centered, even if the measurements say otherwise. | Move the triangle inside the 64px round play button 3px to the right so it looks centered. | CSS `translate`, or `text-box: trim-both cap alphabetic` for labels |
| 12 | **Proximity** | Things placed close together read as one group, and gaps separate the groups. | Group the signup form by spacing: 6px between label and field, 20px between fields, and 48px between sections. | CSS `gap` on nested flex or grid containers |
| 13 | **Visual rhythm** | Repeated sizes and gaps create a steady beat as the eye moves down the page. | Space every block in the long article in multiples of 8px, with 96px between sections and 32px between paragraphs and images. | Spacing scale in CSS custom properties, applied with `calc()` |
| 14 | **Leading lines** | Roads, edges or strokes in the picture point the eye toward the subject. | Draw six thin white lines at 30% opacity from the poster corners, all converging on the concert date. | SVG `<line>` elements, or canvas `lineTo()` |
| 15 | **Scale contrast** | Very large items sit beside very small ones, creating drama without extra decoration. | Pair a 320px numeral 24 with a 14px caption beside its baseline in the annual report opener. | CSS `font-size` with `align-items: last baseline` |
| 16 | **Split screen** | The view divides into two panels that show two ideas side by side. | Divide the login page 50/50 with the form on white and a full-height illustration on navy, stacking below 768px. | CSS `grid-template-columns: 1fr 1fr` with a `@media` query |
| 17 | **Z-pattern** | Key items follow a Z path: across the top, diagonally down, then across the bottom. | Lay out the coupon page with a 40px logo top left, offer top right, product shot centered, terms bottom left and a 56px button bottom right. | CSS `grid-template-areas` with `justify-self` and `align-self` |

## Layers and depth

| # | Keyword | What you see | Paste this | Build with |
| --- | --- | --- | --- | --- |
| 18 | **Z-order (stacking order)** | Which element sits in front when several overlap, like sheets of paper in a pile. | Stack the hero as photo at z-index 0, headline at 10 and navigation bar at 50, so the menu always stays on top. | CSS `z-index` on positioned elements, with `isolation: isolate` per section |
| 19 | **Depth planes (foreground, midground, background)** | Three separate distance bands that make a flat picture read as a deep space. | Split the forest banner into three planes: pale hills at 40% opacity, mid-tone trees at 80%, and near-black ferns at 100% in front. | Absolutely positioned layers, or separate `Container` objects in PixiJS |
| 20 | **Foreground framing** | Dark or soft objects near the edges surround the subject and pull the eye inward. | Frame the game title screen with two dark leaf silhouettes covering the outer 12% of each side, blurred by 6px. | Transparent PNG or SVG layers with `filter: blur()` |
| 21 | **Layer mask** | A grayscale or transparent shape controls which parts of a picture show and which stay hidden. | Mask the portrait card with a gradient that is fully opaque until 60% of its height, then fades to transparent at the bottom. | CSS `mask-image` with `linear-gradient()` |
| 22 | **Clipping path** | A hard-edged outline cuts an element into a shape, hiding everything outside it. | Cut the bottom edge of the pricing section into a diagonal that drops 80px from left to right. | CSS `clip-path: polygon()`, or canvas `clip()` |
| 23 | **Overlap** | One element partly covers another, which shows at once which is closer. | Pull the testimonial card up by 64px so it covers the lower edge of the team photo, with a 24px corner radius. | Negative `margin`, or shared CSS grid cells using `grid-area` |
| 24 | **Drop shadow** | A soft dark shape behind an element makes it look lifted off the page. | Give the floating search bar a black shadow at 12% opacity, offset 8px down with a 24px blur. | CSS `box-shadow`, or `filter: drop-shadow()` for irregular shapes |
| 25 | **Layered shadow** | Several faint shadows of growing size combine into one smooth, realistic falloff. | Build the checkout card's shadow from four layers at 1, 2, 4 and 8px offsets, each with matching blur and 6% black. | Comma-separated values in CSS `box-shadow` |
| 26 | **Inner shadow** | Shading inside an element's edges makes it look pressed in or hollow. | Sink the volume slider track into its panel with an inset shadow 2px down, 4px blur, black at 20% opacity. | CSS `box-shadow` with the `inset` keyword |
| 27 | **Contact shadow** | A small, tight, dark shadow sits exactly where an object touches the ground. | Under the sneaker product shot, place a flat ellipse 70% as wide as the shoe, 10px tall, at 35% black with 6px blur. | `radial-gradient()` on a pseudo-element, or canvas `ellipse()` fill |
| 28 | **Blend mode** | The colors of one layer mix with those below by a rule, such as darken or lighten. | Lay a solid orange block over the black and white concert photo in multiply mode at 90% opacity. | CSS `mix-blend-mode`, or canvas `globalCompositeOperation` |
| 29 | **Knockout text** | Letters act as holes in a solid panel, so a picture shows through them. | Punch the word SUMMER out of a white panel at 220px bold so the beach video plays only inside the letters. | `mix-blend-mode: screen` on black text over a white panel |
| 30 | **Scrim** | A see-through dark or light layer sits over a picture so text stays readable. | Behind the article title, fade black from 70% opacity at the image's bottom edge to 0% at half height. | `linear-gradient()` overlay on a `::before` pseudo-element |
| 31 | **Atmospheric perspective** | Far things look paler, bluer and lower in contrast, as if seen through haze. | Tint each of the five mountain layers 15% closer to the sky color as they recede, keeping the nearest ridge darkest. | CSS `color-mix()`, or canvas fills mixed toward the sky color |
| 32 | **Elevation** | A fixed set of height levels tells viewers which surfaces float above others. | Define three heights for the dashboard: flat panels with no shadow, menus with 8px blur, and dialogs with 32px blur. | CSS custom properties holding `box-shadow` values |
| 33 | **Pop-out effect** | Part of a subject breaks past the edge of its frame and seems to step out. | Let the skater's head and board extend 48px above the rounded orange card while the legs stay clipped inside it. | Transparent cut-out PNG layered above an `overflow: hidden` copy |
| 34 | **Feathered edge** | The border of an image fades out gradually, so there is no hard line. | Fade all sides of the coffee photo over 60px so it melts into the cream page background. | CSS `mask-image` gradients combined with `mask-composite: intersect` |

## Color and light

| # | Keyword | What you see | Paste this | Build with |
| --- | --- | --- | --- | --- |
| 35 | **60-30-10 rule** | One color covers most of the design, a second supports it, and an accent marks details. | Color the booking app 60% warm white, 30% deep green and 10% coral, keeping coral only for buttons and active dates. | CSS custom properties such as `--surface`, `--support` and `--accent` |
| 36 | **Monochromatic palette** | Every color is a lighter or darker version of one single hue. | Restrict the weather widget to seven blues at hue 240, with lightness stepping from 20% to 95%. | CSS `oklch()` with a fixed hue and changing lightness |
| 37 | **Complementary colors** | Two colors from opposite sides of the color wheel make each other look stronger. | Set the enemy ships in orange #F28C28 against a deep blue #12355B sky, and use orange nowhere else. | CSS relative color: `oklch(from var(--base) l c calc(h + 180))` |
| 38 | **Analogous palette** | Neighboring hues, such as yellow, orange and red, give a calm and related look. | Pick three hues at 30, 55 and 80 degrees for the bakery menu headings, tags and borders. | CSS `oklch()` with hues 20 to 30 degrees apart |
| 39 | **OKLCH** | A way to write colors where equal lightness numbers look equally bright to people. | Generate the five chart series colors in OKLCH at 70% lightness and 0.14 chroma, changing only hue by 72 degrees. | CSS `oklch()`, or the Culori library in JavaScript |
| 40 | **Wide gamut (Display P3)** | Modern screens can show richer reds, greens and oranges than standard web colors allow. | Upgrade the sale badge to display-p3 1 0.25 0.1 on capable screens, with #FF4422 as the fallback everywhere else. | CSS `color(display-p3 1 0.25 0.1)` inside `@media (color-gamut: p3)` |
| 41 | **Mesh gradient** | Several soft color patches melt into each other in different directions, like blurred paint. | Fill the podcast cover with four blurred blobs in peach, rose, lilac and navy, each 60% wide with 80px blur. | Stacked `radial-gradient()` backgrounds, or blurred SVG circles |
| 42 | **Radial gradient** | Color spreads outward from a center point in a circle or oval. | Light the empty inventory screen with a circle of slate blue at 30% opacity, centered behind the chest and gone by 70% radius. | CSS `radial-gradient()`, or canvas `createRadialGradient()` |
| 43 | **Conic gradient** | Colors sweep around a center like the hand of a clock, not outward. | Render the storage meter as a 160px ring, teal for the first 270 degrees and light gray for the rest. | CSS `conic-gradient()` with a `radial-gradient()` mask |
| 44 | **Contrast ratio** | A number that compares text and background brightness to show how readable the text is. | Check every text color in the settings panel and reach at least 4.5:1 for body copy and 3:1 for 24px headings. | WCAG ratio formula, checked with `axe-core` or Lighthouse |
| 45 | **Tinted neutrals** | Grays carry a tiny amount of the brand color, so they feel less lifeless. | Replace the pure grays in the admin sidebar with ones at hue 260 and 0.01 chroma, from 98% down to 18% lightness. | CSS `oklch()` with chroma between 0.005 and 0.02 |
| 46 | **Rim light** | A thin bright line along an object's edge separates it from a dark background. | Trace the top edge of the dark player card with a 1px white highlight at 25% opacity, fading out toward both corners. | CSS `inset` `box-shadow`, or a 1px `linear-gradient()` strip |
| 47 | **Outer glow** | Colored light spreads softly from an element, as if it were a lamp or sign. | Surround the collected gem icon with cyan light in two layers, 8px blur at 60% opacity and 32px blur at 25%. | Stacked CSS `drop-shadow()` filters, or canvas `shadowBlur` |
| 48 | **Vignette** | The corners of the picture get darker, which keeps attention on the middle. | Darken the edges of the dungeon map from clear at 55% radius to black at 45% opacity in the corners. | CSS `radial-gradient()` overlay, or `VignetteEffect` from `postprocessing` in 3D |
| 49 | **Warm and cool contrast** | Warm oranges against cool blues separate subject from background and suggest mood. | Paint the cabin windows in amber #FFB454 and everything outside in blue-gray #2B3A55, with a 40px amber spill on the snow. | CSS custom properties for each group, plus a `radial-gradient()` spill |
| 50 | **Chiaroscuro** | Strong light and deep shadow model the subject, like an old master oil painting. | Light the violin from the upper left only, letting 65% of the frame drop to #0B0908 and keeping highlights cream. | `radial-gradient()` overlay using `mix-blend-mode: multiply` |
| 51 | **Specular highlight** | A small bright spot shows where light bounces off a shiny surface. | Dot the glossy red game button with a white oval, 30% wide and 12% tall, near the top at 70% opacity. | `radial-gradient()` on a pseudo-element, or SVG `feSpecularLighting` |

## Typography

| # | Keyword | What you see | Paste this | Build with |
| --- | --- | --- | --- | --- |
| 52 | **Type scale** | Text sizes follow one fixed ratio, so headings and body text feel related. | Derive all documentation sizes from 16px with a 1.25 ratio, giving 16, 20, 25, 31 and 39px for text and headings. | CSS `pow()` inside `calc()`, or `--step-*` custom properties |
| 53 | **Tracking (letter spacing)** | The even gap between all letters makes words feel tight and bold, or airy. | Tighten the 96px campaign headline to -0.03em and open the 12px uppercase labels to 0.08em. | CSS `letter-spacing` in `em` units |
| 54 | **Leading (line height)** | The vertical distance between lines of text makes a block feel dense or relaxed. | Use a line height of 1.6 for the 18px blog body and 1.05 for its two-line 64px title. | CSS unitless `line-height` |
| 55 | **Kerning** | The gap between two specific letters is adjusted so the word looks evenly spaced. | In the 180px AVA wordmark, pull each A 0.06em closer to the V and leave all other text on automatic spacing. | CSS `font-kerning`, plus `letter-spacing` on `<span>` letters |
| 56 | **Variable font** | One font file holds a continuous range of weights, widths or slants. | Load Inter as one variable file and set navigation at weight 450, card headings at 620 and prices at 780. | CSS `font-weight` ranges in `@font-face`, and `font-variation-settings` |
| 57 | **Optical size** | Letter shapes change with size, sturdier when small and finer when large. | Switch on automatic optical sizing for Fraunces so the 14px footnotes stay sturdy and the 120px chapter title gets thin details. | CSS `font-optical-sizing: auto`, or the `opsz` axis |
| 58 | **Font pairing** | Two typefaces with clear differences share the work, one for titles and one for reading. | Combine Playfair Display at 56px for recipe names with Source Sans 3 at 17px for ingredients and steps. | `@font-face` or Google Fonts with separate `font-family` variables |
| 59 | **Outlined text** | Only the edges of the letters are drawn, leaving the inside empty. | Repeat the word ARCHIVE behind the gallery at 240px, with no fill and a 2px white outline at 30% opacity. | CSS `-webkit-text-stroke` with `color: transparent`, or canvas `strokeText()` |
| 60 | **Gradient text** | The letters are filled with a color blend in place of one flat color. | Color only the word faster in the headline with a 90 degree blend from #FF7A59 to #C13584. | CSS `background-clip: text` with `color: transparent` |
| 61 | **Drop cap** | The first letter of a story is enlarged and drops down across several lines. | Open the magazine essay with a serif first letter three lines tall, dark red, with 12px of space on its right. | CSS `::first-letter` with `initial-letter`, using `float` as fallback |
| 62 | **Tabular figures** | Every digit has the same width, so numbers line up in columns and never jitter. | Right-align the invoice amounts and give all digits equal width at 15px so the decimal points form a straight line. | CSS `font-variant-numeric: tabular-nums` |
| 63 | **Small caps** | Capital letter shapes drawn near lowercase height mark names or labels without shouting. | Style the speaker names in the interview transcript as real small capitals at 16px with 0.05em spacing. | CSS `font-variant-caps: small-caps`, with a font that includes them |
| 64 | **Measure (line length)** | How wide a text block is, counted in characters, decides how easily people read it. | Cap the help article paragraphs at 65 characters per line, even on a 1920px wide monitor. | CSS `max-width: 65ch` |
| 65 | **Balanced text wrap** | Heading lines break at similar lengths, so no single word is left alone. | Even out the line breaks in all card headings up to three lines, inside a 320px maximum width. | CSS `text-wrap: balance`, and `text-wrap: pretty` for paragraphs |
| 66 | **Fluid type** | Text grows and shrinks smoothly with the screen width, with no sudden jumps. | Scale the portfolio name from 40px on a 360px phone to 128px on a 1440px desktop, never beyond those limits. | CSS `clamp()` with `rem` and `vw` units |
| 67 | **Eyebrow text** | A tiny label above a heading tells readers the topic before the main line. | Above each feature heading, write a two-word category at 13px, weight 600, in the accent color, with a 12px gap below. | A `<p>` before the heading, styled with `text-transform: uppercase` |
| 68 | **Extruded text** | Letters look like thick solid blocks because a stepped side extends behind them. | Thicken the arcade logo with ten hard shadows in dark purple, each 1px further right and down, with zero blur. | Stacked CSS `text-shadow` values, or repeated canvas `fillText()` |

## Texture and graphic style

| # | Keyword | What you see | Paste this | Build with |
| --- | --- | --- | --- | --- |
| 69 | **Film grain** | Fine random specks cover the image, like old photographic film, and hide smooth digital surfaces. | Cover the charcoal hero with fine monochrome noise at 6% opacity in overlay mode, letting clicks pass through. | SVG `feTurbulence` with `mix-blend-mode: overlay`, or Three.js `FilmPass` |
| 70 | **Halftone** | Dots of different sizes create light and dark areas, as in newspapers and comics. | Convert the boxer portrait to black dots on a 6px grid at 45 degrees, largest in shadows and gone in highlights. | Canvas `getImageData()` for brightness, then `arc()` dots |
| 71 | **Risograph** | A few flat inks overlap slightly out of line, like a cheap art print. | Print the festival poster in only pink #FF48B0 and blue #0078BF, with multiply overlaps and the blue layer shifted 3px. | Separate SVG color layers with `mix-blend-mode: multiply` |
| 72 | **Glassmorphism** | Panels look like frosted glass, blurring whatever sits behind them. | Turn the music player bar into frosted glass with white at 14% opacity, 20px background blur and a 1px white border at 25%. | CSS `backdrop-filter: blur()` with a semi-transparent background |
| 73 | **Duotone** | A photo is reduced to two colors, one for shadows and one for highlights. | Recolor all team photos so shadows become navy #1B1464 and highlights become mint #B8F2D0, with contrast raised 15%. | SVG `feColorMatrix` to gray, then `feComponentTransfer` tables |
| 74 | **Dithering** | Patterns of tiny dots in few colors fake extra shades, like early computer screens. | Reduce the moon image to four grays with a 4x4 Bayer pattern at 2px per dot, keeping edges sharp. | Canvas `getImageData()` or a GLSL shader, with a Bayer matrix threshold |
| 75 | **Neumorphism** | Controls look molded from the background itself, using one light and one dark shadow. | Shape the thermostat dial from its #E6E9EF background with a white shadow at -8px and a #C3C8D1 shadow at 8px, 16px blur. | Two CSS `box-shadow` values, with `inset` for pressed states |
| 76 | **Neo-brutalism** | Thick black borders, flat loud colors and hard shadows give a raw, playful look. | Restyle the quiz cards with 3px black borders, yellow #FFD93D fills, no rounding and a solid black shadow offset 6px. | CSS `border` with a zero-blur `box-shadow` |
| 77 | **Swiss style** | Strict grids, plain sans-serif type and left-aligned text give a clear, objective look. | Compose the museum schedule on 8 columns in black Helvetica on white, left-aligned, with two text sizes and one red block. | CSS grid with a `Helvetica, Arial, sans-serif` stack |
| 78 | **Pixel art** | Pictures are built from visible square dots, like games from the 1980s and 1990s. | Draw the player knight on a 16x16 grid with eight colors, then enlarge it exactly 4 times with crisp edges. | CSS `image-rendering: pixelated`, canvas `imageSmoothingEnabled = false` |
| 79 | **Paper texture** | Faint fibres and uneven tone make a flat screen area feel like real paper. | Behind the handwritten letter, tile a 512px cream paper scan at 35% opacity in multiply mode, with no visible seams. | Tiled `background-image` with `background-blend-mode: multiply` |
| 80 | **Cut-out collage** | Snipped photos and paper shapes overlap at odd angles, like a handmade scrapbook. | Assemble the travel intro from five cut-out photos with 6px white borders, each rotated between -8 and 8 degrees. | Transparent PNGs with CSS `rotate` and `drop-shadow()` |
| 81 | **CRT scanlines** | Thin dark horizontal lines imitate the look of an old tube television or monitor. | Overlay the terminal window with 1px black lines every 3px at 18% opacity, over green #7CFFB2 text. | CSS `repeating-linear-gradient()` on a pseudo-element |
| 82 | **Art Deco** | Symmetry, fan shapes and thin gold lines recall 1920s posters, cinemas and hotels. | Border the cocktail menu with symmetrical double gold lines 2px thick, stepped corners and a 15-ray fan on dark green #0F2A24. | SVG `<path>` ornament with CSS `border-image` |
| 83 | **Isometric illustration** | Objects are drawn from a high angle with no shrinking distance, like a tidy model. | Illustrate the delivery process as four small buildings on 128x64px diamond tiles, each with three flat shades per color. | SVG `<polygon>` faces, or isometric tilemaps in Phaser |
| 84 | **Memphis design** | Squiggles, dots and clashing geometric shapes echo playful 1980s furniture and posters. | Scatter 20 shapes around the party invite, mixing squiggles, triangles and dot grids in teal, pink and yellow with 4px strokes. | SVG `<pattern>`, `<path>` and `<polygon>` elements |
| 85 | **ASCII art** | A picture is made entirely from keyboard characters, with denser characters for darker areas. | Redraw the cat photo as 120 columns of 10px monospace characters, using @ for the darkest areas and a space for the lightest. | Canvas `getImageData()` brightness mapped to characters in `<pre>` |

## Motion and easing

| # | Keyword | What you see | Paste this | Build with |
| --- | --- | --- | --- | --- |
| 86 | **Ease-out** | Motion starts quickly and slows to a gentle stop, making arriving elements feel responsive. | Slide the notification drawer up by 24px over 260ms with an ease-out curve from 0 to 1 opacity. | CSS `transition-timing-function: ease-out` or `cubic-bezier(0, 0, 0.2, 1)` |
| 87 | **Ease-in-out** | Movement starts slowly, speeds up through the middle, and decelerates smoothly before resting. | Expand the accordion panel height over 300ms using an ease-in-out curve when the user clicks the FAQ row. | CSS `ease-in-out` or Web Animations API `easing: 'ease-in-out'` |
| 88 | **Cubic Bezier curve** | A custom four-number timing curve that controls exact acceleration and deceleration across an animation. | Animate the modal dialog scale from 0.94 to 1 over 220ms using cubic-bezier(0.16, 1, 0.3, 1). | CSS `cubic-bezier()` or GSAP `CustomEase` |
| 89 | **Spring physics** | Motion calculated from virtual tension and friction so elements settle naturally instead of following fixed durations. | Move the toggle knob 22px right with a spring using stiffness 380 and damping 28. | Motion `transition={{ type: 'spring' }}` or Remotion `spring()` |
| 90 | **Overshoot** | An object travels slightly past its final position before bouncing back into place. | Pop the badge icon in from scale 0 to 1.12 then settle at 1 over 320ms. | CSS `cubic-bezier(0.34, 1.56, 0.64, 1)` or GSAP `back.out` |
| 91 | **Anticipation** | A small backward movement right before the main action, signaling direction and building visual weight. | Pull the launch button down by 3px for 90ms before sliding it up 40px over 240ms. | CSS `@keyframes` or GSAP `back.in` easing |
| 92 | **Stagger** | Sibling elements start the same animation one after another with a short delay between each item. | Fade in the 6 feature cards from 16px below over 350ms each with a 60ms stagger between cards. | GSAP `stagger` option or Motion `stagger()` |
| 93 | **Squash and stretch** | An object flattens on impact and stretches during fast movement while keeping its visual volume. | Compress the bouncing avatar to scaleX 1.15 and scaleY 0.85 for 80ms when it hits the floor. | CSS `transform: scale()` inside `@keyframes` or GSAP `scaleX`/`scaleY` |
| 94 | **Follow-through** | Loose parts of an object keep moving briefly after the main body comes to a stop. | Delay the sidebar icons by 45ms behind the 280px drawer slide so they settle slightly after the panel. | Motion child `transition` delays or GSAP timeline offsets |
| 95 | **Secondary action** | A smaller supporting motion runs alongside the main movement to add clarity without stealing focus. | Rotate the chevron icon 180 degrees over 200ms while the dropdown menu fades in from 0 to 1 opacity. | CSS `transition` on child elements or Motion `variants` |
| 96 | **Kinetic typography** | Words or individual letters move, scale, or reveal in sequence to give text rhythmic emphasis. | Reveal the hero headline word by word from 100 percent clipped below over 450ms with 55ms offsets. | GSAP `SplitText` or CSS `overflow: hidden` with `transform` |
| 97 | **Morphing** | One vector shape smoothly transforms its outline into a completely different shape. | Morph the hamburger menu SVG paths into a close X icon over 240ms using ease-in-out. | GSAP `MorphSVGPlugin` or SVG `<path>` `d` interpolation |
| 98 | **Motion path** | An element travels along a curved vector line instead of moving in a straight line. | Guide the paper plane icon along a 320px curved SVG arc over 1400ms with auto-rotation enabled. | CSS `offset-path` and `offset-distance` or GSAP `MotionPathPlugin` |
| 99 | **Motion blur** | Fast-moving objects streak slightly in their travel direction, softening harsh jumps between frames. | Apply a 6px directional horizontal blur to the carousel track during its 180ms slide transition. | SVG `<feGaussianBlur>`, Remotion `@remotion/motion-blur`, or GLSL samples along motion vectors |
| 100 | **Stepped animation** | Motion jumps between fixed discrete frames instead of blending smoothly, creating a stop-motion or mechanical feel. | Advance the loading spinner icon across 8 discrete rotation steps over 800ms in an infinite loop. | CSS `animation-timing-function: steps(8, end)` |
| 101 | **Micro-interaction** | A brief, localized visual response to a single user action like clicking a like button. | Scale the bookmark heart to 1.25 for 120ms and burst 6 small dots outward over 300ms on click. | CSS `transition`, `@keyframes`, or Motion `whileTap` |
| 102 | **Arc motion** | Moving elements follow a gentle curved trajectory rather than a rigid straight path between two points. | Fly the product thumbnail into the cart badge along a 90px upward curve over 500ms with ease-in-out. | CSS `offset-path: path()` or separate X and Y easing curves |
| 103 | **Line drawing (stroke reveal)** | A line appears to draw itself along its path, as if by an invisible pen. | Draw the signature logo from left to right over 1.6s with an ease-in-out curve, then fade its fill in over 300ms. | SVG `stroke-dasharray` and `stroke-dashoffset`, or GSAP `DrawSVGPlugin` |
| 104 | **Mask reveal** | Content slides out from behind an invisible edge, so it appears without fading. | Raise each line of the quote from behind its own baseline over 700ms, with an 80ms delay between lines. | Parent `overflow: hidden` with child `translateY()`, or animated `clip-path: inset()` |
| 105 | **Text scramble** | Random characters flicker through each position before the final letters settle into place. | Cycle random capitals through the mission title for 600ms, locking letters from left to right every 40ms. | GSAP `ScrambleTextPlugin`, or a `requestAnimationFrame` loop |
| 106 | **Perfect loop** | The last frame leads back into the first, so the repeat has no visible jump. | Loop the floating island background every 6 seconds, with position and rotation matching exactly at the first and last frames. | `Math.sin()` over whole cycles, or CSS `animation-iteration-count: infinite` |
| 107 | **Reduced motion** | A calmer version of the page appears for people who turn off animation on their device. | Replace the parallax and zoom effects with a 150ms fade when the visitor's system asks for reduced motion. | CSS `@media (prefers-reduced-motion: reduce)`, or Motion `useReducedMotion` |

## Scroll and interaction

| # | Keyword | What you see | Paste this | Build with |
| --- | --- | --- | --- | --- |
| 108 | **Parallax scrolling** | Background layers scroll slower than foreground content, creating an illusion of physical depth. | Move the hero mountain layer at 0.4 times scroll speed while the foreground headline scrolls at 1x. | GSAP `ScrollTrigger` or Motion `useScroll` with `useTransform` |
| 109 | **Pinned section** | A page section locks in place while you scroll, advancing internal visuals before releasing to the next section. | Pin the 100vh product showcase for 1800px of scroll while swapping 3 feature callouts at equal intervals. | GSAP `ScrollTrigger` with `pin: true` or CSS `position: sticky` |
| 110 | **Scroll scrubbing** | The user's scroll position directly controls animation progress forward and backward like dragging a video playhead. | Scrub the 3D laptop lid rotation from 0 to 105 degrees smoothly across 900px of vertical scroll. | CSS `animation-timeline: scroll()` or GSAP `ScrollTrigger` `scrub` |
| 111 | **Magnetic cursor** | A button or icon subtly pulls toward the mouse pointer when the cursor hovers nearby. | Shift the primary CTA button up to 12px toward the pointer within a 40px radius using spring return. | Pointer `mousemove` handler with Motion `useMotionValue` and `useSpring` |
| 112 | **Hover tilt** | A card tips in three dimensions toward or away from the cursor position on hover. | Tilt each pricing card up to 8 degrees on X and Y axes with 800px perspective over 150ms. | CSS `perspective`, `rotateX()`, `rotateY()`, and `mousemove` coordinates |
| 113 | **Shared element transition** | An item smoothly resizes and moves from its old layout spot to its new spot across views. | Animate the gallery thumbnail directly into the full-width article hero over 350ms using cubic-bezier(0.2, 0.8, 0.2, 1). | Browser `document.startViewTransition()` or Motion `layoutId` |
| 114 | **Scroll snapping** | Scrolling automatically locks onto defined section or slide edges instead of stopping halfway between them. | Snap the horizontal testimonial carousel cleanly to each 360px card center with 16px gaps on scroll release. | CSS `scroll-snap-type` and `scroll-snap-align` |
| 115 | **Horizontal scroll section** | Vertical mouse scrolling drives a wide strip of content sideways across the screen. | Translate the 5 timeline panels sideways across 2400px of vertical scroll while keeping the section pinned. | GSAP `ScrollTrigger` horizontal `xPercent` tween inside a pinned container |
| 116 | **Scroll-linked reveal** | Elements fade or slide into view once they cross a chosen threshold inside the viewport. | Fade each case study image from 0 to 1 opacity and 24px up when 20 percent enters view. | `IntersectionObserver`, CSS `animation-timeline: view()`, or Motion `whileInView` |
| 117 | **Sticky header** | The top navigation bar stays anchored to the screen edge and often shrinks slightly after scrolling past the hero. | Lock the navbar at top 0 and shrink its height from 80px to 56px after 120px of scroll. | CSS `position: sticky; top: 0` with scroll threshold class toggle |
| 118 | **Inertia scrolling** | Page scrolling glides briefly after you stop moving the wheel, softening abrupt starts and stops. | Apply smooth scroll damping with a 0.08 lerp factor to the landing page without blocking native anchor links. | Lenis `new Lenis()` or GSAP `ScrollSmoother` |
| 119 | **Reading progress bar** | A thin bar at the viewport edge fills from left to right to show how far you have scrolled. | Grow a 3px accent bar at the top of the article from scaleX 0 to 1 matching scroll depth. | CSS `animation-timeline: scroll()` on `scaleX()` or Motion `useScroll` |
| 120 | **Spotlight hover** | A soft circular light follows the cursor across a card surface, highlighting borders or background texture. | Track the pointer across the dark bento grid with a 280px radial light at 0.14 opacity. | CSS `radial-gradient()` driven by `--mouse-x` and `--mouse-y` custom properties |
| 121 | **Marquee** | A horizontal row of logos or text loops continuously across the screen like a ticker tape. | Scroll the 8 partner logos continuously left over 24 seconds and pause smoothly when hovered. | CSS `@keyframes` `translateX(-50%)` on duplicated tracks |
| 122 | **Rubber banding** | Dragging past a boundary stretches resistance slightly before snapping back like an elastic band. | Allow the bottom sheet to over-drag by 32px with 0.3 resistance then spring back over 260ms. | Motion `drag` with `dragConstraints` and `dragElastic` |
| 123 | **Swipe to dismiss** | Dragging a card or toast past a distance threshold flings it off screen to close it. | Dismiss the toast alert when dragged more than 100px right, fading opacity to 0 over 180ms. | Motion `drag='x'` with `onDragEnd` or `@use-gesture/react` |
| 124 | **Drag to reorder** | Grabbing an item lifts it slightly while neighboring items slide aside to make room in a list. | Scale the dragged task row to 1.03 with a 12px shadow while sibling rows shift over 200ms. | Motion `Reorder.Group` or `@dnd-kit/core` |

## Video editing and transitions

| # | Keyword | What you see | Paste this | Build with |
| --- | --- | --- | --- | --- |
| 125 | **Match cut** | One scene cuts directly to another that shares the same shape, position, or movement direction. | Cut from the spinning 160px wheel to the circular chart at frame 90 keeping both centered identically. | Remotion `<Sequence>` aligned by matching `transform` coordinates |
| 126 | **Whip pan** | A very fast sideways camera sweep with heavy blur bridges two clips in a single energetic motion. | Slide Scene A left by 100 percent and Scene B in from right over 220ms with 24px horizontal blur. | Remotion `interpolate()` on `translateX` with CSS `filter: blur()` |
| 127 | **Wipe transition** | A moving edge sweeps across the frame, covering the outgoing scene to reveal the incoming one. | Reveal the comparison clip from left to right over 400ms using an ease-in-out clip-path edge. | CSS `clip-path: inset()` or `@remotion/transitions` `wipe()` |
| 128 | **Speed ramp** | Playback smoothly accelerates or slows down inside a single clip instead of jumping speeds abruptly. | Ramp the product demo clip from 1x to 2.5x speed between seconds 4 and 6, then ease back to 1x. | FFmpeg `setpts` filter, or Remotion `<Sequence>` segments with different `playbackRate` values |
| 129 | **Lower third** | A compact graphic bar in the bottom corner displays a speaker name, title, or topic label. | Slide the speaker name bar up 20px into the bottom-left safe area at 2s and hold for 4s. | Remotion `<AbsoluteFill>` overlay with `spring()` entrance |
| 130 | **Track matte** | One layer's brightness or shape acts as a stencil that hides or reveals another video layer. | Mask the city drone footage inside the bold 180px headline letters as the text scales up over 1.2s. | CSS `mask-image`, SVG `<mask>`, or Canvas `globalCompositeOperation` |
| 131 | **Keyframes** | Marked points on a timeline that store property values so the software calculates every frame in between. | Interpolate the logo opacity from 0 at frame 0 to 1 at frame 20 and 0 at frame 120. | Remotion `interpolate()`, CSS `@keyframes`, or GSAP `timeline()` |
| 132 | **Audio-reactive animation** | Visual properties like scale, brightness, or wave height respond automatically to sound volume or frequency. | Pulse the album cover scale between 1 and 1.08 based on low-frequency bass energy below 150Hz. | Web Audio API `AnalyserNode.getByteFrequencyData()` or `@remotion/media-utils` |
| 133 | **Crossfade (dissolve)** | The outgoing clip fades to transparent while the incoming clip fades in simultaneously over the same frames. | Blend the intro montage into the interview clip over 500ms by overlapping their opacity from 1 to 0. | `@remotion/transitions` `fade()` or CSS `opacity` overlap |
| 134 | **Jump cut** | An abrupt cut removes a middle stretch of the same shot, creating a snappy forward skip in time. | Trim 900ms of silence out of the talking-head clip and cut straight to the next spoken phrase. | Remotion `<Series>` or FFmpeg `trim` and `concat` filters |
| 135 | **Freeze frame** | Playback pauses on one still frame for a moment, often to highlight an action or add callouts. | Hold frame 145 of the UI walkthrough for 1.5s while a 2px red callout box draws around the button. | Remotion `<Freeze frame={145}>` component |
| 136 | **Picture-in-picture** | A smaller video window floats inside a corner of the main frame, such as a presenter over slides. | Place the 280px rounded webcam feed in the bottom-right corner with 24px margin and a subtle shadow. | `<Video>` from `@remotion/media`, or browser `requestPictureInPicture()` |
| 137 | **Time-lapse** | Slow real-world or code-driven changes play back at high speed so long processes finish in seconds. | Play the 60-second chart build sequence at 8x speed so the full year completes in 7.5 seconds. | `<Video playbackRate={8} />` from `@remotion/media` |
| 138 | **Title card** | A full-screen graphic frame introduces a video or separates major chapters with clear typography. | Display a solid charcoal chapter screen with a 72px centered title for 2.2s before fading to footage. | Remotion `<Series.Sequence durationInFrames={66}>` |
| 139 | **Stinger transition** | A brief opaque graphic sweeps across the entire screen to conceal a hard cut underneath. | Sweep a diagonal brand-colored shape across the full frame over 450ms and swap scenes at the 225ms midpoint. | Remotion `<Sequence>` overlay timed across a scene boundary |
| 140 | **J-cut** | Audio from the next scene begins playing briefly before the video switches to that scene. | Start the narrator voiceover 400ms early while the title sequence finishes fading out visually. | `<Audio>` from `@remotion/media` in a `<Sequence>` that starts earlier |
| 141 | **Chroma key (green screen)** | One background color becomes transparent, so the subject can sit over a different scene. | Remove the green backdrop behind the presenter with a 3px soft edge, then place a dark studio image underneath. | FFmpeg `chromakey` filter, or canvas `getImageData()` per frame |
| 142 | **Word-by-word captions** | Spoken words appear in time with the voice, with the current word highlighted. | Caption the vertical clip in 64px bold white, four words at a time, turning the spoken word yellow. | Remotion `createTikTokStyleCaptions()` from `@remotion/captions` |
| 143 | **Safe area** | An inner zone keeps text away from edges that app buttons or screen crops may cover. | Keep all text in the 1080x1920 ad at least 250px from the top, 400px from the bottom and 80px from each side. | Remotion `<AbsoluteFill>` with padding, or CSS `env(safe-area-inset-bottom)` |

## Camera and cinematography

| # | Keyword | What you see | Paste this | Build with |
| --- | --- | --- | --- | --- |
| 144 | **Dolly shot** | The camera moves physically forward, backward, or along a smooth track through the 3D scene. | Move the 3D camera forward along the Z axis from 12 to 6 units over 2.4s using ease-in-out. | Three.js `PerspectiveCamera.position` tweened with GSAP |
| 145 | **Push-in** | A slow, steady forward camera move toward a subject to build focus and quiet tension. | Scale the hero portrait from 1 to 1.08 over 5 seconds linearly to create a calm push-in. | Three.js camera Z tween or CSS `transform: scale()` |
| 146 | **Rack focus** | Sharp focus shifts smoothly from a foreground object to a background subject, guiding viewer attention. | Shift focal distance from the foreground glass at 2m to the skyline at 14m over 900ms. | Three.js `BokehPass` or `@react-three/postprocessing` `DepthOfField` |
| 147 | **Handheld shake** | Gentle, irregular camera drift mimics a human operator holding a lens rather than a locked tripod. | Add subtle Perlin-noise drift of up to 4px and 0.4 degrees rotation to the scene camera continuously. | Drei `<CameraShake />` or 1D Perlin noise on camera transforms |
| 148 | **Orbit camera** | The camera circles around a fixed center point while keeping the subject locked in frame. | Allow users to drag-orbit around the sneaker model with damping 0.05 and polar angle capped at 85 degrees. | Three.js `OrbitControls` or Drei `<OrbitControls />` |
| 149 | **Parallax camera** | Subtle mouse movement shifts the camera angle slightly so foreground and background layers separate in depth. | Offset the 3D scene camera up to 0.6 units on X and Y based on normalized pointer position. | Three.js `camera.position.lerp()` inside `requestAnimationFrame` |
| 150 | **Dutch angle** | Tilting the camera sideways slants the horizon line to convey tension, imbalance, or high energy. | Roll the action-scene camera by 7 degrees clockwise during the chase sequence and level it afterward. | Three.js `camera.rotation.z` or CSS `transform: rotate()` |
| 151 | **Dolly zoom** | Moving the camera closer while widening the lens keeps the subject the same size as the background warps. | Move the camera from Z 10 to Z 5 while widening FOV from 35 to 65 degrees over 1.8s. | Three.js `PerspectiveCamera.fov` paired with `camera.position.z` and `updateProjectionMatrix()` |
| 152 | **Pan** | The camera stays in one spot and swivels left or right to scan across a wide scene. | Rotate the gallery camera horizontally by 28 degrees over 2 seconds using ease-in-out to reveal the mural. | Three.js `camera.rotation.y` or panoramic CSS `background-position-x` |
| 153 | **Tilt** | The camera stays anchored in place and pivots up or down to reveal height or scale. | Pitch the architectural camera upward by 22 degrees over 1.6s from the lobby floor to the skylight. | Three.js `camera.rotation.x` tweened over time |
| 154 | **Trucking shot** | The entire camera glides sideways parallel to the scene, passing foreground objects as it moves. | Slide the camera horizontally from X -8 to X 8 over 3 seconds while keeping it pointed straight ahead. | Three.js `camera.position.x` animation |
| 155 | **Crane shot** | The camera sweeps smoothly upward or downward through space while tilting to keep the subject framed. | Lift the camera from Y 2 to Y 14 over 2.8s while continuously aiming `lookAt` at the courtyard center. | Three.js `camera.position.y` combined with `camera.lookAt()` |
| 156 | **Field of view** | The angular width a lens captures; narrow angles flatten depth while wide angles exaggerate perspective. | Set the product viewer camera FOV to 32 degrees so straight edges look natural without wide-angle distortion. | Three.js `PerspectiveCamera(fov, aspect, near, far)` |
| 157 | **Isometric camera** | An angled top-down projection without perspective shrinking, keeping parallel lines parallel like a diorama. | Render the city builder with an orthographic camera positioned at (20, 20, 20) looking at the origin. | Three.js `OrthographicCamera` or CSS `rotateX(55deg) rotateZ(45deg)` |
| 158 | **Letterboxing** | Horizontal black bars frame the top and bottom of the viewport to establish a wide widescreen aspect ratio. | Animate two 10vh black bars in from top and bottom over 500ms when the cutscene begins. | CSS `aspect-ratio: 2.39 / 1` or fixed top and bottom bar elements |

## Shader building blocks

| # | Keyword | What you see | Paste this | Build with |
| --- | --- | --- | --- | --- |
| 159 | **UV coordinates** | These numbers tell each point on a surface which part of an image to show. | Wrap the soda label once around the can with its two ends meeting at the back. | Three.js `BufferGeometry.setAttribute` with `uv` and `Float32BufferAttribute` |
| 160 | **Vertex shader** | This program moves individual points of a shape before the computer draws its surface. | Lift the banner's free edge in a 12px wave every 2 seconds while keeping its left edge pinned. | Three.js `ShaderMaterial.vertexShader` and GLSL `sin` |
| 161 | **Fragment shader** | This program decides the color and transparency of each tiny piece of a drawn surface. | Shade the loading ring from transparent to solid blue over 270 degrees using each pixel's angle. | Three.js `ShaderMaterial.fragmentShader` and GLSL `atan` |
| 162 | **Value noise** | Random brightness values blend into each other to form soft patches. | Give the parchment background faint cloudy stains by blending random gray values spaced 48px apart at 6% opacity. | GLSL `floor`, `fract`, `smoothstep` and `mix` |
| 163 | **Worley noise** | Distances to nearby scattered points create a pattern of irregular cells. | Divide the stained glass panel into roughly 80 irregular cells with 2px dark borders. | GLSL `distance` and `min` over neighboring cell points |
| 164 | **Fractal Brownian motion** | Layers of random patterns at different sizes add fine detail to broad shapes. | Build the mountain silhouette from 5 layers of noise, doubling frequency and halving height with each layer. | GLSL `for` loop summing scaled noise samples |
| 165 | **Signed distance field** | Each value gives the distance to an outline and indicates which side it's on. | Cut a 36px circular hole through the ticket stub and trace its edge with a 1px white line. | GLSL `length`, `abs` and `smoothstep` |
| 166 | **Smoothstep** | A value changes gradually between two limits, easing gently at both ends. | Fade the radar sweep to zero opacity between 90px and 120px from its center. | GLSL `smoothstep` |
| 167 | **Domain warping** | Bending the coordinates before drawing a pattern makes straight lines swirl and buckle. | Bend the marble countertop's gray veins up to 18px sideways with a second layer of slow rolling noise. | GLSL `texture` with displaced `vec2` coordinates |
| 168 | **Linear interpolation** | Two values blend in direct proportion to a number you control. | Shift the battery icon from red at 10% charge to green at 90% in equal color steps. | GLSL `mix` and `clamp` |
| 169 | **Texture tiling** | One image repeats across a surface to cover a larger area. | Cover the café floor with 8 repeats of the tile image across and 6 down. | Three.js `RepeatWrapping` and `Texture.repeat` |
| 170 | **Polar coordinates** | Distance and angle from a center point replace horizontal and vertical positions. | Arrange 24 alternating cream and red wedges around the prize wheel's center with equal angular widths. | GLSL `length` and `atan` |
| 171 | **Ray marching** | The computer finds visible surfaces by stepping forward along each viewing line. | Draw the floating stone arch by taking up to 72 steps per viewing line, stopping within 0.002 scene units of stone. | GLSL `for`, `break` and a distance function |
| 172 | **Fwidth** | This estimates how much a value changes across one screen pixel. | Keep the compass markings crisp at every zoom level by softening each edge over about 1 screen pixel. | GLSL `fwidth` and `smoothstep` |
| 173 | **Swizzling** | You can rearrange a color's channels or reuse one channel several times. | Swap the portrait's red and blue channels across the rightmost 40% while leaving green unchanged. | GLSL `.bgr` on a color vector |
| 174 | **Dot product** | This measures how closely two directions match, useful for shading surfaces facing a light. | Brighten the moon's sunward slopes in proportion to their tilt toward the light, keeping 8% brightness on the dark side. | GLSL `dot`, `normalize` and `max` |
| 175 | **Step function** | The output jumps between two values when the input crosses a threshold. | Turn the webcam preview into pure black and white using a brightness cutoff of 0.55. | GLSL `step` |
| 176 | **Simplex noise (Perlin noise)** | Smooth random values rise and fall gently, giving natural shapes such as clouds, hills and smoke. | Drive the lava lamp's surface with 3D simplex noise at scale 1.5, moving through time at 0.2 units per second. | `createNoise3D` from `simplex-noise`, or a GLSL noise function |
| 177 | **Dissolve effect** | A surface burns or crumbles away in irregular patches until nothing is left. | Dissolve the defeated ghost over 900ms using a noise threshold, with a 4px orange edge where it vanishes. | GLSL `discard` and `smoothstep` on a noise value |

## 3D scene and materials

| # | Keyword | What you see | Paste this | Build with |
| --- | --- | --- | --- | --- |
| 178 | **Physically based rendering** | Materials respond to light according to surface properties such as roughness and metal content. | Render the brass door handle with metalness 1 and roughness 0.32 so reflections stay slightly blurred. | Three.js `MeshStandardMaterial`, `metalness` and `roughness` |
| 179 | **Normal map** | Tiny changes in reflected light suggest bumps without changing the object's outline. | Add fine leather grain to the satchel with a normal map scaled to 0.4 on both axes. | Three.js `MeshStandardMaterial.normalMap` and `normalScale` |
| 180 | **Displacement map** | Brightness in an image controls how far points move above or below a surface. | Raise the island terrain up to 14 meters using a grayscale height image on a grid with 256 subdivisions per side. | Three.js `PlaneGeometry`, `displacementMap` and `displacementScale` |
| 181 | **HDRI environment** | A panoramic image captures bright and dark surroundings that light objects and appear in reflections. | Light the perfume bottle with a studio panorama rotated 35 degrees so the brightest reflection falls along one side. | Three.js `Scene.environment`, `Scene.environmentRotation` and `EquirectangularReflectionMapping` |
| 182 | **Fresnel effect** | Surfaces look more reflective when viewed at a shallow angle. | Tint the force field cyan near its rim, increasing opacity from 5% head-on to 65% at grazing angles. | GLSL `pow` and `dot` with view direction and surface normal |
| 183 | **Instancing** | Many copies share one shape while keeping their own positions, sizes and rotations. | Scatter 800 copies of the pine model over the hillside at scales ranging from 0.7 to 1.3. | Three.js `InstancedMesh` and `setMatrixAt` |
| 184 | **Orthographic projection** | Objects keep the same apparent size no matter how far away they are. | Show the chessboard through an overhead camera spanning 10 board squares vertically with no perspective shrinkage. | Three.js `OrthographicCamera` |
| 185 | **Clearcoat** | A glossy outer layer adds sharp reflections over a duller surface. | Finish the electric guitar body with a full clearcoat layer at 0.12 roughness over paint at 0.45 roughness. | Three.js `MeshPhysicalMaterial.clearcoat` and `clearcoatRoughness` |
| 186 | **Transmission** | Light travels through a material so you can see objects behind it. | Make the ice cube transmit 90% of the light with roughness 0.18 to blur the fruit behind it. | Three.js `MeshPhysicalMaterial.transmission` and `roughness` |
| 187 | **Index of refraction** | This number controls how sharply light bends when entering a material. | Use a refractive index of 1.5 for the solid glass bead and give it a thickness of 2 scene units. | Three.js `MeshPhysicalMaterial.ior`, `transmission` and `thickness` |
| 188 | **Emissive map** | An image picks out areas that appear lit even in darkness. | Let only the spaceship's window strips shine at night using a white mask and amber emission at intensity 2. | Three.js `MeshStandardMaterial.emissiveMap`, `emissive` and `emissiveIntensity` |
| 189 | **Anisotropy** | Reflections stretch along a chosen direction like highlights on brushed metal. | Stretch the watch dial's highlights with anisotropy 0.8 and rotate the brushing direction by 45 degrees. | Three.js `MeshPhysicalMaterial.anisotropy` and `anisotropyRotation` |
| 190 | **Iridescence** | A thin surface layer changes color as the viewing angle changes. | Coat the beetle shell in shifting greens and purples with iridescence 0.9 and film thickness ranging from 300 to 500 nanometers. | Three.js `MeshPhysicalMaterial.iridescence`, `iridescenceThicknessMap` and `iridescenceThicknessRange` |
| 191 | **Flat shading** | Each face has a single surface direction, making individual facets clearly visible. | Keep all 20 triangular faces of the crystal distinct by shading each face separately. | Three.js `IcosahedronGeometry` and `MeshStandardMaterial.flatShading` |
| 192 | **Spotlight** | A cone of light illuminates a limited area like a stage lamp. | Aim a warm spotlight at the museum bust from 3 meters above with a 20 degree half-angle and 30% edge softness. | Three.js `SpotLight.angle`, `penumbra` and `target` |
| 193 | **Fog** | Distant objects gradually blend into a chosen color as they recede. | Hide the far end of the pier in gray mist starting at 15 meters and becoming opaque at 70 meters. | Three.js `Scene.fog` and `Fog` |
| 194 | **Toon shading (cel shading)** | Light falls in two or three flat bands, so a 3D model looks like a cartoon drawing. | Shade the robot mascot in three flat tones with a dark outline about 2px wide around its silhouette. | Three.js `MeshToonMaterial` with `gradientMap`, plus `OutlineEffect` |
| 195 | **Matcap** | One picture of a lit ball supplies all the shading, so no scene lights are needed. | Cover the abstract knot with a pearl matcap image so it looks softly lit without adding any lights. | Three.js `MeshMatcapMaterial` and `matcap` |
| 196 | **Shadow mapping** | Objects cast shadows on each other and on the ground from a light in the scene. | Let the sun cast soft shadows from the chess pieces onto the board, using a 2048px shadow map. | Three.js `castShadow`, `receiveShadow` and `light.shadow.mapSize` |
| 197 | **Three-point lighting** | A main light, a weaker fill light and a back light shape the subject clearly. | Light the headphones with a key light at intensity 3, a fill at 1 on the opposite side, and a back light at 2. | Three.js `DirectionalLight` or `RectAreaLight`, three instances |
| 198 | **Subsurface scattering** | Light passes a short way into skin, wax or leaves and makes them glow softly from within. | Let the candle's top 2cm glow warm orange where the flame shines through the wax, fading to cream below. | Three.js `MeshSSSNodeMaterial` with `WebGPURenderer` |
| 199 | **Caustics** | Bright rippling lines of light appear where water or glass focuses the light onto a surface. | Project moving light ripples onto the pool floor at 35% opacity, drifting 10cm per second. | Drei `<Caustics />`, or an animated Worley noise texture |

## Post-processing

| # | Keyword | What you see | Paste this | Build with |
| --- | --- | --- | --- | --- |
| 200 | **Bloom** | Light from bright areas spreads into nearby pixels as a soft halo. | Surround the neon diner sign with bloom at strength 0.7 and radius 0.35, limiting it to brightness above 1.0. | Three.js `UnrealBloomPass` |
| 201 | **Depth of field** | Objects near a chosen distance stay sharp while nearer and farther objects blur. | Focus on the wedding band 1.2 meters from the lens and cap background blur at 1% of the frame width. | Three.js `BokehPass` with `focus`, `aperture` and `maxblur` |
| 202 | **Chromatic aberration** | Red, green and blue edges separate slightly like light passing through an imperfect lens. | Split the arcade screen's red and blue edges by 2px in opposite directions near the corners only. | GLSL `texture` with separate channel offsets |
| 203 | **Tone mapping** | This compresses extreme brightness into a range the screen can display. | Preserve detail in the sunlit courtyard by applying ACES filmic tone mapping at exposure 0.85. | Three.js `ACESFilmicToneMapping`, `toneMapping` and `toneMappingExposure` |
| 204 | **Ambient occlusion** | Soft shadows collect where surfaces meet or block light from nearby surroundings. | Ground the desk lamp with subtle contact shadows sampled within 8 cm of each surface using 16 samples per pixel. | `SSAOEffect` from `postprocessing`, or Three.js `ao()` from `GTAONode.js` with `WebGPURenderer` |
| 205 | **Pixelation** | The picture breaks into large square blocks of uniform color. | Reduce the underwater game view to 4px square blocks while keeping the score text crisp. | Three.js `RenderPixelatedPass` |
| 206 | **Posterization** | Smooth color changes become distinct bands with sharp transitions between them. | Limit the concert poster to 5 levels per color channel for broad bands across the singer's face. | GLSL `floor` and `clamp` |
| 207 | **Screen space reflections** | Visible parts of the picture appear mirrored on shiny surfaces in the scene. | Reflect the streetlights in wet pavement at 45% opacity and fade reflections over 12 scene units. | Three.js `ssr()` from `SSRNode.js` with `WebGPURenderer` |
| 208 | **Edge detection** | Abrupt changes in brightness or distance become lines tracing shapes in the picture. | Trace the city skyline with a 1px white stroke wherever neighboring pixels differ sharply in brightness. | Three.js `SobelOperatorShader` and `ShaderPass` |
| 209 | **Afterimage** | Earlier frames linger faintly behind the current picture and fade with time. | Leave ghost copies of the dancing silhouette by retaining 88% of the previous image each frame at 60 fps. | Three.js `AfterimagePass` with `damp` |
| 210 | **Lens distortion** | Straight lines curve near the edges as if viewed through a wide lens. | Bow the security camera feed outward with barrel distortion reaching 16px at the edges of a 1080p frame. | GLSL `dot` and `texture` with radial coordinate offsets |
| 211 | **Color grading** | Adjusting colors across the whole image gives shadows and highlights a consistent look. | Cool the snowfield's shadows toward blue by 12% and warm its highlights toward peach by 6%. | Three.js `ShaderPass` with GLSL `mix` and `smoothstep` |
| 212 | **God rays** | Bright shafts of light seem to stream through gaps between dark objects. | Send sunbeams through the cathedral windows by averaging 48 samples toward the sun and blending the result at 20% opacity. | GLSL `texture` in a radial sampling loop |
| 213 | **Glitch effect** | The picture tears into shifted strips with split colors, like a faulty video signal. | Glitch the hacker title for 180ms every 4 seconds, shifting 5 horizontal strips by up to 12px. | Three.js `GlitchPass`, or CSS `clip-path` strips with `steps()` |
| 214 | **Lens flare** | Bright circles and streaks line up across the picture when the camera faces a strong light. | Add a faint flare with 4 circles when the sun enters the flight simulator's view, capped at 30% opacity. | Three.js `Lensflare` and `LensflareElement` |

## Particles and simulation

| # | Keyword | What you see | Paste this | Build with |
| --- | --- | --- | --- | --- |
| 215 | **Particle emitter** | A source releases small moving dots or shapes from a point or area. | Release 40 orange sparks per second from the welding tip within a cone 25 degrees wide. | Three.js `Points` with a spawn loop, or Phaser `add.particles()` |
| 216 | **Particle lifetime** | Each particle disappears a set time after it appears. | Assign each soap bubble a lifetime between 2 and 4 seconds and fade it during its final 300 ms. | GLSL `smoothstep` with particle age and lifetime |
| 217 | **Burst emission** | A group of particles appears all at once in response to an event. | Pop 32 paper stars outward from the reward badge in a single frame when the player levels up. | Three.js `Points` with `BufferGeometry.setDrawRange` |
| 218 | **Flow field** | An invisible map of directions guides moving particles along different paths. | Guide the autumn leaves through a grid of 32px cells with wind arrows turning gradually from east to south. | Browser `requestAnimationFrame` loop with `Math.cos` and `Math.sin` |
| 219 | **Curl noise** | Random swirling currents carry particles around bends without pulling them into clumps. | Swirl 600 dust motes around loose eddies about 90px wide at an average speed of 18px per second. | GLSL `vec2` from perpendicular differences of scalar noise samples |
| 220 | **Boids** | Each flock member avoids collisions, follows nearby neighbors and stays close to the group. | Flock 60 starlings together by matching neighbors within 80px and steering away from birds closer than 14px. | Three.js `Vector3.distanceToSquared`, `add` and `normalize` |
| 221 | **Fluid simulation** | A moving liquid or gas pushes nearby material along and forms eddies. | Stir blue ink through a water tank on a 256 by 256 grid with 20 pressure iterations per step. | WebGL2 `framebufferTexture2D` and GLSL `texture` for grid updates |
| 222 | **Cloth simulation** | A flexible sheet folds and sags as connected points pull on each other. | Pin the curtain's top row across 24 points and let 36 rows below it sway in a light breeze. | Three.js `PlaneGeometry` and `BufferAttribute.setXYZ` with distance constraints |
| 223 | **Trail** | A fading line records the recent path of a moving object. | Follow the comet with a tapered ribbon that narrows from 8px to zero over its last 40 positions. | Three.js `BufferGeometry` and `Mesh` with indexed triangles |
| 224 | **Gravity** | Objects gain downward speed as they fall through the scene. | Accelerate the platform hero downward at 1400px per second squared until the fall speed reaches 700px per second. | JavaScript `Math.min` and `requestAnimationFrame` with elapsed time |
| 225 | **Drag** | Moving objects lose speed as if pushing through air or water. | Slow the drifting submarine to half its current speed every 1.5 seconds after the engines cut out. | JavaScript `Math.pow` with elapsed seconds |
| 226 | **Restitution** | This controls how much speed an object keeps when it bounces. | Return the rubber ball from each floor impact with 75% of its incoming vertical speed. | Matter.js `Body.restitution` |
| 227 | **Spring force** | A stretched or compressed connection pulls objects toward their resting distance. | Connect the hanging lantern to its hook with a spring resting at 80px and a damping setting of 0.15. | Matter.js `Constraint.create` with `length`, `stiffness` and `damping` |
| 228 | **Collision detection** | The simulation notices when shapes touch so they can react. | Trigger a flash lasting 120 ms when the pinball first touches a bumper. | Matter.js `Events.on` with `collisionStart` |
| 229 | **Verlet integration** | Each object's last two positions determine how it continues moving. | Swing the grappling rope using 18 linked points whose movement carries over from the previous step at 99% strength. | JavaScript `Float32Array` for current and previous positions |
| 230 | **Rigid body simulation** | Solid objects tumble, slide and collide while keeping their shape. | Drop 12 wooden crates from heights between 2 and 5 meters and let them tumble into a pile. | Rapier `World.createRigidBody`, `RigidBodyDesc.dynamic` and `ColliderDesc.cuboid` |
| 231 | **Billboarding** | Flat images turn toward the camera so they always face the viewer. | Keep all 120 snowflake images facing the player's camera as it circles the cabin. | Three.js `Sprite` and `SpriteMaterial` |

## Game feel and game visuals

| # | Keyword | What you see | Paste this | Build with |
| --- | --- | --- | --- | --- |
| 232 | **Hit stop** | Game physics and animations freeze for a few frames on impact to make heavy hits feel forceful. | Pause combat updates for 65ms whenever the player's sword connects with a boss hitbox. | Game loop `hitStopTimer` skipping `update(dt)` while still rendering |
| 233 | **Screen shake** | The game viewport jolts briefly in random directions during explosions or hits to convey physical force. | Shake the game camera by up to 8px decaying linearly to 0 over 220ms when a grenade explodes. | Phaser `cameras.main.shake()`, or a decaying random canvas `translate()` |
| 234 | **Sprite sheet** | One image grid packs all animation frames of a character so the game swaps frames without reloading files. | Cycle through 6 frames of the 64x64 player run sprite sheet at 12 frames per second. | Canvas `ctx.drawImage()` source rectangles or Phaser `anims.create()` |
| 235 | **Coyote time** | A brief grace period lets players still jump right after walking off a platform ledge. | Allow the player sprite to trigger a normal jump for 110ms after leaving a platform edge. | Platformer `coyoteTimer` countdown in physics `update(dt)` |
| 236 | **Tilemap** | A grid of reusable small square art tiles builds large levels cleanly with low memory cost. | Render the dungeon floor from a 32x32px tileset grid with a separate collision layer for walls. | Phaser `make.tilemap()` or Tiled JSON rendered on HTML5 Canvas |
| 237 | **HUD (heads-up display)** | Fixed on-screen overlays show vital player stats like health, ammo, score, and minimap during play. | Pin a 180px health bar and score counter 20px from the top-left corner above the game canvas. | DOM overlay over `<canvas>` or Phaser fixed `setScrollFactor(0)` UI |
| 238 | **Camera follow deadzone** | A central box lets the player move slightly without shifting the camera, preventing jittery screen motion. | Keep the platformer camera still while the player stays inside a 120x80px center deadzone, then lerp smoothly. | Phaser `camera.setDeadzone(120, 80)` or clamped camera target logic |
| 239 | **Telegraphing** | An enemy displays a clear visual windup before attacking so the player has time to dodge or block. | Flash a 140px red ground ring under the boss for 450ms before the slam hitbox activates. | State machine `windup` phase drawing warning Canvas shapes or sprites |
| 240 | **Input buffering** | The game remembers a button press made slightly too early and executes it the moment it becomes valid. | Queue the player's jump press for 120ms so pressing right before landing triggers an immediate jump. | Input `jumpBufferTimer` checked upon `isGrounded` transition |
| 241 | **Knockback** | A hit pushes the struck character backward, giving visual weight to attacks and creating breathing room. | Apply a 240px per second horizontal impulse away from the attacker decaying over 160ms on hit. | Velocity impulse vector with friction damping in physics `update(dt)` |
| 242 | **Damage flash** | A struck enemy or player turns solid white or red for a split second to confirm the hit. | Tint the goblin sprite solid white for 80ms each time a player projectile hits it. | Phaser 4 `setTint(0xffffff).setTintMode(Phaser.TintModes.FILL)` |
| 243 | **Floating combat text** | Small damage or heal numbers pop above a target, drift upward, and fade out cleanly. | Spawn a 18px bold damage number above the enemy that drifts up 28px and fades over 550ms. | Pooled Canvas text particles or PixiJS `Text` objects |
| 244 | **Hitbox** | An invisible collision rectangle or circle defines where attacks or hazards actually connect, often smaller than the art. | Set the player's damage hitbox to 20x32px centered inside the 32x40px sprite for fair dodging. | Axis-aligned bounding box (AABB) overlap check or Matter.js `Bodies.rectangle()` |
| 245 | **Nine-slice scaling** | A UI panel stretches its center and edges while keeping all four corners crisp and unstretched. | Scale the dialogue box to any width using 12px fixed corner slices so pixel borders stay sharp. | CSS `border-image-slice`, Phaser `nineslice()`, or PixiJS `NineSliceSprite` |
| 246 | **Ghost trail** | Fading copies of a sprite linger behind it during a dash or fast move to emphasize speed. | Drop a cyan 0.45 opacity copy of the dashing player sprite every 35ms fading out over 180ms. | Ring buffer of recent sprite poses rendered with decreasing `globalAlpha` |
| 247 | **Invincibility frames** | After taking damage, the player cannot be hit again briefly and blinks semi-transparently to signal safety. | Grant 900ms of damage immunity after a hit while toggling the player sprite opacity between 0.35 and 1 every 90ms. | Entity `invulnTimer` gating damage checks and alternating sprite alpha |
| 248 | **Idle animation** | A character breathes, blinks or shifts slightly while the player does nothing. | Make the wizard breathe with a 2px rise and fall every 1.8 seconds, and blink at random every 3 to 6 seconds. | Phaser `anims.create()` with `repeat: -1`, or a `Math.sin()` offset |
| 249 | **Skeletal animation (rigging)** | A hidden set of bones moves the character's body, so one model can run, jump and wave. | Blend the knight from the walk clip to the run clip over 250ms when speed passes 4 meters per second. | Three.js `AnimationMixer` with `crossFadeTo()`, or Spine for 2D |
| 250 | **Autotiling** | The game picks the right edge or corner tile for you, so terrain joins up cleanly. | Paint the grass islands with a 16-tile set that chooses edges and corners from each cell's four neighbors. | A 4-bit neighbor mask, drawn with Phaser `putTileAt()` |
| 251 | **Procedural generation** | Code builds the levels or scenery from rules and a seed number, so each one differs. | Generate a cave map of 80x50 cells from seed 1234, starting 45% filled and smoothing it in 5 passes. | A seeded random function with cellular automata or `simplex-noise` |
| 252 | **Juice** | Several small reactions stack on one action, so a simple input feels satisfying. | When the player collects a coin, scale it to 1.3 for 80ms, burst 8 sparks and bump the score text by 4px. | Phaser `tweens.add()` with `add.particles()` and a short sound |

## Rendering and performance

| # | Keyword | What you see | Paste this | Build with |
| --- | --- | --- | --- | --- |
| 253 | **Render target** | The computer draws a scene into an image that another surface can display. | Show the rear camera on the dashboard monitor through a separate 512 by 256 render target. | Three.js `WebGLRenderTarget` and `WebGLRenderer.setRenderTarget` |
| 254 | **Draw call** | One instruction asks the graphics processor to draw a group of shapes. | Keep the stadium crowd under 10 draw calls by grouping fans that share geometry and clothing materials. | Three.js `WebGLRenderer.info.render.calls` and `BatchedMesh` |
| 255 | **Level of detail** | Distant objects switch to simpler shapes because their smaller details become hard to see. | Switch the lighthouse from 20000 triangles to 4000 at 50 meters and 500 beyond 150 meters. | Three.js `LOD.addLevel` |
| 256 | **Texture atlas** | Several small images share one larger image so the renderer can use them together. | Pack the inventory's 64 item icons into one 1024px square texture with 4px padding around each icon. | Three.js `BufferGeometry.setAttribute` with per-vertex `uv` coordinates |
| 257 | **Device pixel ratio** | This tells how many physical pixels span one unit of screen layout. | Cap the product viewer's rendering ratio at 2 device pixels per CSS pixel on high density screens. | Three.js `WebGLRenderer.setPixelRatio` with `Math.min` and `window.devicePixelRatio` |
| 258 | **Compute shader** | The graphics processor updates many values in parallel before drawing the result. | Update 65536 asteroid positions on the GPU in 256 groups of 256 threads per simulation step. | WebGPU `GPUComputePassEncoder.dispatchWorkgroups` and WGSL `@compute` |
| 259 | **Frame budget** | This is the time available to finish one picture before the next is due. | Reserve 4 ms of the driving game's 16.7 ms frame budget for physics and measure each update. | Browser `performance.now` and `requestAnimationFrame` |
| 260 | **Frustum culling** | The renderer skips objects completely outside the camera's viewing area. | Split the orchard into 16 patches so the camera can skip drawing whole patches outside its view. | Three.js `Object3D.frustumCulled` and `BufferGeometry.computeBoundingSphere` |
| 261 | **Mipmapping** | Smaller copies of a texture reduce flicker and crawling patterns in the distance. | Generate progressively smaller copies of the 2048px road texture and blend between adjacent sizes as the road recedes. | Three.js `Texture.generateMipmaps` and `LinearMipmapLinearFilter` |
| 262 | **Anisotropic filtering** | Textures stay clearer on surfaces viewed at a shallow angle. | Sharpen runway markings near the horizon with up to 8 samples of anisotropic filtering where supported. | Three.js `Texture.anisotropy` and `WebGLRenderer.capabilities.getMaxAnisotropy` |
| 263 | **Multisample anti-aliasing** | Several coverage checks per pixel smooth the jagged outlines of shapes. | Smooth the diagonal edges of the rotating logo with 4 samples per pixel in its render target. | Three.js `WebGLRenderTarget.samples` |
| 264 | **Dynamic resolution** | The scene uses fewer pixels during busy moments to keep movement smooth. | Lower the battle scene's render scale by 10% after 15 consecutive frames over 20 ms, down to a 60% minimum. | Three.js `WebGLRenderer.setDrawingBufferSize` |
| 265 | **Depth testing** | The renderer checks which surface is closer so solid objects hide things behind them. | Hide the enemy marker behind solid walls by testing its depth while keeping it 0.2 meters above the helmet. | Three.js `Material.depthTest` and `Material.depthWrite` |
| 266 | **Backface culling** | The renderer skips the sides of triangles facing away from the camera. | Draw only outward faces of the 300 closed rock models lining the canyon. | Three.js `Material.side` set to `FrontSide` |
| 267 | **Ping-pong buffering** | Two images trade places each step so new results never overwrite values still needed. | Alternate between two 512px square buffers for the pond ripples, reading the previous wave heights while writing the next ones. | Three.js `WebGLRenderTarget`, `WebGLRenderer.setRenderTarget` and `ShaderMaterial` |
| 268 | **Fixed timestep** | The simulation advances in equal time increments even when drawing speed varies. | Advance the billiards table physics in fixed steps of 1/120 second with at most 8 updates per frame. | Matter.js `Engine.update` with a JavaScript time accumulator |
| 269 | **Object pooling** | Inactive objects wait for reuse so creating replacements causes fewer pauses. | Recycle a pool of 200 laser bolts by returning each bolt when it leaves the arena. | JavaScript `Array.pop` and `Array.push` |
