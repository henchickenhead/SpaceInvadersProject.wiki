# Here is the Wiki Page for the Aliens Requirements, done by Henry Barber. 


## Requirements
I broke the aliens requirement down into the following smaller requirements:
1. Having the alien appear on the screen
2. Have a method to declare the group of aliens as an array
3. move the aliens left and right
4. detect when the border has been hit, drop the group down, and change their direction
5. randomly shoot when the aliens move
6. Have it so that the aliens get shot by the players bullets, and disappear, and the speed increases as aliens die. 
7. Collation

All screenshots of code displayed are from the final product or very close to. I thought to have my code be available as an exportable module, so that it can be imported onto whatever file we run the finished product on. This means that I chose to write classes and have the methods in them be the only parts being callable within my file and then I can import it elsewhere to make it easier to tie together.

### Requirement 1
Firstly, I set out to create the Alien sprites. 
I went onto an excel sheet as that is a straight forward way of outlining the pixel alien sprites. My aim was to make Aliens that fit in with the space invaders natural environment, but customise them to be unique to my group. I then went about making it so that each Alien is made up of the initials of people in my group, Henry Barber(me), Dylan Maguraushe and Tristan Butt. Here they are laid out on the spreadsheet: 

<img width="238" height="685" alt="image" src="https://github.com/user-attachments/assets/b8397058-0a3f-4974-a1cd-e262694e984a" />

Once I was done with that showing how the aliens would look, I started looking out how I would get them into my game. For this I watched the Lectures on blackboard which show a little bit on how to create sprites and objects visibly and have them show. I wrote out each alien sprite as a 2 dimensional Array. 
<img width="247" height="911" alt="image" src="https://github.com/user-attachments/assets/da2e992b-57e0-424b-9768-e6eeb9834372" />

I then looked online at the best way of having this display and so I reused some parts I had seen to create a method that builds the Alien on the screen: 
<img width="522" height="198" alt="image" src="https://github.com/user-attachments/assets/535ca50b-5335-4606-9c14-5af7c60abaa3" />

I then went and created a class for the tiles of the alien

<img width="424" height="162" alt="image" src="https://github.com/user-attachments/assets/c040effc-bb15-48e0-829a-c71b76a8baea" />

Here is what the aliens appear as on screen: 

<img width="35" height="36" alt="image" src="https://github.com/user-attachments/assets/3b2e8611-396d-4223-bf8c-6ab2a97ed3a2" />
<img width="35" height="37" alt="image" src="https://github.com/user-attachments/assets/ce398644-c2fa-407e-b573-99643b4adfff" />
<img width="41" height="33" alt="image" src="https://github.com/user-attachments/assets/e11127d8-0b3b-47a4-955e-b7bf8bd7c6b6" />

This marks the completion of requirement 1. I am happy with how this has gone so far and there is nothing too complex for anything to break on. Testing for this requirement went fine as there wasn't a whole lot that could have gone wrong. 

### Requirement 2 

Once my initial Alien class was complete, I set out to create a method that would create an array of Aliens and store that under one variable name that could be then accessed around the program. Very quickly I realised that this would need to be stored in a separate class so I created the class of Aliens. Here is where I will have methods that interact with all of the aliens. 

Here is the method I wrote that declares the bulk group of the aliens:

<img width="618" height="632" alt="image" src="https://github.com/user-attachments/assets/97a8b4b8-e9a2-4963-b832-0b51a1312afc" />

Which appears on the screen like so: 

<img width="455" height="206" alt="image" src="https://github.com/user-attachments/assets/3ae544d9-ee1f-4c04-8fcf-7f4c4acd8496" />

This was a little harder to test for as the size of the screen became an important factor as it then affects how big the Aliens should be, and I found it difficult to alter all of the spacing so I added in a parameter that affects the size of the aliens and as a knock on also deals with spacing of the aliens between each other as that was constantly subject to change with the alien size changing. This was self.tile_size, which was called a few times within the declaration of the aliens array that was just shown.

Something else I also had to do was make it so that the aliens could be shown on the screen from a single method call, which was used above, is this: 

<img width="397" height="94" alt="image" src="https://github.com/user-attachments/assets/a6cca310-f0b0-4520-a80d-1c89ca997ee2" />

### Requirement 3 
This requirement entails having the aliens be able to move left and right. Firstly, I set out to have a method in the individual alien class that just moves the alien left or right based on a Boolean for the direction. 

<img width="245" height="147" alt="image" src="https://github.com/user-attachments/assets/8b4d8008-bb4c-479b-8284-e82f3490bda0" />

Next I created a method in the Aliens class so that a method can be called once for it to have all of the aliens move. I made this to be able to be called from elsewhere, like the entire code for the aliens is, as I want it to be able to be modular and be able to called from another file, as I anticipate this being able to be put into one of my collaborators files to be used. When I initially was calling the mass movement method while running, it was moving far too quick and just escaped off the screen. To combat this, I created a counter parameter for the movement method, and so that only while the counter had a certain relationship with a number would it move. This was also how I was able to implement a variable speed functionality, as it takes in the counter, and compares it with a variation of the speed. 

