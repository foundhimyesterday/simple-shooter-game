# Simple Shooter Game

A beginner-friendly shooting game built with Unity.

## Features
- Player character with movement controls
- Shooting mechanics with mouse aiming
- Enemy spawning and AI behavior
- Score tracking system
- Simple UI

## Getting Started

### Prerequisites
- Unity 2022.3 LTS or later
- Visual Studio or preferred C# editor

### Installation
1. Clone this repository:
   ```bash
   git clone https://github.com/foundhimyesterday/simple-shooter-game.git
   ```
2. Open the project in Unity Hub
3. Wait for assets to import
4. Open the main scene in `Assets/Scenes/`
5. Press Play to test the game

## Controls
- **WASD** or **Arrow Keys** - Move around
- **Mouse** - Aim your weapon
- **Left Click** - Shoot
- **ESC** - Pause (optional - can be implemented)

## Project Structure
```
Assets/
├── Scripts/
│   ├── Player.cs          # Player controller and shooting
│   ├── Enemy.cs           # Enemy AI and health
│   ├── Projectile.cs      # Bullet behavior
│   └── GameManager.cs     # Game state and spawning
├── Scenes/
│   └── MainScene.unity    # Main game scene
└── Prefabs/
    ├── Player.prefab      # Player prefab
    ├── Enemy.prefab       # Enemy prefab
    └── Projectile.prefab  # Projectile prefab
```

## Game Flow
1. Player spawns in the center of the screen
2. Enemies spawn randomly around the player
3. Player moves with WASD and aims with mouse
4. Click to shoot enemies
5. Each enemy killed adds 10 points
6. Enemies move toward the player and can collide

## Next Steps to Expand
- Add player health and lives
- Add different enemy types
- Implement power-ups
- Add sound effects and music
- Create different difficulty levels
- Add a main menu and game over screen
- Implement particle effects

## Development Notes
- This is a learning project - feel free to modify and expand!
- Contribute improvements via pull requests
- Report bugs or suggest features via GitHub Issues

## License
MIT
