---
title: "DFS-BFS"
subtitle: ""
status: seed                 # seed | growing | solid
builds-on: []
related: []
mathjax: false               # true if the note has math
mermaid: true                # true if the note has Mermaid diagrams
updated: 2026-12-06

---

Breadth-First Search (BFS) and Depth-First Search (DFS) are graph traversal algorithms. BFS uses a queue to explore nodes level by level, and DFS uses a stack or recursion to follow one branch as deep as possible before backtracking.

**Why it matters:**
- **They're the foundation of AI search:** puzzles, route planning, games and planning can all be framed as finding a path through a state space, and BFS and DFS are the two most basic ways to explore it.
- **They power smart searches:** uniform cost search, A*,  iterative deepening and minimax (used by chess engines) are all variations of BFS or DFS.
- **Understanding classic search trade-off:** the order of exploration alone decides whether a solution is guaranteed, whether it's the shortest, and how much memory is needed.
- **They're used far outside AI:** used broadly as on navigation, web crawlers, social networks, garbage collectors, build tools, flood fill and maze solving.
- **They're the entry point to graph algorithms:** once traversal is solid, problems like islands, cycles and scheduling become variations of the same idea.

---
# Understanding a graph

Before i dive deep into the specifics of DFS and BFS, it's very important we understand first some fundamentals about graphs, trees, queues and stacks.

## What is a graph?

Based on Princeton university definition \[1]:

> The basic objects in graph theory are **graphs**. A graph is a slightly abstract representation of some entities that are related to each other in some way, and of these relationships.

Here i am going to represent objects as circles (**nodes**), and relationships as lines (**edges**). The graph below as two entities and the edge shows that they are related:

```mermaid
graph LR
  n1((node A)) ----- n2((node B))
```

But, not all entities need to be related. A can be related to B, but maybe only B is related to C:

```mermaid
graph LR
  n1((node A)) ----- n2((node B))
  n2 ----- n3((node C))
```

Let me introduce you a more complex graph with multiple entities and edges:
```mermaid
graph TD
  n1((Node A))
  n1 --- n2((Node B))
  n1 --- n3((Node C))
  n2 --- n4((Node D))
  n2 --- n5((Node E))
  n3 --- n6((Node F))
  n3 --- n7((Node G))
```

A **neighbour** of a node are the nodes directly connected to it.

- B and C are neighbors of A

```mermaid
graph TD
  n1((Node A))
  n1 --- n2((Node B))
  n1 --- n3((Node C))
  n2 --- n4((Node D))
  n2 --- n5((Node E))
  n3 --- n6((Node F))
  n3 --- n7((Node G))
  classDef red fill:#e63946,stroke:#333,stroke-width:2px,color:#fff
  class n2,n3 red
```


- D and E are neighbors of B

```mermaid
graph TD
  n1((Node A))
  n1 --- n2((Node B))
  n1 --- n3((Node C))
  n2 --- n4((Node D))
  n2 --- n5((Node E))
  n3 --- n6((Node F))
  n3 --- n7((Node G))
  classDef red fill:#e63946,stroke:#333,stroke-width:2px,color:#fff
  class n4,n5 red
```

- F and G are neighbors of C

```mermaid
graph TD
  n1((Node A))
  n1 --- n2((Node B))
  n1 --- n3((Node C))
  n2 --- n4((Node D))
  n2 --- n5((Node E))
  n3 --- n6((Node F))
  n3 --- n7((Node G))
  classDef red fill:#e63946,stroke:#333,stroke-width:2px,color:#fff
  class n6,n7 red
```



A **path** is the sequence of edges that leads from one node to another. We usually write it as the nodes it passes through:

- To get from A to D, the path is A -> B -> D

```mermaid
graph TD
  n1((Node A))
  n1 --- n2((Node B))
  n1 --- n3((Node C))
  n2 --- n4((Node D))
  n2 --- n5((Node E))
  n3 --- n6((Node F))
  n3 --- n7((Node G))
  linkStyle 0,2 stroke:#e63946,stroke-width:3px
```


- To get from F to E, the path is F -> C -> A -> B -> E
```mermaid
graph TD
  n1((Node A))
  n1 --- n2((Node B))
  n1 --- n3((Node C))
  n2 --- n4((Node D))
  n2 --- n5((Node E))
  n3 --- n6((Node F))
  n3 --- n7((Node G))
  linkStyle 0,1,3,4 stroke:#e63946,stroke-width:3px
```



---

## Open questions

- What is a direct vs undirect edge
- What is a cycle?
- Trees vs graphs
- How does a computer store a graph
- Queue vs stack
- What is DFS and BFS after understanding the basic concepts of a graph

## References

\[1]:  [https://web.math.princeton.edu/math_alive/5/Lab1/Defs.html](https://web.math.princeton.edu/math_alive/5/Lab1/Defs.html)

\[2]: 