Structure
1.	Definition of classes - a class for every type of onscreen object
2.	Initialisation - initialise the display and create the starting objects
3.	Game loop - check for user input and update all the on screen objects

Use of Pygame
The programme makes use of the pygame modules:
pygame.pygame.Sprite class - all the classes in the programme are based on the pygame sprite class. The update() method of this class is designed to be overidden to control sprite behaviour referencing this link i found https://www.pygame.org/docs/ref/sprite.html and I have used this to update behaviour of each on screen objects Use. The update() method is called for every sprite during each iteration of the game loop to achieve this.
pygames.sprite.Groups - I have made use of pygame sprite groups as this provides an easy way to call the update() method for every sprite as well as to draw every sprite. sprite groups are also used to detect collisions (see below)

Pygame.sprite.collisiondetect() - this is used to detect collisions between sprites. For the gun platform implementation, the gun platform has to detect if it has collided with any sprites in the group of bomb sprites and the bullet objects have to detect if they have collided with any sprites in the space invaders group. All  sprite objects are added to a sprite group when created and removed from that group when they go out of scope (i.e. they are destroyed in a collision or they leave the visible screen area)
pygame.surface - the screen on which all the sprites are drawn

Sprite Editor
All sprites were drawn using pskit on-line sprite editor [include reference].
The following is a list of sprites used for the gu platform implementation:
1.	Gun Platform - image of the gun platform
2.	Gun Platform eplode 1 - 
3.	Gunplatform explode 2
4.	Gun platform explode 3
5.	Bullet
6.	Game over - displays game over when the gun platform has been killed three times
7.	Spaceinvader - used to test the gun platform implementation
8.	Bomb - bomb dropped by space invaders used to test the gun platform implementation 

Classes

GunPlatform (based on pygame.Sprite.Sprite)
Behaviour - There will be only one gun platform object which is created at programme initialisation. The gun platform is the only object that will respond to user input. Pressing the space bar will cause the gun to fire a bullet each time it is pressed. Holding down the left or right arrow buttons will cause the gun platform to move left and right. If the Gun Platform collides with a Space Invader bomb, it will explode. The gun platform will be reset when it is destroyed if there are lives left.  There will be a total of three lives so the third time the gun platform is destroyed, it will not be reset and the game will end.

Data - the gun platform class will hold the following data attributes about the itself:
      Lives left - the number of lives before the platform won’t reset and the game ends
      X and Y location - the co-ordinates at which the gun platform will be drawn
      image - used to hold the gun platform image
Methods -
     __init__(x,y) - the __init__ method will set the starting location when the gun platform is created
      shootBullet() - this will create a bullet object at the end of the gun platform barrel. It is also added to the bullet_sprites group. This method can be called when user input for firing the gun is detected in the game loop.
      explode() - triggers the animation for the gun platform exploding and decreases the number of lives left. This method should be called when the gun platform collides with a space invaders group bomb.
      update() - this overrides the base sprite update() method and should be called at every iteration of the game loop. This method detects if the gun platform has collided with any sprites in the bomb_sprites group. If it has, the explode() method is called.


******* Add the other classes here ******

Programme Initialisation
The start of the main programme initialise the starting state of the game by doing the following.
1.	set up a game window and a pygame surface on which the sprites can be drawn
2.	Create the sprite groups
3.	create the initial game objects and give them the correct starting positions. All the sprites must be added to the relevant sprite groups.
Game Loop
The game loop iterates until a pygame.QUIT event is detected (i.e. the user closes the game window). The structure if the game loop is as follows:

Draw the background image which clear the screen

Check for user input events - valid events are
      Quit - the game ends
      Space bar pressed - the fire Bullet() method on the gun platform is called
      Left arrow key held down - the moveLeft() method on the gun platform is called
      Right arrow key held down - the moveRight() method on the gun platform is called

Update sprites - each sprite update() method is called to update spright behaviour.

Draw sprites - all sprites in each sprite groups are redrawn

Screen updated - the display is updated to display the sprites




