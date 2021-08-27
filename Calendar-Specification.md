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
- Selected date/Current date/First date of the month view (not disabled)

> Note: Keep in mind that based on the enabled features and calendar views (Multi-view calendar), the tab stops will be increased.

### Behaviors
#### Tab press behavior:
- The tabbable elements are the `Navigation buttons*`, and based on the Calendar configuration the Selected date or Current date. The `selected date` takes precedence over the `current date`.
- If Multi-view is set, the navigation will go through all available `Navigation buttons*` for each calendar view.
- If multiple dates are selected, the kb navigation will go only through the first selected date.
- If range selection is selected, the kb navigation will go only though the first date part of the range selection.
- Disabled dates and special dates are not part of the tab execution sequence.
- If no selected/current date is present in the Calendar view the first month of the first (not disabled) visible date of the month view will be focused on `Tab key` press.

#### Arrow keys behavior:
Only the Calendar body is navigable with the arrow keys, as well as the Month and Year view. Use enter to perform day, month, and year selection.
- If disabled dates are present in the calendar body, these dates will be skipped or arrow keys navigation.
- Week numbers and weekday labels are not navigable with the arrow keys.
- Arrow keys navigation is used for the `Month view` and `Year view` component. Use `Enter key` to select a month/year.

*List:
- Navigation buttons - the buttons part of the top calendar view - Previous month button, Month selection button, Year selection button, Next month button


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
|&rarr; / &darr;| Navigating next from the last month will shift the months in the view by the number of month views displayed, and focus will move to first month in the view.|
|&larr; / &uarr;| Navigating back from the first month will shift the months in the view by one, and focus will stay in the first view.|

3.5. API

### Properties

|Name|Description|Type|Default value|Reflected|
|--|--|--|--|--|
| `weekStart` | Sets which day the week will start. | `sunday \| monday \| tuesday \| wednesday \| thursday \| friday \| saturday` | `sunday` | `false` |
| `locale` | Sets the locale used for formatting and displaying the dates in the calendar. | `string` | `en` | `false` |
| `selection` | Sets the type of selection in the calendar. | `single \| multi \| range` | `single` | `false` |
| `viewDate` | Sets the year/month that will be presented in the default view when the calendar renders. By default it is the first day in the current year/month. | `Date` | | `false` |
| `value` | Gets/sets the current value of the calendar widget. When selection is set to `single`, it accepts a single `Date` object. Otherwise it is an array of `Date` objects. | `Date \| Date[]` | `undefined` | `false` |
| `formatOptions` | Controls whether the date components in the different calendar views should be formatted according to the provided locale and formatOptions.| `Intl.DateTimeFormatOptions` | `{ day: 'numeric', month: 'short', weekday: 'short', year: 'numeric' }` | `false` |
| _`formatViews (remove)`_ | Controls whether the date components in the different calendar views should be formatted according to the provided locale and formatOptions. | `ICalendarFormattingViews` | `{ day: false, month: true, year: false }` | `false` |
| `hasHeader` | Gets/sets whether the calendar has header. The header is not displayed for `multi` selection. | `boolean` | `true` | `false` |
| `?headerOrientation` | Controls the orientation of the header. | `vertical \| horizontal` | `horizontal` | `true` |
| `?orientation` | Controls the orientation of the multiple months displayed in days view. | `vertical \| horizontal` | `horizontal` | `false` |
| `?visibleMonths(Count)` | Controls the number of months displayed in days view. | `number` | `1` | `false` |
| `hideOutsideDays (leading/trailing)` | Controls the visibility of the dates that do not belong to the current month. When `visibleMonths` is greater than 1 the outside days are not displayed. | `boolean` | `false` | `false` |
| `activeView` | Sets the active view | `days \| months \| years` | `days` | `false` |
| `showWeekNumbers` | Show/hide the week numbers in the days-view display | `boolean` | `false` | `false` |
| `disabledDates` | Gets/sets the disabled dates descriptors. | `DateRangeDescriptor[]` | `undefined` | `false` |
| `specialDates` | Gets/sets the special dates descriptors. | `DateRangeDescriptor[]` | `undefined` | `false` |
| `?resourceStrings` | | | | |

### Methods
_None_

### Events
|Name|Description|Cancelable|Parameters|
|--|--|--|--|
| `igcChange` | Emitted when calendar changes its `value`. | `false` |  |
<!-- | `igcViewDateChange` | Emitted when `viewDate` changes. | `false` |  |
| `igcActiveViewChange` | Emitted when `activeView` changes. | `false` |  | -->

## <a name='test-scenarios'>4. Test Scenarios</a>

**Automation**
* Scenario 1:
* scenario 2:

## <a name='accessibility'>5. Accessibility</a>

> **ARIA Support**

> **RTL Support**

## <a name='assumptions-and-limitations'>6. Assumptions and Limitations</a>
|Assumptions | Limitation Notes|
|--|--|
|  |  |

## <a name='references'>7. References</a>
> **Specify all referenced external sources**
