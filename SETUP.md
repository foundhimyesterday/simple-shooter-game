# Game Setup Instructions

Follow these steps to set up your shooter game in Unity:

## 1. Create the Scene
1. Create a new 2D scene and name it `MainScene`
2. Save it to `Assets/Scenes/`

## 2. Set Up the Player
1. Create a new 2D sprite (Sprite > Square)
2. Name it "Player"
3. Add components:
   - Rigidbody2D (Body Type: Dynamic, Gravity Scale: 0, Freeze Rotation Z)
   - CircleCollider2D (Check "Is Trigger")
   - Add the `Player.cs` script
4. Tag it as "Player"
5. Add a child object called "FirePoint" (empty GameObject positioned ahead of player)

## 3. Set Up the Enemy
1. Create a new 2D sprite (Sprite > Square)
2. Name it "Enemy"
3. Add components:
   - Rigidbody2D (Body Type: Dynamic, Gravity Scale: 0, Freeze Rotation Z)
   - CircleCollider2D (Check "Is Trigger")
   - Add the `Enemy.cs` script
4. Tag it as "Enemy"
5. Drag into `Assets/Prefabs/` folder to create a prefab

## 4. Set Up the Projectile
1. Create a new 2D sprite (Sprite > Square, make it smaller)
2. Name it "Projectile"
3. Add components:
   - Rigidbody2D (Body Type: Dynamic, Gravity Scale: 0, Constraints: Freeze Rotation Z)
   - CircleCollider2D (Check "Is Trigger")
   - Add the `Projectile.cs` script
4. Drag into `Assets/Prefabs/` folder to create a prefab

## 5. Set Up the Game Manager
1. Create an empty GameObject named "GameManager"
2. Add the `GameManager.cs` script
3. In the Inspector, assign:
   - Enemy Prefab: (drag the Enemy prefab)
   - Adjust Spawn Rate and Spawn Distance as desired

## 6. Set Up the UI
1. Create a Canvas
2. Add a TextMeshPro Text element for score
3. Assign it to the GameManager's Score Text field
4. Position and style as desired

## 7. Configure Player Script
1. Select the Player object
2. In the Player script component:
   - Drag the Projectile prefab to "Projectile Prefab"
   - Drag the FirePoint child object to "Fire Point"

## 8. Test the Game
1. Press Play
2. Use WASD to move
3. Move mouse to aim
4. Click to shoot
5. Enemies should spawn and move toward you

## Troubleshooting
- **Player not moving?** Check that Rigidbody2D constraints don't freeze X/Y positions
- **Can't shoot?** Verify FirePoint is assigned and Projectile prefab is in the field
- **Enemies not spawning?** Check that Enemy prefab is assigned to GameManager
- **No score display?** Ensure TextMeshPro object is assigned to GameManager

Have fun! 🎮
