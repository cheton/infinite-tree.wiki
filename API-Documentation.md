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

##### Arguments
1. <i>(Object)</i>: The Node object.

##### Returns
<i>()</i>:

##### Example
```js
```

#### flattenChildNodes(parentNode)

##### Arguments
1. <i>(Object)</i>: The Node object.

##### Returns
<i>()</i>:

##### Example
```js
```

#### flattenNode(node)

##### Arguments
1. <i>(Object)</i>: The Node object.

##### Returns
<i>()</i>:

##### Example
```js
```

#### getChildNodes(parentNode)

##### Arguments
1. <i>(Object)</i>: The Node object.

##### Returns
<i>()</i>:

##### Example
```js
```

#### getNodeById(id)

##### Arguments
1. <i>(Object)</i>: The Node object.

##### Returns
<i>()</i>:

##### Example
```js
```

#### getRootNode()

##### Arguments
1. <i>(Object)</i>: The Node object.

##### Returns
<i>()</i>:

##### Example
```js
```

#### getSelectedNode()

##### Arguments
1. <i>(Object)</i>: The Node object.

##### Returns
<i>()</i>:

##### Example
```js
```

#### getOpenNodes()

##### Arguments
1. <i>(Object)</i>: The Node object.

##### Returns
<i>()</i>:

##### Example
```js
```

#### insertNodeAfter(newNode, referenceNode)

##### Arguments
1. <i>(Object)</i>: The Node object.

##### Returns
<i>()</i>:

##### Example
```js
```

#### insertNodeBefore(newNode, referenceNode)

##### Arguments
1. <i>(Object)</i>: The Node object.

##### Returns
<i>()</i>:

##### Example
```js
```

#### loadData(data)

##### Arguments
1. <i>(Object)</i>: The Node object.

##### Returns
<i>()</i>:

##### Example
```js
```

#### openNode(node)

##### Arguments
1. <i>(Object)</i>: The Node object.

##### Returns
<i>()</i>:

##### Example
```js
```

#### removeChildNodes(parentNode)

##### Arguments
1. <i>(Object)</i>: The Node object.

##### Returns
<i>()</i>:

##### Example
```js
```

#### removeNode(node)

##### Arguments
1. <i>(Object)</i>: The Node object.

##### Returns
<i>()</i>:

##### Example
```js
```

#### scrollToNode(node)

##### Arguments
1. <i>(Object)</i>: The Node object.

##### Returns
<i>(number)</i>: Returns the vertical scroll position, or -1 on error.

##### Example
```js
```

#### scrollTop(value)

##### Arguments
1. value <i>(number)</i>: An integer that indicates the new position to set the scroll bar to.

##### Returns
<i>(number)</i>: Returns the vertical scroll position.

##### Example
```js
```

#### selectNode(node)

##### Arguments
1. <i>(Object)</i>: The Node object.

##### Returns
<i>()</i>:

##### Example
```js
```

#### toggleNode(node)

##### Arguments
1. <i>(Object)</i>: The Node object.

##### Returns
<i>()</i>:

##### Example
```js
```

#### toString(node)
Serializes the current state of a node to a JSON string.

##### Arguments
1. <i>(Object)</i>: The Node object. If null, returns the whole tree.

##### Returns
<i>(string)</i>: Returns a JSON string represented the tree.

##### Example
```js
```

#### update()
Updates list with new data

##### Example
```js
```

#### updateNode(node, data)
Updates the data of a node.

##### Arguments
1. <i>(Object)</i>: The Node object.
2. <i>(Object)</i>: The data object.

##### Example
```js
```