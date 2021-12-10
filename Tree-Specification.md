# Tree Specification

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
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
The `<igc-tree>` should primarily be used as a navigational component when visualizing a nested data structure. The control is **not** data bound and takes a declarative approach, giving users more control over what is being rendered.

### Acceptance criteria

The tree should have the following features out-of-the-box

1. Rendering nested nodes in a hierarchical fashion, maintaining a parent-child relationship
2. Expanding and collapsing node, so all crucial information can be clearly visible at all times
3. Disabled nodes which do not support any user interaction (e.g. permission based tree view)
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
- Story 14: As a developer, I want to be able to mark nodes as disabled, so they are ignore in user interaction.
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


- Story 8: As an end-user, I want to have a cascading selection of a parent node implicitly selecting all of its children, grandchildren etc., so that I can perform an operation on all of them at once.

![](https://i.ibb.co/ZhDY38G/Cascading-Selection-of-Papa-Johnes.png)


- Story 9: As an end-user, I want to be able to quickly expand/collapse/select a node with mouse and keyboard, so that I have a variety of convenient ways to interact with the hierarchy.
- Story 10: As an end-user, I want to have a clear visual indication when a node is loading its information/children, so that I have expectancy in scenarios with remote data/load on demand.

![](https://i.ibb.co/kJFgF6G/Load-on-Demand.png)


## <a name='functionality'>3. Functionality</a>

> **Describe behavior, design, look and feel of the implemented feature. Always include visual mock-up**


3.1. End-User Experience

The `IgxTreeComponent` should support the three display sizes available for other components - `'small'`, `'medium'` and `'large'`(default). They come with distinct node heights and padding.

![](https://i.ibb.co/dLw4x6x/tree-dd.png)

** All use cases and variants above are also available for [hand-off](https://share.goabstract.com/6c6e6d3f-ead5-445e-b43e-75699027f324)

3.2. Developer Experience

#### Simple tree iterating data:

Developers are able to declare the tree and its nodes by specifying the node hierarchy and iterating through a data set:
```html
<!-- Standard example -->
<igx-tree>
    <igx-tree-node *ngFor="let node of data" [data]="node" [expanded]="isNodeExpaded(node)" [selected]="isNodeSelected(node)">
        {{ node.text }}
	<img [src]="node.image" [alt]="node.imageAlt" />
	<igx-tree-node *ngFor="let child of node.children" [data]="child" [expanded]="isNodeExpaded(child)" [selected]="isNodeSelected(child)">
	    {{ child.text }}
	</igx-tree-node>
    </igx-tree-node>
</igx-tree>
```

#### Simple tree w/ links

When a node should render a link, add `disabledTab` to the `<igc-tree-node>` tag. This will make sure the proper `aria` `role` is assigned to the node's `DOM` elements.
```html
<igx-tree>
    <igx-tree-node *ngFor="let node of data" [data]="node" [expanded]="isNodeExpaded(node)" [selected]="isNodeSelected(node)">
        {{ node.text }}
	<img [src]="node.image" [alt]="node.imageAlt" />
	<igx-tree-node *ngFor="let child of node.children" [data]="child">
	    <a [href]="child.url" target="_blank">{{ child.text }}</a>
	</igx-tree-node>
    </igx-tree-node>
</igx-tree>
```

#### Two-way data binding node states

Nodes can be bound to a data model so that their `expanded` and `selected` states are reflected in the data.
```html
<igx-tree (nodeSelection)="handleSelectionEvent($event)">
    <igx-tree-node *ngFor="let node of data" [data]="node" [(expanded)]="node.expanded" [(selected)]="node.selected">
        {{ node.text }}
	<img [src]="node.image" [alt]="node.imageAlt" />
	<igx-tree-node *ngFor="let child of node.children" [data]="child">
	    <a [href]="child.url" target="_blank">{{ child.text }}</a>
	</igx-tree-node>
    </igx-tree-node>
</igx-tree>
```

#### Tree w/ hardcoded nodes

To render a tree you do not necessarily need a data set - developers can create individual nodes w/o binding them to data:
```html
<!-- Simple example with hardcoded nodes -->
<igx-tree>
    <igx-tree-node [expanded]="true" [selected]="false">
        I am a parent node 1
	<img [src]="hard_coded_src.webb" alt="Alt Text" />
		
	<igx-tree-node [expanded]="true" [selected]="false">
	    I am a child node 1
	    <igx-tree-node>
	        <a igxTreeNodeLink href="https://google.com" target="_blank">
		    I am a child node of the child
		</a>
	    </igx-tree-node>
	</igx-tree-node>
    </igx-tree-node>
	
    <igx-tree-node [expanded]="false" [selected]="false">
        I am a parent node 2
	<img src="hard_coded_src.webb" alt="Alt Text" />
		
	<igx-tree-node [expanded]="false" [selected]="false">
	    I am a child node 1
	</igx-tree-node>
    </igx-tree-node>

    <igx-tree-node [expanded]="false" [selected]="false">
        I am a parent node 3
	<img src="hard_coded_src.webb" alt="Alt Text" />
		
	<igx-tree-node [expanded]="false" [selected]="false">
	    I am a child node 1
	</igx-tree-node>
    </igx-tree-node>

    <igx-tree-node [expanded]="false" [selected]="false" [disabled]="true">
        This area is under construction.
    </igx-tree-node>
</igx-tree>
```


#### Finding nodes
When finding nodes, you can pass a custom comparer function in order to find the data
```html
<igx-tree>
	<igx-tree-node *ngFor="let node of data" [data]="node" [expanded]="isNodeExpaded(node)" [selected]="isNodeSelected(node)">
		{{ node.text }}
		<img [src]="node.image" [alt]="node.imageAlt" />
		<igx-tree-node *ngFor="let child of node.children" [data]="child" [expanded]="isNodeExpaded(child)" [selected]="isNodeSelected(child)">
      {{ child.text }}
		</igx-tree-node>
	</igx-tree-node>
</igx-tree>
```

```typescript
export class MyTreeViewComponent {
  public data: { [key: string]: any, valueKey: string } = MY_DATA;
  @ViewChild(IgxTreeComponent, { read: IgxTreeComponent })
  public tree;

  findNode(valueKey: string) {
    const comparer: (nodeData: any, node: IgxTreeNodeComponent) => boolean =
      (data: any, node: IgxTreeNodeComponent) => node.data.valueKey === data;
    const matchNodes: IgxTreeNode<{ [key: string]: any, valueKey: string }>[] = this.tree.findNodes(valueKey, comparer);
  }
}
```

<a name='globalization'>3.3. Globalization/Localization</a>

> **Describe any special localization requirements such as the number of localizable strings, regional formats**

Resource stings for the following:

1. Default expand/collapse icon template label when **collapsed** - `ITreeResourceStrings.igx_expand` (Default (EN): `"Expand"`)
2. Default expand/collapse icon template label when **expanded** - `ITreeResourceStrings.igx_collapse` (Default (EN): `"Collapse"`)

<a name='keyboard'>3.4. Keyboard Navigation</a>

The keyboard can be used to navigate through all nodes in the tree.
The control distinguishes two states - `focused` and `active`.
The focused node is where all events are fired and from where navigation will begin/continue. Focused nodes are marked with a distinct style.
The active node, in most cases, is the last node on which user interaction took place. Active nodes also have a distinct style. Active nodes can be used to better accent a node in that tree that indicates the app's current state (e.g. a current route in the app when using a tree as a navigation component).

In most cases, moving the focused node also moves the active node.

When navigating to nodes that are outside of view, if the tree (`igx-tree` tag) has a scrollbar, scrolls the focused node into view.
When finishing state transition animations (expand/collapse), if the target node is outside of view AND if the tree (`igx-tree` tag) has a scrollbar, scrolls the focused node into view.
When initializing the tree and a node is marked as active, if that node is outside of view AND if the tree (`igx-tree` tag) has a scrollbar, scrolls the activated node into view.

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
| ARROW RIGHT   | On an **expanded** parent node, navigates to the first child of the node. If on a **collapsed** parent node, expands it. | true |
| ARROW LEFT    | On an **expanded** parent node, collapses it. If on a child node, moves to its parent node. | true |
|   SPACE       | Toggles selection of the current node. Marks the node as active. | true |
|      *        | Expand the node and all sibling nodes on the same level  w/ children | true |
| CLICK | Focuses the node | true |

When selection is enabled, end-user selection of nodes is **only allowed through the displayed checkbox**. Since both selection types allow multiple selection, the following mouse + keyboard interaction is available:

| Combination        |Description| Activates Node |
|---------------|-----------|-----------|
| SHIFT + CLICK / SPACE | when multiple selection is enabled, toggles selection of all nodes between the active one and the one clicked while holding SHIFT. | true |

## <a name='API'>3.5 API</a> 

### IgxTreeComponent

#### Accessors

**Get**

   | Name           | Description                                                                  | Type               |
   |----------------|------------------------------------------------------------------------------|---------------------|
   | rootNodes      | Returns all of the tree's nodes that are on root level                       | `IgxTreeNodeComponent[]`           |


#### Properties

   | Name           | Description                                                                  | Type                                   |
   |----------------|------------------------------------------------------------------------------|----------------------------------------|
   | selection      | The selection state of the tree                                              | `"None"` \| `"BiState"` \| `"Cascading"` |
   | animationSettings | The setting for the animation when opening / closing a node               |  `{ openAnimation: AnimationMetadata, closeAnimation: AnimationMetadata }`                 |
   | singleBranchExpand | Whether a single or multiple of a parent's child nodes can be expanded. Default is `false` | `boolean` |
   | expandIndicator | Get\Set a reference to a custom template that should be used for rendering the expand/collapse indicators of nodes. | `TemplateRef<any>` |
   | displayDensity  | Get\Set the display density of the tree. Affects all child nodes | `DisplayDensity` |

#### Methods
   | Name           | Description               | Parameters             | Returns |
   |-----------------|----------------------------|-------------------------|--------|
   | findNodes     | Returns an array of nodes which match the specified data. `[data]` input should be specified in order to find nodes. A custom comparer function can be specified for custom search (e.g. by a specific value key). Returns `null` if **no** nodes match | `data: T\|, comparer?: (data: T, node: IgxTreeNodeComponent<T>) => boolean` | `IgxTreeNodeComponent<T>[]` \| `null` | 
   | deselectAll | Deselects all nodes. If a nodes array is passed, deselects only the specified nodes. **Does not** emit `nodeSelection` event. | `nodes?: IgxTreeNodeComponent[]` | `void` |
   | collapseAll |  Collapses the specified nodes. If no nodes passed, collapses **all parent nodes**. | `nodes?: IgxTreeNodeComponent[]` | `void` |
   | expandAll   | Sets the specified nodes as expanded. If no nodes passed, expands **all parent nodes**. | `nodes?: IgxTreeNodeComponent[]` | `void` |
 
#### Events

   | Name           | Description                                                             | Cancelable | Arguments |
   |----------------|-------------------------------------------------------------------------|------------|------------|
   | nodeSelection  | Emitted when item selection is changing, before the selection completes | true       | `{ owner: IgxTreeComponent, newSelection: IgxTreeNodeComponent<any>[], oldSelection: IgxTreeNodeComponent<any>[], added: IgxTreeNodeComponent<any>[], removed: IgxTreeNodeComponent<any>[], cancel: true }` |
   | nodeCollapsed  | Emitted when node collapsing animation finishes and node is collapsed.  | false      | `{ node: IgxTreeNodeComponent<any>, owner: IgxTreeComponent }` |
   | nodeCollapsing | Emitted when node collapsing animation starts, when `node.expanded` is set to transition from `true` to `false`. | true  | `{ node: IgxTreeNodeComponent<any>, owner: IgxTreeComponent, cancel: boolean }` |
   | nodeExpanded   | Emitted when node expanding animation finishes and node is expanded.    | false      | `{ node: IgxTreeNodeComponent<any>, owner: IgxTreeComponent }` |
   | nodeExpanding  | Emitted when node expanding animation starts, when `node.expanded` is set to transition from `false` to `true`. | true  | `node: IgxTreeNodeComponent<any>, owner: IgxTreeComponent, cancel: boolean }` |
   | activeNodeChanged | Emitted when the tree's `active` node changes | false | `IgxTreeNodeComponent<any>` |
   | onDensityChanged | Emitted when the display density of the tree is changed | false | `{ oldDensity: DisplayDensity, newDensity: DisplayDensity }` |

### IgxTreeNodeComponent<T>

#### Accessors

**Get**

  | Name           | Description                                                                  | Type               |
  |-----------------|-------------------------------------------------------------------------------|---------------------|
  | parentNode      | The parent node of the current node (if any)                                  | `IgxTreeNodeComponent<any>`  |
  | path            | The full path to the node, starting from the top-most ancestor                | `IgxTreeNodeComponent<any>[]` |
  | level           | The "depth" of the node. If root node - 0, if a child of parent  - `parent.level` + 1 | `number`    |
  | tree            | A reference to the tree the node is a part of                                 | `IgxTreecomponent`           |
  | children        | A collection of child nodes. `null` if node does not have children            |  `IgxTreeNodeComponent<any>[]` \| `null`  |

#### Properties

   | Name            | Description                                                                   | Type                |
   |-----------------|-------------------------------------------------------------------------------|---------------------|
   | disabled        | Get/Set whether the node is disabled. Disabled nodes are ignore for user interactions. | `boolean` |
   | expanded        | The node expansion state. Does not trigger animation.                         | `boolean` \| `null` |
   | selected        | The node selection state.                                                     | `boolean`           |
   | data            | The data entry that the node is visualizing. Required for searching through nodes.       | `T`               |
   | active          | Marks the node as the tree's active node | `boolean` |
   | resourceStrings | An accessor for the current resource strings used for the node | `ITreeResourceStrings` |
   | loading         | Specifies whether the node is loading data. Loading nodes do not render children. To be used for load-on-demand scenarios | `boolean` |


#### Methods

   | Name            | Description                                                                   | Parameters | Returns |
   |-----------------|-------------------------------------------------------------------------------|------------|---------|
   | expand | Expands the node, triggering animations                                                    | None | `void` |
   | collapse | Collapses the node, triggering animations                                | None | `void` |
   | toggle| Toggles node expansion state, triggering animations       | None    | `void` |\

#### Events

   | Name            | Description                                                                   | Cancelable | Parameters |
   |-----------------|-------------------------------------------------------------------------------|------------|---------|
   | expandedChange  | Emitted when the node's `expanded` property changes                           |   false    | `boolean` |
   | selectedChange  | Emitted when the node's `selected` property changes                           |   false    | `boolean` |


