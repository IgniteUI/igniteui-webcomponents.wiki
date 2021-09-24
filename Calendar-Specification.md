# Calendar Specification 

### Contents

1. [Overview](#overview)
2. [User Stories](#user-stories)
3. [Functionality](#functionality)
4. [Test Scenarios](#test-scenarios)
5. [Accessibility](#accessibility)
6. [Assumptions and Limitations](#assumptions-and-limitations)
7. [References](#references)

### Owned by
**Team**: Codex

**Developer**: Diyan Dimitrov

**Designer Name**

### Requires approval from
- [ ] Peer Developer Name | Date: 
- [ ] Design Manager: Stefan Ivanov | Date: 

### Signed off by
- [ ] Product Owner: Radoslav Mirchev | Date: 
- [ ] Platform Architect: Radoslav Karaivanov | Date: 

## Revision History

| Version | Users                              | Date              | Notes                                     |
|--------:|------------------------------------|-------------------|-------------------------------------------|
| 1       | Diyan Dimitrov                     | 05-Aug-2021       | Initial version                           |

## <a name='overview'>1. Overview</a>

`igc-calendar` component lets users to select a date value in variety of different ways. Users can select a single date, multiple dates or pick a range of dates.

### Objectives
Provide `igc-calendar` component that supports the following features:

- display date information
- select a single date
- select multiple dates
- select multiple days in more than one month
- pick a range of dates
- pick a range of dates spanning more than one month
- display week numbers
- provide localization capabilities
- provide date formatting capabilities
- format views 
- provide keyboard navigation

### Acceptance criteria 
> **Must-have before we can consider the feature a sprint candidate**

1.
2.
3.
...

## <a name='user-stories'>2. User Stories</a>

**Developer stories:**

 - Story 1: As a developer, I want to implement a single selection capability, so that I give users the option to select a date for certain action.
 - Story 2: As a developer, I want to implement multiple date selection capability.
 - Story 3: As a developer, I want to implement a range date selection capability.
 - Story 4: As a developer, I want to implement a localization and formatting capability.
 - Story 5: As a developer, I want to implement a capability to add customized dates display that also will change the locale representation based on the user location.
 - Story 6: As a developer, I want to implement "disabled" dates capability, so that I give users the option to set the calendar to display all past dates or future dates as disabled. Create two inputs `disabledDates` and `specialDates` that will receive array of DateRangeDescriptors.
 - Story 7: As a developer, I want to be able to change the current view date and selected dates programmatically.
 - Story 8: As a developer, I want to configure the number of months visible in days views, so that I give users the ability to select multiple or range dates in a single screen/operation.
 - Story 9: As a developer, I want to specify vertical or horizontal orientation of multiple months displayed in days view.
 - Story 10: As a developer, I want to implement "hidden" dates capability, so that I give users the option to hide the dates that do not belong to the current month. The non-current month days will always be hidden if there is more than 1 month displayed in days view.
 - Story 11: As a developer, I want to be able to show/hide week numbers via boolean property type.
 - Story 12: As a developer, I want to specify whether the calendar has a header which shows the current selected date/dates. The header is displayed only for single and multiple selection modes.
 - Story 13: As a developer, I want to be able to change the title of the header.
 - Story 14: As a developer, I want to specify vertical or horizontal orientation of the calendar header.
 
 - Story 13: As a developer, I want to specify the first day of week.
 
**End-user stories:**

 - Story 1: As an end-user, I want the calendar to be responsive, so that I can get calendar layout on:
   - desktop environment
   - tablet-size touch environment
   - phone-size touch environment
 - Story 2: As an end-user, I want the calendar to be touch-friendly so that I can select and navigate to different dates and months on touch-only environment.
 - Story 3: As an end-user, I want the capability to select range of dates in order to define a multi-day selection.
  - Story 4: As an end-user, I want the calendar to control the locale used for formatting and displaying the dates in the calendar.
 - Story 5: As an end-user, I want the calendar to control the date-time components in formatted output.
 - Story 6: As an end-user, I want the calendar to have different calendar views.
 - Story 7: As an end-user, I want the calendar to have "disabled" dates, e.g. past-dates, single dates, holidays.
 - Story 8: As an end-user, I want to be able to keep track of the number of the weeks, visualized as a first column in the days-view display.

## <a name='functionality'>3. Functionality</a>

> **Describe behavior, design, look and feel of the implemented feature. Always include visual mock-up**


3.1. End-User Experience 

### View week numbers in Calendar
- Font color: grays.500
- Background color: grays.200
- Background roundness: 4px

![](https://i.ibb.co/bmZq3jX/Calendar-week-numbers.jpg)

3.2. Developer Experience 

### Week numbers in Calendar
The first week is determined according to the [ISO 8601](https://en.wikipedia.org/wiki/ISO_week_date#First_week)

3.3. Globalization/Localization 

> **Describe any special localization requirements such as the number of localizable strings, regional formats**

3.4. Keyboard Navigation

We follow the `Active element navigation` methodology. This pattern reduces the number of tab stops within the interface to a minimum of **five stops**:
- Previous month button
- Month selection button
- Year selection button
- Next month button
- Active date (the current date or the last date that was navigated using the keyboard)

> Note: Keep in mind that based on the enabled features and calendar views (Multi-view calendar), the tab stops will be increased.

### Behaviors
#### Tab press behavior:
- The tabbable elements are the `Navigation buttons*` and the active date.
- If Multi-view is set, the navigation will go through all available `Navigation buttons*` for each calendar view.

#### Arrow keys behavior:
Only the Calendar body is navigable with the arrow keys, as well as the Month and Year view. Use enter to perform day, month, and year selection.
- The disabled dates won't be skipped on arrow keys navigation, but they can't be selected.
- Week numbers and weekday labels are not navigable with the arrow keys.
- Arrow keys navigation is used for the `Month view` and `Year view` component. Use `Enter key` to select a month/year.

*List:
- Navigation buttons - the buttons part of the top calendar view - Previous/next month/year/years button, Month selection button, Year selection button


#### When the Calendar component is focused:
|Keys|Description|
|----|-----------|
|<kbd>PageUp</kbd>| Moves to the previous month/s view|
|<kbd>PageDown</kbd>| Moves to the next month/s view|
|<kbd>SHIFT</kbd> + <kbd>PageUp</kbd>| Moves to the previous year|
|<kbd>SHIFT</kbd> + <kbd>PageDown</kbd>| Moves to the next year|
|<kbd>Home</kbd>| Focuses the first day of the current month that is in view (or earliest month when more than one month view is displayed)|
|<kbd>End</kbd>| Focuses the last day of the current month that is in view. (or latest month when more than one month view is displayed)

#### When a day inside the current month is focused:

|Keys|Description|
|----|-----------|
|&uarr; / &darr; / &larr; / &rarr;| Navigates through the days in the month|
|<kbd>ENTER</kbd>| Selects the currently focused day|
|&uarr; / &darr; / &larr; / &rarr;| Moves to next/previous month after navigating from first/last day in current month when more than one month view is displayed|
|&rarr; / &darr;| Navigating next from the last month will shift the months in the view by one, and focus will stay on the last month in the view.|
|&larr; / &uarr;| Navigating back from the first month will shift the months in the view by one, and focus will stay in the first view.|

3.5. API

### Properties

|Name|Description|Type|Default value|Reflected|
|--|--|--|--|--|
| `weekStart` | Sets which day the week will start. | `sunday \| monday \| tuesday \| wednesday \| thursday \| friday \| saturday` | `sunday` | `false` |
| `locale` | Sets the locale used for formatting and displaying the dates in the calendar. | `string` | `en` | `false` |
| `selection` | Sets the type of selection in the calendar. | `single \| multi \| range` | `single` | `false` |
| `activeDate` | Sets the date which is shown in view and is highlighted using keyboard navigation. By default it is the current date. | `Date` | | `false` |
| `value` | Gets/sets the current value of the calendar widget. When selection is set to `single`, it accepts a single `Date` object. Otherwise it is an array of `Date` objects. | `Date \| Date[]` | `undefined` | `false` |
| `formatOptions` | Sets the format options. | `Intl.DateTimeFormatOptions` | `{ month: 'long', weekday: 'narrow' }` | `false` |
| _`formatViews (removed)`_ | Controls whether the date components in the different calendar views should be formatted according to the provided locale and formatOptions. | `ICalendarFormattingViews` | `{ day: false, month: true, year: false }` | `false` |
| `hasHeader` | Gets/sets whether the calendar has header. The header is not displayed for `multi` selection. | `boolean` | `true` | `false` |
| `?headerOrientation` | Controls the orientation of the header. | `vertical \| horizontal` | `horizontal` | `true` |
| `?orientation` | Controls the orientation of the multiple months displayed in days view. | `vertical \| horizontal` | `horizontal` | `false` |
| `?visibleMonths(Count)` | Controls the number of months displayed in days view. | `number` | `1` | `false` |
| `hideOutsideDays (leading/trailing)` | Controls the visibility of the dates that do not belong to the current month. When `visibleMonths` is greater than 1 the outside days are not displayed. | `boolean` | `false` | `false` |
| `activeView` | Gets/sets the active view | `days \| months \| years` | `days` | `false` |
| `showWeekNumbers` | Show/hide the week numbers in the days-view display | `boolean` | `false` | `false` |
| `disabledDates` | Gets/sets the disabled dates descriptors. | `DateRangeDescriptor[]` | `undefined` | `false` |
| `specialDates` | Gets/sets the special dates descriptors. | `DateRangeDescriptor[]` | `undefined` | `false` |
| `resourceStrings` | Gets/sets the resource strings | `IgcCalendarResourceStrings` | `IgcCalendarResourceStringEN` | `false` |

### Methods
_None_

### Events
|Name|Description|Cancelable|Parameters|
|--|--|--|--|
| `igcChange` | Emitted when calendar changes its `value`. | `false` |  |
<!-- | `igcViewDateChange` | Emitted when `viewDate` changes. | `false` |  |
| `igcActiveViewChange` | Emitted when `activeView` changes. | `false` |  | -->

### Slots
|Name|Description|
|--|--|
| title | Renders the title of the calendar header. |

## <a name='test-scenarios'>4. Test Scenarios</a>

**Automation**

## Calendar Test Scenarios

1. . Verify a proper calendar model:
    - Scenario 1: 2021 September with first day set to Sunday.
    - Scenario 2: 2021 September with first day set to Sunday and extra week.
    - Scenario 3: 2021 September with first day set to Friday.
    - Scenario 4: Leap year tests.

2. Verify correct using of utility functions - leap year, timedelta, monthRange

3. Rendering of the calendar
    - Renders a calendar component successfully.
    - Setting calendar properties
        * Set multiple `visibleMonths` and verify the count.
        * Verify `showWeekNumbers` property is set correctly.
        * Verify calendar `orientation` is set correctly.
        * Verify `weekStart` is set correctly.
        * Verify `hideOutsideDays` property is set correctly.
        * Verify week day and month format is set correctly
    - Properly render calenadr DOM structure , year view, month view, day view

4. Calendar header
    - Verify show/hide calendar header.
    - Change calendar header title.
    - Verify calendar header orientation is set correctly.

5. Verify calendar select interactions
    - Single selection
    - Multiple selections
    - Range selections

6. Verify Keyboard navigation interactions
    - Scenario 1: `PageUp` / `PageDown`
    - Scenario 2: `Home` / `End` / `ENTER`
    - Scenario 3: ↑ / ↓ / ← / →

7. Should persist the focus when select date in the (next/prev) month.

8. Should change the focus when select date in the (next/prev) month, when multiple month views are displayed.

9. Disable dates
    - Verify dates are disabled for each DateRangeType - Before, After, Between, Specfic, Weekdays, Weekends.
    - Verify date is disabled when Between DateRangeType is used with the same date items. Example [new Date(2021, 9, 23), new Date(2021, 9, 23)].
    - Verify date range is disabled when Between DateRangeType is used with dates in switched order. Example [new Date(2021, 9, 28), new Date(2021, 9, 22)];
    - Verify overlapping ranges; Overlapping ranges should be merged.
    - Verify disable/enable whole year, month and week.
    - Verify disable/enable ranges across two years.

10. Multi View Calendar

    - Base Tests

        * Scenario 1: Component Should render properly when using monthsViewNumber property.
        * Scenario 2: Component Should render properly when using hideOutside days property.
        * Scenario 3: Should be able to change hideOutsideDays and monthsViewNumber runtime.
        * Verify headerOrientation can be vertical when monthsViewNumber is set.
        * Verify calendar can be vertical when monthsViewNumber is set.

    -  Multi View Calendar KB Navigation

        * Scenario 1: Should open years view, navigate through and select an year via KB, new month Should come at correct position.
        * Scenario 2: Should open months view, navigate through and select a month via KB, new month Should come at correct position.
        * Scenario 3: Should navigate to the first enabled date from the previous visible month when using Arrow Key Up.
        * Scenario 4: Should navigate to the first enabled date from the previous visible month when using Arrow Key Left.
        * Scenario 5: Should navigate to the first enabled date from the previous invisible month when using Arrow Key Up.
        * Scenario 6: Should navigate to the first enabled date from the previous invisibile month when using Arrow Key Left.
        * Scenario 7: Should navigate to the first enabled date from the next visible month when using Arrow Key Down.
        * Scenario 8: Should navigate to the first enabled date from the next invisiblee month when using Arrow Key Down.
        * Scenario 9: Should navigate to the first enabled date from the next visible month when using Arrow Key Right.
        * Scenario 10: Should navigate to the first enabled date from the next invisible month when using Arrow Key Right.
        * Scenario 11: Should preserve the active date on (shift) Page Up and Page Down.
        * Scenario 12: When clicking on year/month in the picker, new month should come at the corresponding position, not first `Shift + Tab` goes to arrow next element after last visible day
        * Scenario 13: `Page Up` + `Page Up`/`Page Down` + `Page Down` changes the view twice, does not lose focus after first change
    
    - Multi View Calendar Selection 
        *  Scenario 1: Selecting/Deselecting a date from a month view in multi selection should also select/deselect the date in another view that displays this date.
        * Scenario 2: When selection is multi and selecting dates should not create a range.
        * Scenario 3: Should change days view when selecting an outside day.
        * Verify that disabled dates cannot be selected when selection is single, range or multi.

11. Events
    - Verify `igcChange` event is emmited when day is selected.
    - Verify `igcActiveDateChange` event is emmited when active date is changed.
    - Verify `igcRangePreviewDateChange` event is emmited when date range is set.
    - Verify `igcOutsideDaySelected` event is emmited when selected date is not in the current selected month.


## <a name='accessibility'>5. Accessibility</a>

> **ARIA Support**

> **RTL Support**

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>7. References</a>
> **Specify all referenced external sources**
