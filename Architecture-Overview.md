# Architecture Overview

BridgeMod is split into two conceptual layers:

1. Validation Layer (C# SDK)
2. Runtime Consumer (Engine)

## Air-Gap Strategy

The SDK validates mod input.
The runtime engine consumes sanitized JSON only.

The runtime never evaluates raw mod input.

This separation preserves deterministic guarantees.
