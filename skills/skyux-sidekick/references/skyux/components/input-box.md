---
Title: Input box
Reference: https://developer.blackbaud.com/skyux/components/input-box
---

# Input box

Input boxes wrap data entry elements to provide styling, ordering, and positioning within forms.

## Usage

### Use when

Use input boxes when users need to enter data on forms. Input boxes provide styling for data entry elements, such as basic text fields, text areas, and SKY UX components.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/input-box/input-box-usage-1.9ca7d4e4.png)

Do use input boxes to style data entry elements.

Use input boxes when forms include native HTML elements for text and selection, such as `<input>`, `<select>`, and `<textarea>`. To determine whether to use the HTML `<select>` element or a SKY UX component, see the [form design guidelines](../design/guidelines/form-design.md).

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/input-box/input-box-usage-2.e36a2aa5.png)

Do use input boxes to style HTML elements.

Use input boxes when forms include SKY UX components, such as [country fields](./country-field.md), [datepickers](./datepicker.md), [lookup fields](./lookup.md), [phone fields](./phone-field.md), and [timepickers](./timepicker.md).

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/input-box/input-box-usage-3.09f692ae.png)

Do use input boxes to style SKY UX components.

## Anatomy

1

Label

2

Input field

3

Required field marker (optional)

4

Help inline button (optional)

5

Hint text (optional)

![image](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/input-box/input-box-anatomy.54376094.png)

## Options

### Required field marker

When an input is required, a red asterisk appears to the right of the label. It includes the appropriate ARIA attributes to support users of assistive technologies. For more information about required fields, see the [form design guidelines](../design/guidelines/form-design.md#validation-and-error-handling).

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/input-box/input-box-options-required.a56e4331.png)

### Help inline button

When you need to supplement an input box label with additional information but don't require persistent inline help, you can place a [help inline button](./help-inline.md) beside the label to invoke contextual user assistance.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/input-box/input-box-options-help-button.361ba22c.png)

### Hint text

To highlight important considerations about an input, use hint text. This persistent inline help can explain details such as:

- The correct format
- Any constraints on the input
- Additional instructions or context, such as how data is used

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/input-box/input-box-options-hint-text.236b9659.png)

Do use hint text to explain how to enter data.

### Character count indicator

When users are likely to exceed a character limit, use a character count indicator. It displays the number of characters users enter, the character limit, and a danger icon if they exceed the limit. Indicators are useful when technical requirements lead to restrictive character limits and free-form user entries might be too long. If users are unlikely to reach character limits, don't use character count indicators.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/input-box/input-box-options-count.67421599.png)

Do use character count indicators when users are likely to exceed character limits.

### Stacked margin

For consistent vertical spacing when a form input is immediately followed by another form input, use `stacked` to add a bottom margin that visually separates the form input from the form input under it. For more information about spacing on forms, see the [form layout guidelines](../design/guidelines/form-design.md#form-layout).

Don't use `stacked` when the form input:

- Is the last input before a [field group](./field-group.md)
- Is the last input on a form
- Is followed by one or more conditional fields (use `sky-theme-margin-bottom-s` instead for closely related fields)

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/input-box/input-box-options-stacked.170f20ef.png)

### Suggested text

To provide suggested text that helps users with data entry on common fields, you can use the HTML `autocomplete` attribute. Place this attribute on `input`, `textarea`, and `select` elements instead of using the [SKY UX autocomplete component](./autocomplete.md).

Browsers provide suggested text based on previous entries, so `autocomplete` is most helpful for personal information, such as names and addresses, that users enter in multiple places. Don't use `autocomplete` when browsers are unlikely to provide useful suggested text, such as for fields that request information about other users.

## Behavior and states

### Errors

When an input is in an error state, it provides visual indication with a red border and displays an error message under the input. For users of assistive technologies, the message is also read out and programmatically associated with the input. For more information, see the [error-handling guidelines](../design/guidelines/error-handling.md).

## Content

Make input labels succinct and descriptive. Use nouns for input labels. Don't use verbs or questions.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/input-box/input-box-content-1.ca49c946.png)

Don't use full sentences or questions for input labels.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/input-box/input-box-content-2.483192c1.png)

Do use succinct input labels.

## Layout

Input boxes are most common inside [modals](./modal.md) and follow [form design guidelines](../design/guidelines/form-design.md). For two-column or three-column layouts, use fluid grid's small gutters [spacing option](../design/styles/spacing.md) to apply vertical and horizontal padding evenly.

## Related information

### Components

- [Country field](./country-field.md)
- [Datepicker](./datepicker.md)
- [Field group](./field-group.md)
- [Fluid grid](./fluid-grid.md)
- [Help inline button](./help-inline.md)
- [Lookup](./lookup.md)
- [Modal](./modal.md)
- [Phone field](./phone-field.md)
- [Timepicker](./timepicker.md)

### Guidelines

- [Error handling](../design/guidelines/error-handling.md)
- [Form design](../design/guidelines/form-design.md)
- [Spacing](../design/styles/spacing.md)

## Installation

NPM package

