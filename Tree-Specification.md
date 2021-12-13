# Tree Specification

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)

    3.1 [End-user Expereince](#end-user-xp)

    3.2 [Developer Experience](#dev-xp)

    3.3 [Globalization/Localization](#globalization)

    3.4 [Keyboard Navigation](#keyboard)

4. [Test Scenarios](#test-scenarios)
5. [Accessibility](#accessibility)
6. [Assumptions and Limitations](#assumptions-and-limitations)
7. [References](#references)

### Owned by
**Team Name**: Astrea

**Developer Name**: Martin Evtimov, Monika Kirkova

**Designer Name**:

### Requires approval from
- [ ] Peer Developer Name | Date:
- [ ] Design Manager Name | Date:

### Signed off by
- [ ] Radoslav Mirchev| Date:
- [ ] Radoslav Karaivanov | Date:

## Revision History

| Version | Users                              | Date              | Notes                                     |
|--------:|------------------------------------|-------------------|-------------------------------------------|
| 1       |                                    |                   |                                           |

## <a name='overview'>1. Overview</a>
The `<igc-tree>` allows users to represent hierarchical data in a tree-view structure, maintaining parent-child relationships, as well as to define static tree-view structure without a corresponding data model.

```html
<igc-tree>
    <igc-tree-node *ngFor="let node of data" [data]="node" [expanded]="isNodeExpanded(node)" [selected]="isNodeSelected(node)">
        {{ node.text }}
        <img [src]="node.image" alt="node.imageAlt" />
        <igc-tree-node *ngFor="let child of node.children" [data]="child" [expanded]="isNodeExpanded(child)" [selected]="isNodeSelected(child)">
            {{ child.text }}
            <igc-tree-node *ngFor="let leafChild of child.children" [data]="leafChild" [expanded]="isNodeExpanded(leafChild)" [selected]="isNodeSelected(leafChild)">
                <a igxTreeNodeLink href="{{leafChild.location}}" target="_blank">{{ leafChild.text }}</a>
            </igc-tree-node>
        </igc-tree-node>
    </igc-tree-node>
</igc-tree>
```

### Objectives
The `<igc-tree>` should primarily be used as a navigational component when visualizing a nested data structure. The control is **not** data-bound and takes a declarative approach, giving users more control over what is being rendered.

### Acceptance criteria

The tree should have the following features out-of-the-box

1. Rendering nested nodes in a hierarchical fashion, maintaining a parent-child relationship
2. Expanding and collapsing node, so all crucial information can be clearly visible at all times
3. Disabled nodes which do not support any user interaction (e.g. permission-based tree view)
4. Active nodes - a note marked as "active" is highlighted w/ a specific style (e.g. the current location on a site map)
5. Selection
    - 5.1. None - no selection through user input. API selection manipulation is still possible
    - 5.2. BiState - each node has a checkbox through which it can be selected via user input. Each node has two states - selected or not. Supports multiple selection.
    - 5.3. Cascading - selecting a node selects its child nodes. Partially selected collections mark the resp. nodes as indeterminate.
6. Keyboard navigation, supporting all of the previously mention features
7. Accessibility features - all nodes should have proper aria roles and be fully readable and traversable via screen readers

## <a name='user-stories'>2. User Stories</a>
**Developer stories:**

- Story 1: As a developer, I want to be able to easily create a tree view declaring the node hierarchy.
- Story 2: As a developer, I want to have full control over a node's content, as well as its child nodes (declarative approach).
- Story 3: As a developer, I want to have an easy way to find a node inside of the control with out-of-the-box API.
- Story 4: As a developer, I want to expand/collapse one or more nodes programmatically.
- Story 5: As a developer, I want to enable/disable the selection of a single node.
- Story 6: As a developer, I want to enable/disable the selection of multiple nodes.
- Story 7: As a developer, I want to enable/disable cascading selection of nodes so that selecting a node, selects all nodes in the tree below it as well and the state of each node reflects the cumulative one of its children.
- Story 8: As a developer, I want to set a node's selection state programmatically.
- Story 9: As a developer, I want to set a node's selection state programmatically, even when selection through user interaction is disabled.
- Story 10: As a developer, I want to be able to perform custom handling on user interaction - node selection, expansion/collapsing.
- Story 11: As a developer, I expect that manipulating the data source would update the visualized tree accordingly.
- Story 12: As a developer, I want to be able to load data on demand to expedite initial load times.
- Story 13: As a developer, I want to be able to ensure accessibility e.g. via proper `aria` roles in different cases.
- Story 14: As a developer, I want to be able to mark nodes as disabled, so they are ignored in user interaction.
- Story 15: As a developer, I want to mark a node as the tree's active node, styling it in a pre-defined way and marking it as a point of interest to the users.
- Story 16: As a developer, I want to be able to distinguish when the active node changes through user interaction.
- Story 17: As a developer, I want to be able to bind a node's expansion state to a data model and ensure consistency between the two.
- Story 18: As a developer, I want to be able to bind a node's selection state to a data model and ensure consistency between the two.
- Story 19: As a developer, I want to be able to template the expand/collapse indicators for the tree.
- Story 20: As a developer, I want to be able to specify how many expanded sibling nodes there can be (`singleBranchExpand` input).

**End-user stories:**

The tree should allow me, as an end-user, to understand the relationships between the various nodes and use it to navigate the hierarchy of content.

- Story 1: As an end-user, I want to have the nodes organized in a clear hierarchy, so that I can understand their relationship with one another.
- Story 2: As an end-user, I want to have the nodes organized in a clear hierarchy, so that I can easily expand/collapse them and select the node I am looking for.
- Story 3: As an end-user, I want to be able to expand/collapse nodes, so that I can create a state with the most viable information for me on my screen.
- Story 4: As an end-user, I want to have a clear indication of the selected (active) node, so that I have a better understanding of the information I'm looking at on the rest of my screen.

![](https://i.ibb.co/TPKWNmF/Active.png)


- Story 5: As an end-user, I want to have a clear indication if some/all/none of the child nodes of a given node are selected, so that I have a clear understanding of the current selection of nodes.
- Story 6: As an end-user, I want to select a single node, so that I navigate to the content it offers.
- Story 7: As an end-user, I want to select multiple nodes, so that I can perform an operation on all of them at once.

![](https://i.ibb.co/JHDK5cn/Multiple-Selection-of-Bottom-Two.png)


- Story 8: As an end-user, I want to have a cascading selection of a parent node implicitly selecting all of its children, grandchildren, etc., so that I can perform an operation on all of them at once.

![](https://i.ibb.co/ZhDY38G/Cascading-Selection-of-Papa-Johnes.png)


- Story 9: As an end-user, I want to be able to quickly expand/collapse/select a node with a mouse and keyboard, so that I have a variety of convenient ways to interact with the hierarchy.
- Story 10: As an end-user, I want to have a clear visual indication when a node is loading its information/children, so that I have expectancy in scenarios with remote data/load on demand.

![](https://i.ibb.co/kJFgF6G/Load-on-Demand.png)


## <a name='functionality'>3. Functionality</a>

> **Describe behavior, design, look and feel of the implemented feature. Always include visual mock-up**

<a name='end-user-xp'>3.1. End-User Experience</a> 

The `IgcTreeComponent` should support the three display sizes available for other components - `'small'`, `'medium'` and `'large'`(default). They come with distinct node heights and padding.

![](https://i.ibb.co/dLw4x6x/tree-dd.png)

** All use cases and variants above are also available for [hand-off](https://share.goabstract.com/6c6e6d3f-ead5-445e-b43e-75699027f324)

<a name='dev-xp'>3.2. Developer Experience</a>

#### Simple tree iterating data:

Developers are able to declare the tree and its nodes by specifying the node hierarchy and iterating through a data set:
```html
<!-- Standard example -->
<igc-tree>
    <igc-tree-node *ngFor="let node of data" [data]="node" [expanded]="isNodeExpaded(node)" [selected]="isNodeSelected(node)">
        {{ node.text }}
	<img [src]="node.image" [alt]="node.imageAlt" />
	<igc-tree-node *ngFor="let child of node.children" [data]="child" [expanded]="isNodeExpaded(child)" [selected]="isNodeSelected(child)">
	    {{ child.text }}
	</igc-tree-node>
    </igc-tree-node>
</igc-tree>
```

#### Simple tree w/ links

When a node should render a link, add `disableTab` to the `<igc-tree-node>` tag. This will make sure the proper `aria` `role` is assigned to the node's `DOM` elements.
```html
<igc-tree>
    <igc-tree-node *ngFor="let node of data" [data]="node" [expanded]="isNodeExpaded(node)" [selected]="isNodeSelected(node)">
        {{ node.text }}
	<img [src]="node.image" [alt]="node.imageAlt" />
	<igc-tree-node *ngFor="let child of node.children" [data]="child" [disableTab]="true">
	    <a [href]="child.url" target="_blank">{{ child.text }}</a>
	</igc-tree-node>
    </igc-tree-node>
</igc-tree>
```

#### Two-way data binding node states

Nodes can be bound to a data model so that their `expanded` and `selected` states are reflected in the data.
```html
<igc-tree (nodeSelection)="handleSelectionEvent($event)">
    <igc-tree-node *ngFor="let node of data" [data]="node" [(expanded)]="node.expanded" [(selected)]="node.selected">
        {{ node.text }}
	<img [src]="node.image" [alt]="node.imageAlt" />
	<igc-tree-node *ngFor="let child of node.children" [data]="child">
	    <a [href]="child.url" target="_blank">{{ child.text }}</a>
	</igc-tree-node>
    </igc-tree-node>
</igc-tree>
```

#### Tree w/ hardcoded nodes

To render a tree you do not necessarily need a data set - developers can create individual nodes w/o binding them to data:
```html
<!-- Simple example with hardcoded nodes -->
<igc-tree>
    <igc-tree-node [expanded]="true" [selected]="false">
        I am a parent node 1
	<img [src]="hard_coded_src.webb" alt="Alt Text" />
		
	<igc-tree-node [expanded]="true" [selected]="false">
	    I am a child node 1	    
	</igc-tree-node>
    </igc-tree-node>
	
    <igc-tree-node [expanded]="false" [selected]="false">
        I am a parent node 2
	<img src="hard_coded_src.webb" alt="Alt Text" />
		
	<igc-tree-node [expanded]="false" [selected]="false">
	    I am a child node 1
	</igc-tree-node>
    </igc-tree-node>
</igx-tree>
```

#### Finding nodes
When finding nodes, you can pass a custom comparer function in order to find the data
```html
<igc-tree>
    <igc-tree-node *ngFor="let node of data" [data]="node" [expanded]="isNodeExpaded(node)" [selected]="isNodeSelected(node)">
        {{ node.text }}
	<img [src]="node.image" [alt]="node.imageAlt" />
	<igc-tree-node *ngFor="let child of node.children" [data]="child" [expanded]="isNodeExpaded(child)" [selected]="isNodeSelected(child)">
            {{ child.text }}
	</igc-tree-node>
    </igc-tree-node>
</igc-tree>
```

```typescript
export class MyTreeViewComponent {
  public data: { [key: string]: any, valueKey: string } = MY_DATA;
  @ViewChild(IgcTreeComponent, { read: IgcTreeComponent })
  public tree;

  findNode(valueKey: string) {
    const comparer: (nodeData: any, node: IgcTreeNodeComponent) => boolean =
      (data: any, node: IgcTreeNodeComponent) => node.data.valueKey === data;
    const matchNodes: IgcTreeNode<{ [key: string]: any, valueKey: string }>[] = this.tree.findNodes(valueKey, comparer);
  }
}
```

<a name='globalization'>3.3. Globalization/Localization</a>

> **Describe any special localization requirements such as the number of localizable strings, regional formats**

Resource stings for the following:

1. Default expand/collapse icon template label when **collapsed** - `ITreeResourceStrings.igc_expand` (Default (EN): `"Expand"`)
2. Default expand/collapse icon template label when **expanded** - `ITreeResourceStrings.igc_collapse` (Default (EN): `"Collapse"`)

<a name='keyboard'>3.4. Keyboard Navigation</a>

The keyboard can be used to navigate through all nodes in the tree.
The control distinguishes two states - `focused` and `active`.
The focused node is where all events are fired and from where navigation will begin/continue. Focused nodes are marked with a distinct style.
The active node, in most cases, is the last node on which user interaction took place. Active nodes also have a distinct style. Active nodes can be used to better accent a node in that tree that indicates the app's current state (e.g. a current route in the app when using a tree as a navigation component).

In most cases, moving the focused node also moves the active node.

When navigating to nodes that are outside of view, if the tree (`igc-tree` tag) has a scrollbar, scrolls the focused node into view.
If the target node is outside of view AND if the tree (`igc-tree` tag) has a scrollbar, scrolls the focused node into view.
When initializing the tree and a node is marked as active, if that node is outside of view AND if the tree (`igc-tree` tag) has a scrollbar, scrolls the activated node into view.

_FIRST and LAST node refers to the respective visible node WITHOUT expanding/collapsing any existing node._

_Disabled nodes are not counted as visible nodes for the purpose of keyboard navigation._

|Keys          |Description| Activates Node |
|---------------|-----------|-----------|
| ARROW DOWN    | Moves to the next visible node. Does nothing if on the LAST node. | true |
|  CTRL + ARROW DOWN  | Performs the same as ARROW DOWN. | false |
|  ARROW UP     | Moves to the previous visible node. Does nothing if on the FIRST node. | true |
|  CTRL + ARROW UP  | Performs the same as ARROW UP. | false |
|     TAB       | Navigate to the next focusable element on the page, outside of the tree.* | false |
| SHIFT + TAB   | Navigate to the previous focusable element on the page, outside of the tree.* | false |
|   HOME        | Navigates to the FIRST node. | true |
|   END         | Navigates to the LAST node. | true |
| ARROW RIGHT   | On an **expanded** parent node, navigate to the first child of the node. If on a **collapsed** parent node, expand it. | true |
| ARROW LEFT    | On an **expanded** parent node, collapses it. If on a child node, moves to its parent node. | true |
|   SPACE       | Toggles selection of the current node. Marks the node as active. | true |
|      *        | Expand the node and all sibling nodes on the same level w/ children | true |
| CLICK | Focuses the node | true |

When selection is enabled, end-user selection of nodes is **only allowed through the displayed checkbox**. Since both selection types allow multiple selection, the following mouse + keyboard interaction is available:

| Combination        |Description| Activates Node |
|---------------|-----------|-----------|
| SHIFT + CLICK / SPACE | when multiple selection is enabled, toggles selection of all nodes between the active one and the one clicked while holding SHIFT. | true |

## <a name='API'>3.5 API</a>

### `IgcTreeComponent`

#### Accessors

**Get**

   | Name           | Description                                             | Type                |
   |----------------|---------------------------------------------------------|---------------------|
   | rootNodes      | Returns all of the tree's nodes that are on root level  | `IgcTreeNodeComponent[]` |


#### Properties

   | Name           | Description   | Type  | Default value | Reflected |
   |----------------|---------------|-------| --------------|-----------|
   | selection      | The selection state of the tree. | `"None"` \| `"BiState"` \| `"Cascading"` |`"None"`|`true`|
   | singleBranchExpand | Whether a single or multiple of a parent's child nodes can be expanded. | `boolean` |`false`|`true`|
   | expandIndicator | Get\Set a reference to a custom template that should be used for rendering the expand/collapse indicators of nodes. | `TemplateRef<any>` |||
   | size | Get\Set the size of the tree. Affects all child nodes | `small \| medium \| large` |`large` | `true` |

#### Methods
   | Name           | Description               | Parameters             | Returns |
   |-----------------|----------------------------|-------------------------|--------|
   | findNodes     | Returns an array of nodes which match the specified data. `[data]` input should be specified in order to find nodes. A custom comparer function can be specified for custom search (e.g. by a specific value key). Returns `null` if **no** nodes match | `data: T\|, comparer?: (data: T, node: IgcTreeNodeComponent<T>) => boolean` | `IgcTreeNodeComponent<T>[]` \| `null` | 
   | deselectAll | Deselects all nodes. If a nodes array is passed, deselects only the specified nodes. **Does not** emit `nodeSelection` event. | `nodes?: IgcTreeNodeComponent[]` | `void` |
   | collapseAll |  Collapses the specified nodes. If no nodes passed, collapses **all parent nodes**. | `nodes?: IgcTreeNodeComponent[]` | `void` |
   | expandAll   | Sets the specified nodes as expanded. If no nodes passed, expands **all parent nodes**. | `nodes?: IgcTreeNodeComponent[]` | `void` |
 
#### Events

   | Name           | Description                                                             | Cancelable | Arguments |
   |----------------|-------------------------------------------------------------------------|------------|------------|
   | nodeSelection  | Emitted when item selection is changing, before the selection completes | true       | `{ owner: IgcTreeComponent, newSelection: IgcTreeNodeComponent<any>[], oldSelection: IgcTreeNodeComponent<any>[], added: IgcTreeNodeComponent<any>[], removed: IgcTreeNodeComponent<any>[], cancel: true }` |
   | nodeCollapsed  | Emitted when node is collapsed.  | false      | `{ node: IgcTreeNodeComponent<any>, owner: IgcTreeComponent }` |
   | nodeCollapsing | Emitted when node is collapsing, when `node.expanded` is set to transition from `true` to `false`. | true  | `{ node: IgcTreeNodeComponent<any>, owner: IgcTreeComponent, cancel: boolean }` |
   | nodeExpanded   | Emitted when node is expanded.    | false      | `{ node: IgcTreeNodeComponent<any>, owner: IgcTreeComponent }` |
   | nodeExpanding  | Emitted when node expanding animation starts, when `node.expanded` is set to transition from `false` to `true`. | true  | `node: IgcTreeNodeComponent<any>, owner: IgcTreeComponent, cancel: boolean }` |
   | activeNodeChanged | Emitted when the tree's `active` node changes | false | `IgcTreeNodeComponent<any>` |
   | onSizeChanged | Emitted when the display size of the tree is changed | false | `{ oldSize: Size, newSize: Size }` |

### `IgcTreeNodeComponent<T>`

#### Accessors

**Get**

  | Name           | Description                                                                  | Type               |
  |-----------------|-------------------------------------------------------------------------------|---------------------|
  | parentNode      | The parent node of the current node (if any)                                  | `IgcTreeNodeComponent<any>`  |
  | path            | The full path to the node, starting from the top-most ancestor                | `IgcTreeNodeComponent<any>[]` |
  | level           | The "depth" of the node. If root node - 0, if a child of parent  - `parent.level` + 1 | `number`    |
  | tree            | A reference to the tree the node is a part of                                 | `IgcTreecomponent`           |
  | children        | A collection of child nodes. `null` if node does not have children            |  `IgcTreeNodeComponent<any>[]` \| `null`  |

#### Properties

   | Name            | Description                                                                   | Type                |Default value|Reflected|
   |-----------------|-------------------------------------------------------------------------------|---------------------|-------------|---------|
   | disabled        | Get/Set whether the node is disabled. Disabled nodes are ignore for user interactions. | `boolean` |`false`|`true`|
   | expanded        | The node expansion state. | `boolean` \| `null` |`false`|`true`|
   | selected        | The node selection state.| `boolean` |`false`|`true`|
   | data            | The data entry that the node is visualizing. Required for searching through nodes.  | `T` |||
   | active          | Marks the node as the tree's active node | `boolean` |`false`|`true`|
   | disableTab     | Get/Set whether the node is tabbable. If the property is set to `true` the node cannot be focused. | `boolean` |`false`|`true`|
   | resourceStrings | An accessor for the current resource strings used for the node | `ITreeResourceStrings` |||
   | loading         | Specifies whether the node is loading data. Loading nodes do not render children. To be used for load-on-demand scenarios | `boolean` |`false`|`true`|


#### Methods

   | Name            | Description          | Parameters | Returns |
   |-----------------|----------------------|------------|---------|
   | expand | Expands the node | None | `void` |
   | collapse | Collapses the node | None | `void` |
   | toggle | Toggles node expansion state | None | `void` |\

#### Events

   | Name            | Description                                          | Cancelable | Parameters |
   |-----------------|------------------------------------------------------|------------|------------|
   | expandedChange  | Emitted when the node's `expanded` property changes  |   false    | `boolean` |
   | selectedChange  | Emitted when the node's `selected` property changes  |   false    | `boolean` |

## <a name='test-scenarios'>4. Test Scenarios</a>
**Automation**
### Basic
  - Should render tree w/ nodes
  - Should only render nodes inside of tree (no other elements)
  - Should support multiple levels of nesting (igc-tree-node under igc-tree-node)
  - Should calculate nodes' `path` and `level` correctly, depending on data hierarchy
  - Should not render collapsed node's children
  - Should not render expand indicator if node has no children
  - Should not render expand indicator if node is loading
  - Should not render children if node is loading
  - Should not render default select indicator if selection mode is `'None'`
  - Should render default indicator for expansion properly depending on node state
  - Should render default select marker properly depending on node state
  - Should accept template for expansion indicator
  - Should render nodes correctly depending on `size` settings
  - Should support searching for node children w/ `tree.findNodes(data: any)`, returning `null` if no nodes match criteria
  - Should support searching for node children w/ `tree.findNodes(data: any, comparer?: () => boolean)` w/ custom comparer

### Expand/Collapse
  - Should collapse nodes when user interacts w/ indicator and `node.expanded === false`
  - Should expand nodes when user interacts w/ indicator and `node.expanded === true`
  - Should emit `ing` and `ed` events when node state is toggled
  - Should collapse all child nodes when collapsing a node
  - Should collapse sibling nodes when `singleBranchExpand === true`
  - Should collapse nodes when `node.expanded` is set to `false`
  - Should expand nodes when `node.expanded` is set to `true`
  - Should expand nodes when `node.expand()` is called
  - Should collapse nodes when `node.collapse()` is called
  - Should toggle node state when `node.toggle()` is called
  - Should emit node's `expandedChange` when `node.expanded` changes
  - Should support two-way binding for `node.expanded`

### Selection
  - Should be able to change selection type to all 3 options ('None' (default), 'BiState', 'Cascading')
  - Should deselect all selected nodes w/ `tree.deselectNodes()`
  - Should deselect only specified nodes w/ `tree.deselectNodes(node: IgcTreeNodeComponent<any>[])`

#### None
   - Should allow setting nodes as selected through API when `tree.selection === 'None'`
   - Should not render indicators when `tree.selection === 'None'`

#### BiState
  - Should select/deselect node by click on checkbox
  - Should emit `nodeSelection` event w/ correct args when a node is selected / deselected
  - Should support multiple selection (e.g. newly selected nodes do not empty selected collection)
  - Should emit node's `selectedChange` event when `node.selected` changes
  - Should support two-way binding for `node.selected`

#### Cascading
  - Selecting a node should select its children
  - Selecting all children of a parent should mark the parent as selected. All direct and non-direct parents should be affected correctly.
  - Deselecting all children of a parent should mark the parent as deselected. All direct and non-direct parents should be affected correctly.
  - Selecting a single child should mark the parent as indeterminate. All direct and non-direct parents should be affected correctly.
  - Selecting the last non-selected child should mark the parent as selected and NOT indeterminate. All direct and non-direct parents should be affected correctly.
  - Set nested child, that has its own children, as initially selected. Verify that direct and indirect parents have correct states.
  - Partially selected parents should have the default indicator rendered as `indeterminate`

##### Tri-state Navigation
  - When selecting a range of records using Shift + click key selection of parent should select all its children even if they are not in the selected range.
  - In case that that there are already selected nodes in the tree, click on parent node, that is not selected, should select only the newly clicked node and its children and deselect the rest.
  - In case that that there are already selected nodes in the tree, click on parent node that is not selected should add the node and its children to the selected rows collection even if child nodes are not in the selected range.


### Keyboard Navigation

#### Basic
   - Should focus and activate the first node on `Home` key press
   - Should focus and activate the last visible node on `End` key press
   - Should not navigate when a node has no parent and node is collapsed on `Arrow Left` key press 
   - Should navigate to the parent node of a node w/ `expanded === true` on `Arrow Left` key press, moving focus and active 
   - Should collapse expanded nodes on `Arrow Left` key press 
   - Should not navigate when a node has no children on `Arrow Right` key press 
   - Should navigate to the first child of an expanded on `Arrow Right` key press, moving focus and active 
   - Should expand collapsed node w/ children on `Arrow Right` key press 
   - Should focus and activate the next visible node on `Arrow Down` key press
   - Should only focus the next visible node on `Arrow Down + Ctrl` key press
   - Should focus and activate the previous visible node on `Arrow Up` key press
   - Should only focus the previous visible node on `Arrow Up + Ctrl` key press
   - Should expand all sibling nodes of the focused node on asterisk (`*`) key press
   - Should active the focused node on `Enter` key press
   - Should not prevent event's default behavior on `Enter` key press
   - Should perform nothing when `tree.selection === 'None'` on `Space` key press
   - Should select node when `tree.selection !== 'None'` on `Space` key press, moving active
   - Should select node range when `tree.selection !== 'None'` on `Space + Shift` keys press, moving active
   - Should emit `tree.activeNodeChange` when the active node changes
   - Should scroll to `active` node if the tree has scrollbar and node is out of view

#### Disabled node tests
   - Should render disabled nodes as not reachable for tab navigation (`tabIndex` should `-1`)
   - Should not count disabled nodes as traversable nodes for keyboard navigation purposes
   - If a node is expanded and all its children are disabled the focus and activation should not be moved from the node on `Arrow Right` key press
   - If a node is expanded and has enabled children the focus and activation should be moved to the first enabled child on `Arrow Right` key press
   - Pressing Arrow Up/Down should move the focus and activation to the previous/next enabled and visible node (if there is any) (skipping disabled)
   - Pressing Asterisk on a focused node should expand only the enabled and expandable nodes in the same group

## <a name='accessibility'>5. Accessibility</a>

> **ARIA Support**
[Tree Aria example](https://www.w3.org/TR/wai-aria-practices/examples/treeview/treeview-2/treeview-2a.html)

An `igc-tree` will have `role="tree"`. `aria-labelledby` should be manually added if there is a label/ heading associated w/ the tree.

An `igc-tree-node`'s child will be held in a container w/ `role="group"`.

An `igc-tree-node` will have `role="treeitem"` if its `disableTab` property is **not** enabled.
If it is enabled, the `role="treeitem"` will go on the child element.

A node's expanded state will be properly reflected in the node's `aria-expanded` attribute.
> **RTL Support**

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>7. References</a>
- https://www.infragistics.com/products/ignite-ui-angular/angular/components/tree


