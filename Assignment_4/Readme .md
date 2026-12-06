
## AC-3 Algorithm – Telangana District Graph Coloring

# Project Overview

This project implements the **Arc Consistency Algorithm (AC-3)** to solve the Telangana District Graph Coloring problem using Artificial Intelligence concepts.

The Telangana districts are represented as variables in a Constraint Satisfaction Problem (CSP). Each district is assigned a colour while ensuring that neighbouring districts do not have the same colour.

# Problem Domain

The objective is to colour all 33 districts of Telangana using three available colours:

- Red
- Green
- Blue

Constraint: No two neighbouring districts should have the same colour.

# Algorithm Used

# 1. AC-3 (Arc Consistency Algorithm)

AC-3 is used to reduce the possible colour domains of districts by checking constraints between neighbouring districts.

Steps:
1. Initialize each district with all available colours.
2. Create a queue containing neighbouring district pairs.
3. Check whether each pair satisfies the colouring constraint.
4. Remove colours that violate the constraint.
5. Add affected neighbouring pairs back to the queue.
6. Continue until the queue becomes empty or a domain becomes empty.

# 2. Backtracking Search

After applying AC-3, backtracking is used to find a complete valid colour assignment if one exists.

Technologies Used

- Python
- Pandas
- Collections (Deque)
- visual studio code 

# Input Dataset

The input CSV file contains:

- `District` – Names of Telangana districts.
- `Assigned_Color` – Existing colour assignments, if provided.

The district adjacency relationships are defined separately in the Python code.

# Expected Output

The program displays the assigned colour for each district.
The final colour assignments are saved in:

`telangana_coloring_result.csv`

