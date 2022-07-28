# Dialog Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [Design](#design)
5. [Test Scenarios](#test-scenarios)
6. [Accessibility](#accessibility)

### Owned by
**Team Name**: CodeX

**Developer**: Dimitar Dimitrov

**Designer**: 

### Requires approval from
- [ ] Peer Developer Name | Date: 
- [x] Svilen Dimchevski | Date: 04-Jul-2022

### Signed off by
- [x] Radoslav Mirchev | Date: 28-Jul-2022
- [ ] Radoslav Karaivanov | Date: 

### Definitions
- [ ] Matching | <name> Date:

## Revision History

| Version | Users                              | Date              | Notes                                     |
|--------:|------------------------------------|-------------------|-------------------------------------------|
| 1       | Dimitar Dimitrov                   | xx-Mar-2021       |                                           |
| 1.1     | Radoslav Mirchev                   | 21-Jun-2022       | Adding End-user stories                   |
| 1.2     | Dimitar Dimitrov                   | 24-Jun-2022       | Update multiple sections                  |
| 1.3     | Stamen Stoychev                    | 29-Jun-2022       | Adding ARIA attributes as props           |
| 1.4     | Svilen Dimchevski                  | 04-Jul-2022       | Updated Functionality section             |


## <a name='overview'>1. Overview</a>

`igc-dialog` component informs users of something or asks for their input.

```html
<igc-dialog title="Dialog Title">
    Dialog content goes here
    <div slot="footer">
        <igc-button>OK</igc-button>
    </div>
</igc-dialog>
```

### Objectives

Display some information to the user or collect information using inputs.

Provide `igc-dialog` component that supports the following features:

- trap the focus inside
- separate area for title
- separate area for content/inputs
- separate area for actions
- closing the dialog on submitting a form with attribute `method="dialog"`

## <a name='user-stories'>2. User Stories</a>

> **Elaborate more on the multi-facetted use cases**

**Developer stories:**

 - Story 1: As a developer, I want to be able to add a dialog to my application, so that I can inform or “ask” for input the end user.
 - Story 2: As a developer, I want to add a title to the dialog.
 - Story 3: As a developer, I want to add buttons to the dialog.
 - Story 4: As a developer, I want to disable the rest of the app when a dialog is shown, so that I would make it mandatory for the end user to take action.
 - Story 5: As a developer, I want to be able to customize the appearance of the dialog, so that it better fits the design language of my application.

**End-user stories:**

 - Story 1: As an end user, I want to get a dialog inside my app, so that I can be notified upon important information that must be presented to me.
 - Story 2: As an end user, I want to get title in the dialog, so that I can read the dialog.
 - Story 3: As an end user, I want to get message in the dialog, so that I read more details about the dialog.
 - Story 4: As an end user, I want to be prompted what actions have to take to dismiss the dialog.

## <a name='functionality'>3. Functionality</a>

Dialogs inform users about a task. They can contain important information and require decisions to be taken. A Dialog is a type of modal window that appears on top of all the content to provide valuable information or ask for a decision. Dialogs disable all app functionality when they appear, and remain on screen until confirmed, dismissed, or a required action has been taken.


3.1. End-User Experience 
[Design hand-off in Figma with all themes](https://www.figma.com/file/LgTztHpwu79XdpMSJrAJwY/Dialog?node-id=0%3A1)

3.2. Developer Experience 

3.3. Globalization/Localization 

> **Describe any special localization requirements such as the number of localizable strings, regional formats**

3.4. Keyboard Navigation

|Keys|Description|
|----|-----------|
|    |           |

3.5. API

### Properties

|Name|Description|Type|Default value|Reflected|
|--|--|--|--|--|
| `closeOnEscape` | Sets whether the dialog should be closed when pressing 'ESC' button. | `boolean` | `true` | `false` |
| `closeOnOutsideClick` | Sets whether the dialog should be closed when clicking outside of it. | `boolean` | `false` | `false` |
| `title` | Sets the title of the dialog. | `string` |  | `false` |
| `open` | State of the dialog indicating whether the dialog is available for interaction. | `boolean` |  | `true` |
| `returnValue` | Sets the return value for the dialog. | `string` |  | `false` |
| `role` | Sets the role attribute of the dialog | `string` | | |
| `aria-describedby` | Sets the `aria-describedby` property of the dialog element | `string` | | |
| `aria-label` | Sets the `aria-label` property of the dialog element | `string` | | |
| `aria-labelledby` | Sets the `aria-labelledby` property of the dialog element | `string` | | |

> **Note:** `role`, `aria-describedby`, `aria-label` and `aria-labelledby` must be assigned to the actual `<dialog>` element and removed from the `<igc-dialog>` element.

### Methods

|Name|Description|Return type|Parameters|
|--|--|--|--|
| show | Opens the dialog. |  |  |
| hide | Closes the dialog. |  |  |
| toggle | Toggles the dialog between opened and closed. |  |  |

### Events

|Name|Description|Cancelable|Parameters|
|--|--|--|--|
| igcClosing | Emitted before the dialog is closed. |  |  |
| igcClosed | Emitted after the dialog is closed. |  |  |
| igcOpening | Emitted before the dialog is opened. |  |  |
| igcOpened | Emitted after the dialog is opened. |  |  |

### Slots

|Name|Description|
|--|--|
| (default) | Renders the content of the dialog. |
| title | Renders title above the default slot. |
| footer | Renders content below the default slot. |

### CSS Parts

|Name|Description|
|--|--|
| base | The base wrapper of the dialog. |
| title | The title container. |
| footer  | The footer container. |
| overlay | The overlay. |

## <a name='design'>4. Design</a>
[Design Implementation](https://www.figma.com/file/LgTztHpwu79XdpMSJrAJwY/Dialog?node-id=0%3A1)

## <a name='test-scenarios'>5. Test Scenarios</a>

**Automation**
- Dialog should have `role="dialog"` and `aria-labelledby`
- Dialog should have header if `title` is set via attribute
- Dialog should have header if `title` is set via `title` slot
- Dialog should display contents from `footer` slot below header and content
- Dialog should close with the appropriate `returnValue` when submitting a form with attribute `method="dialog"`
- Dialog should show, hide, toggle and emit the corresponding events
- Dialog should close on clicking outside of it when `closeOnOutsideClick="true"` and not closed when `closeOnOutsideClick="false"`
- The `igcOpening` and `igcOpened` events are fired when the dialog is opened.
- The `igcClosing` and `igcClosed` events are fired when the dialog is closed.

**Manual**
- Focus is trapped inside the dialog
- If there is an opened dropdown (or other element that should handle ESC internally) in the dialog, pressing ESC once will close the dropdown and pressing it again will close the dialog

## <a name='accessibility'>6. Accessibility</a>

> **ARIA Support**

The aria attributes below should be exposed as properties so that they can be assigned to the actual `<dialog>` element.

- `role` defaults to `dialog`.
- `aria-describedby` attribute is not assigned by default
- `aria-label` attribute is not assigned by default
- `aria-labelledby` attribute defaults to the dialog title's id.

> **RTL Support**

## <a name='assumptions-and-limitations'>7. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>7. References</a>