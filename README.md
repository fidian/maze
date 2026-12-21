Maze Game (in Bash)
===================

Try to escape a maze, which is randomly generated.

![Demo](demo.gif)

The game works in Bash 3.2 and newer versions.


Installation
------------

The `maze` file is the whole game, with its libraries built in. Download it, make it executable and run it; nothing else is needed.

    curl -fsSLO https://raw.githubusercontent.com/fidian/maze/master/maze
    chmod 755 maze
    ./maze


In-Game Controls
----------------

Press `?` at any time for help. Navigate the maze using arrow keys, `WASD`, `HJKL`, or even number pad keys. Pressing `M` provides you a map of the explored area. Both `Q` and escape will let you leave the maze, though the escape key in Bash 3.2 takes a full second to be detected properly.

Your goal is to find the ladder and escape this labyrinth.

When the output is a terminal, the game is drawn on the terminal's alternate screen, like other full-screen programs, so your scrollback is left alone. When the game ends, the normal screen comes back with the last view and the result on it. Ctrl-C also puts the screen back. `NO_COLOR` turns the colors off.


Command-Line Usage
------------------

There are a few options available when running `maze`.

* `--help` - Display a help message and a bit of a story behind how the player got into the maze.
* `--width=X` - Set the width of the board. Default is 20. See note about board size.
* `--height=Y` - Set the height of the board. Default is 10. See note about board size.
* `--seed=S` - Sets the random number generator's seed. Use an integer when seeding the generator.


### Board Size

The board is measured in cells, which is where the player can stand. If you imagine a sheet of graph paper, the player is always within one of the squares and the walls are drawn along the lines of the graph paper.

Multiply the width times the height to get the number of cells in the board. The time to create the maze increases with the total number of cells in the board. Below is a chart with the amount of time needed to generate mazes of different sizes on my computer.

|  Cells | Seconds |
|-------:|--------:|
|    100 |    0.09 |
|    250 |    0.25 |
|    500 |     0.7 |
|  1,000 |     1.9 |
|  1,500 |     3.7 |
|  2,000 |       6 |
|  3,000 |      12 |
|  4,000 |      21 |
|  6,000 |      44 |
|  8,000 |      82 |
| 10,000 |     120 |


Building
--------

The source is in `src/`: `src/libmaze` has the game's functions, and `src/maze` and `src/speed-test` are the programs. The `maze` and `speed-test` files in the root folder are built from them with [`bpm`] 2.1.0 or newer, which builds in the libraries listed in `bpm.ini`. Edit the files in `src/`, then build and commit both the sources and the built files.

    bpm install
    bpm run build
    ./maze

`speed-test` benchmarks the maze functions and the drawing of the 3D view. CI checks that the built files are up to date (`bpm run check`), runs ShellCheck and starts the built files without bpm (`test/smoke-test`).


License
-------

This project is placed under an [MIT License](LICENSE.md).


[`bpm`]: https://github.com/bpm-rocks/bpm
