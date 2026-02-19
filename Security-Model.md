# Security Model

BridgeMod assumes mods are untrusted input.

## Defensive Layers

- Strict type validation
- Boundary enforcement
- Append-only registries
- Immutable declarations
- Runtime isolation

## Non-Goals

- Arbitrary code execution
- Runtime reflection exposure
- Script evaluation

All future phases must preserve deterministic guarantees.
