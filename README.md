# Habitat Zero

**A 2D top-down lunar habitat survival and research game by Team WAAVES.**

[![Play Habitat Zero](https://img.shields.io/badge/PLAY-Habitat%20Zero-0b6fb3?style=for-the-badge)](https://sstadi1357.github.io/new-habitat-zero-web/)

## Play the game

**[Launch Habitat Zero in your browser](https://sstadi1357.github.io/new-habitat-zero-web/)**

The browser version is hosted on GitHub Pages. You can play without installing Godot.

## About

Habitat Zero is a student-created educational game developed by **Team WAAVES** for the **NASA International Space Apps Challenge**. You play as a crew member living and working at a lunar research outpost. Across a five-day mission, explore the moon base, choose tasks, operate stations, complete interactive challenges, and respond to events that threaten the habitat.

The game focuses on the decisions involved in sustaining a human presence on the Moon: maintaining life-support systems, managing time, conducting research, and responding to environmental hazards.

This is a fictional educational simulation, not an official NASA product, flight-accurate habitat model, or astronaut-training system. NASA does not endorse this project.

## The current game

The **2D top-down pixel-art version** is the primary version of Habitat Zero. Its complete Godot project is located in [new-habitat-zero/](new-habitat-zero/).

- **Five-day campaign:** Progress through five mission days, with morning and afternoon work slots.
- **Task choices:** Select tasks from the task board and travel to the relevant station to complete them.
- **Interactive challenges:** Complete activities such as readings, step-order puzzles, word problems, memory codes, and dust-cleaning tasks.
- **Habitat exploration:** Visit the main room, dining area, garden, medical bay, laboratory, restroom, crew quarters, airlock, and outside areas.
- **Mission events:** Respond to airlock filter contamination, a possible pressure leak, a solar flare, and a moonquake.
- **Research and learning:** Earn points and access educational links to learn more about relevant space-science topics.
- **Pixel-art presentation:** The game renders at 320 × 180 and scales up in whole-number increments.

## Controls

| Input | Action |
| --- | --- |
| W / A / S / D or arrow keys | Move |
| Tab | Open or close the task board |
| E | Interact with the selected task's machine or sleep when prompted |
| Esc | Close an open board or panel |

The task board lets you choose a task. After selecting one, follow the on-screen marker to the correct station and press E to begin.

## Run the game locally

1. Install [Godot 4.7](https://godotengine.org/download/).
2. Clone this repository:

        git clone https://github.com/rahejaarya/WAAVES.git
        cd WAAVES

3. In Godot's Project Manager, choose **Import**.
4. Select **new-habitat-zero/project.godot**.
5. Open the imported project and press **F5** to run it.

You must import the project file inside the new-habitat-zero folder. The repository root also contains an older 3D prototype, so do not import the root-level project.godot if you want to run the current 2D game.

## Project structure

| Path | Description |
| --- | --- |
| new-habitat-zero/project.godot | Godot project configuration and main-scene setting |
| new-habitat-zero/scenes/main.tscn | Main habitat level |
| new-habitat-zero/scenes/player.tscn | Astronaut/player scene |
| new-habitat-zero/scenes/campaign.tscn | Campaign and task-board interface |
| new-habitat-zero/scenes/hud.tscn | Heads-up display |
| new-habitat-zero/scripts/campaign.gd | Five-day campaign, task rules, events, and minigames |
| new-habitat-zero/scripts/main.gd | World, player, station, and HUD coordination |
| new-habitat-zero/scripts/player.gd | Player movement and animation |
| new-habitat-zero/art/ | Pixel art and habitat tiles |
| new-habitat-zero/ui/ | Pixel font and interface theme |
| new-habitat-zero/tools/ | Scene and art generation scripts |

The repository root contains an earlier 3D prototype. The 2D project in new-habitat-zero/ is the current game linked above.

## Technology

- **Engine:** Godot 4.7
- **Language:** GDScript
- **Game style:** 2D top-down pixel art
- **Rendering:** Godot 2D renderer
- **Web export:** Godot Web export preset
- **Hosting:** GitHub Pages

## Art credits and licensing notes

The Moonbase tileset included in new-habitat-zero/Moonbase/ credits **TheRealFusion**. Its accompanying terms state that the assets are free to use, edit, and use commercially, but also warn that RPG Maker MV/MZ edits may only be used by people who hold the relevant license. Review the included terms and verify that the specific assets used in this project are permitted for your intended distribution.

Other third-party and NASA-referenced assets may have their own attribution or usage requirements. Check the source and license information that accompanies each asset before reusing or redistributing it.

## Team and acknowledgements

**Team WAAVES** created Habitat Zero for the [NASA International Space Apps Challenge](https://www.spaceappschallenge.org/). We acknowledge NASA's publicly available educational and scientific resources, and the creators of the art and tools used in the project.

NASA's name and materials are used for attribution and educational context only. Their inclusion does not imply NASA review, approval, or endorsement.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/rahejaarya/WAAVES/issues) and include the steps to reproduce it, what you expected, what happened, and your browser or operating-system details.

## License

No repository-wide software or content license is currently provided. Do not assume that all original code, artwork, or other project materials are available for unrestricted reuse. Third-party assets remain subject to their respective terms.
