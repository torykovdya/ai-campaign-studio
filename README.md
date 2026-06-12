# AI Campaign Studio

> Transform a brand brief into a complete visual campaign and launch asset system.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## What it does

Takes a brand or product brief and produces a full visual campaign:

- **Campaign Concept** — the big idea
- **Differentiation Strategy** — what to avoid and what visual territory to own
- **Color Palette** — 4–5 hex codes with names
- **Style Anchor** — a fixed prompt block copied verbatim into every generation to prevent style drift
- **Brand System** — typography, iconography, brand voice
- **6 Production-Ready Assets** — Profile Avatar, Banner, Website Hero, 3 Social Posts
- **Asset Mapping** — every asset linked to a specific business objective
- **Style Consistency Audit** — PASS/FAIL scores per category with overall score

The skill uses a **70/30 rule**: at least 70% of assets show concrete business context (product, service, outcome), maximum 30% abstract metaphor.

---

## Compatibility

| Environment | Status |
|-------------|--------|
| Claude Code | ✅ Compatible |
| Claude API | ✅ Compatible |
| Any SKILL.md-based agent with image generation | ✅ Compatible |

**Requirements:** Agent capable of multi-step reasoning + image generation via any model (DALL-E, Midjourney, Stable Diffusion, etc.). The skill uses the highest-quality available image model.

---

## Installation

### Claude Code

```bash
git clone https://github.com/torykovdya/ai-campaign-studio.git ~/.claude/skills/ai-campaign-studio
```

### Claude API / Custom Agent

Include `SKILL.md` as a system prompt. Image generation steps can be routed to any image model via tool calls.

---

## Project Structure

```
ai-campaign-studio/
├── SKILL.md                  ← main skill definition
├── description.md            ← short description
├── architecture.md           ← pipeline overview and design rationale
├── edge_cases.md             ← tested failure modes and fixes
├── examples/
│   └── example_1_coffee_brand.md
├── evals/
│   ├── evaluation_criteria.md   ← scoring framework with rubrics
│   └── iteration_notes.md       ← v1→v2→v3 evolution log
└── README.md
```

---

## How it works

```
User Brief (brand description, audience, tone)
    ↓
Step 1: Brand Analysis
    ↓
Step 1.5: Differentiation Strategy (avoid category clichés)
    ↓
Step 1.6: Business Visualization Strategy (services → visuals)
    ↓
Step 2: Creative Direction + Style Anchor (fixed, reusable)
    ↓
Step 2.5: Brand System (typography, iconography, voice)
    ↓
Step 3: Asset Planning (6 assets, each mapped to business objective)
    ↓
Step 4: Asset Generation (Style Anchor copied verbatim into every prompt)
    ↓
Step 5: Style Consistency Audit (PASS/FAIL per category)
    ↓
Final Output: Complete Launch Asset Package
```

---

## Key design decisions

| Decision | Why |
|----------|-----|
| Style Anchor as fixed reusable block | Prevents style drift between assets — the #1 failure mode in multi-image generation |
| Differentiation Strategy before creative direction | Forces deliberate distinction from category tropes instead of defaulting to them |
| 70/30 rule (concrete vs abstract) | Abstract AI imagery is visually impressive but communicates nothing specific |
| Asset Mapping to business objectives | Ensures every generated asset has a specific deployment context |
| Scored Style Consistency Audit | Makes consistency measurable and improvable across iterations |

Full rationale: [architecture.md](architecture.md)

---

## Evaluation

Tested on 1 brand with quantitative scoring across 6 dimensions.

| Test Case | Brand Coherence | Creative Distinction | Completeness | Prompt Quality | Style Consistency | Strategic Clarity | Overall |
|-----------|----------------|---------------------|-------------|---------------|------------------|------------------|---------|
| Coffee Brand | 9.4 | 9.0 | 8.5 | 9.0 | 9.4 | 10 | **9.2** |

Pass threshold: ≥ 7.0. Scoring framework: [evals/evaluation_criteria.md](evals/evaluation_criteria.md)

---

## License

MIT — use freely, modify, publish.
