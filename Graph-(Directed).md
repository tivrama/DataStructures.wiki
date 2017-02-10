## Graph (Directed)
Graph class creates a new instance of a graph.  Other graphs can be passed into the second parameter (which is an array) as edges. Each graph has a unique ID.  

#### Create / Instantiate
- The only creation is by instantiating a new instance of the class:  
```let myGraph = new Graph({hello: 'world'}, [yourGraph, theirGraph])```

### Graph Methods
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
- removeTwoWayEdges(toNode)

#### Helper Methods
- mapValToArray(optionalCallback, optionalDistance)
- mapIdToArray(optionalDistance)
- filterToArray(callbackPredicate, optionalDistance)
- countNodes(optionalDistance)
- closestDegreeOfSeperation(toNode, optionalDistance)