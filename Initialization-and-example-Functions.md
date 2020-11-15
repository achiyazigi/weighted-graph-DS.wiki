## a simple graph initialization:
> `weighted_graph_DS g = new WGraph_DS();`
### adding a node to the graph:
> `g.addNode(0);`
>> if the key is already exists no action will be executed.
### connecting two nodes in the graph:
> `g.connect(0, 1, 2.4);`

> > in case of not existed keys in the graph (1 or 2) no error will be prompted.

> > in case of same edge value no action will be executed.

> > in case of new edge value, an update will be performed.
### getting edge value:
> `Double val = g.getEdge(0, 1);`
> > in case of not existed keys in the graph (1 or 2), no error will be prompted.

> > in case of not existed edge, no error will be prompted.
### has edge:
> `boolean b = g.hasEdge(1,0);`
### to retrieve number of edges:
> `int e = g.edgeSize();`
### get node by key:
> `node_info n = g.getNode(0);`
> > in case of not existed key in the graph, n <-null.
### get a collection of all the nodes included in g:
> `Collection<node_info> col = g.getV();`
> > in case of empty graph, col will be empty (not null!!).
### get a collection of all the neighbors of <some_key>:
> `Collection<node_info> col = g.getV(<some_key>);`
> > in case of not existed key in the graph, col will be null.

> > in case of not existed neighbors, col will be empty.

### the modifications on the graph is also stored and can be accessed by:
> `int mods = g.getMC();`