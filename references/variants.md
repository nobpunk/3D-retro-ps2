# Style variants

Treat requests as modifications to the full prompt. Update the opening, scene, style paragraph and exclusions together. Apply the most specific user instruction first. Keep lighting choices separate from mesh detail and effects.

## Purple dusk · langit ungu

Carry this choice through a series. If adapting a daytime source, mention the shift in time of day and keep the key light on the same side. For a banner, keep a visible low sun near the middle of the horizon, clear of the right-hand subject.

When the sky is visible, add this to the setting and adapt the subject name.

```text
Thin, soft veils of mist drift across the painted skybox in translucent layers. Their sunlit parts glow peach-coral and fade into lilac with pale gold shining through. The dusk sky grades from deep, dark, richly saturated indigo-violet at the top, much darker than the subject, through vivid rose pink to glowing orange at the horizon.
```

Use a low golden key light from a named side. Describe orange-gold rim light, long soft shadows and deep violet shade on the subject and ground. Exclude dense puffy clouds, hard cloud edges, grey clouds, bright blue daylight, pale lavender sky and washed-out purple. If the subject blends into the sky, darken the top to royal purple with a hint of magenta.

When the sky is outside the crop, including interiors and downward views, omit all sky descriptions and skybox geometry. Name the opening through which light enters, such as a train window. Keep practical lamps or screens. Use this lighting instead.

```text
Low golden dusk light from [opening or direction] paints [surfaces] orange-gold and throws [shadows]. Violet and rose-pink light fills the shade. Shadowed sides fall into deep violet while bright areas glow peach and gold.
```

Exclude cold white daylight and flat grey daylight. For a sky-only correction on a liked result, ask to deepen just the upper sky to saturated indigo-violet while preserving the subject, clouds, horizon, sun, camera and exposure.

## Effects and geometry

- **Tanpa blur / sharp background.** Remove all positive blur wording, including the opening, radial streaks and smeared edges. Keep distance haze, bloom and a fine RGB fringe confined to corners. Exclude depth of field, background blur, motion blur and bokeh. Convey movement with pose, perspective and debris.
- **Tanpa efek / tanpa bloom / no post-processing.** Replace the emulator opening with a native console screenshot. Use simple low-detail props, soft painted textures, baked vertex colors, crude projected shadows, mild aliasing and slightly washed-out warm console colors. Use faceted forms unless a smooth design is specified. Remove competing style and exclusion terms. Exclude bloom, RGB fringing, depth of field, motion blur, glow, lens flare and other overlays. If the user asks to remove only bloom, keep the remaining effects.
- **Raw PS2 / dramatis.** Open with a raw unedited console capture of a 2005 game. Keep smooth mid-poly characters and soft painted textures. Use one strong key, a hard glowing rim, deep saturated shadows and flat light-shaft sprites through dust or haze. Increase bloom to huge halos with highlights blowing out to soft white. Exclude weak bloom, flat lighting, photographic terrain and crisp modern textures. Respect any explicit effect exclusions.
- **Lebih low poly / asli 2004.** Switch to an upscaled native-resolution 2004 console capture with faintly jagged edges, limited flat polygon faces and one blurry painted texture per model. Remove smooth-curve instructions and exclusions against visible facets.
- **Tidak terlalu kotak / less blocky.** Keep curves and silhouette clean on the subject. Exclude boxy geometry, visible facets and jagged character edges. Keep painted low-resolution textures and the simpler level.
- **PS1.** Replace the era and construction with late-1990s faceted meshes, unfiltered 32–128 pixel textures, affine warping, ordered dithering and heavy fog. Remove the emulator polish.
- **Dreamcast arcade.** Use a bright early-2000s arcade screenshot with clean low-poly shapes, flat-color textures, saturated baked colors and simple specular highlights.
- **CRT or letterbox.** Add only if requested or intrinsic to a source capture. Use a removable sentence for fine scanlines, slight color bleed and dust. For letterbox, reserve thick black bars above and below the active frame.

## Newer world around a PS2 subject

For “kualitas background sama” with a more modern source, make the change explicit. Open with an early-2000s character in a newer open-world game. Replace the usual construction and level sentences with the following.

```text
The character is a late-generation PlayStation 2 model with a smooth mid-poly silhouette, one soft painted texture, baked shading, matte surfaces and a slightly stiff pose. The surrounding world resembles a detailed 2013 open-world game with crisp building textures, detailed vehicles, street furniture, trees and hard sunlight shadows.
```

Adapt the sunlight for the requested scene. Keep the chosen effects. Scope exclusions against high-resolution textures, glossy materials and modern geometry to the character. Exclude low-detail buildings. For a new location, take only the quality, framing and light from the setting reference and describe the new place independently.
