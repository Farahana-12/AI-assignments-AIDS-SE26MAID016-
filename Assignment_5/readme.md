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

# AI-Based Travel Planner

### Overview :

This develops an ontology-based prototype for an AI-assisted  travel planner. It represents travel-related knowledge as classes, properties, and individuals so that information about destinations, attractions, restaurants, food, transport, accommodation, tour plans, and costs can be connected.

### Tools and Technologies:

- Protégé: Ontology creation and editing.
- OWL/RDF: Knowledge representation formats.
- OntoGraf: Ontology/relationship visualization.
- RDFLib (Python): Loading and querying the exported RDF ontology.

### Sample Knowledge
The example ontology includes: - Hyderabad as a destination. - Charminar and Golconda Fort  a historical places associated with Hyderabad. - Paradise Restaurant as a restaurant. - Biryani as food served by Paradise Restaurant. - Charminar entry fee recorded as ₹25.

### How to Open
1. Open Protégé.
2. Choose File → Open.
3. Select the exported .rdf ontology file.
4. Explore the classes, object properties, data properties, and
   individuals.
5. Open OntoGraf to inspect the ontology visualization.

# 3 Knowledge Graph

This practical demonstrates how to create a small Knowledge Graph using Python and RDFLib, retrieve information using SPARQL, visualize the graph, and export it as an RDF file.

### Tools and Technologies

- Python: Programming language.
- RDFLib: Python library for creating and querying RDF graphs.
- SPARQL: Query language for RDF data.
- NetworkX: Graph construction and layout.
- Matplotlib: Graph visualization.
  
### How to Run in Google Colab
1. Install libraries
    !pip install rdflib networkx matplotlib

2. Create the graph
Run the RDFLib graph-creation code from the notebook. It defines a
namespace, adds RDF types, relationships, and literal properties.

3. Display triples
Iterate through the graph to print each subject, predicate, and object.

4. Query with SPARQL
Run the SPARQL query to retrieve places connected to Hyderabad through
hasPlace.


# 4. Bayesian Networks – Weather Prediction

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

