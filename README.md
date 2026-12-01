# Habitat Zero

**A 2D top-down lunar habitat survival and research game created by Team WAAVES.**

[**Play Habitat Zero in your browser**](https://sstadi1357.github.io/new-habitat-zero-web/)

## Overview

Habitat Zero is an educational game developed for the NASA International Space Apps Challenge. The player takes the role of a crew member living and working in a lunar research habitat.

Across a five-day mission, players choose tasks, visit habitat stations, conduct research, and respond to changing mission conditions. The game uses interactive gameplay to introduce ideas related to lunar habitats, life-support systems, scientific research, and crew decision-making.

Habitat Zero is a student-created educational simulation. Its habitat, mission events, and gameplay are fictional and are not intended to represent a flight-accurate lunar base or provide astronaut training. This project is not affiliated with or endorsed by NASA.

## Play online

The browser version is available here:

**[Launch Habitat Zero](https://sstadi1357.github.io/new-habitat-zero-web/)**

## Gameplay

- **Five-day mission:** Progress through a sequence of mission days.
- **Two shifts per day:** Choose a task for each shift and manage your available time.
- **Habitat exploration:** Move around the lunar habitat and interact with stations.
- **Interactive tasks:** Complete activities connected to habitat operations and research.
- **Mission events:** Respond to changing conditions and equipment-related challenges.
- **Learning through play:** Explore concepts related to living and working on the Moon.

## Controls

| Key | Action |
| --- | --- |
| W, A, S, D or arrow keys | Move |
| Tab | Open the task board and choose a task |
| E | Interact with a task station or bed |
| Esc | Close the current panel |

## Run the game locally

### Requirements

- [Godot 4.7](https://godotengine.org/download/)
- Git

### Setup

1. Clone this repository:

   ```bash
   git clone https://github.com/rahejaarya/WAAVES.git
   cd WAAVES
   ```

2. Open the repository's root `project.godot` file in Godot 4.7.
3. Import the project if Godot prompts you to do so.
4. Press **F5** to run the game.

The 2D game is the main project on the `main` branch.

## Project structure

| Folder or file | Description |
| --- | --- |
| `project.godot` | Godot project configuration |
| `scenes/` | Game scenes, including the habitat, player, and interface |
| `scripts/` | Gameplay and supporting logic |
| `art/` and `ui/` | Visual assets and interface resources |
| `art/` | Original Habitat Zero pixel art, including lunar ground and props |
| `tools/` | Project tools and supporting scripts |

The original 3D prototype is preserved on the separate [`3d-game` branch](https://github.com/rahejaarya/WAAVES/tree/3d-game).

## Built with

- **Godot 4.7**
- **GDScript**
- **Git and GitHub**

## Team

Created by **Team WAAVES** for the NASA International Space Apps Challenge.

## Credits and asset terms

The 2D project's lunar ground, rocks, and craters are original artwork created for Habitat Zero. The 2D project no longer includes the third-party Moonbase asset pack or artwork derived from it.

No project-wide open-source license is currently provided. Unless a specific asset or file has its own license, do not assume that the project's code or artwork may be reused or redistributed.

## Feedback and contributions

Found a bug or have an idea for an improvement? Please [open an issue](https://github.com/rahejaarya/WAAVES/issues) in this repository.
