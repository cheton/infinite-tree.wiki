## API

#### create()
```js
```

#### clear()
```js
```

#### destroy()
```js
```

#### update()
```js
```

#### addChildNodeAt(newNode, index, parentNode)
Inserts a new child node to a parent node at the specified index.

##### Arguments
1. newNode <i>(Object)</i>: The new child node.
2. index <i>(number)</i>: The 0-based index of where to insert the child node. Defaults to 0.
3. parentNode <i>(Object)</i>: The parent Node object.

##### Returns
<i>(boolean)</i>: Returns <i>true</i> on success, <i>false</i> otherwise.

##### Example
```js
```

#### appendChildNode(newNode, parentNode) 
Adds a node to the end of the list of children of a specified parent node.

##### Arguments
1. newNode <i>(Object)</i>: The new child node.
2. parentNode <i>(Object)</i>: The parent Node object.

##### Returns
<i>(boolean)</i>: Returns <i>true</i> on success, <i>false</i> otherwise.

##### Example
```js
```

#### closeNode(node)
#### flattenChildNodes(parentNode)
#### flattenNode(node)
#### getChildNodes(parentNode)
#### getNodeById(id)
#### getSelectedNode()
#### getOpenNodes()
#### insertNodeAfter(newNode, referenceNode)
#### insertNodeBefore(newNode, referenceNode)
#### loadData(data)
#### openNode(node)
#### removeChildNodes(parentNode)
#### removeNode(node)
#### scrollToNode(node)
#### scrollTop(value)
#### selectNode(node)
#### toggleNode(node)
#### toString(node)
#### updateNode(node, data)