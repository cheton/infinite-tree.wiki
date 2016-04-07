### Index
* [addChildNodeAt](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#addchildnodeatnewnode-index-parentnode)
* [addChildNodes](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#addchildnodesnewnodes-parentnode)
* [appendChildNode](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#appendchildnodenewnode-parentnode)
* [clear](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#clear)
* [closeNode](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#closenodenode)
* [flattenChildNodes](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#flattenchildnodesparentnode)
* [flattenNode](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#flattennodenode)
* [getChildNodes](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#getchildnodesparentnode)
* [getNodeById](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#getnodebyidid)
* [getOpenNodes](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#getopennodes)
* [getRootNode](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#getrootnode)
* [getSelectedNode](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#getselectednode)
* [insertNodeAfter](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#insertnodeafternewnode-referencenode)
* [insertNodeBefore](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#insertnodebeforenewnode-referencenode)
* [loadData](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#loaddatadata)
* [openNode](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#opennodenode)
* [removeChildNodes](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#removechildnodesparentnode)
* [removeNode](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#removenodenode)
* [scrollToNode](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#scrolltonodenode)
* [scrollTop](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#scrolltopvalue)
* [selectNode](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#selectnodenode)
* [toggleNode](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#togglenodenode)
* [toString](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#tostringnode)
* [update](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#update)
* [updateNode](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#updatenodenode-data)

***

#### addChildNodeAt(newNode, index, parentNode)
Inserts a new child node to a parent node at the specified index.
* If the parent is <i>null</i> or <i>undefined</i>, inserts the child at the specified index in the top-level.
* If the parent has children, the method adds the child to it at the specified index.
* If the parent does not have children, the method adds the child to the parent.
* If the index value is greater than or equal to the number of children in the parent, the method adds the child at the end of the children.

##### Arguments
1. newNode <i>(Object)</i>: The new child node.
2. index <i>(number)</i>: The 0-based index of where to insert the child node. Defaults to 0 for negative index.
3. parentNode <i>(Node)</i>: The Node object that defines the parent node.

##### Returns
<i>(boolean)</i>: Returns <i>true</i> on success, <i>false</i> otherwise.

##### Example
```js
```

#### addChildNodes(newNodes, parentNode) 
Adds an array of new child nodes to the end of the list of children of a specified parent node.

##### Arguments
1. newNodes <i>(Array)</i>: An array of new child nodes.
2. parentNode <i>(Node)</i>: The Node object that defines the parent node.

##### Returns
<i>(boolean)</i>: Returns <i>true</i> on success, <i>false</i> otherwise.

##### Example
```js
```

#### appendChildNode(newNode, parentNode) 
Adds a new child node to the end of the list of children of a specified parent node.
* If the parent is <i>null</i> or <i>undefined</i>, inserts the child at the specified index in the top-level.
* If the parent has children, the method adds the child as the last child.
* If the parent does not have children, the method adds the child to the parent.

##### Arguments
1. newNode <i>(Object)</i>: The new child node.
2. parentNode <i>(Node)</i>: The Node object that defines the parent node.

##### Returns
<i>(boolean)</i>: Returns <i>true</i> on success, <i>false</i> otherwise.

##### Example
```js
```

#### clear()
Clears the tree.

##### Example
```js
```

#### closeNode(node)
Closes a node to hide its children.

##### Arguments
1. node <i>(Node)</i>: The Node object.

##### Returns
<i>(boolean)</i>: Returns <i>true</i> on success, <i>false</i> otherwise.

##### Example
```js
```

#### flattenChildNodes(parentNode)
Flattens all child nodes of a parent node.

##### Arguments
1. parentNode <i>(Node)</i>: The Node object that defines the parent node.

##### Returns
<i>(Array)</i>: Returns an array of Node objects containing all the child nodes of the parent node.

##### Example
```js
```

#### flattenNode(node)
Flattens a node.

##### Arguments
1. node <i>(Node)</i>: The Node object.

##### Returns
<i>(Array)</i>: Returns a flattened list of Node objects.

##### Example
```js
```

#### getChildNodes(parentNode)
Gets a list of child nodes.

##### Arguments
1. parentNode <i>(Node)</i>: The Node object that defines the parent node. If <i>null</i> or <i>undefined</i>, returns a list of top level nodes.

##### Returns
<i>(Array)</i>: Returns an array of Node objects containing all the child nodes of the parent node.

##### Example
```js
```

#### getNodeById(id)
Gets a node by its unique id. This assumes that you have given the nodes in the data a unique id.

##### Arguments
1. id <i>(number|string)</i>: An unique node id. A <i>null</i> value will be returned if the id doesn't match.

##### Returns
<i>(Node)</i>: Returns a Node object that matches the id, <i>null</i> otherwise.

##### Example
```js
```

#### getOpenNodes()
Gets an array of open nodes.

##### Returns
<i>(Array)</i>: Returns an array of Node objects containing open nodes.

##### Example
```js
```

#### getRootNode()

##### Returns
<i>(Node)</i>: Returns the root node, or <i>null</i> if empty.

##### Example
```js
```

#### getSelectedNode()

##### Returns
<i>(Node)</i>: Returns the selected node, or <i>null</i> if not selected.

##### Example
```js
```

#### insertNodeAfter(newNode, referenceNode)
Inserts the specified node after the reference node.

##### Arguments
1. newNode <i>(Object)</i>: The new sibling node.
2. referenceNode <i>(Node)</i>: The Node object that defines the reference node.

##### Returns
<i>(boolean)</i>: Returns <i>true</i> on success, <i>false</i> otherwise.

##### Example
```js
```

#### insertNodeBefore(newNode, referenceNode)
Inserts the specified node before the reference node.

##### Arguments
1. newNode <i>(Object)</i>: The new sibling node.
2. referenceNode <i>(Node)</i>: The Node object that defines the reference node.

##### Returns
<i>(boolean)</i>: Returns <i>true</i> on success, <i>false</i> otherwise.

##### Example
```js
```

#### loadData(data)
Loads data in the tree.

##### Arguments
1. data <i>(Object|Array)</i>: The data is an object or array of objects that defines the node.

##### Example
```js
```

#### openNode(node)
Opens a node to display its children.

##### Arguments
1. node <i>(Node)</i>: The Node object.

##### Returns
<i>(boolean)</i>: Returns <i>true</i> on success, <i>false</i> otherwise.

##### Example
```js
```

#### removeChildNodes(parentNode)
Removes all child nodes from a parent node.

##### Arguments
1. parentNode <i>(Node)</i>: The Node object that defines the parent node.

##### Returns
<i>(boolean)</i>: Returns <i>true</i> on success, <i>false</i> otherwise.

##### Example
```js
```

#### removeNode(node)
Removes a node and all of its child nodes.

##### Arguments
1. node <i>(Node)</i>: The Node object.

##### Returns
<i>(boolean)</i>: Returns <i>true</i> on success, <i>false</i> otherwise.

##### Example
```js
```

#### scrollToNode(node)
Sets the current scroll position to this node.

##### Arguments
1. node <i>(Node)</i>: The Node object.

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
Selects a node.

##### Arguments
1. node <i>(Node)</i>: The Node object. If <i>null<i> or <i>undefined<i>, deselects the current node.

##### Returns
<i>(boolean)</i>: Returns <i>true</i> on success, <i>false</i> otherwise.

##### Example
```js
```

#### toggleNode(node)
Toggles a node to display or hide its children.

##### Arguments
1. node <i>(Node)</i>: The Node object.

##### Example
```js
```

#### toString(node)
Serializes the current state of a node to a JSON string.

##### Arguments
1. node <i>(Node)</i>: The Node object. If <i>null<i>, returns the whole tree.

##### Returns
<i>(string)</i>: Returns a JSON string represented the tree.

##### Example
```js
```

#### update()
Updates the tree.

##### Example
```js
```

#### updateNode(node, data)
Updates the data of a node.

##### Arguments
1. node <i>(Node)</i>: The Node object.
2. data <i>(Object)</i>: The data object.

##### Example
```js
```