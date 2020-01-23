_This class implements graph interface and represents a directional weighted graph._

### Methods... 
### Constructors: 

1. public DGraph() - Default

2. public DGraph(String g)
   - g is a String in Json form, that represents the graph (we get it from the server).

### Functions: 

1. public node_data getNode(int key) 
   - returns the node_data by the node_id (it's key). 
   - null if no such node exists.

2. public edge_data getEdge(int src, int dest)
   - returns the data of the edge (src,dest), null if none.

3. public void addNode(node_data n)
   - adds a new node to the graph with the given node_data.

4. public void connect(int src, int dest, double w) 
   - Connect an edge with weight w between node src to node dest.

5. public Collection<node_data> getV()
   - This method return a pointer (shallow copy) for the collection representing all the nodes in the graph.

6. public Collection<edge_data> getE(int node_id)
   - This method returns a pointer (shallow copy) for the collection representing all the edges getting out of the given node, i.e. all the edges starting (source) at the given node - it's neighbors.

7. public node_data removeNode(int key)
   - Delete the node (with the given ID) from the graph, and removes all edges which starts or ends at this node.

8. public edge_data removeEdge(int src, int dest)
   - Delete the edge from the graph.

9. public int nodeSize()
   - Method that returns the number of vertices (nodes) in the graph.

10. public int edgeSize()
    - Returns the number of edges (directional graph).

11. public int getMC()
    - Return the Mode Count - for testing changes in the graph.