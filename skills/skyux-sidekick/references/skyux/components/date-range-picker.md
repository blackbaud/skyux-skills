---
Title: Date range picker
Reference: https://developer.blackbaud.com/skyux/components/date-range-picker
---

# Date range picker

The date range picker's text input and dropdown let users select a date range from a set of well-known options.

## Usage

### Use when

Use the date range picker when users need to select a range of dates or a single date relative to the current day, such as yesterday.

## Anatomy

1

Label

2

Select field

3

Help inline button (optional)

4

Hint text (optional)

![image](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/date-range-picker/date-range-picker-anatomy.cebe74bf.png)

## Options

### Help inline button

When you need to supplement a date range picker label with additional information but don't require persistent inline help, you can place a [help inline button](./help-inline.md) beside the label to invoke contextual user assistance.

### Hint text

To highlight important considerations about a date range picker, use hint text. This persistent inline help can explain details such as:

- The correct format
- Any constraints on the input
- Additional instructions or context, such as how data is used

### Stacked margin

For consistent vertical spacing when a date range picker is immediately followed by another form input, use `stacked` to add a bottom margin that visually separates the date range picker from the form input under it. For more information about spacing on forms, see the [form layout guidelines](../design/guidelines/form-design.md#form-layout).

Don't use `stacked` when the date range picker:

- Is the last input before a [field group](./field-group.md)
- Is the last input on a form
- Is followed by one or more conditional fields (use `sky-theme-margin-bottom-s` instead for closely related fields)

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/date-range-picker/date-range-picker-options-stacked.604bf70b.png)

## Behavior and states

### Specific range

When users select "Specific range," from and to date fields appear.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/date-range-picker/date-range-picker-behavior-specific-range.88feb132.png)

### Responsiveness

On smaller viewports, the date fields that appear when users select "Specific range" reflow into a one-column layout.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/date-range-picker/date-range-picker-behavior-responsive.749272a5.png)

## Related information

### Components

- [Datepicker](./datepicker.md)
- [Field group](./field-group.md)
- [Help inline button](./help-inline.md)
- [Input box](./input-box.md)

### Guidelines

- [Form design](../design/guidelines/form-design.md)

## Installation

NPM package

