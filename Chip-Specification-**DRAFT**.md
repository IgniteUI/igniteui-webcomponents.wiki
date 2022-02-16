# Chip Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [Accessibility](#accessibility)
5. [References](#references)

### Owned by
Team Name: Design and Web Development (DnD)

Developer: Dilyana Yarabanova

Designer: Stefan Ivanov


### Requires approval from
- [ ] Simeon Simeonov | Date: 
- [ ] Stefan Ivanov | Date:

### Signed off by
- [ ] Radoslav Mirchev | Date: 
- [ ] Radoslav Karaivanov | Date: 

## Revision History

| Version | Users                              | Date              | Notes                                     |
|--------:|------------------------------------|-------------------|-------------------------------------------|
| 1       | Dilyana Yarabanova  | 15 February 2022   |       Write Chip Specification |

## <a name='overview'>1. Overview</a>

### Objectives
Chips help people enter information, make selections, filter content, or trigger actions. Chips can show multiple interactive elements together in the same area, such as a list of selectable movie times, or a series of email contacts.

There are four types of chips: assist, filter, input, and suggestion.

<img width="1026" alt="Screenshot 2022-02-15 at 8 45 50" src="https://user-images.githubusercontent.com/45598235/154024919-1807a04f-ef12-45eb-9ca0-ff05090d42a3.png">

### Acceptance criteria 

1. The chip component should help people enter information like selections, filter content, or trigger actions.
2. The chip component should be interactive.
3. The chip component should be able to contain icon, logo or image in a circular crop.
4. Input and filter chips should be able to contain a remove icon.
5. When displaying multiple chips, they should be placed inline.
6. Overflowing chips should break to the next line.
7. There should be 4 different types of chips - assist, filter, input, and suggestion.
8. The chip component should select/deselect on click.
9. The chips component should have the option to be dragged so you can reorder chips in a group.

...

## <a name='user-stories'>2. User Stories</a>

**Developer stories:**

 - Story 1: As a developer, I want to be able to provide a way for the user to enter information, make selections, filter content, or trigger actions.
 - Story 2: As a developer, I want the chip component to offer different action depending on the nature of the content it supports.
- Story 3: As a developer, I want to be able to create different types of chips so that I can use them based for different kinds of purposes.
- Story 4: As a developer, I want to be able to customize the message and the contents of the chip component such as icons and images.
- Story 5: As a developer, I want to be able to create a chip group, where just one chip can be selected as an alternative to toggle buttons, radio buttons, or single select menus. Where filter chips can be set so that selecting a single chip automatically deselects all other chips in the set.
- Story 6: As a developer, I want to be able to provide suggestions through chips.

**End-user stories:**

 - Story 1: As an end-user, I want to be able to select multiple chips to filter out my preferences.
 - Story 2: As an end-user, I want to use chips for automated actions. (add to calendar, walk there, save to.., share with..)
 - Story 3: As an end-user, I want to verify inputs by converting text into chips.
 - Story 4: As an end-user, I want to be able to reorder and move the chips.

## <a name='functionality'>3. Functionality</a>

The chip component appears in a slightly rounded container. Chip containers can be elevated or outlined depending on the background. The component should be selected/deselected on click.

<img width="492" alt="Screenshot 2022-02-15 at 11 09 03" src="https://user-images.githubusercontent.com/45598235/154116828-d97db880-8877-44cb-b60b-91eee519a030.png">
<img width="598" alt="Screenshot 2022-02-15 at 11 11 09" src="https://user-images.githubusercontent.com/45598235/154116876-dfe71062-959e-4a8b-8657-8d3bbffb25e3.png">
<img width="446" alt="Screenshot 2022-02-15 at 11 17 30" src="https://user-images.githubusercontent.com/45598235/154116915-7f3dcd36-469a-42fb-b7cb-e6f9cc74bb7b.png">
<img width="297" alt="Screenshot 2022-02-15 at 8 53 52" src="https://user-images.githubusercontent.com/45598235/154116724-980f28ba-35ad-454e-a0b5-8a51be7833b7.png">


3.4. Keyboard Navigation

|Keys|Description|
|----|-----------|
| <kbd>LEFT</kbd> |   Moves the focus to the chip on the left.  |
| <kbd>RIGHT</kbd> |   Moves the focus to the chip on the right.  |
| <kbd>SPACE</kbd> |   Toggles chip selection if it is selectable.  |
| <kbd>DELETE</kbd> |   Triggers the `remove` event for the chip component so the chip deletion can be handled manually.  |
| <kbd>SHIFT+LEFT</kbd> |   Triggers `reorder` event for the chip area, the currently focused chip should move position to the left.  |
| <kbd>SHIFT+RIGHT</kbd> |   Triggers `reorder` event for the chip area, the currently focused chip should move position to the right.  |
| <kbd>SPACE/ENTER</kbd> |   When the remove button is focused fires the `remove` output so the chip deletion can be handled manually  |


3.5. API

### Properties

|Name|Description|Type|Default value|Reflected|
|--|--|--|--|--|
| data | Stores data related to the chip. | any | - | true |
| disabled | Sets the disabled state for the chip.| boolean | false | true |
| draggable | Defines if the chip is draggable or not.| boolean | false | false |
| removable | Defines if the chip is removable or not.| boolean | false | false |
| removeIcon | A property that overrides the default icon that the chip applies to the remove button.| string | | false |
| selectable | Defines if the chip is selectable or not.| boolean | false | false |
| selectIcon | An property that overrides the default icon that the chip applies when it is selected.| string | | false |
| displayDensity | An property that sets the size of the chip component.| comfortable, cosy, compact | comfortable | false |


### Methods

|Name|Description|Parameters|
|--|--|--|
| select | Selects the chip | - |
| deselect | Deselects the chip | - |
| toggleSelection | Toggles selection of the chip | - |
| remove | Removes the chip | - |

### Events
|Name|Description|
|--|--|
| chipClick | Emits an event when the chip component is clicked. | 
| dragEnter | Emits an event when the chip component has entered the chip area | 
| keyDown | Emits an event when the chip component keyboard navigation is being used. | 
| moveEnd | Emits an event when the chip component moving ends. Returns the moved chip component. | 
| moveStart | Emits an event when the chip component moving starts. Returns the moving chip component. | 
| onDensityChanged | Emits an event when the chip component density changes | 
| remove | Emits an event when the chip component is removed. Returns the removed chip component. | 
| selectedChanged | Emits event when the chip component is selected/deselected and any related animations and transitions also end. | 
| selectedChanging | Emits event when the chip component is selected/deselected. Returns the selected chip reference |  

### Slots
|Name|Description|
|----|-----------|
| prefix | The prefix slot |
| suffix | The suffix slot |

### CSS Parts
|Name|Description|
|----|-----------|
| base | The base container |
| prefix | The prefix container |
| suffix | The suffix container |

## <a name='test-scenarios'>4. Test Scenarios</a>

**Automation**
* Scenario 1: 
* scenario 2:

## <a name='references'>5. References</a>
[Material Design 3](https://m3.material.io/components/chips/guidelines?preview=true#5dd1928c-1476-4029-bdc5-fde66fc0dcb1)

[Material Design 2](https://material.io/components/chips)