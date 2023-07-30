- No hierarchy unlike trees
- contains loops
- directed or undirected
- weighted and unweighted graph
- connected and dis-connected

Componenets:
- node : vertices
- edge : finite set of ordered pairs-> (v,u)

Applications
- to represent networks (routing)
- GPS (maps)
- social media
- Neo4j

Representation
- G= (V,E)
- V= {v1,v2,v3,v4,v5}
- E= {(v1,v2), (v1,v4),(v3,v5)}

- using adjanency matrix (V x V)
- using adjacency list  {{1,2},{2},{1,3},{1}}
- using hashMap

Terminologies
- degree (sum of degree= 2*total_edges) (in-degree, out-degree) (sum of in-degree= total edges, sum of out-degree= total edges)
- path (sequence of vertices by following edges)
- walk (special walk with no repetation of vertives)
- cyclic (walk that begins and ends at the same graph)
- acyclic 

Traversals
- DFS
- BFS (connected, dis-connected)

Spanning tree: sub-graph of connected, undirected graph that includes all the vertices. it's acyclic
MST (minimum spanning tree): spanning tree with minimum weight
