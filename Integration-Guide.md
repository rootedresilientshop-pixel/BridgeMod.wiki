# Integration Guide

## Step 1 — Configure Boundary Guards

Define limits in BridgeConfig.

## Step 2 — Declare Surfaces

At application startup:

- Instantiate ModSurfaceRegistry
- Register surfaces
- Generate capability summary (optional)

## Step 3 — Validate Mods

Use the existing pipeline before loading data.

## Important

Surface status (Enabled, Limited, etc.) is metadata only.

Enforcement decisions are host responsibility.
