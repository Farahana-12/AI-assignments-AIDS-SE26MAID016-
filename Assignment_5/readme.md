# 1.Adversial Search Algorithms

## Description

This project implements different game-search algorithms to find the best move in a Tic-Tac-Toe game.

The game uses a 3 × 3 board with two players:

- `X` – Maximizing player
- `O` – Minimizing player
- `-` – Empty position

The objective is to select the best possible move by evaluating the game board.

## Algorithms Implemented

### 1. Minimax Algorithm

Minimax explores possible game states and selects the best move by maximizing the score for player X and minimizing the score for player O.

### 2. Alpha-Beta Pruning

Alpha-Beta pruning improves Minimax by eliminating branches that cannot influence the final decision. This reduces unnecessary search.

### 3. Heuristic Alpha-Beta Search

This algorithm uses a heuristic evaluation function to estimate the strength of a board position when the search reaches the specified depth limit.

### 4. Monte Carlo Tree Search (MCTS)

MCTS uses simulations to evaluate possible moves. It consists of four main stages:

- Selection
- Expansion
- Simulation
- Backpropagation

The implementation uses the UCT formula to select promising nodes.

# 2. Bayesian Networks – Weather Prediction

## Description

This project implements a Bayesian Network to calculate the probability of rainfall based on the condition of the grass.

It uses a simple weather scenario involving three variables:

- **Rain:** Whether it is raining.
- **Sprinkler:** Whether the sprinkler is operating.
- **WetGrass:** Whether the grass is wet.

Both Rain and Sprinkler influence WetGrass.

## Network Structure

The Bayesian Network contains the following relationships:

Rain --------\
              \
               WetGrass
              /
Sprinkler ---/


## Technologies and Libraries

- Python
- pgmpy
- DiscreteBayesianNetwork
- TabularCPD
- VariableElimination

## Implementation

### 1. Creating the Bayesian Network

A network is created with three variables:

- Rain
- Sprinkler
- WetGrass

### 2. Defining Conditional Probability Distributions (CPDs)

Probability values are defined using `TabularCPD`.

The model contains:

- Prior probability of Rain.
- Prior probability of Sprinkler.
- Conditional probability of WetGrass given Rain and Sprinkler.

### 3. Model Validation

The `check_model()` function checks whether the Bayesian Network and its probability distributions are valid.

### 4. Probabilistic Inference

The Variable Elimination algorithm is used to calculate the probability of rain under different evidence conditions.

## Test Cases

The notebook performs three test cases:

**Test Case 1: Wet Grass = Yes**

Calculates the probability of rain when the grass is wet.

**Test Case 2: Wet Grass = No**

Calculates the probability of rain when the grass is not wet.

**Test Case 3: No Evidence**

Calculates the prior probability of rain without any observed evidence.

## Expected Output

The program displays:

- Network validation result.
- Probability of Rain (No).
- Probability of Rain (Yes).
- Results for all three test cases.

