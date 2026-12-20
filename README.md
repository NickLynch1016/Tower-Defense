# Tower Defense

A 3D tower defense game developed in Unity using C#. Players defend their factory against waves of enemies by constructing defensive structures and managing resources.

## Gameplay Screenshots

### Game Overview
Displays the main gameplay interface, including factory health, available resources, building options, and wave progression.

<p>
  <img src="Screenshots/GameOverview.png" alt="Game Overview" width="700">
</p>

### Grid-Based Building Placement
Demonstrates the grid-based construction system and placement validation.

<p>
  <img src="Screenshots/BuildingPlacement.png" alt="Building Placement" width="700">
</p>

### Enemy Defense
Shows friendly units defending the factory against advancing enemy waves.

<p>
  <img src="Screenshots/EnemyDefense.png" alt="Enemy Defense" width="700">
</p>

### Resource Collection
Demonstrates resource collectors and the option to configure automatic or manual deployment.

<p>
  <img src="Screenshots/ResourceCollection.png" alt="Resource Collection" width="700">
</p>

## Features

- **Grid-Based Building System:** Place defensive and resource-generating structures using a grid-based placement system with occupancy validation.
- **Resource Management:** Deploy resource collectors to gather resources and return them to the factory.
- **Wave-Based Gameplay:** Face progressively larger waves of enemies with randomized enemy types.
- **Combat System:** Automated turret targeting, projectile attacks, and collision detection between player and enemy projectiles.
- **Multiple Enemy Types:** Encounter bomber, shooter, and resource-collecting enemies with different behaviors and objectives.
- **Structure Management:** Monitor building health, sell structures, and manage available resources.

## Technologies Used

- C#
- Unity
- Unity Physics and Raycasting
- Unity UI

## Project Structure

- `Assets/Animations` - Animation assets.
- `Assets/Effects` - Visual effects.
- `Assets/Materials` - Materials used throughout the game.
- `Assets/Models` - 3D models.
- `Assets/Prefabs` - Reusable game objects.
- `Assets/Scenes` - Unity scenes.
- `Assets/Scripts` - C# gameplay scripts.
- `Assets/Sprites` - Sprite assets.
- `Screenshots` - Gameplay screenshots displayed in this README.

## Getting Started

1. Clone this repository.
2. Open Unity Hub.
3. Select **Add Project from Disk** and choose the cloned project folder.
4. Open the project using a compatible Unity Editor version.
5. Open the game's main scene from `Assets/Scenes` and run it in the Unity Editor.