# Tile Manager (Tile Layout?) Specification [Draft]

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [Test Scenarios](#test-scenarios)
5. [Accessibility](#accessibility)
6. [Assumptions and Limitations](#assumptions-and-limitations)
7. [References](#references)

### Owned by
**Team Name**: CodeX

**Developer Name**: Maria Tsvyatkova

**Designer Name**

### Requires approval from
- [ ] Peer Developer Name | Date: 
- [ ] Design Manager Name | Date: 

### Signed off by
- [ ] Radoslav Mirchev | Date: 
- [ ] Radoslav Karaivanov | Date: 

## Revision History

| Version | Users                              | Date              | Notes                                     |
|--------:|------------------------------------|-------------------|-------------------------------------------|
| 1       | Maria Tsvyatkova  | 19-Sep-2024 | Initial draft |

## <a name='overview'>1. Overview</a>

The `igc-tile-manager` component enables the display of content in tiles, offering users the flexibility to rearrange and resize them in the way that best suits their needs.

### Objectives

The Tile Manager provides a base tile layout behavior, managing the placement of tiles in the minimized, maximized, and normal states. The tiles can be sized independently of each other and used to form complex layouts. End users can reorder tiles by dragging and dropping. The control also manages the state of each tile, ensuring that the interactions between tiles in different states are synchronized.


### Acceptance criteria 

1. The Tile Manager should allow maximizing a single tile.
2. The Tile Manager should allow tile resizing by dragging the tile's edges.
3. The Tile Manager component should allow scrolling when there are multiple tiles which does not fit in view.
4. The Tile Manager should allow rearranging of tiles by dragging and dropping a tile.
5. The Tile Manager should support tile's header customization.
6. The Tile Manager should allow serialization of the tile layout so that it can be saved and loaded.
7. The Tile Manager should emit events on closing, dragging, dropping and changing the state of a tile.

## <a name='user-stories'>2. User Stories</a>

**Developer stories:**

 - Story 1: As a developer, I want to define N number of tiles, so that I can display many different types of information in a single layout.
 - Story 2: As a developer, I want to place different components in each tile, so that I can have unique content.
 - Story 3: As a developer, I want to control the tile state with a property, so that I can place a tile in a maximized state by default.
 - Story 4: As a developer, I want to have an event which is emitted when a tile changes its state, so that I can add custom logic to react to the change in state.
 - Story 5: As a developer, I want to have an event which is emitted when a tile is dragged, so that I can provide a custom code to highlight the currently targeted tile.
 - Story 6: As a developer, I want to have an event which is emitted when a tile is dropped, so that I can validate its drop location.
 - Story 7: As a developer, I want to have an event which is emitted when a tile is about to close, so that I can notify the end user.
 - ?Story 8: As a developer, I want to configure the panel to use either a Slide or Swap transition when tiles are reordered via drag and drop, so that I can control the user experience of my application. (Should we support both transitions)
 - Story 9: As a developer, I want to reset the tile ordering to its original order, so that I can reset the tile view to its original state.
 - ?Story 10: As a developer I want to define different content each tile should show based on its current state, so that I can define different content for tiles in minimized, maximized and normal states. (Do we need both minimized and minimized-expanded states?)
 - Story 11: As a developer, I want to be able to save the layout of an end-user’s customizations so that I can reload it when the app starts again.
 - Story 12: As a developer, I want to define the size and position of the maximized tile and minimized tiles list, so that I can control the position of tiles in the panel.
 - Story 13: As a developer, I want to restrict the end user from closing a specific tile or from closing any tile, so that I can ensure the most important information is always visible.
 - Story 14: As a developer, I want to provide different content for the different states of a tile, so that I can define different layouts and styles for tiles in minimized, maximized and normal states.
 - Story 15: As a developer, I want to provide a custom style for the tile drag preview, so that I can provide a customized view of a tile while being dragged.
 - Story 16: As a developer, I want to customize the buttons which are closing a tile and changing its state, so that I can provide a better UI for my application.
 - Story 17: As a developer, I want to customize the tile header, so that I can add buttons/menus based on my application logic.

**End-user stories:**

 - Story 1: As an end-user, I want to easily designate one tile as maximized, so that I can view its full content.
 - Story 2: As an end-user, I want to reorder tiles via drag and drop, so that I can place the information in the order I desire.
 - Story 3: As an end-user, I want to see a preview of a new tile position before dropping, so that I can understand the impact of placing the tile.
 - ?Story 4: As an end-user, I want to be able to drill into a minimized tile without making it the maximized tile, so that I can see tile's content without changing the currently maximized tile. (This is applicable if we have both minimized and minimized-expanded states)
 - Story 5: As an end-user, I want to be able to resize a tile by dragging its sides and corners, so that I can have a better view of its content.
 - Story 6: As an end-user, I want to be able to scroll, so that I can navigate to tiles which are not currently in view.
 - Story 7: As an end-user, I want to be able to close a tile, so that I can remove a tile which I do not need.

## <a name='functionality'>3. Functionality</a>

> **Describe behavior, design, look and feel of the implemented feature. Always include visual mock-up**


3.1. End-User Experience 
> ** Integration scenarios or functionality with other features/components [prototype](www.example.com)
> ** End-to-end user experience[prototype](www.example.com)
> ** Prepared design files for styling e.g. interplay with features and light/dark variants [design hand-off](www.example.com)

3.2. Developer Experience 

3.3. Globalization/Localization 

> **Describe any special localization requirements such as the number of localizable strings, regional formats**

3.4. Keyboard Navigation

|Keys|Description|
|----|-----------|
|    |           |

3.5. API

### Options

|Name|Description|Type|Default value|Valid values|
|--|--|--|--|--|
|  |  |  |  |  |

### Methods

|Name|Description|Return type|Parameters|
|--|--|--|--|
|  |  |  |  |

### Events
|Name|Description|Cancelable|Parameters|
|--|--|--|--|
|  |  |  |  |

## <a name='test-scenarios'>4. Test Scenarios</a>

**Automation**
* Scenario 1:
* scenario 2:

## <a name='accessibility'>5. Accessibility</a>

> **ARIA Support**

> **RTL Support**

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>7. References</a>
> **Specify all referenced external sources**
