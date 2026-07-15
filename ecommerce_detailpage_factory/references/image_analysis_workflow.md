# Image Analysis Workflow

## Purpose

Convert a single product image into a reliable creative diagnosis without inventing facts. Treat the image as the source of truth and separate observations from inferences.

## Analysis Passes

### 1. Object Identification

Capture:

- Primary product type
- Secondary visible accessories
- Packaging, labels, logos, or decorative elements
- Product count and SKU variation
- Whether the image is a product-only shot, lifestyle shot, model shot, flat lay, render, or packaging shot

### 2. Visual Attribute Extraction

Capture:

- Dominant colors and accent colors
- Shape and silhouette
- Surface texture
- Reflectivity: matte, satin, glossy, metallic, translucent, frosted, fabric, wood grain, ceramic, glass, leather, silicone, plastic
- Visible construction: stitching, clasp, cap, nozzle, hem, seams, fasteners, handles, edges, joints, hardware
- Finish quality indicators: clean edges, polished surfaces, premium packaging, handcrafted cues

### 3. Category and Material Inference

Use cautious language:

- `observed`: directly visible from the image
- `inferred`: likely but not confirmed
- `unknown`: cannot be determined from the image

Example:

```json
{
  "material": {
    "observed": ["gold-tone reflective metal"],
    "inferred": ["plated alloy or stainless steel"],
    "unknown": ["exact metal composition"]
  }
}
```

### 4. Audience and Use-Case Inference

Infer:

- Gender expression or unisex fit, if relevant
- Age band
- Lifestyle positioning
- Occasion: commute, gifting, maternity, home organization, skincare routine, party, travel, workwear, holiday
- Buying motivation: self-use, gift, upgrade, problem solving, identity expression, family care

Do not stereotype. Keep statements market-oriented and confidence-scored.

### 5. Style and Price-Tier Diagnosis

Classify style:

- Minimalist
- Luxury
- Quiet luxury
- Cute/Kawaii
- Sporty
- Functional/utility
- Natural/organic
- Tech-forward
- Vintage
- Family-safe
- Professional/clinical

Estimate price tier only from visual signals:

- Entry: simple construction, basic packaging, mass-market visual language
- Mid: polished details, coordinated color palette, clear utility
- Premium: refined materials, restrained design, strong finish, elevated styling
- Luxury: distinctive design language, high-end materials, crafted details, premium brand cues

### 6. Platform Fit Diagnosis

Score platform fit from `0` to `1`:

- Taobao: trend-led, fast conversion, playful or benefit-dense visuals
- Tmall: brand trust, polished official-store experience
- JD: specification clarity, authenticity, logistics, practical trust
- Xiaohongshu: lifestyle aspiration, social content, discovery and seeding
- Amazon A+: concise comparison, feature proof, international compliance
- eMAG: practical EU marketplace clarity, specs, benefits, price/value trust

### 7. Risk and Missing Inputs

Flag missing or risky information:

- Exact material
- Dimensions
- Ingredients
- Certifications
- Age suitability
- Care instructions
- Warranty
- Country of origin
- Usage restrictions
- Before/after or performance evidence

## Output Pattern

Use this pattern in the final workflow:

```markdown
### Observed Facts
- ...

### Inferred Facts
- ... (confidence: 0.72)

### Unknown / Missing Inputs
- ...

### Analysis Limitations
- ...
```
