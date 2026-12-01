# Habitat Zero

**A 2D top-down lunar habitat survival and research game by Team WAAVES.**

[Play Habitat Zero in your browser](https://sstadi1357.github.io/new-habitat-zero-web/)

## About

Habitat Zero is an educational game created by Team WAAVES for the NASA International Space Apps Challenge. You are part of a crew living in a lunar research habitat. Across a five-day mission, choose tasks, operate habitat stations, conduct research, and respond to changing mission conditions.

The game introduces ideas related to lunar habitats, life-support systems, scientific research, and crew decision-making through interactive gameplay.

This is a student-created educational simulation. Its habitat, events, and gameplay are fictional concepts informed by public space-science resources. It is not an official NASA product, a flight-accurate habitat model, or astronaut-training software. NASA does not endorse this project.

## Play

**[Launch the browser version](https://sstadi1357.github.io/new-habitat-zero-web/)**

## Gameplay

- **Five-day campaign:** Work through a sequence of mission days and changing conditions.
- **Two shifts per day:** Choose one task each morning and afternoon.
- **Interactive tasks:** Visit habitat stations and complete activities.
- **Mission events:** Respond to environmental and equipment challenges.
- **Research:** Learn about the systems and science involved in living on the Moon.

## Controls

| Input | Action |
| --- | --- |
| W / A / S / D or arrow keys | Move |
| Tab | Open the task board and choose a task |
| E | Use the selected task's machine or interact with a bed |
| Esc | Close the current panel |

## Run locally

1. Install [Godot 4.7](https://godotengine.org/download/).
2. Clone this repository:
   
       git clone https://github.com/rahejaarya/WAAVES.git
       cd WAAVES

3. Open the root `project.godot` file in Godot.
4. Press F5 to run the game.

## Project structure

The 2D game is the root Godot project on the `main` branch.

| Path | Purpose |
| --- | --- |
| `project.godot` | Godot project configuration |
| `scenes/` | Main level, player, campaign, and HUD scenes |
| `scripts/` | Gameplay, campaign, task, and player logic |
| `art/` and `ui/` | Pixel art, fonts, and interface assets |
| `Moonbase/` | Third-party Moonbase tileset and its terms |
| `tools/` | Scene and art generation tools |

The earlier 3D Godot prototype is preserved separately on the [`3d-game` branch](https://github.com/rahejaarya/WAAVES/tree/3d-game).

## Team and acknowledgements

Created by Team WAAVES for the NASA International Space Apps Challenge. NASA public educational and visualization resources informed selected aspects of the project. Their use does not imply NASA endorsement.

## Asset terms and licensing

Third-party assets retain their own terms. In particular, review the terms file in `Moonbase/` before reusing the Moonbase tileset. No repository-wide license is currently provided, so do not assume the original code and artwork are available for unrestricted reuse.

## Feedback

To report a bug or suggest an improvement, [open an issue](https://github.com/rahejaarya/WAAVES/issues).
