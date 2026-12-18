# Katana Interfaces

This document defines the architectural boundaries for `@dashkite/katana`, a functional library of stack-based composition combinators for synchronous and Promise-aware pipelines.
For complete function signatures, stack semantics, and examples, read [Reference](reference.md) and the package [README](../README.md).

## Public Interface

The public interface comprises the fourteen stack combinators exported from `@dashkite/katana` (`src/index.coffee`, also reachable via the `./*` package export map as `@dashkite/katana/index`).
Callers at this boundary are untrusted.
Public entry points MUST validate preconditions upon invocation and fail fast on contract violations.
When callers pass custom step functions `f` into `push`, `pop`, `peek`, `poke`, or `replace`, those functions execute within `@dashkite/joy/function` `pipe` chains (transparently awaiting `Promise` return values) against the top `f.length` stack elements.

- **Function-Applying Stack Combinators** (curried binary combinators accepting a step function `f` and an iterable or nullish `stack`):
  - [`push`](reference.md#push): Invokes `f` with the top `f.length` elements of `stack` and pushes the resolved return value onto the top of `stack`.
  - [`pop`](reference.md#pop): Invokes `f` with the top `f.length` elements of `stack` and returns a new stack with those `f.length` elements removed.
  - [`peek`](reference.md#peek): Invokes `f` with the top `f.length` elements of `stack` for side effects or assertions while leaving `stack` unchanged.
  - [`poke`](reference.md#poke): Invokes `f` with the top `f.length` elements of `stack`, removes those `f.length` consumed items, and pushes the resolved return value onto `stack`.
  - [`replace`](reference.md#replace): Alias for `poke`.
- **Structural Stack Manipulation Combinators** (unary stack transformers):
  - [`drop`](reference.md#drop): Removes the top item from `stack`.
  - [`discard`](reference.md#discard): Alias for `drop`.
  - [`up`](reference.md#up): Rotates `stack` upward by moving the top element to the bottom position.
  - [`down`](reference.md#down): Rotates `stack` downward by moving the bottom element to the top position.
  - [`swap`](reference.md#swap): Exchanges the top two elements on `stack`.
  - [`copy`](reference.md#copy): Duplicates the top element onto the top of `stack`.
  - [`duplicate`](reference.md#duplicate): Alias for `copy`.
  - [`flatten`](reference.md#flatten): Unpacks an `Array` at the top of `stack` onto `stack` in reverse order so its first element lands at the top of `stack`, leaving non-array top elements unchanged.
  - [`stack`](reference.md#stack): Wraps the entire current `items` collection as a single nested array `[ items ]` on a fresh single-element stack.

## Boundary Evolution

Boundaries remain fluid during active development.
Developers and agents MAY add combinators or extract internal helper modules provided they update the Contract Triad in lockstep:

1. **Update Code**: Enforce strict boundary precondition checks on public combinators, and omit duplicate runtime guards inside trusted internal modules.
2. **Update Tests**: Add or update boundary precondition rejection tests and postcondition assertions in the corresponding test module while keeping `test/index.coffee` as a concise coordinator.
3. **Update Documentation**: Reconcile `docs/interfaces.md` and `docs/reference.md` to reflect all public and internal boundary updates.
