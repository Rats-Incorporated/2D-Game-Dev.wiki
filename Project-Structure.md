# Project Structure Overview
This page contains information pertaining to how things are structured within the project files. This shows where different files go, how things are accessed, as well as general guidelines to aim for when adding to the project.

## Script Process Flow
Planned section for adding a visual of which scripts interact with which systems behind the scenes.

## Folder Layout
In the overarching `2D-Game-Dev/Unity Files/Assets` folder, the relevant structure is as such:
```
Assets/
  Animations/
  Materials/
  PreFabs/
  Scenes/
  Scripts/
  Sprites/
  Tests/
  Tiles/
```

`Animations` are where relevant files and scripts are located for animation related functions.

`Materials` are where shaders and other related Unity material objects are stored.

`PreFabs` are for premade and configured objects that can be dropped into a given scene.

`Scenes` are where the level scenes are stored, as well as testing environments.

`Scripts` are where the general scripting files go, for player movement, game logic, etc.

`Sprites` are where the 2D sprite files are located.

`Tests` are where automatic tests are located.

`Tiles` are for the tile sets that are used in development.

Generally, try to keep newer additions in line with this file setup, we may add more in the future and that should be reflected on this page moving forward. Additionally, as the project grows, there will likely be additional subfolders to each of these.

Additionally, the home folder houses all the general information related to the project, stored in markdown files.