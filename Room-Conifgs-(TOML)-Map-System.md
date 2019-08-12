# The Room System

### *(also known as the Map System!)*

Well, now that you have some basic commands, how do you move?

The answer is; You can't move without a map.


***

## What is a Map?

A Map is a List of Strings.

Each line of the map is a "Y" Value, and each Character is an "X" Value.

A Very basic map Looks like this:

  ```py
  ['1####',
   '13131',
   '2#1##',
   '##22#']
```
This Map is 5x4.

## What does the map do?

The map defines the Walkable Space in the World.

Each Character, or X Value Corresponds to a Character in the `Configs/Rooms.toml` file.

The Engine uses the `Configs/Rooms.toml` file to define the Attributes of each Room.

## How do i make new rooms?

You'll need to Add it to the map, and then if it's a new type of room, you'll have to define it in `Configs/Rooms.toml`.

So, if we take the Map
  ```py
  ['1####',
   '13131',
   '2#1##',
   '##22#']
```
And say, i want to add another, 4th Room value, I'd change it to look like this;
  ```py
  ['1##4#',
   '13131',
   '2#14#',
   '##22#']
```
Now the map Position Exists. But what if i try to play right now?

Well, currently Type '4' doesn't exist, so when we try to move into that space:
```
"mapSystem.py", line 34, in getMapPosInfo
    roomType = roomTypes[theMap[ry][rx]]
KeyError: '4'
```
**IMPORTANT: MAY DEFAULT TO NULL.**

It crashes because it doesn't know what to do!

## How to define the Rooms?
You're going to have to modify `Configs/Rooms.toml`.

The format of this config file is [TOML](https://github.com/toml-lang/toml).

The room is defined like so:
```toml
[character]
Name = 'Name'
Directions = { N = true, E = true, S = true, W = true }
Objects = [1] #Object Ids.
Image = 'images/Image.png'
Colour = ['255','128','128']
```
So, in our earlier example, we'd add
```toml
[4]
Name = 'Room4'
Directions = { N = true, E = true, S = true, W = true }
Objects = []
Image = 'images/Colors.png'
Colour = ['255','255','128']
```
To the `Configs/Rooms.toml`.