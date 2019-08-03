# spPlayer
`spPlayer` is a class used for Single Player Players _(Note: Multiplayer IS NOT Planned.)_.

***

## Functions

### `__init__(self,rx,ry,name)`

`__init__` Is called when you Initialise the spPlayer class.

This function sets up the Player's core values,
* RoomX(rx)
* RoomY(ry)
* Name(name)
And adds the Player to the Player Ids.

**Expects int rx,int ry,str name.**

***

### `getId(self)`
Returns this Player's ID.

**Expects no Arguments.**

e.g `FunctionThatNeedsPlayerId(player.getId())`

***

### `getName(self)`
Returns this Player's Name.

**Expects no arguments.**

e.g `FunctionThatNeedsPlayerName(player.getName())`

***

### `directionalMove(direction)`
Moves the Player in the Specified Direction.

**CURRENTLY NOT FUNCTIONAL.**

**Expects direction direction.**

e.g `player.directionalMove(Directions.North)`

***
