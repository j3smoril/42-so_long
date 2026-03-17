![header so_long](assets/header_so_long.png)

The so_long project is a small 2D game that serves as an introduction to graphical programming in the 42 curriculum. Its main goal is to teach window management, event handling, textures, and sprites using the MiniLibX graphics library.

## Game Objective
The player controls a character that must move through a map and collect every collectible item available. Once all collectibles have been gathered, the player must reach the exit tile to finish the level and win. The challenge is to complete the map in as few moves as possible.

### Controls and Mechanics
- The player can move in the four basic directions, usually with the W, A, S, and D keys.
- The character cannot pass through walls.
- The program must properly handle the game window and close cleanly without memory leaks.
​
### Map Requirements

The executable takes a single argument: the path to a map file with the .ber extension. This text-based map must follow strict rules for the game to run correctly.

- The map must be rectangular and completely surrounded by walls.
- The valid characters are 0 (empty space), 1 (wall), C (collectible), E (exit), and P (player starting position).
- The map must contain at least one collectible, exactly one exit, and exactly one player starting position.
​