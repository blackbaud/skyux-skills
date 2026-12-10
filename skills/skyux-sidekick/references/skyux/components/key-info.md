---
Title: Key info
Reference: https://developer.blackbaud.com/skyux/components/key-info
---

# Key info

The key info component highlights important summary information.

## Usage

### Use when

Use key info to highlight important summary information.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/key-info/key-info-usage-1.4ca5133d.png)

Do use key info to highlight important summary information.

Use key info to show the total number of items in a list. Use the horizontal layout and place the key info at the top of the list.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/key-info/key-info-usage-2.c340f6c9.png)

Do use key info to show the total number of items in a list.

### Don't use when

Don't use key info when different data visualizations are more appropriate for large amounts of data. For example, don't group multiple key info components to track how data changes over time. Use alternative visualizations such as [data grids](./data-grid.md), bar charts, or line charts instead.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/key-info/key-info-usage-3.8a979a26.png)

Don't use key info when other data visualizations are more appropriate.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/key-info/key-info-usage-4.12391db5.png)

Do use different visualizations for large amounts of data.

Don't use key info when data doesn't require user attention or doesn't drive user action. Use [description lists](./description-list.md) instead.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/key-info/key-info-usage-5.2bfd592e.png)

Don't use key info for data that isn't important summary information.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/key-info/key-info-usage-6.a2ba2b1f.png)

Do use description lists for content that doesn't require user attention.

## Anatomy

1

Value

2

Label

3

Help inline button (optional)

![image](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/key-info/key-info-anatomy.c25d5419.png)

## Options

### Layout

Use the default vertical layout with the label under the value in most situations.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/key-info/key-info-vertical-layout.65a75662.png)

Use the horizontal layout with the label beside the value for scenarios where vertical space is at a premium. For example, use the horizontal layout and the small size to display the total number of items in a list.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/key-info/key-info-horizontal-layout.fee3df30.png)

### Size

Use the large key info when the values need to stand out in places such as data visualizations, dashboards, and landing pages.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/key-info/key-info-options-large.251ce893.png)

Use the small key info to highlight information that doesn't require the large size to stand out, such as the total number of items in a list.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/key-info/key-info-options-small.1c27b06a.png)

### Help inline button

When you need to supplement a key info label with additional information but don't require persistent inline help, you can place a [help inline button](./help-inline.md) beside the label to invoke contextual user assistance.

## Behavior and states

### Link styling

You can style the key info component as a link to let users select the value to navigate to a different location.

## Content

To ensure that users can quickly scan key info, keep the values and the labels short and concise. Limit labels to a few words that describe the values, and don't use complete sentences.

### Capitalization

Use sentence-style capitalization for key info labels. Capitalize only the first word and proper nouns.

### Punctuation

Don't use periods or any other unnecessary punctuation at the end of key info labels. Labels shouldn't be complete sentences, so they don't need periods or colons at the end.

## Layout

### Horizontal layout

When laying out key info components horizontally:

- Use `"sky-theme-margin-right-xxl"` for consistent spacing between elements.
- Don't overwhelm users with more than 6 elements without headings or grouping.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/key-info/key-info-usage-1.4ca5133d.png)

Do provide consistent space between horizontal key info components.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/key-info/key-info-layout-2.0bf51da7.png)

Use caution with fluid grid to space key info components horizontally. This can cause uneven spacing and excessive gaps between elements.

## Related information

### Components

- [Description list](./description-list.md)
- [Help inline button](./help-inline.md)

### Guidelines

- [Call out information](../design/guidelines/call-out-info.md)
- [Content](../design/guidelines/content/README.md)

## Installation

NPM package

