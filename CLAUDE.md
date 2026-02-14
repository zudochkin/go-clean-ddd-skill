# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a Claude Code skills repository containing the `ddd-model` skill - an interactive Domain-Driven Design modeling workflow for Go projects. When invoked via `/ddd-model [domain-name]`, it guides users through a 6-phase DDD modeling cycle.

## Skill Structure

```
skills/ddd-model/
├── SKILL.md            # Skill manifest and entry point
├── workflow.md         # Detailed phase instructions
├── rules/
│   ├── ddd-rules.md    # DDD validation checklist
│   ├── clean-arch.md   # Clean Architecture directory structure
│   └── invariants.md   # Guide for defining invariants
├── templates/          # Go code templates
│   ├── aggregate.go.md
│   ├── entity.go.md
│   ├── value-object.go.md
│   ├── repository.go.md
│   └── folder-structure.md
└── examples/
    └── banking.md      # Complete banking domain example
```

## DDD Workflow Phases

1. **Domain Discovery** - Classify subdomain type (Core/Supporting/Generic) to determine DDD investment level
2. **Bounded Contexts** - Define context boundaries, ubiquitous language, and context map
3. **Tactical Modeling** - Identify Entities, Value Objects, Aggregates using decision trees
4. **Invariants** - Define and document business rules that must always hold
5. **Code Generation** - Generate Go code following Clean Architecture
6. **Validation** - Check DDD rules compliance

## Code Generation Conventions

Generated Go code follows Uber Style Guide:
- Pointer receivers for Aggregates/Entities (mutable)
- Value receivers for Value Objects (immutable)
- Compile-time interface checks: `var _ Repository = (*PostgresRepo)(nil)`
- Domain-specific error types
- Constructor functions: `NewAccount()`, `MustMoney()` for tests
- Package names = bounded context names (lowercase)

## Clean Architecture Layers

```
internal/
├── domain/<bc>/        # Core - NO external dependencies
│   ├── aggregate.go    # Aggregate roots
│   ├── value_objects.go
│   ├── repository.go   # Interface only
│   └── errors.go
├── application/<bc>/   # Use cases - depends on domain only
│   ├── service.go
│   └── dto.go
└── infrastructure/     # Adapters - implements domain interfaces
    ├── persistence/<bc>/
    └── http/handlers/
```

## Key DDD Rules Enforced

- Aggregate Root is the only public entry point
- No direct references to other Aggregates (use IDs only)
- Invariants documented with `// Invariant:` comments
- One Aggregate = one transaction boundary
- Value Objects are immutable with validation in constructors
- Repository interfaces in domain layer, implementations in infrastructure
