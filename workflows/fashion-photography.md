# Fashion Photography Workflow

[Home](../README.md)

A free editorial usage guide for [Bamboo Shadow Wall](../prompts/fashion-photography.md#bamboo-shadow-wall). This procedure has not been independently model-tested.

## Use case

a pale courtyard wall crossed by bamboo shadows.

## Inputs

Use a fictional adult description. For reference-based editing, supply only adult photographs you have permission to use. Replace any bracketed variables; inspect the complete prompt for conflicts.

## Complete prompt

```text
Create a 4:5 modern chinese portrait of [ADULT_SUBJECT]. Keep the person clearly adult, with believable proportions, distinctive facial features and natural skin texture.

Capture one moment: standing with shoulders relaxed and hands loosely joined, with a serene sideways gaze. Let posture, hands and gaze describe the same action; avoid a stiff catalog of poses.

The subject wears a sage jacket with knotted closures and plain trousers. Show plausible seams, fabric weight and folds, keeping the clothing construction consistent.

Place the subject in a pale courtyard wall crossed by bamboo shadows. Use 85mm lens, waist-up portrait; compose deliberately around the face and the intended amount of environment.

Light the scene with soft side daylight and clean negative space. Finish with ink gray, bamboo green and soft porcelain neutrals. Follow the specified setting, lighting, framing and color treatment as the single photographic setup; do not add a competing default setup.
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

Prompt by [liyue-aigc](https://github.com/liyue-aigc/female-portrait-director/blob/8cddecd6786d187688e8e89a1f606540186a962f/skill/routes/oriental/new-chinese.md), [MIT](https://opensource.org/license/mit). Copyright (c) 2026 李岳. English portrait recipe adapted from the source route; scenario, composition and wording modified. Workflow instructions are new editorial guidance, licensed CC BY 4.0; they are not upstream testing results.
