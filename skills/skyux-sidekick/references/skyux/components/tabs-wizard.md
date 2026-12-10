---
Title: Wizard
Reference: https://developer.blackbaud.com/skyux/components/tabs-wizard
---

# Wizard

Wizards guide users through pre-defined steps in a particular order to represent a series of related decisions in a user's direct workflow.

## Usage

### Use when

Use wizards when a single task includes multiple steps that users must perform in a particular order. Wizards illustrate the step-by-step nature of tasks and reinforce progress toward final goals as users complete steps.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/wizard/wizard-usage-1.5f31ad73.png)

Do use wizards for tasks broken into multiple steps.

Use wizards when users perform tasks repeatedly or when tasks are best presented as multiple steps but only require a single sitting.

Use wizards when the interaction complexity of each step is low. For example, steps can use standard form inputs and controls.

Use wizards in large-sized [modals](./modal.md) only to ensure sufficient horizontal space for the component and its contents. Don't use smaller modal sizes.

### Don't use when

Don't use wizards for long or complex setup processes or when the complexity of steps varies drastically. Use [waterfall progress indicators](./progress-indicator-waterfall.md) instead.

Don't use wizards when tasks include more than six steps or require more time than a single sitting. Use [waterfall progress indicators](./progress-indicator-waterfall.md) instead.

Don't use wizards when users must be aware of sequential progress that they are not responsible for. Use [passive progress indicators](./progress-indicator-passive.md) instead.

Don't use wizards in small- or medium-sized [modals](./modal.md) because the component requires the horizontal space that large modals provide.

## Anatomy

1

Modal

2

Current step indicator

3

Step indicator

4

Step controls

5

Disabled step indicator (optional)

![image](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/wizard/wizard-anatomy.12d31bab.png)

## Options

### Disabled step indicators

To guide users through wizards in a particular order, you can disable steps and reinforce the step-by-step nature of the tasks. In most cases, we recommend disabling future steps until users meet the requirements on the preceding step, which enables the **Next** button.

## Behavior and states

### Required inputs

On each step of the wizard, disable the progressive **Next** action until all required inputs are populated.

## Content

### Step numbers

To help guide users through the predefined steps of wizards in the correct order, include sequential numbers in the step labels.

### Step controls

Labels for step controls should clearly indicate the actions that occur when users select the buttons. In general, use the default **Previous** and **Next** labels for the buttons that navigate between steps and the default **Finish** label for the button that completes the wizard and saves information to the database.

Use a [primary button](./button.md) for the most important action on each step, which is generally the **Finish** action on the final step and the **Next** action on the preceding steps. Use secondary buttons for less important actions and a link button for the **Cancel** action. Follow the [form design guidelines](../design/guidelines/form-design.md) and disable actions until all required inputs have valid values.

## Related information

### Components

- [Modal](./modal.md)
- [Passive progress indicator](./progress-indicator-passive.md)
- [Waterfall progress indicator](./progress-indicator-waterfall.md)

### Guidelines

- [Form design](../design/guidelines/form-design.md)

## Installation

NPM package

