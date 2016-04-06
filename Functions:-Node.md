### Index
* [getChildAt](https://github.com/cheton/infinite-tree/wiki/Functions:-Node/#getchildatindex)
* [getChildren](https://github.com/cheton/infinite-tree/wiki/Functions:-Node#getchildren)
* [getFirstChild](https://github.com/cheton/infinite-tree/wiki/Functions:-Node#getfirstchild)
* [getLastChild](https://github.com/cheton/infinite-tree/wiki/Functions:-Node#getlastchild)
* [getNextSibling](https://github.com/cheton/infinite-tree/wiki/Functions:-Node#getnextsibling)
* [getParent](https://github.com/cheton/infinite-tree/wiki/Functions:-Node#getparent)
* [getPreviousSibling](https://github.com/cheton/infinite-tree/wiki/Functions:-Node#getprevioussibling)
* [hasChildren](https://github.com/cheton/infinite-tree/wiki/Functions:-Node#haschildren#)
* [isLastChild](https://github.com/cheton/infinite-tree/wiki/Functions:-Node#islastchild)

***

#### getChildAt(index)
Gets a child node at the specified index.

##### Arguments
1. index <i>(number)</i>: The index of the child node.

##### Returns
<i>(Object)</i>: Returns a Node object of the specified child, <i>null</i> otherwise.

##### Example
```js
node.getChildAt(-1);
// → null
node.getChildAt(0);
// → Node {}
```

#### getChildren() 
Gets the child nodes.

##### Returns
<i>(Array)</i>: Returns an array of Node objects containing the child nodes.

##### Example
```js
node.getChildren();
// → [Node {}, Node {}]
```

#### getFirstChild()
Gets the first child node.

##### Returns
<i>(Object)</i>: Returns a Node object of the first child, <i>null</i> otherwise.

##### Example
```js
node.getFirstChild();
// → Node {}
```

#### getLastChild()
Gets the last child node.

##### Returns
<i>(Object)</i>: Returns a Node object of the last child, <i>null</i> otherwise.

##### Example
```js
node.getLastChild();
// → Node {}
```

#### getNextSibling()
Gets the next sibling node.

##### Returns
<i>(Object)</i>: Returns a Node object of the next sibling, <i>null</i> otherwise.

##### Example
```js
node.getNextSibling();
// → Node {}
```

#### getParent()
Gets the parent node.

##### Returns
<i>(Object)</i>: Returns a Node object of the parent, <i>null</i> otherwise.

##### Example
```js
node.getParent();
// → Node {}
```

#### getPreviousSibling()
Gets the previous sibling node.

##### Returns
<i>(Object)</i>: Returns a Node object of the previous sibling, <i>null</i> otherwise.

##### Example
```js
node.getPreviousSibling();
// → Node {}
```

#### hasChildren()
Checks whether this node has children.

##### Returns
<i>(boolean)</i>: Returns <i>true</i> if the node has children, <i>false</i> otherwise.

##### Example
```js
node.hasChildren();
// → true
```

#### isLastChild()
Checks whether this node is the last child of its parent.

##### Returns
<i>(boolean)</i>: Returns <i>true</i> if the node is the last child of its parent, <i>false</i> otherwise.

##### Example
```js
node.isLastChild();
// → true
```