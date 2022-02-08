# Toggle Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [Accessibility & ARIA Support](#aria-support)
5. [References](#references)
6. [Dependencies](#dependencies)

### Owned by
**Team Name**: CodeX

**Developer Name**: Galina Edinakova

**Designer Name**:

### Requires approval from
- [ ] Peer Developer Name | Date: 
- [ ] Design Manager Name | Date: 

### Signed off by
- [ ] Radoslav Mirchev| Date: 
- [ ] Radoslav Karaivanov | Date: 

## Revision History

| Version | Users              | Date       | Notes |
|--------:|--------------------|------------|-------|
| 1       | Galina Edinakova   | 7-Sep-2021 |       |
| 2       | Galina Edinakova   | 8-Feb-2022 |       |  

## <a name='overview'>1. Overview</a>

The `igcToggle` directive marks content to be displayed on top of all other content. It should be positioned relative to a specified target DOM element or ?a virtual area defined by its coordinates.
The `IgcToggleController` bundles the creation of a toggle directive and handles global events, related to the configuration of togglable components.

## <a name='user-stories'>2. User Stories</a>

**Developer stories:**

 - As a developer, I want to specify the toggle's position relative to a target element.
 - ?As a developer, I want to display the toggle relative to a certain virtual rectangular area without having an actual target DOM element.
 - As a developer, I want to be able to pass a set of options to the directive controlling the element's position, open state and behavior based on the available space.
 - As a developer, I want to use the controller to update the toggle directive parameters.

**End-user stories:**

 - As an end-user, I want to be able to show and hide the toggle on performing an action like clicking a button.
 - As an end-user, I want to be able to position the toggle according to the available space.
 - As an end-user, I want to hide(or keep) the toggle when clicking outside of it.

## <a name='functionality'>3. Functionality</a>

### 3.1. IgcToggle directive

The directive is a function that returns a value to render. It takes 3 arguments:

| Name | Description | Type | Default value |
|--|--|--|--|
| `target`| The target element to position the popper. | `HTMLElement \| VirtualElement` ||
| `open`| The initial open state. | Boolean ||
| `options`| The options describing the positioning and behavior of the toggle. | `IToggleOptions`||

#### 3.1.1 Usage
```html
<div ${igcToggle(target, open, options)}>Toggle Content</div>
```

### 3.2. IgcToggleController API

#### 3.2.1 Properties

| Name | Description | Type | Default value | Reflected |
|--|--|--|--|--|
| `open`| Sets the open state of the toggle. | Boolean | `false` | `false` |
| `target`| The target element to position the popper. | `HTMLElement \| VirtualElement` | | `false` |
| `options`| The options describing the positioning and behavior of the toggle. | `IToggleOptions`|`false`|
| `toggleDirective`| The directive that marks the toggle. | `DirectiveResult<typeof IgcToggleDirective>`|||

#### 3.2.2 Methods
| Name | Description | Parameters |
|--|--|--|
| `documentClicked`| The document's click event handler to override in the host component. | MouseEvent |
| `handleScroll` | The document's scroll event handler to override in the host component. | Event | 

## <a name='aria-support'>4. Accessibility & ARIA Support</a>

## <a name='references'>5. References</a>

## <a name='dependencies'>6. Dependencies</a>
The `igcToggle` directive uses [Popper](https://popperjs.bootcss.com/docs/v2/) and utilizes its positioning capabilities.