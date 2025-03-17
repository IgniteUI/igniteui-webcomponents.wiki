# Tooltip specification

- [Tooltip specification](#tooltip-specification)
  - [Owned By](#owned-by)
    - [Requires approval from](#requires-approval-from)
    - [Signed off by](#signed-off-by)
    - [Revision history](#revision-history)
  - [Overview](#overview)
    - [Acceptance criteria](#acceptance-criteria)
  - [User stories](#user-stories)
    - [End-user stories](#end-user-stories)
    - [Developer stories](#developer-stories)
  - [Functionality](#functionality)
    - [End-user experience](#end-user-experience)
    - [Behaviors](#behaviors)
    - [Localization](#localization)
    - [Keyboard interactions](#keyboard-interactions)
  - [API](#api)
    - [IgcTooltipComponent](#igctooltipcomponent)
      - [Properties](#properties)
      - [Methods](#methods)
      - [Events](#events)
      - [Slots](#slots)
      - [CSS Shadow Parts](#css-shadow-parts)
    - [IgcTooltipTargetComponent](#igctooltiptargetcomponent)
      - [Properties](#properties-1)
      - [Methods](#methods-1)
      - [Events](#events-1)
      - [Slots](#slots-1)
      - [CSS Shadow Parts](#css-shadow-parts-1)
  - [Test scenarios](#test-scenarios)
    - [Automation](#automation)
      - [Rendering and initialization](#rendering-and-initialization)
      - [Attributes and properties](#attributes-and-properties)
      - [Behaviors](#behaviors-1)
  - [Accessibility](#accessibility)
    - [ARIA](#aria)
      - [IgcTooltipComponent intrinsic ARIA properties](#igctooltipcomponent-intrinsic-aria-properties)
      - [IgcTooltipTargetComponent intrinsic ARIA properties](#igctooltiptargetcomponent-intrinsic-aria-properties)
      - [References](#references)
    - [RTL](#rtl)
  - [Assumptions and limitations](#assumptions-and-limitations)

## Owned By

**Team Name**: Astrea + Design and Web Development

**Developer name**: Riva Ivanova, Arkan Ahmedov

**Designer name**:

### Requires approval from

- [ ] Radoslav Karaivanov | Date:
- [ ] Svilen Dimchevski | Date:

### Signed off by

- [ ] Radoslav Mirchev | Date:
- [ ] Damyan Petev | Date:

### Revision history

| Version | Author       | Date       | Notes                                |
| ------: | ------------ | ---------- | ------------------------------------ |
| -       | Riva Ivanova | 2025-03-17 | Initial draft - user stories and API |

## Overview

The `igc-tooltip` and `igc-tooltip-target` components provide us with a way to display a tooltip for a specific element.
A tooltip is a popup that displays information related to an element when the element receives keyboard focus or the mouse hovers over it. It typically appears after a small delay and disappears when `Escape` is pressed or on mouse leave.

### Acceptance criteria

The `igc-tooltip` must:

- support user-provided slotted content.
- be WAI-ARIA compliant.

The `igc-tooltip-target` must:

- mark the child (?) element as one that has a tooltip.
- expose a way to show/hide the tooltip manually.
- be WAI-ARIA compliant.

## User stories

### End-user stories

As an end-user, I expect to be able to:

- display a tooltip for an element when hovering with the mouse or focusing with the <kbd>Tab</kbd> key.
- hide the tooltip of an element when no longer hovering it with the mouse.
- interact with the content of the tooltip.

### Developer stories

As a developer, I expect to be able to:

- display a tooltip for a specific element when hovered with the mouse or focused with the <kbd>Tab</kbd> key.
- hide the tooltip of a specific element when no longer interacting with it.
- manually show/hide the tooltip for a specific element without interacting with it, for example, hovering the element.
- specify the delay time of a tooltip before it is shown.
- specify the delay time of a tooltip before it is hidden.
- specify the position at which the tooltip should be displayed. (?)
- use a default template for the content of the tooltip with the ability to style it.
- provide a custom template for the content of the tooltip.
- enable/disable the tooltip from showing/hiding.

## Functionality

### End-user experience

> Design Hand-off

### Behaviors

TODO

### Localization

No specific implementation is needed.

### Keyboard interactions

| Key               | Behavior               |
| ----------------- | ---------------------- |
| <kbd>Escape</kbd> | Dismisses the tooltip. |

## API

### IgcTooltipComponent

#### Properties

| Property | Attribute  | Reflected | Type                    | Default    | Description                                                                                                                                                                                                                                                                                                        |
| -------- | ---------- | --------- | ----------------------- | ---------- | ---------------------------------------------------------------------------- |
| context (?) | context     | No        | -                       | -          | Specifies the context of the tooltip. (Used to store and access any tooltip-related data)                                                                                                                                                                                                                                |

#### Methods

| Name   | Type signature                                                              | Description                                                                                       |
| ------ | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |

#### Events

| Name            | Cancellable | Description                                                                                              |
| --------------- | ----------- | -------------------------------------------------------------------------------------------------------- |

#### Slots

| Name            | Description                           |
| --------------- | ------------------------------------- |
| default         | Default slot for the tooltip content. |

```html
<igc-tooltip id="customTooltip">
    <span>Custom Tooltip Content Here</span>
</igc-tooltip>

<igc-tooltip-target tooltip="customTooltip">
    <igc-button>
        Process transaction
    </igc-button>
</igc-tooltip-target>
```

#### CSS Shadow Parts

| Part       | Description                                                                                    |
| ---------- | ---------------------------------------------------------------------------------------------- |


### IgcTooltipTargetComponent

#### Properties

| Property          | Attribute          | Reflected | Type                            | Default | Description                                                                        |
| ----------------- | ------------------ | --------- | ------------------------------- | ------- | ------------------------------------------------------------------------------------- |
| `showDelay`       | `show-delay`       | No        | `number`                        | 500     | Specifies the number of milliseconds that should pass before showing the tooltip.  |
| `hideDelay`       | `hide-delay`       | No        | 'number'                        | 500     | Specifies the number of milliseconds that should pass before hiding the tooltip.      |
| `tooltipDisabled` | `tooltip-disabled` | No        | `boolean`                       | false   | Specifies if the tooltip should not show when interacting with its target.    |
| `tooltipHidden`   | -                  | No        | `boolean`                       | false   | Indicates if the tooltip is currently hidden.             
| `tooltip`         | `tooltip`          | No        | `string \| IgcTooltipComponent` | -       | Allows specifying a plain text or the `igc-tooltip` as tooltip content.         

#### Methods

| Name            | Type signature  | Description                                                                     |
| --------------- | --------------- | ------------------------------------------------------------------------------- |
| `showTooltip`   | `(): void`      | Shows the tooltip after the amount of ms specified by the `showDelay` property. |
| `hideTooltip`   | `(): void`      | Hides the tooltip after the amount of ms specified by the `hideDelay` property. |

#### Events

| Name                 | Description                                    | Cancelable | Parameters                                                                              |
| -------------------- | ------------------------------------------ | ---------- | --------------------------------------------------------------------- |
| `igcTooltipShowing`  | Emitted when the tooltip starts showing.   | `true`     | `{ target: IgcTooltipTargetComponent, tooltip: IgcTooltipComponent }` |
| `igcTooltipHiding`   | Emitted when the tooltip starts hiding.    | `true`     | `{ target: IgcTooltipTargetComponent, tooltip: IgcTooltipComponent }` |

#### Slots

| Name    | Description                          |
| ------- | ------------------------------------ |
| default | Default slot for the target element. |

```html
<igc-tooltip-target tooltip="Text tooltip!">
    <igc-button>
        Process transaction
    </igc-button>
</igc-tooltip-target>
```

## Test scenarios

### Automation

#### Rendering and initialization

TODO

#### Attributes and properties

TODO

#### Behaviors

TODO

## Accessibility

### ARIA

#### IgcTooltipComponent intrinsic ARIA properties

**role**: tooltip

---

#### IgcTooltipTargetComponent intrinsic ARIA properties

**aria-describedby**: the tooltip `id`

---


#### References

https://www.w3.org/WAI/ARIA/apg/patterns/tooltip/

### RTL

The component should work in a Right-To-Left context without additional setup or configuration.

## Assumptions and limitations

None applicable.
