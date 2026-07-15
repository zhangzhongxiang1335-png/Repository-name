# AI Commercial Photography Prompt Engineering Best Practices

## Prompt Philosophy

A production prompt should read like a commercial photography brief. It must define the product, scene, lighting, lens, texture behavior, styling, and post-production direction. Avoid vague aesthetics unless paired with concrete execution details.

## Still Image Prompt Structure

Use this structure for Nano Banana Pro, Midjourney, and Flux:

```text
[Product identity], [visible design details], photographed as [shot type] for [platform/category].
Composition: [angle, crop, product placement, negative space].
Set design: [background, surface, props, environment].
Lighting: [key light, fill, rim, diffusion, reflections].
Camera: [camera class], [lens focal length], [aperture/depth of field].
Styling: [model/hand/wardrobe/props if any].
Material realism: [metal reflection, fabric weave, skin-safe texture, glass refraction, powder texture].
Commercial finish: [retouching, color grade, shadow, highlights, clean edges].
Avoid: [distortion, wrong text, extra logos, plastic skin, fake reflections, melted details, over-sharpening].
Aspect ratio: [ratio].
```

## Veo Video Prompt Structure

```text
Create a [duration] commercial product video for [platform].
Scene: [environment and product placement].
Camera movement: [dolly, slider, macro push-in, orbit, handheld note-style].
Action: [hand interaction, material reveal, model wearing, routine use].
Lighting continuity: [softbox, daylight, practicals, reflections].
Product rules: keep product shape, color, logo placement, material, and scale consistent with the reference image.
End frame: [marketplace-ready hero frame with clean negative space].
Avoid: [warping, unreadable labels, extra fingers, changing SKU, impossible motion].
```

## Platform Visual Notes

- Taobao: bold layouts, fast benefit recognition, bright but controlled color, strong headline space.
- Tmall: premium official-store polish, brand-centered, high finish quality.
- JD: clean technical clarity, specs-friendly backgrounds, practical trust.
- Xiaohongshu: lifestyle-native, soft editorial scenes, credible everyday use, not over-produced.
- Amazon A+: clean white/neutral modules, concise visual hierarchy, compliant benefit imagery.
- eMAG: practical scene clarity, product/value focus, EU-friendly neutral visuals.

## Category Visual Notes

- Jewelry: macro lens, controlled specular highlights, skin interaction, velvet/stone/silk props, avoid fake gemstones and warped prongs.
- Fashion: fabric drape, movement, real garment fit, natural skin, wardrobe styling, avoid mannequin-like body distortion.
- Beauty: texture swatches, clean packaging, bathroom/vanity scenes, ingredient visuals only when accurate.
- Baby products: warm family-safe lighting, calm colors, realistic scale, no unsafe sleep/use scenarios.
- Home products: spatial context, material scale, room styling, functional use, clean shadows.

## Negative Prompt Library

Use as relevant:

- distorted product shape
- incorrect logo or unreadable text
- extra product variants not requested
- fake certification badges
- medical claims shown as text
- melted edges
- plastic skin texture
- extra fingers
- inconsistent scale
- over-saturated neon color
- harsh AI glow
- unrealistic reflections
- cluttered background
- cheap stock-photo look
