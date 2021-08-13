# Ripple Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [Test Scenarios](#test-scenarios)
5. [Accessibility](#accessibility)
6. [Assumptions and Limitations](#assumptions-and-limitations)

### Owned by
**Team Name**: Design and Web Development (DnD)

**Developer Name**: Radoslav Karaivanov (@rkaraivanov) 

**Designer Name**: Stefan Ivanov

### Requires approval from
- [ ] Dyan Dimitrov | Date: 

### Signed off by
- [ ] Radoslav Mirchev | Date: 
- [ ]  Damyan Petev | Date:

## Revision History

| Version | Users                              | Date              | Notes                                     |
|--------:|------------------------------------|-------------------|-------------------------------------------|
| 1       | Radoslav Karaivanov                      | 11 Aug 2021        | Added specification                        |

## <a name='overview'>1. Overview</a>
Ripple defines an area which indicates user action with _ripple_ animation.

### Objectives
When defined inside a DOM element, the ripple activates when
the parent element receives a mouse/touch event (_mousedown_)

### Acceptance criteria 

1. Define a ripple element inside a parent element.
2. Activate ripple animation on user interaction with parent element.

## <a name='user-stories'>2. User Stories</a>

**Developer stories:**

Define a ripple effect on a certain DOM element.

```html
<igc-button>
    Process transaction
    <igc-ripple></igc-ripple>
</igc-button>
```

**End-user stories:**

The ripple should provide a way to show user interaction.

## <a name='functionality'>3. Functionality</a>

3.1 End-User Experience 
The ripple component should always display a ripple effect inside its parent container on user interaction.

### Properties
None applicable

### Slots
None applicable

### CSS Parts
None applicable

### CSS Variables
|Name|Description|Default value|
|--|--|--|
| `--color` | Color of the ripple effect | `--igc-gray-800` |

## <a name='test-scenarios'>4. Test Scenarios</a>
None applicable

## <a name='accessibility'>5. Accessibility</a>
None applicable to the ripple element itself.
End-users can define appropriate aria properties on the containing element themselves.

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>
By default, the ripple component expects its parent element to have
**`position: relative`** as part of its style rules.