`@skyux/indicators`[View in NPM](https://www.npmjs.com/package/@skyux/indicators) | [View in GitHub](https://github.com/blackbaud/skyux/blob/main/libs/components/indicators/src/lib/modules/key-info/key-info.module.ts#L19)

Install with NPM

`npm install --save-exact @skyux/indicators`

## Styling

Use SKY UX font styles on `key-info-value` to change the size of values based on your design. The default medium size uses `sky-theme-font-display-3`. Use `sky-theme-font-display-1` for large values. Use `sky-theme-font-display-4` for small values. Refer to the key info code examples for more information.

## SkyKeyInfoModule

Type: Module

`import { SkyKeyInfoModule } from '@skyux/indicators';`

## SkyKeyInfoComponent

Type: Component

Selector: `sky-key-info`

### Inputs

#### `helpKey: string | undefined`

A help key that identifies the global help content to display. When specified, a [help inline](./help-inline.md) button is placed beside the key info. Clicking the button invokes [global help](../learn/develop/global-help.md) as configured by the application.

#### `helpPopoverContent: string | TemplateRef<unknown> | undefined`

The content of the help popover. When specified, a [help inline](./help-inline.md) button is added to the key info. The help inline button displays a [popover](./popover.md) when clicked using the specified content and optional title.

#### `helpPopoverTitle: string | undefined`

The title of the help popover. This property only applies when `helpPopoverContent` is also specified.

#### `layout: SkyKeyInfoLayoutType | undefined`

The layout for the key info. The vertical layout places the label under the value, while the horizontal layout places the label beside the value.

Default: `"vertical"`

## SkyKeyInfoLabelComponent

Type: Component

Selector: `sky-key-info-label`

Specifies a label to display in smaller text under or beside the value. To display a help button beside the label, include a help button element, such as `sky-help-inline`, in the `sky-key-info` element and a `sky-control-help` CSS class on that help button element.

## SkyKeyInfoValueComponent

Type: Component

Selector: `sky-key-info-value`

Specifies a value to display in larger, bold text.

## SkyKeyInfoLayoutType

Type: Type alias

SkyKeyInfoLayoutType - TypeScript

    type SkyKeyInfoLayoutType = "horizontal" | "vertical"

SKY UX test harnesses are built upon Angular CDK component harnesses. For more information see the [Angular CDK component harness documentation](https://material.angular.io/cdk/test-harnesses/overview).

## SkyKeyInfoHarness

Type: Class

`import { SkyKeyInfoHarness } from '@skyux/indicators/testing';`

Harness for interacting with a key info component in tests.

### Methods

#### `clickHelpInline(): Promise<void>`

Clicks the help inline button.

#### Returns

`Promise<void>`

#### `getHelpPopoverContent(): Promise<string | undefined>`

Gets the help popover content.

#### Returns

`Promise<string | undefined>`

#### `getHelpPopoverTitle(): Promise<string | undefined>`

Gets the help popover title.

#### Returns

`Promise<string | undefined>`

#### `getLabelText(): Promise<string>`

Gets the current label text.

#### Returns

`Promise<string>`

#### `getLayout(): Promise<SkyKeyInfoLayoutType>`

Gets the current layout type.

#### Returns

`Promise<SkyKeyInfoLayoutType>`

#### `getValueText(): Promise<string>`

Gets the current value text.

#### Returns

`Promise<string>`

#### `SkyKeyInfoHarness.with(filters: SkyKeyInfoHarnessFilters): HarnessPredicate<SkyKeyInfoHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyKeyInfoHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyKeyInfoHarnessFilters`

#### Returns

`HarnessPredicate<SkyKeyInfoHarness>`

## SkyKeyInfoHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of [SkyKeyInfoHarness](./key-info.md#class_sky-key-info-harness) instances.

SkyKeyInfoHarnessFilters - TypeScript

    interface SkyKeyInfoHarnessFilters {
      dataSkyId?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## Code Examples

### Key info with basic setup

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, Input } from '@angular/core';
import { SkyKeyInfoLayoutType, SkyKeyInfoModule } from '@skyux/indicators';

/**
 * @title Key info with basic setup
 */
@Component({
  selector: 'app-indicators-key-info-basic-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [SkyKeyInfoModule],
})
export class IndicatorsKeyInfoBasicExampleComponent {
  @Input()
  public set value(value: number | undefined) {
    this.#_value = value;

    this.layout = this.#_value && this.#_value >= 100 ? 'vertical' : 'horizontal';
  }

  public get value(): number | undefined {
    return this.#_value;
  }

  protected layout: SkyKeyInfoLayoutType = 'vertical';

  #_value: number | undefined = 575;
}
```

#### example.component.html

```html
<sky-key-info
  data-sky-id="key-info-example"
  helpPopoverTitle="Help"
  [layout]="layout"
  [helpPopoverContent]="helpContent"
>
  <sky-key-info-value class="sky-theme-font-display-3"> {{ value }} </sky-key-info-value>
  <sky-key-info-label> New members </sky-key-info-label>
</sky-key-info>
<ng-template #helpContent> This help content can add clarity and provide next steps. </ng-template>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyHelpInlineHarness } from '@skyux/help-inline/testing';
import { SkyKeyInfoHarness } from '@skyux/indicators/testing';

import { IndicatorsKeyInfoBasicExampleComponent } from './example.component';

describe('Basic key info', () => {
  async function setupTest(options?: { value?: number }): Promise<{
    keyInfoHarness: SkyKeyInfoHarness;
    helpInlineHarness: SkyHelpInlineHarness;
    fixture: ComponentFixture<IndicatorsKeyInfoBasicExampleComponent>;
  }> {
    const fixture = TestBed.createComponent(IndicatorsKeyInfoBasicExampleComponent);

    if (options?.value !== undefined) {
      fixture.componentInstance.value = options.value;
    }

    const loader = TestbedHarnessEnvironment.loader(fixture);

    const keyInfoHarness = await loader.getHarness(SkyKeyInfoHarness.with({ dataSkyId: 'key-info-example' }));
    const helpInlineHarness = await loader.getHarness(SkyHelpInlineHarness);

    return { keyInfoHarness, helpInlineHarness, fixture };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [IndicatorsKeyInfoBasicExampleComponent],
    });
  });

  it('should display a vertical key info', async () => {
    const { keyInfoHarness } = await setupTest({ value: 101 });

    await expectAsync(keyInfoHarness.getLayout()).toBeResolvedTo('vertical');
    await expectAsync(keyInfoHarness.getValueText()).toBeResolvedTo('101');
    await expectAsync(keyInfoHarness.getLabelText()).toBeResolvedTo('New members');
  });

  it('should display a horizontal key info', async () => {
    const { keyInfoHarness } = await setupTest({ value: 50 });

    await expectAsync(keyInfoHarness.getLayout()).toBeResolvedTo('horizontal');
    await expectAsync(keyInfoHarness.getValueText()).toBeResolvedTo('50');
    await expectAsync(keyInfoHarness.getLabelText()).toBeResolvedTo('New members');
  });

  it('should include inline help', async () => {
    const { helpInlineHarness } = await setupTest({ value: 50 });

    await expectAsync(helpInlineHarness.getAriaExpanded()).toBeResolvedTo(false);
    await helpInlineHarness.click();
    await expectAsync(helpInlineHarness.getAriaExpanded()).toBeResolvedTo(true);
    expect(await helpInlineHarness.getPopoverContent()).toContain('help content can add clarity');
  });
});
```

### Key info with help key

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, Input } from '@angular/core';
import { SkyKeyInfoLayoutType, SkyKeyInfoModule } from '@skyux/indicators';

/**
 * @title Key info with help key
 */
@Component({
  selector: 'app-indicators-key-info-help-key-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [SkyKeyInfoModule],
})
export class IndicatorsKeyInfoHelpKeyExampleComponent {
  @Input()
  public set value(value: number | undefined) {
    this.#_value = value;

    this.layout = this.#_value && this.#_value >= 100 ? 'vertical' : 'horizontal';
  }

  public get value(): number | undefined {
    return this.#_value;
  }

  protected layout: SkyKeyInfoLayoutType = 'vertical';

  #_value: number | undefined = 575;
}
```

