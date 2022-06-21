# Dialog Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [Test Scenarios](#test-scenarios)
5. [Accessibility](#accessibility)

### Owned by
**Team Name**: CodeX

**Developer**: Dimitar Dimitrov

**Designer**: 

### Requires approval from
- [ ] Peer Developer Name | Date: 
- [ ] Design Manager Name | Date: 

### Signed off by
- [ ] Radoslav Mirchev| Date: 
- [ ] Radoslav Karaivanov | Date: 

### Definitions
- [ ] Matching | <name> Date:

## Revision History

| Version | Users                              | Date              | Notes                                     |
|--------:|------------------------------------|-------------------|-------------------------------------------|
| 1       | Dimitar Dimitrov                   | xx-Mar-2021       |                                           |
| 1.1     | Radoslav Mirchev                   | 21-Jun-2022       | Adding End-user stories                   |

## <a name='overview'>1. Overview</a>

The `<igc-dialog >` supports dialog component that opens centered on top of the app content. With this component you can create custom alerts and dialogs.

```html
<igc-dialog>
    ...
</igc-dialog>
```

### Objectives

Display some information to the user or collect information using inputs.

### Acceptance criteria 

...

## <a name='user-stories'>2. User Stories</a>

> **Elaborate more on the multi-facetted use cases**

**Developer stories:**

 - Story 1: 

**End-user stories:**

 - Story 1: As an end user, I want to get a dialog inside my app, so that I can be notified upon important information that must be presented to me.
 - Story 2: As an end user, I want to get title in the dialog, so that I can read the dialog.
 - Story 3: As an end user, I want to get message in the dialog, so that I read more details about the dialog.
 - Story 4: As an end user, I want to be prompted what actions have to take to dismiss the dialog.

## <a name='functionality'>3. Functionality</a>

> **Describe behavior, design, look and feel of the implemented feature. Always include visual mock-up**


3.1. End-User Experience 
> ** Integration scenarios or functionality with other features/components [prototype](www.example.com)
> ** End-to-end user experience[prototype](www.example.com)
> ** Prepared design files for styling e.g. interplay with features and light/dark variants [design hand-off](www.example.com)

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
| `closeOnOutsideClick` | Sets whether to close when clicking outside of the dialog. | `boolean` | `false` | `false` |
| `focusTrap` | Sets whether the Tab key focus is trapped within the dialog when opened. | `boolean` | `true` | `false` |
| `header` | Sets title of the header. | `string` |  | `false` |
| `modal` | Sets whether the dialog should be shown as modal. | `boolean` | `true` | `false` |
| `open` | State of the dialog | `boolean` |  | `false` |

### Methods

|Name|Description|Return type|Parameters|
|--|--|--|--|
| show | Opens the dialog. |  |  |
| hide | Closes the dialog. |  |  |
| toggle | Toggles the dialog between opened and closed. |  |  |

TODO: should we emit events?

### Events

|Name|Description|Cancelable|Parameters|
|--|--|--|--|
| igcClosing | Emitted before the dialog is closed. |  |  |
| igcClosed | Emitted after the dialog is closed. |  |  |
<!-- | igcOpening | Emitted before the dialog is opened. |  |  |
| igcOpened | Emitted after the dialog is opened. |  |  | -->

### Slots

|Name|Description|
|--|--|
| (default) | Renders the content of the dialog. |
| header | Renders content above the default slot. |
| footer | Renders content below the default slot. |

### CSS Parts

|Name|Description|
|--|--|
| base | The base wrapper of the dialog. |
| header  | The header container. |
| footer  | The footer container. |
| overlay | The overlay. |


## <a name='test-scenarios'>4. Test Scenarios</a>

**Automation**

## <a name='accessibility'>5. Accessibility</a>

> **ARIA Support**

> **RTL Support**

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>7. References</a>