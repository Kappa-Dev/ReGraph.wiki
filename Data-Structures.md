ReGraph library provides various data structures representing typed graphs and homomorphisms on them.

* [Typed(Di)Graph](#typed-di-graph)
* [(Typed)Homomorphism](#homomorphism)
* [Transformer](#transformer)

## <a name="typed-di-graph"></a>Typed(Di)Graph

Implements data structure representing typed directed graph (based on directed graphs [`DiGraph`](https://networkx.github.io/documentation/development/reference/classes.digraph.html) of [NetworkX](https://networkx.github.io/) library). 

`TypedDiGraph` inherits from `DiGraph` class and ```TypedGraph``` inherits from ```TypedDiGraph```. The ```__init__``` function takes an optional argument which is the typing graph that you want to use for you Typed(Di)Graph. All the methods have the same behaviour as in `DiGraph`, except of the following methods, which restrict the nodes of our graph to be typed:

* ```add_node(self, node_id, type, attrs={})```
* ```add_nodes_from(self, node_list)```
* ```add_edge(self, s, t, attrs)```
* ```add_edges_from(self, edge_list)```
* ```get_edge(self, source, target)```
* ```set_edge(self, source, target, attrs)```

It has additional methods :

* ```load(self, filename)``` : creates graph from JSON file
* ```export(self, filename)``` : exports graph to JSON file

## <a name="homomorphism"></a>(Typed)Homomorphism

Implements a homomorphism structure with source, target and dictionnary attributes.

Usage : ```(Typed)Homomorphism(Source, Target, Mapping)``` where Source and Target are Typed(Di)Graph and Mapping is a dictionnary. If Mapping does not define a valid homomorphism between source and target, it will fail at the creation of the instance. In addition, if TypedHomomorphism is used, it will verify that typing is respected between source and target (if we have n_s : n_t in our mapping, node[n_s].type = n_t and that attributes of n_s is a subdict of attributes of n_t)

Useful methods :

* ```Homomorphism.identity(A, B)``` : Tries to create the identity homomorphism of A from A to B, fails if some nodes of A aren't found in B
* ```Homomorphism.compose(h1, h2)``` : Returns n->h1(h2(n))
* ```TypedHomomorphism.from_untyped(hom)``` : Checks that hom respects typing between its source and its target
* ```TypedHomomorphism.canonic(G, T)``` : Tries to create the canonic homomorphism (n -> n.type) and returns it

## <a name="transformer"></a>Transformer

Implements a representation of the preserved part, the left-hand side, the right-hand side and the two homomorphisms that we will use in our graph rewriting functions.

Usage : ```Transformer(graph)``` where graph is the graph we want to modify. Then the class implements all basic graph rewriting operations. To apply the changes you'll need the Rewriter class.