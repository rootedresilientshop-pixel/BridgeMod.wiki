# BridgeMod — Wiki Home

> **The Sidecar Modding SDK. Stop Refactoring. Start Expanding.**

---

## The Problem

Integrating community mods into a live game is a structural risk. Traditional approaches require overwriting `.dll` or asset files — meaning every patch the developer ships can silently break every mod in the wild. For games in active development, this is an unsustainable cycle that forces developers to choose between shipping updates and supporting their community.

---

## The Solution

BridgeMod is a **C# injection layer** that sits alongside your compiled game executable and loads community content without touching original source files. Mods are validated, sandboxed, and delivered through a firewall the developer controls — before the game ever sees them.

Developers declare what is moddable. BridgeMod enforces those boundaries. Modders get clarity. Studios get safety.

---

## Why BridgeMod?

### Preserve Original Logic
BridgeMod is purpose-built for games in active development. Because mods never overwrite core files, a developer patch does not cascade into broken community content. The original game logic remains the source of truth at all times.

### Non-Invasive by Design
BridgeMod sits alongside the executable as a sidecar. Users do not overwrite `.dll` or `.asset` files. The SDK intercepts and validates mod content before it reaches the runtime — cleanly, with no footprint on the base game.

### Steam Workshop Ready
BridgeMod can act as the intermediary between Steam's cloud-delivered files and your game's local runtime. Workshop downloads arrive as validated, sandboxed packages — not raw file replacements.

---

## How It Works

Every mod passes through a three-gate validation pipeline before the game loads it:

```
Mod Package (.zip + manifest.json)
    ↓
[Gate 1] ModValidator — Manifest parsing, schema validation, integrity checks
    ↓
[Gate 2] Surface Match — Mod targets verified against developer-declared surfaces
    ↓
[Gate 3] Execution Guards — Sandbox execution, timeout enforcement, path validation
    ↓
Game receives safe, validated mod data
```

If a mod fails any gate, it is rejected or disabled in isolation. The game continues running.

---

## Core Concepts

### Mod Surfaces
Developers declare exactly what parts of their game are moddable using `ModSurfaceRegistry`. Surfaces have three categories:

| Category | What It Covers |
|----------|---------------|
| `Data` | JSON configs, balance tables, item definitions — no executable content |
| `BehaviorGraphs` | Declarative state machines and ECA rule graphs — no scripting |
| `ProceduralInputs` | Seeds, weights, and generation parameters — numeric values only |

Each surface carries a status (`Enabled`, `Limited`, `Disabled`, `Planned`) so modders always know what is available and why.

### Behavior Graph Runtime
BridgeMod includes a deterministic state machine executor for behavior graph mods. Same inputs produce identical state transitions every time — no randomness, no reflection, no async. This makes mods safe for replays, testing, and console certification.

### Governance Manifests
BridgeMod generates a SHA-256 logic fingerprint across all mod surfaces, behavior graphs, and procedural weights. This fingerprint is what Kanon can cryptographically sign for formal governance certification.

### Universal Socketing (v0.7.0)
Physical hardware devices are exposed as reactive nodes in the Thalamus node graph via BridgeMod's cross-platform Hardware Abstraction Layer (WinUSB / libusb). Hardware enters the workflow as a first-class citizen — governed, auditable, and sandboxed.

---

## Getting Started

### For Game Developers

```bash
dotnet add package BridgeMod.SDK
```

Declare your mod surfaces during initialization:

```csharp
var registry = new ModSurfaceRegistry();

registry.Register(new ModSurfaceDeclaration(
    name: "WeaponBalance",
    category: ModSurfaceCategory.Data,
    status: ModSurfaceStatus.Enabled,
    description: "Weapon base damage and scaling factors."));
```

Load mods safely:

```csharp
var loader = new ModLoader(new ModValidator());
var mod = loader.LoadMod("my_mod.zip");
```

### For Modders

1. Check the auto-generated `MOD_SURFACES.md` in the game's directory — it lists every moddable surface
2. Create mod content targeting declared surfaces
3. Package as `.zip` with a `manifest.json`
4. Drop into the game's `mods/` folder

---

## Platform Support

BridgeMod targets any **.NET 10.0+ runtime**:

- Unity (any supported C# version)
- Godot 4.x+ (C# support)
- Custom C# game engines
- Console runtimes (Xbox, PlayStation with compatible .NET)

The same mod validation code runs on every platform. Build your mod system on PC; it ports with you.

---

## Integration with the Sovereign Suite

BridgeMod is **standalone and MIT-licensed** — it makes no assumptions about governance and ships with zero enforcement overhead by default.

When integrated with **Kanon**, hardware commands and mod actions are gated by Reflex Guard. Unsigned commands are blocked. Audit logs upgrade from `[UNGOVERNED]` to `[GOVERNED_BY_KANON]`.

When integrated with **Thalamus**, hardware devices surface as reactive nodes in the visual workflow editor via Universal Socketing.

**You decide.** Standalone, governed, or both.

---

## License

MIT — free for all studios and developers.
Premium studio tools (SchemaValidator CLI, ModPackager) are in development under a separate commercial license.

---

*BridgeMod v0.7.0-Gold — DreamCraft Studio*
