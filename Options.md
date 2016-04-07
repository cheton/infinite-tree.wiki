Below are the configuration options with their default values:
```js
{
    autoOpen: false,
    data: [],
    droppable: false,
    el: null,
    rowRenderer: defaultRowRenderer,
    selectable: true,
    shouldSelectNode: null
}
```

#### autoOpen

Type: `boolean` Default: <i>false</i>

Set to <i>true</i> to open all nodes.

```js
var tree = new InfiniteTree({
    el: document.querySelector('#tree'),
    autoOpen: true
});
```

#### data

Type: `Object` or `Array` Default: []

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

Type: `boolean` Default: <i>false</i>

Make tree nodes droppable.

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

Type: `DOMElement` Default: <i>null</i>

The DOM element for rendering a tree.

```js
var tree = new InfiniteTree({
    el: document.querySelector('#tree')
});

#### rowRenderer

Type: `Function` Default: [defaultRowRenderer](https://github.com/cheton/infinite-tree/blob/master/src/renderer.js)

A custom row renderer that returns a HTML string. An example of minimum setup is shown as below, the `aria-id` attribute is required.
```js
```js
var tree = new InfiniteTree({
    el: document.querySelector('#tree'),
    rowRenderer: function (node, treeOptions) {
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

Type: `boolean` Default: <i>true</i>

Make tree nodes selectable.

Example: Turn off selection of nodes.
```js
var tree = new InfiniteTree({
    el: document.querySelector('#tree'),
    selectable: false
});
```

#### shouldSelectNode

Type: `Function` Default: <i>null</i>

You can provide a function to determine if a node can be selected or deselected. The function must return <i>true</i> or <i>false</i>. For this to work, the option `selectable` must be <i>true</i>.

```js
var tree = new InfiniteTree({
    el: document.querySelector('#tree'),
    selectable: true,
    shouldSelectNode: function(node) {
        if (!node || (node === tree.getSelectedNode())) {
            return false; // Return false to prevent from deselection
        }
        return true;
    }
});
```