## 1. Overview
The **IgcButtonGroup** component aims at providing a button group functionality to developers that also allow horizontal/vertical alignment and single/multiple selection with toggling. [The IgcButtounGroup component makes use of the IgcButton.]?

### Objectives
Provide means for the developers to implement a simple button group with minimal effort.

### Acceptance criteria
The button group should have the following features out-of-the-box
1. Changing the orientation of the buttons in the button group
2. Selection
* Single - one button is selected at a time
* Multiple - multiple buttons of the group could be selected
3. Changing the size of the component
4. Changing the disabled state of the component
5. Define customized buttons in the button group
4. WAI-ARIA compatibility

## 2. User Stories 
### Developer stories:
As a developer, I want to add a button group to my application that supports:
1. Story 1: As a developer, I want to be able to easily define any number of buttons grouped in a toolbar.
2. Story 2: As a developer, I want to be able to easily change the button group orientation.
3. Story 3: As a developer, I want to be able to enable/disable the selection of multiple buttons in the group
4. Story 4: As a developer, I want to be able to ensure accessibility e.g. via proper aria roles in different cases.
5. Story 5: As a developer, I want to be able to mark the button group as disabled, so it is ignored in user interaction.
6. Story 6: As a developer, I want to be able to add customized buttons to the button group.
7. Story 7: As a developer, I want to be able to change the button group size.

### End-user stories:
1. Story 1: As an end-user, I want to have buttons in the same context grouped together to minimize the used area and inform the users that the actions of the buttons refer to a single logical area.
2. Story 2: As an end-user, I want to have button groups that support:
* Dropdown
* Horizontal/vertical alignment
* Toggling
* Single/Multiple selection
* large/medium/small size

## 3. Functionality
The users must be able to click on buttons from the group, select multiple buttons, and toggle on/off buttons. The component comes with a Material design out of the box.

The IgcbuttonGroup is a native ng2 component that could have any number of buttons and supports:
* igc-icon
* igc-ripple 
* CSS styling (Material by default)
* text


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

### `IgcButtonGroupComponent` Properties

|Name|Description|Type|Default value|Reflected|
|--|--|--|--|--|
| multiSelection | Enables selecting multiple buttons. | `boolean` | `false` | `true` |
| disabled | Determines whether the button group is disabled. | `boolean` | `false` | `true` |
| size | The size of the button. | `small \| medium \| large` | `large` | `true` |
| alignment | Set the button group alignment. | `horizontal\| vertical` | `horizontal` | `true` |
| values | Set the buttons in the button group | `IgcButtonComponent[]` | 'N/A' | `false` |
| selectedButtons | Gets the selected button/buttons. | `IgcButtonComponent[]` | 'N/A' | `false` |

### Methods

|Name|Description|Return type|Parameters|
|--|--|--|--|
| selectButton | Selects a button by its index.  | `void` | `index: number` |
| deselectButton | Deselects a button by its index.  | `void` | `index: number` |


### Events
|Name|Description|Cancelable|Parameters|
|--|--|--|--|
| igcSelected | Emitted when a button is selected. |  |  |
| igcDeselected| Emitted when a button is deselected. |  |  |

### Slots
|Name|Description|
|--|--|


### CSS Parts
|Name|Description|
|--|--|

## 4. Test Scenarios
* Should initialize button group with default values
* Should initialize button group with passed values
* Should be able to select only one button of a group when the selection is `single`
* Should not be able to select a disabled button through the UI
* Should be able to select multiple buttons at the same time when the selection is `multiple`
* Should support tab navigation

## 5. ARIA support
* `Roles`: 
 * role="button" https://www.w3.org/TR/wai-aria/#button
