# Initial Development Roadmap

**Status:** High-level planning. Ordering and scope will be refined as requirements are designed.

## Phase 1 — Design foundation

- Define the core player experience and world structure.
- Specify movement, interaction, combat, progression, inventory, and equipment.
- Specify gathering, crafting, repair, and exploration upgrades.
- Specify NPC simulation and settlement management.
- Identify which systems must support multiplayer from their first implementation.
- Separate confirmed requirements from open design questions.

## Phase 2 — Engine foundation

- Select and validate the C++ toolchain and core dependencies.
- Establish repository build structure and coding conventions.
- Implement application lifecycle, logging, windowing, and input.
- Establish rendering, camera, asset loading, and debug tooling.
- Establish physics and world/entity foundations.

## Phase 3 — Gameplay prototype

- Third-person character movement and camera.
- Interactable objects and basic inventory.
- Basic combat and character attributes.
- A small explorable test environment.
- A first upgrade or access-gating example.

## Phase 4 — Simulation prototype

- NPC entities and basic schedules.
- Resource storage and transfer.
- Construction placement and progress.
- NPC hauling and work assignment.
- Angled overhead management camera and editing interactions.

## Phase 5 — Multiplayer foundation

- Steam session creation and joining.
- Host-authoritative world state.
- Player movement and interaction synchronization.
- Synchronization of NPC, inventory, resource, and construction state.
- Disconnect and save behaviour.

Networking should be considered in architecture from the beginning even if the full implementation arrives later.

## Phase 6 — Vertical slice

Build a small, representative section of Two Moons demonstrating exploration, progression, combat or hazards, NPC interaction, settlement development, and cooperative play.

## Phase 7 — Production and release

Expand content and systems, then complete optimization, QA, accessibility, save reliability, Steam integration, packaging, and release preparation.

## Production rule

Each milestone should produce a runnable build or a verifiable technical result. Avoid building large subsystems without a test scene or prototype that proves their value.
