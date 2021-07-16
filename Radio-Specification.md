### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [Test Scenarios](#test-scenarios)
5. [Accessibility](#accessibility)
6. [Assumptions and Limitations](#assumptions-and-limitations)
7. [References](#references)

### Owned by
**Team Name**: Design and Web Development (DnD)

**Developer**: Simeon Simeonoff

**Designer**: Stefan Ivanov

### Requires approval from
- [ ] Diyan Dimitrov | Date: 

### Signed off by
- [ ] Product Owner: Radoslav Mirchev | Date: 
- [ ] Radoslav Karaivanov | Date: 

## Revision History

| Version | Users                              | Date              | Notes                                     |
|--------:|------------------------------------|-------------------|-------------------------------------------|
| 1       | Simeon Simeonoff                   | Date  16 Jul 2021 | Initial Proposal                          |


## <a name='overview'>1. Overview</a>

The `igc-radio` component renders a single radio button. Radio buttons aren't useful on their own and are usually a part of a bigger unit or group (see [igc-radio-group]('./radio-group-specification')) of radio buttons.

### Objectives

Provide an API for the most common use cases when selecting an option from a set of available options. The `igc-radio` button should also provide ways to set and get its validity when used in the context of Web Forms.

### Acceptance criteria
1. The radio button component should be identifiable via a property, like name.
2. The radio button component should represent a unit of information, like value.
3. The radio button component should provide a way to be disabled.
4. The radio button component should be interacted with via mouse and/or keyboard.
5. The radio button component should be accessible.
6. The radio button component should have an optional label.
7. The radio button component should emit an event when it gains focus.
8. The radio button component should emit an event when it loses focus.
9. The radio button component should emit an event when its checked status changes.
10. The radio button component should be able to report validation errors in the context of web forms.

## User Stories
**Developer stories:**

 - Story 1: As a developer, I want to be able to `name` the radio button so that I can easily identify it in when used with other buttons of the same type.
 - Story 2: As a developer, I want to be able to set the `value` of the radio button so that I can associate a piece of information with a it.
 - Story 3: As a developer, I want to be able to `disable` the radio button so that the user is not able to select that button.
 - Story 4: As a developer, I want to be able to change the `checked` state of the radio button declaratively so that the button is selected at initialization.
 - Story 5: As a developer, I want to be able to change the `invalid` state of the radio button declaratively so that I set set its validity at initialization.
 - Story 6: As a developer, I want to be able to programmatically click the radio button so that I can interact with it via means other than a computer mouse.
 - Story 7: As a developer, I want to be able to programmatically focus the radio button so that I can manually trigger focus.
 - Story 8: As a developer, I want to be able to programmatically blur the radio button so that I can manually trigger blur.
 - Story 9: As a developer, I want to be able to listen to `blur`, `focus`, and `change` events so that I can better manage the state of the radio button.
 - Story 10: As a developer, I want to be able to check the validity of the radio button so that I can handle form errors and/or warnings.
 - Story 11: As a developer, I want to be able to set a custom validation message so that the users of the radio button can easily identify and fix form errors and/or warnings.
 - Story 12: As a developer, I want to be able to customize the appearance of the radio button so that it better fits the design language of my application.

**End-user stories:**

 - Story 1: As an end-user, I want to be able to identify if a radio button is disabled or not.
 - Story 2: As an end-user, I want to be able to select a radio button in a group of other buttons via the arrow keys on my keyboard or my computer mouse.
 - Story 3: As an end-user, I want to be able to able to differentiate between selected and deselected radio buttons.
 - Story 4: As an end-user, I want to be able to identify the option I am selecting via label or some other visual aid.
 - Story 5: As an end-user, I want to be able to identify if my selection is valid.


### ARIA support
* `Attributes`
 * aria-checked="checked" https://www.w3.org/TR/wai-aria/states_and_properties#aria-checked