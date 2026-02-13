# library-import-ranker-test1

## Overview

A vector function that ranks candidate libraries by overall suitability for a given project context. This function evaluates libraries across five distinct dimensions to produce a probability distribution expressing relative suitability.

## Purpose

Choosing which library to import is a consequential decision that affects months or years of a project's lifecycle. This function transforms an ad-hoc, instinct-driven decision into a structured, multi-dimensional evaluation by:

- **Contextual Awareness**: Takes detailed project context (requirements, constraints, team expertise) as input
- **Multi-Dimensional Analysis**: Evaluates libraries across 5 key dimensions
- **Comparative Ranking**: Produces a probability distribution rather than a binary recommendation
- **Trade-off Visibility**: Reveals the relative strengths and weaknesses of each library

## Input

### Required Fields

- **context** (string): A detailed description of the project context, including:
  - Project type and domain
  - Technical constraints (runtime environment, performance requirements, bundle size limits)
  - Team context (experience level, familiar ecosystems)
  - Non-functional requirements (licensing constraints, security compliance, maintenance expectations)

- **items** (array of strings): Candidate libraries to rank (minimum 2)
  - Each item is a text description of a library (name, purpose, features, trade-offs)

## Output

A probability distribution (array of numbers summing to ~1.0) representing the relative suitability of each library for the given context. Higher scores indicate more suitable libraries.

## Evaluation Dimensions

The function evaluates libraries across these 5 dimensions:

1. **Contextual Fit** - How well does the library integrate with the specific project context, runtime environment, frameworks, and architecture?

2. **Reliability & Maturity** - How stable and proven is the library for production use? Does it have a track record of handling edge cases?

3. **Documentation & Learning Curve** - How easy is it for the team to learn and adopt the library?

4. **Community & Ecosystem** - How vibrant is the surrounding community? Are there plugins, integrations, and third-party resources?

5. **Holistic Suitability** - An integrative assessment considering all dimensions, detecting fatal flaws, and aligning strengths with context priorities.

## Example Usage

```json
{
  "context": "Node.js REST API backend. Production-critical system. Team experienced with async/await patterns. Performance important but not latency-critical.",
  "items": [
    "Express - minimalist web framework, mature ecosystem",
    "Fastify - high-performance framework, excellent TypeScript support"
  ]
}
```

Output: `[0.35, 0.65]` - indicating Fastify is better suited for this context (65% vs 35%)

## Philosophy

- **No library is universally best** - Suitability is always relative to the specific context
- **Multi-dimensional prevents hype** - Evaluating across multiple dimensions resists monocultures based on GitHub stars or Twitter trends
- **Trade-offs matter** - The second-best choice may be nearly as good (or better in dimensions the developer prioritizes)
- **The decision compounds** - A well-chosen library saves hundreds of hours; a poorly chosen one creates ongoing drag
- **Pragmatism over purity** - Evaluates real-world concerns like maintenance health and community responsiveness alongside technical merit

## Sub-Functions

This function composes 5 vector function sub-tasks:

- `contextual-fit-ranker-test1` - Evaluates runtime compatibility, framework alignment, architecture fit, dependency conflicts, bundle size
- `reliability-maturity-ranker-test1` - Assesses production readiness, version stability, bug handling, test coverage, edge case handling
- `documentation-learning-ranker-test1` - Evaluates documentation quality, API reference completeness, learning curve, community resources
- `community-ecosystem-ranker-test1` - Assesses community size, responsiveness, plugin ecosystem, corporate adoption, contributor diversity
- `holistic-suitability-ranker-test1` - Integrative final assessment detecting fatal flaws and aligning strengths with context priorities

## Architecture

- **Type**: vector.function
- **Input Strategy**: Splits one sub-input per library item for parallel processing
- **Task Aggregation**: Averages outputs from 5 sub-task dimensions into final ranking
- **Output**: Probability distribution over candidate libraries

## Use Cases

- **Greenfield Project Setup**: Choose between web frameworks, ORMs, testing libraries for a new project
- **Dependency Audit**: Evaluate whether to replace outdated, unmaintained, or vulnerable libraries
- **Technology Due Diligence**: Compare proposed library against established alternatives for critical components
- **Teaching & Mentorship**: Surface trade-offs when helping others choose between libraries
- **Open Source Contribution**: Understand which libraries need improvement in specific dimensions

## See Also

- ESSAY.md - Philosophical deep-dive on library selection and the dimensions evaluated
- ESSAY_TASKS.md - Detailed descriptions of each evaluation task and its purpose
