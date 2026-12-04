# Professional Headshots Workflow

[Home](../README.md)

A free editorial usage guide for [Selfie to professional headshot](../prompts/professional-headshots.md#pictcraft-image-to-image-headshot-portrait-1). This procedure has not been independently model-tested.

## Use case

Headshots and portraits.

## Inputs

Use a fictional adult description. For reference-based editing, supply only adult photographs you have permission to use. Replace any bracketed variables; inspect the complete prompt for conflicts.

## Complete prompt

```text
Use only fictional adults or reference photos of adults you are authorized to edit.

Turn this selfie into a professional LinkedIn headshot: navy blazer over a white shirt, plain soft grey background, soft front light, head and shoulders, looking at the camera. Keep the face exactly the same.
```

## Parameters

No aspect ratio is specified in the source record; choose a crop appropriate to the intended use. Model suggestions: ChatGPT, Gemini (unverified). No seed, step count or guidance scale is established. Photographic camera terms are visual instructions.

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

Prompt by [PictCraft](https://github.com/vicmini/awesome-image-to-image-prompts/blob/70d192a702a7bba6edea29fc5428318d4ecea972/prompts.json), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Copyright (c) 2026 PictCraft (https://pictcraft.com). Original English prompt retained; adult/authorized-reference usage instruction prepended. Prompt text adaptation only; separately attributed upstream example images are redistributed unchanged. Workflow instructions are new editorial guidance, licensed CC BY 4.0; they are not upstream testing results.
