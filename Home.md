Welcome to the Ex2-OOP wiki!

graph_algorithms:
public void init(graph g) - Init this set of algorithms on the parameter - graph.
public graph copy() - Compute a deep copy of this graph.
public void init(String file_name) - Init a graph from file	
public void save(String file_name) - Saves the graph to a file.	
public boolean isConnected() - Returns true if and only if (iff) there is a valid path from EVREY node to each other node. NOTE: assume directional graph - a valid path (a-->b) does NOT imply a valid path (b-->a).	
public double shortestPathDist(int src, int dest) - returns the length of the shortest path between src to dest.	
public List<node_data> shortestPath(int src, int dest) -returns the the shortest path between src to dest - as an ordered List of nodes.	
public List<node_data> TSP(List<Integer> targets) - computes a relatively short path which visit each node in the targets List.

edge_data:
public int getSrc() - The id of the source node of this edge.
public int getDest() - The id of the destination node of this edge.	
public double getWeight() - return the weight of this edge (positive value).	
public String getInfo() - return the remark (meta data) associated with this edge.	
public void setInfo(String s) - Allows changing the remark (meta data) associated with this edge.	
public int getTag() - Temporal data (aka color: e,g, white, gray, black) .	
public void setTag(int t) - Allow setting the "tag" value for temporal marking an edge - common.
	
graph:
public node_data getNode(int key) - return the node_data by the node_id.
public edge_data getEdge(int src, int dest) - return the data of the edge (src,dest), null if none.	
public void addNode(node_data n) - add a new node to the graph with the given node_data.	
public void connect(int src, int dest, double w) - Connect an edge with weight w between node src to node dest.
public Collection<node_data> getV() - This method return a pointer (shallow copy) for the.
public Collection<edge_data> getE(int node_id) - This method return a pointer (shallow copy) for the collection representing all the edges getting out of the given node (all the edges starting (source) at the given node).	 
public node_data removeNode(int key) - Delete the node (with the given ID) from the graph - and removes all edges which starts or ends at this node.	
public edge_data removeEdge(int src, int dest) - Delete the edge from the graph.	
public int nodeSize() - return the number of vertices (nodes) in the graph.	
public int edgeSize() - return the number of edges (assume directional graph).	
public int getMC() - return the Mode Count - for testing changes in the graph.	
	
node_data:
public int getKey() -  Return the key (id) associated with this node.
public Point3D getLocation() - Return the location (of applicable) of this node, if none return null.
public void setLocation(Point3D p) - Allows changing this node's location.	
public double getWeight() - Return the weight associated with this node.
public void setWeight(double w) - Allows changing this node's weight.
public String getInfo() - return the remark (meta data) associated with this node.	
public void setInfo(String s) - Allows changing the remark (meta data) associated with this node.	 
public int getTag() - Temporal data (aka color: e,g, white, gray, black).	
public void setTag(int t) - Allow setting the "tag" value for temporal marking an node - common practice for marking by algorithms.	
	
	
