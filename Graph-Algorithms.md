# Undirected Graphs

## Vocabulary
A few definitions first, to make sense of things.

**Definition.** A "*graph*" consists of a set of "*vertices*" (or *nodes*)
  equipped with a set of "*edges*". We write *G* = (*V*, *E*) for a
  graph *G* which consists of a set of vertices *V* and edges *E*.
  An edge connects precisely two vertices. 
  
  If two vertices are connected by an edge, they are "*adjacent*" to
  each other.
  
  The "*degree*" of a vertex is the number of edges connected to it.
  
  A "*subgraph*" consists of a subset of a graph's edges (and associated
  vertices) which constitutes a graph. (End of definitions.)
  
**Definition.** Let *G* = (*V*, *E*) be a graph. A "*path*" is a
  sequence of vertices cnnected by edges. A "*simple path*" is one with
  no repeated vertices.
  
  The "*length*" of a path is its number of edges.
  
  A "*cycle*" is a path that starts and ends at the same node.
  
  We say a graph is "*connected*" if there is a path from every vertex
  to every other vertex. A graph that is not connected consists of a set
  of "*connected components*" which are its maximal connected
  subgraphs. (End of definitions)

We can ask some interesting questions already, e.g., are two given
vertices connected by a path? If so, what's the shortest path connecting
them?

**Hamilton problem:** Can we construct a cycle which uses every vertex exactly once?

**Euler problem:** Can we construct a cycle which uses every edge exactly once?

## API
Lets consider the following API for undirected graphs.

```java
public class Graph {
    /* create a V-vertex graph with no edges */
    Graph(int V) 
    { ... }
    /* read a graph from input stream in */
    Graph(In in)
    { ... }
    /* number of vertices */
    int V()
    { ... }
    /* number of edges */
    int E()
    { ... }
    /* add edge v-w to this graph */
    void addEdge(int v, int w)
    { ... }
    /* vertices adjacent to v */
    Iterable<Integer> adj(int v)
    { ... }
    /* string representation */
    String to String()
    { ... }
}
```

We'll use it throughout this page.

# Depth-first Search

Think of a maze. We can model it with a graph, where each intersection
is represented by a vertex, and edges represent passages.

The goal: explore every intersection in the maze.

**Trémaux Maze Exploration Algorithm**

1. Unroll a bag of string behind you.
2. Mark each visited intersection and each visited passage.
3. Retrace steps when no unvisited options.

Some argue this algorithm was first used when Theseus entered the
Labyrinth to kill the Minotaur. Ariadne contrived the algorithm, to make
sure Theseus wouldn't get lost.

You can see it in action at [YouTube!](http://www.youtube.com/watch?v=6OzpKm4te-E)

**Goal.** Systematically search through a graph.

**Idea.** Mimic maze exploration

`DepthFirstSearch` (to visit a vertex `v`)

1. Mark `v` as visited
2. Recursively visit all unmarked vertices `w` adjacent to `v`

**Typical applications.** Find all vertices connected to a given source vertex. Or more generally, find a path between two vertices.
 
**Challenge:** How do we implement this?
 
**Design Pattern.** Decouple graph data type from the graph processing.

1. Create a `Graph` object
2. Pass the `Graph` object to a graph-processing routine.
3. Query the graph-processing routine for information.
 
```java
public class Paths {
    // find paths in G from source s
    Paths(Graph G, int s) 
    { /* ... */ }
    // is there a path from s to v?
    boolean hasPathTo(int v) 
    { /* ... */ }
    // path from s to v, null if no such path
    Iterable<Integer> pathTo(int v) 
    { /* ... */ }
    /* ... */
}
```
So an example usage:
```java
Paths paths = new Paths(G, s);
for (int v = 0; v < G.V(); v++)
    if (paths.hasPathTo(v))
        StdOut.println(v); // print all vertices connected to s
```

We'll use two data structures:

1. `boolean[] marked` to mark visited vertices
2. `int[] edgeTo` keeps tree of paths, so `(edgeTo[w] == v)` means edge
   `v-w` taken to visit `w` for first time.

## Implementation

Lets examine the implementation!

```java

public class DepthFirstPaths
{
    // marked [v] = true if v connected to s
    private boolean[] marked;
    // edgeTo[v] = previous vertex on path from s to v
    private int[] edgeTo;
    private int s;
    
    public DepthFirstSearch(Graph G, int s)
    {
        ...        // initialize data structures
        dfs(G, s); // find vertices connected to s
    }
    
    // recursive DFS does the work
    private void dfs(Graph G, int v)
    {
        marked[v] = true;
        for (int w : G.adj(v))
            if (!marked[w])
            {
                dfs(G, w);
                edgeTo[w] = v;
            }
    }
}
```

## Depth-First Search Algorithm Properties

**Proposition.** Depth First Search marks all vertices connected to `s` in time proportional to the sum of their degrees. (End of proposition)
  
*Sketch of Proof for Correctness.* Well, if `w` is marked, then `w` is
connected to `s`. 

If `w` is connected to `s`, then `w` is marked (if `w` is unmarked, then
consider the last edge on a path from `s` to `w` that goes from a marked
vertex to an unmarked one). (End of proof)

*Sketch of Proof for Running time.*
Each vertex connected to `s` is visited once. So for each one of them,
it goes through each of their adjacent vertices. (End of proof)

**Proposition.** After DFS, can find vertices connected to `s` in
constant time and can find a path to `s` (if one exists) in time
proportional to its length. (End of proposition)
  
*Proof.* Well, `edgeTo[]` is parent-link representation of a tree rooted
 at `s`. We see the code implementation
 ```java
 public boolean hasPathTo(int v)
 { return marked[v]; }
 ```
 which is precisely a constant time algorithm. Then finding the path to
 `s` is implemented as
 ```java
 public Iterable<Integer> pathTo(int v)
 {
     if (!hasPathTo(v)) return null;
     Stack<Integer> path = new Stack<Integer>();
     for (int x = v; x != s; x = edgeTo[x])
         path.push(x);
     path.push(s);
     return path;
}
```
where we see the `for()`-loop iterates once for each edge in the path,
which gives us the second property. (End of proof)

## Applications

**Example 1: Dating.** 

![A breadth-first search makes a lot of sense for dating in general, actually; it suggests dating a bunch of people casually before getting serious, rather than having a series of five-year relationships one after the other.](http://imgs.xkcd.com/comics/dfs.png)

**Example 2.** Flood fill (Photoshop's "magic wand").

*Assumptions.* Picture has billions of pixels.

*Solutions.* Build a grid graph, where vertex is a pixel, an edge
connected two adjacent pixels of approximately the same color, and a
blob are all pixels connected to a given pixel (i.e., a connected
component). 
