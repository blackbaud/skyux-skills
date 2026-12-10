---
Title: Vertical tabs
Reference: https://developer.blackbaud.com/skyux/components/vertical-tabs
---

# Vertical tabs

Vertical tabs divide and categorize content on pages with a large number of categories.

## Usage

### Use when

Use vertical tabs when you expect horizontal tabs to exceed the available horizontal space because of the number of tabs or the length of tab labels.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/vertical-tabs/vertical-tabs-usage-1.ab5393b2.png)

Do use vertical tabs for a large number of tabs.

Use collapsible groups to organize vertical tabs that fit naturally into multiple categories.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/vertical-tabs/vertical-tabs-usage-2.5c334f31.png)

Do use collapsible groups to organize vertical tabs into categories.

### Don't use when

Don't use vertical tabs when [horizontal tabs](./tabs.md) are appropriate. If the expected number of tabs is small and grouping is not necessary, use horizontal tabs instead.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/vertical-tabs/vertical-tabs-usage-3.4c18c0e3.png)

Don't use vertical tabs when you have enough space for horizontal tabs.

Don't use vertical tabs as containers for other tabs. Change the workflow instead of nesting multiple sets of tabs.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/vertical-tabs/vertical-tabs-usage-4.89f91dc1.png)

Don't nest tabs within vertical tabs.

Don't use vertical tabs when the workflow requires users to view and perform actions on each tab. Use [split views](./split-view.md) instead.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/vertical-tabs/vertical-tabs-usage-5.eecad7fc.png)

Don't use vertical tabs when users must interact with each tab.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/vertical-tabs/vertical-tabs-usage-6.4f3dff14.png)

Do use split views to display lists of items that users must work through.

Don't use vertical tabs in modals. Use [sectioned forms](./sectioned-form.md) instead. The two approaches look similar, but sectioned forms have additional features, such as displaying validation errors in form sections.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/vertical-tabs/vertical-tabs-usage-7.c424c6cb.png)

Don't use vertical tabs in modals.

## Anatomy

1

Vertical tabset

2

Unselected tab

3

Tab label

4

Selected tab

5

Tabset border

6

Selected tab group (optional)

7

Tab group label (optional)

8

Unselected tab group (optional)

9

Expand/collapse icon (optional)

![image](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/vertical-tabs/vertical-tab-anatomy.d88df03d.png)

## Options

### Collapsible groups

You can organize vertical tabs into collapsible groups when the categories help users.

## Layout

Vertical tabs are always the bottom-most content in their containers. Don't include additional content after vertical tabs.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/vertical-tabs/vertical-tabs-layout-1.0747aee5.png)

Don't include content after vertical tabs.

## Accessibility

To provide a text equivalent for screen readers [to support accessibility](../learn/accessibility/README.md), specify an ARIA label for the tabset. If the tabset doesn't have a visible label, set `ariaLabel` on `sky-vertical-tabset`. If a heading or another visible element acts as a label for the tabset, set `ariaLabelledBy` to that element's ID instead. Use one or the other, not both.

You don't need to specify ARIA labels for individual tabs because the required `tabHeading` on each `sky-vertical-tab` provides a clear, scannable heading for screen readers. Vertical tab headings often act as the primary navigation on record or settings pages, so use short, concrete noun phrases that summarize what users see when they select the tab.

## Related information

### Components

- [Sectioned form](./sectioned-form.md)
- [Split view](./split-view.md)
- [Tabs](./tabs.md)

### Guidelines

- [Page design](../design/guidelines/page-layouts/README.md)

## Installation

NPM package

