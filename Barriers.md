# Wiki Page for the Barriers Requirement, done by Dylan Maguraushe.

## Requirement

For my requirement this involved making sure that I have four green barriers that take damage by player bullets and enemy bullets. I will show pictures of code that highlights each stage of completing this requirement.

<img width="821" height="159" alt="Screenshot 2025-12-11 192107" src="https://github.com/user-attachments/assets/1ace25f1-8ee3-4ccc-903b-57bfd39fe178" />

In this code I created two sprite groups with the names 'player_bullets' and 'enemy_bullets' to hold bullets fired by the player and the enemy and the distinct reason why I used two sprite groups instead of one is because it personally works for me as a distinction between the two in terms of coding so that I can easily understand how I'm going to do the game logic and much simpler for collision handling. This is important because without these sprite groups, the player (Gunship) and enemy (Alien) would not be able to shoot projectiles at all which would affect game enjoyment massively. Also, the game would be unplayable as there would not be any key objective to the game in terms of defeating enemies and dodging projectiles in order to beat the game and, there would be no end (Game Over) to the game.

<img width="982" height="756" alt="Screenshot 2025-12-10 092525" src="https://github.com/user-attachments/assets/ba999da2-a423-48a3-abeb-f0a63a29d34e" />

In this code I started off by creating a class called 'Tile' based off an element to build large structures in my game, with this being the four green barriers and, I also went with this class because I realised it is much easier for tile removal as it uses a more granular process. I then added some variables such as size and colour to give my object colour and portray how it looks on the screen. Moreover, I made sure that the size parameters and position of the 'Tile' class was all good so that my barriers look good in game and handle collision handling as each tile with 1 is very important in the game for bullet collision. Finally, I created the shape by defining the tiles with 1s and 0s for where to put a tile and where to leave it empty just like binary and this is essentially done as a design for the barriers so that they don't look visually unappealing for the player experience. 

This is the image I created for the barrier that goes along with 3 other barriers.  <img width="104" height="60" alt="Screenshot 2025-12-09 221504" src="https://github.com/user-attachments/assets/f48d581d-ef4b-4366-9e62-eb12e9034b23" />

<img width="812" height="518" alt="Screenshot 2025-12-10 092726" src="https://github.com/user-attachments/assets/f7c9c73c-65c8-48eb-9e57-5b50d92ded87" />

This code is the complete tile shape build for the 2D pattern above being the green barrier for the game. In this code I mainly focused on size and position handling with the tile size being 3, making sure that the barrier is not too big for the game as the game would be quite low in terms of gameplay difficulty.

<img width="801" height="525" alt="Screenshot 2025-12-10 095406" src="https://github.com/user-attachments/assets/a5d48a85-02cf-48d9-bf06-18b79cc97ce5" />

This code is all about the barrier creation using a Sprite Group with each of the barriers having different positions near the bottom of the screen for the game so that the gunship in the game can move around adequately whilst being able to maintain cover so that they're not eliminated in the line of fire. They each have good spacing for our Space Invaders game and are drawn to the screen so that they display to the person playing.

<img width="940" height="631" alt="Screenshot 2025-12-10 140150" src="https://github.com/user-attachments/assets/1da0aace-6599-4174-8659-57296f32a8eb" />

For the above code I focused on the bullet barriers collision handling for the player bullets and enemy bullets with the 'sprite collide' function. I then focused on the movement of the bullets with the player bullets moving upward, which is toward the enemy, and enemy bullets moving downward, which is toward the player (Gunship) and making sure that when the bullet goes off-screen, it is deleted so that performance of the game is not interrupted. This is indicated in the Pycharm terminal in the demonstration of my solution video with the 'edge of the screen' warning for the bullet meaning that there is a signal in my game that goes off when the bullet is there and initiates a deletion of the bullet.

## Issues Faced

The issues I faced were related to the collision logic for the barriers as I had to make sure that the sprite group for my barriers was the same as the player.py and aliens.py that Tristan and Henry were working on. If not, the player bullets and enemy bullets would not collide with the barrier even if I have implemented the sprite collide function. Another issue I faced was the amount the barrier was being destroyed so I had to implement a granular process whereby the barrier is diminished gradually rather than abruptly.

### Conclusion

This is the requirement 3 complete with four green barriers on the game screen that take damage from the player and enemy. I tested this code in terms of each tile being removed, enemy and player bullets diminishing the barriers and there being no crashes when all the tiles are destroyed. It is working as expected.

Note on Code Versions: This code has been slightly restructured to align with the rest of the project and additions have been made in the shape.py section on GitHub. However, the code shown above still works as intended with regard to game logic and collision handling.