`@skyux/datetime`[View in NPM](https://www.npmjs.com/package/@skyux/datetime) | [View in GitHub](https://github.com/blackbaud/skyux/blob/main/libs/components/datetime/src/lib/modules/date-range-picker/date-range-picker.module.ts#L10)

Install with NPM

`npm install --save-exact @skyux/datetime`

## SkyDateRangePickerModule

Type: Module

`import { SkyDateRangePickerModule } from '@skyux/datetime';`

## SkyDateRangePickerComponent

Type: Component

Selector: `sky-date-range-picker`

### Inputs

#### `calculatorIds: SkyDateRangeCalculatorId[]`

IDs for the date range options to include in the picker's dropdown. The options specify calculator objects that return two `Date` objects to represent date ranges. By default, this property includes all `SkyDateRangeCalculatorId` values.

#### `dateFormat: string | undefined`

The date format for [the `sky-datepicker` components](./datepicker.md) that make up the date range picker. The text input is a composite component of up to two `sky-datepicker` components.

Default: `"MM/DD/YYYY"`

#### `disabled: boolean`

Whether to disable the date range picker on template-driven forms. Don't use this input on reactive forms because they may overwrite the input or leave the control out of sync. To set the disabled state on reactive forms, use the `FormControl` instead.

Default: `false`

#### `helpKey: string | undefined`

A help key that identifies the global help content to display. When specified along with `labelText`, a [help inline](./help-inline.md) button is placed beside the date range picker label. Clicking the button invokes [global help](../learn/develop/global-help.md) as configured by the application. This property only applies when `labelText` is also specified.

#### `helpPopoverContent: string | TemplateRef<unknown> | undefined`

The content of the help popover. When specified along with `labelText`, a [help inline](./help-inline.md) button is added to date range picker. The help inline button displays a [popover](./popover.md) when clicked using the specified content and optional title. This property only applies when `labelText` is also specified.

#### `helpPopoverTitle: string | undefined`

The title of the help popover. This property only applies when `helpPopoverContent` is also specified.

#### `hintText: string | undefined`

[Persistent inline help text](../design/guidelines/user-assistance.md#inline-help) that provides additional context to the user.

#### `label: string | undefined`

Warning: **Deprecated.** Use the `labelText` input instead.

The label for the date range picker.

#### `labelText: string | undefined`

The text to display as the date range picker's label.

#### `stacked: boolean`

Whether the date range picker is stacked on another form component. When specified, the appropriate vertical spacing is automatically added to the date range picker.

Default: `false`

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

## SkyDateRangeService

Type: Service

Creates and manages `SkyDateRangeCalculator` instances.

### Properties

#### `calculators: SkyDateRangeCalculator[]`

### Methods

#### `createCalculator(config: SkyDateRangeCalculatorConfig): SkyDateRangeCalculator`

Creates a custom date range calculator.

#### Parameters

##### `config: SkyDateRangeCalculatorConfig`

The calculator config.

#### Returns

`SkyDateRangeCalculator`

#### `filterCalculators(calculatorIds: SkyDateRangeCalculatorId[]): SkyDateRangeCalculator[]`

Returns calculators from an array of calculator IDs.

#### Parameters

##### `calculatorIds: SkyDateRangeCalculatorId[]`

The array of calculator IDs.

#### Returns

`SkyDateRangeCalculator[]`

#### `getCalculatorById(id: SkyDateRangeCalculatorId): Promise<SkyDateRangeCalculator>`

Warning: **Deprecated.** Call `filterCalculators()` instead.

Returns a calculator from a calculator ID.

#### Parameters

##### `id: SkyDateRangeCalculatorId`

The calculator ID.

#### Returns

`Promise<SkyDateRangeCalculator>`

#### `getCalculators(ids: SkyDateRangeCalculatorId[]): Promise<SkyDateRangeCalculator[]>`

Warning: **Deprecated.** Call `filterCalculators()` instead.

Returns calculators from an array of calculator IDs.

#### Parameters

##### `ids: SkyDateRangeCalculatorId[]`

The array of calculator IDs.

#### Returns

`Promise<SkyDateRangeCalculator[]>`

## SkyDateRange

Type: Interface

SkyDateRange - TypeScript

    interface SkyDateRange {
      endDate?: Date | null;
      startDate?: Date | null;
    }

### Properties

#### `endDate?: Date | null`

The last date in the date range.

#### `startDate?: Date | null`

The first date in the date range.

## SkyDateRangeCalculation

Type: Interface

Represents the returned value of a `SkyDateRangeCalculator`.

SkyDateRangeCalculation - TypeScript

    interface SkyDateRangeCalculation {
      calculatorId: SkyDateRangeCalculatorId;
      endDate?: Date | null;
      startDate?: Date | null;
    }

### Properties

#### `calculatorId: SkyDateRangeCalculatorId`

The calculator that determines the dates in the date range.

#### `endDate?: Date | null`

The last date in the date range.

#### `startDate?: Date | null`

The first date in the date range.

## SkyDateRangeCalculator

Type: Class

Represents the calculator.

### Properties

#### `calculatorId: SkyDateRangeCalculatorId`

The calculator ID that specifies calculator objects that represent date ranges.

#### `shortDescription: string`

Warning: **Deprecated.** Subscribe to the `shortDescription$` observable instead.

The text to display in the calculator select menu.

#### `type: SkyDateRangeCalculatorType`

The type of calculations available for the date range.

#### `shortDescription$: Observable<string>`

The text to display in the calculator select menu.

### Methods

#### `getValue(startDateInput?: Date | null, endDateInput?: Date | null): SkyDateRangeCalculation`

Gets the current value of the calculator.

#### Parameters

##### `startDateInput?: Date | null`

The start date.

##### `endDateInput?: Date | null`

The end date.

#### Returns

`SkyDateRangeCalculation`

#### `validate(value?: SkyDateRange): ValidationErrors | null`

Performs synchronous validation against the control.

#### Parameters

##### `value?: SkyDateRange`

#### Returns

`ValidationErrors | null`

## SkyDateRangeCalculatorConfig

Type: Interface

The configuration for a date range calculator.

SkyDateRangeCalculatorConfig - TypeScript

    interface SkyDateRangeCalculatorConfig {
      getValue: SkyDateRangeCalculatorGetValueFunction;
      shortDescription: string;
      type: SkyDateRangeCalculatorType;
      validate?: SkyDateRangeCalculatorValidateFunction;
    }

### Properties

#### `getValue: SkyDateRangeCalculatorGetValueFunction`

A callback function that returns a `SkyDateRange` value.

#### `shortDescription: string`

Text to display within the calculator select menu to represent your calculator.

#### `type: SkyDateRangeCalculatorType`

The type of calculator to create.

#### `validate?: SkyDateRangeCalculatorValidateFunction`

A callback function that accepts user-selected start and end dates. Returning an Angular `ValidationErrors` value invalidates the date range form control.

## SkyDateRangeCalculatorId

Type: Enumeration

`SkyDateRangeCalculatorId` values specify calculator objects that return two `Date` objects to represent date ranges. The values populate the options in the date range picker's dropdown. SKY UX uses `SkyDateRangeService` to create calculators and configures each one with a `validate` function to confirm that dates are compatible. For example, `validate` functions ensure that start dates are before end dates. SKY UX also configures calculators to call a `getValue` function after the `validate` function and return a range of two `Date` objects.

SkyDateRangeCalculatorId - TypeScript

    enum SkyDateRangeCalculatorId {
      After = 2,
      AnyTime = 0,
      Before = 1,
      LastCalendarYear = 16,
      LastFiscalYear = 19,
      LastMonth = 10,
      LastQuarter = 13,
      LastWeek = 7,
      NextCalendarYear = 18,
      NextFiscalYear = 21,
      NextMonth = 12,
      NextQuarter = 15,
      NextWeek = 9,
      SpecificRange = 3,
      ThisCalendarYear = 17,
      ThisFiscalYear = 20,
      ThisMonth = 11,
      ThisQuarter = 14,
      ThisWeek = 8,
      Today = 5,
      Tomorrow = 6,
      Yesterday = 4,
    }

### Properties

#### `SkyDateRangeCalculatorId.After`

Enables users to select a start date with no end date.

#### `SkyDateRangeCalculatorId.AnyTime`

Selects no dates and considers all dates within the date range. This is the default selection.

#### `SkyDateRangeCalculatorId.Before`

Enables users to select an end date with no starting date.

#### `SkyDateRangeCalculatorId.LastCalendarYear`

Sets the start date to the first day of the year before the current year and the end date to the last day of that year.

#### `SkyDateRangeCalculatorId.LastFiscalYear`

Sets the start date to the first day of the fiscal year before the current fiscal year and the end date to the last day of that fiscal year. The fiscal year is Oct. 1 to Sept. 30.

#### `SkyDateRangeCalculatorId.LastMonth`

Sets the start date to the first day of the month before the current month and the end date to the last day of that month.

#### `SkyDateRangeCalculatorId.LastQuarter`

Sets the start date to the first day of the quarter before the current quarter and the end date to the last day of that quarter. Quarters are January to March, April to June, July to September, and October to December.

#### `SkyDateRangeCalculatorId.LastWeek`

Sets the start date to Sunday of the week before the current week and the end date to Saturday of that week.

#### `SkyDateRangeCalculatorId.NextCalendarYear`

Sets the start date to the first day of the year after the current year and the end date to the last day of that year.

#### `SkyDateRangeCalculatorId.NextFiscalYear`

Sets the start date to the first day of the fiscal year after the current fiscal year and the end date to the last day of that fiscal year. The fiscal year is Oct. 1 to Sept. 30.

#### `SkyDateRangeCalculatorId.NextMonth`

Sets the start date to the first day of the month after the current month and the end date to the last day of that month.

#### `SkyDateRangeCalculatorId.NextQuarter`

Sets the start date to the first day of the quarter after the current quarter and the end date to the last day of that quarter. Quarters are January to March, April to June, July to September, and October to December.

#### `SkyDateRangeCalculatorId.NextWeek`

Sets the start date to Sunday of the week after the current week and the end date to Saturday of that week.

#### `SkyDateRangeCalculatorId.SpecificRange`

Enables users to select specific start and end dates.

#### `SkyDateRangeCalculatorId.ThisCalendarYear`

Sets the start date to the first day of the current year and the end date to the last day of the year.

#### `SkyDateRangeCalculatorId.ThisFiscalYear`

Sets the start date to the first day of the current fiscal year and the end date to the last day of the fiscal year. The fiscal year is Oct. 1 to Sept. 30.

#### `SkyDateRangeCalculatorId.ThisMonth`

Sets the start date to the first day of the current month and the end date to the last day of the month.

#### `SkyDateRangeCalculatorId.ThisQuarter`

Sets the start date to the first day of the current quarter and the end date to the last day of the quarter. Quarters are January to March, April to June, July to September, and October to December.

#### `SkyDateRangeCalculatorId.ThisWeek`

Sets the start date to Sunday of the current week and the end date to Saturday.

#### `SkyDateRangeCalculatorId.Today`

Sets the start and end dates to the current day.

#### `SkyDateRangeCalculatorId.Tomorrow`

Sets the start and end dates to the day after the current day.

#### `SkyDateRangeCalculatorId.Yesterday`

Sets the start and end dates to the day before the current day.

## SkyDateRangeCalculatorType

Type: Enumeration

The types of calculations available for a date range calculator.

SkyDateRangeCalculatorType - TypeScript

    enum SkyDateRangeCalculatorType {
      After = 0,
      Before = 1,
      Range = 2,
      Relative = 3,
    }

### Properties

#### `SkyDateRangeCalculatorType.After`

Includes an input for a date after the current date.

#### `SkyDateRangeCalculatorType.Before`

Includes an input for a date before the current date.

#### `SkyDateRangeCalculatorType.Range`

Includes two inputs for a range of dates.

#### `SkyDateRangeCalculatorType.Relative`

Does not accept any input but calculates a specific range based on the current date.

## SkyDateRangeCalculatorGetValueFunction

Type: Type alias

SkyDateRangeCalculatorGetValueFunction - TypeScript

    type SkyDateRangeCalculatorGetValueFunction = (startDateInput?: Date | null, endDateInput?: Date | null) => SkyDateRange

## SkyDateRangeCalculatorValidateFunction

Type: Type alias

SkyDateRangeCalculatorValidateFunction - TypeScript

    type SkyDateRangeCalculatorValidateFunction = (value?: SkyDateRange) => ValidationErrors | null

SKY UX test harnesses are built upon Angular CDK component harnesses. For more information see the [Angular CDK component harness documentation](https://material.angular.io/cdk/test-harnesses/overview).

## SkyDateRangePickerHarness

Type: Class

`import { SkyDateRangePickerHarness } from '@skyux/datetime/testing';`

Harness for interacting with date range picker components in tests.

### Methods

#### `clickHelpInline(): Promise<void>`

Clicks the help inline button.

#### Returns

`Promise<void>`

#### `getEndDateValue(): Promise<string>`

Gets the end date value.

#### Returns

`Promise<string>`

#### `getHelpPopoverContent(): Promise<string | undefined>`

Gets the help popover content.

#### Returns

`Promise<string | undefined>`

#### `getHelpPopoverTitle(): Promise<string | undefined>`

Gets the help inline popover title.

#### Returns

`Promise<string | undefined>`

#### `getHintText(): Promise<string>`

Gets the hint text.

#### Returns

`Promise<string>`

#### `getLabelText(): Promise<string>`

Gets the label text.

#### Returns

`Promise<string>`

#### `getSelectedCalculator(): Promise<SkyDateRangeCalculatorId>`

Gets the selected calculator ID.

#### Returns

`Promise<SkyDateRangeCalculatorId>`

#### `getStartDateValue(): Promise<string>`

Gets the start date value.

#### Returns

`Promise<string>`

#### `hasEndDateBeforeStartDateError(): Promise<boolean>`

Whether date range picker end date before start date error is thrown.

#### Returns

`Promise<boolean>`

#### `hasEndDateRequiredError(): Promise<boolean>`

Whether end date input has required error.

#### Returns

`Promise<boolean>`

#### `hasError(errorName: string): Promise<boolean>`

Whether a custom error has fired.

#### Parameters

##### `errorName: string`

`errorName` property of the custom `sky-form-error`.

#### Returns

`Promise<boolean>`

#### `hasStartDateRequiredError(): Promise<boolean>`

Whether start date input has required error.

#### Returns

`Promise<boolean>`

#### `isDisabled(): Promise<boolean>`

Whether the date range picker component is disabled.

#### Returns

`Promise<boolean>`

#### `isEndDateVisible(): Promise<boolean>`

Whether end date datepicker is visible.

#### Returns

`Promise<boolean>`

#### `isStacked(): Promise<boolean>`

Whether the date range picker has stacked enabled.

#### Returns

`Promise<boolean>`

#### `isStartDateVisible(): Promise<boolean>`

Whether start date datepicker is visible.

#### Returns

`Promise<boolean>`

#### `selectCalculator(calculatorId: SkyDateRangeCalculatorId): Promise<void>`

Selects the specified calculator.

#### Parameters

##### `calculatorId: SkyDateRangeCalculatorId`

#### Returns

`Promise<void>`

#### `setEndDateValue(newDate: string): Promise<void>`

Sets the end date.

#### Parameters

##### `newDate: string`

date input as a formatted string.

#### Returns

`Promise<void>`

#### `setStartDateValue(newDate: string): Promise<void>`

Sets the start date.

#### Parameters

##### `newDate: string`

date input as a formatted string.

#### Returns

`Promise<void>`

#### `SkyDateRangePickerHarness.with(filters: SkyDateRangePickerFilters): HarnessPredicate<SkyDateRangePickerHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyDateRangePickerHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyDateRangePickerFilters`

#### Returns

`HarnessPredicate<SkyDateRangePickerHarness>`

## SkyDateRangePickerFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkyDateRangePickerHarness` instances.

SkyDateRangePickerFilters - TypeScript

    interface SkyDateRangePickerFilters {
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

### Date range picker with basic setup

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
import { SkyDateRangeCalculation, SkyDateRangeCalculatorId, SkyDateRangePickerModule } from '@skyux/datetime';

function dateRangeExcludesWeekend(control: AbstractControl<SkyDateRangeCalculation>): ValidationErrors | null {
  const startDate = control.value.startDate;
  const endDate = control.value.endDate;

  const isWeekend = (value: unknown): boolean => {
    return value instanceof Date && (value.getDay() === 6 || value.getDay() === 0);
  };

  if (isWeekend(startDate) || isWeekend(endDate)) {
    return { dateWeekend: true };
  }

  return null;
}

/**
 * @title Date range picker with basic setup
 */
@Component({
  selector: 'app-datetime-date-range-picker-basic-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [FormsModule, ReactiveFormsModule, SkyDateRangePickerModule],
})
export class DatetimeDateRangePickerBasicExampleComponent {
  protected dateFormat: string | undefined;
  protected disabled = false;
  protected hintText = 'Donations received today are updated at the top of each hour.';
  protected labelText = 'Last donation';

  protected lastDonation = new FormControl<SkyDateRangeCalculation>(
    {
      value: {
        calculatorId: SkyDateRangeCalculatorId.AnyTime,
      },
      disabled: this.disabled,
    },
    {
      nonNullable: true,
      validators: [dateRangeExcludesWeekend],
    },
  );

  protected formGroup = inject(FormBuilder).group({
    lastDonation: this.lastDonation,
  });
}
```

#### example.component.html

```html
<div class="sky-theme-padding-inset-balanced-l">
  <form [formGroup]="formGroup">
    <sky-date-range-picker
      data-sky-id="last-donation"
      formControlName="lastDonation"
      [dateFormat]="dateFormat"
      [helpPopoverContent]="inlineHelpPopover"
      [hintText]="hintText"
      [labelText]="labelText"
    >
      @if (lastDonation.errors?.['dateWeekend']) {
      <sky-form-error errorName="dateWeekend" errorText="Do not pick a weekend." />
      }
    </sky-date-range-picker>
  </form>
</div>

<ng-template #inlineHelpPopover>
  By default, donations include one-time gifts, pledges, and matching gifts. To customize, see <a>Giving settings</a>.
</ng-template>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyDateRangeCalculatorId } from '@skyux/datetime';
import { SkyDateRangePickerHarness } from '@skyux/datetime/testing';

import { DatetimeDateRangePickerBasicExampleComponent } from '../../date-range-picker/basic/example.component';

describe('Basic date range picker example', () => {
  async function setupTest(options: { dataSkyId: string }): Promise<{
    harness: SkyDateRangePickerHarness;
    fixture: ComponentFixture<DatetimeDateRangePickerBasicExampleComponent>;
  }> {
    const fixture = TestBed.createComponent(DatetimeDateRangePickerBasicExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const harness = await loader.getHarness(SkyDateRangePickerHarness.with({ dataSkyId: options.dataSkyId }));

    fixture.detectChanges();
    await fixture.whenStable();

    return { harness, fixture };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [DatetimeDateRangePickerBasicExampleComponent],
    });
  });

  it('should set initial value', async () => {
    const { harness } = await setupTest({
      dataSkyId: 'last-donation',
    });

    await expectAsync(harness.getLabelText()).toBeResolvedTo('Last donation');
    await expectAsync(harness.getHintText()).toBeResolvedTo(
      'Donations received today are updated at the top of each hour.',
    );
    await harness.clickHelpInline();
    await expectAsync(harness.getHelpPopoverContent()).toBeResolvedTo(
      'By default, donations include one-time gifts, pledges, and matching gifts. To customize, see Giving settings.',
    );
  });

  it('should throw an error if a weekend is selected', async () => {
    const { harness } = await setupTest({
      dataSkyId: 'last-donation',
    });

    await harness.selectCalculator(SkyDateRangeCalculatorId.SpecificRange);
    await harness.setEndDateValue('05/22/2022');

    await expectAsync(harness.hasError('dateWeekend')).toBeResolvedTo(true);
  });
});
```

### Date range picker with help key

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { FormBuilder, FormControl, FormsModule, ReactiveFormsModule } from '@angular/forms';
import { SkyDateRangeCalculation, SkyDateRangeCalculatorId, SkyDateRangePickerModule } from '@skyux/datetime';

/**
 * @title Date range picker with help key
 */
@Component({
  selector: 'app-datetime-date-range-picker-help-key-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [FormsModule, ReactiveFormsModule, SkyDateRangePickerModule],
})
export class DatetimeDateRangePickerHelpKeyExampleComponent {
  protected dateFormat: string | undefined;
  protected disabled = false;
  protected hintText = 'Donations received today are updated at the top of each hour.';
  protected labelText = 'Last donation';

  protected lastDonation = new FormControl<SkyDateRangeCalculation>(
    {
      value: {
        calculatorId: SkyDateRangeCalculatorId.AnyTime,
      },
      disabled: this.disabled,
    },
    {
      nonNullable: true,
    },
  );

  protected formGroup = inject(FormBuilder).group({
    lastDonation: this.lastDonation,
  });
}
```

#### example.component.html

```html
<div class="sky-theme-padding-inset-balanced-l">
  <form [formGroup]="formGroup">
    <sky-date-range-picker
      data-sky-id="last-donation"
      formControlName="lastDonation"
      helpKey="dates-help"
      [dateFormat]="dateFormat"
      [hintText]="hintText"
      [labelText]="labelText"
    />
  </form>
</div>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyHelpTestingController, SkyHelpTestingModule } from '@skyux/core/testing';
import { SkyDateRangePickerHarness } from '@skyux/datetime/testing';

import { DatetimeDateRangePickerHelpKeyExampleComponent } from './example.component';

describe('Basic date range picker example', () => {
  async function setupTest(options: { dataSkyId: string }): Promise<{
    harness: SkyDateRangePickerHarness;
    fixture: ComponentFixture<DatetimeDateRangePickerHelpKeyExampleComponent>;
    helpController: SkyHelpTestingController;
  }> {
    const fixture = TestBed.createComponent(DatetimeDateRangePickerHelpKeyExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const helpController = TestBed.inject(SkyHelpTestingController);

    const harness = await loader.getHarness(SkyDateRangePickerHarness.with({ dataSkyId: options.dataSkyId }));

    fixture.detectChanges();
    await fixture.whenStable();

    return { harness, fixture, helpController };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [DatetimeDateRangePickerHelpKeyExampleComponent, SkyHelpTestingModule],
    });
  });

  it('should set initial value', async () => {
    const { harness } = await setupTest({
      dataSkyId: 'last-donation',
    });

    await expectAsync(harness.getLabelText()).toBeResolvedTo('Last donation');
    await expectAsync(harness.getHintText()).toBeResolvedTo(
      'Donations received today are updated at the top of each hour.',
    );
  });

  it('should have the correct help key', async () => {
    const { harness, helpController } = await setupTest({
      dataSkyId: 'last-donation',
    });

    await harness.clickHelpInline();

    helpController.expectCurrentHelpKey('dates-help');
  });
});
```

### Date range picker with custom calculator

#### example.component.ts (primary file)

```typescript
import { Component, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { FormBuilder, FormControl, ReactiveFormsModule, ValidationErrors } from '@angular/forms';
import {
  SkyDateRangeCalculation,
  SkyDateRangeCalculator,
  SkyDateRangeCalculatorId,
  SkyDateRangeCalculatorType,
  SkyDateRangePickerModule,
  SkyDateRangeService,
} from '@skyux/datetime';

import { map, startWith, switchMap } from 'rxjs';

/**
 * @title Date range picker with custom calculator
 */
@Component({
  selector: 'app-datetime-date-range-picker-custom-calculator-example',
  templateUrl: './example.component.html',
  imports: [ReactiveFormsModule, SkyDateRangePickerModule],
})
export class DatetimeDateRangePickerCustomCalculatorExampleComponent {
  readonly #dateRangeSvc = inject(SkyDateRangeService);

  protected customCalculators: SkyDateRangeCalculatorId[] | undefined;
  protected disabled = false;
  protected hintText = 'Donations received today are updated at the top of each hour.';
  protected labelText = 'Last donation';

  protected lastDonation = new FormControl<SkyDateRangeCalculation>(
    {
      value: {
        calculatorId: SkyDateRangeCalculatorId.AnyTime,
      },
      disabled: this.disabled,
    },
    { nonNullable: true },
  );

  protected formGroup = inject(FormBuilder).group({
    lastDonation: this.lastDonation,
  });

  protected readonly selectedCalculatorDescription = toSignal(
    this.lastDonation.valueChanges.pipe(
      startWith(this.lastDonation.value),
      switchMap((value) => this.#getCalculatorById(value.calculatorId).shortDescription$),
    ),
  );

  // The picker updates the control after a delay, so derive the error state
  // from status changes to keep it in sync under OnPush change detection.
  protected readonly hasDateIsAfterTodayError = toSignal(
    this.lastDonation.statusChanges.pipe(
      map(() => {
        const dateRangeError = this.lastDonation.getError('skyDateRange') as {
          errors?: ValidationErrors;
        } | null;

        return !!dateRangeError?.errors?.['dateIsAfterToday'];
      }),
    ),
    { initialValue: false },
  );

  constructor() {
    const since1999Calculator = this.#dateRangeSvc.createCalculator({
      shortDescription: 'Since 1999',
      type: SkyDateRangeCalculatorType.Relative,
      getValue: () => {
        return {
          startDate: new Date('1/1/1999'),
          endDate: new Date(),
        };
      },
    });

    const dateBeforeToday = this.#dateRangeSvc.createCalculator({
      shortDescription: 'Date before today',
      type: SkyDateRangeCalculatorType.Before,
      validate: (value): ValidationErrors | null => {
        if (value?.endDate && value.endDate > new Date()) {
          return {
            dateIsAfterToday: true,
          };
        }

        return null;
      },
      getValue: () => {
        return {
          endDate: new Date(),
        };
      },
    });

    this.customCalculators = [
      SkyDateRangeCalculatorId.SpecificRange,
      SkyDateRangeCalculatorId.LastFiscalYear,
      since1999Calculator.calculatorId,
      dateBeforeToday.calculatorId,
      SkyDateRangeCalculatorId.AnyTime,
    ];
  }

  #getCalculatorById(id: SkyDateRangeCalculatorId): SkyDateRangeCalculator {
    return this.#dateRangeSvc.filterCalculators([id])[0];
  }
}
```

#### example.component.html

```html
<div class="sky-theme-padding-inset-balanced-l">
  <form [formGroup]="formGroup">
    <sky-date-range-picker
      data-sky-id="last-donation"
      formControlName="lastDonation"
      [calculatorIds]="customCalculators"
      [helpPopoverContent]="inlineHelpPopover"
      [hintText]="hintText"
      [labelText]="labelText"
    >
      @if (hasDateIsAfterTodayError()) {
      <sky-form-error errorName="dateIsAfterToday" errorText="Enter a date before today." />
      }
    </sky-date-range-picker>
  </form>
  <p>Selected calculator: {{ selectedCalculatorDescription() }}</p>
</div>

<ng-template #inlineHelpPopover>
  By default, donations include one-time gifts, pledges, and matching gifts. To customize, see <a>Giving settings</a>.
</ng-template>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyDateRangeCalculatorId, SkyDateRangeService } from '@skyux/datetime';
import { SkyDateRangePickerHarness } from '@skyux/datetime/testing';

import { firstValueFrom } from 'rxjs';

import { DatetimeDateRangePickerCustomCalculatorExampleComponent } from './example.component';

describe('Date range picker with custom calculator example', () => {
  async function setupTest(): Promise<{
    harness: SkyDateRangePickerHarness;
    fixture: ComponentFixture<DatetimeDateRangePickerCustomCalculatorExampleComponent>;
  }> {
    const fixture = TestBed.createComponent(DatetimeDateRangePickerCustomCalculatorExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const harness = await loader.getHarness(SkyDateRangePickerHarness.with({ dataSkyId: 'last-donation' }));

    fixture.detectChanges();
    await fixture.whenStable();

    return { harness, fixture };
  }

  async function getCustomCalculatorId(shortDescription: string): Promise<SkyDateRangeCalculatorId> {
    for (const calculator of TestBed.inject(SkyDateRangeService).calculators) {
      if ((await firstValueFrom(calculator.shortDescription$)) === shortDescription) {
        return calculator.calculatorId;
      }
    }

    throw new Error(`Could not find calculator "${shortDescription}".`);
  }

  function getSelectedCalculatorText(
    fixture: ComponentFixture<DatetimeDateRangePickerCustomCalculatorExampleComponent>,
  ): string | undefined {
    return (fixture.nativeElement as HTMLElement).querySelector('p')?.textContent?.trim();
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [DatetimeDateRangePickerCustomCalculatorExampleComponent],
      providers: [provideNoopSkyAnimations()],
    });
  });

  it('should set initial values', async () => {
    const { harness, fixture } = await setupTest();

    await expectAsync(harness.getLabelText()).toBeResolvedTo('Last donation');
    await expectAsync(harness.getHintText()).toBeResolvedTo(
      'Donations received today are updated at the top of each hour.',
    );
    await expectAsync(harness.getSelectedCalculator()).toBeResolvedTo(SkyDateRangeCalculatorId.AnyTime);
    await expectAsync(harness.isDisabled()).toBeResolvedTo(false);
    await expectAsync(harness.isStartDateVisible()).toBeResolvedTo(false);
    await expectAsync(harness.isEndDateVisible()).toBeResolvedTo(false);

    expect(getSelectedCalculatorText(fixture)).toBe('Selected calculator: At any time');

    await harness.clickHelpInline();
    await expectAsync(harness.getHelpPopoverContent()).toBeResolvedTo(
      'By default, donations include one-time gifts, pledges, and matching gifts. To customize, see Giving settings.',
    );
  });

  it('should display the selected calculator', async () => {
    const { harness, fixture } = await setupTest();

    await harness.selectCalculator(SkyDateRangeCalculatorId.LastFiscalYear);
    fixture.detectChanges();

    await expectAsync(harness.getSelectedCalculator()).toBeResolvedTo(SkyDateRangeCalculatorId.LastFiscalYear);
    expect(getSelectedCalculatorText(fixture)).toBe('Selected calculator: Last fiscal year');

    await harness.selectCalculator(await getCustomCalculatorId('Since 1999'));
    fixture.detectChanges();

    expect(getSelectedCalculatorText(fixture)).toBe('Selected calculator: Since 1999');
  });

  it('should show start and end dates for a specific range', async () => {
    const { harness } = await setupTest();

    await harness.selectCalculator(SkyDateRangeCalculatorId.SpecificRange);

    await expectAsync(harness.isStartDateVisible()).toBeResolvedTo(true);
    await expectAsync(harness.isEndDateVisible()).toBeResolvedTo(true);

    await harness.setStartDateValue('01/01/2024');
    await harness.setEndDateValue('01/31/2024');

    await expectAsync(harness.getStartDateValue()).toBeResolvedTo('01/01/2024');
    await expectAsync(harness.getEndDateValue()).toBeResolvedTo('01/31/2024');
  });

  it('should show an error when the custom calculator receives a future date', async () => {
    const { harness } = await setupTest();

    await harness.selectCalculator(await getCustomCalculatorId('Date before today'));

    await expectAsync(harness.isStartDateVisible()).toBeResolvedTo(false);
    await expectAsync(harness.isEndDateVisible()).toBeResolvedTo(true);

    const nextYear = new Date().getFullYear() + 1;
    await harness.setEndDateValue(`01/01/${nextYear}`);

    await expectAsync(harness.hasError('dateIsAfterToday')).toBeResolvedTo(true);

    await harness.setEndDateValue('01/01/2020');

    await expectAsync(harness.hasError('dateIsAfterToday')).toBeResolvedTo(false);
  });
});
```
