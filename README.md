# Shortest Path Finder: Dijkstra's algorithm (JavaFX)

A desktop app that draws a random weighted graph and finds the shortest path between two nodes with Dijkstra's algorithm.

## Credit

**The original application was written by MonkeySR1 (February 2015)** and published as *JavaFX - Find Shortest Path Application*. This repository is a 2019 copy, repackaged as a NetBeans project. The algorithm, interface and original documentation are the original author's work.

## How to use it

1. Click **generate new graph** to draw a random graph.
2. Enter a start node and a destination node as capital letters.
3. Click **submit** to see the shortest path.

## How it works

| File | Role |
|---|---|
| `DijkstraApp.java` | Starts the JavaFX application |
| `GraphController.java` | Generates the graph (6 to 9 nodes) and handles input |
| `GraphCanvas.fxml` | Window layout |
| `Dijkstra.java` | Keeps a distance and a predecessor for each node, and repeatedly visits the closest unvisited one |
| `Node.java`, `Edge.java` | Graph data |

The closest node is found by scanning a list rather than using a priority queue. That is simple to follow and fast enough for graphs this small.

## Source code

The project is in `Shortest_Path_Finder.zip`. The original source under `src/graph` opens without a password; the repackaged NetBeans copy is password-protected.
