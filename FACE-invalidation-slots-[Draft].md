# Improve web components validation story

- [Improve web components validation story](#improve-web-components-validation-story)
  - [Owned by](#owned-by)
    - [Requires approval from](#requires-approval-from)
    - [Signed off by](#signed-off-by)
    - [Revision history](#revision-history)
  - [Overview](#overview)
  - [Acceptance criteria](#acceptance-criteria)
  - [User stories](#user-stories)
    - [Developer stories](#developer-stories)
    - [User stories](#user-stories-1)
  - [Functionality](#functionality)
    - [Overview](#overview-1)
    - [Examples](#examples)
      - [No slotted errors and no slotted description (helper text).](#no-slotted-errors-and-no-slotted-description-helper-text)
      - [Description (helper text) with no slotted errors](#description-helper-text-with-no-slotted-errors)
      - [Description (helper text) and errors](#description-helper-text-and-errors)
      - [Multiple error slots](#multiple-error-slots)
      - [Multiple error slots with required](#multiple-error-slots-with-required)
      - [Custom error slot](#custom-error-slot)
  - [Validation mapping table](#validation-mapping-table)

## Owned by

**Team name**: Web Tools

**Developer name** Radoslav Karaivanov

### Requires approval from

- [ ] Damyan Petev
- [ ] Svilen Dimchevski

### Signed off by

- [ ] -
- [ ] -

### Revision history

| Version | Author              | Date       | Notes         |
| ------: | ------------------- | ---------- | ------------- |
|   Draft | Radoslav Karaivanov | 2024-06-20 | Initial draft |

## Overview

This document defines a mechanism for declarative rendering of error messages based on the validation state of a given
form-associated component.

## Acceptance criteria

- Provide a **declarative way** for users of the product to define and customize validation messages based
  on the set validation constraints.
- Give a distinct slot for each category of validation errors state for granular control.
- Automatically replace any slotted helper text with slotted error message(s) if the host component in in invalid state.
  Once the host is valid switch back to showing the helper-text. This **does not trigger** if there are no slotted error messages.
- Integrate the behavior in the established validation pipeline for form-associated components of the library
  so that it works with user interaction, form submit and form reset patterns.
- Use the exposed behavior to render any server-side validation errors.
- Integrate the behavior with the default look and feel of the product while giving opportunities for customization of presentation.
- Try to make it as accessible as possible by default and without additional configuration from the user.

## User stories

### Developer stories

As a developer I expect to be able to:

- slot different error messages based on the active invalid flags of a given component in order to guide end-users
  and prevent the submission of invalid data.
- do that **declaratively**
- have both description (helper-text) and error slotted content in the same component. While the component
  is in invalid state, I expect the end-user to see the current error context message(s). Once the component is in
  a valid state I expect the description to be shown.

### User stories

As an end-user of the product I expect to be able to:

- have a visual indication that a certain form input has failed validity constraints.
- be given information on why a certain form input has failed validation and what is expected as an input/interaction
  from me to make it valid and submit the form.

## Functionality
### End-user experience

> [Design Handoff](https://www.figma.com/design/IZce3C3yRofmIqPzq634uQ/Input-Group%2C-Checkbox%2C-Radio%3A-validation-proposal?node-id=2043-3&t=ElJNOFWTJAATtnKc-0])

### Overview

The feature is implemented by a new internal component **igc-validator**(name is subject to change).
Integrating this component in an existing form-associated component of the library is usually done by
calling the static `create()` method of the validator component in the rendering pipeline of the host component.

For example:

```ts
export class IgcSomeFormComponent {
  ...

  protected override render() {
    return html`
      ...
      ${IgcValidatorComponent.create(this)}
      ...
    `;
  }
}
```

The call signature of the `create()` is:

```ts
IgcValidatorComponent.create(
  host: LitElement & FormAssociatedElementInterface,
  hasHelperText: boolean = true
): TemplateResult
```

The **IgcValidatorComponent** automatically manages reacting to host invalid state(s) and the rendering of any
slotted error messages based on those states and available validators of the host component.

In addition, the **IgcValidatorComponent** will also create a **helper-text** slot, which is currently present on the majority
of form-associated components in the library. When there are both a slotted helper text and error messages, the **IgcValidatorComponent**
automatically replaces the helper text with the current set of error messages when the host component is in invalid state. Once
the component is back into valid state, the validator component will switch to showing the helper text again.

> [!NOTE]
> This behavior does not trigger when there are no slotted error messages.

---

Developers can choose which and how many error messages they want to present to the end-user by using the appropriate slots
for each category of error.

Note, that error slots will be rendered only if the host component is in invalid state
and the appropriate validation constraint is applied. For example a message slotted into a **value-missing** slot inside an **igc-input**
will not show unless the **igc-input** has the **required** attribute present and is in invalid state.

Refer to the default [mapping](#validation-mapping-table) between validation error states and the matching error slots.

### Examples

The following code samples show an igc-input with different configuration of error message slots and validators applied.

#### No slotted errors and no slotted description (helper text).

```html
<igc-input label="Input" required></igc-input>
```

Nothing extra is rendered as nothing is slotted in the input component regardless of valid/invalid states.

#### Description (helper text) with no slotted errors

```html
<igc-input label="Input" required>
  <p slot="helper-text">...</p>
</igc-input>
```

When the input is invalid state, the description is still being shown as there are no slotted error messages.

#### Description (helper text) and errors

```html
<igc-input label="Input" required>
  <p slot="helper-text">...</p>
  <p slot="value-missing">This field is required</p>
</igc-input>
```

When the input is in invalid state, the description is replaced with the content of the associated error slot.
Once the component passes the validation constrain the description is shown again.

#### Multiple error slots

```html
<igc-input label="Input" type="email" minlength="8">
  <p slot="type-mismatch">A valid email address is required</p>
  <p slot="too-short">The provided email address is too short</p>
</igc-input>
```

#### Multiple error slots with required

```html
<igc-input label="Input" type="email" minlength="8" required>
  <p slot="value-missing">This field is required</p>
  <p slot="type-mismatch">A valid email address is required</p>
  <p slot="too-short">The provided email address is too short</p>
</igc-input>
```

Following the standard browser behavior, when a **valueMissing** is set in the validity state of the component,
all other states, except **customError** are "discarded". Thus only the **value-missing** slot would be shown until
the **valueMissing** validation is satisfied.

#### Custom error slot

```html
<igc-input label="Input" type="email" minlength="8" required>
  <p slot="custom-error">...</p>
  <p slot="value-missing">This field is required</p>
  <p slot="type-mismatch">A valid email address is required</p>
  <p slot="too-short">The provided email address is too short</p>
</igc-input>
```

Again, following the standard browser behavior, when a **customError** is set (by calling `setCustomValidity(message)`),
the state and the slot will persist until the developer calls `setCustomValidity('')`.

## Validation mapping table

The following table summarizes the mapping of validity state keys to slot names which will render any error message
when the associated key is present in the component validity state.

- The **Validator** column shows any attributes/properties which when set.
- The **Library** column shows the components in the library which support the listed validator, thus the respective
  slot for an error message.

| ValidityState key | Slot name        | Validator | Library components                                                                                                                        |
| ----------------- | ---------------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| badInput          | bad-input        | -         | igc-mask-input, igc-date-picker                                                                                                           |
| customError       | custom-error     | -         | All form-associated components in the library                                                                                             |
| patternMismatch   | pattern-mismatch | pattern   | igc-input[type="text \| email \| url \| password \| tel \| search"]                                                                       |
| rangeOverflow     | range-overflow   | max       | igc-input[type="number"], igc-date-time-input, igc-date-picker                                                                            |
| rangeUnderflow    | range-underflow  | min       | igc-input[type="number"], igc-date-time-input, igc-date-picker                                                                            |
| stepMismatch      | step-mismatch    | step      | igc-input[type="number"]                                                                                                                  |
| tooLong           | too-long         | maxlength | igc-input[type="text \| email \| url \| password \| tel \| search"]                                                                       |
| tooShort          | too-short        | minlength | igc-input[type="text \| email \| url \| password \| tel \| search"]                                                                       |
| typeMismatch      | type-mismatch    | -         | igc-input[type="email"], igc-input[type="url"]                                                                                            |
| valueMissing      | value-missing    | required  | igc-input, igc-checkbox, igc-switch, igc-radio, igc-mask-input, igc-select, igc-combo, igc-date-time-input, igc-date-picker, igc-textarea |

> [!NOTE]
> At the time of writing of this document, the **valid** property is not supported and is ignored while
> constructing the slots for the error messages.
