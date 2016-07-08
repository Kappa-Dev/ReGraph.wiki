Library provides the following primitive operations on the graphs:

* ```graph.add_node(node_id, node_type(, attrs))```
* ```graph.add_nodes_from(node_list)``` with ```node_list``` a (id, type, attrs) or (id, type) list
* ```graph.add_node_attrs(node_id, new_attrs)``` with ```new_attrs``` a dictionary
* ```graph.update_node_attrs(node_id, node_type, attrs)``` ```attrs``` will replace nodes attributes
* ```graph.remove_node_attrs(node_id, node_type, attrs)``` with ```attrs``` a dictionary
* ```graph.remove_node(node_id)```
* ```graph.add_edge(node1, node2(, attrs))```
* ```graph.add_edges_from(edge_list)``` with ```edge_list``` a (node1, node2, attrs) or (node1, node2) list
* ```graph.add_edge_attrs(node1, node2, new_attrs)``` with ```new_attrs``` a dictionary
* ```graph.update_edge_attrs(node1, node2, attrs)``` ```attrs``` will replace nodes attributes
* ```graph.remove_edge_attrs(node1, node2, attrs)``` with ```attrs``` a dictionary
* ```graph.remove_edge(node1, node2)```

* ```graph.clone_node(node_id(, name))```
* ```graph.merge_nodes(nodes(, method(, node_name(, edge_method))))``` with ```method``` and ```edge_method``` in {"union", "intersection"}. There are the methods used to merge attributes of nodes and edges. ```node_name``` is the new name of the merged node
