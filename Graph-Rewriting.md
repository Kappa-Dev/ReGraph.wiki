This page gives an example of Graph Rewriting using only category operations.

* [Single-graph rewriting](#simple)
* [Rewriting with propagation](#propagate)

# <a  name="simple"></a>Single-graph rewriting

The given algorithm computes this diagram given P, L, R, G, P->L, P->R and P->G.
![Rewriting diagram](https://github.com/ismailbennani/ReGraph/raw/master/imgs/Rewriting.jpg)

## Initialize your graph

First we need to create our graph using the Typed(Di)Graph class, let's take this graph down below as example.

```
from regraph.library.data_structures import TypedDiGraph

graph_ = TypedDiGraph()
graph_.add_node('1', 'agent',
                {'name': 'EGFR', 'state': 'p'})
graph_.add_node('2', 'action', attrs={'name': 'BND'})
graph_.add_node('3', 'agent',
                {'name': 'Grb2', 'aa': 'S', 'loc': 90})
graph_.add_node('4', 'region', attrs={'name': 'SH2'})
graph_.add_node('5', 'agent', attrs={'name': 'EGFR'})
graph_.add_node('6', 'action', attrs={'name': 'BND'})
graph_.add_node('7', 'agent', attrs={'name': 'Grb2'})
graph_.add_node('8', 'agent', attrs={'name': 'WAF1'})
graph_.add_node('9', 'action', {'name': 'BND'})
graph_.add_node('10', 'agent', {'name': 'G1-S/CDK', 'state': 'p'})
graph_.add_node('11', 'agent')
graph_.add_node('12', 'agent')
graph_.add_node('13', 'agent')

# you can add some attributes to the edges now or later

edges = [
            ('1', '2', {'s': 'p'}),
            ('4', '2'),
            ('4', '3'),
            ('5', '6'),
            ('7', '6'),
            ('8', '9'),
            ('10', '9'),
            ('11', '12'),
            ('12', '11'),
            ('12', '13'),
            ('13', '12'),
            ('11', '13'),
            ('13', '11'),
            ('5', '2')
]

graph_.add_edges_from(edges)

graph_.set_edge('4', '2', {'s': 'u'})
graph_.set_edge('5', '6', {'s': 'p'})
graph_.set_edge('7', '6', {'s': 'u'})
graph_.set_edge('5', '2', {'s': 'u'})
```

## Transform it !

To do so, we will initialize a Transformer instance, then we can start to do the modifications we want on that class. When we are done we need to use a method from Rewriter to make those changes effective.

* ```Transformer.__init__(self, graph)``` where ```graph``` is the graph we want to work on

Example:

```
from regraph.library.rewriters import Transformer
from regraph.library.rewriters import Rewriter

trans = Transformer(graph_)

trans.add_node(15, 'action', {'name' : 'BND'})
trans.remove_node(2)
trans.clone_node(4, 16)
trans.merge_nodes(11, 12)

instance = Homomorphism.identity(trans.L, trans.G)

Rewriter.rewrite(instance, trans)
```

The instance argument of the ```Rewriter.rewrite(instance, trans(, get_details))``` method is an homomorphism between the left-hand side of our transformation (```trans.L```) and the graph we want to transform. This homomorphism will be used to create the pullback complement of the instance of rewriting we have and it is always a matching.
We can use the ```Homomorphism.identity``` function in this case (and everytime we use ```Transformer```) because we use the same unique ids of nodes in ```trans.L``` and our graph.
The ```Rewriter.rewrite``` method returns Gprime if ```get_details``` is ```False``` (by default) or a couple of homomorphisms ```G_minus->Gprime, Gminus->G``` otherwise.

# <a  name="propagate"></a>Rewriting with propagation

While rewriting, we may want to use meta-models for our data, so we can ensure that what we are building and the transformation we are making respect some kind of typing. The whole purpose of the mathematical background we are working in is to give the opportunity to do graph rewriting and propagation of our rewriting while preserving the typing.

The ```GraphModeler``` class implements a representation of a chain of graphs where each link is typed by its predecessor. We can then do simple rewriting at any level and propagate that rewriting up. We create the following diagram (well, we create the black part for sure, and the red part if you want and if we can).

![Propagation diagram](https://github.com/ismailbennani/ReGraph/raw/master/imgs/Propagating.jpg)

## Initialize your modeler

We will start by creating our graphs (the links of our chain), then the homomorphisms between two consecutive graphs (the "typing" part) and then we will initialize the Graph Modeler. 

* ```GraphModeler.__init__(self, graph_l, hom_l(, names(, do_pbc)))``` where ```graph_l``` is a list of nx.(Di)Graphs (first element is the one that types all the others), ```hom_l``` a list of dictionaries (```hom_l[0]``` is the mapping from the nodes of ```graph_l[1]``` to those of ```graph_l[0]```), ```names``` an optional list of names for your graphs and ```do_pbc``` a boolean telling the Modeler whether you want or not try to compute the red part of the diagram above.

Example:
```
import networkx as nx
from regraph.library.graph_modeler import GraphModeler

MMM = nx.DiGraph()

MMM.add_node('circle')
MMM.add_node('square')

MMM.add_edge('circle', 'circle', {'state' : 'p'})
MMM.add_edge('circle', 'square')

Model = nx.DiGraph()

Model.add_node('agent')
Model.add_node('site')
Model.add_node('action')

Model.add_edge('site', 'action')

hom_Model_MMM = {
    'agent' : 'circle',
    'site' : 'circle',
    'action' : 'square',
}

Rule = nx.DiGraph()

Rule.add_node('protein1')
Rule.add_node('site1_1')
Rule.add_node('site1_2')
Rule.add_node('protein2')
Rule.add_node('site2_1')
Rule.add_node('site2_2')
Rule.add_node('BND')
Rule.add_node('BND1')

Rule.add_edge('site1_1', 'BND')
Rule.add_edge('site2_2', 'BND')

hom_Rule_Model = {
    'protein1' : 'agent',
    'site1_1' : 'site',
    'site1_2' : 'site',
    'protein2' : 'agent',
    'site2_1' : 'site',
    'site2_2' : 'site',
    'BND' : 'action',
    'BND1' : 'action'
}

modeler = GraphModeler([MMM, Model, Rule],
                       [hom_Model_MMM, hom_Rule_Model],
                       ['MMM', 'Model', 'Rule'],
                       True)
```

Now that we have our instance, we can start rewriting somewhere ! For that, we use the method ```modeler.init_rewriting(n_i)``` where n_i is either the name of one of the graphs in the modeler or the index of that graph in the list. the method returns a ```Transformer``` instance that we can use to do our transformations. When we are done we use ```modeler.rewrite(n_i, homomorphism, transformer)``` to do the rewriting on the graph n_i (name or index), using homomorphism to match the left-hand side to the graph (remember ? we called it instance in the first part) and the transformer we worked on.

Example :

```
trans = modeler.init_rewriting('MMM')

trans.add_node('dark_square', None)
trans.add_edge('square', 'dark_square')

modeler.rewrite('MMM', trans.identity(), trans)
```

Now our changes aren't effective yet, we just said to the modeler that we wanted to make those transformations and he computed useful data to do so. To make them effective we have to propagate them using ```modeler.propagate_all()```. The method will change every graph that is above the one we were working on according the changes we made.

Example :

```
modeler.propagate_all()
```

Complete example code :

```
import networkx as nx
from regraph.library.graph_modeler import GraphModeler

MMM = nx.DiGraph()

MMM.add_node('circle')
MMM.add_node('square')

MMM.add_edge('circle', 'circle', {'state' : 'p'})
MMM.add_edge('circle', 'square')

Model = nx.DiGraph()

Model.add_node('agent')
Model.add_node('site')
Model.add_node('action')

Model.add_edge('site', 'action')

hom_Model_MMM = {
    'agent' : 'circle',
    'site' : 'circle',
    'action' : 'square',
}

Rule = nx.DiGraph()

Rule.add_node('protein1')
Rule.add_node('site1_1')
Rule.add_node('site1_2')
Rule.add_node('protein2')
Rule.add_node('site2_1')
Rule.add_node('site2_2')
Rule.add_node('BND')
Rule.add_node('BND1')

Rule.add_edge('site1_1', 'BND')
Rule.add_edge('site2_2', 'BND')

hom_Rule_Model = {
    'protein1' : 'agent',
    'site1_1' : 'site',
    'site1_2' : 'site',
    'protein2' : 'agent',
    'site2_1' : 'site',
    'site2_2' : 'site',
    'BND' : 'action',
    'BND1' : 'action'
}

modeler = GraphModeler([MMM, Model, Rule],
                       [hom_Model_MMM, hom_Rule_Model],
                       ['MMM', 'Model', 'Rule'],
                       True)


# -----------------------------------------

trans = modeler.init_rewriting('MMM')

trans.add_node('dark_square', None)
trans.add_edge('square', 'dark_square')

modeler.rewrite('MMM', trans.identity(), trans)

print("---------------------- Propagation\n")
modeler.propagate_all()

print(modeler)



# -----------------------------------------

trans = modeler.init_rewriting("Model")

trans.add_edge('site', 'agent')

modeler.rewrite('Model', trans.identity(), trans)

print("---------------------- Propagation\n")
modeler.propagate_all()

print(modeler)

# -----------------------------------------

trans = modeler.init_rewriting("Rule")

trans.add_edge('site1_1', 'protein1')
trans.add_edge('site1_2', 'protein1')
trans.add_edge('site2_1', 'protein2')
trans.add_edge('site2_2', 'protein2')

modeler.rewrite('Rule', trans.identity(), trans)

print("---------------------- Propagation\n")
modeler.propagate_all()

print(modeler)

# -----------------------------------------

trans2 = modeler.init_rewriting("MMM")

trans2.add_node('dark_circle', None)
trans2.add_edge('circle', 'dark_circle')

modeler.rewrite('MMM', trans2.identity(), trans2)

print("---------------------- Propagation\n")
modeler.propagate_all()

print(modeler)

# -----------------------------------------

```