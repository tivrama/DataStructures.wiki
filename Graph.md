## Graph (Directed)
Graph class creates a new instance of a graph.  Other graphs can be passed into the second parameter (which is an array) as edges. Each graph has a unique ID.  

### Graph Methods
#### Create
- (the only creation is by instantiating a new instance of the class: ```let myGraph = new Graph('{hello: 'world'}, [yourGraph, theirGraph])```)

#### Lookup
- connectedTo(node)
- connectedToVal(Val)
- getId(val)
- lookupId(id)
- hasEdge(toNode)
- hasTwoWayEdges(toNode)

#### Update
- updateId(id, val)
- addEdge(toNode)
- addTwoWayEdges(toNode)
- removeEdge(fromNode, toNode)

#### Delete
- removeTwoWayEdges(toNode)

#### Helper Methods
- mapToArray(callback)
- mapIdToArray()
- filterToArray(callback)
- countNodes()