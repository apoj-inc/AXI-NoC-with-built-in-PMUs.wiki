Topologies are the way nodes are arranged within NOCs.<br>
The way the nodes are arrranged defines NOCwise challenges, that are required to be addressed.

# List of challanges

## Every topology requires a specific system of coordinates.
Mesh-like topologies, for example mesh and torus, can be represented with a ROW:COLUMN system of coordinates.<br>

For less strictly organised topologies as circulant it is impossible to determine more then one dimension in it's nodes positions.
So the only way to represent specific node's position is by it's sequence number.


## Topology description.
Topology description is usually conducted with generatics.
The set of generatics required for topology description depends on chosen system of coordinates.<br>
For example, two generatics are sufficient to describe mesh-like topologies. M(2,3) T(3,2).<br>
However, circulant topologies require not only the number of nodes, but also the parameters of node connectons. C(NUMBER_OF_NODES, SECOND_GENERATIC, THIRD_GENERATIC, etc).


## Every topology requires topology specific set of routing algorithms. 
For example, if we take a look at the mesh topology, the simplest way to route packages for mesh-like networks is XY routing. However to prevent that kind of networks from deadlocking we require to limit the freedom of movement.<br>
On the other hand, very distinct strategy is required to route packages in circulant. Especially when dealing with deadlocks.


## Deadlock prevention and resolution
Classic pattern states that more efficient topology are usually more prone to deadlocks.