`@skyux/forms`[View in NPM](https://www.npmjs.com/package/@skyux/forms) | [View in GitHub](https://github.com/blackbaud/skyux/blob/main/libs/components/forms/src/lib/modules/input-box/input-box.module.ts#L37)

Install with NPM

`npm install --save-exact @skyux/forms`

## Basic usage

Input boxes usually consist of a text label and a form element, such as `input`, `select`, or `textarea`. The input box component handles the majority of use cases by detecting the form element inside it and rendering the the rest of the component based on its inputs. For instance, specifying `labelText` renders a `label` element and associates it with the form element by assigning a unique ID to the form element's `id` attribute and the `label` element's `for` attribute.

Other features of input box include:

- Providing a character count indicator through the `characterLimit` input.
- Adding a [SKY UX help inline](./help-inline.md) button that opens a [SKY UX popover](./popover.md).
- Displaying a red asterisk (\*) next to the label of required fields based on the input's `ngModel`   `required` property or `FormControl`   [required](https://angular.io/api/forms/RequiredValidator) validator.
- Displaying errors for well-known validators, including the built-in Angular [max length](https://angular.io/api/forms/MaxLengthValidator), [min length](https://angular.io/api/forms/MinLengthValidator), and [required](https://angular.io/api/forms/RequiredValidator) validators; built-in SKY UX [email](./email-validation.md) and [URL](./email-validation.md) validators; and the validators added by the SKY UX [datepicker](./datepicker.md), [phone field](./phone-field.md), and [timepicker](./timepicker.md) components and directives. These errors render inside an [ARIA live](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Live_Regions) region and are associated with the input element using `aria-errormessage` for accessibility.
- Adding the appropriate [vertical spacing CSS class](../design/styles/spacing.md#vertical-spacing) for displaying an input box above another input box.

## Advanced usage

For more complex scenarios, each component can be specified individually inside the `sky-input-box` element, and the input box component will place it in the correct location.

- To use a form element other than an `input`, `select`, or `textarea` element, or to have full control over the input element, include the `sky-form-control` class on the element. You will be responsible for displaying error messages, adding a `label` element and associating it to the input, etc.
- To specify your own `label` element, or to use an element other than `label`, include the `sky-control-label` class on the element.
- To display a `sky-help-inline` component with your own click handler, or to use another component to display inline help, include the `sky-control-help` class on the element.
- To display custom validation error messages under the input, include a `sky-form-error` element. Use `@if` to determine whether to display the validation message based on the input value. These error messages render in the ARIA live region after any errors are detected by input box.

## SkyInputBoxModule

Type: Module

`import { SkyInputBoxModule } from '@skyux/forms';`

## SkyInputBoxComponent

Type: Component

Selector: `sky-input-box`

A wrapper component that provides styling and accessibility to form elements.

### Inputs

#### `characterLimit: number | undefined`

The character limit for the input box. If users exceed the limit, the input box's form control becomes invalid and the property adds [Validators.maxLength](https://angular.dev/api/forms/Validators). The validation error message and screen reader announcement use `labelText`. This property also displays a character count indicator in the top right with the number of characters that users enter, the character limit, and a danger icon if users exceed the limit. If users are unlikely to exceed a character limit, use `Validators.maxLength` directly instead with a `maxLength` attribute on the input element.

#### `disabled: boolean | undefined`

Whether to visually highlight the input box as disabled. To disable the input box's input element, use the HTML `disabled` attribute or the Angular `FormControl.disabled` property. If the input element is mapped to an Angular form control (e.g. `formControlName`, `ngModel`, etc.), "disabled" styles are applied automatically; if the input element is not associated with an Angular form control, the `disabled` property on the input box must be set to `true` to visually indicate the disabled state on the input box.

Default: `false`

#### `hasErrors: boolean | undefined`

Whether to visually highlight the input box in an error state. If not specified, the input box displays in an error state when either the `ngModel` or the Angular `FormControl` contains an error.

Default: `undefined`

#### `helpKey: string | undefined`

A help key that identifies the global help content to display. When specified along with `labelText`, a [help inline](./help-inline.md) button is placed beside the input box label. Clicking the button invokes [global help](../learn/develop/global-help.md) as configured by the application. This property only applies when `labelText` is also specified.

#### `helpPopoverContent: string | TemplateRef<unknown> | undefined`

The content of the help popover. When specified along with `labelText`, a [help inline](./help-inline.md) button is added to the input box label. The help inline button displays a [popover](./popover.md) when clicked using the specified content and optional title. This property only applies when `labelText` is also specified.

#### `helpPopoverTitle: string | undefined`

The title of the help popover. This property only applies when `helpPopoverContent` is also specified.

#### `hintText: string | undefined`

[Persistent inline help text](../design/guidelines/user-assistance.md#inline-help) that provides additional context to the user.

#### `labelText: string | undefined`

The text to display as the input's label and in known validation error messages. The label will automatically be associated with the `input`, `select`, `textarea`, or compatible SKY UX component included in the input box.

#### `stacked: BooleanInput`

Whether the input box is stacked on another input box. When specified, the appropriate vertical spacing is automatically added to the input box.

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

## SkyInputBoxButton

Type: Component Preview

Selector: `sky-input-box-button`

Specifies a button to display next to the input in an input box.

### Inputs

#### `iconName: InputSignal<string>`

Required

The name of the icon to display.

#### `labelText: InputSignal<string>`

Required

The text to use as the button's ARIA label.

#### `buttonStyle: InputSignal<SkyInputBoxButtonStyle>`

The display style of the button. Display style must be set statically; binding its value to a dynamic value will fall back to the default button style.

Default: `"default"`

#### `disabled: InputSignalWithTransform<boolean, unknown>`

Whether the button is disabled.

Default: `false`

#### `position: InputSignal<"left" | "right">`

The position in the input box to display the button. Position must be set statically; binding its value to a dynamic value will fall back to the default position.

Default: `"right"`

### Outputs

#### `buttonClick: OutputEmitterRef<PointerEvent>`

Fires when the button is clicked.

## SkyInputBoxButtonStyle

Type: Type alias Preview

The display style of the button.

SkyInputBoxButtonStyle - TypeScript

    type SkyInputBoxButtonStyle = "default" | "inset"

SKY UX test harnesses are built upon Angular CDK component harnesses. For more information see the [Angular CDK component harness documentation](https://material.angular.io/cdk/test-harnesses/overview).

## SkyInputBoxButtonHarness

Type: Class

`import { SkyInputBoxButtonHarness } from '@skyux/forms/testing';`

Harness for interacting with an input box button component in tests.

### Methods

#### `blur(): Promise<void>`

Blurs the button.

#### Returns

`Promise<void>`

#### `click(): Promise<void>`

Clicks the button.

#### Returns

`Promise<void>`

#### `focus(): Promise<void>`

Focuses the button.

#### Returns

`Promise<void>`

#### `getButtonStyle(): Promise<SkyInputBoxButtonStyle>`

Gets the button's display style.

#### Returns

`Promise<SkyInputBoxButtonStyle>`

#### `getIconName(): Promise<string | undefined>`

Gets the name of the displayed icon.

#### Returns

`Promise<string | undefined>`

#### `getLabelText(): Promise<string | null>`

Gets the button's label text, which is used as its ARIA label.

#### Returns

`Promise<string | null>`

#### `getPosition(): Promise<"left" | "right">`

Gets the button's position in the input box.

#### Returns

`Promise<"left" | "right">`

#### `isDisabled(): Promise<boolean>`

Whether the button is disabled.

#### Returns

`Promise<boolean>`

#### `isFocused(): Promise<boolean>`

Whether the button is focused.

#### Returns

`Promise<boolean>`

#### `SkyInputBoxButtonHarness.with(filters: SkyInputBoxButtonHarnessFilters): HarnessPredicate<SkyInputBoxButtonHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyInputBoxButtonHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyInputBoxButtonHarnessFilters`

#### Returns

`HarnessPredicate<SkyInputBoxButtonHarness>`

## SkyInputBoxButtonHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkyInputBoxButtonHarness` instances.

SkyInputBoxButtonHarnessFilters - TypeScript

    interface SkyInputBoxButtonHarnessFilters {
      dataSkyId?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## SkyInputBoxHarness

Type: Class

`import { SkyInputBoxHarness } from '@skyux/forms/testing';`

Harness for interacting with an input box component in tests.

### Methods

#### `clickHelpInline(): Promise<void>`

Clicks the help inline button.

#### Returns

`Promise<void>`

#### `getCharacterCount(): Promise<number>`

Gets the current character count, or throws an error if the input box does not set the `characterLimit` input.

#### Returns

`Promise<number>`

#### `getCharacterCounter(): Promise<SkyCharacterCounterIndicatorHarness>`

Warning: **Deprecated.** Use `getCharacterCount()`, `getCharacterLimit()`, and `isOverCharacterLimit()` instead. Those methods require the `characterLimit` input, so an input box that projects a `sky-character-counter-indicator` component must migrate to that input first.

Gets the character counter indicator for the input box or throws an error if a character limit is not specified.

#### Returns

`Promise<SkyCharacterCounterIndicatorHarness>`

#### `getCharacterLimit(): Promise<number>`

Gets the character limit, or throws an error if the input box does not set the `characterLimit` input.

#### Returns

`Promise<number>`

#### `getCustomErrors(): Promise<SkyStatusIndicatorHarness[]>`

Gets a list of status indicator harnesses for errors not automatically handled by input box.

#### Returns

`Promise<SkyStatusIndicatorHarness[]>`

#### `getCustomFormError(errorName: string): Promise<SkyFormErrorHarness>`

Gets the custom form error.

#### Parameters

##### `errorName: string`

#### Returns

`Promise<SkyFormErrorHarness>`

#### `getDisabled(): Promise<boolean>`

Indicates whether the input box has disabled styles applied.

#### Returns

`Promise<boolean>`

#### `getHelpPopover(): Promise<SkyPopoverHarness>`

Gets the help popover for the input box or throws an error if the help popover is not configured.

#### Returns

`Promise<SkyPopoverHarness>`

#### `getHelpPopoverContent(): Promise<string | undefined>`

2 Gets the help popover content.

#### Returns

`Promise<string | undefined>`

#### `getHelpPopoverTitle(): Promise<string | undefined>`

Gets the help popover title.

#### Returns

`Promise<string | undefined>`

#### `getHintText(): Promise<string>`

Gets the hint text for the input box.

#### Returns

`Promise<string>`

#### `getLabelText(): Promise<string>`

Gets the text for the input box label.

#### Returns

`Promise<string>`

#### `getStacked(): Promise<boolean>`

Indicates whether the input box has stacked styles applied.

#### Returns

`Promise<boolean>`

#### `hasCustomFormError(errorName: string): Promise<boolean>`

Whether the custom form error is triggered.

#### Parameters

##### `errorName: string`

#### Returns

`Promise<boolean>`

#### `hasEmailError(): Promise<boolean>`

Whether the field is set to an invalid email address.

#### Returns

`Promise<boolean>`

#### `hasInvalidDateError(): Promise<boolean>`

Whether the field is set to an invalid date.

#### Returns

`Promise<boolean>`

#### `hasMaxDateError(): Promise<boolean>`

Whether the field is set to an invalid maximum date.

#### Returns

`Promise<boolean>`

#### `hasMaxLengthError(): Promise<boolean>`

Whether the field has more characters than allowed.

#### Returns

`Promise<boolean>`

#### `hasMinDateError(): Promise<boolean>`

Whether the field is set to an invalid minimum date.

#### Returns

`Promise<boolean>`

#### `hasMinLengthError(): Promise<boolean>`

Whether the field has fewer characters than allowed.

#### Returns

`Promise<boolean>`

#### `hasPhoneFieldError(): Promise<boolean>`

Whether the field is set to an invalid phone number.

#### Returns

`Promise<boolean>`

#### `hasRequiredError(): Promise<boolean>`

Whether the required field is empty.

#### Returns

`Promise<boolean>`

#### `hasTimeError(): Promise<boolean>`

Whether the field is set to an invalid time.

#### Returns

`Promise<boolean>`

#### `hasUrlError(): Promise<boolean>`

Whether the field is set to an invalid URL.

#### Returns

`Promise<boolean>`

#### `isOverCharacterLimit(): Promise<boolean>`

Whether the character count has exceeded the character limit. Throws an error if the input box does not set the `characterLimit` input.

#### Returns

`Promise<boolean>`

#### `queryHarness(query: HarnessQuery<T>): Promise<T>`

Returns a child harness or throws an error if not found.

#### Parameters

##### `query: HarnessQuery<T>`

#### Returns

`Promise<T>`

#### `queryHarnesses(harness: HarnessQuery<T>): Promise<T[]>`

Returns child harnesses.

#### Parameters

##### `harness: HarnessQuery<T>`

#### Returns

`Promise<T[]>`

#### `queryHarnessOrNull(query: HarnessQuery<T>): Promise<T | null>`

Returns a child harness or null if not found.

#### Parameters

##### `query: HarnessQuery<T>`

#### Returns

`Promise<T | null>`

#### `querySelector(selector: string): Promise<TestElement>`

Returns a child test element or throws an error if not found.

#### Parameters

##### `selector: string`

#### Returns

`Promise<TestElement>`

#### `querySelectorAll(selector: string): Promise<TestElement[]>`

Returns child test elements.

#### Parameters

##### `selector: string`

#### Returns

`Promise<TestElement[]>`

#### `querySelectorOrNull(selector: string): Promise<TestElement | null>`

Returns a child test element or null if not found.

#### Parameters

##### `selector: string`

#### Returns

`Promise<TestElement | null>`

#### `SkyInputBoxHarness.with(filters: SkyInputBoxHarnessFilters): HarnessPredicate<SkyInputBoxHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyInputBoxHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyInputBoxHarnessFilters`

#### Returns

`HarnessPredicate<SkyInputBoxHarness>`

## SkyInputBoxHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of [SkyInputBoxHarness](./input-box.md#class_sky-input-box-harness) instances.

SkyInputBoxHarnessFilters - TypeScript

    interface SkyInputBoxHarnessFilters {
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

## Code Examples

### Input box

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import {
  AbstractControl,
  FormBuilder,
  FormControl,
  FormsModule,
  ReactiveFormsModule,
  ValidationErrors,
  Validators,
} from '@angular/forms';
import { SkyDatepickerModule } from '@skyux/datetime';
import { SkyInputBoxModule } from '@skyux/forms';
import { SkyStatusIndicatorModule } from '@skyux/indicators';
import { SkyFluidGridModule } from '@skyux/layout';
import { SkyValidators } from '@skyux/validation';

function validateColor(control: AbstractControl): ValidationErrors | null {
  if (control.value === 'invalid') {
    return { invalid: true };
  }

  return null;
}

/**
 * @title Input box
 */
@Component({
  selector: 'app-forms-input-box-basic-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [
    FormsModule,
    ReactiveFormsModule,
    SkyDatepickerModule,
    SkyFluidGridModule,
    SkyInputBoxModule,
    SkyStatusIndicatorModule,
  ],
})
export class FormsInputBoxBasicExampleComponent {
  protected favoriteColor = new FormControl('none', {
    validators: [validateColor],
  });

  protected formGroup = inject(FormBuilder).group({
    firstName: new FormControl(''),
    lastName: new FormControl('', Validators.required),
    bio: new FormControl(''),
    email: new FormControl('', [Validators.required, SkyValidators.email]),
    dob: new FormControl('', Validators.required),
    favoriteColor: this.favoriteColor,
  });
}
```

#### example.component.html

```html
<div class="sky-theme-padding-inset-balanced-l">
  <form [formGroup]="formGroup">
    <sky-fluid-grid gutterSize="small" inset>
      <sky-row>
        <sky-column [screenSmall]="12">
          <h2>New member form</h2>
        </sky-column>
      </sky-row>
      <sky-row>
        <sky-column [screenSmall]="12" [screenMedium]="6">
          <sky-input-box
            data-sky-id="input-box-first-name"
            helpKey="first-name-help"
            labelText="First name"
            stacked="true"
          >
            <input formControlName="firstName" spellcheck="false" type="text" />
          </sky-input-box>
        </sky-column>
        <sky-column [screenSmall]="12" [screenMedium]="6">
          <sky-input-box data-sky-id="input-box-last-name" labelText="Last name" stacked="true">
            <input class="last-name-input-box" formControlName="lastName" spellcheck="false" type="text" />
          </sky-input-box>
        </sky-column>
      </sky-row>
      <sky-row>
        <sky-column [screenSmall]="12">
          <sky-input-box
            characterLimit="250"
            data-sky-id="input-box-bio"
            hintText="A brief description of the member's background, such as hometown, school, hobbies, etc."
            labelText="Bio"
            stacked="true"
          >
            <textarea formControlName="bio"></textarea>
          </sky-input-box>
        </sky-column>
      </sky-row>
      <sky-row>
        <sky-column [screenSmall]="12" [screenMedium]="6">
          <sky-input-box
            data-sky-id="input-box-email"
            labelText="Email address"
            stacked="true"
            helpPopoverContent="We do not share this information with any third parties."
            helpPopoverTitle="Privacy notice"
          >
            <input formControlName="email" type="text" />
          </sky-input-box>
        </sky-column>
        <sky-column [screenSmall]="12" [screenMedium]="6">
          <sky-input-box labelText="Date of birth" stacked="true">
            <sky-datepicker>
              <input formControlName="dob" skyDatepickerInput />
            </sky-datepicker>
          </sky-input-box>
        </sky-column>
      </sky-row>
      <sky-row>
        <sky-column [screenSmall]="12">
          <sky-input-box data-sky-id="input-box-favorite-color" labelText="Favorite color">
            <select class="input-box-favorite-color-select" formControlName="favoriteColor">
              <option value="none">None</option>
              <option value="red">Red</option>
              <option value="orange">Orange</option>
              <option value="yellow">Yellow</option>
              <option value="green">Green</option>
              <option value="blue">Blue</option>
              <option value="purple">Purple</option>
              <option value="invalid">Invalid Color</option>
            </select>
            <!-- Custom form error not handled by input box. -->
            @if (favoriteColor.errors?.['invalid']) {
            <sky-form-error errorName="invalid" errorText="Invalid Color is not a color" />
            }
          </sky-input-box>
        </sky-column>
      </sky-row>
    </sky-fluid-grid>
  </form>
</div>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyHelpTestingController, SkyHelpTestingModule } from '@skyux/core/testing';
import { SkyInputBoxHarness } from '@skyux/forms/testing';

import { FormsInputBoxBasicExampleComponent } from './example.component';

describe('Basic input box example', () => {
  async function setupTest(options: { dataSkyId: string }): Promise<{
    fixture: ComponentFixture<FormsInputBoxBasicExampleComponent>;
    inputBoxHarness: SkyInputBoxHarness;
    helpController: SkyHelpTestingController;
  }> {
    const fixture = TestBed.createComponent(FormsInputBoxBasicExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const helpController = TestBed.inject(SkyHelpTestingController);

    const inputBoxHarness = await loader.getHarness(SkyInputBoxHarness.with({ dataSkyId: options.dataSkyId }));

    return { fixture, inputBoxHarness, helpController };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [FormsInputBoxBasicExampleComponent, SkyHelpTestingModule],
    });
  });

  describe('first name field', () => {
    it('should have the expected label text and stacked values', async () => {
      const { fixture, inputBoxHarness } = await setupTest({
        dataSkyId: 'input-box-first-name',
      });

      fixture.detectChanges();

      await expectAsync(inputBoxHarness.getLabelText()).toBeResolvedTo('First name');

      await expectAsync(inputBoxHarness.getStacked()).toBeResolvedTo(true);
    });

    it('should have the correct help key', async () => {
      const { fixture, inputBoxHarness, helpController } = await setupTest({
        dataSkyId: 'input-box-first-name',
      });

      fixture.detectChanges();

      await inputBoxHarness.clickHelpInline();

      helpController.expectCurrentHelpKey('first-name-help');
    });
  });

  describe('last name field', () => {
    it('should have last name required', async () => {
      const { fixture, inputBoxHarness } = await setupTest({
        dataSkyId: 'input-box-last-name',
      });

      fixture.detectChanges();

      const inputEl = await inputBoxHarness.querySelector('.last-name-input-box');

      await inputEl.setInputValue('');
      await inputEl.blur();

      await expectAsync(inputBoxHarness.hasRequiredError()).toBeResolvedTo(true);
    });
  });

  describe('bio field', () => {
    it('should have a character limit of 250', async () => {
      const { fixture, inputBoxHarness } = await setupTest({
        dataSkyId: 'input-box-bio',
      });

      fixture.detectChanges();

      const characterCounter = await inputBoxHarness.getCharacterCounter();

      await expectAsync(characterCounter.getCharacterCount()).toBeResolvedTo(0);
      await expectAsync(characterCounter.getCharacterCountLimit()).toBeResolvedTo(250);
    });

    it('should show hint text', async () => {
      const { fixture, inputBoxHarness } = await setupTest({
        dataSkyId: 'input-box-bio',
      });

      fixture.detectChanges();

      await expectAsync(inputBoxHarness.getHintText()).toBeResolvedTo(
        `A brief description of the member's background, such as hometown, school, hobbies, etc.`,
      );
    });
  });

  describe('email field', () => {
    it('should show a help popover with the expected text', async () => {
      const { fixture, inputBoxHarness } = await setupTest({
        dataSkyId: 'input-box-email',
      });

      fixture.detectChanges();

      await inputBoxHarness.clickHelpInline();

      await expectAsync(inputBoxHarness.getHelpPopoverTitle()).toBeResolvedTo('Privacy notice');

      await expectAsync(inputBoxHarness.getHelpPopoverContent()).toBeResolvedTo(
        `We do not share this information with any third parties.`,
      );
    });
  });

  describe('favorite color field', () => {
    it('should not allow invalid color to be selected', async () => {
      const { fixture, inputBoxHarness } = await setupTest({
        dataSkyId: 'input-box-favorite-color',
      });

      fixture.detectChanges();

      const selectEl = await inputBoxHarness.querySelector('select');

      // Select the "invalid" option.
      await selectEl.selectOptions(7);

      await expectAsync(inputBoxHarness.hasCustomFormError('invalid')).toBeResolvedTo(true);
    });
  });
});
```

### Input box with a character limit

#### example.ts (primary file)

```typescript
import { Component, inject } from '@angular/core';
import { FormBuilder, ReactiveFormsModule } from '@angular/forms';
import { SkyInputBoxModule } from '@skyux/forms';

/**
 * @title Input box with a character limit
 */
@Component({
  imports: [ReactiveFormsModule, SkyInputBoxModule],
  selector: 'app-forms-input-box-character-limit-example',
  templateUrl: './example.html',
})
export class FormsInputBoxCharacterLimitExample {
  protected readonly formGroup = inject(FormBuilder).group({
    nickname: 'Kelly',
    bio: 'Volunteer coordinator for the annual fundraising gala.',
  });
}
```

#### example.html

```html
<form [formGroup]="formGroup">
  <sky-input-box characterLimit="25" data-sky-id="input-box-nickname" labelText="Nickname" stacked>
    <input formControlName="nickname" spellcheck="false" type="text" />
  </sky-input-box>
  <sky-input-box
    characterLimit="100"
    data-sky-id="input-box-bio"
    hintText="A short description that appears on the member's profile."
    labelText="Bio"
  >
    <textarea formControlName="bio"></textarea>
  </sky-input-box>
</form>
```

#### example.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyInputBoxHarness } from '@skyux/forms/testing';

import { FormsInputBoxCharacterLimitExample } from './example';

describe('Input box character limit example', () => {
  async function setupTest(options: { dataSkyId: string }): Promise<{
    fixture: ComponentFixture<FormsInputBoxCharacterLimitExample>;
    inputBoxHarness: SkyInputBoxHarness;
  }> {
    const fixture = TestBed.createComponent(FormsInputBoxCharacterLimitExample);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const inputBoxHarness = await loader.getHarness(SkyInputBoxHarness.with({ dataSkyId: options.dataSkyId }));

    return { fixture, inputBoxHarness };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [FormsInputBoxCharacterLimitExample],
    });
  });

  describe('nickname field', () => {
    it('should have the expected label and character limit', async () => {
      const { fixture, inputBoxHarness } = await setupTest({
        dataSkyId: 'input-box-nickname',
      });

      fixture.detectChanges();

      await expectAsync(inputBoxHarness.getLabelText()).toBeResolvedTo('Nickname');

      await expectAsync(inputBoxHarness.getStacked()).toBeResolvedTo(true);
      await expectAsync(inputBoxHarness.getCharacterLimit()).toBeResolvedTo(25);
    });

    it('should count the characters in the initial value', async () => {
      const { fixture, inputBoxHarness } = await setupTest({
        dataSkyId: 'input-box-nickname',
      });

      fixture.detectChanges();

      await expectAsync(inputBoxHarness.getCharacterCount()).toBeResolvedTo(5);
      await expectAsync(inputBoxHarness.isOverCharacterLimit()).toBeResolvedTo(false);
    });

    it('should update the count as the value changes', async () => {
      const { fixture, inputBoxHarness } = await setupTest({
        dataSkyId: 'input-box-nickname',
      });

      fixture.detectChanges();

      const inputEl = await inputBoxHarness.querySelector('input');
      await inputEl.setInputValue('Kel');
      await inputEl.dispatchEvent('input');

      await expectAsync(inputBoxHarness.getCharacterCount()).toBeResolvedTo(3);
      await expectAsync(inputBoxHarness.isOverCharacterLimit()).toBeResolvedTo(false);
    });

    it('should indicate when the value exceeds the limit', async () => {
      const { fixture, inputBoxHarness } = await setupTest({
        dataSkyId: 'input-box-nickname',
      });

      fixture.detectChanges();

      const inputEl = await inputBoxHarness.querySelector('input');

      await inputEl.setInputValue('K'.repeat(26));
      await inputEl.dispatchEvent('input');
      await inputEl.blur();

      await expectAsync(inputBoxHarness.getCharacterCount()).toBeResolvedTo(26);
      await expectAsync(inputBoxHarness.isOverCharacterLimit()).toBeResolvedTo(true);

      await expectAsync(inputBoxHarness.hasMaxLengthError()).toBeResolvedTo(true);
    });
  });

  describe('bio field', () => {
    it('should have the expected label, hint text, and character limit', async () => {
      const { fixture, inputBoxHarness } = await setupTest({
        dataSkyId: 'input-box-bio',
      });

      fixture.detectChanges();

      await expectAsync(inputBoxHarness.getLabelText()).toBeResolvedTo('Bio');
      await expectAsync(inputBoxHarness.getHintText()).toBeResolvedTo(
        "A short description that appears on the member's profile.",
      );

      await expectAsync(inputBoxHarness.getCharacterLimit()).toBeResolvedTo(100);
    });

    it('should count the characters in a textarea', async () => {
      const { fixture, inputBoxHarness } = await setupTest({
        dataSkyId: 'input-box-bio',
      });

      fixture.detectChanges();

      await expectAsync(inputBoxHarness.getCharacterCount()).toBeResolvedTo(54);

      const textareaEl = await inputBoxHarness.querySelector('textarea');
      await textareaEl.setInputValue('Volunteer coordinator.');
      await textareaEl.dispatchEvent('input');

      await expectAsync(inputBoxHarness.getCharacterCount()).toBeResolvedTo(22);
    });
  });
});
```

### Input box with custom button

#### example.ts (primary file)

```typescript
import { Component, inject, signal } from '@angular/core';
import { SkyInputBoxButton, SkyInputBoxModule } from '@skyux/forms';
import { FormsInputBoxNumberGenerator } from './number-generator';

/**
 * @title Input box with custom button
 */
@Component({
  selector: 'app-forms-input-box-custom-button-example',
  templateUrl: './example.html',
  imports: [SkyInputBoxButton, SkyInputBoxModule],
})
export class FormsInputBoxWithCustomButtonExample {
  readonly #generator = inject(FormsInputBoxNumberGenerator);

  protected readonly randomNumber = signal(this.#generator.generate());

  protected regenerate(): void {
    this.randomNumber.set(this.#generator.generate());
  }
}
```

#### example.html

```html
<sky-input-box data-sky-id="number" labelText="Number">
  <input type="text" [value]="randomNumber()" />
  <sky-input-box-button
    data-sky-id="number-generate"
    iconName="arrow-sync"
    labelText="Generate a random number"
    (buttonClick)="regenerate()"
  />
</sky-input-box>
```

#### example.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { SkyInputBoxButtonHarness, SkyInputBoxHarness } from '@skyux/forms/testing';
import { FormsInputBoxWithCustomButtonExample } from './example';
import { FormsInputBoxNumberGenerator } from './number-generator';

describe('Input box with custom button example', () => {
  const initialValue = 123;

  async function setupTest(options: { inputBoxDataSkyId: string; inputBoxButtonDataSkyId: string }): Promise<{
    inputBoxHarness: SkyInputBoxHarness;
    inputBoxButtonHarness: SkyInputBoxButtonHarness;
    mockGenerator: jasmine.SpyObj<FormsInputBoxNumberGenerator>;
  }> {
    const mockGenerator = jasmine.createSpyObj<FormsInputBoxNumberGenerator>('FormsInputBoxNumberGenerator', [
      'generate',
    ]);

    mockGenerator.generate.and.returnValue(initialValue);

    TestBed.configureTestingModule({
      providers: [{ provide: FormsInputBoxNumberGenerator, useValue: mockGenerator }],
    });

    const fixture = TestBed.createComponent(FormsInputBoxWithCustomButtonExample);

    fixture.detectChanges();
    await fixture.whenStable();

    const loader = TestbedHarnessEnvironment.loader(fixture);

    const inputBoxHarness = await loader.getHarness(SkyInputBoxHarness.with({ dataSkyId: options.inputBoxDataSkyId }));

    const inputBoxButtonHarness = await loader.getHarness(
      SkyInputBoxButtonHarness.with({
        dataSkyId: options.inputBoxButtonDataSkyId,
      }),
    );

    return { inputBoxHarness, inputBoxButtonHarness, mockGenerator };
  }

  it('should configure the generate button', async () => {
    const { inputBoxButtonHarness } = await setupTest({
      inputBoxButtonDataSkyId: 'number-generate',
      inputBoxDataSkyId: 'number',
    });

    await expectAsync(inputBoxButtonHarness.getIconName()).toBeResolvedTo('arrow-sync');
    await expectAsync(inputBoxButtonHarness.getLabelText()).toBeResolvedTo('Generate a random number');
  });

  it('should update the input with a new number when the generate button is clicked', async () => {
    const { inputBoxHarness, inputBoxButtonHarness, mockGenerator } = await setupTest({
      inputBoxButtonDataSkyId: 'number-generate',
      inputBoxDataSkyId: 'number',
    });

    const input = await inputBoxHarness.querySelector('input');

    await expectAsync(input.getProperty('value')).toBeResolvedTo(initialValue.toString(10));

    mockGenerator.generate.and.returnValue(456);

    await inputBoxButtonHarness.click();

    await expectAsync(input.getProperty('value')).toBeResolvedTo('456');
  });
});
```

#### number-generator.ts

```typescript
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root',
})
export class FormsInputBoxNumberGenerator {
  public generate(): number {
    return Math.floor(Math.random() * 1000000);
  }
}
```

### Input box with custom errors

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import {
  AbstractControl,
  FormBuilder,
  FormControl,
  FormsModule,
  ReactiveFormsModule,
  ValidationErrors,
} from '@angular/forms';
import { SkyInputBoxModule } from '@skyux/forms';

function validateColor(control: AbstractControl): ValidationErrors | null {
  if (control.value === 'invalid') {
    return { invalid: true };
  }

  return null;
}

/**
 * @title Input box with custom errors
 */
@Component({
  selector: 'app-forms-input-box-basic-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [FormsModule, ReactiveFormsModule, SkyInputBoxModule],
})
export class FormsInputBoxWithCustomFormErrorsExampleComponent {
  protected favoriteColor = new FormControl('none', {
    validators: [validateColor],
  });

  protected formGroup = inject(FormBuilder).group({
    favoriteColor: this.favoriteColor,
  });
}
```

#### example.component.html

```html
<form [formGroup]="formGroup">
  <sky-input-box data-sky-id="input-box-favorite-color" labelText="Favorite color">
    <select formControlName="favoriteColor">
      <option value="none">None</option>
      <option value="red">Red</option>
      <option value="orange">Orange</option>
      <option value="yellow">Yellow</option>
      <option value="green">Green</option>
      <option value="blue">Blue</option>
      <option value="purple">Purple</option>
      <option value="invalid">Invalid Color</option>
    </select>
    @if (favoriteColor.errors?.['invalid']) {
    <sky-form-error errorName="invalid" errorText="The color Invalid Color is not a color" />
    }
  </sky-input-box>
</form>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyInputBoxHarness } from '@skyux/forms/testing';

import { FormsInputBoxWithCustomFormErrorsExampleComponent } from './example.component';

describe('Input box with custom form errors example', () => {
  async function setupTest(options: { dataSkyId: string }): Promise<{
    fixture: ComponentFixture<FormsInputBoxWithCustomFormErrorsExampleComponent>;
    inputBoxHarness: SkyInputBoxHarness;
  }> {
    const fixture = TestBed.createComponent(FormsInputBoxWithCustomFormErrorsExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const inputBoxHarness = await loader.getHarness(SkyInputBoxHarness.with({ dataSkyId: options.dataSkyId }));

    return { fixture, inputBoxHarness };
  }

  async function triggerInvalidColorError(inputBoxHarness: SkyInputBoxHarness): Promise<void> {
    const selectEl = await inputBoxHarness.querySelector('select');
    await selectEl.selectOptions(7);

    await expectAsync(inputBoxHarness.hasCustomFormError('invalid')).toBeResolvedTo(true);
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [FormsInputBoxWithCustomFormErrorsExampleComponent],
    });
  });

  it('should not allow invalid color to be selected', async () => {
    const { fixture, inputBoxHarness } = await setupTest({
      dataSkyId: 'input-box-favorite-color',
    });

    fixture.detectChanges();

    await triggerInvalidColorError(inputBoxHarness);
  });

  it('should set custom form error details', async () => {
    const { fixture, inputBoxHarness } = await setupTest({
      dataSkyId: 'input-box-favorite-color',
    });

    fixture.detectChanges();

    await triggerInvalidColorError(inputBoxHarness);

    const customFormError = await inputBoxHarness.getCustomFormError('invalid');

    await expectAsync(customFormError.getErrorText()).toBeResolvedTo('The color Invalid Color is not a color');
  });
});
```

### Country field with basic setup

#### example.component.ts (primary file)

```typescript
import { Component } from '@angular/core';
import {
  AbstractControl,
  FormControl,
  FormGroup,
  ReactiveFormsModule,
  ValidationErrors,
  Validators,
} from '@angular/forms';
import { SkyInputBoxModule } from '@skyux/forms';
import { SkyCountryFieldCountry, SkyCountryFieldModule } from '@skyux/lookup';

function validateCountry(control: AbstractControl<SkyCountryFieldCountry | undefined>): ValidationErrors | null {
  return control.value?.name === 'Mexico' ? { invalidCountry: true } : null;
}

/**
 * @title Country field with basic setup
 */
@Component({
  selector: 'app-lookup-country-field-basic-example',
  templateUrl: './example.component.html',
  imports: [ReactiveFormsModule, SkyCountryFieldModule, SkyInputBoxModule],
})
export class LookupCountryFieldBasicExampleComponent {
  protected readonly countryControl = new FormControl<SkyCountryFieldCountry | undefined>(
    {
      name: 'Australia',
      iso2: 'au',
    },
    {
      nonNullable: true,
      validators: [validateCountry, Validators.required],
    },
  );

  protected readonly countryForm = new FormGroup({
    country: this.countryControl,
  });
}
```

#### example.component.html

```html
<form [formGroup]="countryForm">
  <sky-input-box
    data-sky-id="country-field"
    helpPopoverContent="We use the country to validate your passport within 10 business days. You can update it at any time."
    hintText="If you have multiple countries, choose your primary country."
    labelText="Country"
  >
    <sky-country-field formControlName="country" />
    @if (countryControl.errors?.['invalidCountry']) {
    <sky-form-error
      errorName="invalidCountry"
      errorText="This country is no longer available for the date you selected."
    />
    }
  </sky-input-box>
</form>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { SkyInputBoxHarness } from '@skyux/forms/testing';
import { SkyCountryFieldHarness } from '@skyux/lookup/testing';

import { LookupCountryFieldBasicExampleComponent } from './example.component';

describe('Basic country field example', () => {
  async function setupTest(options: { dataSkyId: string }): Promise<{
    countryFieldHarness: SkyCountryFieldHarness;
    inputBoxHarness: SkyInputBoxHarness;
  }> {
    const fixture = TestBed.createComponent(LookupCountryFieldBasicExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const inputBoxHarness = await loader.getHarness(SkyInputBoxHarness.with({ dataSkyId: options.dataSkyId }));

    const countryFieldHarness = await inputBoxHarness.queryHarness(SkyCountryFieldHarness);

    fixture.detectChanges();
    await fixture.whenStable();

    return { countryFieldHarness, inputBoxHarness };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [LookupCountryFieldBasicExampleComponent],
    });
  });

  it('should set up country field input', async () => {
    const { countryFieldHarness } = await setupTest({
      dataSkyId: 'country-field',
    });

    const ctrl = await countryFieldHarness.getControl();

    await expectAsync(ctrl.getValue()).toBeResolvedTo('Australia');

    await ctrl.focus();
    await ctrl.setValue('ger');

    const searchResultsText = await countryFieldHarness.getSearchResultsText();

    expect(searchResultsText.length).toBe(4);

    await ctrl.clear();
    await ctrl.setValue('can');

    const searchResults = await countryFieldHarness.getSearchResults();
    await expectAsync(searchResults[1].getText()).toBeResolvedTo('Canada');

    await searchResults[1].select();

    await expectAsync(ctrl.getValue()).toBeResolvedTo('Canada');
  });

  it('should show an error when an unavailable country is selected', async () => {
    const { countryFieldHarness, inputBoxHarness } = await setupTest({
      dataSkyId: 'country-field',
    });

    const ctrl = await countryFieldHarness.getControl();

    await ctrl.focus();
    await ctrl.setValue('mex');
    await countryFieldHarness.selectSearchResult({ text: 'Mexico' });

    await expectAsync(inputBoxHarness.hasCustomFormError('invalidCountry')).toBeResolvedTo(true);
  });
});
```

### Datepicker with basic setup

#### example.component.ts (primary file)

```typescript
import { CommonModule } from '@angular/common';
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import {
  AbstractControl,
  FormBuilder,
  FormControl,
  FormGroup,
  FormsModule,
  ReactiveFormsModule,
  ValidationErrors,
  Validators,
} from '@angular/forms';
import { SkyCode } from '@skyux/code';
import { SkyDatepickerModule } from '@skyux/datetime';
import { SkyInputBoxModule } from '@skyux/forms';

interface DemoForm {
  startDate: FormControl<Date | string | null>;
}

function validateDate(control: AbstractControl<Date | string | null>): ValidationErrors | null {
  const date = control.value;
  if (date instanceof Date) {
    const day = date?.getDay();

    return day !== undefined && (day === 0 || day === 6)
      ? {
          invalidWeekend: true,
        }
      : null;
  }
  return null;
}

/**
 * @title Datepicker with basic setup
 */
@Component({
  selector: 'app-datetime-datepicker-basic-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [CommonModule, FormsModule, ReactiveFormsModule, SkyCode, SkyDatepickerModule, SkyInputBoxModule],
})
export class DatetimeDatepickerBasicExampleComponent {
  protected formGroup: FormGroup<DemoForm>;
  protected startDate: FormControl<Date | string | null>;
  protected hintText = 'Must be before your 1 year anniversary.';

  public helpPopoverContent =
    'If you need help with registration, choose a date at least 8 business days after you arrive. The process takes up to 7 business days from the start date.';

  constructor() {
    this.startDate = new FormControl<Date | string | null>(new Date('10/12/2001'), {
      validators: [Validators.required, validateDate],
    });

    this.formGroup = inject(FormBuilder).group<DemoForm>({
      startDate: this.startDate,
    });
  }
}
```

#### example.component.html

```html
<div class="sky-theme-padding-inset-balanced-l">
  <form [formGroup]="formGroup">
    <sky-input-box
      data-sky-id="datepicker-example"
      labelText="Start date"
      [helpPopoverContent]="helpPopoverContent"
      [hintText]="hintText"
    >
      <sky-datepicker>
        <input formControlName="startDate" skyDatepickerInput type="text" />
      </sky-datepicker>
      @if (startDate.errors?.['invalidWeekend']) {
      <sky-form-error errorName="invalidWeekend" errorText="Start date must not be on a weekend." />
      }
    </sky-input-box>
  </form>

  <p>Selected date: <sky-code>{{ startDate.value | json }}</sky-code></p>
</div>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyDatepickerHarness } from '@skyux/datetime/testing';
import { SkyInputBoxHarness } from '@skyux/forms/testing';

import { DatetimeDatepickerBasicExampleComponent } from './example.component';

describe('Basic datepicker example', () => {
  async function setupTest(options: { dataSkyId: string }): Promise<{
    inputHarness: SkyInputBoxHarness;
    datepickerHarness: SkyDatepickerHarness;
    fixture: ComponentFixture<DatetimeDatepickerBasicExampleComponent>;
  }> {
    const fixture = TestBed.createComponent(DatetimeDatepickerBasicExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const inputHarness = await loader.getHarness(SkyInputBoxHarness.with({ dataSkyId: options.dataSkyId }));
    const datepickerHarness = await inputHarness.queryHarness(SkyDatepickerHarness);

    fixture.detectChanges();
    await fixture.whenStable();

    return { inputHarness, datepickerHarness, fixture };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [DatetimeDatepickerBasicExampleComponent],
    });
  });

  it('should have initial setup values', async () => {
    const { inputHarness, datepickerHarness, fixture } = await setupTest({
      dataSkyId: 'datepicker-example',
    });

    await expectAsync(inputHarness.getHintText()).toBeResolvedTo(
      'Must be before your 1 year anniversary. Use the format MM/DD/YYYY.',
    );

    await datepickerHarness.clickCalendarButton();

    await inputHarness.clickHelpInline();
    await expectAsync(inputHarness.getHelpPopoverContent()).toBeResolvedTo(
      fixture.componentInstance.helpPopoverContent,
    );

    await datepickerHarness.clickCalendarButton();
    const calendarHarness = await datepickerHarness.getDatepickerCalendar();
    await expectAsync(calendarHarness.getSelectedValue()).toBeResolvedTo('Friday, October 12th 2001');
  });

  it('should throw an error if selecting a weekend', async () => {
    const { inputHarness, datepickerHarness } = await setupTest({
      dataSkyId: 'datepicker-example',
    });

    await datepickerHarness.clickCalendarButton();
    const calendarHarness = await datepickerHarness.getDatepickerCalendar();

    await calendarHarness.clickDate('Saturday, October 13th 2001');
    await expectAsync(inputHarness.hasCustomFormError('invalidWeekend')).toBeResolvedTo(true);
  });
});
```

### Lookup in single select mode

#### example.component.ts (primary file)

```typescript
import { JsonPipe } from '@angular/common';
import { Component, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { AbstractControl, FormControl, FormGroup, ReactiveFormsModule, ValidationErrors } from '@angular/forms';
import { SkyButton, SkyFormErrorModule, SkyInputBoxModule } from '@skyux/forms';
import { SkyWaitService } from '@skyux/indicators';
import {
  SkyAutocompleteSearchAsyncArgs,
  SkyLookupAddClickEventArgs,
  SkyLookupModule,
  SkyLookupShowMoreConfig,
} from '@skyux/lookup';

import { map } from 'rxjs/operators';

import { DemoService } from './example.service';
import { Person } from './person';

/**
 * @title Lookup in single select mode
 */
@Component({
  selector: 'app-lookup-single-select-example',
  templateUrl: './example.component.html',
  imports: [JsonPipe, ReactiveFormsModule, SkyButton, SkyFormErrorModule, SkyInputBoxModule, SkyLookupModule],
})
export class LookupSingleSelectExampleComponent {
  readonly #svc = inject(DemoService);
  readonly #waitSvc = inject(SkyWaitService);

  protected readonly favoritesForm = new FormGroup({
    favoriteName: new FormControl<Person[]>([{ name: 'Shirley' }], {
      validators: [
        (control: AbstractControl<Person[] | null>): ValidationErrors => {
          if (control.value?.some((person) => /e/i.exec(person.name) === null)) {
            return { letterE: true };
          }

          return {};
        },
      ],
    }),
  });

  protected readonly showMoreConfig: SkyLookupShowMoreConfig = {
    nativePickerConfig: {
      selectionDescriptor: 'names',
    },
  };

  constructor() {
    // If you need to execute some logic after the lookup values change,
    // subscribe to Angular's built-in value changes observable.
    this.favoritesForm.valueChanges.pipe(takeUntilDestroyed()).subscribe((changes) => {
      console.log('Lookup value changes:', changes);
    });
  }

  protected onSubmit(): void {
    alert('Form submitted with: ' + JSON.stringify(this.favoritesForm.value));
  }

  protected searchAsync(args: SkyAutocompleteSearchAsyncArgs): void {
    // In a real-world application the search service might return an Observable
    // created by calling HttpClient.get(). Assigning that Observable to the result
    // allows the lookup component to cancel the web request if it does not complete
    // before the user searches again.
    args.result = this.#svc.search(args.searchText).pipe(
      map((result) => ({
        hasMore: result.hasMore,
        items: result.people,
        totalCount: result.totalCount,
      })),
    );
  }

  protected addClick(args: SkyLookupAddClickEventArgs): void {
    const person: Person = {
      name: 'Newman',
    };

    this.#waitSvc.blockingWrap(this.#svc.addPerson(person)).subscribe(() => {
      args.itemAdded({
        item: person,
      });
    });
  }
}
```

#### example.component.html

```html
<form class="sky-theme-padding-inset-balanced-m" novalidate [formGroup]="favoritesForm" (ngSubmit)="onSubmit()">
  <sky-input-box
    data-sky-id="favorite-names-field"
    helpPopoverContent="A name can be selected from the list or added as a new name."
    hintText="Choose a name from the list or add a new name."
    labelText="Favorite name"
    stacked
  >
    <sky-lookup
      formControlName="favoriteName"
      idProperty="name"
      [enableShowMore]="true"
      [selectMode]="'single'"
      [showAddButton]="true"
      [showMoreConfig]="showMoreConfig"
      (searchAsync)="searchAsync($event)"
      (addClick)="addClick($event)"
    />
    @if (favoritesForm.controls.favoriteName.errors?.['letterE']) {
    <sky-form-error errorName="letterE" errorText="Please only choose a name that contain the letter E" />
    }
  </sky-input-box>
  <div
    class="sky-theme-border-container-default sky-theme-border-radius-s sky-theme-padding-inset-balanced-m sky-theme-margin-bottom-l"
  >
    <strong>Form model:</strong>
    <pre>{{ favoritesForm.value | json }}</pre>
  </div>
  <sky-button buttonType="submit" labelText="Submit" />
</form>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { SkyInputBoxHarness } from '@skyux/forms/testing';
import { SkyLookupHarness } from '@skyux/lookup/testing';

import { delay, of } from 'rxjs';

import { LookupSingleSelectExampleComponent } from './example.component';
import { DemoService } from './example.service';

describe('Lookup single-select example', () => {
  let mockSvc!: jasmine.SpyObj<DemoService>;

  async function setupTest(): Promise<{
    inputBoxHarness: SkyInputBoxHarness;
    lookupHarness: SkyLookupHarness;
  }> {
    const fixture = TestBed.createComponent(LookupSingleSelectExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const inputBoxHarness = await loader.getHarness(SkyInputBoxHarness.with({ dataSkyId: 'favorite-names-field' }));
    const lookupHarness = await inputBoxHarness.queryHarness(SkyLookupHarness);

    return { inputBoxHarness, lookupHarness };
  }

  beforeEach(() => {
    // Create a mock search service. In a real-world application, the search
    // service would make a web request which should be avoided in unit tests.
    mockSvc = jasmine.createSpyObj<DemoService>('DemoService', ['addPerson', 'search']);

    TestBed.configureTestingModule({
      imports: [LookupSingleSelectExampleComponent],
      providers: [
        {
          provide: DemoService,
          useValue: mockSvc,
        },
      ],
    });
  });

  it('should set the expected initial value', async () => {
    const { lookupHarness } = await setupTest();

    await expectAsync((await lookupHarness.getControl()).getValue()).toBeResolvedTo('Shirley');
  });

  it('should update the form control when a favorite name is selected', async () => {
    const { lookupHarness } = await setupTest();

    mockSvc.search.and.callFake((searchText) =>
      of({
        hasMore: false,
        people:
          searchText === 'b'
            ? [
                {
                  name: 'Bernard',
                },
              ]
            : [],
        totalCount: 1,
      }),
    );

    const ctrl = await lookupHarness.getControl();

    await ctrl.setValue('b');
    await lookupHarness.selectSearchResult({
      text: 'Bernard',
    });

    await expectAsync(ctrl.getValue()).toBeResolvedTo('Bernard');
  });

  it('should respect the selection descriptor', async () => {
    const { lookupHarness } = await setupTest();

    mockSvc.search.and.callFake(() =>
      of({
        hasMore: false,
        people: [
          {
            id: '21',
            name: 'Bernard',
          },
        ],
        totalCount: 1,
      }),
    );

    await lookupHarness.clickShowMoreButton();

    const picker = await lookupHarness.getShowMorePicker();

    await expectAsync(picker.getSearchAriaLabel()).toBeResolvedTo('Search names');
    await expectAsync(picker.getSaveButtonAriaLabel()).toBeResolvedTo('Select names');
  });

  it('should select a newly added name', async () => {
    const { lookupHarness } = await setupTest();

    mockSvc.search.and.returnValue(of({ hasMore: false, people: [], totalCount: 0 }));
    // Respond asynchronously, like a web request.
    mockSvc.addPerson.and.returnValue(of(1).pipe(delay(10)));

    // The add button is displayed in the lookup's search results dropdown.
    const ctrl = await lookupHarness.getControl();

    await ctrl.setValue('n');
    await lookupHarness.clickAddButton();

    await expectAsync(ctrl.getValue()).toBeResolvedTo('Newman');
  });

  it('should show an error when a name without the letter E is selected', async () => {
    const { inputBoxHarness, lookupHarness } = await setupTest();

    mockSvc.search.and.returnValue(of({ hasMore: false, people: [{ name: 'Troy' }], totalCount: 1 }));

    await expectAsync(inputBoxHarness.hasCustomFormError('letterE')).toBeResolvedTo(false);

    await (await lookupHarness.getControl()).setValue('t');
    await lookupHarness.selectSearchResult({ text: 'Troy' });

    await expectAsync(inputBoxHarness.hasCustomFormError('letterE')).toBeResolvedTo(true);
  });
});
```

#### example.service.ts

```typescript
import { Injectable } from '@angular/core';

import { Observable, of } from 'rxjs';
import { delay } from 'rxjs/operators';

import { Person } from './person';
import { LookupAsyncDemoSearchResults } from './search-results';

const people: Person[] = [
  { name: 'Abed' },
  { name: 'Alex' },
  { name: 'Ben' },
  { name: 'Britta' },
  { name: 'Buzz' },
  { name: 'Craig' },
  { name: 'Elroy' },
  { name: 'Garrett' },
  { name: 'Ian' },
  { name: 'Jeff' },
  { name: 'Leonard' },
  { name: 'Neil' },
  { name: 'Pierce' },
  { name: 'Preston' },
  { name: 'Rachel' },
  { name: 'Shirley' },
  { name: 'Todd' },
  { name: 'Troy' },
  { name: 'Vaughn' },
  { name: 'Vicki' },
];

@Injectable({
  providedIn: 'root',
})
export class DemoService {
  public search(searchText: string): Observable<LookupAsyncDemoSearchResults> {
    // Simulate a network call with latency. A real-world application might
    // use Angular's HttpClient to create an Observable from a call to a
    // web service.
    searchText = searchText.toUpperCase();

    const matchingPeople = people.filter((person) => person.name.toUpperCase().includes(searchText));

    return of({
      hasMore: false,
      people: matchingPeople,
      totalCount: matchingPeople.length,
    }).pipe(delay(800));
  }

  public addPerson(person: Person): Observable<number> {
    // Simulate adding a person with a network call.
    if (!people.some((item) => item.name === person.name)) {
      people.unshift(person);
    }

    return of(1).pipe(delay(800));
  }
}
```

#### person.ts

```typescript
export interface Person {
  name: string;
}
```

#### search-results.ts

```typescript
import { Person } from './person';

export interface LookupAsyncDemoSearchResults {
  hasMore: boolean;
  people: Person[];
  totalCount: number;
}
```

### Phone field with basic setup

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { FormBuilder, FormControl, FormGroup, FormsModule, ReactiveFormsModule, Validators } from '@angular/forms';
import { SkyInputBoxModule } from '@skyux/forms';
import { SkyPhoneFieldModule } from '@skyux/phone-field';

/**
 * @title Phone field with basic setup
 */
@Component({
  selector: 'app-phone-field-basic-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [FormsModule, ReactiveFormsModule, SkyInputBoxModule, SkyPhoneFieldModule],
})
export class PhoneFieldBasicExampleComponent {
  public phoneForm: FormGroup;
  public phoneControl: FormControl;

  #formBuilder = inject(FormBuilder);

  constructor() {
    this.phoneControl = this.#formBuilder.control(undefined, {
      validators: Validators.required,
    });
    this.phoneForm = this.#formBuilder.group({
      phoneControl: this.phoneControl,
    });
  }
}
```

#### example.component.html

```html
<div class="sky-theme-padding-inset-balanced-l">
  <form class="phone-field-example" [formGroup]="phoneForm">
    <sky-input-box
      data-sky-id="my-phone-field"
      helpPopoverTitle="How we use your phone number"
      hintText="Enter the phone number where you can be reached before 5 p.m., Monday through Friday."
      labelText="Phone number"
      [helpPopoverContent]="inlineHelpPopover"
    >
      <sky-phone-field [defaultCountry]="'us'">
        <input formControlName="phoneControl" skyPhoneFieldInput />
      </sky-phone-field>
    </sky-input-box>
  </form>
