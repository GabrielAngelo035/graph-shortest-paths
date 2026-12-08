# Graph Algorithms: Shortest Paths and Traversal

Implementation and timing comparison of classic graph algorithms in C/C++:

- **Shortest paths:** Dijkstra, Bellman-Ford and Floyd-Warshall
- **Traversal:** Breadth-First Search (BFS) and Depth-First Search (DFS)

Graphs are stored as adjacency matrices and generated randomly from a chosen **edge density**, either directed or undirected.

## Menu

```
0 - Exit
1 - Set the density
2 - Create a directed graph
3 - Create an undirected graph
4 - Run the shortest-path timing test
5 - Run the traversal timing test
6 - Show the graph
7 - Export the graph to graph.dat
```

The number of vertices is set by the `SIZE` constant in `main.cpp`.

## Project structure

```
src/
├── main.cpp   # menu, graph generation, Dijkstra, Bellman-Ford, Floyd-Warshall
├── BFS.h      # breadth-first search
└── DFS.h      # depth-first search
```

## Running

The program uses `system("cls")` and `system("pause")`, so it is meant to run on **Windows**.

```bash
cd src
g++ main.cpp -o graphs.exe
graphs.exe
```

---
Graph Theory coursework, Computer Science (IFSULDEMINAS).
