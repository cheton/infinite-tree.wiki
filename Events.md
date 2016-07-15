### Index
* [click](https://github.com/cheton/infinite-tree/wiki/Events#click)
* [closeNode](https://github.com/cheton/infinite-tree/wiki/Events#closenode)
* [clusterDidChange](https://github.com/cheton/infinite-tree/wiki/Events#clusterdidchange)
* [clusterWillChange](https://github.com/cheton/infinite-tree/wiki/Events#clusterwillchange)
* [contentDidUpdate](https://github.com/cheton/infinite-tree/wiki/Events#contentdidupdate)
* [contentWillUpdate](https://github.com/cheton/infinite-tree/wiki/Events#contentwillupdate)
* [doubleClick](https://github.com/cheton/infinite-tree/wiki/Events#doubleClick)
* [dropNode](https://github.com/cheton/infinite-tree/wiki/Events#dropnode)
* [openNode](https://github.com/cheton/infinite-tree/wiki/Events#opennode)
* [selectNode](https://github.com/cheton/infinite-tree/wiki/Events#selectnode)

***

#### click
The click event is fired on mouse click.

##### Since 
1.2.0

##### Example
Event delegation: <sup>[[1](http://javascript.info/tutorial/event-delegation), [2](http://davidwalsh.name/event-delegate)]</sup>
```js
tree.on('click', function(event) {
    var target = event.target || event.srcElement; // IE8
    var nodeTarget = target;

    while (nodeTarget && nodeTarget.parentElement !== tree.contentElement) {
        nodeTarget = nodeTarget.parentElement;
    }

    // Call event.stopPropagation() if you want to prevent the execution of
    // default tree operations like selectNode, openNode, and closeNode.
    event.stopPropagation();

    // Matches the specified group of selectors.
    var selectors = '.dropdown .btn';
    if (nodeTarget.querySelector(selectors) !== target) {
        return;
    }

    // do stuff with the target element.
    console.log(target);
});
```

Event delegation with jQuery:
```js
var el = document.querySelector('#tree');
var tree = new InfiniteTree(el, { /* options */ });

$(tree.contentElement).on('click', '.dropdown .btn', function(event) {
    // Call event.stopPropagation() if you want to prevent the execution of
    // default tree operations like selectNode, openNode, and closeNode.
    event.stopPropagation();

    // do stuff with the target element.
    console.log(event.target);
});
```

#### closeNode
Fired when a node is closed.

##### Since
0.2.0

##### Example
```js
tree.on('closeNode', function(node) {
    console.log(node);
    // → Node {}
});
```

#### clusterDidChange
Triggered when the clusters were changed.

##### Since
1.3.0

##### Example
```js
tree.on('clusterDidChange', function() {
});
```

#### clusterWillChange
Triggered before updating clusters.

##### Since
1.3.0

##### Example
```js
tree.on('clusterWillChange', function() {
});
```

#### contentDidUpdate
Triggered when the tree is updated.

##### Since
0.9.0

##### Example
```js
tree.on('contentDidUpdate', function() {
});
```

#### contentWillUpdate
Triggered before updating the tree.

##### Since
0.9.0

##### Example
```js
tree.on('contentWillUpdate', function() {
});
```

#### doubleClick
Triggered when the mouse `dblclick` event is fired.

##### Since 
1.7.0

##### Example
```js
tree.on('doubleClick', function(event) {
});
```

#### dropNode
Fired when a draggable element is dropped on a node.

##### Since
0.6.0

##### Example
```js
tree.on('dropNode', function(node, evt) {
    var source = e.dataTransfer.getData('text');
    console.log('Dropped an element ' + source + ' to ' + node.label);
});
```

#### openNode
Fired when a node is opened.

##### Since
0.2.0

##### Example
```js
tree.on('openNode', function(node) {
    console.log(node);
    // → Node {}
});
```

#### selectNode
Fired when a node is selected or deselected.

##### Since
0.2.0

##### Example
```js
tree.on('selectNode', function(node) {
    console.log(node);
    // → Node {} (The selected node)
    // → null (No nodes selected)
});
```