</div>

<ng-template #inlineHelpPopover>
  We use this number for calls and text about your student. We won't use it for other purposes.
  <br />
  <br />
  For more information, see our <a>privacy policy</a>.
</ng-template>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyInputBoxHarness } from '@skyux/forms/testing';
import { SkyPhoneFieldCountry } from '@skyux/phone-field';
import { SkyPhoneFieldHarness } from '@skyux/phone-field/testing';

import { PhoneFieldBasicExampleComponent } from './example.component';

const COUNTRY_AU: SkyPhoneFieldCountry = {
  name: 'Australia',
  iso2: 'au',
  dialCode: '+61',
};

const DATA_SKY_ID = 'my-phone-field';
const VALID_AU_NUMBER = '0212345678';
const VALID_US_NUMBER = '8675555309';

describe('Basic phone field example', () => {
  async function setupTest(options: { dataSkyId: string }): Promise<{
    harness: SkyPhoneFieldHarness;
    fixture: ComponentFixture<PhoneFieldBasicExampleComponent>;
  }> {
    const fixture = TestBed.createComponent(PhoneFieldBasicExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const harness = await (
      await loader.getHarness(SkyInputBoxHarness.with({ dataSkyId: options.dataSkyId }))
    ).queryHarness(SkyPhoneFieldHarness);

    fixture.detectChanges();
    await fixture.whenStable();

    return { harness, fixture };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [PhoneFieldBasicExampleComponent],
    });
  });

  it('should set up phone field input and clear value', async () => {
    const { harness } = await setupTest({
      dataSkyId: DATA_SKY_ID,
    });

    // First, set a value on the phoneField.
    const inputHarness = await harness.getControl();
    await inputHarness.focus();
    await inputHarness.setValue(VALID_US_NUMBER);

    await expectAsync(inputHarness.getValue()).toBeResolvedTo(VALID_US_NUMBER);

    // Now, clear the value.
    await inputHarness.clear();
    await expectAsync(inputHarness.getValue()).toBeResolvedTo('');
  });

  it('should use selected country', async () => {
    const { harness, fixture } = await setupTest({
      dataSkyId: DATA_SKY_ID,
    });

    const inputHarness = await harness.getControl();
    await inputHarness.focus();
    // enter a valid phone number for the default country
    await inputHarness.setValue(VALID_US_NUMBER);

    // expect the model to use the proper dial code and format
    await expectAsync(inputHarness.getValue()).toBeResolvedTo(VALID_US_NUMBER);
    expect(fixture.componentInstance.phoneControl.value).toEqual('(867) 555-5309');

    if (COUNTRY_AU.name) {
      // change the country
      await harness.selectCountry(COUNTRY_AU.name);
    }

    const countryName: string | null = await harness.getSelectedCountryName();

    const countryIos2: string | null = await harness.getSelectedCountryIso2();

    fixture.detectChanges();
    await fixture.whenStable();

    if (COUNTRY_AU.name && countryName) {
      expect(countryName).toBe(COUNTRY_AU.name);
    }
    if (COUNTRY_AU.iso2 && countryIos2) {
      expect(countryIos2).toBe(COUNTRY_AU.iso2);
    }

    // enter a valid phone number for the new country
    await inputHarness.setValue(VALID_AU_NUMBER);

    // expect the model to use the proper dial code and format
    await expectAsync(inputHarness.getValue()).toBeResolvedTo(VALID_AU_NUMBER);
    expect(fixture.componentInstance.phoneControl.value).toEqual('+61 2 1234 5678');
  });
});
```

### Timepicker with basic setup

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import {
  AbstractControl,
  FormBuilder,
  FormControl,
  FormGroup,
  FormsModule,
  ReactiveFormsModule,
  ValidationErrors,
  Validators,
} from '@angular/forms';
import { SkyTimepickerModule, SkyTimepickerTimeOutput } from '@skyux/datetime';
import { SkyInputBoxModule } from '@skyux/forms';

interface DemoForm {
  time: FormControl<SkyTimepickerTimeOutput | string>;
}

function isTimepickerOutput(value: unknown): value is SkyTimepickerTimeOutput {
  return !!(value && typeof value === 'object' && 'minute' in value);
}

function validateTime(control: AbstractControl<SkyTimepickerTimeOutput | string>): ValidationErrors | null {
  const minute = isTimepickerOutput(control.value) ? control.value.minute : undefined;

  return minute && minute % 15 !== 0 ? { invalidMinute: true } : null;
}

/**
 * @title Timepicker with basic setup
 */
@Component({
  selector: 'app-datetime-timepicker-basic-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [FormsModule, ReactiveFormsModule, SkyInputBoxModule, SkyTimepickerModule],
})
export class DatetimeTimepickerBasicExampleComponent {
  protected formGroup: FormGroup<DemoForm>;
  protected time: FormControl<SkyTimepickerTimeOutput | string>;

  protected hintText = 'Choose a time that allows for late arrivals.';

  public helpPopoverContent =
    'Allow time to complete all activities that your team signed up for. All activities take about 30 minutes, except the ropes course, which takes 60 minutes.';

  constructor() {
    this.time = new FormControl('2:45', {
      nonNullable: true,
      validators: [Validators.required, validateTime],
    });

    this.formGroup = inject(FormBuilder).group<DemoForm>({ time: this.time });
  }
}
```

