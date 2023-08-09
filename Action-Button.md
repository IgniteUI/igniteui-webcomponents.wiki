# Action Button Specification

- [Action Button Specification](#action-button-specification)
  - [Owned by](#owned-by)
    - [Requires approval from](#requires-approval-from)
    - [Signed off by](#signed-off-by)
  - [Revision history](#revision-history)
  - [Overview](#overview)
    - [Acceptance criteria](#acceptance-criteria)
  - [User stories](#user-stories)
  - [Functionality](#functionality)
    - [End-user experience](#end-user-experience)
    - [Developer experience](#developer-experience)
      - [Basic initialization](#basic-initialization)
      - [Customized content](#customized-content)
      - [Initial selected state](#initial-selected-state)
      - [Event handling](#event-handling)
    - [Localization](#localization)
    - [Keyboard navigation](#keyboard-navigation)
    - [Form integration](#form-integration)
  - [API](#api)
    - [Properties and methods](#properties-and-methods)
    - [Events](#events)
    - [Slots](#slots)
    - [CSS parts](#css-parts)
  - [Test scenarios](#test-scenarios)
  - [Accessibility](#accessibility)
    - [ARIA](#aria)
    - [RTL support](#rtl-support)
  - [Assumptions and limitations](#assumptions-and-limitations)

## Owned by

Web Development Team

**Developer name**
...

**Designer name**
...

### Requires approval from

- [ ] ... | Date:
- [ ] ... | Date:

### Signed off by

- [ ] ... | Date:
- [ ] ... | Date:

## Revision history

| Version | Author              | Date       | Notes                                |
| ------: | ------------------- | ---------- | ------------------------------------ |
|       1 | Radoslav Karaivanov | 2023-08-08 | Initial version of the specification |

## Overview

An `<igc-action-button>` wraps a native button element and exposes additional **value** and **selected** properties.

### Acceptance criteria

1. The component should support different visual variants according to the guidelines
   of Material, Fluent, etc.
2. The component should support sizing either through an attribute or a CSS variable.
3. The component should support projecting user provided content.
4. The component disabled state should be controlled through an attribute and should have a visual state reflecting its disabled state.
5. The component selected state should be controlled through an attribute and should
   have a visual state reflecting its selected state.
6. The component should support setting a string value for developers to use in conjunction with its selected state, to implement application specific scenarios.
7. The component should follow the WAI-ARIA guidelines as closely as possible and be accessible with both keyboard and mouse devices.

## User stories

**Developer stories:**

As a developer I expect to be able to:

- set a **selected** attribute so that the control can be programmatically initialized or updated based on the application scenario
- set a **value** attribute so that the control can hold additional state used when an end-user interacts with the control
- set a **value** attribute so that the control can be programmatically initialized or updated.
- set a **disabled** attribute so that the control can't be interacted with by the end-user
- slot content in the exposed component slots so I can achieve customization in scenarios where additional visual indication is needed or certain design guidelines are required

**End-user stories:**

As an end-user I expect to be able to:

- have distinct **visual indication** reflecting the different states the control is in (selected, disabled, etc.)
- interact with the control with keyboard and with a pointer device

## Functionality

### End-user experience

> Design hand-off

> Integration with `<igc-button-group>` once that specification is finalized

### Developer experience

#### Basic initialization

```html
<igc-action-button>Do action</igc-action-button>
```

#### Customized content

```html
<igc-action-button value="edit-action">
  <igc-icon slot="prefix" name="edit"></igc-icon>
  Edit
</igc-action-button>
```

#### Initial selected state

```html
<igc-action-button
  aria-label="Make your text bold"
  value="format-bold-action"
  selected
>
  <igc-icon name="format_bold"></igc-icon>
</igc-action-button>
```

#### Event handling

```html
<igc-action-button
  aria-label="Make your text bold"
  value="format-bold-action"
  selected
  @click="${formatBold}"
>
  <igc-icon name="format_bold"></igc-icon>
</igc-action-button>
```

```typescript
function formatBold({ target }: MouseEvent) {
  const { selected, value } = target;
  if (selected) {
    doAction(value);
  }
  ...
}
```

> Integration with `<igc-button-group>` once that specification is finalized

### Localization

No specific points are applicable for localization.

### Keyboard navigation

No additional implementation is required.

### Form integration

The `<igc-action-button>` inherits the base button behavior. As such
it can submit and reset its associated parent form, provided the relevant **button type** attribute is set. However, by default, it **does not** participate in the form data submission with its value.

## API

### Properties and methods

```mermaid
classDiagram

EventEmitterMixin--*IgcButtonBaseComponent
SizableMixin--*IgcButtonBaseComponent
EventEmitterMixin--*IgcActionButtonComponent : Subject to change
IgcButtonBaseComponent..|>IgcActionButtonComponent : "fab" is strange in the context of group
IgcButtonBaseComponent--|>IgcButtonComponent
IgcButtonComponent--|>IgcActionButtonComponent


class SizableMixin {
  size: 'small' | 'medium' | 'large'
}

class EventEmitterMixin {
  ...
}

class IgcButtonBaseComponent {
  type: 'button' | 'reset' | 'submit'
  disabled: boolean
  ...
  focus(options?: FocusOptions): void
  blur(): void
  click(): void
}

class IgcButtonComponent {
  variant: 'flat' | 'contained' | 'outlined' | 'fab'
}

class IgcActionButtonComponent {
  +selected: boolean
  +value: string
}

```

### Events

| Event        | Description                                                             |
| ------------ | ----------------------------------------------------------------------- |
| `igcChange?` | Emitted when the `selected` property changes based on user interaction. |

| :mag: Do not expose an additional event and use the default `click` event |
| ------------------------------------------------------------------------- |

### Slots

| Name      | Description                              |
| --------- | ---------------------------------------- |
| (default) | Renders the label/content of the button. |
| `prefix`  | Renders content before the default slot. |
| `suffix`  | Renders content after the default slot.  |

| :exclamation: Since **prefix** and **suffix** are deprecated, this is subject to change |
| --------------------------------------------------------------------------------------- |

### CSS parts

| Name   | Description               |
| ------ | ------------------------- |
| base   | The native button element |
| prefix | The prefix container      |
| suffix | The suffix container      |

| :exclamation: Since **prefix** and **suffix** are deprecated, this is subject to change |
| --------------------------------------------------------------------------------------- |

## Test scenarios

**Automation**

1. The action button is correctly rendered.
2. The action button is correctly initialized with its default component state.
3. The action button passes automated WAI-ARIA tests.
4. The action button disabled state can be toggled and is correctly reflected.
5. The action button selected state can be toggled and is correctly reflected.

## Accessibility

### ARIA

- `<igc-action-button>` transfers the `aria-label` attribute to the wrapped native button element if applicable.

- `<igc-action-button>` apples the appropriate `aria-selected` attribute value
  based on its `selected` attribute.

### RTL support

The component should work in a Right-To-Left context without additional setup or configuration.

## Assumptions and limitations

None applicable.
