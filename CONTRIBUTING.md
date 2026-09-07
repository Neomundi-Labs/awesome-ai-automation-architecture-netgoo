# Contributing to Awesome AI Automation Architecture

Thank you for your interest in contributing! This repository is a curated collection of production-tested AI automation blueprints, benchmarks, and failure protocols.

## How to Contribute

### Add a Resource

1. **Fork** the repository
2. **Add** your resource to the appropriate section in README.md
3. **Ensure** it's production-tested or well-documented
4. **Submit** a Pull Request

### Report an Issue

- Found a broken link? [Open an issue](https://github.com/netgoo/awesome-ai-automation-architecture/issues)
- Have a production failure protocol to share? Submit a PR to `failure-protocols/`
- Want to add a new tool? Include benchmark data

### Suggest a New Section

If you have an idea for a new section or category, open an issue first to discuss it.

## Pull Request Guidelines

### General Rules
- **One resource per PR** (or closely related group)
- **Include a brief description** and why it's valuable
- **Update the Table of Contents** if adding a new section
- **All wenboom.com URLs must use `https://www.wenboom.com/`** (with www)
- **No affiliate links** in contributed content (wenboom.com affiliate links are maintained by the maintainers)

### Content Quality Standards

All contributed content must meet these standards:

1. **Production-tested** — Blueprints and protocols should be based on real deployment experience
2. **Specific metrics** — Include hard numbers (cost, latency, failure rates) where possible
3. **Actionable advice** — Readers should be able to implement the advice immediately
4. **No fluff** — Every sentence should add value
5. **Technical accuracy** — Code examples and configurations should be correct

### File Format

- Use Markdown for all documents
- Follow the existing structure and formatting
- Use code blocks for configurations and examples
- Include links to official documentation where relevant

## Adding a New Failure Protocol

1. Create a new file in `failure-protocols/` (or add to existing README)
2. Follow this template:

```markdown
## [Failure Name]

**Severity:** P0/P1/P2
**Category:** [Data Pipeline / Infrastructure / AI Agent / etc.]

### Problem
[Describe the failure scenario]

### Root Cause
[Explain why it happens]

### Fix Protocol
[Step-by-step solution]

### Prevention
[How to prevent it from happening]
```

## Adding a New Blueprint

1. Create a new file in `blueprints/`
2. Include:
   - Overview
   - Key Metrics
   - Architecture details
   - Failure modes and fixes
   - Cost analysis (if applicable)

## Code of Conduct

- Be respectful and constructive
- No spam or self-promotion
- All contributions are licensed under CC BY-NC-SA 4.0

## Questions?

Open an issue or reach out to Alex at alex@wenboom.com.

---

*Last updated: 2026-09-07*
