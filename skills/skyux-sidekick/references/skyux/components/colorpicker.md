---
Title: Colorpicker
Reference: https://developer.blackbaud.com/skyux/components/colorpicker
---

# Colorpicker

Colorpickers let users select a color using a variety of input methods.

## Usage

### Use when

Use colorpickers when users needs to visually select color values or specify specific hexadecimal or RGBa color values.

## Anatomy

### Colorpicker button

1

Label

2

Colorpicker button

3

Required field marker (optional)

4

Help inline button (optional)

5

Reset button  (optional)

6

Hint text  (optional)

![image](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/colorpicker/color-input-anatomy.b51be343.png)

### Colorpicker dropdown

1

Colorpicker canvas

2

Selected color swatch

3

Color slider

4

Hexadecimal input

5

RGBa inputs

6

Action buttons

7

Transparency slider (optional)

8

Preset color swatches (optional)

![image](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/colorpicker/colorpicker-anatomy.ff9efcfe.png)

## Options

### Required field marker

When a colorpicker is required, a red asterisk appears to the right of the label. It includes the appropriate ARIA attributes to support users of assistive technologies. For more information about required fields, see the [form design guidelines](../design/guidelines/form-design.md).

### Help inline button

When you need to supplement a colorpicker label with additional information but don't require persistent inline help, you can place a [help inline button](./help-inline.md) beside the label to invoke contextual user assistance.

### Reset button

To allow users to clear their color selection and revert to the default value, include the reset button.

### Hint text

To highlight important considerations about a colorpicker, use hint text. This persistent inline help can explain details such as:

- Consequences of a choice that may not be apparent
- Additional instructions or context, such as how data is used

### Transparency slider

To allow users to set a transparency level or alpha channel level, include the transparency slider.

### Preset color swatches

To present users with up to 12 colors to select directly, use preset color swatches.

### Stacked margin

For consistent vertical spacing when a colorpicker is immediately followed by another form input, use `stacked` to add a bottom margin that visually separates the file attachment from the form input under it. For more information about spacing on forms, see the [form layout guidelines](../design/guidelines/form-design.md#form-layout).

Don't use `stacked` when the colorpicker:

- Is the last input before a [field group](./field-group.md)
- Is the last input on a form

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/colorpicker/options-stacked.4dd5a37c.png)

## Related information

### Components

- [Field group](./field-group.md)
- [Help inline button](./help-inline.md)

### Guidelines

- [Form design](../design/guidelines/form-design.md)

## Installation

NPM package