`@skyux/tabs`[View in NPM](https://www.npmjs.com/package/@skyux/tabs) | [View in GitHub](https://github.com/blackbaud/skyux/blob/main/libs/components/tabs/src/lib/modules/tabs/tabs.module.ts#L35)

Install with NPM

`npm install --save-exact @skyux/tabs`

## SkyTabsModule

Type: Module

`import { SkyTabsModule } from '@skyux/tabs';`

## SkyTabsetComponent

Type: Component

Selector: `sky-tabset`

### Inputs

#### `active: SkyTabIndex | undefined`

Activates a tab by its `tabIndex` property.

#### `ariaLabel: string | undefined`

The ARIA label for the tabset. This sets the tabset's `aria-label` attribute to provide a text equivalent for screen readers [to support accessibility](../learn/accessibility/README.md). If the tabset includes a visible label, use `ariaLabelledBy` instead. For more information about the `aria-label` attribute, see the [WAI-ARIA definition](https://www.w3.org/TR/wai-aria/#aria-label).

#### `ariaLabelledBy: string | undefined`

The HTML element ID of the element that labels the tabset. This sets the tabset's `aria-labelledby` attribute to provide a text equivalent for screen readers [to support accessibility](../learn/accessibility/README.md). If the tabset does not include a visible label, use `ariaLabel` instead. For more information about the `aria-labelledby` attribute, see the [WAI-ARIA definition](https://www.w3.org/TR/wai-aria/#aria-labelledby).

#### `permalinkId: string`

Distinguishes a tabset's unique state in the URL by generating a query parameter that is written as `?<queryParam>-active-tab=<sanitized-tab-heading>`. The query parameter's value is parsed automatically from the selected tab's heading text, but you can supply a custom query parameter value for each tab with its `permalinkValue`. This input only applies when `tabStyle` is `"tabs"`

#### `tabStyle: SkyTabsetStyle`

The behavior for a series of tabs.

Default: `"tabs"`

### Outputs

#### `activeChange: EventEmitter<SkyTabIndex>`

Fires when the active tab changes. This event emits the index of the active tab.

#### `newTab: EventEmitter<void>`

Fires when users click the button to add a new tab. The new tab button is added to the tab area when you specify a listener for this event. This event only applies when `tabStyle` is `"tabs"`.

#### `openTab: EventEmitter<void>`

Fires when users click the button to open a tab. The open tab button is added to the tab area when you specify a listener for this event. This event only applies when `tabStyle` is `"tabs"`.

#### `tabIndexesChange: EventEmitter<SkyTabsetTabIndexesChange>`

Fires when any tab's `tabIndex` value changes. This event only applies when `tabStyle` is `"tabs"`.

## SkyTabComponent

Type: Component

Selector: `sky-tab`

### Inputs

#### `tabHeading: string | undefined`

Required

The tab header. When using tabs as the main navigation on a page, use [the Angular `Title` service](https://angular.dev/api/platform-browser/Title) and [the SKY UX page title guidelines](../design/guidelines/content/README.md#page-titles) to reflect the tab header in the page title.

#### `active: boolean`

Whether the tab is active when the tabset loads. After initialization, the `active` property on the tabset component should be used to set the active tab.

Default: `false`

#### `disabled: boolean | undefined`

Whether to disable the tab.

Default: `false`

#### `layout: SkyTabLayoutType`

The tab layout that applies spacing to the tab container element. Use the layout that corresponds with the top-level component type used within the tab, or use `fit` to constrain the tab contents to the available viewport. Use `none` for custom content that does not adhere to predefined spacing or constraints.

Default: `"none"`

#### `permalinkValue: string | undefined`

The custom query parameter value for the tab. This works in conjunction with the tabset's `permalinkId` to distinguish the tab's unique state in the URL by generating a query parameter that is written as `?<queryParam>-active-tab=<sanitized-tab-heading`. By default, the query parameter's value is parsed automatically from the tab's heading text. This input only applies when the tabset's `tabStyle` is `"tabs"`.

#### `tabHeaderCount: string | undefined`

Warning: **Deprecated.** SKY UX no longer recommends adding counts to tabs.

Displays a counter beside the tab header. This input only applies when the tabset's `tabStyle` is `"tabs"`.

#### `tabIndexValue: SkyTabIndex | undefined`

The unique identifier for the tab. If not defined, the identifier is set to the position of the tab on load, starting with `0`.

### Outputs

#### `close: EventEmitter<void>`

Fires when users click the button to close the tab. The close button is added to the tab when you specify a listener for this event. This event only applies when the tabset's `tabStyle` is `"tabs"`.

## SkyTabsetNavButtonComponent

Type: Component

Selector: `sky-tabset-nav-button`

Creates a button to navigate between tabs in a tabset when `tabStyle` is `"wizard"`.

### Inputs

#### `buttonType: SkyTabsetNavButtonType | undefined`

Required

The type of nav button to include.

#### `tabset: SkyTabsetComponent | undefined`

Required

The tabset wizard component to associate with the nav button.

#### `buttonText: string`

The label to display on the nav button. The following are the defaults for each `buttonType`: `next` = "Next", `previous` = "Previous", `finish` = "Finish"

#### `disabled: boolean | undefined`

Whether to disable the nav button. Defaults to the disabled state of the next tab for `next`, the existence of a previous tab for `previous`, and false for `finish`.

## SkyTabsetNavButtonType

Type: Type alias

The nav button type.

SkyTabsetNavButtonType - TypeScript

    type SkyTabsetNavButtonType = "previous" | "next" | "finish"

## SkyTabIndex

Type: Type alias

SkyTabIndex - TypeScript

    type SkyTabIndex = string | number

## SkyTabLayoutType

Type: Type alias

SkyTabLayoutType - TypeScript

    type SkyTabLayoutType = "none" | "blocks" | "fit" | "list"

## SkyTabsetButtonsDisplayMode

Type: Type alias

SkyTabsetButtonsDisplayMode - TypeScript

    type SkyTabsetButtonsDisplayMode = "dropdown" | "tabs"

## SkyTabsetStyle

Type: Type alias

SkyTabsetStyle - TypeScript

    type SkyTabsetStyle = "tabs" | "wizard"

## SkyTabsetTabIndexesChange

Type: Interface

SkyTabsetTabIndexesChange - TypeScript

    interface SkyTabsetTabIndexesChange {
      tabs?: { tabHeading?: string; tabIndex?: SkyTabIndex }[];
    }

### Properties

#### `tabs?: { tabHeading?: string; tabIndex?: SkyTabIndex }[]`

SKY UX test harnesses are built upon Angular CDK component harnesses. For more information see the [Angular CDK component harness documentation](https://material.angular.io/cdk/test-harnesses/overview).

## SkyTabsetHarness

Type: Class

`import { SkyTabsetHarness } from '@skyux/tabs/testing';`

Harness for interacting with a tabset component in tests.

### Methods

#### `clickDropdownTab(): Promise<void>`

In `dropdown` mode, clicks the dropdown tab to open the tab dropdown menu.

#### Returns

`Promise<void>`

#### `clickNewTabButton(): Promise<void>`

Clicks the new tab button if visible.

#### Returns

`Promise<void>`

#### `clickOpenTabButton(): Promise<void>`

Clicks the open tab button if visible.

#### Returns

`Promise<void>`

#### `clickTabButton(tabHeading: string): Promise<void>`

Clicks a tab button with a `tabHeading` matching the input.

#### Parameters

##### `tabHeading: string`

#### Returns

`Promise<void>`

#### `getActiveTabButton(): Promise<SkyTabButtonHarness | null>`

Gets the active tab button harness.

#### Returns

`Promise<SkyTabButtonHarness | null>`

#### `getAriaLabel(): Promise<string | null>`

Gets the tabset aria-label value.

#### Returns

`Promise<string | null>`

#### `getAriaLabelledBy(): Promise<string | null>`

Gets the tabset aria-labelledby value.

#### Returns

`Promise<string | null>`

#### `getMode(): Promise<SkyTabsetButtonsDisplayMode>`

Gets the tabset's display mode.

#### Returns

`Promise<SkyTabsetButtonsDisplayMode>`

#### `getTabButtonHarness(filters: SkyTabButtonHarnessFilters): Promise<SkyTabButtonHarness>`

Gets a specific tab button based on the filter criteria.

#### Parameters

##### `filters: SkyTabButtonHarnessFilters`

The filter criteria.

#### Returns

`Promise<SkyTabButtonHarness>`

#### `getTabButtonHarnesses(filters?: SkyTabButtonHarnessFilters): Promise<SkyTabButtonHarness[]>`

Gets an array of tab button harnesses based on the filter criteria. If no filter is provided, returns all tab button harnesses.

#### Parameters

##### `filters?: SkyTabButtonHarnessFilters`

The optional filter criteria.

#### Returns

`Promise<SkyTabButtonHarness[]>`

#### `getTabContentHarness(tabHeading: string): Promise<SkyTabContentHarness>`

Gets a tab content harness for the tab with the given `tabHeading`.

#### Parameters

##### `tabHeading: string`

#### Returns

`Promise<SkyTabContentHarness>`

#### `isWizardTabset(): Promise<boolean>`

Whether the tabset is a Wizard component.

#### Returns

`Promise<boolean>`

#### `SkyTabsetHarness.with(filters: SkyTabsetHarnessFilters): HarnessPredicate<SkyTabsetHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyTabsetHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyTabsetHarnessFilters`

#### Returns

`HarnessPredicate<SkyTabsetHarness>`

## SkyTabsetHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkyTabsetHarness` instances.

SkyTabsetHarnessFilters - TypeScript

    interface SkyTabsetHarnessFilters {
      dataSkyId?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## SkyTabButtonHarness

Type: Class

`import { SkyTabButtonHarness } from '@skyux/tabs/testing';`

Harness for interacting with a tab button component in tests.

### Methods

#### `click(): Promise<void>`

Clicks the tab button.

#### Returns

`Promise<void>`

#### `clickRemoveButton(): Promise<void>`

Clicks the remove tab button if it is visible.

#### Returns

`Promise<void>`

#### `getPermalink(): Promise<string | null>`

Gets the permalink that the page routes to when the tab is clicked.

#### Returns

`Promise<string | null>`

#### `getTabContentHarness(): Promise<SkyTabContentHarness>`

Gets the `SkyTabContentHarness` controlled by this tab button.

#### Returns

`Promise<SkyTabContentHarness>`

#### `getTabHeading(): Promise<string>`

Gets the tab heading.

#### Returns

`Promise<string>`

#### `isActive(): Promise<boolean>`

Gets whether the tab button is active.

#### Returns

`Promise<boolean>`

#### `isDisabled(): Promise<boolean>`

Gets whether the tab button is disabled.

#### Returns

`Promise<boolean>`

#### `isInWizardTabset(): Promise<boolean>`

Whether the tab button is in a Wizard tabset.

#### Returns

`Promise<boolean>`

#### `SkyTabButtonHarness.with(filters: SkyTabButtonHarnessFilters): HarnessPredicate<SkyTabButtonHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyTabButtonHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyTabButtonHarnessFilters`

#### Returns

`HarnessPredicate<SkyTabButtonHarness>`

## SkyTabButtonHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkyTabButtonHarness` instances.

SkyTabButtonHarnessFilters - TypeScript

    interface SkyTabButtonHarnessFilters {
      tabHeading?: string;
    }

### Properties

#### `tabHeading?: string`

Finds tab button whose tab heading matches this value.

## SkyTabContentHarness

Type: Class

`import { SkyTabContentHarness } from '@skyux/tabs/testing';`

Harness for interacting with a tab component in tests.

### Methods

#### `getLayout(): Promise<string>`

Gets the tab's layout.

#### Returns

`Promise<string>`

#### `isVisible(): Promise<boolean>`

Whether the tab content is visible.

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

## SkyTabContentHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkyTabContentHarness` instances.

SkyTabContentHarnessFilters - TypeScript

    interface SkyTabContentHarnessFilters {
      dataSkyId?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## SkyTabsetNavButtonHarness

Type: Class

`import { SkyTabsetNavButtonHarness } from '@skyux/tabs/testing';`

Harness to interact with tabset nav buttons in wizard style tabset tests.

### Methods

#### `click(): Promise<void>`

Clicks the button.

#### Returns

`Promise<void>`

#### `getButtonText(): Promise<string>`

Gets the button text.

#### Returns

`Promise<string>`

#### `getButtonType(): Promise<SkyTabsetNavButtonType | null>`

Gets the button type.

#### Returns

`Promise<SkyTabsetNavButtonType | null>`

#### `isDisabled(): Promise<boolean>`

Whether the button is disabled.

#### Returns

`Promise<boolean>`

#### `SkyTabsetNavButtonHarness.with(filters: SkyTabsetNavButtonHarnessFilters): HarnessPredicate<SkyTabsetNavButtonHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyTabsetNavButtonHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyTabsetNavButtonHarnessFilters`

#### Returns

`HarnessPredicate<SkyTabsetNavButtonHarness>`

## SkyTabsetNavButtonHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkyTabsetNavButtonHarness` instances.

SkyTabsetNavButtonHarnessFilters - TypeScript

    interface SkyTabsetNavButtonHarnessFilters {
      buttonType?: SkyTabsetNavButtonType;
      dataSkyId?: string | RegExp;
    }

### Properties

#### `buttonType?: SkyTabsetNavButtonType`

Finds the tabset nav button whose `buttonType` matches the given value.

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## Code Examples

### Wizard in a modal

#### example.component.ts (primary file)

```typescript
import { Component, inject } from '@angular/core';
import { SkyButton } from '@skyux/forms';
import { SkyModalService } from '@skyux/modals';

import { ModalComponent } from './modal.component';

/**
 * @title Wizard in a modal
 */
@Component({
  selector: 'app-tabs-wizard-basic-example',
  templateUrl: './example.component.html',
  imports: [SkyButton],
})
export class TabsWizardBasicExampleComponent {
  readonly #modalSvc = inject(SkyModalService);

  #modalSize = 'large';

  protected openWizard(): void {
    this.#modalSvc.open(ModalComponent, { size: this.#modalSize });
  }
}
```

#### example.component.html

```html
<sky-button ariaHasPopup="dialog" labelText="Open Wizard" (buttonClick)="openWizard()" />
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyButtonHarness } from '@skyux/forms/testing';
import { SkyModalHarness } from '@skyux/modals/testing';
import { SkyTabsetHarness } from '@skyux/tabs/testing';

import { TabsWizardBasicExampleComponent } from './example.component';

describe('Wizard in a modal example', () => {
  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [TabsWizardBasicExampleComponent],
      providers: [provideNoopSkyAnimations(), provideRouter([])],
    });
  });

  it('should open the wizard in a large modal', async () => {
    const fixture = TestBed.createComponent(TabsWizardBasicExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const rootLoader = TestbedHarnessEnvironment.documentRootLoader(fixture);

    const openButton = await loader.getHarness(SkyButtonHarness);
    await expectAsync(openButton.getLabelText()).toBeResolvedTo('Open Wizard');
    await expectAsync(openButton.getAriaHasPopup()).toBeResolvedTo('dialog');

    await openButton.click();

    const modalHarness = await rootLoader.getHarness(SkyModalHarness);
    await expectAsync(modalHarness.getHeadingText()).toBeResolvedTo('New Member Sign-up');
    await expectAsync(modalHarness.getSize()).toBeResolvedTo('large');

    const tabsetHarness = await rootLoader.getHarness(SkyTabsetHarness.with({ dataSkyId: 'sign-up-wizard' }));
    await expectAsync(tabsetHarness.isWizardTabset()).toBeResolvedTo(true);
    await expectAsync(tabsetHarness.getAriaLabel()).toBeResolvedTo('Sign-up steps');
  });
});
```

#### modal.component.html

```html
<form [formGroup]="formGroup" (ngSubmit)="onSave()">
  <sky-modal [headingText]="title">
    <sky-modal-content>
      <sky-tabset
        #wizardDemo
        ariaLabel="Sign-up steps"
        data-sky-id="sign-up-wizard"
        tabStyle="wizard"
        [(active)]="activeIndex"
      >
        <sky-tab tabHeading="1. Biographical Details">
          <sky-fluid-grid gutterSize="small">
            <sky-row>
              <sky-column [screenSmall]="12" [screenMedium]="4">
                <sky-input-box labelText="First name" [stacked]="true">
                  <input type="text" formControlName="firstName" />
                </sky-input-box>
              </sky-column>
              <sky-column [screenSmall]="12" [screenMedium]="4">
                <sky-input-box labelText="Middle name" [stacked]="true">
                  <input type="text" formControlName="middleName" />
                </sky-input-box>
              </sky-column>
              <sky-column [screenSmall]="12" [screenMedium]="4">
                <sky-input-box labelText="Last name">
                  <input type="text" formControlName="lastName" />
                </sky-input-box>
              </sky-column>
            </sky-row>
          </sky-fluid-grid>
        </sky-tab>
        <sky-tab tabHeading="2. Contact Information" [disabled]="isStep2Disabled()">
          <sky-fluid-grid gutterSize="small">
            <sky-row>
              <sky-column [screenSmall]="12" [screenMedium]="6">
                <sky-input-box labelText="Phone Number" [stacked]="true">
                  <sky-phone-field defaultCountry="us">
                    <input formControlName="phoneNumber" skyPhoneFieldInput />
                  </sky-phone-field>
                </sky-input-box>
              </sky-column>
              <sky-column [screenSmall]="12" [screenMedium]="6">
                <sky-input-box labelText="Email">
                  <input type="email" formControlName="email" />
                </sky-input-box>
              </sky-column>
            </sky-row>
          </sky-fluid-grid>
        </sky-tab>
        <sky-tab tabHeading="3. More Information" [disabled]="isStep3Disabled()">
          <sky-fluid-grid gutterSize="small">
            <sky-row>
              <sky-column [screenSmall]="12">
                <sky-checkbox formControlName="termsAccepted" labelText="Accept terms and conditions" required />
              </sky-column>
              <sky-column [screenSmall]="12">
                <sky-checkbox formControlName="mailingList" labelText="Sign up for our email newsletter" />
              </sky-column>
            </sky-row>
          </sky-fluid-grid>
        </sky-tab>
      </sky-tabset>
    </sky-modal-content>
    <sky-modal-footer>
      <sky-tabset-nav-button buttonType="previous" [tabset]="wizardDemo" />
      <sky-tabset-nav-button buttonType="next" [tabset]="wizardDemo" />
      <sky-tabset-nav-button buttonType="finish" [tabset]="wizardDemo" [disabled]="isSaveDisabled()" />
      <sky-button buttonStyle="link" labelText="Cancel" (buttonClick)="onCancelClick()" />
    </sky-modal-footer>
  </sky-modal>
</form>
```

#### modal.component.spec.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyInputBoxHarness } from '@skyux/forms/testing';
import { SkyModalInstance } from '@skyux/modals';
import { SkyTabsetHarness, SkyTabsetNavButtonHarness } from '@skyux/tabs/testing';

import { ModalComponent } from './modal.component';

describe('Wizard tabset demo', () => {
  async function setupTest(options: { dataSkyId?: string }): Promise<{
    harness: SkyTabsetHarness;
    fixture: ComponentFixture<ModalComponent>;
    loader: HarnessLoader;
  }> {
    await TestBed.configureTestingModule({
      providers: [provideNoopSkyAnimations(), provideRouter([]), SkyModalInstance],
      imports: [ModalComponent],
    }).compileComponents();

    const fixture = TestBed.createComponent(ModalComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const harness = await loader.getHarness(SkyTabsetHarness.with({ dataSkyId: options.dataSkyId }));
    return { harness, fixture, loader };
  }

  it('should set up the tabset wizard', async () => {
    const { harness, loader } = await setupTest({
      dataSkyId: 'sign-up-wizard',
    });

    // You can get all tab button harnesses from the tabset harness.
    const tabs = await harness.getTabButtonHarnesses();
    expect(tabs.length).toBe(3);
    await expectAsync(tabs[1].isDisabled()).toBeResolvedTo(true);

    // You can get the tab button harness from its `tabHeading`
    const tab2 = await harness.getTabButtonHarness({
      tabHeading: '2. Contact Information',
    });
    await expectAsync(tab2.isActive()).toBeResolvedTo(false);

    // You can get the active tab button's harness.
    const activeTab = await harness.getActiveTabButton();
    await expectAsync(activeTab?.getTabHeading()).toBeResolvedTo('1. Biographical Details');

    // You can get the tabset nav button harnesses by their `buttonType`.
    const previousButton = await loader.getHarness(
      SkyTabsetNavButtonHarness.with({
        buttonType: 'previous',
      }),
    );
    const nextButton = await loader.getHarness(
      SkyTabsetNavButtonHarness.with({
        buttonType: 'next',
      }),
    );

    await expectAsync(previousButton.isDisabled()).toBeResolvedTo(true);
    await expectAsync(nextButton.isDisabled()).toBeResolvedTo(true);
  });

  it('should enable the second step once the first step is complete', async () => {
    const { harness, loader, fixture } = await setupTest({
      dataSkyId: 'sign-up-wizard',
    });

    const tab1Harness = await harness.getActiveTabButton();

    // You can query the tab content harness' internal harnesses.
    const inputHarnesses = await (await tab1Harness?.getTabContentHarness())?.queryHarnesses(SkyInputBoxHarness);
    expect(inputHarnesses?.length).toBe(3);

    fixture.componentInstance.formGroup.get('firstName')?.setValue('John');
    fixture.componentInstance.formGroup.get('lastName')?.setValue('Doe');
    fixture.detectChanges();

    // If changes in the test causes the tabset to swap to dropdown mode
    // open the dropdown to access tab button harnesses
    if ((await harness.getMode()) === 'dropdown') {
      await harness.clickDropdownTab();
    }

    const tab2 = await harness.getTabButtonHarness({
      tabHeading: '2. Contact Information',
    });
    expect(await tab2.isDisabled()).toBe(false);

    const nextButton = await loader.getHarness(SkyTabsetNavButtonHarness.with({ buttonType: 'next' }));
    expect(await nextButton.isDisabled()).toBe(false);

    await nextButton.click();
    await expectAsync(tab2.isActive()).toBeResolvedTo(true);
  });

  it('should enable the third step and the finish button as each step is completed', async () => {
    const { loader, fixture } = await setupTest({
      dataSkyId: 'sign-up-wizard',
    });

    const nextButton = await loader.getHarness(SkyTabsetNavButtonHarness.with({ buttonType: 'next' }));

    const formGroup = fixture.componentInstance.formGroup;
    formGroup.patchValue({ firstName: 'John', lastName: 'Doe' });
    fixture.detectChanges();

    await nextButton.click();

    // The next button is disabled until the third step is enabled.
    await expectAsync(nextButton.isDisabled()).toBeResolvedTo(true);

    formGroup.patchValue({
      phoneNumber: '6675555309',
      email: 'john@example.com',
    });
    fixture.detectChanges();

    await expectAsync(nextButton.isDisabled()).toBeResolvedTo(false);

    await nextButton.click();

    // The finish button is only displayed on the last step.
    const finishButton = await loader.getHarness(SkyTabsetNavButtonHarness.with({ buttonType: 'finish' }));
    await expectAsync(finishButton.isDisabled()).toBeResolvedTo(true);

    formGroup.patchValue({ termsAccepted: true });
    fixture.detectChanges();

    await expectAsync(finishButton.isDisabled()).toBeResolvedTo(false);
  });
});
```

#### modal.component.ts

```typescript
import { Component, computed, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { FormBuilder, FormControl, ReactiveFormsModule, Validators } from '@angular/forms';
import { SkyButton, SkyCheckboxModule, SkyInputBoxModule } from '@skyux/forms';
import { SkyFluidGridModule } from '@skyux/layout';
import { SkyModalInstance, SkyModalModule } from '@skyux/modals';
import { SkyPhoneFieldModule } from '@skyux/phone-field';
import { SkyTabIndex, SkyTabsModule } from '@skyux/tabs';

@Component({
  selector: 'app-modal',
  templateUrl: './modal.component.html',
  imports: [
    ReactiveFormsModule,
    SkyButton,
    SkyCheckboxModule,
    SkyFluidGridModule,
    SkyInputBoxModule,
    SkyModalModule,
    SkyPhoneFieldModule,
    SkyTabsModule,
  ],
})
export class ModalComponent {
  protected activeIndex: SkyTabIndex = 0;
  protected title = 'New Member Sign-up';

  readonly #instance = inject(SkyModalInstance);

  public formGroup = inject(FormBuilder).group({
    firstName: new FormControl('', Validators.required),
    middleName: new FormControl(''),
    lastName: new FormControl('', Validators.required),
    phoneNumber: new FormControl('', Validators.required),
    email: new FormControl('', Validators.required),
    termsAccepted: new FormControl(false),
    mailingList: new FormControl(false),
  });

  readonly #formValue = toSignal(this.formGroup.valueChanges, {
    initialValue: this.formGroup.value,
  });

  protected readonly isStep2Disabled = computed(() => {
    const { firstName, lastName } = this.#formValue();

    return !(firstName && lastName);
  });

  protected readonly isStep3Disabled = computed(() => {
    const { phoneNumber, email } = this.#formValue();

    // Validity is not part of the form value, but the form updates it before
    // emitting the value change that recomputes this signal.
    return !(phoneNumber && this.formGroup.controls.phoneNumber.valid && email);
  });

  protected readonly isSaveDisabled = computed(() => !this.#formValue().termsAccepted);

  protected onCancelClick(): void {
    this.#instance.cancel();
  }

  protected onSave(): void {
    this.#instance.save();
  }
}
```
