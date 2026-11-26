# Echoes of the Jungle: Temple of Eternity

<p align="center">
  <img src="Submission/Supporting_Files/Temple_Entrance_Preview.png" alt="Night forest and sealed temple entrance" width="900">
</p>

<p align="center"><strong>A first-person puzzle-adventure through a haunted jungle temple.</strong></p>

## Project Overview

Archaeologist **Elena Vance** follows the trail of an expedition that vanished inside the Temple of Eternity. The explorers who came before her remain trapped by the Heart’s binding ritual; now they protect the temple as its guardians. Elena must read the architecture, solve the seals, survive the traps, and escape with the relic before the temple closes around her.

- **Engine target:** Unity 6000.3.24f1 LTS
- **Genre:** First-person puzzle-adventure
- **Tone:** Mysterious exploration, haunted ruins, escalating danger

## Player Journey

| Order | Chapter | Main challenge |
|---|---|---|
| 01 | **The Threshold** | Align five glyph rings to release the sealed entrance gate. |
| 02 | **The Labyrinth** | Navigate four branching paths, concealed pressure tiles, arrow volleys, and trapped expedition guardians. |
| 03 | **Sun Riddles** | Solve five inscriptions to earn the Sun Medallion. |
| 04 | **The Inner Sanctum** | Repeat the second five-ring echo to lower the barrier and reach the Heart of Eternity. |
| 05 | **The Collapsing Escape** | Cross the failing bridge and reach the exit before the 30-second countdown ends. |

## MDA Design

- **Mechanics —** CharacterController movement, mouse look, sprint and jump; camera-centred interaction; two five-ring puzzles; five Sun Riddles; pressure-triggered arrows; health, score, progression gates, and a timed escape.
- **Dynamics —** Players inspect spaces before crossing, choose routes through the maze, learn puzzle patterns, respond to guardian threats, and shift from careful exploration to a timed sprint after claiming the Heart.
- **Aesthetics —** Mystery from inscriptions and relics; dread from the night forest and trapped explorers; mastery from pattern solving; urgency and relief from the collapse sequence.

## Development Notes

The environment uses modular temple architecture, low-poly jungle dressing, named statue assets, and generated puzzle and projectile geometry. Gameplay physics include a CharacterController for player movement, raycasts for interaction, trigger volumes for pressure plates, and Rigidbody projectiles and falling escape debris. Teal glyph light and warm torch/relic accents support the dark jungle palette.

## Submission Files

- [Game development report](Submission/Echoes_of_the_Jungle_Game_Development_Report.docx)
- [Game design presentation](Submission/Echoes_of_the_Jungle_Game_Design_Presentation.pptx)
- [Gameplay recording](Submission/Supporting_Files/UnityProject_2026-11-27_02-29-41.mp4)
- [Project archive](Submission/Supporting_Files/GP_GAME.zip)

## Visual Preview

The presentation contains the ordered entrance and sanctum glyph puzzle screenshots, the temple maze, Sun Riddles, and the Heart chamber.
