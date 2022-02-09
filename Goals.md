# 2022
##  January
### Edit edges on an existing plate
* Give a list of tiles to a continent and update the shape of the continent
* Drag a point on the continent to generate a list of tiles
* Enter a mode where you can redraw the shape of a continent
## Stretch Goals
### Fix Undo edge and finish edge simultaneously
### Decentralise edges
* Find a new method for determining inside based on just the points of the outside
* Determine the shape of plate when the edges are not in the correct order
* Find a good way to implement movement directions for edges (maybe just use cratons)
Note: Keep drawing the same, have edges be stored as hashsets in the code. Store corners as seperate properties, corners overlap. Use corners as maximal bounds for quick maths on whether it intersects with a coord. After the edges that intersect the coord are determined, do hashset math not intersect to find all the horizontal edges that need special logic applied.
To find all corners have an aggregate hashset, next edge intersect with aggregate get results add edge to aggregate hashset

A corner is illegal if by polling the middle and the two edges I can't find the outside (using perpindicular to the direction)

To try: Test if finding all adjacent positions is expensive, don't store corners store adjacent edges. Get all adjacent tiles and try to make edges from them.
## February
### Move a continent
* Give a continent a movement direction and press a button to move it
* Allow different edges or cratons to have directions seperate from the continent
## Stretch Goals
### Undo button
* Create an action class with a previous and a current state
* Allow the user to return to a previous state by clicking a button
Notes: When a menu is selected have it add an action to change states (for buttons), to enter text writing mode (if text box is selected) or to do nothing (to stop items behind the menu from being activated) which will be processed as per usual.