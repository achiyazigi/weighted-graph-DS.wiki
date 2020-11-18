### First let's create weighted_graph_algorithms Object:
> `weighted_graph_algorithms ga = new WGraph_Algo();`
### To perform an algorithm on weighted_graph g0, use init():
> `ga.init(g0);`
## Algorithms
### Deep copy g0 to g1:
> `weighted_graph g1 = ga.copy()`
### Check connectivity of g0:
> `boolean con = ga.isConnected();`
### Check shortest path distance between <src> and <dest>:
> `double dis = ga.shortestPathDist(<src>, <dest>);`
>> If there is no such path, return -1.
### Get a list of nodes in the shortest path between <src> and <dest>:
> `List<node_info> = ga.shortestPath(<src>, <dest>);`
>> If there is no path, return null.
### Save g0 as an output stream:
> `ga.save(<file_name>);`
### Load a file to be initialized in ga:
> `ga.load(<file_name>);`
>> This will override the graph initialized in ga before the load function executed.