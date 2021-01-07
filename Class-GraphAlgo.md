**Class GraphAlgo**
***

the class GraphAlgo has object type directed_weighted_graph and can return the question what the weight between two nodes if there is
any, what the path between them and finds the Strongly Connected Component(SCC) of a single node id1 is a part of and also all the Strongly Connected Component(SCC) in the graph.
can save the information about the current DiGraph to file and get infomation about DiGraph from file and build new one.
and also draw the DiGraph on a frame.

the GraphAlgo has:


* get_graph -> return the graph this class is work on (DiGraph). 
* load_from_json -> if successfully create new DiGraph from the data in file.
* save_to_json -> if successfully save the data of a graph this class is work on to file.
* shortest_path -> finds the shortest path between two Nodes.
* connected_component -> finds the Strongly Connected Component(SCC) of that node.
* connected_components -> finds all the Strongly Connected Component(SCC) in the graph.
* plot_graph -> draw the graph on Plot so the edge in the high NodeKey to the low is red else the edge is green.

  **(Sample image)**

![](https://github.com/LIADN7/Directed-and-weighted-graph-on-Py/blob/master/imgs/check1-picture2.png)
