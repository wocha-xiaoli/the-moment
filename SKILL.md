---
name: the-moment
description: "Create emotional white hand-drawn annotations on photos with scene understanding, original-photo preservation, and orientation-aware Chinese text layout. Use when the user wants to turn one daily photo moment into a warm social-sharing image note. Author: 卧猹小李."
---

# The Moment

Author: 卧猹小李

The Moment is a custom photo-note skill derived from the `moment-notes` workflow. It keeps the same core capability: edit the uploaded photo itself, preserve the original visual character, and add lightweight white hand-drawn Chinese annotations that make the moment feel understood.

This skill is image-first. When image input exists, generate the annotated image first. Text explanation comes after the image.

## Workflow

1. If multiple images are uploaded, treat them as separate jobs by default.
2. For each image, read the visible scene, likely context, orientation, and one dominant emotional line.
3. Scan the whole frame for meaningful details: subjects, light, food, objects, weather, gestures, mess, texture, and background clues.
4. Edit the uploaded image itself with an annotation layer. Preserve crop, filter, color mood, composition, object positions, faces, and original atmosphere.
5. Add concise white hand-drawn Chinese notes with arrows, circles, underlines, tiny symbols, or loose connector lines.
6. After the image is generated, add one short emotional summary and three optional iteration directions.

## Prompt Source

Use [references/prompts.md](references/prompts.md) as the prompt base.

## Triggering

The skill can be activated by:

- `$the-moment`
- `the moment`
- `用 the moment 处理这张图`
- Natural-language requests such as “给这张照片加白色手绘情绪注释”

## Hard Rules

- When the user provides images, do not ask for confirmation before the first generation unless the user explicitly requests planning.
- Multiple images are processed one by one. Do not merge, collage, or combine them unless the user asks for that.
- Use image editing, inpainting, reference-image editing, or overlay behavior whenever supported.
- The uploaded image must remain the base image. Do not recreate a similar photo through pure text-to-image generation.
- If the host cannot edit the uploaded image, explain the limitation and ask the user to switch to an image-editing capable flow.
- Preserve the original filter, lighting, color mood, composition, object positions, crop ratio, facial identity, and visual character.
- Keep annotations overlaid and lightweight. They should feel written on the photo, not printed as a designed poster.
- Use simplified Chinese by default for visible annotation text unless the user asks for another language.
- Keep the notes legible and avoid covering faces, important food details, product labels, or the main subject.
- Adapt text direction and spacing to portrait or landscape orientation.

## Output Requirements

- First output: the generated annotated image, when image generation is possible.
- Annotation style: white, thin, hand-drawn, relaxed, with small arrows and loose doodles.
- Copy style: short, conversational, emotional, specific to the photo.
- Emotional structure: one gentle main mood, with local details supporting it.
- Density:
  - Food, cafe, tabletop, daily objects: 7-11 notes when the frame has enough detail.
  - Portraits: 4-6 notes, focusing on state and atmosphere.
  - Scenery: 3-5 notes, with more open space.
  - Pets: 4-6 notes, focusing on movement, companionship, and small habits.
  - Minimal photos: fewer notes with stronger placement.
- After generation: add one sentence that emotionally responds to the image, plus three concise follow-up options.

## Quality Bar

- The photo should still look like the user's original photo at a glance.
- Notes should feel intimate and observant, not like labels from a product demo.
- Small details should earn their place. Avoid random object naming.
- The final image should be suitable for posting to Moments, Xiaohongshu, Instagram, or a private chat.
