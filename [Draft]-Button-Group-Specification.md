# Button group specification

## Overview

The `igc-button-group` groups a series of buttons together, exposing
features such as layout and selection. The component makes use of both
`igc-button` and `igc-toggle-button`, though selection works only with
the `igc-toggle-button`.

## Acceptance criteria

The **igc-button-group** must support the following features out-of-the-box.

1. Support for slotting of user provided content (`igc-toggle-button` components, text, etc.) inside it.
2. Support for horizontal and vertical layout orientation
   for the slotted buttons inside it.
3. Support for controlling the type of selection; single (default) and multiple.
4. Support for setting and managing selection state, both declaratively (attribute) and through API (property).
5. Support for setting the disabled state of all projected buttons under the component.
6. Support sizing through a CSS variable.
   | ⚠️ R.K.: Discuss whether the group should control the sizing of its children or they can override it |
   | ---- |
7. Follows the WAI-ARIA guidelines as closely as possible.

## User stories

**Developer stories:**

As a developer I expect to be able to:

- create a button group with slotted buttons
- control the **layout and orientation** of elements projected into the group
- set a **disabled** attribute so that the control and its children can't be modified or interacted with
- control the **selection** behavior (single/multiple)
- set/get the current **selection** either through an attribute on the button group
  or through attribute(s) on its children

**End-user stories:**

As an end-user I expect to be able to:

- have distinct **visual indication** reflecting the different states the control is in (selected, disabled, etc.)
- interact with the control with keyboard and with a pointer device

## Functionality

The end-users must be able to select button(s) from the group, through pointer device and keyboard, based on the selection mode of the component.
The **igc-button-group** comes fully styled in accordance with the currently
active theme.

### End-user experience

> Design hand-off

### Developer experience

While any element may be slotted inside the **igc-button-group**, only
**igc-button** and **igc-toggle-buttons** provide the additional functionality one would expect. As an assumption, the selection behavior works with projected
**igc-toggle-button**s.

The button group reacts when a child button has its **selected** attribute changed, reflecting the new selection state. It **does not** emit an event in that
case.

#### Default initialization

```html
<igc-button-group>
  <igc-toggle-button value="left">Left</igc-toggle-button>
  <igc-toggle-button value="center">Center</igc-toggle-button>
  <igc-toggle-button value="right">Right</igc-toggle-button>
</igc-button-group>
```

#### Vertical orientation

```html
<igc-button-group alignment="vertical">
  <igc-toggle-button value="left">Left</igc-toggle-button>
  <igc-toggle-button value="center">Center</igc-toggle-button>
  <igc-toggle-button value="right">Right</igc-toggle-button>
</igc-button-group>
```

#### Initialization with multiple selection enabled

```html
<igc-button-group multiple>
  <igc-toggle-button value="left">Left</igc-toggle-button>
  <igc-toggle-button value="center">Center</igc-toggle-button>
  <igc-toggle-button value="right">Right</igc-toggle-button>
</igc-button-group>
```

#### Initial selection through child

```html
<igc-button-group>
  <igc-toggle-button value="left" selected>Left</igc-toggle-button>
  <igc-toggle-button value="center">Center</igc-toggle-button>
  <igc-toggle-button value="right">Right</igc-toggle-button>
</igc-button-group>
```

#### Initial selection through attribute

```html
<igc-button-group selection='["left"]'>
  <igc-toggle-button value="left">Left</igc-toggle-button>
  <igc-toggle-button value="center">Center</igc-toggle-button>
  <igc-toggle-button value="right">Right</igc-toggle-button>
</igc-button-group>
```

### Localization

No specific points are applicable for localization.

### Keyboard navigation

No additional implementation is required.

| ⚠️ R.K.: One can say keyboard navigation may follow the behavior of a radio group (roving tabindex). Personally, I am against implementing it as such. |
| ------------------------------------------------------------------------------------------------------------------------------------------------------ |

## API

### Properties

| Property    | Attribute   | Reflected | Type                         | Default        | Description                                                 |
| ----------- | ----------- | --------- | ---------------------------- | -------------- | ----------------------------------------------------------- |
| `multiple`  | `multiple`  | Yes       | `boolean`                    | `false`        | Enables selection of multiple buttons                       |
| `disabled`  | `disabled`  | Yes       | `boolean`                    | `false`        | Disables all buttons inside the group                       |
| `alignment` | `alignment` | Yes       | `"horizontal" \| "vertical"` | `"horizontal"` | Sets the orientation of the buttons in the group            |
| `selection` | `selection` | No        | `string[]`                   | `[]`           | Gets/Sets the currently selected buttons (their **values**) |

### Events

| Name                  | Description                                                                                        | Cancelable | Parameters                         |
| --------------------- | -------------------------------------------------------------------------------------------------- | ---------- | ---------------------------------- |
| `igcChange/igcSelect` | Emitted when the selection state of the underlying buttons is changed through **user interaction** | No         | The current selection of the group |

| ⚠️ R.K.: The event is emitted when a user interacts with `igc-toggle-button`s only |
| ---------------------------------------------------------------------------------- |

### Slots

| Name | Description |
| ---- | ----------- |

### CSS parts

| Name | Description |
| ---- | ----------- |

## Test scenarios

- should initialize a button group
- should initialize a button group with initial selection state through attribute (single/multiple)
- should initialize a button group with initial selection state through children selection attribute (single/multiple)
- should be able to update selection state through group's selection property
- should be able to update selection state through the selected property of its children
- should be able to select only a single button through UI when selection is single
- should be able to select multiple buttons through UI when selection is multiple
- should not be able to interact through UI when the group is disabled
- event is correctly emitted on user interaction
- passes automated WAI-ARIA tests

## Accessibility

### ARIA

In order for assistive technologies (such as screen readers) to convey that a series of buttons is grouped, the **igc-button-group** should have by default its role set to **group**.

### RTL

The component should work in a Right-To-Left context without additional setup or configuration.

## Assumptions and limitations

The component assumes it will have only **igc-button** and/or **igc-toggle-button** elements as its children. Slotting anything else is possible but is ignored by the component when managing state and behavior.

As such setting a **disabled** state will affect only those elements.
Furthermore, **selection** works **ONLY** with **igc-toggle-button**.
