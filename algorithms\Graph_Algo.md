_This class implements the interface graph_algorithms, and represents the set of graph-theory algorithms_

_### Let's go over the methods..._
### Constructors:

1. public Graph_Algo()

2. public Graph_Algo(graph g)

### Save and Load a graph from filename

1. public void init(String file_name)
   - enable to load a saved graph from file.

2. public void save(String file_name)
   - enable to save the graph as a file, (using serialized).

### algorithms on the graph 

1. public boolean isConnected()
   - A boolean method that checks if the graph is strongly connected other node.
   - [if there is a valid path from EVREY node to each].

2. public double shortestPathDist(int src, int dest)
   - Method that returns the length of the shortest path between src to dest.

3. public List<node_data> shortestPath(int src, int dest)
   - Method that returns the shortest path between src to dest - as an ordered List of nodes:
   - src --> n1 --> n2 --> ... --> dest

4. public List<node_data> TSP(List<Integer> targets)
   - Method that computes a relatively short path which visit each node in the targets List.
   - (this is NOT the classical traveling salesman problem).
   - targets = a list of all the node's keys that we need to travel.

5. public graph copy()
   - Compute a deep copy of this graph.