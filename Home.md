# A* Path Finding

This program finds the shortest path between a start point and an end point using the A* search algorithm, a popular informed search algorithm. Nodes are mapped into a 2D grid, with 8-way connectivity. The path is updated in real-time upon each move.

The heuristic used in this program is the Euclidean distance.

The program visualizes how the algorithm intelligently chooses which nodes to visit and which nodes to ignore during the search, it's pretty fun to play with.

This is implemented in Java, using my game engine (AdvancedGameEngine).

## Notations:

* Green Node: start point
* Blue Node: end point (destination)
* Grey Node: obstacle 
* Yellow Node: part of the path chosen by the algorithm. 
* Red Node: open cell, visited during the search.
* White Node: open cell, unvisited during the search.

## Controls:
* Left click the start point and move the cursor to move it (start point can't be a wall).
* Left click the end point and move the cursor to move it (end point can't be a wall).
* Right click or press the space bar while hovering over any cell to toggle its state (wall/open), except the start and end points.