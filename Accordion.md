# Accordion Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [Test Scenarios](#test-scenarios)
5. [Accessibility](#accessibility)
6. [Assumptions and Limitations](#assumptions-and-limitations)
7. [References](#references)

### Owned by
Astrea

**Developer Name**: Monika Kirkova, Bozhidara Pachilova

**Designer Name**

### Requires approval from
- [ ] Peer Developer: Martin Evtimov | Date: 
- [ ] Design Manager: Svilen Dimchevski | Date: 

### Signed off by
- [ ] Product Owner: Radoslav Mirchev | Date: 
- [ ] Platform Architect Damyan Petev | Date: 

## Revision History

| Version | Users                              | Date              | Notes                                     |
|--------:|------------------------------------|-------------------|-------------------------------------------|
| 1       | Names of Developers and Designers  | Date    25-May-2022          |                                           |
| 1.01    | Teodosia Hristodorova | Date  26-May-2022 | Developer Stories, API and Test Scenarios   |

## <a name='overview'>1. Overview</a>

### Objectives
> Accordion web component combining a collection of `IgcExpansionPanelComponent`s in a vertical layout. It allows the end-user to see an overview of data and dig into the details that come with it in an interactive fashion. The `Accordion` does not overload the user with information, making it compact in size and using progressive disclosure to unveil more of it. Its items are templatable out of the box since each of them is an `IgcExpansionPanelComponent` that comes with built-in templating. The Accordion has two interactive modes:
* only one `igx-expansion-panel` can be expanded at a time (selecting a collapsed panel would collapse the currently expanded one, while the selected one is expanding at the same time) [prototype]()
* multiple `IgcExpansionPanelComponent`s can be expanded together, which means that only explicit user interaction or use of the API affects the state of the `Accordion` [prototype]()

> **End-to-end user experience [prototype](www.example.com)**

### Acceptance criteria 
> **Must-have before we can consider the feature a sprint candidate**

- [ ] Sign off 
- [ ] Available prototypes and Figma designs [ ]
- [x] Created file structure in Indigo_Platform [Accordion feature](https://infragistics.visualstudio.com/Indigo_Platform/_workitems/edit/17107)
 


## <a name='user-stories'>2. User Stories</a>

> **Elaborate more on the multi-facetted use cases**

**Developer stories:**

- Story 1: As a developer, I want to create a simple accordion in a declarative fashion, showing a title when collapsed and complementing it with a text paragraph when expanded, so that I can display a compact FAQ section.
 - Story 2: As a developer, I want to be able to choose whether single or multiple panels can be expanded at the same time so that I can determine the accordion interactivity.
 - Story 3: As a developer, I expect that each `igc-expansion-panel` within an `igc-accordion` supports the same degree of customizations and styling as they normally do as a standalone component.
 - Story 4: As a developer, I want to be able to remove the default margins added to an expanded panel, so that it does not stand out as much from the rest of the accordion.
 - Story 5: As a developer, I expect that the accordion is accessible and supports keyboard navigation out of the box.
 - Story 6: As a developer, I want to be able to place an accordion within another component e.g. a side panel, navigation drawer or dock-manager pane, so that I can create elaborate UIs.

**End-user stories:**

 - Story 1: As an end-user, I want to be able to expand an accordion item/panel, so that I can read more details about it.
 - Story 2: As an end-user, I want to be able to collapse an accordion item/panel, so that I can hide the details and focus on another one.
 - Story 3: As an end-user, I want to be able to collapse all accordion items/panels at once, so that I can move on to the next section of the webpage.
 - Story 4: As an end-user, I want to be able to navigate the accordion and its items with the keyboard, so that I can navigate faster and take advantage of screen readers.
 - Story 5: As an end-user, I want to be able to expand all or only one branch at the time.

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
| Tab | Moves the focus to the first(if the focus is before accordion)/next panel |
| Shift + Tab | Moves the focus to the last(if the focus is after accordion)/previous panel |
| Arrow Down | Move the focus to the panel below |
| Arrow Up | Move the focus to the panel above |
| Alt + Arrow Down | Expand the focused panel in the accordion |
| Alt + Arrow Up | Collapse the focused panel in the accordion |
| Shift + Alt + Arrow Down | Expand all panels when this is enabled |
| Shift + Alt + Arrow Up | Collapse all panels whichever panel is focused |
| Home | Navigates to the first panel in the accordion |
| End | Navigates to the last panel in the accordion |

3.5. API

### Options

|Name|Description|Type|Default value|Valid values|
|--|--|--|--|--|
| id | The id of the accordion. Bound to `attr.id` | `string` | 'accordion-${iter}' | |
| singleBranchExpand | How the accordion handles panel expansion | `boolean` | `false` | |
| panels | Get all `IgcExpansionPanel` children of the accordion | `IgcExpansionPanelComponent[]` | |

### Methods

|Name|Description|Return type|Parameters|
|--|--|--|--|
| hideAll | Collapse all expanded expansion panels | `void` | N/A |
| showAll | Expands all collapsed expansion panels when `singleBranchExpand === false` | `void` | N/A |

### Events
|Name|Description|Cancelable|Parameters|
|--|--|--|--|
| igcPanelOpened | Re-emits the `IgcExpansionPanel.igcOpened` event. | `false` | `{ panel: IgcExpansionPanelComponent }` |
| igcPanelClosed | Re-emits the `IgxExpansionPanel.igcClosed` event. | `false` | `{ panel: IgcExpansionPanelComponent }` |
| igcPanelOpening | Re-emits the `IgxExpansionPanel.igcOpening` event. | `true` | `{ panel: IgcExpansionPanelComponent }` |
| igcPanelClosing | Re-emits the `IgxExpansionPanel.igcClosing` event. | `true` | `{ panel: IgcExpansionPanelComponent }` |

## <a name='test-scenarios'>4. Test Scenarios</a>
### Basic
- Should render accordion w/ expansion panels
- Should calculate accordion's panels correctly
- Should be able to render nested accordions

### Expand/Collapse
- Should update the current expansion state when hideAll is invoked.
- Should update the current expansion state when showAll is invoked.
- Should be able to expand only one panel when singleBranchExpand is set to `true`
- Should be able to expand multiple panels when singleBranchExpand is set to `false`
- Should emit ing and ed events when panel open state is toggled
- Should preserve expanded panel when singleBranchExpand is changed from `false` to `true`

### Keyboard Navigation
- Should navigate to first (if the focus is before accordion)/next panel on TAB key press
- Should navigate to last (if the focus is after accordion)/previous panel on SHIFT + TAB key press
- Should navigate to the panel below on Arrow Down key press
- Should navigate to the panel above on Arrow Up key press
- Should navigate between direct child panels only (nested accordion scenario)
- Should expand the focused panel on ALT + Arrow Down key press
- Should collapse the focused panel on ALT + Arrow Up key press
- Should expand all panels when singleBranchExpand is `false` on Shift + Alt + Arrow Down key press
- Should collapse all panels on Shift + Alt + Arrow Up key press
- Should navigate to the first panel on Home key press
- Should navigate to the last panel on End key press

## <a name='accessibility'>5. Accessibility</a>

> **ARIA Support**
[fill from here](https://www.w3.org/TR/wai-aria-practices/#accordion)

> **RTL Support**

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>7. References</a>
> **Specify all referenced external sources**
