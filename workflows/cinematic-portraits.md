# Cinematic Portraits Workflow

[Home](../README.md)

A free editorial usage guide for [Apartment Doorway Still](../prompts/cinematic-portraits.md#apartment-doorway-still). This procedure has not been independently model-tested.

## Use case

a dark apartment doorway with a textured plaster wall.

## Inputs

Use a fictional adult description. For reference-based editing, supply only adult photographs you have permission to use. Replace any bracketed variables; inspect the complete prompt for conflicts.

## Complete prompt

```text
Create a 4:5 low-key cinematic portrait of [ADULT_SUBJECT]. Keep the person clearly adult, with believable proportions, distinctive facial features and natural skin texture.

Capture one moment: pausing at the threshold with shoulders slightly turned, with a watchful glance toward the room. Let posture, hands and gaze describe the same action; avoid a stiff catalog of poses.

The subject wears a slate-blue cotton shirt and black trousers. Show plausible seams, fabric weight and folds, keeping the clothing construction consistent.

Place the subject in a dark apartment doorway with a textured plaster wall. Use 50mm lens, waist-up film-still framing; compose deliberately around the face and the intended amount of environment.

Light the scene with one weak continuous side light with minimal facial bounce and readable shadows. Finish with low-saturation warm browns, controlled highlights and fine grain. Follow the specified setting, lighting, framing and color treatment as the single photographic setup; do not add a competing default setup.
```

## Parameters

Requested aspect ratio: 4:5. Model suggestions: ChatGPT, Midjourney, DALL-E (unverified). No seed, step count or guidance scale is established. Photographic camera terms are visual instructions.

## Steps

1. Select an image generator; use an editing interface if the prompt needs an input photo.
2. Fill in the subject and clothing details without contradicting the scene.
3. Paste the prompt and set the requested crop if your interface offers it.
4. Inspect facial details, hands, lighting and background. Change one instruction at a time.
5. Save the model version, settings and actual outcome locally if you want a repeatable test record.

## Troubleshooting

- Plastic skin: ask for natural texture and reduce beauty-retouch language.
- Conflicting light or clothing: keep one coherent setup and remove competing instructions.
- Identity drift in editing: restate the features to preserve and reduce the requested changes.
- Distorted hands: simplify the action or use a tighter crop.

## Source and license

Prompt by [liyue-aigc](https://github.com/liyue-aigc/female-portrait-director/blob/8cddecd6786d187688e8e89a1f606540186a962f/skill/routes/cinematic/low-key-cinematic-photography.md), [MIT](https://opensource.org/license/mit). Copyright (c) 2026 李岳. English portrait recipe adapted from the source route; scenario, composition and wording modified. Workflow instructions are new editorial guidance, licensed CC BY 4.0; they are not upstream testing results.
