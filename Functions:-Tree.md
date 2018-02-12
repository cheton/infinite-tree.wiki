### Index
* [addChildNodes](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#addchildnodesnewnodes-index-parentnode)
* [appendChildNode](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#appendchildnodenewnode-parentnode)
* [checkNode](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#checknodenode-checked)
* [clear](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#clear)
* [closeNode](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#closenodenode)
* [filter](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#filterpredicate-options)
* [flattenChildNodes](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#flattenchildnodesparentnode)
* [flattenNode](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#flattennodenode)
* [getChildNodes](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#getchildnodesparentnode)
* [getNodeById](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#getnodebyidid)
* [getNodeFromPoint](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#getnodefrompointx-y)
* [getOpenNodes](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#getopennodes)
* [getRootNode](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#getrootnode)
* [getSelectedIndex](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#getselectedindex)
* [getSelectedNode](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#getselectednode)
* [insertNodeAfter](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#insertnodeafternewnode-referencenode)
* [insertNodeBefore](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#insertnodebeforenewnode-referencenode)
* [loadData](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#loaddatadata)
* [moveNodeTo](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#movenodeto)
* [openNode](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#opennodenode)
* [removeChildNodes](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#removechildnodesparentnode)
* [removeNode](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#removenodenode)
* [scrollToNode](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#scrolltonodenode)
* [scrollTop](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#scrolltopvalue)
* [selectNode](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#selectnodenode-options)
* [swapNodes](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#swapnodes)
* [toggleNode](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#togglenodenode)
* [toString](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#tostringnode)
* [unfilter](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#unfilter)
* [update](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#update)
* [updateNode](https://github.com/cheton/infinite-tree/wiki/Functions:-Tree#updatenodenode-data-options)

***

#### addChildNodes(newNodes, [index], [parentNode]) 
Adds an array of new child nodes to a parent node at the specified index.

##### Arguments
1. newNodes <i>(Array)</i>: An array of new child nodes.
2. [index] <i>(number)</i>: The 0-based index of where to insert the child node.
3. [parentNode] <i>(Node)</i>: The Node object that defines the parent node.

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

#### checkNode(node, [checked])
Checks or unchecks the node.

##### Arguments
1. node <i>(Node)</i>: The Node object.
2. [checked] <i>(boolean)</i>: Whether to check or uncheck the node. If not specified, it will toggle between checked and unchecked state. The checked state is <i>true</i> when the indeterminate state is <i>true</i>.

##### Returns
<i>(boolean)</i>: Returns <i>true</i> on success, <i>false</i> otherwise.

##### Node State
state.checked | state.indeterminate | description
:------------ | :------------------ | :----------
false         | false               | The node and all of its children are unchecked.
true          | false               | The node and all of its children are checked.
true          | true                | The node will appear as indeterminate when the node is checked and some (but not all) of its children are checked.

##### Example
```js
tree.checkNode(node);// toggle checked and unchecked state
tree.checkNode(node, true); // checked=true, indeterminate=false
tree.checkNode(node, false); // checked=false, indeterminate=false
```

#### clear()
Clears the tree.

##### Example
```js
```

#### closeNode(node, [options])
Closes a node to hide its children.

##### Arguments
1. node <i>(Node)</i>: The Node object.
2. [options={}] <i>(Object)</i>: The options object.
3. [options.silent=false] <i>(boolean)</i>: Sets <i>true</i> to prevent "closeNode" event from being triggered.

##### Returns
<i>(boolean)</i>: Returns <i>true</i> on success, <i>false</i> otherwise.

##### Example
```js
```

#### filter(predicate, [options])
Filters nodes. Use a string or a function to test each node of the tree. Otherwise, it will render nothing after filtering (e.g. `tree.filter()`, `tree.filter(null)`, `tree.flter(0)`, `tree.filter({})`, etc.).

##### Arguments
1. predicate <i>(string|function)</i>: A keyword string, or a function to test each node of the tree. If the predicate is an empty string, all nodes will be filtered. If the predicate is a function, returns <i>true</i> to keep the node, <i>false</i> otherwise.
2. [options={}] <i>(Object)</i>: The options object.
3. [options.caseSensitive=false] <i>(boolean)</i>: Case sensitive string comparison. Defaults to false. This option is only available for string comparison.
4. [options.exactMatch=false] <i>(boolean)</i>: Exact string matching. Defaults to false. This option is only available for string comparison.
5. [options.filterPath='name'] <i>(string)</i>: Gets the value at path of Node object. Defaults to <i>'name'</i>. This option is only available for string comparison.
6. [options.includeAncestors=true] <i>(boolean)</i>: Whether to include ancestor nodes. Defaults to <i>true</i>.
7. [options.includeDescendants=true] <i>(boolean)</i>: Whether to include descendant nodes. Defaults to <i>true</i>.

##### Example #1: Filter by string
```js
const keyword = 'text-to-filter';
const filterOptions = {
    caseSensitive: false,
    exactMatch: false,
    filterPath: 'props.name', // Defaults to 'name'
    includeAncestors: true,
    includeDescendants: true
};
tree.filter(keyword, filterOptions);
```

##### Example #2: Filter by function
```js
const keyword = 'text-to-filter';
const filterOptions = {
    includeAncestors: true,
    includeDescendants: true
};
tree.filter(function(node) {
    const name = node.name || '';
    return name.toLowerCase().indexOf(keyword) >= 0;
});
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

#### getNodeFromPoint(x, y)
Returns the node at the specified point. If the specified point is outside the visible bounds or either coordinate is negative, the result is null.

##### Arguments
1. x <i>(number)</i>: A horizontal position within the current viewport.
2. y <i>(number)</i>: A vertical position within the current viewport.

##### Returns
<i>(Node)</i>: Returns a Node object under the given point.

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

#### getSelectedIndex()

##### Returns
<i>(number)</i>: Returns the index of the selected node, or <i>-1</i> if not selected.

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

#### moveNodeTo(node, parentNode, [index]) 
Moves a node from its current position to the new position.

##### Arguments
1. node <i>(Node)</i>: The Node object.
2. parentNode <i>(Node)</i>: The Node object that defines the parent node.
3. [index] <i>(number)</i>: The 0-based index of where to insert the child node.

##### Returns
<i>(boolean)</i>: Returns <i>true</i> on success, <i>false</i> otherwise.

##### Example
```js
```

#### openNode(node, [options])
Opens a node to display its children.

##### Arguments
1. node <i>(Node)</i>: The Node object.
2. [options={}] <i>(Object)</i>: The options object.
3. [options.silent=false] <i>(boolean)</i>: Sets <i>true</i> to prevent "openNode" event from being triggered.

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
<i>(boolean)</i>: Returns <i>true</i> on success, <i>false</i> otherwise.

##### Example
```js
```

#### scrollTop([value])

##### Arguments
1. [value] <i>(number)</i>: If the value is specified, indicates the new position to set the scroll bar to.

##### Returns
<i>(number)</i>: Returns the vertical scroll position.

##### Example
```js
```

#### selectNode(node, [options])
Selects a node.

##### Arguments
1. node <i>(Node)</i>: The Node object. If <i>null<i> or <i>undefined<i>, deselects the current node.
2. [options={}] <i>(Object)</i>: The options object.
3. [options.autoScroll=true] <i>(boolean)</i>: Sets <i>true</i> to automatically scroll to the selected node. Defaults to <i>true</i>.
4. [options.silent=false] <i>(boolean)</i>: Sets <i>true</i> to prevent "selectNode" event from being triggered. Defaults to <i>false</i>.

##### Returns
<i>(boolean)</i>: Returns <i>true</i> on success, <i>false</i> otherwise.

##### Example
```js
```

#### swapNodes(node1, node2)
Swaps two nodes.

##### Arguments
1. node1 <i>(Node)</i>: The Node object.
2. node2 <i>(Node)</i>: The Node object.

##### Returns
<i>(boolean)</i>: Returns <i>true</i> on success, <i>false</i> otherwise.

##### Example
```js
```

#### toggleNode(node, [options])
Toggles a node to display or hide its children.

##### Arguments
1. node <i>(Node)</i>: The Node object.
2. [options={}] <i>(Object)</i>: The options object.
3. [options.silent=false] <i>(boolean)</i>: Sets <i>true</i> to prevent "closeNode", "openNode", and "selectNode" events from being triggered.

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

#### unfilter()
Unfilter nodes.

##### Example
```js
tree.unfilter();
```

#### update()
Updates the tree.

##### Example
```js
```

#### updateNode(node, data, [options])
Updates the data of a node.

##### Arguments
1. node <i>(Node)</i>: The Node object.
2. data <i>(Object)</i>: The data object.
3. [options={}] <i>(Object)</i>: The options object.
4. [options.shallowRendering=false] <i>(boolean)</i>: Sets <i>true</i> to render only the node without expanded child nodes.

##### Example
```js
```