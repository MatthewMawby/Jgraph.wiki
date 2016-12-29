| Modifier and Type   | Method and Description |
|---------------------|------------------------|
|`boolean`            |**public boolean addNode(N name)**<br>Adds a node with the given name to the graph.|
|`boolean`            |**public boolean addEdge(N to, N from, E label)**<br>Adds an edge between the given nodes with the specified edge label.|
|`int`                |**public int size()**<br>Returns the number of nodes in the graph.|
|`int`                |**public int edgeCount()**<br>Returns the number of edges in the graph.|
|`boolean`            |**public boolean contains(N node_label)**<br>Returns true if the graph contains the specified node.|
|`HashSet<N>`         |**public HashSet<N> getNodes()**<br>Returns a HashSet containing all the nodes in the graph.|
|`HashMap<E,Integer>` |**public HashMap<E,Integer> getEdges()**<br>Returns a HashMap where the keys are all of the edges in the graph and the values are the number of times that edge occurs in the graph.|
|`HashSet<N>`         |**public HashSet<N> getNeighborsTo(N node_label)**<br>Returns a HashSet of all the nodes that can be reached from the given node.|
|`HashSet<N>`         |**public HashSet<N> getNeighborsFrom(N node_label)**<br>Returns a HashSet of all the nodes that you can reach the given node from.|
|`ArrayList<N>`       |**public ArrayList<N> shortestPath(N source, N destination)**<br>Returns an ArrayList of nodes representing the path from specified source node to the specified destination node. Non-Numeric edge labels are treated as having equal weight.|
|`HashMap<N,Double>`       |**public HashMap<N,Double> shortestPathTree(N source)**<br>Returns a HashMap where the keys are node labels and the values are the distances to that node from the source node.|