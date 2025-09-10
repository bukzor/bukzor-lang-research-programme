# Buck's Programming Languages Research Programme

A systematic exploration of programming language theory and implementation, focused on correctness, simplicity, and knowledge reification.

## Overview

This is the central coordination repository for a multi-year research programme exploring:
- Programming language implementation techniques
- Type systems (System T, F, F-omega)
- Interaction net evaluation models
- Optimal beta reduction strategies
- Visual computation representations

## Repository Structure

This is a **meta-repository** that coordinates multiple experimental implementations:
- Individual experiments live in separate repositories (`bukzor-mccarthy-1950`, `bukzor-interaction-nets`, etc.)
- This repository contains documentation, decisions, and shared foundations
- Managed as a federated polyrepo using Nx workspace tooling

## Current Research Focus

1. **McCarthy 1950 Lisp** - Dead-simple implementation demonstrating core concepts
2. **Interaction Nets** - Alternative computation representation and evaluation

## Project Organization

- `docs/` - Research documentation and references
- `experiments/` - Links and documentation for individual experiment repos
- `foundations/` - Shared abstractions and theoretical foundations
- `decisions/` - Architectural Decision Records (ADRs)

## Development Approach

- **Prototype in Python** for rapid exploration and debugging
- **Production in Rust** for performance and correctness guarantees
- **Visualizations** using graphics programming (wgpu) for understanding computation

## Related Repositories

- `bukzor` - Parent infrastructure and polyrepo management
- `bukzor-mccarthy-1950` - McCarthy's original Lisp implementation
- `bukzor-interaction-nets` - Interaction net representation experiments

For detailed development context, see [CLAUDE.md](CLAUDE.md).