---
Title: Action button
Reference: https://developer.blackbaud.com/skyux/components/action-button
---

# Action button

Action buttons create large buttons with icons, headers, and descriptions that present users with multiple, branching options to move forward with tasks

## Usage

### Use when

Use actions buttons when:

- Users initiate tasks, often with a page's primary action. Tasks include 2 to 6 methods of completion, and users must choose exactly one method. If tasks have more than 6 methods of completion, use a different [selection input](../design/guidelines/form-design.md#selection-inputs) and interaction.
- Methods of completion are system-defined, not user-defined.
- Methods of completion mostly determine how tasks proceed, and this choice is made at or near the beginning of the task
- The outcome of end result will be largely the same, regardless of the method

Use action buttons when they represent a decision point within a task where users must select a method of completion. Do not use them when users can skip them, avoid them, or address them later. Present action buttons in a way that isolates the choices that they represent and removes other decisions, tasks, or content. Use the details line on the buttons to provide context or explain differences between the options.

Use action buttons immediately after users initiate tasks to differentiate the methods of completion.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/layout/img/guidelines/action-button/action-button-use-when-1.06c0d6b2.png)

Do use action buttons immediately after users initiate tasks.

Use action buttons on pages or modals when tasks are underway and the only relevant choice for users is how to complete tasks. Do not display other inputs or choices until users select an action button. Then hide the action buttons or close the modals.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/layout/img/guidelines/action-button/action-button-use-when-2.e1ea6a60.png)

Do use action buttons when the only relevant choice for users is how to complete tasks.

### Don't use when

Don't use an action button by itself. Action buttons should not serve as primary calls-to-action on pages where other actions are available to users.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/layout/img/guidelines/action-button/action-button-dont-use-when-1.2180039e.png)

Don't use an action button by itself.

Do not use actions buttons to present different methods of completing tasks before users initiate the tasks. Action buttons should not compete against other content for user attention.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/layout/img/guidelines/action-button/action-button-dont-use-when-2.97b7c405.png)

Don't use action buttons to present different methods of completing tasks before users initiate the tasks.

Do not use action buttons when consequential choices are not made at the beginning of tasks. Instead, use a different selection input and progressive disclosure to reveal additional content as necessary. Likewise, do not use action buttons when the methods of completion in tasks differ only in minor ways such as an extra field or two. Action buttons represent consequential decisions where the methods of completion can start and end differently and can include entirely different steps and requirements.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/layout/img/guidelines/action-button/action-button-dont-use-when-3.aa3304f5.png)

Don't use action buttons when choices are not made at the beginning of tasks.

## Behavior and states

### Task placement

Use action buttons inside modals when tasks mostly take place within modals. For example, when tasks create records or pages that do not exist until users complete the tasks, place action buttons in modals. This is common for add processes that have multiple methods of completion and only require standard modals to create records.

- Use the default-size modal for 2 action buttons, and use a large modal for 3 or more.

- Center the action buttons inside the modal and wrap to another row if needed.

- When the user selects a choice, dismiss this modal and open whatever container is appropriate for the remainder of the task.

- If users cancel or abandon the task, do not return to the modal.

- Always provide a "Cancel" action inside a modal with action buttons.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/layout/img/guidelines/action-button/action-button-behavior-1.1f4c1a8b.png)

Use action buttons directly on pages or tabs that include add or configuration processes but no other tasks. Most add processes use the modal example above.

- If necessary, include a question above the action buttons to explain the decision being made.
- Center the question and action buttons inside the page.
- When users select one of the action buttons, replace them with the next step of the task.
- If users leave the page without selecting an action button, treat the record or process as "incomplete" and place any appropriate status indicators on its parent view.

- If it is useful to include an option for users to back out of configuration processes, place an explicit "Cancel" or "Delete" action under the action buttons.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/layout/img/guidelines/action-button/action-button-behavior-2.6fa389f7.png)

Use action buttons directly inside tabs instead of modals when users add user-defined tabs and select how populate the content.

- A "Cancel" action under the action buttons is not necessary because users can remove user-defined tabs on the tab control.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/layout/img/guidelines/action-button/action-button-behavior-3.02f7e64f.png)

