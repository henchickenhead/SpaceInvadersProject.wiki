# Here is the Wiki Page for the Aliens Requirements, done by Henry Barber. 
## Requirements
I broke the aliens requirement down into the following smaller requirements:
1. Having the alien appear on the screen
2. Have a method to declare the group of aliens as an array
3. move the aliens left and right
4. detect when the border has been hit, drop the group down, and change their direction
5. randomly shoot when the aliens move
6. Have it so that the aliens get shot by the players bullets, and disappear, and the speed increases as aliens die. 


### Requirement 1
Firstly, I set out to create the Alien sprites. 
I went onto an excel sheet as that is a straight forward way of outlining the pixel alien sprites. My aim was to make Aliens that fit in with the space invaders natural environment, but customise them to be unique to my group. I then went about making it so that each Alien is made up of the initials of people in my group, Henry Barber(me), Dylan Maguraushe and Tristan Butt. Here they are laid out on the spreadsheet: 

<img width="238" height="685" alt="image" src="https://github.com/user-attachments/assets/b8397058-0a3f-4974-a1cd-e262694e984a" />

Once I was done with that showing how the aliens would look, I started looking out how I would get them into my game. For this I watched the Lectures on blackboard which show a little bit on how to create sprites and objects visibly and have them show. I wrote out each alien sprite as a 2 dimensional Array. 
<img width="247" height="911" alt="image" src="https://github.com/user-attachments/assets/da2e992b-57e0-424b-9768-e6eeb9834372" />

I then looked online at the best way of having this display and so I reused some parts I had seen to create a method that builds the Alien on the screen: 
<img width="522" height="198" alt="image" src="https://github.com/user-attachments/assets/535ca50b-5335-4606-9c14-5af7c60abaa3" />

I then went and created a class for the tiles of the alien, as well as a separate class for the alien behaviour:

<img width="424" height="162" alt="image" src="https://github.com/user-attachments/assets/c040effc-bb15-48e0-829a-c71b76a8baea" />
<img width="516" height="244" alt="image" src="https://github.com/user-attachments/assets/9d2dc890-3330-46e2-9ed7-e3080e22fcfc" />

Here is what the aliens appear as on screen: 

<img width="35" height="36" alt="image" src="https://github.com/user-attachments/assets/3b2e8611-396d-4223-bf8c-6ab2a97ed3a2" />
<img width="35" height="37" alt="image" src="https://github.com/user-attachments/assets/ce398644-c2fa-407e-b573-99643b4adfff" />
<img width="41" height="33" alt="image" src="https://github.com/user-attachments/assets/e11127d8-0b3b-47a4-955e-b7bf8bd7c6b6" />

This marks the completion of requirement 1. I am happy with how this has gone so far and there is nothing too complex for anything to break on. Testing for this requirement went fine as there wasn't a whole lot that could have gone wrong. 

### Requirement 2 
<img width="455" height="206" alt="image" src="https://github.com/user-attachments/assets/3ae544d9-ee1f-4c04-8fcf-7f4c4acd8496" />