#### example.component.html

```html
<div class="sky-theme-padding-inset-balanced-l">
  <form [formGroup]="formGroup">
    <sky-input-box
      data-sky-id="timepicker-example"
      labelText="Start time"
      [helpPopoverContent]="helpPopoverContent"
      [hintText]="hintText"
    >
      <sky-timepicker #timepicker>
        <input formControlName="time" timeFormat="hh" [skyTimepickerInput]="timepicker" />
      </sky-timepicker>
      @if (time.errors?.['invalidMinute']) {
      <sky-form-error errorName="invalidMinute" errorText="Start time must be a 15-minute increment." />
      }
    </sky-input-box>
  </form>
</div>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyTimepickerHarness } from '@skyux/datetime/testing';
import { SkyInputBoxHarness } from '@skyux/forms/testing';

import { DatetimeTimepickerBasicExampleComponent } from './example.component';

describe('Basic timepicker example', () => {
  async function setupTest(options: { dataSkyId: string }): Promise<{
    inputHarness: SkyInputBoxHarness;
    timepickerHarness: SkyTimepickerHarness;
    fixture: ComponentFixture<DatetimeTimepickerBasicExampleComponent>;
  }> {
    const fixture = TestBed.createComponent(DatetimeTimepickerBasicExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const inputHarness = await loader.getHarness(SkyInputBoxHarness.with({ dataSkyId: options.dataSkyId }));
    const timepickerHarness = await inputHarness.queryHarness(SkyTimepickerHarness);

    fixture.detectChanges();
    await fixture.whenStable();

    return { inputHarness, timepickerHarness, fixture };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [DatetimeTimepickerBasicExampleComponent],
    });
  });

  it('should have initial setup values', async () => {
    const { inputHarness, timepickerHarness, fixture } = await setupTest({
      dataSkyId: 'timepicker-example',
    });

    await expectAsync(inputHarness.getHintText()).toBeResolvedTo('Choose a time that allows for late arrivals.');

    await timepickerHarness.clickSelectorButton();

    await inputHarness.clickHelpInline();
    await expectAsync(inputHarness.getHelpPopoverContent()).toBeResolvedTo(
      fixture.componentInstance.helpPopoverContent,
    );

    await timepickerHarness.clickSelectorButton();
    const selectorHarness = await timepickerHarness.getTimepickerSelector();
    await expectAsync(selectorHarness.getSelectedValue()).toBeResolvedTo('2:45 AM');
    await expectAsync((await timepickerHarness.getControl()).isDisabled()).toBeResolvedTo(false);
  });

  it('should throw an error if selecting an invalid time', async () => {
    const { inputHarness, timepickerHarness } = await setupTest({
      dataSkyId: 'timepicker-example',
    });

    await timepickerHarness.clickSelectorButton();
    const selectorHarness = await timepickerHarness.getTimepickerSelector();

    await selectorHarness.clickMinute('40');
    await expectAsync(inputHarness.hasCustomFormError('invalidMinute')).toBeResolvedTo(true);
  });
});
```
