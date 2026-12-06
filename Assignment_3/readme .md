# AI Assignments – Assignment 3

## Overview
This assignment contains implementations of different Artificial Intelligence search algorithms and pathfinding techniques using Python.

## 1. Dijkstra's Algorithm for Indian Cities (Main Project)

Introduction
In this , Dijkstra's algorithm is implemented to find the shortest route between two Indian cities based on the road distances provided in the dataset.

The cities are represented as nodes, while the roads connecting the cities are represented as edges. Each edge has a weight representing the distance between two cities in kilometres.

The main objective is to calculate the shortest possible route and the total travel distance between the selected source and destination cities.

Dataset Description :

 uses an Indian cities dataset containing the following columns:

Column        Description

Origin        Starting city of a road connection.

Destination   Connected city.

Distance        Distance between the two cities in kilometres.

The dataset is loaded using the Pandas library.

Working Procedure

Graph Construction :

An empty graph is created using a Python dictionary.

Each city is represented as a node, and its connected cities are stored along with their corresponding road distances.

The graph is constructed as an undirected weighted graph, meaning that a connection can be travelled in both directions.

Apply Dijkstra's Algorithm

The algorithm starts from the selected source city.

Initially, the distance of the source city is set to zero.

A priority queue stores cities according to their current shortest known distance.

The city with the minimum distance is selected.

Its neighbouring cities are explored.

If a shorter route to a neighbouring city is found, its distance is updated.

The process continues until the destination is reached or no more reachable cities remain.

Display the Result

The program displays:

Shortest route between the selected cities.

Total distance of the route in kilometres.

A message if the entered city is invalid or no route exists.

Algorithm

Read the Indian cities dataset.

Create an empty graph.

Add cities and road distances to the graph.

Take the starting city and destination city as input.

Initialize the source distance to zero.

Insert the source city into the priority queue.

Extract the city with the minimum distance.

Check all its neighbouring cities.

Update the distance if a shorter route is found.

Store the previous city to reconstruct the path.

Repeat until the destination is reached or the queue becomes empty.

Reconstruct and display the shortest path and total distance.

Expected Output

The user enters a starting city and a destination city.

The program displays the shortest route and its total distance.

Example output format:

Enter starting city: Hyderabad
Enter destination city: Pune

Shortest route: Hyderabad -> ... -> Pune
Total distance: ... km
-----------------------------------------------------------------
## 2. Uninformed Search Algorithms

Uninformed search algorithms explore the search space without using heuristic information.

Algorithms include:
- Breadth-First Search (BFS)
- Depth-First Search (DFS)
- Uniform Cost Search (UCS)
- Depth-Limited Search (DLS)
- Iterative Deepening Search (IDS)
- Bidirectional Search
----------------------------------------------------------------
## 3. Informed Search Algorithms

Informed search algorithms use heuristic information to guide the search toward the goal.

Algorithms include:
- Greedy Best-First Search
- A* Search
- Recursive Best-First Search (RBFS)
- Iterative Deepening A* (IDA*)
- Weighted A*

## ----------------------------------------------------------------
## 4. Static Obstacle Navigation

Finds a path from a starting position to a goal position in a grid containing fixed obstacles.

A* search is used to find a suitable path while avoiding blocked cells.
 f(n)-g(n)+h(n)
Grid Environment Creation

A two-dimensional grid is created to represent the environment. The starting position and goal position are defined.

Obstacle Generation :-

Obstacles are placed in selected grid cells. These obstacles remain fixed during navigation.

Heuristic Calculation :-

A heuristic function estimates the distance between the current position and the goal. This information helps guide the search toward the destination.

A Search Algorithm* :-

A* calculates the path using the evaluation function:
f(n)=g(n)+h(n)

The algorithm explores possible neighbouring cells and selects promising positions while avoiding obstacles.
## ---------------------------------------------------------
## 5. Dynamic Obstacle Navigation

Focuses on UGV (Unmanned Ground Vehicle) navigation in an environment where obstacles can move.

Features:
- Generates a grid environment.
- Creates random obstacles.
- Uses A* search for pathfinding.
- Senses nearby obstacles.
- Updates the known obstacle map.
- Replans the path when necessary.
- Measures steps travelled, replanning count, waiting steps, and execution time.
- Visualizes the UGV's movement using Matplotlib.
 working :-
Step 1: Grid Environment Generation

A 50 × 50 grid is created. The starting position, destination, and randomly generated obstacles are initialized.

Step 2: A Search Algorithm*

A* search is used to calculate a path from the UGV's current position to the goal.

The evaluation function is:
f(n)=g(n)+h(n)

A priority queue implemented using Python's heapq library selects the next promising position.

Step 3: Local Obstacle Sensing

The UGV cannot directly use complete information about all obstacles. Instead, it senses a limited area around its current position.

The sensing radius is 3 cells.

The information obtained is stored in a known-obstacle map, which is updated as the UGV moves.

Step 4: Path Planning

Using the currently known obstacles, the A* algorithm calculates a path toward the destination.

The UGV follows the calculated path by moving one cell at a time.

Step 5: Dynamic Obstacle Movement

Obstacles are allowed to change their positions during navigation.

Each obstacle has a 25% probability of attempting to move in a randomly selected direction during an update.

This creates a changing environment in which previously calculated paths may become blocked.

Step 6: Path Replanning

As the UGV moves, it senses the surrounding area and updates its known obstacle map.

A* search is executed again to calculate a new path based on the updated information.

If the next position is blocked by an actual obstacle, the UGV waits instead of moving into that cell.

This process continues until the goal is reached or the maximum number of iterations is completed.
