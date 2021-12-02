# Rating Specification

- [Rating Specification](#rating-specification)
    - [Owned by](#owned-by)
    - [Requires approval from](#requires-approval-from)
    - [Signed off by](#signed-off-by)
  - [Revision History](#revision-history)
  - [Overview](#overview)
    - [Acceptance criteria](#acceptance-criteria)
  - [User Stories](#user-stories)
  - [Functionality](#functionality)
    - [End-User Experience](#end-user-experience)
    - [Developer Experience](#developer-experience)
  - [API](#api)
- [igc-rating](#igc-rating)
  - [Properties](#properties)
  - [Events](#events)
    - [Methods](#methods)
    - [Slots](#slots)
    - [CSS Parts](#css-parts)
  - [Test Scenarios](#test-scenarios)
    - [Automation](#automation)
  - [Accessibility](#accessibility)

### Owned by
**Team**: Codex

**Radoslav Karaivanov**

**Stefan Ivanov**

### Requires approval from
- [ ] Diyan Dimitrov | Date:
- [ ] Design Manager: Stefan Ivanov | Date:

### Signed off by
- [ ] Product Owner: Radoslav Mirchev | Date:
- [ ] Platform Architect: Damyan Petev | Date:

## Revision History

| Version | Users               | Date        | Notes                 |
| ------: | ------------------- | ----------- | --------------------- |
|       1 | Radoslav Karaivanov | 17-Nov-2021 | First draft version   |
|       2 | Radoslav Karaivanov | 2-Dec-2021  | Updated specification |


## Overview
Rating provides insight regarding others' opinions and experiences, and can allow
the user to submit a rating of their own.


### Acceptance criteria

1. The component should be identifiable via an attribute, like name.
2. The component should represent a unit of information, like value.
3. The component should provide a way to specify the maximum value that is possible to set.
4. ? Provide min/max attributes which control the respective bounds for the possible value ?
5. The component should provide a way ot set precision modifier to enable fraction values (e.g. 4.5 of 5).
6. The component should provide a way to customize the visual representation of the elements corresponding to rated/unrated states.
7. The component should provide a way to be disabled.
8. The component should provide a way to be required.
9. The component should provide a way to add a corresponding label.
10. The component should be interacted via mouse/touch.
11. The component should be interacted via keyboard.
12. The component should be accessible.
13. The component should abide by LTR/RTL layouts.
14. The component should emit an event when its value changes.
15. The component should emit an event for the currently hovered symbol when hover is enabled.

## User Stories

**Developer stories:**

 - Story 1: As a developer, I want to define a rating component with a certain max value, so that users can choose from a controlled set of values.
 - Story 2: As a developer, I want to place rating in a form and make it required, so that I can enforce users to choose a value.
 - Story 3: As a developer, I want to have precision on the value, so that I can show aggregate values e.g. 4.5 of 5.
 - Story 4: As a developer, I want to set the rating element visual, so that I can create various rating shapes e.g. stars, emojis, etc..


**End-user stories:**

 - Story 1: As an end-user, I want to click on a rating element, so that I can provide a value e.g. have 5 stars and click on 4th one, to have the first four light up.
 - Story 2: As an end-user, I want to click a second time on the end value of the rating, so that I can clear my choice.
 - Story 3: As an end-user, I want to have a label, so that I can read the exact value of the rating.
 - ? Story 4: As an end-user, I want to hit a number on my keyboard, so that I can set that value for the rating ?.
 - Story 5: As an end-user, I want to hit the up/right or down/left arrows on my keyboard (directions are LTR), so that I can respectively increase or decrease the value.

## Functionality

### End-User Experience

The rating component should come in three sizes defined by the rating element sizes inside of it: 24x24, 36x36 and 48x48. The overall size of the component is a multiple of the element width and the max size of the rating defined in configuration. The rating component should position its rating elements on top of a background which is transparent by default.
![](https://i.ibb.co/tHkhJCb/Screenshot-2021-11-18-at-16-47-19.png)

It should be possible to set an individual value to every rating element to achieve scenarios like in the following feedback form of the App Builder
![](https://i.ibb.co/qjVYBY7/Screenshot-2021-11-18-at-16-53-15.png)

### Developer Experience
```html
<igc-rating length="10" value="3" label="Movie rating" hover></igc-rating>
```

## API

# igc-rating

Rating provides insight regarding others' opinions and experiences, and can allow
the user to submit a rating of their own.

**Mixins:** SizableMixin, EventEmitterMixin

## Properties

| Property     | Attribute    | Type                                    | Default          | Description                                                                                                                                                                 |
| ------------ | ------------ | --------------------------------------- | ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `disabled`   | `disabled`   | `boolean`                               | false            | Sets the disabled state of the component                                                                                                                                    |
| `filledIcon` | `filledIcon` | `string \| ((index: number) => string)` | "apple"          | The filled symbol/icon to use.<br />Additionally it accepts a callback function which accepts the current position<br />index so the symbol can be resolved per position.   |
| `hover`      | `hover`      | `boolean`                               | false            | Sets hover preview behavior for the component                                                                                                                               |
| `icon`       | `icon`       | `string \| ((index: number) => string)` | "dollar-circled" | The unfilled symbol/icon to use.<br />Additionally it accepts a callback function which accepts the current position<br />index so the symbol can be resolved per position. |
| `label`      | `label`      | `string`                                |                  | The label of the control.                                                                                                                                                   |
| `length`     | `length`     | `number`                                | 5                | The number of icons to render                                                                                                                                               |
| `name`       | `name`       | `string`                                |                  | The name attribute of the control                                                                                                                                           |
| `readonly`   | `readonly`   | `boolean`                               | false            | Sets the readonly state of the component                                                                                                                                    |
| `size`       | `size`       | `"small" \| "medium" \| "large"`        | "large"          | Determines the size of the component.                                                                                                                                       |
| `value`      | `value`      | `number`                                | 0                | The current value of the component                                                                                                                                          |

## Events

| Event       | Description                                                                    |
| ----------- | ------------------------------------------------------------------------------ |
| `igcChange` | Emitted when the value of the control changes.                                 |
| `igcHover`  | Emitted when hover is enabled and the user mouses over a symbol of the rating. |


### Methods
No specific methods are exposed by the component.

### Slots
No slots are exposed by the component.

### CSS Parts
| Part   | Description                                            |
| ------ | ------------------------------------------------------ |
| `base` | The main container which holds all the rating symbols. |


## Test Scenarios

### Automation

- The component is successfully initialized with default property values.
- The component is initialized successfully with passed property values.
- The component handles gracefully invalid values (negative numbers, out-of-bounds numbers).
- Fractional values are reflected properly with not fully filled icon.
- Value is properly changed via mouse click.
- ? Value is increased by one via arrow up, arrow right, space & enter keys ?.
- Value is decreased by one via arrow down and arrow left keys.
- ? Pressing a number key successfully changes the component's value when this number is inside bounds ?.
- Pressing an out-of-bounds number key doesn't change the component's value.
- Pressing the Home key changes the value to min value.
- Pressing the End key changes the value to max value.
- Changing the value via mouse and keyboard fires the `igcChange` event.
- Changing the value via the `value` property doesn't fire the `igcChange` event.
- Clicking multiple times on the end value does nothing.
- Setting the `readonly` attribute disables value changes via keyboard and mouse.
- Setting the `disabled` attribute disables value changes via keyboard and mouse & changes the component's look & feel.
- The number of icons shown is controlled by the `length` property.
- The `icon` property defines the icons with index greater than the component's value.
- The `filledIcon` property defines the icons with index less than or equal to the component's value.
- Setting the `hover` property to true enables preview behavior on mouse over.
- The `size` property successfully changes icons' sizes and spacing between them.
- The component supports setting a different icon at each position.
- The component supports changing the visual appearance of an icon on selection instead of using `filledIcon` property.
- The component is included in IgcFormComponent's _controlsWithValue list.
- The component can be required.
- The aria-labelledby, aria-valuemin, aria-valuemax and aria-valuenow aria attributes are properly initialized.

## Accessibility
* role - range/radiogroup
* [aria-labelledby](https://www.w3.org/TR/wai-aria/#aria-labelledby)
* [aria-valuemin](https://www.w3.org/TR/wai-aria/#aria-valuemin)
* [aria-valuemax](https://www.w3.org/TR/wai-aria/#aria-valuemax)
* [aria-valuenow](https://www.w3.org/TR/wai-aria/#aria-valuenow)
