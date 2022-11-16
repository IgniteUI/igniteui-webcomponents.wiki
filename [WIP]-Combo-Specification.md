# Combo Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [Test Scenarios](#test-scenarios)
5. [Accessibility](#accessibility)
6. [Assumptions and Limitations](#assumptions-and-limitations)
7. [References](#references)

### Owned by
Web Development Team

**Developer Name**
1. Simeon Simeonoff
2. Silvia Ivanova

**Designer Name**
1. Vasil Tashkov
### Requires approval from
- [ ] Silvia Ivanova | Date: 
- [ ] Svilen Dimchevski | Date: 

### Signed off by
- [ ] Radoslav Mirchev | Date: 
- [ ] Radoslav Karaivanov | Date: 

## Revision History

| Version | Users                           | Date | Notes |
| ------: | ------------------------------- | ---- | ----- |
|       1 | Simeon Simeonoff, Vasil Tashkov | Date |       |

## <a name='overview'>1. Overview</a>

### Objectives

The Combo component is similar to the Select component in that it provides a list of options from which the user can make a selection. In contrast to the Select component, the Combo component displays all options in a virtualized list of items, meaning the combo box can simultaneously show thousands of options, where one or more options can be selected. Additionally, users can create custom item templates, allowing for robust data visualization. The Combo component features case-sensitive filtering, grouping, complex data binding, dynamic addition of values and more.

> **End-to-end user experience [prototype](www.example.com)**

## <a name='user-stories'>2. User Stories</a>

> **Elaborate more on the multi-facetted use cases**

**Developer stories:**
 - Story 01: I want to be able to insert a component that allows, upon clicking, the showing of a list of options, so that the users of my app can select item(s) from that list.
 - Story 02: I want to be able to easily list all items in a way that separates their underlying value from the displayed option, so that I can separate my model from my view.
 - Story 03: I want to be able to initialize the selected value(s) from the list of options, so that I can pre-fill the input with default data.
 - Story 04: I want to be able to label the input, so that I can communicate what the expected input value should be.
 - Story 05: I want to be able to provide a description or additional text as a secondary label, so that I can communicate what the expected input value should be in greater detail.
 - Story 06: I want to be able to provide a placeholder text, so that I can showcase a sample input value or provide a call-to-action message.
 - Story 07: I want to be able to show icons at the beginning/end of the component, so that I can communicate the meaning of the input data clearer.
 - Story 08: I want to be able to customize the size of the component, so that I can better manage the layout of my app.
 - Story 09: I want to be able to see the list of items at all times, regardless of where I place the component in the layout of my app.
 - Story 10: I want to be able to customize visual style of the component, so that it can fit the design language of my app.
 - Story 11: I want to be able to disable the component, so that I can control the flow of information based on design requirements/constraints.
 - Story 12: I want to pad the list of items with a header and/or footer, so that I can provide additional information/functionality in the provided area(s).
 - Story 13: I want to bundle the list options into labeled groups, so that I can control the properties of all items in the group at the same time.
 - Story 14: I want to be able to mark the component as required, so that I can enforce the collection of data from the users of my app.
 - Story 15: I want to be able to control the validity of the component, so that I can have better control of whether the selected data is valid or not.
 - Story 16: I want to be able to disable individual options from the list of items, so that I can have better control over which options are selectable and which are not.
 - Story 17: I want to be able to use the component in the context of the `<igc-form>` component, so that I can collect its data alongside other inputs.
 - Story 18: I want to be able to select multiple items from the list of options, so that I can aggregate information as a list of values.
 - Story 19: I want to be able to mark the component as read-only, so that users can be informed about a default selection.
 - Story 20: I want to be able to provide a collection of values as a data object, so that I don't have to declaratively describe thousands of options in markup.
 - Story 21: I want to be able to provide specify which property in an object should be used as the text value, so that I can separate the actual value from what is displayed to the end user.
 - Story 22: I want to be able to provide specify which property in an object should be used as the data value, so that I can separate the actual value from what is displayed to the end user.
 - Story 23: I want to be able to provide a remote collection of values as a data object, so that I don't have to declaratively describe thousands of options in markup.
 - Story 24: I want to be able to select falsy values(0, false, '', null, NaN).
 - Story 25: I want to be able to specify a template for individual items, so that I can better customize the end-user experience.
 - Story 26: I want to be able to quickly clear the selection made by the end user, so that I can provide a way to start the selection-process anew.
 - Story 27: I want to be able to change the UI elements regarding clearing/toggling of the selection, so that I can better customize the end-user experience.
 - Story 28: I want to be able to provide modify the collection of values at runtime, so that I don't have to reinitialize the component every time the data changes.
 - Story 29: I want to be able to filter the data of the dropdown during runtime, so that I can provide better end-user experience.
 - Story 30: I want to be notified when the value of the input has changed, so that I can react to it in the business logic of my app.
 - Story 31: I want to be notified when the dropdown of the input is shown, so that I can react to it in the business logic of my app.
 - Story 32: I want to be notified when the user fires keyboard events inside the input's dropdown, so that I can react to it in the business logic of my app.
 - Story 33: I want to show the list of data in a performant way, so that I can present a large set of data for selection to the end-user.
 - Story 34: I want to validate the validity state of the component, so that I can notify the end-user when a field is required.

**End-user stories:**
 - Story 01: I want to be able to select one or more items from a list of options, so that I can fill in an input from a list of pre-defined values.
 - Story 02: I want to be able to identify the selected items from the list of options, so that I can know which items are the currently selected one.
 - Story 03: I want to be able to navigate and select the list of options using my keyboard and mouse, so that I can use the best input method for me.
 - Story 04: I want to be able to filter list of options by a keyword, so that I can limit the number of choices presented to me.
 - Story 05: I want to be able to have a clear distinction between selected and unselected items, so that I can make better decisions about my selection.
 - Story 06: I want to be able to have a clear distinction between selected and unselected items, so that I can make better decisions about my selection.
 - Story 07: I want to be able to easily clear my selection, so that I can quickly restart the selection process.
 - Story 08: I want my browser to quickly load the list of options, so that I can quickly start selecting items.
 - Story 09: I want to be able to change the search case sensitivity, so that I can better identify the items I'm looking for.
 - Story 10: If clicking the input opens the list (before starting to type), then I want the same behavior when clicking the clear button - to open the list

## <a name='functionality'>3. Functionality</a>

> **Describe behavior, design, look and feel of the implemented feature. Always include visual mock-up**


3.1. End-User Experience 
> ** Integration scenarios or functionality with other features/components [prototype](www.example.com)
> ** End-to-end user experience[prototype](www.example.com)
> ** Prepared design files for styling e.g. interplay with features and light/dark variants [design hand-off](www.example.com)

3.2. Developer Experience 

The following example illustrates how the Combo component can be used in a Lit application.

```ts
import { html, render } from 'lit';
const cities = [
    {
        name: 'London',
        id: 'UK01',
        region: 'EMEA'
    }, { 
        name: 'Sofia', 
        id: 'BG01', 
        region: 'EMEA'
    }
];

const combo = document.querySelector('igc-combo');
const itemTemplate = (prop) => {

} 

const app = html`
    <igc-combo 
        .data=${cities}
        label="Cities"
        display-key="name"
        value-key="id"
        group-key="region"
        group-sorting-dir="desc"
        autofocus
        autofocus-search
        case-search
        placeholder-search="Search for a city"
        placeholder="Pick a city"
        custom-values
        outlined
        unfilterable
        disabled
        required
    ></igc-combo>
`;

render(app);
```

3.3. Keyboard Navigation

| Keys | Description |
| ---- | ----------- |
|      |             |

3.4. API

### Properties

The following properties are available on the `<igc-combo>` component:

| Name                 | Description                                                                                                           | Type                           | Default value | Reflected |
| -------------------- | --------------------------------------------------------------------------------------------------------------------- | ------------------------------ | ------------- | --------- |
| `open`               | Opens the list of items by default.                                                                                   | Boolean                        | `false`       | `false`   |
| `name`               | Sets the name of the component.                                                                                       | string                         | `-`           | `false`   |
| `disabled`           | Sets the disabled state of the component.                                                                             | Boolean                        | `false`       | `true`    |
| `required`           | Sets the required state of the component.                                                                             | Boolean                        | `false`       | `true`    |
| `invalid`            | Sets the validity of the component.                                                                                   | Boolean                        | `false`       | `true`    |
| `autofocus`          | Automatically focuses the component on page load.                                                                     | Boolean                        | `false`       | `false`   |
| `autofocus-search`   | Automatically focuses the search input component in the dropdown menu.                                                | Boolean                        | `false`       | `false`   |
| `label`              | Sets the label of the component.                                                                                      | string                         | `-`           | `false`   |
| `placeholder`        | Sets the placeholder of the component.                                                                                | string                         | `-`           | `false`   |
| `placeholder-search` | Sets the placeholder of the input in the dropdown menu.                                                               | string                         | `-`           | `false`   |
| `outlined`           | Sets [material-themed inputs](https://material.io/components/text-fields) to outlined style mode.                     | Boolean                        | `false`       | `true`    |
| `size`               | Sets the size of the component.                                                                                       | `small \| medium \| large`     | `medium`      | `true`    |
| `display-key`        | Determines which column in the data source is used as the display value.                                              | `string`                       | `-`           | `false`   |
| `value-key`          | Determines which column in the data source is used as the value.                                                      | `string`                       | `-`           | `false`   |
| `group-key`          | The item property by which items should be grouped inside the items list. Not usable if data is not of type Object[]. | `string`                       | `-`           | `false`   |
| `filter-key`         | Defines optional key to filter against complex items. Defaults to `displayKey` if provided.                           | `string`                       | `-`           | `false`   |
| `group-sorting`      | Sets the sorting direction for items in all groups.                                                                   | `asc \| desc`                  | `asc`         | `false`   |
| `custom-values`      | Allows the users to add own values to the list of data.                                                               | Boolean                        | `false`       | `false`   |
| `case-sensitive`     | A property that disables the filtering of the list of options.                                                        | `controlled \| always \| both` | `false`       | `false`   |
| `unfilterable`       | A property that disables the filtering of the list of options.                                                        | Boolean                        | `false`       | `false`   |

### Methods

| Name                 | Description                                                                                      | Return type      | Parameters                                                        |
| -------------------- | ------------------------------------------------------------------------------------------------ | ---------------- | ----------------------------------------------------------------- |
| `focus`              | Focuses the component.                                                                           | `-`              | `options: FocusOptions`                                           |
| `blur`               | Blurs the component.                                                                             | `void`           | `-`                                                               |
| `toggle`             | Toggles the list of options.                                                                     | `void`           | `-`                                                               |
| `show`               | Shows the list of options.                                                                       | `void`           | `-`                                                               |
| `hide`               | Hides the list of options.                                                                       | `void`           | `-`                                                               |
| `selection`          | Sets/gets the list of selected items.                                                            | `string[]`       | `string[]`                                                        |
| `clearSelection`     | Clears current selection.                                                                        | `void`           | `-`                                                               |
| `navigateTo`         | Navigates to the item with specified value.                                                      | `IgcSelectItem`  | `value \| index`                                                  |
| `checkValidity`      | Marks the component as invalid if it doesn't satisfy the validation constraints.                 | `boolean`        | `-`                                                               |
| `reportValidity`     | Returns true if the component satisfies the validation constraints.                              | `boolean`        | `-`                                                               |
| `itemTemplate`       | The custom template, if any, that should be used when rendering items in list of options.        | `TemplateResult` | `props<T>`                                                        |
| `headerItemTemplate` | The custom template, if any, that should be used when rendering header items in list of options. | `TemplateResult` | `props<T>`                                                        |
| `filterFunction`     | Gets/sets the custom filtering function used for the combo.                                      | `<T>[]`          | `collection: <T>[], searchValue: any, options: IFilteringOptions` |
| `value`              | Gets the text displayed in the combo input.                                                      | `string`         | `-`                                                               |
| `select`             | Selects the defined items. If items is an empty array, all items are selected.                   | `void`           | `items?: <T>[], options: ISelectOptions`                          |
| `deselect`           | Deselects the defined items. If items is an empty array, all items are deselected.               | `void`           | `items?: <T>[], options: IDeselectOptions`                        |

### Events
| Name | Description | Cancelable | Parameters |
| ---- | ----------- | ---------- | ---------- |
|      |             |            |            |

## <a name='test-scenarios'>4. Test Scenarios</a>

**Automation**
* Scenario 1:
* scenario 2:

## <a name='accessibility'>5. Accessibility</a>

> **ARIA Support**

> **RTL Support**

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>
| Assumptions | Limitation Notes |
| ----------- | ---------------- |
|             |                  |

## <a name='references'>7. References</a>
> **Specify all referenced external sources**
