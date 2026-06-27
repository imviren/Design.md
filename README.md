# Design.md

**250+ brand design systems, documented for AI agents and humans.**

Each file in this repository captures the design language of a well-known website — colors, typography, spacing, components, and design philosophy — in a format that both AI coding agents (Claude Code, Cursor, Copilot) and humans can read and apply.

## The Format

Every `DESIGN.md` file follows a dual-format approach:

1. **YAML frontmatter** — Machine-readable design tokens (Google DESIGN.md spec compatible). Declares exact hex values, font stacks, spacing scales, and component properties.
2. **Markdown prose** — Human-readable narrative explaining the design philosophy, usage rules, do's and don'ts, responsive behavior, and known gaps.

## How to Use

**With an AI coding agent:**
```
tell your agent: "Build a landing page using @path/to/brand.DESIGN.md — match the colors, typography, and spacing exactly."
```

**For reference:**
Browse any file to understand how a brand approaches layout, typography, color, and component design.

## Categories

| Category | Count | Description |
|----------|-------|-------------|
| [SaaS / Product](design-systems/saas/) | 50 | Productivity tools, developer platforms, business software |
| [E-Commerce / DTC](design-systems/ecommerce/) | 75 | Online retail, direct-to-consumer brands |
| [AI / LLM](design-systems/ai-llm/) | 25 | AI platforms, language models, ML tools |
| [Fintech](design-systems/fintech/) | 20 | Payments, banking, crypto, financial services |
| [Automotive](design-systems/automotive/) | 15 | Car manufacturers, mobility brands |
| [Consumer Tech](design-systems/consumer-tech/) | 25 | Social media, entertainment, lifestyle apps |
| [Media / Editorial](design-systems/media-editorial/) | 20 | Publishing, journalism, content platforms |
| [Health / Wellness](design-systems/health-wellness/) | 20 | Fitness, supplements, personal care |

## Quality Standards

Every file in this repo has been enriched beyond source material with:

- Brand-specific spacing/radius values (not template defaults)
- Dark mode color tokens
- Animation timing specifications
- WCAG AA contrast verification
- Live-site spot-checking for color/font accuracy
- Honest "Known Gaps" documentation

See [QUALITY.md](QUALITY.md) for methodology.

## Sources

Designs are curated from multiple sources, enriched and validated:

| Source | Used For | License |
|--------|----------|---------|
| Live website analysis | All categories | Fair use of public design |
| [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | SaaS, AI, consumer tech | MIT — enhanced |
| [awesome-design-md-ecommerce](https://github.com/xjli360/awesome-design-md-ecommerce) | E-commerce | MIT — enhanced |
| [BrandColors](https://brandcolors.net/) | Color data | Public reference |

## License

MIT — the design tokens in this repo describe publicly observable facts about brand interfaces. All trademarks belong to their respective owners.