`@skyux/colorpicker`[View in NPM](https://www.npmjs.com/package/@skyux/colorpicker) | [View in GitHub](https://github.com/blackbaud/skyux/blob/main/libs/components/colorpicker/src/lib/modules/colorpicker/colorpicker.module.ts#L20)

Install with NPM

`npm install --save-exact @skyux/colorpicker`

## SkyColorpickerModule

Type: Module

`import { SkyColorpickerModule } from '@skyux/colorpicker';`

## SkyColorpickerComponent

Type: Component

Selector: `sky-colorpicker`

The SKY UX-themed replacement for the HTML `input` element with `type="color"`. The value that users select is driven through the `ngModel` attribute specified on the `input` element.

### Inputs

#### `helpKey: string | undefined`

A help key that identifies the global help content to display. When specified along with `labelText`, a [help inline](./help-inline.md) button is placed beside the colorpicker label. Clicking the button invokes [global help](../learn/develop/global-help.md) as configured by the application. This property only applies when `labelText` is also specified.

#### `helpPopoverContent: string | TemplateRef<unknown> | undefined`

The content of the help popover. When specified along with `labelText`, a [help inline](./help-inline.md) button is added to the colorpicker label. The help inline button displays a [popover](./popover.md) when clicked using the specified content and optional title. This property only applies when `labelText` is also specified.

#### `helpPopoverTitle: string | undefined`

The title of the help popover. This property only applies when `helpPopoverContent` is also specified.

#### `hintText: string | undefined`

[Persistent inline help text](../design/guidelines/user-assistance.md#inline-help) that provides additional context to the user.

#### `label: string | undefined`

The ARIA label for the colorpicker. This sets the colorpicker's `aria-label` attribute [to support accessibility](./checkbox.md#accessibility) when the colorpicker does not include a visible label. If the colorpicker includes a visible label, use `labelledBy` instead.

Default: `"Select color value"`

#### `labelHidden: boolean`

Whether to hide `labelText` from view.

Default: `false`

#### `labelText: string | undefined`

The text to display as the colorpicker's label. Use this instead of a `label` element when the label is text-only. Specifying `labelText` also enables automatic error message handling for standard colorpicker errors.

#### `labelledBy: string | undefined`

The HTML element ID of the element that labels the colorpicker. This sets the colorpicker's `aria-labelledby` attribute [to support accessibility](./checkbox.md#accessibility). If the colorpicker does not include a visible label, use `label` instead.

#### `messageStream: Subject<SkyColorpickerMessage>`

The observable to send commands to the colorpicker. The commands should respect the `SkyColorpickerMessage` type.

#### `showResetButton: boolean`

Whether to display a reset button to let users return to the default color.

Default: `true`

#### `stacked: boolean`

Whether the colorpicker is stacked on another form component. When specified, the appropriate vertical spacing is automatically added to the text editor.

Default: `false`

### Outputs

#### `selectedColorApplied: EventEmitter<SkyColorpickerResult>`

Fires when users select **Apply** in the colorpicker to apply a color.

#### `selectedColorChanged: EventEmitter<SkyColorpickerOutput>`

Fires when users select a color in the colorpicker.

## SkyFormErrorComponent

Type: Component

Selector: `sky-form-error`

Displays default and custom form field error messages for form field components. Set `labelText` on the `SkyInputBoxComponent` to automatically display required, maximum length, minimum length, date, email, phone number, time, and URL errors. To display custom errors, include `sky-form-error` elements in the `SkyInputBoxComponent`.

### Inputs

#### `errorName: string`

Required

The name of the error.

#### `errorText: string`

Required

The error message to display.

## SkyColorpickerInputDirective

Type: Directive

Selector: `[skyColorpickerInput]`

Creates the colorpicker element and dropdown.

### Inputs

#### `skyColorpickerInput: SkyColorpickerComponent`

Required

Creates the colorpicker element and dropdown. Place this attribute on an `input` element or `button` element, wrap the element in a `sky-colorpicker` component, and set the attribute to the instance of the `sky-colorpicker` component.

#### `allowTransparency: boolean`

Whether to display a transparency slider for users to select transparency levels.

Default: `true`

#### `alphaChannel: string`

The type of transparency in the transparency slider.

Default: `"hex6"`

#### `initialColor: string`

The color that the reset button applies. When the form control has no value, the colorpicker displays this color, but the form control might not receive it until the user applies a color or selects the reset button. If your form needs a value before then, set it on the form control. If you do not set this property, the reset button returns the colorpicker to the first color that your app sets on the form control, or clears the colorpicker if your app has not set a color.

#### `outputFormat: string`

The format for the color when the colorpicker uses a native input element such as a standard text input or a button. This property accepts `rgba`, `hex`, or `hsla`, but we do not recommend using it because users never see or use its value. Instead, if you need to access this format value, see the demo for an example.

Default: `"rgba"`

#### `presetColors: string[]`

The array of colors to load as preset choices. The colorpicker displays the colors in a series of 12 boxes for users to select.

#### `returnFormat: string`

This property is deprecated and does not affect the colorpicker. We recommend against using it.

Default: `"rgba"`

## SkyColorpickerCmyk

Type: Interface

Colors specified as a combination of cyan, magenta, yellow, and black.

SkyColorpickerCmyk - TypeScript

    interface SkyColorpickerCmyk {
      cyan: number;
      key: number;
      magenta: number;
      yellow: number;
    }

### Properties

#### `cyan: number`

The percentage of cyan.

#### `key: number`

The percentage of black.

#### `magenta: number`

The percentage of magenta.

#### `yellow: number`

The percentage of yellow.

## SkyColorpickerHsla

Type: Interface

Colors specified as a combination of hue, saturation, and lightness with an alpha channel to set the opacity.

SkyColorpickerHsla - TypeScript

    interface SkyColorpickerHsla {
      alpha: number;
      hue: number;
      lightness: number;
      saturation: number;
    }

### Properties

#### `alpha: number`

The alpha channel to set the opacity.

#### `hue: number`

The hue, which is a degree on the color wheel from 0 to 360. 0 is red, 120 is green, and 240 is blue.

#### `lightness: number`

The lightness, which is a percentage value where 0 percent is black and 100 percent is white.

#### `saturation: number`

The saturation, which is a percentage value where 0 percent is a shade of gray and 100 percent is the full color.

## SkyColorpickerHsva

Type: Interface

Colors specified as a combination of hue, saturation, and value with an alpha channel to set the opacity.

SkyColorpickerHsva - TypeScript

    interface SkyColorpickerHsva {
      alpha: number;
      hue: number;
      saturation: number;
      value: number;
    }

### Properties

#### `alpha: number`

The alpha channel to set the opacity.

#### `hue: number`

The hue, which is a degree on the color wheel from 0 to 360. 0 is red, 120 is green, and 240 is blue.

#### `saturation: number`

The saturation, which is a percentage value where 0 percent is a shade of gray and 100 percent is the full color.

#### `value: number`

The brightness or intensity, which is a percentage value of the color where 0 is completely black and 100 is the brightest and reveals the most color.

## SkyColorpickerRgba

Type: Interface

Colors specified as a combination of red, green, and blue with an alpha channel to set the opacity.

SkyColorpickerRgba - TypeScript

    interface SkyColorpickerRgba {
      alpha: number;
      blue: number;
      green: number;
      red: number;
    }

### Properties

#### `alpha: number`

The alpha channel to set the opacity.

#### `blue: number`

The percentage of blue.

#### `green: number`

The percentage of green.

#### `red: number`

The percentage of red.

## SkyColorpickerOutput

Type: Interface

Describes the color that users select in the colorpicker.

SkyColorpickerOutput - TypeScript

    interface SkyColorpickerOutput {
      cmyk: SkyColorpickerCmyk;
      cmykText: string;
      hex: string;
      hsla: SkyColorpickerHsla;
      hslaText: string;
      hsva: SkyColorpickerHsva;
      rgba: SkyColorpickerRgba;
      rgbaText: string;
    }

### Properties

#### `cmyk: SkyColorpickerCmyk`

The CMYK values for the selected color.

#### `cmykText: string`

The CMYK text value for the selected color.

#### `hex: string`

The hex value for the selected color.

#### `hsla: SkyColorpickerHsla`

The HSLA values for the selected color.

#### `hslaText: string`

The HSLA text value for the selected color.

#### `hsva: SkyColorpickerHsva`

The HSVA values for the selected color.

#### `rgba: SkyColorpickerRgba`

The RGBA values for the selected color.

#### `rgbaText: string`

The RGBA text value for the selected color.

## SkyColorpickerResult

Type: Interface

Indicates the color that users apply when they select Apply in the colorpicker.

SkyColorpickerResult - TypeScript

    interface SkyColorpickerResult {
      color: SkyColorpickerOutput;
    }

### Properties

#### `color: SkyColorpickerOutput`

Describes the color that users select in the colorpicker.

## SkyColorpickerMessage

Type: Interface

Provides commands for the colorpicker through a message stream.

SkyColorpickerMessage - TypeScript

    interface SkyColorpickerMessage {
      type?: SkyColorpickerMessageType;
    }

### Properties

#### `type?: SkyColorpickerMessageType`

The message type.

## SkyColorpickerMessageType

Type: Enumeration

The commands to provide the colorpicker.

SkyColorpickerMessageType - TypeScript

    enum SkyColorpickerMessageType {
      Close = 3,
      Open = 0,
      Reset = 1,
      ToggleResetButton = 2,
    }

### Properties

#### `SkyColorpickerMessageType.Close`

Closes the colorpicker.

#### `SkyColorpickerMessageType.Open`

Opens the colorpicker.

#### `SkyColorpickerMessageType.Reset`

Resets the selection in the colorpicker.

#### `SkyColorpickerMessageType.ToggleResetButton`

Toggles whether to display a reset button beside the colorpicker.

SKY UX test harnesses are built upon Angular CDK component harnesses. For more information see the [Angular CDK component harness documentation](https://material.angular.io/cdk/test-harnesses/overview).

## SkyColorpickerHarness

Type: Class

`import { SkyColorpickerHarness } from '@skyux/colorpicker/testing';`

Harness for interacting with colorpicker components in tests.

### Methods

#### `clickColorpickerButton(): Promise<void>`

Clicks the colorpicker button.

#### Returns

`Promise<void>`

#### `clickHelpInline(): Promise<void>`

Clicks the help inline button.

#### Returns

`Promise<void>`

#### `clickResetButton(): Promise<void>`

Clicks the reset button. Throws an error if the reset button is hidden.

#### Returns

`Promise<void>`

#### `getAriaLabel(): Promise<string | null>`

Gets the colorpicker button's `aria-label`.

#### Returns

`Promise<string | null>`

#### `getAriaLabelledby(): Promise<string | null>`

Gets the colorpicker button's `aria-labelledby`

#### Returns

`Promise<string | null>`

#### `getColorpickerDropdown(): Promise<SkyColorpickerDropdownHarness>`

Gets the `SkyColorpickerDropdownHarness` for the colorpicker dropdown controlled by the colorpicker button. Throws an error if the dropdown is not open.

#### Returns

`Promise<SkyColorpickerDropdownHarness>`

#### `getCustomError(errorName: string): Promise<SkyFormErrorHarness>`

Gets the custom form error.

#### Parameters

##### `errorName: string`

#### Returns

`Promise<SkyFormErrorHarness>`

#### `getHelpPopoverContent(): Promise<string | undefined>`

Gets the help inline popover content.

#### Returns

`Promise<string | undefined>`

#### `getHelpPopoverTitle(): Promise<string | undefined>`

Gets the help inline popover title.

#### Returns

`Promise<string | undefined>`

#### `getHintText(): Promise<string>`

Gets the colorpicker component's hint text.

#### Returns

`Promise<string>`

#### `getLabelHidden(): Promise<boolean>`

Whether the colorpicker component's label is hidden.

#### Returns

`Promise<boolean>`

#### `getLabelText(): Promise<string>`

Gets the colorpicker component's label text.

#### Returns

`Promise<string>`

#### `hasError(errorName: string): Promise<boolean>`

Whether the custom error has fired.

#### Parameters

##### `errorName: string`

`errorName` of the custom error.

#### Returns

`Promise<boolean>`

#### `hasRequiredError(): Promise<boolean>`

Whether the required error has fired.

#### Returns

`Promise<boolean>`

#### `hasResetButton(): Promise<boolean>`

Whether the reset button is shown.

#### Returns

`Promise<boolean>`

#### `isColorpickerOpen(): Promise<boolean>`

Whether the colorpicker component is open.

#### Returns

`Promise<boolean>`

#### `isStacked(): Promise<boolean>`

Whether the colorpicker component is stacked.

#### Returns

`Promise<boolean>`

#### `SkyColorpickerHarness.with(filters: SkyColorpickerHarnessFilters): HarnessPredicate<SkyColorpickerHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyColorpickerHarness` that meets certain criteria

#### Parameters

##### `filters: SkyColorpickerHarnessFilters`

#### Returns

`HarnessPredicate<SkyColorpickerHarness>`

## SkyColorpickerHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkyColorpickerHarness` instances.

SkyColorpickerHarnessFilters - TypeScript

    interface SkyColorpickerHarnessFilters {
      dataSkyId?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## SkyColorpickerDropdownHarness

Type: Class

`import { SkyColorpickerDropdownHarness } from '@skyux/colorpicker/testing';`

Harness for interacting with colorpicker dropdown in tests.

### Methods

#### `allowsTransparency(): Promise<boolean>`

Whether transparency is allowed.

#### Returns

`Promise<boolean>`

#### `clickApplyButton(): Promise<void>`

Clicks the colorpicker dropdown apply button.

#### Returns

`Promise<void>`

#### `clickCancelButton(): Promise<void>`

Clicks the colorpicker dropdown cancel button.

#### Returns

`Promise<void>`

#### `clickPresetColorSwatch(swatchHex: string): Promise<void>`

Clicks a specified swatch in the color preset section.

#### Parameters

##### `swatchHex: string`

Hex code of the swatch to click.

#### Returns

`Promise<void>`

#### `getPresetColorSwatches(): Promise<string[]>`

Gets an array of the hex codes of the preset color swatches.

#### Returns

`Promise<string[]>`

#### `setAlphaValue(value: string): Promise<void>`

Enters a value into the alpha input box.

#### Parameters

##### `value: string`

A decimal value from 0-1.

#### Returns

`Promise<void>`

#### `setBlueValue(value: string): Promise<void>`

Enters a value into the blue input box.

#### Parameters

##### `value: string`

A value from 0-255

#### Returns

`Promise<void>`

#### `setGreenValue(value: string): Promise<void>`

Enters a value into the green input box.

#### Parameters

##### `value: string`

A value from 0-255

#### Returns

`Promise<void>`

#### `setHexValue(value: string): Promise<void>`

Enters a value into the hex input box.

#### Parameters

##### `value: string`

A hex value

#### Returns

`Promise<void>`

#### `setRedValue(value: string): Promise<void>`

Enters a value into the red input box.

#### Parameters

##### `value: string`

A value from 0-255

#### Returns

`Promise<void>`

#### `SkyColorpickerDropdownHarness.with(filters: SkyColorpickerDropdownHarnessFilters): HarnessPredicate<SkyColorpickerDropdownHarness>`

#### Parameters

##### `filters: SkyColorpickerDropdownHarnessFilters`

#### Returns

`HarnessPredicate<SkyColorpickerDropdownHarness>`

## SkyColorpickerDropdownHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkyColorpickerDropdownHarness` instances.

SkyColorpickerDropdownHarnessFilters - TypeScript

    interface SkyColorpickerDropdownHarnessFilters {
      dataSkyId?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## SkyFormErrorHarness

Type: Class

`import { SkyFormErrorHarness } from '@skyux/forms/testing';`

### Methods

#### `getErrorName(): Promise<string | null>`

Gets the error name.

#### Returns

`Promise<string | null>`

#### `getErrorText(): Promise<string | null>`

Gets the error text.

#### Returns

`Promise<string | null>`

#### `SkyFormErrorHarness.with(filters: SkyFormErrorHarnessFilters): HarnessPredicate<SkyFormErrorHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyFormErrorHarness` that meets certain criteria

#### Parameters

##### `filters: SkyFormErrorHarnessFilters`

#### Returns

`HarnessPredicate<SkyFormErrorHarness>`

## SkyFormErrorHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkyFormErrorHarness` instances.

SkyFormErrorHarnessFilters - TypeScript

    interface SkyFormErrorHarnessFilters {
      dataSkyId?: string | RegExp;
      errorName?: string;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

#### `errorName?: string`

The name of the error.

## SkyIconHarness

Type: Class

`import { SkyIconHarness } from '@skyux/icon/testing';`

Harness for interacting with an icon component in tests.

### Methods

#### `getIconName(): Promise<string | undefined>`

Gets the icon name.

#### Returns

`Promise<string | undefined>`

#### `getIconSize(): Promise<string>`

Gets the icon size.

#### Returns

`Promise<string>`

#### `getVariant(): Promise<string>`

Gets if the icon is a variant.

#### Returns

`Promise<string>`

#### `SkyIconHarness.with(filters: SkyIconHarnessFilters): HarnessPredicate<SkyIconHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyIconHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyIconHarnessFilters`

#### Returns

`HarnessPredicate<SkyIconHarness>`

## SkyIconHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of [SkyIconHarness](./colorpicker.md#class_sky-icon-harness) instances.

SkyIconHarnessFilters - TypeScript

    interface SkyIconHarnessFilters {
      dataSkyId?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## Code Examples

### Basic example

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { FormBuilder, FormControl, FormGroup, ReactiveFormsModule, ValidationErrors } from '@angular/forms';
import { SkyColorpickerModule, SkyColorpickerOutput } from '@skyux/colorpicker';
import { SkyButton, SkyFormErrorModule } from '@skyux/forms';

interface DemoForm {
  favoriteColor: FormControl<SkyColorpickerOutput | string>;
}

function isColorpickerOutput(value: unknown): value is SkyColorpickerOutput {
  return !!(value && typeof value === 'object' && 'rgba' in value);
}

/**
 * @title Basic example
 */
@Component({
  selector: 'app-colorpicker-basic-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [ReactiveFormsModule, SkyButton, SkyColorpickerModule, SkyFormErrorModule],
})
export class ColorpickerBasicExampleComponent {
  protected favoriteColor: FormControl<SkyColorpickerOutput | string>;
  protected formGroup: FormGroup<DemoForm>;

  protected swatches: string[] = ['#BD4040', '#617FC2', '#60AC68', '#3486BA', '#E87134', '#DA9C9C'];

  constructor() {
    this.favoriteColor = new FormControl('#f00', {
      nonNullable: true,
      validators: [
        (control): ValidationErrors | null => {
          return isColorpickerOutput(control.value) && control.value.rgba.alpha < 0.8 ? { opaque: true } : null;
        },
      ],
    });

    this.formGroup = inject(FormBuilder).group<DemoForm>({
      favoriteColor: this.favoriteColor,
    });
  }

  protected onSelectedColorChanged(args: SkyColorpickerOutput): void {
    console.log('Reactive form color changed:', args);
  }

  protected submit(): void {
    const controlValue = this.favoriteColor.value;
    const favoriteColor = isColorpickerOutput(controlValue) ? controlValue.hex : controlValue;

    alert('Your favorite color is: \n' + favoriteColor);
  }
}
```

#### example.component.html

```html
<form [formGroup]="formGroup" (ngSubmit)="submit()">
  <sky-colorpicker
    #colorPicker
    data-sky-id="favorite-color"
    labelText="What is your favorite color?"
    hintText="Pick a color with at least 80% opacity."
    [stacked]="true"
    (selectedColorChanged)="onSelectedColorChanged($event)"
  >
    <input formControlName="favoriteColor" type="text" [presetColors]="swatches" [skyColorpickerInput]="colorPicker" />
    @if (favoriteColor.errors?.['opaque']) {
    <sky-form-error errorName="opaque" errorText="Color must have at least 80% opacity." />
    }
  </sky-colorpicker>

  <sky-button buttonStyle="primary" buttonType="submit" labelText="Submit" />
</form>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyColorpickerHarness } from '@skyux/colorpicker/testing';

import { ColorpickerBasicExampleComponent } from './example.component';

describe('Basic colorpicker example', () => {
  async function setupTest(options: { dataSkyId: string }): Promise<{
    harness: SkyColorpickerHarness;
    fixture: ComponentFixture<ColorpickerBasicExampleComponent>;
  }> {
    const fixture = TestBed.createComponent(ColorpickerBasicExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const harness = await loader.getHarness(SkyColorpickerHarness.with({ dataSkyId: options.dataSkyId }));

    fixture.detectChanges();
    await fixture.whenStable();

    return { harness, fixture };
  }

  async function triggerOpaqueError(
    harness: SkyColorpickerHarness,
    fixture: ComponentFixture<ColorpickerBasicExampleComponent>,
  ): Promise<void> {
    await harness.clickColorpickerButton();
    const dropdown = await harness.getColorpickerDropdown();
    await dropdown.setAlphaValue('.2');
    await dropdown.clickApplyButton();
    fixture.detectChanges();

    await expectAsync(harness.hasError('opaque')).toBeResolvedTo(true);
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [ColorpickerBasicExampleComponent],
    });
  });

  it('should have the initial values set', async () => {
    const { harness } = await setupTest({ dataSkyId: 'favorite-color' });

    await expectAsync(harness.getLabelText()).toBeResolvedTo('What is your favorite color?');
    await expectAsync(harness.getHintText()).toBeResolvedTo('Pick a color with at least 80% opacity.');
  });

  it('should throw an error if a low opacity color is selected', async () => {
    const { harness, fixture } = await setupTest({
      dataSkyId: 'favorite-color',
    });

    await triggerOpaqueError(harness, fixture);
  });

  it('should set custom form error details', async () => {
    const { harness, fixture } = await setupTest({
      dataSkyId: 'favorite-color',
    });

    await triggerOpaqueError(harness, fixture);

    const customFormError = await harness.getCustomError('opaque');

    await expectAsync(customFormError.getErrorText()).toBeResolvedTo('Color must have at least 80% opacity.');
  });
});
```

### Interact with a colorpicker programmatically

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import {
  FormBuilder,
  FormControl,
  FormGroup,
  FormsModule,
  ReactiveFormsModule,
  ValidationErrors,
} from '@angular/forms';
import {
  SkyColorpickerMessage,
  SkyColorpickerMessageType,
  SkyColorpickerModule,
  SkyColorpickerOutput,
} from '@skyux/colorpicker';
import { SkyButton, SkyFormErrorModule } from '@skyux/forms';

import { Subject } from 'rxjs';

interface DemoForm {
  favoriteColor: FormControl<SkyColorpickerOutput | string>;
}

function isColorpickerOutput(value: unknown): value is SkyColorpickerOutput {
  return !!(value && typeof value === 'object' && 'rgba' in value);
}

/**
 * @title Interact with a colorpicker programmatically
 */
@Component({
  selector: 'app-colorpicker-programmatic-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [FormsModule, ReactiveFormsModule, SkyButton, SkyColorpickerModule, SkyFormErrorModule],
})
export class ColorpickerProgrammaticExampleComponent {
  protected colorpickerController = new Subject<SkyColorpickerMessage>();
  protected favoriteColor: FormControl<SkyColorpickerOutput | string>;
  protected formGroup: FormGroup<DemoForm>;
  protected showResetButton = false;

  constructor() {
    this.favoriteColor = new FormControl('#f00', {
      nonNullable: true,
      validators: [
        (control): ValidationErrors | null => {
          return isColorpickerOutput(control.value) && control.value.rgba.alpha < 0.8 ? { opaque: true } : null;
        },
      ],
    });

    this.formGroup = inject(FormBuilder).group<DemoForm>({
      favoriteColor: this.favoriteColor,
    });
  }

  protected openColorpicker(): void {
    this.#sendMessage(SkyColorpickerMessageType.Open);
  }

  protected resetColorpicker(): void {
    this.#sendMessage(SkyColorpickerMessageType.Reset);
  }

  protected toggleResetButton(): void {
    this.#sendMessage(SkyColorpickerMessageType.ToggleResetButton);
  }

  #sendMessage(type: SkyColorpickerMessageType): void {
    this.colorpickerController.next({ type });
  }
}
```

#### example.component.html

```html
<form class="sky-theme-margin-bottom-xxl" [formGroup]="formGroup">
  <sky-colorpicker
    #colorPicker
    labelText="What is your favorite color?"
    hintText="Pick a color with at least 80% opacity."
    [messageStream]="colorpickerController"
    [showResetButton]="showResetButton"
    [stacked]="true"
  >
    <input formControlName="favoriteColor" type="text" [skyColorpickerInput]="colorPicker" />
    @if (favoriteColor.errors?.['opaque']) {
    <sky-form-error errorName="opaque" errorText="Color must have at least 80% opacity." />
    }
  </sky-colorpicker>
</form>

<sky-button class="sky-theme-margin-right-s" labelText="Open colorpicker" (buttonClick)="openColorpicker()" />

<sky-button class="sky-theme-margin-right-s" labelText="Reset colorpicker" (buttonClick)="resetColorpicker()" />

<sky-button class="sky-theme-margin-right-s" labelText="Toggle reset button" (buttonClick)="toggleResetButton()" />
```

### Colorpicker with help key

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { FormBuilder, FormControl, FormGroup, ReactiveFormsModule, ValidationErrors } from '@angular/forms';
import { SkyColorpickerModule, SkyColorpickerOutput } from '@skyux/colorpicker';
import { SkyButton, SkyFormErrorModule } from '@skyux/forms';

interface DemoForm {
  favoriteColor: FormControl<SkyColorpickerOutput | string>;
}

function isColorpickerOutput(value: unknown): value is SkyColorpickerOutput {
  return !!(value && typeof value === 'object' && 'rgba' in value);
}

/**
 * @title Colorpicker with help key
 */
@Component({
  selector: 'app-colorpicker-help-key-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [ReactiveFormsModule, SkyButton, SkyColorpickerModule, SkyFormErrorModule],
})
export class ColorpickerHelpKeyExampleComponent {
  protected favoriteColor: FormControl<SkyColorpickerOutput | string>;
  protected formGroup: FormGroup<DemoForm>;

  protected swatches: string[] = ['#BD4040', '#617FC2', '#60AC68', '#3486BA', '#E87134', '#DA9C9C'];

  constructor() {
    this.favoriteColor = new FormControl('#f00', {
      nonNullable: true,
      validators: [
        (control): ValidationErrors | null => {
          return isColorpickerOutput(control.value) && control.value.rgba.alpha < 0.8 ? { opaque: true } : null;
        },
      ],
    });

    this.formGroup = inject(FormBuilder).group<DemoForm>({
      favoriteColor: this.favoriteColor,
    });
  }

  protected onSelectedColorChanged(args: SkyColorpickerOutput): void {
    console.log('Reactive form color changed:', args);
  }

  protected submit(): void {
    const controlValue = this.favoriteColor.value;
    const favoriteColor = isColorpickerOutput(controlValue) ? controlValue.hex : controlValue;

    alert('Your favorite color is: \n' + favoriteColor);
  }
}
```

#### example.component.html

```html
<form [formGroup]="formGroup" (ngSubmit)="submit()">
  <sky-colorpicker
    #colorPicker
    data-sky-id="favorite-color"
    labelText="What is your favorite color?"
    helpKey="color-help"
    hintText="Pick a color with at least 80% opacity."
    [stacked]="true"
    (selectedColorChanged)="onSelectedColorChanged($event)"
  >
    <input formControlName="favoriteColor" type="text" [presetColors]="swatches" [skyColorpickerInput]="colorPicker" />
    @if (favoriteColor.errors?.['opaque']) {
    <sky-form-error errorName="opaque" errorText="Color must have at least 80% opacity." />
    }
  </sky-colorpicker>

  <sky-button buttonStyle="primary" buttonType="submit" labelText="Submit" />
</form>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyColorpickerHarness } from '@skyux/colorpicker/testing';
import { SkyHelpTestingController, SkyHelpTestingModule } from '@skyux/core/testing';

import { ColorpickerHelpKeyExampleComponent } from './example.component';

describe('Basic colorpicker example', () => {
  async function setupTest(options: { dataSkyId: string }): Promise<{
    harness: SkyColorpickerHarness;
    fixture: ComponentFixture<ColorpickerHelpKeyExampleComponent>;
    helpController: SkyHelpTestingController;
  }> {
    const fixture = TestBed.createComponent(ColorpickerHelpKeyExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const helpController = TestBed.inject(SkyHelpTestingController);

    const harness = await loader.getHarness(SkyColorpickerHarness.with({ dataSkyId: options.dataSkyId }));

    fixture.detectChanges();
    await fixture.whenStable();

    return { harness, fixture, helpController };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [ColorpickerHelpKeyExampleComponent, SkyHelpTestingModule],
    });
  });

  it('should have the initial values set', async () => {
    const { harness } = await setupTest({ dataSkyId: 'favorite-color' });

    await expectAsync(harness.getLabelText()).toBeResolvedTo('What is your favorite color?');
    await expectAsync(harness.getHintText()).toBeResolvedTo('Pick a color with at least 80% opacity.');
  });

  it('should throw an error if a low opacity color is selected', async () => {
    const { harness, fixture } = await setupTest({
      dataSkyId: 'favorite-color',
    });

    await harness.clickColorpickerButton();
    await expectAsync(harness.isColorpickerOpen()).toBeResolvedTo(true);

    const dropdown = await harness.getColorpickerDropdown();

    await dropdown.setAlphaValue('.2');
    await dropdown.clickApplyButton();
    fixture.detectChanges();

    await expectAsync(harness.hasError('opaque')).toBeResolvedTo(true);
  });

  it('should have the correct help key', async () => {
    const { harness, helpController } = await setupTest({
      dataSkyId: 'favorite-color',
    });

    await harness.clickHelpInline();

    helpController.expectCurrentHelpKey('color-help');
  });
});
```

### Initial color

#### example.ts (primary file)

```typescript
import { Component } from '@angular/core';
import { FormControl, ReactiveFormsModule } from '@angular/forms';
import { SkyColorpickerModule, SkyColorpickerOutput } from '@skyux/colorpicker';

/**
 * @title Initial color
 */
@Component({
  selector: 'app-colorpicker-initial-color-example',
  templateUrl: './example.html',
  imports: [ReactiveFormsModule, SkyColorpickerModule],
})
export class ColorpickerInitialColorExample {
  public readonly backgroundColor = new FormControl<SkyColorpickerOutput | null>(null);

  protected readonly swatches = ['#BD4040', '#617FC2', '#60AC68', '#E87134'];
}
```

#### example.html

```html
<sky-colorpicker
  #colorPicker
  data-sky-id="background-color"
  labelText="Background color"
  hintText="Select reset to return to the default color."
>
  <input
    initialColor="#3486BA"
    type="text"
    [formControl]="backgroundColor"
    [presetColors]="swatches"
    [skyColorpickerInput]="colorPicker"
  />
</sky-colorpicker>
```

#### example.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyColorpickerHarness } from '@skyux/colorpicker/testing';
import { provideNoopSkyAnimations } from '@skyux/core';

import { ColorpickerInitialColorExample } from './example';

describe('Colorpicker initial color example', () => {
  async function setupTest(): Promise<{
    fixture: ComponentFixture<ColorpickerInitialColorExample>;
    harness: SkyColorpickerHarness;
  }> {
    const fixture = TestBed.createComponent(ColorpickerInitialColorExample);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const harness = await loader.getHarness(SkyColorpickerHarness.with({ dataSkyId: 'background-color' }));

    fixture.detectChanges();
    await fixture.whenStable();

    return { fixture, harness };
  }

  async function applyPresetColor(harness: SkyColorpickerHarness, swatchHex: string): Promise<void> {
    await harness.clickColorpickerButton();
    const dropdown = await harness.getColorpickerDropdown();
    await dropdown.clickPresetColorSwatch(swatchHex);
    await dropdown.clickApplyButton();
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [ColorpickerInitialColorExample],
      providers: [provideNoopSkyAnimations()],
    });
  });

  it('should apply the color the user selects', async () => {
    const { fixture, harness } = await setupTest();

    await applyPresetColor(harness, '#BD4040');

    expect(fixture.componentInstance.backgroundColor.value?.hex).toBe('#bd4040');
  });

  it('should return to the initial color when the user resets the colorpicker', async () => {
    const { fixture, harness } = await setupTest();

    await applyPresetColor(harness, '#BD4040');
    await harness.clickResetButton();

    expect(fixture.componentInstance.backgroundColor.value?.hex).toBe('#3486ba');
  });
});
```
