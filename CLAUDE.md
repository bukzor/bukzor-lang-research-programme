# Buck's Programming Languages Research

## Mission

A systematic exploration of programming language theory and implementation,
focused on correctness, simplicity, and knowledge reification. This is the
foundational documentation and decision-making repository for a multi-year
research programme.

## Core Principles

- **Correctness**: Theory-grounded implementations with formal validation
- **Simplicity**: Minimum complexity (McCabe sense) - simple to
  implement/understand, not necessarily easy to use
- **Validation**: Easy to trace, debug, and verify (Claude-compatible debugging
  is a bonus)
- **Velocity**: One million ideas, finite days - optimize for research
  throughput

## Current Focus (Short-term)

1. **Dead-simple "blank" lisp** - Install McCarthy 1950 as prelude, demonstrate
   working
2. **Interaction-net representation** - Walk through simple evaluations of my
   draft approach

## Implementation Strategy

- **Prototype in Python** (extremely familiar, excellent
  introspection/debugging)
- **Production in Rust** (rigor, performance, correctness guarantees)
- **Skip TypeScript** (neither fish nor fowl for our criteria)
- **Cut libraries early** - Build foundational abstractions once, reuse across
  programme

## Long-term Research Directions

- **System T** → Explore Gödel's theorem
- **System F** → Explore strong normalization
- **System F-omega** → "Breaking through the normalization barrier"
  self-interpreter
- **Python-alike language** inspired by Hy project with lexical mutability,
  strong duck-typing
- **Interaction net evaluation** → GPGPU compute, partial evaluation with holes,
  HVM exploration
- **Optimal beta reduction** → Victor Maia's blog posts and interaction
  combinators

## Repository Structure

```
bukzor-lang-research-programme/
├── CLAUDE.md                 # This file - operational context
├── README.md                 # Public project overview
├── docs/
│   ├── meta/                 # Meta-documentation about organization
│   │   └── claude-organization.md  # How this programme is structured for AI assistance
│   ├── reference/            # Papers, links, theoretical background
│   └── guides/               # Implementation guides, tutorials
├── experiments/              # Individual research experiments
│   ├── 01-mccarthy-1950/    # Current: dead simple lisp
│   ├── 02-interaction-nets/ # Current: interaction net representation
│   └── ...                  # Future experiments
├── foundations/              # Shared abstractions and libraries
└── decisions/                # Architectural Decision Records (ADRs)
```

## Active Work

**Now**: Setting up infrastructure and McCarthy 1950 implementation **Next**:
Interaction net representation and evaluation **Soon**: Graphics programming
integration for visualization

## Development Context

- This is a **documentation/policy repository** - minimal code lives here
  directly
- Individual experiments have their own repositories: `bukzor-{experiment-name}`
- This serves as the **central coordination point** for the entire programme
- **Graphics programming** will be integrated later for visualizing computation
  (interaction nets, type derivations, evaluation traces)

## Working with Claude

- Each experiment directory has its own CLAUDE.md with specific context
- Reference `docs/meta/claude-organization.md` for scaling and organization
  strategies
- Use issues in this repo for cross-cutting decisions and programme coordination
- Experimental code lives in separate repositories with focused context

## Key Dependencies

- Python ecosystem for prototyping (familiar, excellent introspection)
- Rust ecosystem for production (wgpu for future graphics, correctness
  guarantees)
- Academic papers and references in `docs/reference/`
- Personal research notes and ideas (not version controlled)

---

_This repository is part of a larger personal research programme. For
collaboration or questions, see README.md._
