## Overview

A date input is an input field that lets you set and edit the date and time in a chosen input element. The display and input formats are customizable, as well as min and max values. 

### Acceptance criteria

> TODO

## User stories

**Developer stories:**

As a developer I expect to be able to:

- define a mask specifying the date/time input and display format
- use the mask as a placeholder if the property is not set
- specify the prompt character	
- set predefined masks in a simple manner - shortDate, longDate, etc like in DatePipe ????
- configure the editor as editable, read-only and disabled
- set a default date/time value
- specify if incrementing continues past the maximum and wraps around (by default it does) e.g. for minutes from 59 to 00 or just stays at it.
- set min and max properties which control the validity of the input
- expect the editor to complete partially entered dates
- expect that the editor will clear invalid input on blur
- enable/disable the zero prefixes for dates/months/hours e.g. 9:03 or 09:03
- specify the step (spin delta) at which the selected time part will be incremented/decremented
- have validation on blur for date/time formats e.g. 30/02/2020 is not a valid date and on blur it will be changed to nearest valid calendar date 29/02/2020 or will revert to empty. Or will stay as it as now and form component will be marked as invalid. ?

**End user stories:**

As an end user, I want:

- To be able to display date/time values based on a defined mask
- To be able to edit the date/time value in the editor
- To be able to paste or drag-and-drop dates from elsewhere into the input
- The fields that need to be filled, to be clearly indicated with prompt characters
- To see a placeholder text when the input is empty, suggesting me what to type in
- The editor to handle partial dates or dates in short date format
- The editor to have buttons for incrementing/decrementing the currently selected date/time portion ?
- To have a visual cue about the portion of the time that is currently in focus / hovered through a subtle background/text coloring???
- To be able to use the mouse wheel to spin date/time portions. The spinning should occur for the date/time portion where the caret currently is in the editor

## Functionality

- Custom input format
    - day - `dd` (21)
    - month - `MM` (02, 12)
    - year - `yy` (19); `yyyy` (2019)
    - hours - `hh` (01, 12); `HH` (00, 23)
    - minutes - `mm` (0, 60)
    - seconds - `ss` (0, 60)
    - AM/PM - `tt`

- Keyboard Navigation

|Keys|Description|
|----|-----------|
| <kbd>&larr;</kbd> | Move one character to the left |
| <kbd>&rarr;</kbd> | Move one character to the right |
| <kbd>Home</kbd> | Move to the beginning |
| <kbd>End</kbd> | Move to the end |
| <kbd>Ctrl</kbd> / <kbd>Command</kbd> + <kbd>&larr;</kbd> | Move to the beginning of the date/time section - current one or left one |
| <kbd>Ctrl</kbd> / <kbd>Command</kbd> + <kbd>&rarr;</kbd> | Move to the end of the date/time section - current on or right one |
| Focus on a date/time part + <kbd>&darr;</kbd> | Decrements a date/time part |
| Focus on a date/time part + <kbd>&uarr;</kbd> | Increments a date/time part |
| <kbd>Ctrl</kbd> / <kbd>Command</kbd> + <kbd>;</kbd> | Sets the current date/time as the value of the editor |

### End-user experience

> TODO

### Developer experience

> TODO

## API

### igc-date-input

### Properties

| Property       | Attribute       | Type                             | Default  | Description                                                                                                                              |
| -------------- | --------------- | -------------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `dir`          | `dir`           | `"ltr" \| "rtl" \| "auto"`       | "auto"   | The direction attribute of the control.                                                                                                  |
| `label`        | `label`         | `string`                         |          | The label for the control.                                                                                                               |
| `inputFormat`  | `input-format`  | `string`                        |          | The mask pattern to apply on the input.                                                                                                  |
| `placeholder`  | `placeholder`   | `string`                         |          | Placeholder for the input.                                                                                                               |
| `prompt`       | `prompt`        | `string`                         |          | The prompt symbol to use for unfilled parts of the mask.   
| `locale`       | `locale`        | `string`                         | "en"     | The locale settings used in displayFormat.    
| `displayFormat`| `display-format`| `string`                         |          | The display value of the editor.                                                                             |
| `size`         | `size`          | `"small" \| "medium" \| "large"` | "medium" | Determines the size of the component.                                                                                                    |
| `value`        | `value`         | `Date`                         |          | The value of the input.<br /><br />If `with-literals` is set, it will return the current value with the mask (literals and all) applied.   |                     |
| `minValue`     | `min-value`      | `Date`                         |          | Sets the minimum value required for the editor to remain valid.
| `maxValue`     | `max-value`      | `Date`                         |          | Sets the maximum value required for the editor to remain valid.
| `spinLoop`     | `spin-loop`      | `boolean`                         | false | Loop over the currently spun segment.
| `withLiterals` | `with-literals` | `boolean`                        | false  | When enabled, retrieving the value of the control will return it<br />with literal symbols applied.     

### Methods

| Name | Description | Return type |
|:-----|:------------|:-------|
| `clear`    | Clears the input element of user input. | `(): void`  |
| `stepUp`   | Increments the current date/time portion. | `(): void`  |
| `stepDown` | Decrements the current date/time portion. | `(): void`  |
| `blur`     | Removes focus from the component. | `(): void` |
| `focus`    | Focuses the component. | `(options?: FocusOptions \| undefined): void` |

### Events

| Event       | Description                                                                |
| ----------- | -------------------------------------------------------------------------- |
| `igcBlur`   | Emitted when the control loses focus                                       |
| `igcChange` | Emitted when an alteration of the control's value is committed by the user |
| `igcFocus`  | Emitted when the control gains focus                                       |
| `igcInput`  | Emitted when the control receives user input                               |

### Slots

| Name          | Description                      |
| ------------- | -------------------------------- |
| `helper-text` | Renders content below the input  |
| `prefix`      | Renders content before the input |
| `suffix`      | Renders content after the input  |         

### CSS Shadow Parts

| Part          | Description                                         |
| ------------- | --------------------------------------------------- |
| `container`   | The main wrapper that holds all main input elements |
| `helper-text` | The helper text wrapper                             |
| `input`       | The native input element                            |
| `label`       | The native label element                            |
| `prefix`      | The prefix wrapper                                  |
| `suffix`      | The suffix wrapper                                  |   