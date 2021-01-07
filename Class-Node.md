**Class Node**
***

This class presents a node in a graph.
The Node contain:
>* key -> The id of the node
>* local -> The location of the Node on (x, y)  (two float numbers)
>* nw -> Node weight
>* info -> Node information
>* forw = ->  Dictionary of all the Node that this Node connected to.
>* back = ->  Dictionary of all the Node that this Node connect from.

Besides the geters and seter of key, local, nw and info that they regular,
Also exist:
* addTo create edge from this node to key with the weight w
* getForw that return a dictionary of all the nodes connected from node_id , each node is represented using a pair (key, weight)
* getBack that return a dictionary of all the nodes connected to (into) node_id, each node is represented using a pair (key, weight)
* removeForw that disconnect the edge between from this node to key if there is any
* removeBack disconnect the edge between from key to this node if there is any
* addFrom create edge from key to this node with the weight w
All this method running in O(1)





