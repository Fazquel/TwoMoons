# Initial Technical Requirements

**Status:** Confirmed requirements unless marked as a proposal.

## Release target

- Initial platform: Windows PC.
- Intended distribution: Steam.
- Engine: custom engine owned by the project, built using C++ and suitable third-party libraries.
- The initial game should be designed for both solo and cooperative play.

## Multiplayer

- Maximum intended group size: 5 players.
- Target experience: small-group cooperative play.
- Hosting should work through Steam.
- Initial architecture proposal: player-hosted, host-authoritative listen server.
- Solo play should use the same underlying world simulation as multiplayer.

Not currently specified: host migration, dedicated servers, cross-platform multiplayer, public matchmaking, drop-in/drop-out rules, or persistence when the host is offline.

## Camera

- Normal gameplay: third-person 3D camera following the player.
- Settlement management: angled overhead 3D camera that allows the player to survey and edit the settlement.
- Both modes operate on the same live world simulation.

## Game systems that affect engine requirements

The engine will need to support:

- 3D exploration and area-based progression.
- Character attributes, skills, equipment, inventory, and combat.
- Interactable world objects and resource gathering.
- NPC schedules, needs, jobs, and autonomous behaviour.
- Settlement construction and editing.
- Physical resource storage and NPC hauling/logistics.
- Production and automation.
- World and player persistence.
- Cooperative synchronization of relevant gameplay and simulation state.

## Development environment

Previously established user environment:
- Windows PC.
- Visual Studio 2022.
- CMake available.

The exact compiler, SDK, graphics backend, and dependency versions must be rechecked when implementation begins rather than assumed to remain current.
