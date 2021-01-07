**Class DiGraph**
***

the class DiGraph presents the information of a directed_weighted_graph type. also has the option to ask if two nodes are connected and get the wieght of the edge between them. connecet between two nodes with direction or disconnect, get all the information about node in the graph ,to add and delete nodes ,and has the information about the edge ,nodes sizes, and how much changes was made in the graph. use in dictionary method -

* nodes - dict() - save all the node inside the graph - can get as a collection by use the function getV().

the DiGraph has:
* v_size -> int - Can get the number of node in the graph
* e_size -> int - Can get the number of ribs in the graph
* get_all_v -> Return a dictionary of all the nodes in the Graph, each node is represented using a pair  (key, node_data)
* all_in_edges_of_node -> Return a dictionary of all the nodes connected to (into) node_id, each node is represented using a pair (key, weight)
* all_out_edges_of_node -> Return a dictionary of all the nodes connected from node_id, each node is represented using a pair (key, weight)
* get_mc -> Returns the current version of this graph, on every change in the graph state - the MC should be increased
* add_edge -> Adds an edge to the graph.
* add_node -> Adds a node to the graph.
* remove_node -> Removes a node from the graph and all is edges.
* remove_edge -> Removes a edge from the graph
* getNode -> Return a Node by the node key.
* getAllLocation -> Returns a list of all locations of each Node 