# Icon Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [Test Scenarios](#test-scenarios)
5. [Accessibility](#accessibility)
6. [Assumptions and Limitations](#assumptions-and-limitations)
7. [References](#references)

### Owned by
**Team Name**: CodeX

**Developer Name**: Diyan Dimitrov

**Designer Name**:

### Requires approval from
- [ ] Peer Developer Name | Date: 
- [ ] Design Manager Name | Date: 

### Signed off by
- [ ] Radoslav Mirchev| Date: 
- [ ] Radoslav Karaivanov | Date: 

## Revision History

| Version | Users                              | Date              | Notes                                     |
|--------:|------------------------------------|-------------------|-------------------------------------------|
| 1       | Diyan Dimitrov                     | 26-Jul-2021       |                                           |

## <a name='overview'>1. Overview</a>

The `<igc-icon>` component allows visualizing collections of pre-registered SVG icons.

### Objectives
The icons component displays SVG icon. The SVG icons should be pre-registered.

### Acceptance criteria 

1. The button component should accept icon name and icon collection configuration.
2. The SVG icons should be registered with name, collection and url or an SVG text.
3. The icon component should support small, medium and larges sizes.
4. The icon component should be configured whether to mirror the icon. This is useful for scenarios where the developer wants to mirror the icon when the direction is right to left. However we do not auto-detect the direction so if mirrored is set to true the icon will be mirrored no matter what is the direction.

## <a name='user-stories'>2. User Stories</a>

> **Elaborate more on the multi-facetted use cases**

**Developer stories:**

 - Story 1: As a developer, I want to specify a name of the icon.
 - Story 2: As a developer, I want to specify a collection of icons.
 - Story 3: As a developer, I want to be able to register an icon with name, collection and url or SVG text.
 - Story 4: As a developer, I want to be able to specify a size for the icon (small, medium, large).
 - Story 5: As a developer, I want to be specify whether the icon should be mirrored.

**End-user stories:**

 - Story 1: As an end-user, I want to be given a visual representation of an icon.

## <a name='functionality'>3. Functionality</a>

> **Describe behavior, design, look and feel of the implemented feature. Always include visual mock-up**


3.1. End-User Experience 
> ** Integration scenarios or functionality with other features/components [prototype](www.example.com)
> ** End-to-end user experience[prototype](www.example.com)
> ** Prepared design files for styling e.g. interplay with features and light/dark variants [design hand-off](www.example.com)

3.2. Developer Experience

- Register an icon:
```ts
registerIconFromText(
  'bug',
  '<svg xmlns="http://www.w3.org/2000/svg" ... /></svg>'
);

registerIcon(
  'search',
  'https://unpkg.com/material-design-icons@3.0.1/action/svg/production/ic_search_24px.svg',
  'material'
);
```

- Define an icon component:

```html
<igc-icon name="bug"></igc-icon>
<igc-icon name="search" collection="material"></igc-icon>
```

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
| `name` | The name of the icon. | `string` | `undefined` | `false` |
| `collection` | The collection of icons. | `string` | `default` | `false` |
| `size` | The size of the icon. | `small \| medium \| large` | `medium` | `true` |
| `mirrored` | Indicates whether to mirror the icon. | `boolean` | `false` | `true` |

### Global Methods

|Name|Description|Return type|Parameters|
|--|--|--|--|
| `registerIcon` | Registers an icon with url. | `Promise<void>` | `name: string, url: string, collection = 'default'` |
| `registerIconFromText` | Registers an icon with SVG text. | `void` | `name: string, iconText: string, collection = 'default'` |

### Events
_None_

### Slots
_None_

### CSS Parts
|Name|Description|
|--|--|
| base | The base container element. |

## <a name='test-scenarios'>4. Test Scenarios</a>

**Automation**
* Should render icon with a name and default collection.
* Should render icons with the same name from different collections.
* Should update icon component after an icon is registered.
* Should throw descriptive error when icon can't be registered.
* Should have applied CSS classes for all sizes.
* Should mirror the icon when mirrored is set to true.

## <a name='accessibility'>5. Accessibility</a>

> **ARIA Support**
* `<igc-icon>` should have `role="img"`

> **RTL Support**

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
| No support for icon fonts | The <igc-icon> component works only with SVG icons |
| No built-in icons | Only icons that are necessary for our controls will be pre-registered |
| No `src` property on the icon component | The icon should be registered using the API |
| No `slot` support | The only way to provide an icon is setting its `name` property |
## <a name='references'>7. References</a>