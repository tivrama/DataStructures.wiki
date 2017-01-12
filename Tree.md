## Tree
Tree begins with a root node.  Branches and leaves are added with the addChild method.  All methods can be invoked on the root or on any other node.  

#### Instantiate
```let myTree = new Tree(value)```

### Tree Methods
#### Create
- addChild(value)

#### Lookup
- contains(value)
- countLeaves()
- countNodes

#### Update
- updateValue(currentValue, replacementValue)

#### Delete
- deleteNode(value) (Promotes any children to node's parent)
- deleteLeaf(value)
- deleteBranchWithChilden(value)
- removeDuplicates()

#### Helper Methods
- onEach(callback)
- mapToArray(optionalCallback)
- filterToArray(callbackPredicate)

#### Properties
- children