`@skyux/tabs`[View in NPM](https://www.npmjs.com/package/@skyux/tabs) | [View in GitHub](https://github.com/blackbaud/skyux/blob/main/libs/components/tabs/src/lib/modules/vertical-tabset/vertical-tabset.module.ts#L48)

Install with NPM

`npm install --save-exact @skyux/tabs`

## SkyVerticalTabsetModule

Type: Module

`import { SkyVerticalTabsetModule } from '@skyux/tabs';`

## SkyVerticalTabsetComponent

Type: Component

Selector: `sky-vertical-tabset`

### Inputs

#### `ariaLabel: string | undefined`

The ARIA label for the tabset. This sets the tabset's `aria-label` attribute to provide a text equivalent for screen readers [to support accessibility](../learn/accessibility/README.md). If the tabset includes a visible label, use `ariaLabelledBy` instead. For more information about the `aria-label` attribute, see the [WAI-ARIA definition](https://www.w3.org/TR/wai-aria/#aria-label).

#### `ariaLabelledBy: string | undefined`

The HTML element ID of the element that labels the tabset. This sets the tabset's `aria-labelledby` attribute to provide a text equivalent for screen readers [to support accessibility](../learn/accessibility/README.md). If the tabset does not include a visible label, use `ariaLabel` instead. For more information about the `aria-labelledby` attribute, see the [WAI-ARIA definition](https://www.w3.org/TR/wai-aria/#aria-labelledby).

#### `ariaRole: string`

Warning: **Deprecated.** Any other value than `tablist` could lead to a poor user experience for users with assistive technology. In the next major version, this property will be automatically set to `tablist`.

The ARIA role for the vertical tabset [to support accessibility](../learn/accessibility/README.md) by indicating how the tabset functions and what it controls. For information about how an ARIA role indicates what an item represents on a web page, see the [WAI-ARIA roles model](https://www.w3.org/WAI/PF/aria/#roles).

Default: `"tablist"`

#### `maintainTabContent: boolean | undefined`

Whether the vertical tabset loads tab content during initialization so that it displays content without moving around elements in the content container.

Default: `false`

#### `showTabsText: string | undefined`

The text to display on the show tabs button on mobile devices.

#### `tabWidth: InputSignalWithTransform<string, string | undefined>`

The width of the tabs pane as a CSS width value (such as `200px`, `15rem`, or `20%`). Set to `"auto"` to size based on tab label content. Maximum width is 25%.

Default: `"25%"`

### Outputs

#### `activeChange: EventEmitter<number>`

Fires when the active tab changes. Emits the index of the active tab. The index is based on the tab's position when it loads.

## SkyVerticalTabComponent

Type: Component

Selector: `sky-vertical-tab`

### Inputs

#### `tabHeading: string | undefined`

Required

The tab header.

#### `active: boolean`

Whether the tab is active when the tabset loads.

Default: `false`

#### `ariaControls: string | undefined`

Warning: **Deprecated.** Now that the vertical tabs provide aria labels automatically, this input is no longer necessary.

The HTML element ID of the element that contains the content that the vertical tab displays, which corresponds to the `tabId`. This property [supports accessibility rules for disclosures](https://www.w3.org/TR/wai-aria-practices-1.1/#disclosure). For more information about the `aria-controls` attribute, see the [WAI-ARIA definition](https://www.w3.org/TR/wai-aria/#aria-controls).

#### `ariaRole: string`

Warning: **Deprecated.** Any other value than `tab` could lead to a poor user experience for users with assistive technology. In the next major version, this property will be automatically set to `tab`.

The ARIA role for the vertical tab [to support accessibility](../learn/accessibility/README.md) by indicating how the tab functions and what it controls. For information about how an ARIA role indicates what an item represents on a web page, see the [WAI-ARIA roles model](https://www.w3.org/WAI/PF/aria/#roles).

Default: `"tab"`

#### `disabled: boolean | undefined`

Whether to disable the tab.

Default: `false`

#### `layout: SkyVerticalTabLayoutType`

The tab layout that applies spacing to the tab container element. Use the layout that corresponds with the top-level component type used within the tab, or use `fit` to constrain the tab contents to the available viewport. Use `none` for custom content that does not adhere to predefined spacing or constraints.

Default: `"none"`

#### `tabHeaderCount: number | undefined`

Displays an item count alongside the tab header to indicate how many list items the tab contains.

#### `tabId: string`

Warning: **Deprecated.** Now that the vertical tabs provide aria labels automatically, this input is no longer necessary.

The ID for the tab.

## SkyVerticalTabsetGroupComponent

Type: Component

Selector: `sky-vertical-tabset-group`

### Inputs

#### `disabled: boolean | undefined`

Whether to disable the ability to expand and collapse the group.

Default: `false`

#### `groupHeading: string | undefined`

The header for the collapsible group of tabs.

#### `open: boolean | undefined`

Whether the collapsible group is expanded.

Default: `false`

## SkyVerticalTabLayoutType

Type: Type alias

The layout to apply to a vertical tab's content. Layouts apply spacing that corresponds with the top-level component type used within the tab, or constrain the tab contents to the available viewport in the case of `fit`.

SkyVerticalTabLayoutType - TypeScript

    type SkyVerticalTabLayoutType = "none" | "blocks" | "fit" | "list"

SKY UX test harnesses are built upon Angular CDK component harnesses. For more information see the [Angular CDK component harness documentation](https://material.angular.io/cdk/test-harnesses/overview).

## SkyVerticalTabsetHarness

Type: Class

`import { SkyVerticalTabsetHarness } from '@skyux/tabs/testing';`

Harness for interacting with the vertical tabset component in tests.

### Methods

#### `clickShowTabsButton(): Promise<void>`

Click the show tabs button in mobile view.

#### Returns

`Promise<void>`

#### `getActiveTab(): Promise<SkyVerticalTabButtonHarness | undefined>`

Gets the `SkyVerticalTabButtonHarness` of the currently active tab.

#### Returns

`Promise<SkyVerticalTabButtonHarness | undefined>`

#### `getActiveTabContent(): Promise<SkyVerticalTabContentHarness | undefined>`

Gets the `SkyVerticalTabContentHarness` for the currently active tab.

#### Returns

`Promise<SkyVerticalTabContentHarness | undefined>`

#### `getAriaLabel(): Promise<string | null>`

Gets the aria-label.

#### Returns

`Promise<string | null>`

#### `getAriaLabelledBy(): Promise<string | null>`

Gets the aria-labelledby.

#### Returns

`Promise<string | null>`

#### `getGroup(filters: SkyVerticalTabsetGroupHarnessFilters): Promise<SkyVerticalTabsetGroupHarness | undefined>`

Gets a specific vertical tabset group based on the filter criteria.

#### Parameters

##### `filters: SkyVerticalTabsetGroupHarnessFilters`

The filter criteria.

#### Returns

`Promise<SkyVerticalTabsetGroupHarness | undefined>`

#### `getGroups(filters?: SkyVerticalTabsetGroupHarnessFilters): Promise<SkyVerticalTabsetGroupHarness[]>`

Gets an array of vertical tabset groups based on the filter criteria. If no filter is provided, returns all vertical tabset groups.

#### Parameters

##### `filters?: SkyVerticalTabsetGroupHarnessFilters`

The optional filter criteria.

#### Returns

`Promise<SkyVerticalTabsetGroupHarness[]>`

#### `getShowTabsText(): Promise<string | undefined>`

Gets the text in the show tabs button in mobile view.

#### Returns

`Promise<string | undefined>`

#### `getTab(filters: SkyVerticalTabButtonHarnessFilters): Promise<SkyVerticalTabButtonHarness>`

Gets a specific vertical tab button based on the filter criteria.

#### Parameters

##### `filters: SkyVerticalTabButtonHarnessFilters`

The filter criteria.

#### Returns

`Promise<SkyVerticalTabButtonHarness>`

#### `getTabs(filters?: SkyVerticalTabButtonHarnessFilters): Promise<SkyVerticalTabButtonHarness[]>`

Gets an array of vertical tab buttons based on the filter criteria. If no filter is provided, returns all vertical tab buttons.

#### Parameters

##### `filters?: SkyVerticalTabButtonHarnessFilters`

The optional filter criteria.

#### Returns

`Promise<SkyVerticalTabButtonHarness[]>`

#### `getTabWidth(): Promise<string | null>`

Gets the tab width as a CSS `flex-basis` value (for example, `200px`), or `null` when no width is set. The width is only applied in the desktop layout, so this returns `null` in the mobile layout.

#### Returns

`Promise<string | null>`

#### `isTabsVisible(): Promise<boolean>`

Whether the tabs are visible. In mobile view, vertical tabsets collapse to just the content pane with a button to show the tabs.

#### Returns

`Promise<boolean>`

#### `SkyVerticalTabsetHarness.with(filters: SkyVerticalTabsetHarnessFilters): HarnessPredicate<SkyVerticalTabsetHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyVerticalTabsetHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyVerticalTabsetHarnessFilters`

#### Returns

`HarnessPredicate<SkyVerticalTabsetHarness>`

## SkyVerticalTabsetHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkyVerticalTabsetHarness` instances.

SkyVerticalTabsetHarnessFilters - TypeScript

    interface SkyVerticalTabsetHarnessFilters {
      dataSkyId?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## SkyVerticalTabsetGroupHarness

Type: Class

`import { SkyVerticalTabsetGroupHarness } from '@skyux/tabs/testing';`

Harness for interacting with a vertical tabset group in tests.

### Methods

#### `click(): Promise<void>`

Clicks the group button to toggle its expanded state.

#### Returns

`Promise<void>`

#### `getGroupHeading(): Promise<string>`

Gets the group heading text.

#### Returns

`Promise<string>`

#### `getVerticalTab(filters: SkyVerticalTabButtonHarnessFilters): Promise<SkyVerticalTabButtonHarness>`

Gets a specific vertical tab based on the filter criteria.

#### Parameters

##### `filters: SkyVerticalTabButtonHarnessFilters`

The filter criteria.

#### Returns

`Promise<SkyVerticalTabButtonHarness>`

#### `getVerticalTabs(filters?: SkyVerticalTabButtonHarnessFilters): Promise<SkyVerticalTabButtonHarness[]>`

Gets an array of vertical tab buttons based on the filter criteria. If no filter is provided, returns all vertical tab buttons.

#### Parameters

##### `filters?: SkyVerticalTabButtonHarnessFilters`

The optional filter criteria.

#### Returns

`Promise<SkyVerticalTabButtonHarness[]>`

#### `isActive(): Promise<boolean>`

Whether a tab under this group is active.

#### Returns

`Promise<boolean>`

#### `isDisabled(): Promise<boolean>`

Whether the group is disabled.

#### Returns

`Promise<boolean>`

#### `isOpen(): Promise<boolean>`

Whether the group is expanded.

#### Returns

`Promise<boolean>`

#### `SkyVerticalTabsetGroupHarness.with(filters: SkyVerticalTabsetGroupHarnessFilters): HarnessPredicate<SkyVerticalTabsetGroupHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyVerticalTabsetGroupHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyVerticalTabsetGroupHarnessFilters`

#### Returns

`HarnessPredicate<SkyVerticalTabsetGroupHarness>`

## SkyVerticalTabsetGroupHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkyVerticalTabsetGroupHarness` instances.

SkyVerticalTabsetGroupHarnessFilters - TypeScript

    interface SkyVerticalTabsetGroupHarnessFilters {
      dataSkyId?: string | RegExp;
      groupHeading?: string;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

#### `groupHeading?: string`

Find tabset groups whose heading matches the given value.

## SkyVerticalTabButtonHarness

Type: Class

`import { SkyVerticalTabButtonHarness } from '@skyux/tabs/testing';`

Harness for interacting with a vertical tab button in tests.

### Methods

#### `click(): Promise<void>`

Clicks the tab button to activate the tab.

#### Returns

`Promise<void>`

#### `getTabContent(): Promise<SkyVerticalTabContentHarness>`

Gets the `SkyVerticalTabContentHarness` for this tab.

#### Returns

`Promise<SkyVerticalTabContentHarness>`

#### `getTabHeaderCount(): Promise<number>`

Gets the tab header count.

#### Returns

`Promise<number>`

#### `getTabHeading(): Promise<string>`

Gets the tab heading text.

#### Returns

`Promise<string>`

#### `isActive(): Promise<boolean>`

Whether the tab is active.

#### Returns

`Promise<boolean>`

#### `isDisabled(): Promise<boolean>`

Whether the tab is disabled.

#### Returns

`Promise<boolean>`

#### `SkyVerticalTabButtonHarness.with(filters: SkyVerticalTabButtonHarnessFilters): HarnessPredicate<SkyVerticalTabButtonHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyVerticalTabButtonHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyVerticalTabButtonHarnessFilters`

#### Returns

`HarnessPredicate<SkyVerticalTabButtonHarness>`

## SkyVerticalTabButtonHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkyVerticalTabButtonHarness` instances.

SkyVerticalTabButtonHarnessFilters - TypeScript

    interface SkyVerticalTabButtonHarnessFilters {
      dataSkyId?: string | RegExp;
      tabHeading?: string;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

#### `tabHeading?: string`

Find a tab whose heading matches the given value.

## SkyVerticalTabContentHarness

Type: Class

`import { SkyVerticalTabContentHarness } from '@skyux/tabs/testing';`

Harness for interacting with a vertical tab content in tests.

### Methods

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

#### `SkyVerticalTabContentHarness.with(filters: SkyVerticalTabContentHarnessFilters): HarnessPredicate<SkyVerticalTabContentHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyVerticalTabContentHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyVerticalTabContentHarnessFilters`

#### Returns

`HarnessPredicate<SkyVerticalTabContentHarness>`

## SkyVerticalTabContentHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkyVerticalTabContentHarness` instances.

SkyVerticalTabContentHarnessFilters - TypeScript

    interface SkyVerticalTabContentHarnessFilters {
      dataSkyId?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## Code Examples

### Vertical tabs with basic setup

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyVerticalTabsetModule } from '@skyux/tabs';

/**
 * @title Vertical tabs with basic setup
 */
@Component({
  selector: 'app-tabs-vertical-tabs-basic-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [SkyVerticalTabsetModule],
})
export class TabsVerticalTabsBasicExampleComponent {}
```

#### example.component.html

```html
<sky-vertical-tabset data-sky-id="vertical-tabs-basic" tabWidth="auto">
  <sky-vertical-tab tabHeading="A short tab"> Tab 1 content </sky-vertical-tab>
  <sky-vertical-tab tabHeading="Tab 2" [active]="true"> Tab 2 content </sky-vertical-tab>
  <sky-vertical-tab tabHeading="A very long tab heading that wraps when the width is constrained" [disabled]="true">
    Tab 3 content
  </sky-vertical-tab>
</sky-vertical-tabset>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyMediaQueryTestingController, provideSkyMediaQueryTesting } from '@skyux/core/testing';
import { SkyVerticalTabsetHarness } from '@skyux/tabs/testing';

import { TabsVerticalTabsBasicExampleComponent } from './example.component';

describe('Basic vertical tabs example', () => {
  async function setupTest(options: { dataSkyId?: string }): Promise<{
    harness: SkyVerticalTabsetHarness;
    fixture: ComponentFixture<TabsVerticalTabsBasicExampleComponent>;
  }> {
    const fixture = TestBed.createComponent(TabsVerticalTabsBasicExampleComponent);

    // Pin a wide breakpoint so the tabset renders its side-by-side layout
    // (and applies `tabWidth`) regardless of the test runner's window size.
    TestBed.inject(SkyMediaQueryTestingController).setBreakpoint('lg');

    const loader = TestbedHarnessEnvironment.loader(fixture);

    const harness = await loader.getHarness(SkyVerticalTabsetHarness.with({ dataSkyId: options.dataSkyId }));

    return { harness, fixture };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [TabsVerticalTabsBasicExampleComponent],
      providers: [provideNoopSkyAnimations(), provideSkyMediaQueryTesting()],
    });
  });

  it('should set up vertical tabs', async () => {
    const { harness } = await setupTest({ dataSkyId: 'vertical-tabs-basic' });

    await expectAsync(harness.getTabWidth()).toBeResolvedTo('auto');

    const allTabs = await harness.getTabs();
    expect(allTabs.length).toBe(3);

    const activeTab = await harness.getActiveTab();
    expect(await activeTab?.getTabHeading()).toBe('Tab 2');
    const activeTabContent = await activeTab?.getTabContent();
    expect(await activeTabContent?.isVisible()).toBeTrue();

    const disabledTab = await harness.getTab({
      tabHeading: 'A very long tab heading that wraps when the width is constrained',
    });
    expect(await disabledTab?.isDisabled()).toBeTrue();
  });
});
```

### Vertical tabs with grouped tabs

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyVerticalTabsetModule } from '@skyux/tabs';

import { TabGroup } from './group';

/**
 * @title Vertical tabs with grouped tabs
 */
@Component({
  selector: 'app-tabs-vertical-tabs-grouped-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [SkyVerticalTabsetModule],
})
export class TabsVerticalTabsGroupedExampleComponent {
  protected groups: TabGroup[] = [
    {
      heading: 'Group 1',
      isOpen: false,
      isDisabled: false,
      subTabs: [
        { tabHeading: 'Group 1 — Tab 1', content: 'Group 1 — Tab 1 Content' },
        {
          tabHeading: 'Group 1 — Tab 2',
          content: 'Group 1 — Tab 2 Content',
          tabHeaderCount: 7,
        },
      ],
    },
    {
      heading: 'Group 2',
      isOpen: true,
      isDisabled: false,
      subTabs: [
        {
          tabHeading: 'Group 2 — Tab 1',
          content: 'Group 2 — Tab 1 Content',
          active: true,
        },
        {
          tabHeading: 'Group 2 — Tab 2 — Disabled',
          content: 'Group 2 — Tab 2 Content',
          disabled: true,
        },
      ],
    },
    {
      heading: 'Disabled',
      isOpen: false,
      isDisabled: true,
      subTabs: [],
    },
  ];
}
```

#### example.component.html

```html
<sky-vertical-tabset data-sky-id="vertical-tabs-group" showTabsText="Tab list">
  @for (group of groups; track group) {
  <sky-vertical-tabset-group [groupHeading]="group.heading" [open]="group.isOpen" [disabled]="group.isDisabled">
    @for (tab of group.subTabs; track tab) {
    <sky-vertical-tab
      [active]="tab.active"
      [tabHeading]="tab.tabHeading"
      [tabHeaderCount]="tab.tabHeaderCount"
      [disabled]="tab.disabled"
    >
      {{ tab.content }}
    </sky-vertical-tab>
    }
  </sky-vertical-tabset-group>
  }
</sky-vertical-tabset>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyVerticalTabsetHarness } from '@skyux/tabs/testing';

import { TabsVerticalTabsGroupedExampleComponent } from './example.component';

describe('Group vertical tabs example', () => {
  async function setupTest(options: { dataSkyId?: string }): Promise<{
    harness: SkyVerticalTabsetHarness;
    fixture: ComponentFixture<TabsVerticalTabsGroupedExampleComponent>;
  }> {
    const fixture = TestBed.createComponent(TabsVerticalTabsGroupedExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const harness = await loader.getHarness(SkyVerticalTabsetHarness.with({ dataSkyId: options.dataSkyId }));

    return { harness, fixture };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [TabsVerticalTabsGroupedExampleComponent],
      providers: [provideNoopSkyAnimations()],
    });
  });

  it('should set up vertical tabs', async () => {
    const { harness } = await setupTest({ dataSkyId: 'vertical-tabs-group' });

    const allTabs = await harness.getTabs();
    expect(allTabs.length).toBe(4);

    const groups = await harness.getGroups();
    expect(groups.length).toBe(3);

    const disabledGroup = await harness.getGroup({
      groupHeading: 'Disabled',
    });
    await expectAsync(disabledGroup?.isDisabled()).toBeResolvedTo(true);

    const group1Tab2 = await harness.getTab({ tabHeading: 'Group 1 — Tab 2' });
    await expectAsync(group1Tab2.getTabHeaderCount()).toBeResolvedTo(7);
  });

  it('should have active tab as the first tab in group 2', async () => {
    const { harness } = await setupTest({ dataSkyId: 'vertical-tabs-group' });

    // Two ways to get a tab inside a group
    // Through tabset harness
    const activeTab = await harness.getActiveTab();

    // Through group harness
    const group2 = await harness.getGroup({ groupHeading: 'Group 2' });
    await expectAsync(group2?.isActive()).toBeResolvedTo(true);

    const tab1 = await group2?.getVerticalTab({
      tabHeading: 'Group 2 — Tab 1',
    });

    const check = (await activeTab?.getTabHeading()) === (await tab1?.getTabHeading());
    expect(check).toBe(true);
  });
});
```

#### group.ts

```typescript
export interface TabGroup {
  heading: string;
  isOpen: boolean;
  isDisabled: boolean;
  subTabs: {
    tabHeading: string;
    content: string;
    tabHeaderCount?: number;
    active?: boolean;
    disabled?: boolean;
  }[];
}
```

### Vertical tabs with layout options

#### example.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyVerticalTabsetModule } from '@skyux/tabs';

/**
 * @title Vertical tabs with layout options
 */
@Component({
  selector: 'app-tabs-vertical-tabs-layout-example',
  templateUrl: './example.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [SkyVerticalTabsetModule],
})
export class TabsVerticalTabsLayoutExample {}
```

#### example.html

```html
<sky-vertical-tabset data-sky-id="vertical-tabs-layout" tabWidth="auto">
  <sky-vertical-tab tabHeading="Blocks" layout="blocks" [active]="true">
    The blocks layout adds spacing for laying out blocks of content in a tab panel.
  </sky-vertical-tab>
  <sky-vertical-tab tabHeading="List" layout="list">
    The list layout adds spacing suited for lists of data.
  </sky-vertical-tab>
</sky-vertical-tabset>
```

#### example.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyMediaQueryTestingController, provideSkyMediaQueryTesting } from '@skyux/core/testing';
import { SkyVerticalTabsetHarness } from '@skyux/tabs/testing';

import { TabsVerticalTabsLayoutExample } from './example';

describe('Vertical tabs layout example', () => {
  async function setupTest(): Promise<{
    harness: SkyVerticalTabsetHarness;
    fixture: ComponentFixture<TabsVerticalTabsLayoutExample>;
  }> {
    const fixture = TestBed.createComponent(TabsVerticalTabsLayoutExample);

    // Pin a wide breakpoint so the tabset renders its side-by-side layout
    // (and applies `tabWidth`) regardless of the test runner's window size.
    TestBed.inject(SkyMediaQueryTestingController).setBreakpoint('lg');

    const loader = TestbedHarnessEnvironment.loader(fixture);

    const harness = await loader.getHarness(SkyVerticalTabsetHarness.with({ dataSkyId: 'vertical-tabs-layout' }));

    return { harness, fixture };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [TabsVerticalTabsLayoutExample],
      providers: [provideNoopSkyAnimations(), provideSkyMediaQueryTesting()],
    });
  });

  it('should set up vertical tabs with layout options', async () => {
    const { harness } = await setupTest();

    const allTabs = await harness.getTabs();
    expect(allTabs.length).toBe(2);

    const activeTab = await harness.getActiveTab();
    expect(await activeTab?.getTabHeading()).toBe('Blocks');

    const listTab = await harness.getTab({ tabHeading: 'List' });
    expect(await listTab?.isDisabled()).toBeFalse();

    const blocksTab = await harness.getTab({ tabHeading: 'Blocks' });
    const blocksTabContent = await blocksTab?.getTabContent();
    await blocksTab?.click();
    expect(await blocksTabContent?.isVisible()).toBeTrue();
  });
});
```

### Vertical tabs with grouped and ungrouped tabs

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyVerticalTabsetModule } from '@skyux/tabs';

import { TabGroup } from './group';

/**
 * @title Vertical tabs with grouped and ungrouped tabs
 */
@Component({
  selector: 'app-tabs-vertical-tabs-mixed-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [SkyVerticalTabsetModule],
})
export class TabsVerticalTabsMixedExampleComponent {
  protected groupedTabs: TabGroup[] = [
    {
      heading: 'Group 1',
      isOpen: true,
      subTabs: [
        {
          tabHeading: 'Group 1 — Tab 1',
          content: 'Group 1 — Tab 1 Content',
          active: true,
        },
        {
          tabHeading: 'Group 1 — Tab 2',
          content: 'Group 1 — Tab 2 Content',
        },
      ],
    },
    {
      heading: 'Group 2',
      isOpen: false,
      subTabs: [
        {
          tabHeading: 'Group 2 — Tab 1',
          content: 'Group 2 — Tab 1 Content',
        },
        {
          tabHeading: 'Group 2 — Tab 2',
          content: 'Group 2 — Tab 2 Content',
        },
      ],
    },
    {
      heading: 'Group 3 - disabled',
      isOpen: false,
      isDisabled: true,
      subTabs: [
        {
          tabHeading: 'Group 3 — Tab 1',
          content: 'Group 3 — Tab 1 Content',
        },
        {
          tabHeading: 'Group 3 — Tab 2',
          content: 'Group 3 — Tab 2 Content',
        },
      ],
    },
  ];
}
```

#### example.component.html

```html
<sky-vertical-tabset data-sky-id="vertical-tabs-mixed" showTabsText="Tab list">
  @for (group of groupedTabs; track group) {
  <sky-vertical-tabset-group [groupHeading]="group.heading" [open]="group.isOpen" [disabled]="group.isDisabled">
    @for (tab of group.subTabs; track tab) {
    <sky-vertical-tab [active]="tab.active" [tabHeading]="tab.tabHeading"> {{ tab.content }} </sky-vertical-tab>
    }
  </sky-vertical-tabset-group>
  }

  <sky-vertical-tab tabHeading="Tab 1"> Tab 1 Content </sky-vertical-tab>

  <sky-vertical-tab tabHeading="Tab 2" [tabHeaderCount]="3"> Tab 2 Content </sky-vertical-tab>

  <sky-vertical-tab tabHeading="Tab 3" [disabled]="true"> Tab 3 Content </sky-vertical-tab>
</sky-vertical-tabset>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyVerticalTabsetHarness } from '@skyux/tabs/testing';

import { TabsVerticalTabsMixedExampleComponent } from './example.component';

describe('Mixed vertical tabs example', () => {
  async function setupTest(options: { dataSkyId?: string }): Promise<{
    harness: SkyVerticalTabsetHarness;
    fixture: ComponentFixture<TabsVerticalTabsMixedExampleComponent>;
  }> {
    const fixture = TestBed.createComponent(TabsVerticalTabsMixedExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const harness = await loader.getHarness(SkyVerticalTabsetHarness.with({ dataSkyId: options.dataSkyId }));

    return { harness, fixture };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [TabsVerticalTabsMixedExampleComponent],
      providers: [provideNoopSkyAnimations()],
    });
  });

  it('should show grouped and ungrouped tabs', async () => {
    const { harness } = await setupTest({ dataSkyId: 'vertical-tabs-mixed' });

    // Test grouped tabs
    const group1 = await harness.getGroup({ groupHeading: 'Group 1' });
    expect(group1).toBeTruthy();
    expect(await group1?.isOpen()).toBe(true);

    const group2 = await harness.getGroup({ groupHeading: 'Group 2' });
    expect(group2).toBeTruthy();
    expect(await group2?.isOpen()).toBe(false);

    // Test ungrouped tabs
    const tab1 = await harness.getTab({ tabHeading: 'Tab 1' });
    expect(tab1).toBeTruthy();

    const tab2 = await harness.getTab({ tabHeading: 'Tab 2' });
    expect(tab2).toBeTruthy();
    expect(await tab2?.getTabHeaderCount()).toBe(3);

    const tab3 = await harness.getTab({ tabHeading: 'Tab 3' });
    expect(tab3).toBeTruthy();
    expect(await tab3?.isDisabled()).toBe(true);
  });

  it('should have the group 1 tab 1 active by default', async () => {
    const { harness } = await setupTest({ dataSkyId: 'vertical-tabs-mixed' });

    const group1Tab1 = await harness.getTab({ tabHeading: 'Group 1 — Tab 1' });
    expect(group1Tab1).toBeTruthy();
    expect(await group1Tab1?.isActive()).toBe(true);
  });
});
```

#### group.ts

```typescript
export interface TabGroup {
  heading: string;
  isOpen: boolean;
  isDisabled?: boolean;
  subTabs: {
    tabHeading: string;
    content: string;
    tabHeaderCount?: number;
    active?: boolean;
    disabled?: boolean;
  }[];
}
```
