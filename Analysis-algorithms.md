
## 4. Analysis Algorithms

#### Building graphs
10 vertices with 68 edges - init and save in 32ms
100 vertices with 959 edges - init and save in 47ms
1000 vertices with 9956 edges - init and save in 127ms
10,000 vertices with 99,957 edges - init and save 590ms 
100,000 vertices with 999,954 edges - init and save in 3.5s
1,000,000 vertices with 4,999,989 edges - init and save in  30s

### Algorithms

#### isConnected
The isConnected algorithm running asymptote is O(V*(V+E)^2).  
When V stands for no. of nodes and E stands for no. of edges in the given graph.

10 vertices with 68 edges: 16ms
100 vertices with 959 edges: 64ms
1000 vertices with 9956 edges: 1.785s
10,000 vertices with 68 edges: 6mts and 20s
100,000 vertices with 68 edges: 14mts and 9s
1,000,000 vertices with 4,999,989 edges: 21mts and 44s (returned false)

#### Shortest path 1 to random i
The  O((V+E)^2) (dijakstra algorithm).  
When V stands for no. of nodes and E stands for no. of edges in the given graph.
When V stands for no. of nodes and E stands for no. of edges in the given graph.
10 vertices with 68 edges - init in 1ms
100 vertices with 959 edges: 17ms
1000 vertices with 9956 edges: 10ms
10,000 vertices with 68 edges: 200ms
100,000 vertices with 68 edges: 4.2s
10,000,000 vertices with 4,999,989 edges: 25s

#### Center
The Center algorithm running asymptote is O(V*(V+E)^2). 
When V stands for no. of nodes and E stands for no. of edges in the given graph.
10 vertices with 68 edges - init in 1ms
100 vertices with 959 edges: 64ms
1000 vertices with 9956 edges: 1.82s
10,000 vertices with 68 edges: 6mts and 35s
100,000 vertices with 68 edges: 13mts 20s
10,000,000 vertices with 4,999,989 edges: 1s (not connected graph)

#### TSP
The Traveling Salesman Problem running asymptote is O((given list.length)*(V+E)^2).  
When V stands for no. of nodes and E stands for no. of edges in the given graph.

10 vertices with 68 edges - init in 1ms
100 vertices with 959 edges: 1ms
1000 vertices with 9956 edges: 110ms
10,000 vertices with 99,957 edges:2s and 200ms
100,000 vertices with 999,954 edges: 1mts and 4s
10,000,000 vertices with 4,999,989 edges: 4s on simple route.