#### example.component.html

```html
<sky-key-info data-sky-id="key-info-example" helpKey="new-member-help" [layout]="layout">
  <sky-key-info-value class="sky-theme-font-display-3"> {{ value }} </sky-key-info-value>
  <sky-key-info-label> New members </sky-key-info-label>
</sky-key-info>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyHelpTestingController, SkyHelpTestingModule } from '@skyux/core/testing';
import { SkyHelpInlineHarness } from '@skyux/help-inline/testing';
import { SkyKeyInfoHarness } from '@skyux/indicators/testing';

import { IndicatorsKeyInfoHelpKeyExampleComponent } from './example.component';

describe('Basic key info', () => {
  async function setupTest(options?: { value?: number }): Promise<{
    keyInfoHarness: SkyKeyInfoHarness;
    helpInlineHarness: SkyHelpInlineHarness;
    fixture: ComponentFixture<IndicatorsKeyInfoHelpKeyExampleComponent>;
    helpController: SkyHelpTestingController;
  }> {
    const fixture = TestBed.createComponent(IndicatorsKeyInfoHelpKeyExampleComponent);

    if (options?.value !== undefined) {
      fixture.componentInstance.value = options.value;
    }

    const loader = TestbedHarnessEnvironment.loader(fixture);

    const keyInfoHarness = await loader.getHarness(SkyKeyInfoHarness.with({ dataSkyId: 'key-info-example' }));
    const helpInlineHarness = await loader.getHarness(SkyHelpInlineHarness);
    const helpController = TestBed.inject(SkyHelpTestingController);

    return { keyInfoHarness, helpInlineHarness, fixture, helpController };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [IndicatorsKeyInfoHelpKeyExampleComponent, SkyHelpTestingModule],
    });
  });

  it('should display a vertical key info', async () => {
    const { keyInfoHarness } = await setupTest({ value: 101 });

    await expectAsync(keyInfoHarness.getLayout()).toBeResolvedTo('vertical');
    await expectAsync(keyInfoHarness.getValueText()).toBeResolvedTo('101');
    await expectAsync(keyInfoHarness.getLabelText()).toBeResolvedTo('New members');
  });

  it('should display a horizontal key info', async () => {
    const { keyInfoHarness } = await setupTest({ value: 50 });

    await expectAsync(keyInfoHarness.getLayout()).toBeResolvedTo('horizontal');
    await expectAsync(keyInfoHarness.getValueText()).toBeResolvedTo('50');
    await expectAsync(keyInfoHarness.getLabelText()).toBeResolvedTo('New members');
  });

  it('should have the correct help key', async () => {
    const { helpInlineHarness, helpController } = await setupTest({
      value: 50,
    });

    await helpInlineHarness.click();

    helpController.expectCurrentHelpKey('new-member-help');
  });
});
```
