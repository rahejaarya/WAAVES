# Habitat Zero

**A 3D lunar habitat exploration and survival simulation by Team WAAVES.**

[![Play Habitat Zero](https://img.shields.io/badge/PLAY-Habitat%20Zero-0b6fb3?style=for-the-badge)](https://sstadi1357.github.io/new-habitat-zero-web/)

> **Play the game:** https://sstadi1357.github.io/new-habitat-zero-web/

## About the project

Habitat Zero is an educational lunar-habitat simulation created by **Team WAAVES** for the **NASA International Space Apps Challenge**. The player takes on the role of a crew member living and working in a lunar research outpost. Across a five-day mission, you explore the habitat, complete scientific and maintenance tasks, manage limited time and resources, and respond to unexpected events that could affect the crew's safety.

The experience is designed to make the challenges of living and working on the Moon approachable through interactive gameplay. Players must decide how to use their time, when to prioritize research, and how to keep essential habitat systems operating.

**This is a student-created educational simulation.** Its habitat, events, and gameplay are fictional concepts informed by publicly available space-science references. It is not an official NASA product, a flight-accurate habitat model, or astronaut-training software. NASA does not endorse this project.

## Play

**[Launch Habitat Zero in your browser](https://sstadi1357.github.io/new-habitat-zero-web/)**

The browser version is hosted on GitHub Pages. For the source project and development files, see the [WAAVES GitHub repository](https://github.com/rahejaarya/WAAVES).

## Gameplay

The campaign spans five in-game days, with two work shifts per day. Each shift gives the player a limited number of actions, so planning matters. You can complete assigned work, investigate the habitat, conduct research, and prepare for mission events.

The mission includes events such as:

| Mission day | Example event or objective |
| --- | --- |
| Day 1 | Initialize the mission and become familiar with the habitat |
| Day 2 | Respond to dust contamination affecting the airlock and filters |
| Day 3 | Investigate a possible pressure-boundary leak |
| Day 4 | Respond to a solar-particle warning and shelter in a protected area |
| Day 5 | Manage the effects of a lunar seismic event |

Events and objectives are part of the game's fictional scenario and are intended to introduce real-world concepts such as habitat maintenance, environmental hazards, and crew decision-making.

## Features

- **First-person 3D exploration:** Move through a multi-room lunar habitat.
- **Eight habitat areas:** Explore the main room, dining room, garden, medical bay, laboratory, restroom, crew quarters, and airlock.
- **Five-day campaign:** Work through a sequence of mission days and changing conditions.
- **Time and action management:** Choose how to spend each shift and balance required tasks with optional research.
- **Interactive stations and tasks:** Use habitat equipment and complete activities involving inspection, cleaning, valves, dials, sequences, calculations, and sample collection.
- **Research and analysis:** Carry out scientific activities and earn research progress.
- **Mission events:** React to changing habitat conditions and environmental challenges.
- **Mission Control guidance:** Use the mission board to review objectives and stay on track.

Gameplay details may evolve as the project is updated.

## Controls

The current desktop controls are:

| Input | Action |
| --- | --- |
| W / A / S / D or arrow keys | Move |
| Mouse | Look around |
| E | Interact with nearby objects and stations |
| Space | Jump |
| Esc | Toggle mouse capture |

Some interactions may display additional on-screen instructions. The browser build may have slightly different behavior depending on the device and browser.

## Technology

- **Engine:** Godot 4.7
- **Language:** GDScript
- **Rendering:** Godot 3D Forward+ renderer
- **Physics:** Godot physics with the Jolt physics setting
- **Version control:** Git and GitHub
- **Web hosting:** GitHub Pages

## Run the project locally

To open the Godot source project on your computer:

1. Install [Godot 4.7](https://godotengine.org/download/).
2. Clone this repository:

        git clone https://github.com/rahejaarya/WAAVES.git
        cd WAAVES

3. Open Godot's Project Manager.
4. Choose **Import** and select the project.godot file in the cloned folder.
5. Open the imported project and press **F6** to run the current scene, or **F5** to run the project using its configured main scene.

If you only want to play, use the [browser version](https://sstadi1357.github.io/new-habitat-zero-web/) instead. You do not need to install Godot to play the hosted version.

## Repository structure

The main project files include:

| File or folder | Purpose |
| --- | --- |
| project.godot | Godot project configuration |
| main.tscn / main.gd | Main scene and game-level logic |
| campaign.gd | Campaign flow, mission progression, tasks, and events |
| player.tscn / player.gd | Player scene and movement/interactions |
| minimap.gd | Habitat navigation/minimap logic |
| assets/nasa/ | NASA-referenced visual assets and their attribution notes |

## NASA references and asset credits

The project uses selected publicly available NASA visual resources as references and assets, including material associated with:

- NASA Langley Research Center's Advanced Concepts Lab Habitat Demonstration Unit (Deep Space Habitat).
- NASA Goddard Scientific Visualization Studio lunar visualization resources, including Moon data informed by Lunar Reconnaissance Orbiter imagery and topography.
- NASA Apollo 11 and Apollo 17 imagery.
- NASA imagery of the Moon and the International Space Station.

Please see [assets/nasa/README.md](assets/nasa/README.md) for the detailed asset list, source links, and attribution information. NASA material is credited where used. The inclusion of NASA material does not imply NASA endorsement of Habitat Zero or Team WAAVES.

## Team

**Team WAAVES** developed Habitat Zero for the NASA International Space Apps Challenge. The project brings together game development, space-science research, interactive design, and teamwork to explore the challenges of sustaining a human presence on the Moon.

## Acknowledgements

- [NASA International Space Apps Challenge](https://www.spaceappschallenge.org/) for the challenge and inspiration.
- [NASA](https://www.nasa.gov/) and the NASA teams whose public educational and visualization resources informed parts of the project.
- [Godot Engine](https://godotengine.org/) for the open-source game engine.

## Feedback and issues

If you find a bug or have a suggestion, please open an issue in the [GitHub repository](https://github.com/rahejaarya/WAAVES/issues). When reporting a problem, include what you were doing, what you expected to happen, what happened instead, and your browser or operating-system details where relevant.

## License and reuse

No separate project license is currently provided in this repository. Unless a license is added, do not assume that the game's original code, artwork, or other project-created materials are available for unrestricted reuse. NASA assets remain subject to their respective source terms and attribution requirements.