<img width="506" height="222" alt="image" src="https://github.com/user-attachments/assets/262c1d74-60c4-411e-a9f9-7b2785d6e949" />

This shows how I was able to have the aliens group left and right, which completes this requirement. 

### Requirement 4 
This requirement is to do with the aliens detecting the border of the screen and dropping a level, and then changing directions. Firstly I started with creating a method in the Aliens group class, that runs through each alien to check whether the positioning of each is equivalent to or outside the edge of the desired area to roam. 

<img width="665" height="136" alt="image" src="https://github.com/user-attachments/assets/875b72a3-c650-4335-b55d-f90968d1ae8e" />


<img width="345" height="118" alt="image" src="https://github.com/user-attachments/assets/28577fb7-5b71-4ec2-af2b-c29c53c4242d" />

This method is called every frame to detect when the aliens are at the border, and then it runs the dropdown method, which is within the individual aliens class, which causes each alien to drop a layer, and to change direction. 

<img width="392" height="94" alt="image" src="https://github.com/user-attachments/assets/d766ac0d-8118-4e2a-849e-7156863631d8" />

That shows how I completed requirement 4. Testing this requirement was a bit more difficult before I had all of the requirements refined, as detection of the edge wasn't working quite right until I stored the xPos for each alien as I wasn't initially saving that. It was also a bit of a task when figuring out the spacing for how much the aliens would drop down by but then I came to the solution that it would be the same as the spacing between rows of aliens. 

### Requirement 5
This is the requirement relating to the aliens randomly shooting. To begin with, I created a new class for the bullets, as it would have its own declaration and method for moving, so it was easiest to have this be declared as its own class. It takes in a position as a parameter, so that it will be able to be shot from the alien. I was initially planning on having a pattern for it but then I realised it was a lot simpler to just have the bullets as a full square that drops down. I also have a method that moves the bullet, and its only purpose is, surprisingly, to move the bullet downwards. 

Here is the class for the Bullet: 

<img width="500" height="222" alt="image" src="https://github.com/user-attachments/assets/1a271e6b-9a70-4bbe-8fe9-5075e4b77fe6" />

Next I created a method in the individual alien class for it to shoot, as that is needed to be able to have the position of the alien so that it knows where the bullet should spawn from, and it also returns the bullet, so that it can be stored in an array later on. 

<img width="590" height="86" alt="image" src="https://github.com/user-attachments/assets/abda546d-2459-4809-99f0-5babfda60775" />

After that, I needed to have a method that gets called for the alien to be randomly selected out of the array, and I have chosen out of simplicity for the only the lowest alien of each column can shoot at a time, as this will prevent clutter. First I started with declaring the bullets as a sprite group to be added to within the alien group class.

<img width="371" height="20" alt="image" src="https://github.com/user-attachments/assets/5a7afe64-ea07-4c45-ac64-16a98229c0ec" />

After that, I created a method that firstly checks how many bullets are live, and then goes about trying to randomly select up to four aliens to shoot, then it calls the shoot method from the micro class and adds the bullet to the sprite group, meaning that only a handful of bullets can be live at once. 

<img width="382" height="422" alt="image" src="https://github.com/user-attachments/assets/f3e6a496-7c32-4a52-a5e3-32294cb379d9" />

Now that these bullets are all stored in a self contained sprite group, it means that they can be passed outside of the script to be accessed by the player code to detect when it gets shot. 

<img width="215" height="40" alt="image" src="https://github.com/user-attachments/assets/eaf72ea3-eab2-4f00-861a-700b6794571a" />

This was very difficult when testing as it took a lot of time getting the random shooting correct, as well as I wasn't able to test the effectiveness of the bullets until I had seen how the others in the group had their bullet detections set. The randomness was also very difficult as it wasn't behav0ing quite right and kept on firing from the same alien each time. 
Luckily I was able to mark requirement 5 as complete after that. 

### Requirement 6
This is in many ways the last proper requirement dealing only with the Aliens themselves. Luckily, because I have done everything as exportable classes and methods, only a handful of lines of my code need to be called from the collated file. 
For this, I just had to create a single method that gets called each frame, that takes in the Player bullets as a sprite group, and checks to see if it has collided with each of the aliens, and if it has, it removed the alien from the Array, and increases the speed by a small amount. 

<img width="706" height="248" alt="image" src="https://github.com/user-attachments/assets/f869c8c1-48cc-487d-b6ae-073ce9a7386b" />

This marks the end of my requirements on their own. After this I went on to work on collating the code altogether, which can be found in the collation wiki page, or [Here](https://github.com/henchickenhead/SpaceInvadersProject/wiki/Collation) 

### What went well and what could be improved
Overall I am very happy with how the aliens were put together, I was very happy with the look of the aliens and their overall behaviour. The movement wasn't too hard to sort out, but there was just the more difficult side of things which was the shooting, as not everything was so predictable when dealing with it. 

If I had another chance to do it, the only thing I would have added as well, is mechanics with scoring which I would have assigned to each alien, and would go up per layer. Add different difficulties. 