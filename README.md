# Two Moons

Two Moons is a cooperative adventure RPG with settlement development and automation systems. Players arrive as an expedition crew on a damaged world, explore its regions, uncover what happened, establish a foothold, and work toward the story's central objective. The game is intended to remain playable after the main story through side quests, exploration, and continued settlement development.

## Project status

**Stage:** Pre-production / design and technical planning  
**Initial platform:** Windows PC  
**Distribution target:** Steam  
**Players:** Single-player or cooperative groups of 2–5  
**Engine direction:** Custom C++ engine using established third-party libraries  
**Camera:** Third-person during normal play; angled overhead 3D camera in settlement management mode

## Design pillars

1. **Adventure first:** Explore an interconnected world, complete areas, discover upgrades, and uncover secrets in the spirit of classic Zelda-style adventure games.
2. **Meaningful approaches:** Players can pursue shared objectives through diplomacy, their own settlement, or force. These are broad approaches, not necessarily mutually exclusive paths.
3. **A living world:** NPCs have schedules, needs, jobs, and physical interactions with the world.
4. **Tangible settlement development:** Resources are gathered and transported; construction and production are represented in the world.
5. **Cooperative by design:** Single-player and multiplayer use the same underlying world simulation.
6. **Long-term play:** The world remains available for side content and settlement development after the main story.

## Repository structure

- `Docs/Game-Design/` — confirmed gameplay direction and design specifications.
- `Docs/Engine-Architecture/` — engine architecture proposals and decisions.
- `Docs/Technical-Specifications/` — platform, networking, and technical requirements.
- `Docs/Development-Roadmap/` — milestones and production planning.
- `Engine/` — custom engine source, once development begins.
- `Game/` — game-specific content and systems, once development begins.
- `Tools/` — editor and development tools, once development begins.
- `Tests/` — automated and manual test projects.

## Decision status

Documentation distinguishes confirmed requirements from proposals and unresolved questions. A proposed technology or feature is not considered final until explicitly accepted.

## Current next steps

1. Complete the foundational gameplay design, beginning with world structure and interaction.
2. Define the minimum engine requirements from those gameplay needs.
3. Evaluate and select the initial C++ libraries and rendering approach.
4. Build a small engine prototype before committing to broad production architecture.
