# Paginator Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [ARIA support](#aria-support)
5. [Test scenarios](#tests)
6. [References](#references)
7. [Dependencies](#dependencies)

### Owned by
**Team Name**: Design and Web Development

**Developer Name**: 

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
|    1    |         Silvia Ivanova             |  16-Sep-2022      | Initial Draft                             |
|         |                                    |                   |                                           |

## <a name='overview'>1. Overview</a>

The `igc-paginator` component is used to divide a set of data into a number of similar pages. 

### Objectives

The component enables the users to select a specific page or easily navigate through a range of pages. It should display a dropdown that is used for defining the number of items shown on each page along with action buttons for changing the page.

## <a name='user-stories'>2. User Stories</a>

### Developer Stories

#### As a developer, I want to

* be able to set the number of visible items per page 
* be notified when the number of visible items per page has changed
* be able to navigate through the pages
* be notified when the current page has changed
* be able to enable/disable or hide the dropdown list
* be able to enable/disable or hide the navigation buttons

#### As an end user, I want to

* be able to see how many records are currently being displayed per page
* be able to select the number of visible items per page
* be able to see on which page I am currently at
* be able to see the total number of pages
* be able to navigate to the first/last page through an action button
* be able to navigate to the previous/next page through an action button
* be able to change the size of the component

## <a name='functionality'>3. Functionality</a>

### 3.1. End User Experience

The paginator component should display a select controlling the number of visible items per page along with buttons for navigating through the pages.

### 3.2. Developer Experience

```html
<igc-paginator totalRecord="20" perPage="5">
</igc-paginator>
```

### 3.3. Keyboard Navigation


### 3.4. API
#### Properties

| Name         | Description             | Type    |  Default Value | Reflected |
|--------------|-------------------------|---------|----------------|-----------|
| perPage      | Set the number of visible items per page  | number |   | false |
| totalRecords | Set the total records                     | number |   | false |
|              |  |          |   |   |

#### Methods

| Name   | Description             | Parameters    |
|--------|-------------------------|---------------|
|   |  |          |
|   |  |          |
|   |  |          |
|   |  |          |
|   |  |          |
|   |  |          |
 
#### Events

| Name         | Description                                                             | Cancelable | Parameters |
|--------------|-------------------------------------------------------------------------|------------|------------|
| igcPageChange      | Emitted when the current page has changed                    | false   |  |
| igcPerPageChange   | Emitted when the value of the `perPage` property has changed | false   |  |
| igcPaging          | Emitted before paging is performed                           | true    |  |
| igcPagingDone      | Emitted after paging is performed                            | false   |  |
| igcDensityChanged  | Emitted when the size of the component has changed           | false   |  |


#### Slots

| Name | Description |
|--|--|
|  |  |
|  |  |

#### CSS Parts

| Name | Description |
|--|--|
| |  |
| |  |
| |  |


## <a name='aria-support'>4. ARIA Support</a>

* `igc-page-nav` - role="navigation"

## <a name='tests'>5. Test Scenarios</a>
### Automation
* 
* 
* 
* 
* 


## <a name='references'>6. References</a>

* https://github.com/IgniteUI/igniteui-angular/wiki/Grid-Paging-Specification

## <a name='dependencies'>7. Dependencies</a>
