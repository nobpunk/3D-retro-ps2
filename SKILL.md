---
name: 3d-retro-ps2
description: "Write consistent PS2-era 3D image prompts for illustrations, memes, banners, profile pictures and screenshot reinterpretations. Use for 3D-retro-ps2, RenderWare-style prompts or requests like 'buat prompt gaya game PS2'."
license: MIT
---

# 3D-retro-ps2

Write a self-contained English image prompt for each idea. Explain the choices briefly in the user's language. Keep the same character design and late-PS2 visual style across a series. Use these defaults unless the user gives a different direction.

## Choose the inputs

- For a single illustration, object, vehicle, creature or location, work directly from the description. Include shape, colors, materials and signs of wear. A recurring character card is unnecessary.
- For a recurring subject, follow [Character consistency](references/characters.md) when establishing or changing the design. Reuse an approved card without asking again. Apply the expression and clothing rules only where relevant.
- For visual inputs, screenshot remakes, multi-panel memes or edits in Flow, read [Image references](references/images.md). Separate the character design, source composition and rendering style. Mention only images the user will actually supply to the generator. Text alone is enough for the default look.
- For purple dusk, dramatic raw PS2, no blur, no effects, faceted models, other eras or a newer world, use [Style variants](references/variants.md). Carry a chosen sky and lighting through the series, even in interiors.
- For batches, vary the camera, setting and action while preserving the chosen style. Give each idea a title, a hook, a local-language caption and a complete prompt. For current trends, verify time-sensitive hooks with recent sources and link them outside the prompts. If browsing is unavailable, label evergreen suggestions clearly.

## Compose the shot

Choose one format and replace the opening accordingly.

| Request | Opening | Composition |
| --- | --- | --- |
| Illustration or meme | `Square 1:1 image.` | Keep the subject sharp near the center, usually one sixth to one half of the frame height. |
| X header | `Ultra-wide 3:1 banner.` | Group subjects in the right third. Keep the lower left clear for the avatar, the upper left open for a title and all faces inside the middle horizontal band. A low sun belongs near the middle of the horizon. |
| Alternate banner | `Wide 5:2 banner.` | Apply the same safe zones. If explicitly centered, center the group and exclude off-center framing. |
| Profile picture | `Square 1:1 profile picture.` | Center a chest-up view with space for a circular crop, simple contrasting background and rim light. Keep glow and fringe off the face. Check readability at thumbnail size. |
| Vertical post | `Vertical 9:16 image.` | Keep the action inside the portrait frame. Preserve panel order on stacked memes. |

For a floating-head avatar, close the chin into a smooth shape and exclude neck, shoulders and body. For a different platform, follow its requested crop. For a 3:1 header, offer the 5:2 opening in the notes. If the generator lacks wide ratios, suggest starting at 16:9 with extra crop room.

After the format, use this opening for the standard look. Choose gameplay for action or first-person views and adapt the genre to the scene.

```text
An in-game cutscene screenshot from a late-generation 2005 PlayStation 2 open-world game built on the RenderWare engine, running on a PC emulator at a high internal resolution, so the old models and painted textures look crisp and clean, with smooth edges. The whole frame glows with heavy bloom and melts into a thick blur toward its edges, with only the subject sharp.
```

Use a wide field of view and name the in-game camera position. Try a low hero angle, one-point perspective, high aerial view, side tracking or over-the-shoulder framing. For dynamic scenes freeze an animation keyframe, tilt the camera slightly and use foreground dust or debris. Reserve close-ups for portraits, matching source crops or explicit requests.

## Build the look

Use simple volumes with painted detail. Give humans solid hair shapes, painted facial details and simplified fingers. For creatures use painted color zones and chunky paws or fins. Use crisp low-poly edges on vehicles and props, with painted wear and simple environment-map highlights. Give terrain repeating textures and hand-painted patches of unexpected color.

Default to sunny, high-key daylight. Outdoors use a saturated blue painted sky with towering painterly clouds unless the scene specifies another time or weather. Keep night scenes dark. Describe the light direction, warm and cool colors, shadow direction and exposure. Confine blur and color fringing to the area around the sharp focal point.

Keep this style paragraph stable within a series. Fill the lighting slot. Omit character and pose sentences for empty scenes or objects. Replace the ground shadow with a prop shadow when appropriate and omit it if no ground is visible. Adapt sky and light sources to the actual view.

```text
Genuine early-2000s console graphics. Characters are smooth, rounded mid-poly models with enough polygons for clean curves, simple readable silhouettes and no visible facets or boxy edges. Props and buildings are simpler low-poly models. One soft painted texture per model with baked shading and painted folds, matte surfaces, no fur or hair strands and no photoreal surface detail. Slightly stiff game-model pose. The level uses flat ground planes with repeating low-resolution textures, simple low-poly props, flat billboard sprites for plants, smoke, spray and crowds, and a painted skybox. Baked vertex lighting with [key light, direction, warm and cool colors, cast shadows], vivid saturated colors and a soft dark blob shadow under each grounded figure. The game's own post-processing creates intense dreamy bloom with big glowing halos bleeding into the surrounding colors, soft luminous haze over bright surfaces, a clear rainbow RGB fringe confined to blurred edges and corners, and thick distance haze. Very heavy depth-of-field blur leaves only a narrow band around the subject sharp. The nearest foreground, far background and all four edges melt into a thick smeared blur streaking outward toward the corners.
```

For fast movement only, add `A stronger radial speed blur races toward the edges and light streaks trail the motion. The subject stays sharp.` For calm shots exclude speed lines, light streaks and motion-blurred subjects.

## Deliver the prompt

Give one to three short sentences of context, then one fenced English block per idea in this order.

1. Format, era, camera and any applicable reference instructions.
2. Subject placement, action, pose, props, setting, secondary characters and crop constraints.
3. Identity, visible expression and permitted clothing when applicable.
4. Complete style paragraph with the chosen lighting and effects.
5. A final `Avoid:` line starting with scene-specific exclusions, followed by the relevant baseline terms below.

```text
modern AAA high-poly models, sharp high-resolution textures, photorealism, PBR materials, glossy plastic, individual fur or hair strands, ray-traced reflections, realistic shadows, clean CGI, cel shading, anime, clay render, washed-out colors, muddy lighting, heavy film grain, faceted characters, visible polygon edges on characters, logos, text, watermark, HUD
```

Remove conflicting terms. Exclude floating subjects without shadows only when grounded. Add lens flare rings for a visible sun, centered composition for a right-aligned banner, and busy backgrounds and corner details for avatars. If text is requested, quote only the exact short wording, exclude other lettering and suggest adding longer captions afterward.

Before sending, remove placeholders, missing image references, and contradictory positives and negatives. Keep notes outside the block. Include only useful attachment instructions, exact format swaps, changes to a source image or a caption in the user's language.
