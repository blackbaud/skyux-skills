---
Title: Field group
Reference: https://developer.blackbaud.com/skyux/components/field-group
---

# Field group

Field groups organize related form inputs and controls into semantic and visual groups on long or complex forms.

## Usage

### Use when

Use field groups to divide long or complex forms into groups of related inputs and controls. Field groups create semantic and visual groups to communicate context and relationships between the elements on a form.

Semantically, a field group creates an HTML `fieldset` element for its contents. It also creates a `legend` element and an `h3` or `h4` heading using the field group label.

Not every form requires field groups. Simple forms with a small number of inputs can use the modal title to establish context and don't require a field group.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/field-group/field-group-usage-1.9c5fb738.png)

Do use field groups to divide long forms into groups of related elements.

Use nested field groups to organize related elements into subgroups in form sections. To communicate hierarchy, adjust heading tags and the visual style of field group labels. For example, you can nest two field groups with `h4` headings in a form section with an `h3` heading. For more details, see the [form design guidelines](../design/guidelines/form-design.md).

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/field-group/field-group-usage-2.9d5c6a75.png)

Do use nested field groups to create subgroups in form sections.

### Don't use when

Don't use field groups when short or simple forms contain a small number of elements and don't require groups.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/field-group/field-group-usage-3.2c8b9e2b.png)

Don't use field groups on short or simple forms that don't require groups.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/field-group/field-group-usage-4.fd2f6f7c.png)

Do create short, simple forms without using field groups.

Don't use field groups to divide a complex task into multiple steps that users should complete in a particular order. Use a [wizard](./tabs-wizard.md) instead.

Don't use field groups for very long forms, especially when users don't need to interact with every group of inputs. Consider using a [sectioned form](./sectioned-form.md) instead.

## Anatomy

1

Heading

2

Help inline button (optional)

3

Hint text (optional)

![image](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/field-group/field-group-anatomy.b2c9872f.png)

## Options

### Heading level and style

By default, field group headings create `h3` headings with a `sky-theme-font-heading-3` visual style. When nesting field groups, adjust the semantic heading tag and the font style to maintain the semantic and visual hierarchy of the form. For more details, see the [form design guidelines](../design/guidelines/form-design.md).

### Help inline button

When you need to supplement a field group with additional information but don't require persistent inline help, you can place a [help inline button](./help-inline.md) beside the label to invoke contextual user assistance.

### Hint text

To highlight important considerations about a field group, use hint text. This persistent inline help can explain details such as:

- The correct format
- Any constraints on the inputs
- Additional instructions or context, such as how data is used

### Stacked margin

To provide consistent vertical spacing between field groups, use `stacked`. This adds a bottom margin to visually separate a field group from another field group or other form content below it. For more information about spacing on forms, see the [form layout guidelines](../design/guidelines/form-design.md).

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/field-group/field-group-stacked-margin.925715bf.png)

## Content

### Headings

Make field group headings succinct and descriptive. Use nouns for field group headings. Don't use verbs or sentences.

For details about the styling for field group headings, see the "Heading level and style" section on this page.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/field-group/field-group-content-1.67c0a533.png)

Don't use full sentences or questions for field group headings.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/field-group/field-group-content-2.6257780e.png)

Do use succinct headings.

### Checkbox and radio button groups

Don't use a field group when the only content is a lone checkbox group or radio button group. Instead, adjust the heading level and heading style on the label for the checkbox group or radio button group. For more details, see [checkboxes](./checkbox.md) and [radio buttons](./radio.md).

For example, if a "General" field group is followed by a "Supported credit cards" section that only includes a checkbox group, use the checkbox group's label to provide an `h3` heading with a `sky-theme-font-heading-3` visual style. An additional heading from a field group would be unnecessary and confusing.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/field-group/field-group-content-3.cda3119e.png)

Don't use a field group with a lone checkbox group or radio button group.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/field-group/field-group-content-4.89ae1ef7.png)

Do adjust the heading level and heading style of the label of a lone checkbox group or radio button group.

Use a field group to organize multiple related checkbox groups or radio button groups and also to organize a checkbox group or radio button group with other form fields. To maintain visual hierarchy within the field group, use the label of the checkbox group or radio button group.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/field-group/field-group-content-5.06dea142.png)

Do use a field group with multiple checkbox groups or radio button groups.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/field-group/field-group-content-6.da1778c6.png)

Do use a field group with a checkbox group or radio button group and other fields, such as input boxes.

## Related information

### Components

- [Checkbox](./checkbox.md)
- [Help inline button](./help-inline.md)
- [Input box](./input-box.md)
- [Radio button](./radio.md)
- [Sectioned form](./sectioned-form.md)
- [Wizard](./tabs-wizard.md)

