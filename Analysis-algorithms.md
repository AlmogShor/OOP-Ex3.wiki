
## 4. Analysis Algorithms

#### Building graphs
10 vertices with 68 edges - init and save in (compared to 32ms in our java project)  
100 vertices with 959 edges - init and save in (compared to 47ms  
1000 vertices with 9956 edges - init and save in (compared to 127ms  
10,000 vertices with 99,957 edges - init and save (compared to 590ms   
100,000 vertices with 999,954 edges - init and save in (compared to 3.5s  
1,000,000 vertices with 4,999,989 edges - init and save in (compared to 30s  

### Algorithms

#### isConnected
The isConnected algorithm running asymptote is O(V*(V+E)^2).  
When V stands for no. of nodes and E stands for no. of edges in the given graph.  

10 vertices with 68 edges: (compared to 16ms  
100 vertices with 959 edges: (compared to 64ms  
1000 vertices with 9956 edges: (compared to 1.785s  
10,000 vertices with 68 edges: (compared to 6min and 20s  
100,000 vertices with 68 edges: (compared to 14min and 9s  
1,000,000 vertices with 4,999,989 edges: (compared to 21min and 44s (returned false)  

#### Shortest path 1 to random i
The  O((V+E)^2) (dijakstra algorithm).  
When V stands for no. of nodes and E stands for no. of edges in the given graph.  
10 vertices with 68 edges:  (compared to 1ms  
100 vertices with 959 edges: (compared to 17ms    
1000 vertices with 9956 edges: (compared to 10ms  
10,000 vertices with 68 edges: (compared to 200ms   
100,000 vertices with 68 edges: (compared to4.2s  
10,000,000 vertices with 4,999,989 edges: (compared to 25s  

#### Center
The Center algorithm running asymptote is O(V*(V+E)^2).   
When V stands for no. of nodes and E stands for no. of edges in the given graph.  
10 vertices with 68 edges - (compared to 1ms  
100 vertices with 959 edges: (compared to 64ms  
1000 vertices with 9956 edges: (compared to 1.82s  
10,000 vertices with 68 edges: (compared to 6min and 35s  
100,000 vertices with 68 edges: (compared to 13min 20s  
10,000,000 vertices with 4,999,989 edges: (compared to 1s (not connected graph)  

#### TSP
The Traveling Salesman Problem running asymptote is O((given list.length)*(V+E)^2).    
When V stands for no. of nodes and E stands for no. of edges in the given graph.  

10 vertices with 68 edges - (compared to 1ms  
100 vertices with 959 edges: (compared to 1ms  
1000 vertices with 9956 edges: (compared to 110ms  
10,000 vertices with 99,957 edges: (compared to 2s and 200ms  
100,000 vertices with 999,954 edges: (compared to 1min and 4s  
10,000,000 vertices with 4,999,989 edges: (compared to 4s   

