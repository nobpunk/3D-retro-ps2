# Image references and remakes

## Assign roles before writing

A character image supplies design. A style image supplies rendering. A scene image supplies composition and light. A source inspected in chat can be described fully in text even if the generator will never see it. Write attachment instructions only for images the user plans to include at generation time. Label roles by actual order and brief descriptions.

| Generator receives | Prompt treatment |
| --- | --- |
| Text only | Use the standard opening and complete style paragraph. Describe all visible details directly. |
| Character only | Take the subject's shape, proportions, colors and face from the attached image. Specify the PS2 look in words. |
| Style only | Refer to the attached style image in the singular. Keep the subject and location from the written description. |
| Character then style | Use the two-image wording below. Reverse the order if needed. |
| Scene only or extra scene | Identify the scene by its content. Name the composition, light, perspective and props to keep, plus anything being replaced. |

```text
From the first image, take only the character's design, including shape, proportions, colors and face. Ignore its rendering, polygon count and lighting. From the second image, take only the bloom, blur, color fringe, grading, model construction and painted textures. Ignore its characters, props, setting and light direction. Build the scene from the description below.
```

Substitute the character name and adapt for vehicles or environments. If an image is unavailable, describe the intended style in words. Never imply that an image has already been attached by the skill.

## Choosing an optional style image

Use a user-provided example with the needed visual cues. Match a style image by its content rather than by filename.

| Scene | Useful visual cues |
| --- | --- |
| Aerial action | Pale cyan sky, soft glowing exhaust, tiny hazy city blocks |
| Ground-level perspective | Orange cracked earth, blue sky, long shadows and smeared foreground edges |
| Mountain banner or dusk | Sharp silhouette, colorful painted rocks, blurred sides and a valley fading into haze |
| Newer world | Sunlit street, bright pavement and detailed distant buildings |
| Dreamlike scene | Pastel clouds, heavy foreground blur and an RGB fringe around the corners |

If the generator copies unrelated scenery, remove the style image and its sentence. Renumber remaining references and keep the full text style paragraph.

## Reinterpreting a screenshot

1. Identify the visual joke, frame ratio, camera height, horizon, leading lines, pose, relative scale and important props. For multiple panels specify the layout, divider and subject placement in each panel.
2. Match key light position relative to camera, lit side, shadow length and hardness, temperature, exposure, haze and sky. Preserve these in the lighting slot unless the user requests a change. Purple dusk keeps the original light direction with a lower sun.
3. Use the chosen character in the lead role and generic supporting figures where needed. Fit the action to the character's anatomy. Keep signature items. Discard incidental costume details, watermarks, brand marks and platform controls. Preserve requested short text. Use plain props and original designs.
4. Rebuild the setting with low-poly geometry, painted details and sprite effects. For fire use low-resolution glowing sprites and billboard smoke. For a visual gag involving danger, keep bystanders out of harm's way and offer a harmless prop swap when useful.
5. Briefly explain the important changes outside the prompt. If the user wants a new location with the same quality, retain camera, exposure and grading, then describe a different layout, architecture and props explicitly.

## Targeted edits in Flow, Nano Banana or similar tools

If the generator has a separate aspect ratio control, remind the user to set it as well. For an existing result with weak effects, use a focused edit instead of restating the full scene. With only the result attached, use the following.

```text
Keep the same subject, expression, pose, camera, objects, colors and light. Increase only the game's post-processing. Give bright areas much larger glowing bloom halos. Push the blur further on all four sides, keeping the subject sharp. Add a clear rainbow color fringe to the blurred edges alone.
```

If a second style image is supplied, add `Match the strength of those effects in the second image.` Omit effects the user disabled.
