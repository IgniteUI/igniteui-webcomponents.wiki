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
<igx-tree>
    <igx-tree-node *ngFor="let node of data" [data]="node" [expanded]="isNodeExpanded(node)" [selected]="isNodeSelected(node)">
        {{ node.text }}
        <img [src]="node.image" alt="node.imageAlt" />
        <igx-tree-node *ngFor="let child of node.children" [data]="child" [expanded]="isNodeExpanded(child)" [selected]="isNodeSelected(child)">
            {{ child.text }}
            <igx-tree-node *ngFor="let leafChild of child.children" [data]="leafChild" [expanded]="isNodeExpanded(leafChild)" [selected]="isNodeSelected(leafChild)">
                <a igxTreeNodeLink href="{{leafChild.location}}" target="_blank">{{ leafChild.text }}</a>
            </igx-tree-node>
        </igx-tree-node>
    </igx-tree-node>
</igx-tree>
```