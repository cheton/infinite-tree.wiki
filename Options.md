Below are the configuration options with their default values:
```js
{
    autoOpen: false,
    data: [],
    droppable: false,
    el: null,
    rowRenderer: defaultRowRenderer,
    selectable: true,
    shouldSelectNode: function() {
        return this.options.selectable;
    }
}
```

#### autoOpen

Type: `boolean` Default: `false`

Set to `true` to open all nodes.

#### data

Type: `Object` or `Array` Default: `[]`

Define a tree node structure like so:
```js
[
    { // node
        id: '<unique-node-id>', // Required
        label: 'Node Label', // Required
        children: [] // Optional
    }
]
```

#### droppable

Type: `boolean` Default: `false`

Make tree nodes droppable.

If you're not using the [defaultRowRenderer](https://github.com/cheton/infinite-tree/blob/master/src/renderer.js), you have to add the attribute `droppable="true"` for a droppable tree item element in your [rowRenderer](https://github.com/cheton/infinite-tree/wiki/Options/#rowrenderer) function, like so:
```html
<div aria-id="<node-id>" class="tree-item" droppable="true">...</div>
```

#### el

Type: `DOMElement` Default: `null`

The DOM element for rendering a tree.

#### rowRenderer

Type: `Function` Default: [defaultRowRenderer](https://github.com/cheton/infinite-tree/blob/master/src/renderer.js)

A custom row renderer that returns a HTML string. An example of minimum setup is shown as below, the `aria-id` attribute is required.
```js
function (node, treeOptions) {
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
```

Find a more advanced example at [examples/renderer.js](https://github.com/cheton/infinite-tree/blob/master/examples/renderer.js).

#### selectable

Type: `boolean` Default: `true`

Make tree nodes selectable.

#### shouldSelectNode

Type: `Function`

You can provide a function to determine if a node can be selected or deselected. The function must return `true` or `false`. For this to work, the option `selectable` must be `true`.

```js
var tree = new InfiniteTree({
    el: document.querySelector('#tree'),
    selectable: true,
    shouldSelectNode: function(node) {
        if (node && (node === tree.getSelectedNode())) {
            // Prevent from deselecting the current selected node
            return false;
        }
        return true;
    }
});
```