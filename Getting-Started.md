# Getting Started

## Install

Via NuGet:

BridgeMod.SDK

Targets:
- net8.0
- netstandard2.1

## Basic Integration (10 Minutes)

1. Add the NuGet package.
2. Configure BridgeConfig boundary limits.
3. Initialize ModSurfaceRegistry (optional but recommended).
4. Validate mod ZIP packages using the SDK pipeline.
5. Pass scrubbed JSON to your runtime layer.

BridgeMod does not execute mod code. It validates and sanitizes input.
