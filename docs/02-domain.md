# Domain model and business rules

## Ubiquitous glossary
Standard terms used consistently across code, database schemas, and UI.

| Term | Definition |
| --- | --- |
| [Term] | Short, unambiguous definition within this domain. |

## Core entities and lifecycles
Main domain concepts, their essential attributes, and valid state transitions (for example, draft -> active -> archived).

## Business rules
Invariants the system must always enforce, using unique IDs for traceability.

- **BR-01:** Describe the rule, the condition that triggers it, and what happens if violated.
- **BR-02:** Describe calculation rules, permissions, or state restrictions.

## Domain boundaries
What belongs to the core domain and what is delegated to external services or supporting modules.
