# PlayerIQ Architecture

## ADR-001: Monorepo Architecture

### Context

PlayerIQ consists of a frontend, backend, and technical
documentation that belong to the same product.

### Alternatives

1. Separate repositories
2. A single monorepo

### Decision

Use a monorepo.

### Reasons

- Easier project management
- Shared documentation
- Coordinated frontend and backend changes
- Simpler development workflow

### Tradeoffs

- The repository may grow larger over time.
- Independent access control may become more difficult.

### Status

Accepted.