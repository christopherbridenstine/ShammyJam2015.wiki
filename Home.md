Welcome to the ShammyJam2015 wiki!


I created some code to create a cursor and move the cursor object around in 3d space so that it can be moved from one location to the next.  It should be in the github repository under the branch called cbride.  I have to work in a sec, so I'l be back in Ann Arbor around midnight tonight.


Things to do:

Code to move the objects of objGrid in 3d spac (A lot of this is very similair to what I have done in the cursor manager)
* Code to keep track of where an object's position in 3d space based on its position in the array
* Code that knows where an object is in 3d space and whether it is where that is the same as where it should be based on its position in the array
* Code to move the object to or toward that correct location


Code to rearrange the objects of objGrid:
* A function to change where an object's position within objArray
* Different functions to change the position of multiple objects within objArray.  This will allow a single function to move multiple things.

Code to make the game wait while things are moving:
* A function that is run every update step to check if any object isn't currently where it should be (generally because it is still moving) and prevent the user from making inputs.
* Code to keep track of when all things are where they should be, and then waits for user input.

Code to get user input:
* Up, Down, Left, Right controls that move the cursor
* An action button that rearranges the objects in some manner

Code to determine an end game state:
* A function that is run after every rearrangement that checks if the game is completed.

Art Assets:
*A background for the gameplay environment
*Icons for the objects of objectgrid
*A better cursor

Sound:
Sound effects for moving the cursor
Sound effects for activating a rearrangement button
Sound effects for game complete
Some sort of appropriate music