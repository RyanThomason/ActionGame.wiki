# THE CORE TECHNICAL DESIGN DOCUMENT


Ryan Thomason, Devan Everette, and Sajid Rahman

5/7/23

## Table of Contents

1. [Asset List](#Asset-List)

2. [External Assets/Libraries](#External-Assets/Libraries)

3. [Classes List](#Classes-List)

4. [Code Organization](#Code-Organization)

5. [Code Guidelines](#Code-Guidelines)

6. [Branch Policies](#Branch-Policies) 

## Asset List
|Name|Assigned|Location|Description|Completed|Date|
|----|--------|--------|-----------|---------|----|
|Crosshair|Ryan|In-Game|crosshairpng.png|X|05/07/2023|
## External Assets/Libraries
|Assets|File Name|Source|
|------|---------|------|
|Gun|Gun.prefab|[https://assetstore.unity.com/packages/3d/props/guns/sci-fi-gun-162872](https://assetstore.unity.com/packages/3d/props/guns/sci-fi-gun-162872)|
|Missle Tower|Missle Tower.fbx|[https://sketchfab.com/3d-models/missile-turret-bf41ead41c924080ab5773902c968a23](https://sketchfab.com/3d-models/missile-turret-bf41ead41c924080ab5773902c968a23)|
|Pulse Tower|Pulse Tower.fbx|[https://sketchfab.com/3d-models/turret-2173ffbced46448c8ae4e07d987beb62](https://sketchfab.com/3d-models/turret-2173ffbced46448c8ae4e07d987beb62)|
|Tesla Tower|Tesla Tower.fbx|[https://sketchfab.com/3d-models/rusty-teslacoil-turret-3-of-3-a493bb91843149e8a57c591ac9c75316](https://sketchfab.com/3d-models/rusty-teslacoil-turret-3-of-3-a493bb91843149e8a57c591ac9c75316)|
|Enemy|Enemy.fbx|[https://sketchfab.com/3d-models/animated-low-poly-spider-game-ready-2d79c585b5404a23b7bcc0be06068283](https://sketchfab.com/3d-models/animated-low-poly-spider-game-ready-2d79c585b5404a23b7bcc0be06068283)|
|Gun Shot|laser-gun-19sf.mp3|[https://www.soundfishing.eu/sound/laser-gun (Laser Gun 19)](https://www.soundfishing.eu/sound/laser-gun)|
## Classes List
|Name|Assigned|Location|Description|Completed|Date|
|----|--------|--------|-----------|---------|----|
|Bullet|Ryan/Devan|In-Game|Handles the amount of damage enemies take and destroy of enemies after certain amount of damage|X|05/07/2023|
|BaseTower|Ryan/Devan|In-Game|Handles the core's health and the interaction of losing health when enemies come into contact with the core|X|05/07/2023|
|Enemy|Devan|In-Game|Handles the movement, rotation, and health of enemies |X|05/07/2023|
|EnemySpawner|Devan|In-Game|Handles the instantiation of enemy prefabs and the waves of enemy spawns|X|05/07/2023|
|Gun|Ryan|In-Game|Handles the shooting of projectiles and the overheat mechanic of the gun|X|05/07/2023|
|PlayerLook|Ryan|In-Game|Handles the first-person camera that interacts with the mouse movement of the player|X|05/07/2023|
|PlayerController|Ryan|In-Game|Handles the character movement velocity and gravity|X|05/07/2023|
|TowerBuilding|Sajid|In-Game|Handles the condition of if the player is in the plot to build the tower and presses 'e', then build the tower at this location|X|05/07/2023|
|TowerManager|Sajid|In-Game|Handles the tower range, damage, and attack speed. Also handles the tower following the nearest or farthest enemies and attacks the selected target|X|05/07/2023|
## Code Organization
![image](https://user-images.githubusercontent.com/73131611/236875288-34f95059-4c38-449c-b9db-d35d35a3bde3.png)



## Code Guidelines
- Clean Code
- Detailed comments

## Branch Policies
### Main
Used for the finished and finalized version of our game
### test-branch
Used as our merge branch for testing the game before uploading to the main branch
### dje-branch
Used for Devan's changes on the environment
### rmt-branch
Used for Ryan's changes on the environment
### rsaji-branch
Used for Sajid's changes on the environment