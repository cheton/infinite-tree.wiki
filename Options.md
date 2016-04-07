Below are the configuration options with their default values:
```js
{
    autoOpen: false,
    data: [],
    droppable: false,
    el: null,
    loadNodes: null,
    rowRenderer: defaultRowRenderer,
    selectable: true,
    shouldSelectNode: null
}
```

#### autoOpen
Since: 0.1.0

Type: `boolean` Default: <i>false</i>

Sets to <i>true</i> to open all nodes.

##### Example
```js
var tree = new InfiniteTree({
    el: document.querySelector('#tree'),
    autoOpen: true
});
```

#### data
Since: 0.1.0

Type: `Object` or `Array` Default: []

##### Example
```js
var tree = new InfiniteTree({
    el: document.querySelector('#tree'),
    data: [
        { // node
            id: '<unique-node-id>', // Required
            label: 'Node Label', // Required
            children: [] // Optional
        }
    ]
});
```

#### droppable
Since: 0.6.0

Type: `boolean` Default: <i>false</i>

Makes tree nodes droppable.

##### Example
```js
var tree = new InfiniteTree({
    el: document.querySelector('#tree'),
    droppable: true
});
```

If you're not using the [defaultRowRenderer](https://github.com/cheton/infinite-tree/blob/master/src/renderer.js), you have to add the attribute `droppable="true"` for a droppable tree item element in your [rowRenderer](https://github.com/cheton/infinite-tree/wiki/Options/#rowrenderer) function, like so:
```html
<div aria-id="<node-id>" class="tree-item" droppable="true">...</div>
```

#### el
Since: 0.1.0

Type: `DOMElement` Default: <i>null</i>

The DOM element for rendering a tree.

##### Example
```js
var tree = new InfiniteTree({
    el: document.querySelector('#tree')
});
```
#### loadNodes
Since: 0.7.0

Type: `Function` Default: null

Loads nodes on demand.

##### Arguments
1. parentNode <i>(Node)</i>: The Node object that defines the parent node.
2. done <i>(Function)</i>: An "error-first" callback. The first `err` argument of the callback is an error object. The second `nodes` argument of the callback is an array of node objects. If no error occurred, `err` should be set to <i>null</i>.

##### Example
```js
var tree = new InfiniteTree({
    el: document.querySelector('#tree'),
    data: [
        { // node
            id: '<unique-node-id>', // Required
            label: 'Node Label', // Required
            loadOnDemand: true // Set loadOnDemand to true if you want to load child nodes on demand
        }
    ],
    loadNodes: function(parentNode, done) {
        var nodes = [
            {
                id: 'node1',
                label: 'Node 1'
            },
            {
                id: 'node2',
                label: 'Node 2'
            }
        ];
        setTimeout(function() {
            done(null, nodes);
        }, 1000);
    }
});
```

#### rowRenderer
Since: 0.1.2

Type: `Function` Default: [defaultRowRenderer](https://github.com/cheton/infinite-tree/blob/master/src/renderer.js)

A custom row renderer that returns a HTML string.

##### Arguments
1. node <i>(Node)</i>: The Node object.
2. treeOptions <i>(Object)</i>: The tree options.

##### Example
An example of minimum setup is shown as below, the `aria-id` attribute is required.
```js
var tree = new InfiniteTree({
    el: document.querySelector('#tree'),
    rowRenderer: function(node, treeOptions) {
        var state = node.state;
        // Check node state
        var html = [
            '<div aria-id=' + JSON.stringify(node.id) + ' class="tree-item tree-selected" droppable="' + treeOptions.droppable + '">',
            '   <div class="tree-node">',
            '       <a class="tree-toggler tree-toggler-closed">►</a>',
            '       <span class="tree-title">' + node.label + '</span>',
            '   </div>',
            '</div>',
            ''
        ].join('\r\n');
        return html;
    }
});
```

Find a more advanced example at [examples/renderer.js](https://github.com/cheton/infinite-tree/blob/master/examples/renderer.js).

#### selectable
Since: 0.6.0

Type: `boolean` Default: <i>true</i>

Makes tree nodes selectable.

##### Example
Turn off selection of nodes.
```js
var tree = new InfiniteTree({
    el: document.querySelector('#tree'),
    selectable: false
});
```

#### shouldSelectNode
Since: 0.6.3

Type: `Function` Default: <i>null</i>

Provides a function to determine if a node can be selected or deselected. The function must return <i>true</i> or <i>false</i>. For this to work, the option `selectable` must be <i>true</i>.

##### Arguments
1. node <i>(Node)</i>: The Node object.

##### Example
```js
var tree = new InfiniteTree({
    el: document.querySelector('#tree'),
    selectable: true,
    shouldSelectNode: function(node) {
        if (!node || (node === tree.getSelectedNode())) {
            return false; // Prevent from deselecting the current node
        }
        return true;
    }
});
```