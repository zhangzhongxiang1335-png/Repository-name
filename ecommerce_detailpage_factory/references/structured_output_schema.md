# Structured Output Schema

## Required JSON Shape

The skill must output valid JSON matching this shape as closely as possible:

```json
{
  "skill": "ecommerce_detailpage_factory",
  "version": "1.0.0",
  "input_summary": {
    "platform_requested": "auto",
    "platform_selected": "tmall",
    "secondary_platform": "xiaohongshu",
    "category_template": "jewelry",
    "language": "zh-CN"
  },
  "image_analysis": {
    "observed_facts": [],
    "inferred_facts": [
      {
        "fact": "",
        "confidence": 0.0
      }
    ],
    "category": {
      "value": "",
      "confidence": 0.0
    },
    "materials": {
      "observed": [],
      "inferred": [],
      "unknown": []
    },
    "style": {
      "value": "",
      "confidence": 0.0
    },
    "target_audience": {
      "value": "",
      "confidence": 0.0
    },
    "platform_fit_scores": {
      "taobao": 0.0,
      "tmall": 0.0,
      "jd": 0.0,
      "xiaohongshu": 0.0,
      "amazon_a_plus": 0.0,
      "emag": 0.0
    },
    "analysis_limitations": [],
    "missing_inputs": []
  },
  "copywriting": {
    "title": "",
    "subtitle": "",
    "selling_points": [],
    "emotional_hooks": [],
    "pain_points": [],
    "objections_and_rebuttals": []
  },
  "detail_page": {
    "modules": [
      {
        "name": "hero_banner",
        "goal": "",
        "headline": "",
        "subheadline": "",
        "body_copy": "",
        "visual_composition": "",
        "image_prompt_intent": "",
        "trust_or_proof_cue": "",
        "cta_or_transition": ""
      }
    ]
  },
  "ai_image_prompts": {
    "nano_banana_pro": {
      "main_image": [],
      "model": [],
      "scene": [],
      "detail_shot": []
    },
    "midjourney": {
      "main_image": [],
      "model": [],
      "scene": [],
      "detail_shot": []
    },
    "flux": {
      "main_image": [],
      "model": [],
      "scene": [],
      "detail_shot": []
    },
    "veo": {
      "main_video": [],
      "lifestyle_video": [],
      "detail_video": []
    }
  },
  "compliance": {
    "claim_guardrails": [],
    "compliance_risks": [],
    "platform_fit_warning": null
  },
  "reshoot_recommendations": [],
  "markdown_export": ""
}
```

## Markdown Export Shape

```markdown
# Ecommerce Detail Page Workflow

## Executive Creative Diagnosis

## Image Analysis

## Platform Strategy

## Conversion Copy

## Detail Page Structure

## AI Image Prompt Pack

### Nano Banana Pro
### Midjourney
### Flux
### Veo

## Compliance and Missing Inputs

## Reshoot Recommendations
```
