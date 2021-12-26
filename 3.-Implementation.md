## 3. Implementation
In the project we Implement few arguments:

### GeoLocation
Basic GeoLocation implementation for 3 dimension objects in space

### NodeData
Implements node data, that has the following attribute:
* key - an unique ID for each node
* point - 3D GeoLocation (like the object above)
* weight - a weight for indicate the value of this node in the graph
* info - a string that shows all the node information
* tag - a tag for marking the node

Can run the following functions:
* getters and setters as known
* equals - equal to another object

### EdgeData
Implements node data, that has the following attribute:

* src - source of the edge
* dest - destination of the edge
* weight - a weight for indicate the value of this edge
* tag - a tag for marking the edge
* info - a string that shows all the edge information

Can run the following functions:

* getters and setters as known

### DWG - Directed Weighted Graph
Implements Directed Weighted Graph, that has the following attribute:
* nodes - HashMap that holds every node by its key as identifier
* Edges - HashMap on HashMap that holds every Edge by its source and destination nodes
* toMe - HashMap that holds every node and its nodes that have edges towards current node
* MC - Mode Counter that follows if the graph has been changed

Can run the following function:

* nodeSize - return how many nodes the graph has
* edgeSize - return how many edges the graph has
* getMC - return the mode counter of the DWG
* add node - adding a new node to the graph
* connect - adding a new edge to the graph
* remove node - removing existing node from the graph
* remove edge - removing existing edge from the graph
* nodeIter - return an iterator for the nodes
* edgeIter - return an iterator for the edges
* getNode -return a node by its given key
* getEdge - return an edge by its given source node and destination node

### DWGA - Directed Weighted Graph Algorithm
Implements Directed Weighted Graph, that has the following attribute:
* graph - DWG that indicates to our graph that rub the algorithm on it

Can execute the following algorithms:

* init - initialize the DWG
* copy - copy the current DWGA to another DWGA
* isConnected - checking if the graph is composed of one component
* shortestPathDist - checking what is the weight of the shortest path from a given  source node to a given destination node
* shortestPath - checking what is the route of the shortest path from a given  source node to a given destination node
* center - return the node that is the center of the graph<sup id="a1">[1](#f1)</sup>
* TSP - Computes a list of consecutive nodes which go over all the nodes in a given list(Travelling Salesman Problem)
* save - save this weighted (directed) graph to a given file, in JSON format
* load - loads a graph to this graph algorithm

<b id="f1">1</b> Center node is the node which the max shortest path to all the other nodes is minimized. [↩](#a1)