## Installation

NPM package

`@skyux/layout`[View in NPM](https://www.npmjs.com/package/@skyux/layout) | [View in GitHub](https://github.com/blackbaud/skyux/blob/main/libs/components/layout/src/lib/modules/action-button/action-button.module.ts#L37)

Install with NPM

`npm install --save-exact @skyux/layout`

## SkyActionButtonModule

Type: Module

`import { SkyActionButtonModule } from '@skyux/layout';`

## SkyActionButtonContainerComponent

Type: Component

Selector: `sky-action-button-container`

Wraps action buttons to ensures that they have consistent height and spacing.

### Inputs

#### `alignItems: SkyActionButtonContainerAlignItemsType`

How to display the action buttons inside the action button container. Options are `"center"` or `"left"`.

Default: `"center"`

## SkyActionButtonComponent

Type: Component

Selector: `sky-action-button`

Creates a button to present users with an option to move forward with tasks.

### Inputs

#### `permalink: SkyActionButtonPermalink | undefined`

The link for the action button.

### Outputs

#### `actionClick: EventEmitter<any>`

Fires when users select the action button.

## SkyActionButtonIconComponent

Type: Component

Selector: `sky-action-button-icon`

Specifies an icon to display on the action button.

### Inputs

#### `iconName: string`

The name of the Blackbaud SVG icon to display.

## SkyActionButtonHeaderComponent

Type: Component

Selector: `sky-action-button-header`

Specifies a header to display on an action button.

## SkyActionButtonDetailsComponent

Type: Component

Selector: `sky-action-button-details`

Specifies a description to display on an action button.

## SkyActionButtonPermalink

Type: Interface

Specifies an Angular router link with the `route` property or a direct link with the `url` property. If it provides both, the action button uses the `route` property.

SkyActionButtonPermalink - TypeScript

    interface SkyActionButtonPermalink {
      route?: { commands?: string | any[]; extras?: NavigationExtras };
      url?: string;
    }

### Properties

#### `route?: { commands?: string | any[]; extras?: NavigationExtras }`

The Angular router link for the action button. This property accepts a custom object with a `commands` property to specify router commands and an `extras` property to specify [Angular `NavigationExtras`](https://angular.dev/api/router/NavigationExtras). This property passes the following properties:

- `permalink.route?.extras?.fragment` to [`fragment`](https://angular.dev/api/router/NavigationExtras#fragment)
- `permalink.route?.extras?.queryParams` to [`queryParams`](https://angular.dev/api/router/NavigationExtras#queryParams)
- `permalink.route?.extras?.queryParamsHandling` to [`queryParamsHandling`](https://angular.dev/api/router/NavigationExtras#queryParamsHandling)
- `permalink.route?.commands` to [`routerLink`](https://angular.dev/api/router/RouterLink)

#### `url?: string`

The direct link for the action button.

## SkyActionButtonContainerAlignItemsType

Type: Type alias

SkyActionButtonContainerAlignItemsType - TypeScript

    type SkyActionButtonContainerAlignItemsType = "center" | "left"

SKY UX test harnesses are built upon Angular CDK component harnesses. For more information see the [Angular CDK component harness documentation](https://material.angular.io/cdk/test-harnesses/overview).

## SkyActionButtonContainerHarness

Type: Class

`import { SkyActionButtonContainerHarness } from '@skyux/layout/testing';`

Harness for interacting with a action button container component in tests.

### Methods

#### `getActionButton(filter: SkyActionButtonHarnessFilters): Promise<SkyActionButtonHarness>`

Gets a specific action button based on the filter criteria.

#### Parameters

##### `filter: SkyActionButtonHarnessFilters`

The filter criteria.

#### Returns

`Promise<SkyActionButtonHarness>`

#### `getActionButtons(filters?: SkyActionButtonHarnessFilters): Promise<SkyActionButtonHarness[]>`

Gets an array of action buttons based on the filter criteria. If no filter is provided, returns all action buttons.

#### Parameters

##### `filters?: SkyActionButtonHarnessFilters`

The optional filter criteria.

#### Returns

`Promise<SkyActionButtonHarness[]>`

#### `getAlignment(): Promise<SkyActionButtonContainerAlignItemsType>`

Gets the alignment of the buttons inside the container.

#### Returns

`Promise<SkyActionButtonContainerAlignItemsType>`

#### `SkyActionButtonContainerHarness.with(filters: SkyActionButtonContainerHarnessFilters): HarnessPredicate<SkyActionButtonContainerHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyActionButtonContainerHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyActionButtonContainerHarnessFilters`

#### Returns

`HarnessPredicate<SkyActionButtonContainerHarness>`

## SkyActionButtonContainerHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkyActionButtonContainerHarness` instances.

SkyActionButtonContainerHarnessFilters - TypeScript

    interface SkyActionButtonContainerHarnessFilters {
      dataSkyId?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## SkyActionButtonHarness

Type: Class

`import { SkyActionButtonHarness } from '@skyux/layout/testing';`

Harness for interacting with a action button component in tests.

### Methods

#### `click(): Promise<void>`

Clicks the action button.

#### Returns

`Promise<void>`

#### `getDetailsText(): Promise<string | null>`

Gets the action button details text.

#### Returns

`Promise<string | null>`

#### `getHeaderText(): Promise<string | null>`

Gets the action button header text.

#### Returns

`Promise<string | null>`

#### `getIconType(): Promise<string | undefined>`

Gets the action button icon type.

#### Returns

`Promise<string | undefined>`

#### `getLink(): Promise<string | undefined>`

Gets the action button link.

#### Returns

`Promise<string | undefined>`

#### `SkyActionButtonHarness.with(filters: SkyActionButtonHarnessFilters): HarnessPredicate<SkyActionButtonHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyActionButtonHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyActionButtonHarnessFilters`

#### Returns

`HarnessPredicate<SkyActionButtonHarness>`

## SkyActionButtonHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkyActionButtonHarness` instances.

SkyActionButtonHarnessFilters - TypeScript

    interface SkyActionButtonHarnessFilters {
      dataSkyId?: string | RegExp;
      header?: string;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

#### `header?: string`

Finds action buttons whose header matches given value.

## Code Examples

### Basic action buttons

#### example.component.ts (primary file)

```typescript
import { Component } from '@angular/core';
import { SkyActionButtonModule } from '@skyux/layout';

/**
 * @title Basic action buttons
 */
@Component({
  selector: 'app-layout-action-button-basic-example',
  templateUrl: './example.component.html',
  imports: [SkyActionButtonModule],
})
export class LayoutActionButtonBasicExampleComponent {
  protected filterActionClick(): void {
    alert('Filter action clicked');
  }

  protected openActionClick(): void {
    alert('Open action clicked');
  }
}
```

#### example.component.html

```html
<sky-action-button-container>
  <sky-action-button (actionClick)="filterActionClick()">
    <sky-action-button-icon iconName="filter" />
    <sky-action-button-header> Build a new list </sky-action-button-header>
    <sky-action-button-details> Start from scratch and fine-tune with filters. </sky-action-button-details>
  </sky-action-button>

  <sky-action-button (actionClick)="openActionClick()">
    <sky-action-button-icon iconName="folder-open" />
    <sky-action-button-header> Open a saved list </sky-action-button-header>
    <sky-action-button-details> Open a list with filters saved in the web view. </sky-action-button-details>
  </sky-action-button>
</sky-action-button-container>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { SkyActionButtonContainerHarness } from '@skyux/layout/testing';

import { LayoutActionButtonBasicExampleComponent } from './example.component';

describe('Basic action button example', () => {
  async function setupTest(): Promise<{
    containerHarness: SkyActionButtonContainerHarness;
  }> {
    await TestBed.configureTestingModule({
      imports: [LayoutActionButtonBasicExampleComponent],
    }).compileComponents();

    const fixture = TestBed.createComponent(LayoutActionButtonBasicExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const containerHarness = await loader.getHarness(SkyActionButtonContainerHarness);

    return { containerHarness };
  }

  it('should show the action buttons', async () => {
    const { containerHarness } = await setupTest();

    const actionButtons = await containerHarness.getActionButtons();
    expect(actionButtons.length).toBe(2);

    const filterButton = await containerHarness.getActionButton({
      header: 'Build a new list',
    });
    await expectAsync(filterButton.getDetailsText()).toBeResolvedTo('Start from scratch and fine-tune with filters.');
    await expectAsync(filterButton.getIconType()).toBeResolvedTo('filter');

    const openButton = await containerHarness.getActionButton({
      header: 'Open a saved list',
    });
    await expectAsync(openButton.getDetailsText()).toBeResolvedTo('Open a list with filters saved in the web view.');
    await expectAsync(openButton.getIconType()).toBeResolvedTo('folder-open');
  });

  it('should alert when the filter action is clicked', async () => {
    const { containerHarness } = await setupTest();
    const alertSpy = spyOn(window, 'alert');

    const filterButton = await containerHarness.getActionButton({
      header: 'Build a new list',
    });
    await filterButton.click();

    expect(alertSpy).toHaveBeenCalledOnceWith('Filter action clicked');
  });

  it('should alert when the open action is clicked', async () => {
    const { containerHarness } = await setupTest();
    const alertSpy = spyOn(window, 'alert');

    const openButton = await containerHarness.getActionButton({
      header: 'Open a saved list',
    });
    await openButton.click();

    expect(alertSpy).toHaveBeenCalledOnceWith('Open action clicked');
  });
});
```

### Action button with permalinks

#### example.component.ts (primary file)

```typescript
import { Component } from '@angular/core';
import { SkyActionButtonModule, SkyActionButtonPermalink } from '@skyux/layout';

/**
 * @title Action button with permalinks
 */
@Component({
  selector: 'app-layout-action-button-permalink-example',
  templateUrl: './example.component.html',
  imports: [SkyActionButtonModule],
})
export class LayoutActionButtonPermalinkExampleComponent {
  protected routerlink: SkyActionButtonPermalink = {
    route: {
      commands: [],
      extras: {
        queryParams: {
          component: 'MyComponent',
        },
      },
    },
  };

  protected url: SkyActionButtonPermalink = {
    url: 'https://www.stackblitz.com',
  };
}
```

#### example.component.html

```html
<sky-action-button-container>
  <sky-action-button [permalink]="url">
    <sky-action-button-icon iconName="link" />
    <sky-action-button-header> Open a link </sky-action-button-header>
    <sky-action-button-details> Open a link. </sky-action-button-details>
  </sky-action-button>

  <sky-action-button [permalink]="routerlink">
    <sky-action-button-icon iconName="link" />
    <sky-action-button-header> Open a router link </sky-action-button-header>
    <sky-action-button-details> Open a router link. </sky-action-button-details>
  </sky-action-button>
</sky-action-button-container>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { SkyActionButtonContainerHarness } from '@skyux/layout/testing';

import { LayoutActionButtonPermalinkExampleComponent } from './example.component';

describe('Action button with permalinks example', () => {
  async function setupTest(): Promise<{
    containerHarness: SkyActionButtonContainerHarness;
  }> {
    await TestBed.configureTestingModule({
      imports: [LayoutActionButtonPermalinkExampleComponent],
      providers: [provideRouter([])],
    }).compileComponents();

    const fixture = TestBed.createComponent(LayoutActionButtonPermalinkExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const containerHarness = await loader.getHarness(SkyActionButtonContainerHarness);

    return { containerHarness };
  }

  it('should link to a URL', async () => {
    const { containerHarness } = await setupTest();

    const linkButton = await containerHarness.getActionButton({
      header: 'Open a link',
    });

    await expectAsync(linkButton.getDetailsText()).toBeResolvedTo('Open a link.');
    await expectAsync(linkButton.getLink()).toBeResolvedTo('https://www.stackblitz.com/');
  });

  it('should link to a route', async () => {
    const { containerHarness } = await setupTest();

    const routerLinkButton = await containerHarness.getActionButton({
      header: 'Open a router link',
    });

    await expectAsync(routerLinkButton.getDetailsText()).toBeResolvedTo('Open a router link.');

    const link = new URL((await routerLinkButton.getLink()) ?? '');

    expect(link.pathname).toBe('/');
    expect(link.searchParams.get('component')).toBe('MyComponent');
  });
});
```
