# Knight tour puzzle (in Perl!)

This is a little program that I wrote ages ago. It solves an open knight tour on a chess board of arbitrary size, meaning that: 

- A knight is placed on the board;
- It moves around until it has visited all tiles;
- A tile may not be visited more than once;
- The program should finish the job in as few iterations as possible; meaning that "taking back" a step (backtracking) should be avoided.

Here's the solution for an 8x8 board. The kight starts at coordinate (2,2) which is step number 1, jumps to (0,2) which is step number 2, then to (2,0) and so on. You could change the starting position using flags `-x` and `-y`. Try `./knight-tour-puzzle -h` for usage info.

The 8x8 solution is found in 64 steps which is pretty optimal since this is an 8x8 board.

```
$ ./knight-tour-puzzle
Solved after 64 iterations:
   +----+----+----+----+----+----+----+----+
 0 | 45 | 20 |  3 | 58 | 37 | 22 |  5 | 26 |
   +----+----+----+----+----+----+----+----+
 1 |  2 | 57 | 46 | 21 |  4 | 25 | 38 | 23 |
   +----+----+----+----+----+----+----+----+
 2 | 19 | 44 |  1 | 52 | 59 | 36 | 27 |  6 |
   +----+----+----+----+----+----+----+----+
 3 | 56 | 51 | 60 | 47 | 32 | 39 | 24 | 35 |
   +----+----+----+----+----+----+----+----+
 4 | 43 | 18 | 55 | 64 | 53 | 34 |  7 | 28 |
   +----+----+----+----+----+----+----+----+
 5 | 50 | 61 | 48 | 33 | 40 | 31 | 10 | 13 |
   +----+----+----+----+----+----+----+----+
 6 | 17 | 42 | 63 | 54 | 15 | 12 | 29 |  8 |
   +----+----+----+----+----+----+----+----+
 7 | 62 | 49 | 16 | 41 | 30 |  9 | 14 | 11 |
   +----+----+----+----+----+----+----+----+
      0    1    2    3    4    5    6    7
```      

If you want the output as a pretty image, run the following. It requires that you have ImageMagick installed.

```
$ ./knight-tour-puzzle -g img.gif
```

![8x8 puzzle](img8x8.gif)

Just for kicks, here is the output of `./knight-tour-puzzle -b 64 -g img64x64.gif`, so a 64x64 board. This was solved in 4096 iterations, so still optimal, no backtracking.

![64x64 puzzle](img64x64.gif)

You can add the flag `-c` to have the program generate a *closed* knight tour, meaning that from its last position, the knight must be able to reach the starting position. The 8x8 or 16x16 solutions are trivial, but the 32x32 solution goes on forever. Apparently the algorithm could be improved ;-)
