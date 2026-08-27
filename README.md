# System Design Preparation Guide

A practical preparation guide for **High-Level Design (HLD)** and **Low-Level Design (LLD)** interviews and real-world engineering discussions.

This repository organizes concepts, design topics, worked examples, implementations, and explanations for candidates at different experience levels.

## What You Will Find

- HLD fundamentals: scalability, availability, reliability, consistency, storage, networking, caching, queues, and observability
- LLD fundamentals: object-oriented design, SOLID principles, design patterns, API contracts, concurrency, and extensibility
- System design case studies with requirements, trade-offs, capacity estimates, architecture, and failure handling
- Implementation-focused examples with readable code and tests
- Interview guidance for beginner, intermediate, and advanced candidates
- Checklists and prompts for practicing design conversations

## Suggested Learning Path

1. Build fundamentals in networking, databases, distributed systems, and object-oriented design.
2. Practice small LLD problems and implement the resulting designs.
3. Learn to estimate scale and identify non-functional requirements.
4. Work through HLD case studies, focusing on trade-offs rather than memorized diagrams.
5. Revisit designs at increasing depth based on the target role and experience level.

## Repository Structure

The structure will grow around these sections:

```text
fundamentals/       Core HLD and LLD concepts
hld/                High-level design topics and case studies
lld/                Low-level design problems and implementations
case-studies/       End-to-end systems and trade-off analysis
implementations/    Runnable examples and supporting tests
interview-guide/    Role- and experience-level preparation
resources/          Practice checklists and references
```

## Design Answer Template

For each system design exercise, aim to cover:

- Requirements and scope
- Assumptions and constraints
- Capacity estimates
- API and data model
- High-level architecture or object model
- Data flow and key interactions
- Scaling, availability, and consistency decisions
- Failure modes, observability, and security
- Trade-offs and possible extensions

## Candidate Experience Levels

- **Beginner:** learn vocabulary, core components, and structured problem-solving.
- **Intermediate:** explain trade-offs, estimate scale, and design reliable services.
- **Advanced:** reason about distributed failure, operational constraints, migrations, and long-term evolution.

## Contributing

Add focused explanations, diagrams, implementations, tests, and trade-off notes. Prefer clarity and explicit assumptions over jargon or unexplained complexity.

## License

License details will be added when the repository's sharing policy is decided.
