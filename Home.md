Welcome to the RubiksStuff wiki!

This program generates random move sequences for Rubik's cubes of different sizes, dimensions and shapes and finds the recurrence length of that sequence (number of times executing sequence on cube to get to original state).

Types: 0- 4D+ cube, 1- Megaminx (dodechahedral cube), 2- 3D cube, 3- Pyraminx (tetrahedron). 
So parameters like this:
type,d(dimension of cube, set to 3 for anything not type = 0), n(number of cubelets across on each face), l(length of the move sequence)

We generate random move sequences to see the maximum of these recurrence lengths for each cube. To find the recurrence length, I already found the upper bound on the recurrence length in my Java program, and there are poss tables that have prime powers (see mathematics of table).


Files Needed:
To run this program, you need to download the zip file linked below, extract it, and then put the "rubiks" folder in a folder on your computer. Then you type in that directory's name (with no \ at the end) and that tells the program where all the files are.
Link: [Files Link](https://drive.google.com/file/d/1-tKyTCT-CatpexSoosACA4A15bDTfiFI/view?usp=sharing)


Credit:
Credit goes to [Don Hatch](http://www.plunk.org/~hatch/) for the base program I used to generate the movesets for 4+ dimensional cubes [MagicCubeNdSolve](http://www.plunk.org/~hatch/MagicCubeNdSolve/MagicCubeNdSolve.java).