### Guidelines

- [Form design](../design/guidelines/form-design.md)

## Installation

NPM package

`@skyux/forms`[View in NPM](https://www.npmjs.com/package/@skyux/forms) | [View in GitHub](https://github.com/blackbaud/skyux/blob/main/libs/components/forms/src/lib/modules/field-group/field-group.module.ts#L9)

Install with NPM

`npm install --save-exact @skyux/forms`

## SkyFieldGroupModule

Type: Module

`import { SkyFieldGroupModule } from '@skyux/forms';`

## SkyFieldGroupComponent

Type: Component

Selector: `sky-field-group`

Organizes form fields into a group.

### Inputs

#### `headingHidden: boolean`

Indicates whether to hide the `headingText`.

Default: `false`

#### `headingLevel: SkyFieldGroupHeadingLevel`

The semantic heading level in the document structure.

Default: `3`

#### `headingStyle: SkyFieldGroupHeadingStyle`

The heading [font style](../design/styles/typography.md#headings).

Default: `3`

#### `headingText: string`

The text to display as the field group's heading.

#### `helpKey: string | undefined`

A help key that identifies the global help content to display. When specified along with `headingText`, a [help inline](./help-inline.md) button is placed beside the field group heading. Clicking the button invokes [global help](../learn/develop/global-help.md) as configured by the application. This property only applies when `headingText` is also specified.

#### `helpPopoverContent: string | TemplateRef<unknown> | undefined`

The content of the help popover. When specified along with `headingText`, a [help inline](./help-inline.md) button is added to the field group heading. The help inline button displays a [popover](./popover.md) when clicked using the specified content and optional title. This property only applies when `headingText` is also specified.

#### `helpPopoverTitle: string | undefined`

The title of the help popover. This property only applies when `helpPopoverContent` is also specified.

#### `hintText: string | undefined`

[Persistent inline help text](../design/guidelines/user-assistance.md#inline-help) that provides additional context to the user.

#### `stacked: boolean`

Whether the field group is stacked on another field group. When specified, the appropriate vertical spacing is automatically added to the field group.

Default: `false`

## SkyFieldGroupHeadingLevel

Type: Type alias

SkyFieldGroupHeadingLevel - TypeScript

    type SkyFieldGroupHeadingLevel = 3 | 4

## SkyFieldGroupHeadingStyle

Type: Type alias

SkyFieldGroupHeadingStyle - TypeScript

    type SkyFieldGroupHeadingStyle = 3 | 4

SKY UX test harnesses are built upon Angular CDK component harnesses. For more information see the [Angular CDK component harness documentation](https://material.angular.io/cdk/test-harnesses/overview).

## SkyFieldGroupHarness

Type: Class

`import { SkyFieldGroupHarness } from '@skyux/forms/testing';`

Harness for interacting with a field group component in tests.

### Methods

#### `clickHelpInline(): Promise<void>`

Clicks the help inline button.

#### Returns

`Promise<void>`

#### `getHeadingHidden(): Promise<boolean>`

Whether the heading is hidden.

#### Returns

`Promise<boolean>`

#### `getHeadingLevel(): Promise<SkyFieldGroupHeadingLevel>`

The semantic heading level used for the field group.

#### Returns

`Promise<SkyFieldGroupHeadingLevel>`

#### `getHeadingStyle(): Promise<SkyFieldGroupHeadingStyle>`

The heading style used for the field group.

#### Returns

`Promise<SkyFieldGroupHeadingStyle>`

#### `getHeadingText(): Promise<string | undefined>`

Gets the field group's heading text. If `headingHidden` is true, the text will still be returned.

#### Returns

`Promise<string | undefined>`

#### `getHelpPopoverContent(): Promise<string | undefined>`

Gets the help popover content.

#### Returns

`Promise<string | undefined>`

#### `getHelpPopoverTitle(): Promise<string | undefined>`

Gets the help popover title.

#### Returns

`Promise<string | undefined>`

#### `getHintText(): Promise<string>`

Gets the field group's hint text.

#### Returns

`Promise<string>`

#### `getStacked(): Promise<boolean>`

Whether the field group is stacked.

#### Returns

`Promise<boolean>`

#### `SkyFieldGroupHarness.with(filters: SkyFieldGroupHarnessFilters): HarnessPredicate<SkyFieldGroupHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyFieldGroupHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyFieldGroupHarnessFilters`

#### Returns

`HarnessPredicate<SkyFieldGroupHarness>`

## SkyFieldGroupHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkyFieldGroupHarness` instances.

SkyFieldGroupHarnessFilters - TypeScript

    interface SkyFieldGroupHarnessFilters {
      dataSkyId?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## Code Examples

### Field group with basic setup

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { FormBuilder, FormGroup, FormsModule, ReactiveFormsModule } from '@angular/forms';
import { SkyFieldGroupModule, SkyInputBoxModule } from '@skyux/forms';
import { SkyFluidGridModule } from '@skyux/layout';

/**
 * @title Field group with basic setup
 */
@Component({
  selector: 'app-forms-field-group-basic-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [FormsModule, ReactiveFormsModule, SkyFieldGroupModule, SkyFluidGridModule, SkyInputBoxModule],
})
export class FormsFieldGroupBasicExampleComponent {
  #formBuilder: FormBuilder = inject(FormBuilder);

  protected formGroup: FormGroup;
  protected helpPopoverContent =
    'We use your address to validate your application with regulatory agencies and to send correspondence related to your application.';

  protected states = [
    'AK',
    'AZ',
    'AL',
    'AR',
    'CA',
    'CO',
    'CT',
    'DE',
    'DC',
    'FL',
    'GA',
    'HI',
    'ID',
    'IL',
    'IN',
    'IA',
    'KS',
    'KY',
    'LA',
    'ME',
    'MD',
    'MA',
    'MI',
    'MN',
    'MS',
    'MO',
    'MT',
    'NE',
    'NV',
    'NH',
    'NJ',
    'NM',
    'NY',
    'NC',
    'ND',
    'OH',
    'OK',
    'OR',
    'PA',
    'RI',
    'SC',
    'SD',
    'TN',
    'TX',
    'UT',
    'VT',
    'VA',
    'WA',
    'WV',
    'WI',
    'WY',
  ];

  constructor() {
    this.formGroup = this.#formBuilder.group({
      streetAddress: this.#formBuilder.control(undefined),
      city: this.#formBuilder.control(undefined),
      state: this.#formBuilder.control(undefined),
      zipCode: this.#formBuilder.control(undefined),
    });
  }
}
```

#### example.component.html

```html
<div class="sky-theme-padding-inset-balanced-l">
  <form [formGroup]="formGroup">
    <sky-field-group
      headingText="Address"
      hintText="We use this address for your end-of-year statement."
      [headingStyle]="4"
      [helpPopoverContent]="helpPopoverContent"
    >
      <sky-fluid-grid gutterSize="small">
        <sky-row>
          <sky-column [screenXSmall]="12">
            <sky-input-box labelText="Street address" stacked="true">
              <input formControlName="streetAddress" spellcheck="false" type="text" />
            </sky-input-box>
          </sky-column>
        </sky-row>
        <sky-row>
          <sky-column [screenSmall]="5">
            <sky-input-box labelText="City" stacked="true">
              <input formControlName="city" spellcheck="false" type="text" />
            </sky-input-box>
          </sky-column>
          <sky-column [screenSmall]="5" [screenXSmall]="8">
            <sky-input-box labelText="State" stacked="true">
              <select formControlName="state">
                <option [attr.value]="undefined"></option>
                @for (state of states; track state) {
                <option [value]="state">{{ state }}</option>
                }
              </select>
            </sky-input-box>
          </sky-column>
          <sky-column [screenSmall]="2" [screenXSmall]="4">
            <sky-input-box labelText="Zip code">
              <input formControlName="zipCode" maxlength="5" type="text" />
            </sky-input-box>
          </sky-column>
        </sky-row>
      </sky-fluid-grid>
    </sky-field-group>
  </form>
</div>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { By } from '@angular/platform-browser';
import { SkyFieldGroupHarness } from '@skyux/forms/testing';

import { FormsFieldGroupBasicExampleComponent } from './example.component';

describe('Field group basic example', () => {
  async function setupTest(): Promise<{
    fieldGroupHarness: SkyFieldGroupHarness;
    fixture: ComponentFixture<FormsFieldGroupBasicExampleComponent>;
  }> {
    const fixture = TestBed.createComponent(FormsFieldGroupBasicExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const fieldGroupHarness = await loader.getHarness(SkyFieldGroupHarness);

    return { fieldGroupHarness, fixture };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [FormsFieldGroupBasicExampleComponent],
    });
  });

  it('should show the address heading', async () => {
    const { fieldGroupHarness } = await setupTest();

    await expectAsync(fieldGroupHarness.getHeadingText()).toBeResolvedTo('Address');
  });

  it('should let the user select a state', async () => {
    const { fixture } = await setupTest();
    const select = fixture.debugElement.query(By.css('select')).nativeElement as HTMLSelectElement;

    select.value = 'CA';
    select.dispatchEvent(new Event('change'));
    fixture.detectChanges();
    await fixture.whenStable();

    expect(select.value).toBe('CA');
  });
});
```

### Field group with help key

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { FormBuilder, FormGroup, FormsModule, ReactiveFormsModule } from '@angular/forms';
import { SkyFieldGroupModule, SkyInputBoxModule } from '@skyux/forms';
import { SkyFluidGridModule } from '@skyux/layout';

/**
 * @title Field group with help key
 */
@Component({
  selector: 'app-forms-field-group-help-key-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [FormsModule, ReactiveFormsModule, SkyFieldGroupModule, SkyFluidGridModule, SkyInputBoxModule],
})
export class FormsFieldGroupHelpKeyExampleComponent {
  #formBuilder: FormBuilder = inject(FormBuilder);

  protected formGroup: FormGroup;
  protected states = [
    'AK',
    'AZ',
    'AL',
    'AR',
    'CA',
    'CO',
    'CT',
    'DE',
    'DC',
    'FL',
    'GA',
    'HI',
    'ID',
    'IL',
    'IN',
    'IA',
    'KS',
    'KY',
    'LA',
    'ME',
    'MD',
    'MA',
    'MI',
    'MN',
    'MS',
    'MO',
    'MT',
    'NE',
    'NV',
    'NH',
    'NJ',
    'NM',
    'NY',
    'NC',
    'ND',
    'OH',
    'OK',
    'OR',
    'PA',
    'RI',
    'SC',
    'SD',
    'TN',
    'TX',
    'UT',
    'VT',
    'VA',
    'WA',
    'WV',
    'WI',
    'WY',
  ];

  constructor() {
    this.formGroup = this.#formBuilder.group({
      streetAddress: this.#formBuilder.control(undefined),
      city: this.#formBuilder.control(undefined),
      state: this.#formBuilder.control(undefined),
      zipCode: this.#formBuilder.control(undefined),
    });
  }
}
```

#### example.component.html

```html
<div class="sky-theme-padding-inset-balanced-l">
  <form [formGroup]="formGroup">
    <sky-field-group
      headingText="Address"
      helpKey="address-help"
      hintText="We use this address for your end-of-year statement."
      [headingStyle]="4"
    >
      <sky-fluid-grid gutterSize="small">
        <sky-row>
          <sky-column [screenXSmall]="12">
            <sky-input-box labelText="Street address" stacked="true">
              <input formControlName="streetAddress" spellcheck="false" type="text" />
            </sky-input-box>
          </sky-column>
        </sky-row>
        <sky-row>
          <sky-column [screenSmall]="5">
            <sky-input-box labelText="City" stacked="true">
              <input formControlName="city" spellcheck="false" type="text" />
            </sky-input-box>
          </sky-column>
          <sky-column [screenSmall]="5" [screenXSmall]="8">
            <sky-input-box labelText="State" stacked="true">
              <select formControlName="state">
                <option [attr.value]="undefined"></option>
                @for (state of states; track state) {
                <option [value]="state">{{ state }}</option>
                }
              </select>
            </sky-input-box>
          </sky-column>
          <sky-column [screenSmall]="2" [screenXSmall]="4">
            <sky-input-box labelText="Zip code">
              <input formControlName="zipCode" maxlength="5" type="text" />
            </sky-input-box>
          </sky-column>
        </sky-row>
      </sky-fluid-grid>
    </sky-field-group>
  </form>
</div>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { By } from '@angular/platform-browser';
import { SkyHelpTestingController, SkyHelpTestingModule } from '@skyux/core/testing';
import { SkyFieldGroupHarness } from '@skyux/forms/testing';

import { FormsFieldGroupHelpKeyExampleComponent } from './example.component';

describe('Field group', () => {
  async function setupTest(): Promise<{
    fieldGroupHarness: SkyFieldGroupHarness;
    fixture: ComponentFixture<FormsFieldGroupHelpKeyExampleComponent>;
    helpController: SkyHelpTestingController;
  }> {
    const fixture = TestBed.createComponent(FormsFieldGroupHelpKeyExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const fieldGroupHarness = await loader.getHarness(SkyFieldGroupHarness);
    const helpController = TestBed.inject(SkyHelpTestingController);

    return { fieldGroupHarness, fixture, helpController };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [FormsFieldGroupHelpKeyExampleComponent, SkyHelpTestingModule],
    });
  });

  it('should have the correct help key', async () => {
    const { fieldGroupHarness, helpController } = await setupTest();

    await fieldGroupHarness.clickHelpInline();

    helpController.expectCurrentHelpKey('address-help');
  });

  it('should let the user select a state', async () => {
    const { fixture } = await setupTest();
    const select = fixture.debugElement.query(By.css('select')).nativeElement as HTMLSelectElement;

    select.value = 'CA';
    select.dispatchEvent(new Event('change'));
    fixture.detectChanges();
    await fixture.whenStable();

    expect(select.value).toBe('CA');
  });
});
```
