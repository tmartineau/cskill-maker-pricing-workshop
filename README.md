# Maker Pricing Workshop

A Claude skill that ensures maker products are priced to actually make money. Sharp, numbers-driven pricing strategy adapted for Etsy, Amazon Handmade, Gumroad, Shopify, and maker marketplaces.

Part of the **Maker PDLC Suite** — a three-skill pipeline for taking maker product ideas from concept to launch:

1. [Maker Idea Lab](https://github.com/thomasmartineau/maker-idea-lab) — Generate and screen product ideas
2. [Maker Market Scout](https://github.com/thomasmartineau/maker-market-scout) — Validate demand and competitive landscape
3. **Maker Pricing Workshop** (this skill) — Determine pricing strategy and financial viability

## What It Does

The Maker Pricing Workshop acts as a numbers-driven pricing strategist, guiding you through a conversational workflow:

- **Product & cost discovery** — Builds the complete cost picture, verifying stated costs rather than accepting estimates at face value
- **Platform fee modeling** — Compares fee structures across platforms with specific calculations
- **Market positioning** — Anchors pricing against the right competitive tier, not the broad market
- **Pricing strategy** — Applies cost-plus, value-based, and market-based frameworks to recommend a specific price
- **Margin analysis & break-even** — Stress-tests margins, flags thin margins as decision points, and checks production capacity against income goals
- **Pricing structure** — Recommends launch pricing with future tier/bundle considerations

Produces a **Pricing Brief** with recommended price points, full margin analysis, and sensitivity scenarios.

## Core Philosophy

> The #1 way makers go broke is underpricing.

The skill is designed to catch the patterns that lead to underpricing: forgotten costs, unverified estimates, anchoring on mass-produced competitors, and drifting into thin margins without conscious awareness.

## Installation

Copy the `SKILL.md` and `references/` directory into your Claude skills folder:

```
~/.claude/skills/maker-pricing-workshop/
  SKILL.md
  references/
    stages.md
    artifact-formats.md
```

Or install the packaged `.skill` file from the dist/ folder.

## Usage

Start a conversation with language like:
- "What should I charge for my handmade candles?"
- "Help me figure out pricing for Etsy"
- "Am I charging enough for my custom portraits?"
- "Will I make money at this price?"
- "How do I price handmade products?"

Or hand off a Validation Brief from the Maker Market Scout to begin pricing directly.

## Suite Handoff

This skill accepts a **Validation Brief** from the Maker Market Scout. The Pricing Brief it produces can then be taken to the **Positioning Workshop** for messaging and market positioning.

## License

MIT
