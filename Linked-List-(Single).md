[comment]: <> (This is a comment, it will not be included)
[comment]: <> (in  the output file unless you use it in)
[comment]: <> (a reference style link.)
[//]: # (This may be the most platform independent comment)
## Linked List (Single)
Linked List creates nodes that that are linked via a next property on each node.  When creating an instance of LinkedList, the instance will keep track of the head, tail and length.  It will also create a unique ID for each node with methods that can CRUD by value or ID.  
### Linked List Methods

#### Instantiate
```let myList = new LinkedList(value)```

### Linked List Methods
#### Create
- addToHead(value)
- addToTail(value)
- insertAfterValue(lookupValue, value)
- insertAfterId(__id, value)

#### Lookup
- readValueAtId(__id)
- containsValue(value)
- containsId(__id)
- indexOfValue(value)
- indexOfId(__id)

#### Update
- updateValueAtId(__id, newValue)

#### Delete
- deleteHead()
- deleteTail()
- deleteNodeValue(value)
- deleteNodeId(__id)

#### Helper Methods
- onEach(callback)
- mapToArray(optionalCallback)
- filterToArray(callbackPredicate)
- sortedListMerge(LikedList, optionalCallback)

#### Diagnostic
- hasCycle()
- reverseList()
- sortList(optionalCallback.value)
- lookupTime(optionalId)
- removeDuplicates()

#### Properties
- head
- tail
- length
- allIds