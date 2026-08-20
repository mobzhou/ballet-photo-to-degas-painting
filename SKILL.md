---
name: ballet-photo-to-degas-painting
description: Transform an attached or local ballet photograph into a soft, atmospheric Degas-inspired oil painting while preserving the dancer's identity, pose, costume, staging, and composition. Use when the user asks to turn a ballet, ballerina, dance rehearsal, stage, or dance-class photo into an Edgar Degas-inspired painting, French Impressionist ballet artwork, or late-19th-century oil painting.
---

# Ballet Photo to Degas Painting

Convert a supplied ballet photograph into a luminous, painterly, Degas-inspired image through the built-in image-generation editing workflow. Keep this skill method-only: do not bundle, copy, or retain user photos or generated portraits inside the skill.

## Workflow

1. Identify the edit target.
   - Use an attached or previously generated image directly.
   - If the target is a local file, inspect it with `view_image` before editing.
   - If no source image is available, ask the user to attach or identify one; do not invent an unrelated dancer.
2. Inspect dancer count, identities, pose, costume, crop, viewpoint, setting, lighting direction, reflections, and important props.
3. Treat the request as `style-transfer`, with the photograph as the content authority.
4. Use the built-in `image_gen` tool.
   - For a local target, pass only the target through `referenced_image_paths` unless the user supplies separate style references for that request.
   - For conversation images, use the smallest sufficient `num_last_images_to_include` value.
   - Never provide both mechanisms.
   - Label every image role explicitly as edit target, content reference, or style-only reference.
5. Build the prompt from the method below, adapting only details supported by the source or requested by the user.
6. Inspect the result for pose fidelity, anatomy, unwanted people or props, spectral skin, excessive sharpness, global blur, and mechanical texture.
7. If necessary, make one targeted follow-up edit that corrects only the observed drift and repeats all invariants.
8. Return the image inline. Do not persist the user's source or generated portrait inside this skill unless the user explicitly requests that storage.

## Prompt Scaffold

```text
Use case: style-transfer
Asset type: fine-art image
Primary request: Transform the supplied ballet photograph into a late-19th-century French Impressionist oil painting inspired by Edgar Degas's ballet rehearsal and stage pictures.
Input image: Treat the supplied photograph as the content authority.
Subject: Preserve the same dancer or dancers, recognizable identity, natural body proportions, exact pose and gesture, costume design and coverage, and relationships between figures.
Scene/backdrop: Preserve the original setting, spatial arrangement, crop, viewpoint, reflections, and important props. Simplify their rendering rather than changing their content.
Style/medium: Create luminous atmospheric softness with visible physical oil paint, pastel-informed color, loose broken brushwork, selective scumbling, soft dry-brush, thin veils, rubbed passages, and lost-and-found contours. Keep the dancer bodily present and readily legible while allowing architecture, reflections, and secondary details to dissolve more freely.
Edge hierarchy: Preserve the pose through silhouette, balance, and the long action lines of the limbs. Keep only intermittent sharper accents around the supporting foot, dominant costume mass, face orientation, and essential limb contours. Let other contours appear, disappear into adjacent color, and reappear. Create softness through painterly omission and merged passages, not a blur filter.
Color palette: Use smoky blue-gray, subdued celadon, warm ivory, muted ochre, tobacco, charcoal, and pearly gold light, with sparse dusty rose, mauve, and soft violet accents in reflections and neutral areas. Keep exposed skin warm and alive, and keep dark costume masses distinct. Favor restrained warm-cool vibration over literal photographic gray or saturated complementary grading.
Lighting/mood: Translate existing light into soft studio or theatrical illumination with quiet rehearsal-room intimacy, luminous reflections, and gently merged shadows.
Composition/framing: Keep the source orientation, aspect ratio, camera angle, crop, and placement of every dancer unless the user requests a change.
Texture: Vary stroke scale and direction across the canvas. Use broad scumbles in open planes, medium broken strokes around forms, and a few directional accents following the dancer's gesture. Keep the surface visibly worked without repetitive or uniformly embossed marks.
Constraints: Change the visual medium and painterly treatment only. Preserve dancer count, identity, anatomy, pose, costume coverage, crop, and scene content. Keep the result recognizably based on the source while allowing facial features, fingers, clothing folds, and architectural detail to remain economical.
Avoid: added or missing people; invented tutus, props, mirrors, or scenery; altered pose; extra limbs or digits; warped hands or feet; photographic sharpness; crisp architecture; hyper-detailed face or fingers; washed-out monochrome; muddy sepia; pallid gray or corpse-yellow skin; hollow eyes; transparent or glowing limbs; skin, costume, and background collapsing into one value; excessive abstraction; global haze; Gaussian blur; low-resolution smearing; heavy impasto; palette-knife ridges; all-over grain; pebbled texture; repetitive micro-strokes; plastic digital rendering; text; signature; frame; border; watermark.
```

## Adaptation Rules

- Preserve source content aggressively. Do not introduce dancers, tutus, scenery, objects, or reflections that are absent from the photo.
- Preserve structure without demanding uniform clarity. Use silhouette and action line to carry the pose; let most internal and environmental edges remain incomplete.
- Keep the dancer more legible than the room. For full-body images, prioritize balance, feet, hands, and limb direction. For close portraits, retain enough facial structure and warmth for identity and expression.
- Keep human vitality. Separate warm skin, light tights or costume, dark costume masses, and cooler room planes through value and temperature. Never achieve softness by bleaching the dancer.
- Keep color restrained and integrated. Reinterpret neutral source colors modestly through blue-gray, celadon, ochre, ivory, dusty rose, and violet; avoid automatic vivid teal-orange recoloring.
- Keep brushwork physical but non-mechanical. Favor overlapping scumbles, dry-brush drag, thin layers, rubbed transitions, and varied broken strokes over thick ridges, uniform grain, or repeated texture stamps.
- Keep important modern studio elements recognizable but subordinate. Allow mirrors, ducts, fluorescent lights, windows, barres, clocks, and floor reflections to merge into broad atmospheric planes.
- Do not copy the composition of a specific Degas artwork. Translate general observational gesture, edge hierarchy, color atmosphere, and painterly omission to the supplied photo.
- Treat any user-supplied style image as request-scoped input only. Do not copy it into this skill or future outputs unless the user explicitly asks.
- If the first result is too sharp, request more lost edges and broader merged passages without reducing pose legibility. If it is ghostly, restore warm skin, darker costume anchoring, and value separation rather than sharpening everything.

## Completion Check

Before finishing, verify that the output:

- contains the same dancer count and recognizable subjects;
- preserves pose, anatomy, costume, crop, viewpoint, and major scene elements;
- reads as a physical Impressionist oil painting rather than a photo filter;
- combines luminous softness with a natural, present dancer;
- uses selective focus and lost-and-found contours instead of uniform sharpness or global blur;
- maintains warm skin and clear separation between figure, costume, and room;
- shows varied layered brushwork without all-over grain, repeated embossed marks, or heavy impasto;
- contains no added text, signature, frame, border, or watermark;
- leaves no user photo or generated portrait stored in the skill directory.
