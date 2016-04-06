### Index
* [closeNode](https://github.com/cheton/infinite-tree/wiki/Events#closenode)
* [dropNode](https://github.com/cheton/infinite-tree/wiki/Events#dropnode)
* [openNode](https://github.com/cheton/infinite-tree/wiki/Events#opennode)
* [scrollProgress](https://github.com/cheton/infinite-tree/wiki/Events#scrollprogress)
* [selectNode](https://github.com/cheton/infinite-tree/wiki/Events#selectnode)
* [update](https://github.com/cheton/infinite-tree/wiki/Events#update)

***

#### closeNode
Fired when a node is closed.

##### Example
```js
tree.on('closeNode', function(node) {
    console.log(node);
    // → Node {}
});
```

#### dropNode
Fired when a draggable element is dropped on a node.

##### Example
```js
tree.on('dropNode', function(node, evt) {
    var source = e.dataTransfer.getData('text');
    console.log('Dropped an element ' + source + ' to ' + node.label);
});
```

#### openNode
Fired when a node is opened.

##### Example
```js
tree.on('openNode', function(node) {
    console.log(node);
    // → Node {}
});
```

#### scrollProgress
Triggered when the tree is scrolling.

##### Example
```js
tree.on('scrollProgress', function(progress) {
    console.log(progress);
    // → 0-100
});
```

#### selectNode
Fired when a node is selected or deselected.

##### Example
```js
tree.on('selectNode', function(node) {
    console.log(node);
    // → Node {} (selected)
    // → null (deselected)
});
```

#### update
Triggered when the tree is updated.

##### Example
```js
tree.on('update', function() {
});
```