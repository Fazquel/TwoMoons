# Custom Engine — Initial Architecture Proposal

**Status:** Proposal only. No library or low-level technology is finalized.

## Direction

Build a custom C++ engine whose architecture and game-specific systems are owned by the Two Moons project. Use established third-party libraries for mature low-level capabilities where that is more productive than reimplementing them.

The goal is ownership and control of the technology, not reinvention for its own sake. The engine should be tailored to the needs of this RPG and its automation/simulation systems.

## Initial technical candidates

| Area | Candidate | Notes |
|---|---|---|
| Language | C++20 or newer supported standard | Core engine and game systems |
| Build | CMake | Cross-project build configuration |
| IDE | Visual Studio 2022 | Current known development environment |
| Windowing/input | SDL3 | Window, input, and platform integration |
| Rendering abstraction | bgfx | Candidate rendering backend abstraction |
| Physics | Jolt Physics | Candidate collision and physics library |
| Entity/component framework | EnTT | Candidate ECS foundation |
| Multiplayer | Steamworks SDK / Steam Networking Sockets | Steam-hosted cooperative sessions |
| Debug UI | Dear ImGui | Internal tools and diagnostics |
| Data | JSON initially | Configuration and early content definitions |

These are candidates for evaluation, not approved dependencies. We should verify current maintenance, licensing, platform support, integration cost, and fit before adoption.

## Architectural principles

1. **Single-player and multiplayer share one simulation.** A solo session should run the same authoritative world/gameplay rules as a hosted cooperative session.
2. **Host-authoritative multiplayer.** The host owns authoritative world state; clients submit player actions and receive replicated results.
3. **Modular systems.** Rendering, physics, world representation, gameplay, simulation, networking, persistence, and tools should have clear boundaries.
4. **Replaceable dependencies.** Third-party libraries should sit behind project-owned interfaces where practical, avoiding unnecessary coupling to one vendor or backend.
5. **Data-driven content where useful.** Items, recipes, building definitions, NPC data, and tuning values should not require recompiling core engine code for every content change.
6. **Build tools alongside runtime.** Debugging, inspection, content iteration, and eventually world editing are production requirements.
7. **Prototype before scaling.** Prove the architecture with small runnable milestones before implementing the full game.

## Major engine domains

- Platform layer: windowing, input, files, timing, and application lifecycle.
- Rendering: cameras, materials, meshes, lighting, animation, and rendering resources.
- World: areas, entities, object interaction, loading, and spatial organization.
- Physics: collision queries, character movement support, rigid bodies, and projectiles.
- Gameplay: attributes, skills, combat, inventory, equipment, health, injuries, and interaction.
- Simulation: NPC schedules, needs, jobs, decisions, and world activity.
- Settlement/automation: storage, resource accounting, hauling, construction, production, and work assignment.
- Networking: sessions, host authority, replication, permissions, and disconnect/rejoin handling.
- Persistence: world saves, player data, settlements, and progression.
- Tools: debug UI, inspectors, asset pipeline, and eventually editor workflows.

## Multiplayer implications

Target 2–5 players, with solo play supported. Use a host-authoritative listen-server model as the initial design candidate. Steam should provide the intended session discovery/join and networking integration.

Simulation systems must define which machine owns authoritative state. NPC decisions, construction progress, inventories, resource transfers, combat results, and world persistence must not be independently and inconsistently simulated by each client.

The game should remain playable if a client disconnects. Host migration, dedicated servers, cross-platform play, and public matchmaking are not currently requirements and should not be assumed.

## Initial prototype sequence

1. Application startup, window, logging, and clean shutdown.
2. Basic renderer, camera, and a test scene.
3. Asset loading and a visible animated or controllable character.
4. Input, third-person camera, movement, and collision.
5. Interactable world objects and a basic inventory.
6. A small host/client networking experiment.
7. A minimal NPC and resource-transfer simulation.
8. A settlement placement/construction experiment.

## Risks to manage

A custom engine significantly increases development scope. Rendering is only one part of the work; editor tooling, asset import, animation, world authoring, profiling, debugging, and multiplayer correctness can consume substantial time. The project should build only capabilities required by the game and validate each subsystem with playable prototypes.
