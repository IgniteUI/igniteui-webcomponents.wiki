# Color picker specification (DRAFT)

- [Color picker specification (DRAFT)](#color-picker-specification-draft)
  - [Owned By](#owned-by)
    - [Requires approval from:](#requires-approval-from)
    - [Signed off by:](#signed-off-by)
    - [Revision history](#revision-history)
  - [Overview](#overview)
    - [Acceptance criteria](#acceptance-criteria)
  - [User stories](#user-stories)
    - [End-user stories](#end-user-stories)
    - [Developer stories](#developer-stories)
  - [Functionality](#functionality)
    - [End-user experience](#end-user-experience)
    - [Developer experience](#developer-experience)
    - [Localization](#localization)
    - [Keyboard navigation](#keyboard-navigation)
  - [API](#api)
    - [Properties](#properties)
    - [Methods](#methods)
    - [Events](#events)
    - [Slots](#slots)
    - [CSS Shadow Parts](#css-shadow-parts)
    - [CSS Variables](#css-variables)
    - [CSS Custom States](#css-custom-states)
  - [Test scenarios](#test-scenarios)
    - [Automation](#automation)
  - [Accessibility](#accessibility)
    - [References](#references)
    - [RTL](#rtl)
  - [Assumptions and limitations](#assumptions-and-limitations)

## Owned By

Team Name: Design and Web Development

Developer name: Radoslav Karaivanov

Designer name:

### Requires approval from:

### Signed off by:

### Revision history

| Version | Author              | Date       | Description   |
| ------- | ------------------- | ---------- | ------------- |
| 1       | Radoslav Karaivanov | 2026-06-22 | Initial draft |

## Overview

The `igc-color-picker` component is a form-associated control that lets users pick and edit a color
through an interactive dropdown. The anchor displays a read-only input with a color preview thumb;
activating it opens a picker surface that contains a saturation/value gradient canvas, hue and alpha
sliders, format-aware numeric/hex inputs, an optional eye-dropper, a copy-to-clipboard action and an
optional grid of predefined swatches. The selected color is exposed as a string in one of three
formats (`hex`, `rgb`, `hsl`) and participates in standard HTML form submission and validation.

### Acceptance criteria

The `igc-color-picker` must:

- be WAI-ARIA compliant.
- participate in form association (submit its `value` under its `name`, support reset and
  validation through the form-associated lifecycle).
- parse and accept any valid CSS color string (hex, rgb/rgba, hsl/hsla and named colors) assigned to
  `value`.
- serialize its `value` consistently in the currently selected `format`.
- keep the gradient canvas marker, hue slider, alpha slider and numeric/hex inputs synchronized with
  the current color at all times.
- allow switching between `hex`, `rgb` and `hsl` formats without losing the represented color.
- optionally hide the format picker via `hide-formats`.
- render an eye-dropper action only when the platform `EyeDropper` API is available.
- copy the current color value to the clipboard on demand.
- render a predefined set of color swatches when supplied and apply a swatch on selection.
- close on outside click and on `Escape`, restoring focus to the anchor input.
- expose styling hooks for the slider tracks and the current color through CSS custom properties.

## User stories

### End-user stories

As an end-user I expect to be able to:

- open the picker from a clearly labelled input that previews the currently selected color.
- drag inside the gradient area to adjust saturation and brightness.
- drag the hue slider to change the base color and the alpha slider to change opacity.
- type an exact color value into the hex or RGB/HSL inputs.
- switch between hex, RGB and HSL representations.
- pick a color from anywhere on my screen using the eye-dropper (where supported).
- copy the selected color value to my clipboard.
- choose from a set of predefined swatches when they are provided.
- dismiss the picker with `Escape` or by clicking outside of it.

### Developer stories

As a developer I expect to be able to:

- bind the picker to a form by setting `name` and read/write its `value` as a string.
- choose the serialization `format` (`hex`, `rgb` or `hsl`) of the emitted value.
- provide a list of predefined `swatches`.
- hide the format radio buttons with the `hide-formats` attribute.
- disable the control and surface validation state through the standard form-associated API
  (`checkValidity`, `reportValidity`, `setCustomValidity`, `invalid`).
- programmatically open, close or toggle the picker.
- react to color changes through the `igcColorPicked`, `igcOpening`, `igcOpened`, `igcClosing` and
  `igcClosed` events.
- customize the hue/alpha slider tracks and the current color through CSS custom properties.

## Functionality

### End-user experience

> [Design Handoff](https://www.figma.com/design/RdH7Ndoku2zbujY2FN9bAt/Color-Picker-Component?m=auto&node-id=2134-2900&t=xPPuzZAPKarxiVyp-1)

### Developer experience

Developers place an `igc-color-picker` in markup and optionally bind it to a form via the `name`
attribute. The control renders a read-only `igc-input` anchor with a `#color-thumb` preview that
reflects the current color. Clicking the anchor toggles the picker dropdown, which is positioned by
an internal `igc-popover` (with `flip` and `shift` enabled).

The `value` property accepts any valid CSS color string. On assignment, the string is parsed into an
internal `ColorModel` that maintains synchronized RGB, HSL and HSV representations plus an alpha
channel. The form value is then re-serialized using the active `format` so that the externally
observable `value` is always normalized.

Inside the picker the user can:

1. Drag within the `igc-picker-canvas` gradient to set saturation (`s`) and value (`v`).
2. Drag the `hue` range input to set hue (`h`).
3. Drag the `alpha` range input to set opacity.
4. Edit the numeric/hex inputs directly. In `hex` format a single hex input is shown; in `rgb`/`hsl`
   format three channel inputs are shown (R/G/B or H/S/L) plus a dedicated alpha input.

Every interaction routes through a single `_updateColor()` path that updates the `--current-color`
custom property, re-serializes the form value, and (where appropriate) emits `igcColorPicked`. After
each change and on open, the canvas marker position is re-synchronized with the current color on the
next animation frame.

The `format` attribute selects the serialization and which inputs are rendered. Changing format
re-renders the inputs through `lit/directives/cache` and re-serializes the value without altering the
underlying color. The `hide-formats` attribute removes the format radio group.

The eye-dropper button is only rendered when `'EyeDropper' in globalThis`. Selecting a color through
it sets `value`, re-syncs the canvas and emits `igcColorPicked`. The copy button writes the current
value to the clipboard via `navigator.clipboard.writeText`.

When `swatches` is non-empty, a swatch grid is rendered; clicking a swatch reads the color from the
button's `aria-label`, assigns it to `value`, re-syncs the canvas and emits `igcColorPicked`.

The dropdown closes on outside click (via the root-click controller) and on `Escape`, returning focus
to the anchor input. As a form-associated element, the component supports value/state restoration:
`_restoreDefaultValue()` re-parses the default form value, updates the color and re-syncs the canvas.

### Localization

The static labels rendered inside the picker (format radios `Hex`/`RGB`/`HSL`, input labels
`R`/`G`/`B`/`H`/`S`/`L`/`A`/`Hex`, and the eye-dropper/copy titles) are currently hard-coded English
strings. Color values themselves are locale-independent CSS strings.

### Keyboard navigation

| Keys     | Description                                                                                                                   |
| -------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `Escape` | Closes the picker dropdown (when open) and returns focus to the anchor input.                                                 |
| `Arrow*` | When the gradient canvas marker is focused, moves the marker by one step in the pressed direction, updating saturation/value. |
| `Tab`    | Moves focus between the interactive elements inside the open picker (focus is trapped while open).                            |

## API

### Properties

| Property      | Attribute      | Reflect | Type                      | Default | Description                                                                                      |
| ------------- | -------------- | ------- | ------------------------- | ------- | ------------------------------------------------------------------------------------------------ |
| `value`       | `value`        | No      | `string`                  | `''`    | The current color, serialized in the active `format`. Accepts any valid CSS color string on set. |
| `label`       | `label`        | No      | `string \| undefined`     | —       | The label of the anchor input.                                                                   |
| `format`      | `format`       | No      | `'hex' \| 'rgb' \| 'hsl'` | `'hex'` | The output format used when serializing the `value` string.                                      |
| `swatches`    | —              | No      | `string[]`                | `[]`    | Predefined color swatches rendered as a selectable grid. Not reflected as an attribute.          |
| `hideFormats` | `hide-formats` | Yes     | `boolean`                 | `false` | Whether to hide the format picker radio buttons.                                                 |
| `open`        | `open`         | Yes     | `boolean`                 | `false` | The open state of the picker dropdown. _(inherited)_                                             |
| `name`        | `name`         | Yes     | `string`                  | —       | The name of the control for form submission. _(inherited, form-associated)_                      |
| `disabled`    | `disabled`     | Yes     | `boolean`                 | `false` | The disabled state of the control. _(inherited, form-associated)_                                |
| `invalid`     | `invalid`      | No      | `boolean`                 | `false` | Sets/returns the invalid (visual) state of the control. _(inherited, form-associated)_           |

### Methods

| Method              | Return type        | Description                                                                    |
| ------------------- | ------------------ | ------------------------------------------------------------------------------ |
| `show`              | `Promise<boolean>` | Opens the picker dropdown. _(inherited)_                                       |
| `hide`              | `Promise<boolean>` | Closes the picker dropdown. _(inherited)_                                      |
| `toggle`            | `Promise<boolean>` | Toggles the open state of the picker dropdown. _(inherited)_                   |
| `checkValidity`     | `boolean`          | Checks the validity of the control without showing a message. _(inherited)_    |
| `reportValidity`    | `boolean`          | Checks the validity of the control and reports it to the user. _(inherited)_   |
| `setCustomValidity` | `void`             | Sets a custom validation message. Pass an empty string to clear. _(inherited)_ |

### Events

| Event            | Cancelable | Type                  | Description                                                  |
| ---------------- | ---------- | --------------------- | ------------------------------------------------------------ |
| `igcColorPicked` | No         | `CustomEvent<string>` | Emitted when the color is changed within the picker surface. |
| `igcOpening`     | Yes        | `CustomEvent<void>`   | Emitted just before the picker dropdown is opened.           |
| `igcOpened`      | No         | `CustomEvent<void>`   | Emitted after the picker dropdown is opened.                 |
| `igcClosing`     | Yes        | `CustomEvent<void>`   | Emitted just before the picker dropdown is closed.           |
| `igcClosed`      | No         | `CustomEvent<void>`   | Emitted after the picker dropdown is closed.                 |

> Note: `igcInput` and `igcChange` are reserved in the event map for future value-input/commit
> semantics and are not currently emitted.

### Slots

None applicable. The component renders its own anchor input and picker surface; there are no
developer-projected slots.

### CSS Shadow Parts

| Part          | Description                                                                         |
| ------------- | ----------------------------------------------------------------------------------- |
| `picker`      | The picker dropdown surface containing the gradient, sliders, inputs and actions.   |
| `hue`         | The hue range slider.                                                               |
| `alpha`       | The alpha (opacity) range slider.                                                   |
| `inputs`      | The container of the format-aware numeric/hex inputs.                               |
| `eye-dropper` | The eye-dropper icon button (rendered only when the `EyeDropper` API is available). |
| `copy`        | The copy-to-clipboard icon button.                                                  |
| `swatches`    | The container of predefined color swatches.                                         |
| `swatch`      | An individual predefined color swatch button.                                       |

### CSS Variables

| Variable                 | Description                                                                                 |
| ------------------------ | ------------------------------------------------------------------------------------------- |
| `--current-color`        | The current color, applied to the preview thumb and slider thumbs. Updated on every change. |
| `--hue-slider-track`     | The background gradient of the hue slider track.                                            |
| `--alpha-slider-track`   | The layered background image of the alpha slider track (gradient over a checkerboard).      |
| `--alpha-track-position` | The `background-position` list applied to the alpha slider track layers.                    |
| `--alpha-track-size`     | The `background-size` list applied to the alpha slider track layers.                        |

### CSS Custom States

| State                | Description                                                                                  |
| -------------------- | -------------------------------------------------------------------------------------------- |
| `:state(ig-invalid)` | Applied to the host while the control is in an invalid state, via the form-associated mixin. |

## Test scenarios

### Automation

- Verify that the component renders and is accessible in the closed state (shadow DOM and light DOM
  a11y audits).
- Verify that the component renders and is accessible in the open state (shadow DOM and light DOM
  a11y audits).
- Verify default property values: `value` is `''`, `format` is `'hex'`, `hideFormats` is `false`,
  `swatches` is empty and `open` is `false`.
- Verify that `open` and `hide-formats` are reflected to the DOM.
- Verify that assigning a hex/rgb/rgba/hsl/hsla/named color string to `value` parses correctly and
  re-serializes in the active `format`.
- Verify that changing `format` re-serializes the existing color without changing the represented
  color, and swaps the rendered inputs (single hex vs. three channel inputs).
- Verify that editing the hex input updates the color and that editing each R/G/B and H/S/L input
  updates the corresponding channel.
- Verify that the alpha input and alpha slider update opacity and are reflected in the serialized
  value.
- Verify that dragging/keyboard-moving the gradient canvas marker updates saturation/value and emits
  `igcColorPicked`.
- Verify that moving the hue and alpha sliders updates the color, sets `--current-color`, and emits
  `igcColorPicked`.
- Verify that the canvas marker position is synchronized with the current color after open and after
  value changes.
- Verify that the eye-dropper button is rendered only when `EyeDropper` is available and that a
  successful pick updates `value` and emits `igcColorPicked`.
- Verify that the copy button writes the current value to the clipboard.
- Verify that swatches render only when provided and that clicking a swatch sets `value` and emits
  `igcColorPicked`.
- Verify that `hide-formats` removes the format radio group.
- Verify open/close behavior: `show`/`hide`/`toggle`, outside click, and `Escape` (which returns
  focus to the anchor input), including the `igcOpening`/`igcOpened`/`igcClosing`/`igcClosed` event
  sequence and cancelation of the cancelable events.
- Verify form association: the control submits its `value` under `name`, restores its default value on
  form reset, and respects `disabled`.
- Verify validation API: `checkValidity`, `reportValidity`, `setCustomValidity` and the `invalid`
  state behave as expected.

## Accessibility

The anchor is a read-only `igc-input` exposing the `label` to assistive technologies. The hue and
alpha sliders are native `input[type="range"]` elements labelled via `aria-label` (`Hue`, `Alpha`).
The gradient canvas marker is focusable and operable with the arrow keys. Format radios use the
`igc-radio-group`/`igc-radio` semantics, and the numeric/hex inputs carry visible labels. The copy
button exposes an `aria-label`, and each swatch button exposes its color via `aria-label`. While the
picker is open, focus is trapped within it through `igc-focus-trap`, and the inert picker content is
excluded from the tab order while closed.

### References

- [EyeDropper API](https://developer.mozilla.org/en-US/docs/Web/API/EyeDropper)
- [Clipboard.writeText()](https://developer.mozilla.org/en-US/docs/Web/API/Clipboard/writeText)
- [`input[type="range"]`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/range)
- [Form-associated custom elements (ElementInternals)](https://developer.mozilla.org/en-US/docs/Web/API/ElementInternals)
- [CSS Custom State Set](https://developer.mozilla.org/en-US/docs/Web/API/CustomStateSet)

### RTL

The component should work in a Right-To-Left context without additional setup or configuration. The
sliders and picker layout follow the document direction; color values are direction-independent.

## Assumptions and limitations

- The eye-dropper action is only available in browsers that implement the `EyeDropper` API; the
  button is omitted entirely otherwise.
- Copying to the clipboard depends on the `navigator.clipboard` API and a secure context; it silently
  no-ops where unavailable or denied.
- `value` accepts any valid CSS color string, but the externally observable value is always normalized
  to the active `format`; round-tripping an input string is not guaranteed to be byte-for-byte
  identical.
- Named colors are resolved through an `OffscreenCanvas` 2D context; environments without canvas
  support fall back to the default (black) color for unrecognized strings.
- Static UI labels inside the picker are not currently localized.
- The `igcInput` and `igcChange` events declared in the event map are reserved and not emitted by the
  current implementation.
