---
Title: Page
Reference: https://developer.blackbaud.com/skyux/components/page
---

# Page

Pages provide consistent, responsive containers for common page layouts.

## Usage

### Use when

Use pages to apply consistent background colors and standardized layouts to all pages.

### Don't use when

Don't use pages in modals.

## Anatomy

### Standard heading without page links

1

Header

2

Heading

3

Content area

4

[Alert](./alert.md) (optional)

5

[Avatar](./avatar.md) (optional)

6

Details (optional)

7

Actions (optional)

![image](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/page/page-anatomy-heading.0f513db7.png)

### Hub and spoke heading with page links

1

Header

2

Hub and spoke heading

3

Content area

4

[Alert](./alert.md) (optional)

5

Details (optional)

6

Actions (optional)

7

Page links area (optional)

8

Recently accessed link list (optional)

9

Page link list (optional)

![image](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/page/page-anatomy-hub.f9e8a058.png)

## Options

### Layouts

#### Blocks

For [record pages](../design/guidelines/page-layouts/record-page.md), use the `blocks` layout to organize content into modular blocks. For a wide range of possible layouts, place a [fluid grid](./fluid-grid.md) or another grid layout via flexbox or CSS grid in the content area.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/page/page-blocks-layout.d3130deb.png)

#### List

For [list pages](../design/guidelines/page-layouts/list-page.md), use the `list` layout to display lists of data.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/page/page-list-layout.9750148b.png)

#### Tabs

For [record pages](../design/guidelines/page-layouts/record-page.md) or [list pages](../design/guidelines/page-layouts/list-page.md), use the `tabs` layout to organize large amounts of content into tab panels. Each tab panel can have a different layout. For more information, see [tabs](./tabs.md).

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/page/page-tabs-layout.a6622d2e.png)

#### Fit

For [split view pages](../design/guidelines/page-layouts/split-view-page.md), use the `fit` layout to fill the content area and anchor content to the edges.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/page/page-fit-layout.cfb59c6c.png)

#### None

For custom content that doesn't work well with predefined layouts or spacing, use the `none` layout.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/page/page-none-layout.4a100252.png)

### Heading

Page headings uniquely identify page content for users. You can use a standard heading or a hub and spoke heading.

#### Heading

Use headings to identify and describe the content of pages. When users arrive on a page, the heading confirms they are where they expect. Keep in mind that heading text may also identify the page for users in other contexts, such as links, buttons, and menus.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/page/page-heading.62580a83.png)

Page headings descibe the content on pages.

#### Hub and spoke heading

Use hub and spoke headings when users can only navigate to child pages from a central hub page. The headings on child pages link back to the hub.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/page/hub-spoke.f706d1d1.png)

Hub and spoke navigation connects child pages to a single parent hub page.

Hub

Hubs are parent pages with links to child pages that users can only navigate to from the hub.

Spoke

Spokes are child pages that users only navigate to from a hub. Don't use hub and spoke heading when users can navigate to a child page from multiple places.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/page/hub-spoke-diagram.4929796f.png)

The hub and spoke pattern connects a parent hub page to child spoke pages. Users navigate to spokes from the hub.

Hub and spoke headings only go one level deep to connect hub pages to their child spoke pages. Don't use the headings to track browsing history.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/page/hub-breadcrumb-dont.458dc483.png)

Don't go more than one level deep in hub and spoke headings.

Don't use hub and spoke headings to navigate between a parent record page and its child pages. Use [tabs](./tabs.md) to group large amounts of content within a page.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/page/hub-record-dont.ce87f18a.png)

Don't use the hub and spoke pattern to connect a record page to its child pages.

### Alert

To highlight critical information that users absolutely must see when they visit the page, you can display an [alert](./alert.md) in the header. Avoid stacking multiple alerts because they quickly lose their impact and clutter the page. Try alternate methods to display the information, or consolidate messages into one alert.

### Avatar

To help users recognize or identify records, you can display a large (100px) [avatar](./avatar.md) in the top left of [record pages](../design/guidelines/page-layouts/record-page.md).

### Details

To supplement page headings with content that is relevant across all views, you can display page details under the headings. For more information, see the [record page guidelines](../design/guidelines/page-layouts/record-page.md).

### Actions

To highlight the most important or most frequently used actions on a page, you can include page actions in the header. For more information, see the [record page guidelines](../design/guidelines/page-layouts/record-page.md).

### Page links

#### Link lists

For `blocks` layout pages, you can add link lists for navigation in a way that is similar to [action hubs](../design/guidelines/page-layouts/action-hub.md). Always use headings to organize page links into groups and limit the number of links to 10 or fewer.

For groups of page links to add for action hubs, see the action hub's [Content guidelines](../design/guidelines/page-layouts/action-hub.md#section-content).

#### Recently accessed link list

Use the recently accessed link list to display up to five items a user accessed most recently in reverse chronological order.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/page/page-links-home.072443de.png)

Page links provide navigation to other pages or tasks from a page.

#### Layout

Page links display to the right of the page content when space is available. In a smaller viewport, page links display under the page content. See responsiveness [behaviors](./page.md#section-behaviors-and-states) below.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/page/page-page-links-layout.b22d6d87.png)

Page link lists are positioned to the right of the page content.

## Behaviors and states

### Responsiveness

Page layouts reflow content at the `xs` breakpoint of 767px.

![Blocks layout in small viewport](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/page/xs-page-layout-blocks.bc588a12.png)

![List layout in small viewport](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/page/xs-page-layout-list.d11e67ec.png)

![Tabs layout in small viewport](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/page/xs-page-layout-tabs.a05d5c64.png)

![Fit layout in small viewport](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/page/xs-page-layout-fit.ed1a9f74.png)

## Related information

### Guidelines

- [Action hub](../design/guidelines/page-layouts/action-hub.md)
- [Buttons and links](../design/guidelines/buttons-links.md)
- [List page](../design/guidelines/page-layouts/list-page.md)
- [Record page](../design/guidelines/page-layouts/record-page.md)
- [Split view page](../design/guidelines/page-layouts/split-view-page.md)

### Components

- [Alert](./alert.md)
- [Avatar](./avatar.md)
- [Buttons](./button.md)
- [Fluid grid](./fluid-grid.md)
- [Split view](./split-view.md)
- [Tabs](./tabs.md)

## Installation

NPM package

`@skyux/pages`[View in NPM](https://www.npmjs.com/package/@skyux/pages) | [View in GitHub](https://github.com/blackbaud/skyux/blob/main/libs/components/pages/src/lib/modules/page/page.module.ts#L36)

Install with NPM

`npm install --save-exact @skyux/pages`

## SkyPageModule

Type: Module

`import { SkyPageModule } from '@skyux/pages';`

## SkyPageComponent

Type: Component

Selector: `sky-page`

Displays a page using the specified layout. The page component is a responsive container, meaning content will respect the breakpoints within the page element instead of the window. This is helpful if there is other content to the left or right of the page.

### Inputs

#### `helpKey: string | undefined`

A help key that identifies the page's default [global help](../learn/develop/global-help.md) content to display.

#### `layout: InputSignal<SkyPageLayoutType>`

The page layout that applies spacing to the page header and content. Use the layout that corresponds with the top-level component type used on the page, or use `fit` to constrain the page contents to the available viewport. Use `none` for custom content that does not adhere to predefined spacing or constraints.

Default: `"none"`

## SkyPageContentComponent

Type: Component

Selector: `sky-page-content`

Displays page contents using spacing that corresponds to the parent page's layout.

## SkyPageLinksComponent

Type: Component

Selector: `sky-page-links`

Displays page links on the right side of the page, or below the page content on mobile devices.

## SkyPageLayoutType

Type: Type alias

SkyPageLayoutType - TypeScript

    type SkyPageLayoutType = "none" | "fit" | "blocks" | "list" | "tabs"

## SkyPageHeaderModule

Type: Module

`import { SkyPageHeaderModule } from '@skyux/pages';`

## SkyPageHeaderComponent

Type: Component

Selector: `sky-page-header`

Displays page heading's contents using spacing that corresponds to the parent page's layout

### Inputs

#### `pageTitle: string | undefined`

The title of the current page.

#### `parentLink: SkyPageLink | undefined`

A link to the parent page of the current page.

## SkyPageHeaderDetailsComponent

Type: Component

Selector: `sky-page-header-details`

Displays additional information in the page header, like record details. Appears below the title and above the page actions.

## SkyPageHeaderActionsComponent

Type: Component

Selector: `sky-page-header-actions`

Displays buttons within the page header for page actions and applies spacing between buttons. Appears below the page header details.

## SkyPageHeaderAlertsComponent

Type: Component

Selector: `sky-page-header-alerts`

Displays alerts within the page header and applies spacing between alerts. Appears above the page title.

## SkyPageHeaderAvatarComponent

Type: Component

Selector: `sky-page-header-avatar`

Displays an avatar within the page header to the left of the page title. If no size is specified for the avatar component it will display at size small on xs breakpoints and size large on small and above breakpoints.

## SkyPageLink

Type: Interface

Displays links to related information or recently accessed items.

SkyPageLink - TypeScript

    interface SkyPageLink {
      label: string;
      permalink: { route?: { commands: any[]; extras?: NavigationExtras }; url?: string };
    }

### Properties

#### `label: string`

The link text.

#### `permalink: { route?: { commands: any[]; extras?: NavigationExtras }; url?: string }`

The link destination.

## SkyPageLinksInput

Type: Type alias

SkyPageLinksInput - TypeScript

    type SkyPageLinksInput = SkyPageLink[] | "loading" | undefined

## SkyLinkListModule

Type: Module

`import { SkyLinkListModule } from '@skyux/pages';`

## SkyLinkListComponent

Type: Component

Selector: `sky-link-list`

A component that displays a list of links, such as within a `<sky-page-links>` component.

### Inputs

#### `headingText: InputSignal<string | undefined>`

The text to display as the list's heading.

#### `links: InputSignal<SkyPageLinksInput>`

Option to pass links as an array of `SkyPageLink` objects or `'loading'` to display a loading indicator.

## SkyLinkListItemComponent

Type: Component

Selector: `sky-link-list-item`

A wrapper for each link in a link list.

## SkyModalLinkListComponent

Type: Component

Selector: `sky-modal-link-list`

A component that displays a list of links such as within a `<sky-page-links>` component.

### Inputs

#### `headingText: InputSignal<string | undefined>`

The text to display as the list's heading.

#### `links: InputSignal<SkyPageModalLinksInput>`

Option to pass links as an array of `SkyPageModalLink` objects or `'loading'` to display a loading indicator.

## SkyPageModalLink

Type: Interface

Displays links to related information or recently accessed items.

SkyPageModalLink - TypeScript

    interface SkyPageModalLink {
      click?: SkyActionHubNeedsAttentionClickHandler;
      label: string;
      modal?: { component: any; config?: SkyModalConfigurationInterface };
      permalink?: { route?: { commands: any[]; extras?: NavigationExtras }; url?: string };
    }

### Properties

#### `click?: SkyActionHubNeedsAttentionClickHandler`

The click handler for the link, which should be used to open a modal dialog.

#### `label: string`

The link text.

#### `modal?: { component: any; config?: SkyModalConfigurationInterface }`

The modal parameters.

#### `permalink?: { route?: { commands: any[]; extras?: NavigationExtras }; url?: string }`

The link destination.

## SkyPageModalLinksInput

Type: Type alias

SkyPageModalLinksInput - TypeScript

    type SkyPageModalLinksInput = SkyPageModalLink[] | "loading" | undefined

## SkyPageModalLinkClickHandler

Type: Type alias

SkyPageModalLinkClickHandler - TypeScript

    type SkyPageModalLinkClickHandler = SkyActionHubNeedsAttentionClickHandler

## SkyActionHubNeedsAttentionClickHandlerArgs

Type: Interface

SkyActionHubNeedsAttentionClickHandlerArgs - TypeScript

    interface SkyActionHubNeedsAttentionClickHandlerArgs {
      item: unknown;
    }

### Properties

#### `item: unknown`

The `SkyPageLink`, `SkyPageModalLink`, or `SkyRecentLink` that was clicked.

## SkyActionHubNeedsAttentionClickHandler

Type: Type alias

SkyActionHubNeedsAttentionClickHandler - TypeScript

    type SkyActionHubNeedsAttentionClickHandler = (_: SkyActionHubNeedsAttentionClickHandlerArgs) => void

SKY UX test harnesses are built upon Angular CDK component harnesses. For more information see the [Angular CDK component harness documentation](https://material.angular.io/cdk/test-harnesses/overview).

## SkyPageHarness

Type: Class

`import { SkyPageHarness } from '@skyux/pages/testing';`

Harness for interacting with a page component in tests.

### Methods

#### `getLayout(): Promise<SkyPageLayoutType>`

Gets the current layout.

#### Returns

`Promise<SkyPageLayoutType>`

#### `getPageHeader(filters?: SkyPageHeaderHarnessFilters): Promise<SkyPageHeaderHarness>`

Gets the first page header that matches the given filters.

#### Parameters

##### `filters?: SkyPageHeaderHarnessFilters`

filters for which page header to return

#### Returns

`Promise<SkyPageHeaderHarness>`

#### `SkyPageHarness.with(filters: SkyPageHarnessFilters): HarnessPredicate<SkyPageHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyPageHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyPageHarnessFilters`

#### Returns

`HarnessPredicate<SkyPageHarness>`

## SkyPageHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of [SkyPageHarness](./page.md#class_sky-page-harness) instances.

SkyPageHarnessFilters - TypeScript

    interface SkyPageHarnessFilters {
      dataSkyId?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## SkyPageHeaderHarness

Type: Class

`import { SkyPageHeaderHarness } from '@skyux/pages/testing';`

Harness for interacting with a page header component in tests.

### Methods

#### `getPageTitle(): Promise<string | undefined>`

Gets the current page title.

#### Returns

`Promise<string | undefined>`

#### `getParentLinkText(): Promise<string>`

Gets the current page title.

#### Returns

`Promise<string>`

#### `SkyPageHeaderHarness.with(filters: SkyPageHeaderHarnessFilters): HarnessPredicate<SkyPageHeaderHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyPageHeaderHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyPageHeaderHarnessFilters`

#### Returns

`HarnessPredicate<SkyPageHeaderHarness>`

## SkyPageHeaderHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of [SkyPageHeaderHarness](./page.md#class_sky-page-header-harness) instances.

SkyPageHeaderHarnessFilters - TypeScript

    interface SkyPageHeaderHarnessFilters {
      dataSkyId?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## SkyLinkListHarness

Type: Class

`import { SkyLinkListHarness } from '@skyux/pages/testing';`

Harness for interacting with a link list component in tests.

### Methods

#### `getHeadingText(): Promise<string | undefined>`

Gets the link list's heading text. If there are no links, this will return `undefined`.

#### Returns

`Promise<string | undefined>`

#### `getListItem(filter: SkyLinkListItemHarnessFilters): Promise<SkyLinkListItemHarness>`

Gets a specific link list item based on the filter criteria.

#### Parameters

##### `filter: SkyLinkListItemHarnessFilters`

The filter criteria.

#### Returns

`Promise<SkyLinkListItemHarness>`

#### `getListItems(filter?: SkyLinkListItemHarnessFilters): Promise<SkyLinkListItemHarness[]>`

Gets an array of link list items based on the filter criteria. If no filter is provided, returns all link list items.

#### Parameters

##### `filter?: SkyLinkListItemHarnessFilters`

The optional filter criteria.

#### Returns

`Promise<SkyLinkListItemHarness[]>`

#### `isVisible(): Promise<boolean>`

Whether the link list is showing a list of links.

#### Returns

`Promise<boolean>`

#### `isWaiting(): Promise<boolean>`

Gets the status of the wait indicator.

#### Returns

`Promise<boolean>`

#### `SkyLinkListHarness.with(filters: SkyLinkListHarnessFilters): HarnessPredicate<SkyLinkListHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyLinkListHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyLinkListHarnessFilters`

#### Returns

`HarnessPredicate<SkyLinkListHarness>`

## SkyLinkListHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of [SkyLinkListHarness](./page.md#class_sky-link-list-harness) instances.

SkyLinkListHarnessFilters - TypeScript

    interface SkyLinkListHarnessFilters {
      dataSkyId?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## SkyLinkListItemHarness

Type: Class

`import { SkyLinkListItemHarness } from '@skyux/pages/testing';`

Harness for interacting with a linked list item in tests.

### Methods

#### `click(): Promise<void>`

Clicks the item.

#### Returns

`Promise<void>`

#### `getText(): Promise<string>`

Gets the text content of the item.

#### Returns

`Promise<string>`

#### `SkyLinkListItemHarness.with(filters: SkyLinkListItemHarnessFilters): HarnessPredicate<SkyLinkListItemHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyLinkListItemHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyLinkListItemHarnessFilters`

#### Returns

`HarnessPredicate<SkyLinkListItemHarness>`

## SkyLinkListItemHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of [SkyLinkListItemHarness](./page.md#class_sky-link-list-item-harness) instances.

SkyLinkListItemHarnessFilters - TypeScript

    interface SkyLinkListItemHarnessFilters {
      dataSkyId?: string | RegExp;
      text?: string;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

#### `text?: string`

Only find instances whose text content matches the given value.

## Code Examples

### Home page with blocks layout, using tile dashboard and recently accessed links

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyButton } from '@skyux/forms';
import { SkyPageModule, SkyRecentLink } from '@skyux/pages';

import { HomePageContentComponent } from './home-page-content.component';

/**
 * @title Home page with blocks layout, using tile dashboard and recently accessed links
 * @docsDemoHidden
 */
@Component({
  selector: 'app-pages-page-home-page-blocks-layout-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [HomePageContentComponent, SkyButton, SkyPageModule],
})
export class PagesPageHomePageBlocksLayoutExampleComponent {
  protected readonly recentLinks: SkyRecentLink[] = [
    {
      label: 'Gift Management',
      permalink: { url: '' },
      lastAccessed: new Date(2024, 1, 1),
    },
    {
      label: 'Reporting',
      permalink: { url: '' },
      lastAccessed: new Date(2024, 1, 2),
    },
  ];
}
```

#### example.component.html

```html
<sky-page layout="blocks">
  <sky-page-header pageTitle="Home">
    <sky-page-header-actions>
      <sky-button iconName="add" labelText="New" />
    </sky-page-header-actions>
  </sky-page-header>
  <sky-page-content>
    <app-home-page-content />
  </sky-page-content>

  <sky-page-links>
    <sky-link-list-recently-accessed [recentLinks]="recentLinks" />
    <sky-link-list headingText="Resources">
      <sky-link-list-item>
        <a href="#">Help</a>
      </sky-link-list-item>
      <sky-link-list-item>
        <a href="#">Support</a>
      </sky-link-list-item>
      <sky-link-list-item>
        <a href="#">Training</a>
      </sky-link-list-item>
    </sky-link-list>
  </sky-page-links>
</sky-page>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { SkyHelpTestingModule } from '@skyux/core/testing';
import { SkyPageHarness } from '@skyux/pages/testing';

import { PagesPageHomePageBlocksLayoutExampleComponent } from './example.component';

describe('Record page blocks layout example', () => {
  async function setupTest(): Promise<{
    pageHarness: SkyPageHarness;
    fixture: ComponentFixture<PagesPageHomePageBlocksLayoutExampleComponent>;
  }> {
    const fixture = TestBed.createComponent(PagesPageHomePageBlocksLayoutExampleComponent);

    const loader = TestbedHarnessEnvironment.documentRootLoader(fixture);
    const pageHarness = await loader.getHarness(SkyPageHarness);

    return { pageHarness, fixture };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [PagesPageHomePageBlocksLayoutExampleComponent, SkyHelpTestingModule],
      providers: [provideRouter([])],
    });
  });

  it('should have a blocks layout', async () => {
    const { pageHarness, fixture } = await setupTest();

    fixture.detectChanges();

    await expectAsync(pageHarness.getLayout()).toBeResolvedTo('blocks');
  });

  it('should have the correct page header text', async () => {
    const { pageHarness } = await setupTest();

    const pageHeaderHarness = await pageHarness.getPageHeader();

    await expectAsync(pageHeaderHarness.getPageTitle()).toBeResolvedTo('Home');

    await expectAsync(pageHeaderHarness.getParentLinkText()).toBeRejectedWithError(
      /No parent link was found in the page header/,
    );
  });
});
```

#### home-page-content.component.html

```html
<sky-tile-dashboard [(config)]="dashboardConfig" />
```

#### home-page-content.component.ts

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyTileDashboardConfig, SkyTilesModule } from '@skyux/tiles';

import { TileMyActionsComponent } from './tile-my-actions.component';
import { TileUpdatesComponent } from './tile-updates.component';

@Component({
  selector: 'app-home-page-content',
  templateUrl: './home-page-content.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [SkyTilesModule],
})
export class HomePageContentComponent {
  protected dashboardConfig: SkyTileDashboardConfig = {
    tiles: [
      {
        id: 'tile-updates',
        componentType: TileUpdatesComponent,
      },
      {
        id: 'tile-my-actions',
        componentType: TileMyActionsComponent,
      },
    ],
    layout: {
      singleColumn: {
        tiles: [
          {
            id: 'tile-updates',
            isCollapsed: false,
          },
          {
            id: 'tile-my-actions',
            isCollapsed: false,
          },
        ],
      },
      multiColumn: [
        {
          tiles: [
            {
              id: 'tile-updates',
              isCollapsed: false,
            },
          ],
        },
        {
          tiles: [
            {
              id: 'tile-my-actions',
              isCollapsed: false,
            },
          ],
        },
      ],
    },
  };
}
```

#### tile-my-actions.component.html

```html
<sky-tile tileName="My actions">
  <sky-tile-title> My actions </sky-tile-title>
  <sky-tile-summary> 3 </sky-tile-summary>
  <sky-tile-content>
    <sky-tile-content-section>
      <sky-repeater data-sky-id="repeater-example">
        @for (item of items; track item) {
        <sky-repeater-item [itemName]="item.accessibilityLabel">
          @if (item.title) {
          <sky-repeater-item-title class="example-repeater-flex">
            <div class="example-repeater-item-title sky-theme-margin-bottom-s">
              <a href="/">{{ item.title }}</a>
            </div>
            <div class="sky-theme-font-body-deemphasized-m">{{ item.date }}</div>
          </sky-repeater-item-title>
          }
          <sky-repeater-item-context-menu>
            <sky-dropdown buttonType="context-menu">
              <sky-dropdown-menu>
                <sky-dropdown-item>
                  <button
                    type="button"
                    [attr.aria-label]="
                        'Action 1 for ' +
                        (item.title ?? item.accessibilityLabel)
                      "
                    (click)="onActionClicked('Action 1')"
                  >
                    Edit
                  </button>
                </sky-dropdown-item>
                <sky-dropdown-item>
                  <button
                    type="button"
                    [attr.aria-label]="
                        'Action 2 for ' +
                        (item.title ?? item.accessibilityLabel)
                      "
                    (click)="onActionClicked('Action 2')"
                  >
                    Mark as complete
                  </button>
                </sky-dropdown-item>
              </sky-dropdown-menu>
            </sky-dropdown>
          </sky-repeater-item-context-menu>
        </sky-repeater-item>
        }
      </sky-repeater>
    </sky-tile-content-section>
  </sky-tile-content>
</sky-tile>
```

#### tile-my-actions.component.ts

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyRepeaterModule } from '@skyux/lists';
import { SkyDropdownModule } from '@skyux/popovers';
import { SkyTilesModule } from '@skyux/tiles';

@Component({
  selector: 'app-tile-my-actions',
  styles: `
    :host {
      display: block;
    }
  `,
  templateUrl: './tile-my-actions.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [SkyTilesModule, SkyDropdownModule, SkyRepeaterModule],
})
export class TileMyActionsComponent {
  protected items: {
    date: string;
    status?: string;
    title?: string;
    accessibilityLabel?: string;
  }[] = [
    {
      title: 'Send invitation to Spring Ball',
      date: 'Today',
    },
    {
      title: 'Review portal activity',
      date: '10/2/2024',
    },
    {
      title: 'Assign prospects',
      date: '10/3/2024',
    },
  ];
  protected onActionClicked(buttonText: string): void {
    alert(buttonText + ' was clicked!');
  }
}
```

#### tile-updates.component.html

```html
<sky-tile tileName="Updates" [showSettings]="false">
  <sky-tile-title> Updates </sky-tile-title>
  <sky-tile-summary> 2 </sky-tile-summary>
  <sky-tile-content>
    <sky-tile-content-section>
      <h3 class="sky-theme-margin-bottom-s">
        <a href="#">Prepare for Giving Tuesday</a>
      </h3>
      <div class="sky-theme-font-body-deemphasized-m sky-theme-margin-bottom-s">10/1/2025</div>
      <div>
        Tips for creating a clear and compelling message, leveraging social media and email marketing, and providing
        multiple ways for donors to give.
      </div>
    </sky-tile-content-section>
    <sky-tile-content-section>
      <h3 class="sky-theme-margin-bottom-s">
        <a href="#">What's new</a>
      </h3>
      <div class="sky-theme-font-body-deemphasized-m sky-theme-margin-bottom-s">9/28/2025</div>
      <ul>
        <li>Enhancement visualizations in reporting capabilities</li>
        <li>New automation for routine tasks</li>
        <li>Scan attachments for viruses</li>
      </ul>
    </sky-tile-content-section>
  </sky-tile-content>
</sky-tile>
```

#### tile-updates.component.ts

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyTilesModule } from '@skyux/tiles';

@Component({
  selector: 'app-tile-updates',
  styles: `
    :host {
      display: block;
    }
  `,
  templateUrl: './tile-updates.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [SkyTilesModule],
})
export class TileUpdatesComponent {}
```

### List page with list layout using data manager

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyPageModule } from '@skyux/pages';

import { ListPageContentComponent } from './list-page-content.component';

/**
 * @title List page with list layout using data manager
 * @docsDemoHidden
 */
@Component({
  selector: 'app-pages-page-list-page-list-layout-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [ListPageContentComponent, SkyPageModule],
})
export class PagesPageListPageListLayoutExampleComponent {}
```

#### dashboard-link-cell-renderer.component.ts

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';

import { ICellRendererAngularComp } from 'ag-grid-angular';
import { ICellRendererParams } from 'ag-grid-community';

import { Item } from './item';

/**
 * Cell renderer for dashboard name links.
 */
@Component({
  selector: 'app-dashboard-link-cell-renderer',
  template: `<a href="/" [attr.aria-label]="'View dashboard details for ' + value">{{ value }}</a>`,
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class DashboardLinkCellRendererComponent implements ICellRendererAngularComp {
  protected value = '';

  public agInit(params: ICellRendererParams<Item, string>): void {
    this.value = params.value || '';
  }

  public refresh(params: ICellRendererParams<Item, string>): boolean {
    this.value = params.value || '';
    return true;
  }
}
```

#### dashboards-grid-context-menu.component.html

```html
<sky-dropdown buttonType="context-menu" [label]="'context menu for ' + dashboardName">
  <sky-dropdown-menu>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="'Edit ' + dashboardName">Edit</button>
    </sky-dropdown-item>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="'Copy ' + dashboardName">Copy</button>
    </sky-dropdown-item>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="'Delete ' + dashboardName">Delete</button>
    </sky-dropdown-item>
  </sky-dropdown-menu>
</sky-dropdown>
```

#### dashboards-grid-context-menu.component.ts

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyDropdownModule } from '@skyux/popovers';

import { ICellRendererAngularComp } from 'ag-grid-angular';
import { ICellRendererParams } from 'ag-grid-community';

import { Item } from './item';

@Component({
  selector: 'app-dashboards-grid-context-menu',
  templateUrl: './dashboards-grid-context-menu.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [SkyDropdownModule],
})
export class DashboardGridContextMenuComponent implements ICellRendererAngularComp {
  protected dashboardName = '';

  public agInit(params: ICellRendererParams<Item>): void {
    this.dashboardName = params.data?.dashboard ?? '';
  }

  public refresh(): boolean {
    return false;
  }
}
```

#### example.component.html

```html
<sky-page layout="list" helpKey="example-help">
  <sky-page-header pageTitle="Dashboards" />
  <sky-page-content>
    <app-list-page-content />
  </sky-page-content>
</sky-page>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyHelpTestingController, SkyHelpTestingModule } from '@skyux/core/testing';
import { SkyPageHarness } from '@skyux/pages/testing';

import { provideSkyAgGridTesting } from '@skyux/ag-grid/testing';
import { PagesPageListPageListLayoutExampleComponent } from './example.component';

describe('List page list layout example', () => {
  async function setupTest(): Promise<{
    pageHarness: SkyPageHarness;
    fixture: ComponentFixture<PagesPageListPageListLayoutExampleComponent>;
    helpController: SkyHelpTestingController;
  }> {
    const fixture = TestBed.createComponent(PagesPageListPageListLayoutExampleComponent);

    const loader = TestbedHarnessEnvironment.documentRootLoader(fixture);
    const pageHarness = await loader.getHarness(SkyPageHarness);
    const helpController = TestBed.inject(SkyHelpTestingController);

    return { pageHarness, fixture, helpController };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [PagesPageListPageListLayoutExampleComponent, SkyHelpTestingModule],
      providers: [provideSkyAgGridTesting()],
    });
  });

  it('should have a list layout', async () => {
    const { pageHarness } = await setupTest();

    await expectAsync(pageHarness.getLayout()).toBeResolvedTo('list');
  });

  it('should have the correct page header text', async () => {
    const { pageHarness } = await setupTest();

    const pageHeaderHarness = await pageHarness.getPageHeader();

    await expectAsync(pageHeaderHarness.getPageTitle()).toBeResolvedTo('Dashboards');
  });

  it('should have the correct help key', async () => {
    const { helpController } = await setupTest();

    helpController.expectCurrentHelpKey('example-help');
  });
});
```

#### item.ts

```typescript
export interface Item {
  dashboard: string;
  name: string;
  lastUpdated: string;
}
```

#### list-page-content.component.html

```html
<sky-data-manager>
  <div class="sky-theme-margin-bottom-xs">
    <sky-data-manager-toolbar>
      <sky-data-manager-toolbar-primary-item>
        <sky-button ariaLabel="New dashboard" iconName="add" labelText="New" />
      </sky-data-manager-toolbar-primary-item>
      <sky-list-summary>
        <sky-list-summary-item labelText="Dashboards" [value]="items.length" />
      </sky-list-summary>
    </sky-data-manager-toolbar>
  </div>
  <sky-data-view skyAgGridDataManagerAdapter viewId="gridView">
    <sky-ag-grid-wrapper>
      <ag-grid-angular [gridOptions]="gridOptions" />
    </sky-ag-grid-wrapper>
  </sky-data-view>
</sky-data-manager>
```

#### list-page-content.component.ts

```typescript
import { ChangeDetectionStrategy, Component, effect, inject, signal } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { SkyAgGridModule, SkyAgGridService } from '@skyux/ag-grid';
import {
  SkyDataManagerModule,
  SkyDataManagerService,
  SkyDataManagerState,
  SkyDataViewConfig,
} from '@skyux/data-manager';
import { SkyButton } from '@skyux/forms';
import { SkyListSummaryModule } from '@skyux/lists';

import { AgGridAngular } from 'ag-grid-angular';
import { AllCommunityModule, GridApi, ModuleRegistry } from 'ag-grid-community';
import { map } from 'rxjs/operators';

import { DashboardLinkCellRendererComponent } from './dashboard-link-cell-renderer.component';
import { DashboardGridContextMenuComponent } from './dashboards-grid-context-menu.component';
import { Item } from './item';

ModuleRegistry.registerModules([AllCommunityModule]);

@Component({
  selector: 'app-list-page-content',
  templateUrl: './list-page-content.component.html',
  providers: [SkyDataManagerService],
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [AgGridAngular, SkyAgGridModule, SkyButton, SkyDataManagerModule, SkyListSummaryModule],
})
export class ListPageContentComponent {
  protected items: Item[] = [
    {
      dashboard: 'Cash Flow Tracker',
      name: 'Kanesha Hutto',
      lastUpdated: '06/21/2023',
    },
    {
      dashboard: 'Accounts Receivable Dashboard',
      name: 'Kristeen Lunsford',
      lastUpdated: '06/30/2023',
    },
    {
      dashboard: 'Accounts Payable Dashboard',
      name: 'Darcel Lenz',
      lastUpdated: '04/20/2023',
    },
    {
      dashboard: 'Budget vs. Actual',
      name: 'Barbara Durr',
      lastUpdated: '12/04/2023',
    },
    {
      dashboard: 'Balance Sheet - New',
      name: 'Ilene Woo',
      lastUpdated: '12/20/2023',
    },
    {
      dashboard: 'Debt Management',
      name: 'Tonja Sanderson',
      lastUpdated: '09/10/2023',
    },
  ];

  protected readonly gridOptions = inject(SkyAgGridService).getGridOptions({
    gridOptions: {
      columnDefs: [
        {
          colId: 'contextMenu',
          headerName: '',
          sortable: false,
          cellRenderer: DashboardGridContextMenuComponent,
          maxWidth: 55,
        },
        {
          colId: 'dashboard',
          field: 'dashboard',
          headerName: 'Name',
          width: 150,
          cellRenderer: DashboardLinkCellRendererComponent,
        },
        {
          colId: 'name',
          field: 'name',
          headerName: 'Created By',
        },
        {
          colId: 'lastUpdated',
          field: 'lastUpdated',
          headerName: 'Last Updated',
        },
      ],
      onGridReady: (params) => {
        this.#gridApi.set(params.api);
      },
      onGridPreDestroyed: () => {
        this.#gridApi.set(undefined);
      },
      rowData: this.items,
    },
  });

  readonly #gridApi = signal<GridApi | undefined>(undefined);
  readonly #viewConfig: SkyDataViewConfig = {
    id: 'gridView',
    name: 'Grid View',
    searchEnabled: true,
  };

  constructor() {
    const dataManagerService = inject(SkyDataManagerService);
    dataManagerService.initDataManager({
      activeViewId: this.#viewConfig.id,
      dataManagerConfig: {},
      defaultDataState: new SkyDataManagerState({
        views: [
          {
            viewId: this.#viewConfig.id,
            displayedColumnIds: ['contextMenu', 'dashboard', 'name', 'lastUpdated'],
          },
        ],
      }),
    });
    dataManagerService.initDataView(this.#viewConfig);
    const searchText = toSignal(
      dataManagerService
        .getDataStateUpdates(`${this.#viewConfig.id}-searchText`)
        .pipe(map((state) => state.searchText ?? '')),
      { initialValue: '' },
    );
    effect(() => {
      const text = searchText();
      this.#gridApi()?.setGridOption('quickFilterText', text);
    });
  }
}
```

### List page with tabs layout using data manager

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyPageModule } from '@skyux/pages';

import { ListPageContentComponent } from './list-page-content.component';

/**
 * @title List page with tabs layout using data manager
 * @docsDemoHidden
 */
@Component({
  selector: 'app-pages-page-list-page-tabs-layout-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [ListPageContentComponent, SkyPageModule],
})
export class PagesPageListPageTabsLayoutExampleComponent {}
```

#### contact-context-menu.component.html

```html
<sky-dropdown buttonType="context-menu" [label]="'context menu for ' + contactName">
  <sky-dropdown-menu>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="'Edit ' + contactName">Edit</button>
    </sky-dropdown-item>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="'Delete ' + contactName">Delete</button>
    </sky-dropdown-item>
  </sky-dropdown-menu>
</sky-dropdown>
```

#### contact-context-menu.component.ts

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyDropdownModule } from '@skyux/popovers';

import { ICellRendererAngularComp } from 'ag-grid-angular';
import { ICellRendererParams } from 'ag-grid-community';

import { Contact } from './contact';

@Component({
  selector: 'app-contacts-grid-context-menu',
  templateUrl: './contact-context-menu.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [SkyDropdownModule],
})
export class ContactContextMenuComponent implements ICellRendererAngularComp {
  protected contactName = '';

  public agInit(params: ICellRendererParams<Contact>): void {
    this.contactName = params.data?.name ?? '';
  }

  public refresh(): boolean {
    return false;
  }
}
```

#### contact-link-cell-renderer.component.ts

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';

import { ICellRendererAngularComp } from 'ag-grid-angular';
import { ICellRendererParams } from 'ag-grid-community';

import { Contact } from './contact';

/**
 * Cell renderer for contact name links.
 */
@Component({
  selector: 'app-contact-link-cell-renderer',
  template: `<a href="/" [attr.aria-label]="'View contact details for ' + value">{{ value }}</a>`,
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class ContactLinkCellRendererComponent implements ICellRendererAngularComp {
  protected value = '';

  public agInit(params: ICellRendererParams<Contact, string>): void {
    this.value = params.value || '';
  }

  public refresh(params: ICellRendererParams<Contact, string>): boolean {
    this.value = params.value || '';
    return true;
  }
}
```

#### contact.ts

```typescript
export interface Contact {
  name: string;
  organization: string;
  emailAddress: string;
}
```

#### example.component.html

```html
<sky-page layout="tabs" helpKey="example-help">
  <sky-page-header pageTitle="Contacts" />
  <sky-page-content>
    <app-list-page-content />
  </sky-page-content>
</sky-page>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { provideSkyAgGridTesting } from '@skyux/ag-grid/testing';
import { SkyHelpTestingController, SkyHelpTestingModule } from '@skyux/core/testing';
import { SkyPageHarness } from '@skyux/pages/testing';

import { PagesPageListPageTabsLayoutExampleComponent } from './example.component';

describe('List page tabs layout example', () => {
  async function setupTest(): Promise<{
    pageHarness: SkyPageHarness;
    fixture: ComponentFixture<PagesPageListPageTabsLayoutExampleComponent>;
    helpController: SkyHelpTestingController;
  }> {
    const fixture = TestBed.createComponent(PagesPageListPageTabsLayoutExampleComponent);

    const loader = TestbedHarnessEnvironment.documentRootLoader(fixture);
    const pageHarness = await loader.getHarness(SkyPageHarness);
    const helpController = TestBed.inject(SkyHelpTestingController);

    return { pageHarness, fixture, helpController };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [PagesPageListPageTabsLayoutExampleComponent, SkyHelpTestingModule],
      providers: [provideRouter([]), provideSkyAgGridTesting()],
    });
  });

  it('should have a tabs layout', async () => {
    const { pageHarness } = await setupTest();

    await expectAsync(pageHarness.getLayout()).toBeResolvedTo('tabs');
  });

  it('should have the correct page header text', async () => {
    const { pageHarness } = await setupTest();

    const pageHeaderHarness = await pageHarness.getPageHeader();

    await expectAsync(pageHeaderHarness.getPageTitle()).toBeResolvedTo('Contacts');
  });

  it('should have the correct help key', async () => {
    const { helpController } = await setupTest();

    helpController.expectCurrentHelpKey('example-help');
  });
});
```

#### list-page-contacts-grid.component.html

```html
<sky-data-manager>
  <div class="sky-theme-margin-bottom-xs">
    <sky-data-manager-toolbar>
      <sky-data-manager-toolbar-primary-item>
        <sky-button ariaLabel="New contact" iconName="add" labelText="New" />
      </sky-data-manager-toolbar-primary-item>
      <sky-list-summary>
        <sky-list-summary-item labelText="Contacts" [value]="contacts.length" />
      </sky-list-summary>
    </sky-data-manager-toolbar>
  </div>
  <sky-data-view skyAgGridDataManagerAdapter viewId="gridView">
    <sky-ag-grid-wrapper>
      <ag-grid-angular [gridOptions]="gridOptions" [rowData]="contacts" />
    </sky-ag-grid-wrapper>
  </sky-data-view>
</sky-data-manager>
```

#### list-page-contacts-grid.component.ts

```typescript
import { ChangeDetectionStrategy, Component, Input, OnInit, inject } from '@angular/core';
import { SkyAgGridModule, SkyAgGridService } from '@skyux/ag-grid';
import {
  SkyDataManagerModule,
  SkyDataManagerService,
  SkyDataManagerState,
  SkyDataViewConfig,
} from '@skyux/data-manager';
import { SkyButton } from '@skyux/forms';
import { SkyListSummaryModule } from '@skyux/lists';

import { AgGridAngular } from 'ag-grid-angular';
import { AllCommunityModule, ColDef, GridOptions, ModuleRegistry } from 'ag-grid-community';

import { ContactContextMenuComponent } from './contact-context-menu.component';
import { ContactLinkCellRendererComponent } from './contact-link-cell-renderer.component';

ModuleRegistry.registerModules([AllCommunityModule]);

interface Contact {
  name: string;
  organization: string;
  emailAddress: string;
}

@Component({
  selector: 'app-list-page-contacts-grid',
  templateUrl: './list-page-contacts-grid.component.html',
  providers: [SkyDataManagerService],
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [AgGridAngular, SkyAgGridModule, SkyButton, SkyDataManagerModule, SkyListSummaryModule],
})
export class ListPageContactsGridComponent implements OnInit {
  @Input()
  public contacts: Contact[] = [];

  protected gridOptions: GridOptions;

  #dataManagerService = inject(SkyDataManagerService);
  #agGridSvc = inject(SkyAgGridService);

  #columnDefs: ColDef[] = [
    {
      colId: 'contextMenu',
      headerName: '',
      sortable: false,
      cellRenderer: ContactContextMenuComponent,
      maxWidth: 55,
    },
    {
      colId: 'name',
      field: 'name',
      headerName: 'Name',
      width: 150,
      cellRenderer: ContactLinkCellRendererComponent,
    },
    {
      colId: 'organization',
      field: 'organization',
      headerName: 'Organization',
    },
    {
      colId: 'emailAddress',
      field: 'emailAddress',
      headerName: 'Email Address',
    },
  ];

  #viewConfig: SkyDataViewConfig = {
    id: 'gridView',
    name: 'Grid View',
    searchEnabled: true,
    columnPickerEnabled: true,
    columnOptions: [
      { id: 'contextMenu', label: 'Context menu', alwaysDisplayed: true },
      { id: 'name', label: 'Name' },
      { id: 'organization', label: 'Organization' },
      { id: 'emailAddress', label: 'Email Address' },
    ],
  };

  constructor() {
    this.gridOptions = this.#agGridSvc.getGridOptions({
      gridOptions: {
        columnDefs: this.#columnDefs,
      },
    });
  }

  public ngOnInit(): void {
    this.#dataManagerService.initDataManager({
      activeViewId: 'gridView',
      dataManagerConfig: {},
      defaultDataState: new SkyDataManagerState({
        views: [
          {
            viewId: 'gridView',
            displayedColumnIds: ['contextMenu', 'name', 'organization', 'emailAddress'],
          },
        ],
      }),
    });

    this.#dataManagerService.initDataView(this.#viewConfig);
  }
}
```

#### list-page-content.component.html

```html
<sky-tabset [(active)]="activeTabIndex">
  <sky-tab tabHeading="My contacts" layout="list">
    @if (activeTabIndex === 0) {
    <app-list-page-contacts-grid [contacts]="myContacts" />
    }
  </sky-tab>
  <sky-tab tabHeading="All contacts" layout="list">
    @if (activeTabIndex === 1) {
    <app-list-page-contacts-grid [contacts]="allContacts" />
    }
  </sky-tab>
</sky-tabset>
```

#### list-page-content.component.ts

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyTabIndex, SkyTabsModule } from '@skyux/tabs';

import { Contact } from './contact';
import { ListPageContactsGridComponent } from './list-page-contacts-grid.component';

@Component({
  selector: 'app-list-page-content',
  templateUrl: './list-page-content.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [ListPageContactsGridComponent, SkyTabsModule],
})
export class ListPageContentComponent {
  protected activeTabIndex: SkyTabIndex = 0;

  protected myContacts: Contact[] = [
    {
      name: 'Wonda Lumpkin',
      organization: 'Riverfront College of the Arts',
      emailAddress: 'wlumpkin@yahoo.com',
    },
    {
      name: 'Eliza Vanhorn',
      organization: 'Summit School of the Arts',
      emailAddress: 'evanhorn@outlook.com',
    },
    {
      name: 'Ed Sipes',
      organization: 'Reflections Middle School',
      emailAddress: 'esipes@yahoo.com',
    },
    {
      name: 'Elwood Farris',
      organization: 'Sandy Lagoon College',
      emailAddress: 'elfarris@gmail.com',
    },
    {
      name: 'Cristen Sizemore',
      organization: 'Grafton Vision Health',
      emailAddress: 'cristen.sizemore@aol.com',
    },
    {
      name: 'Latrice Ashmore',
      organization: 'Food Bank of Rapid City',
      emailAddress: 'lashmore@gmail.com',
    },
  ];

  protected allContacts = [
    ...this.myContacts,
    {
      name: 'Kanesha Hutto',
      organization: 'Los Angeles College of the Arts',
      emailAddress: 'khutto@yahoo.com',
    },
    {
      name: 'Kristeen Lunsford',
      organization: 'Food Bank of Los Angeles',
      emailAddress: 'kristeen.lunsford@yahoo.com',
    },
    {
      name: 'Barbara Durr',
      organization: 'Riverfront Middle School',
      emailAddress: 'bdurr@gmail.com',
    },
    {
      name: 'Ilene Woo',
      organization: 'Rapid City High School',
      emailAddress: 'ilene.woo@aol.com',
    },
    {
      name: 'Darcel Lenz',
      organization: 'Riverfront College of the Arts',
      emailAddress: 'dlenz@yahoo.com',
    },
  ];
}
```

### Record page with blocks layout using box components

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyPageModule } from '@skyux/pages';

import { RecordPageContentComponent } from './record-page-content.component';

/**
 * @title Record page with blocks layout using box components
 * @docsDemoHidden
 */
@Component({
  selector: 'app-pages-page-record-page-blocks-layout-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [RecordPageContentComponent, SkyPageModule],
})
export class PagesPageRecordPageBlocksLayoutExampleComponent {}
```

#### example.component.html

```html
<sky-page layout="blocks" helpKey="example-help">
  <sky-page-header pageTitle="$500 pledge">
    <sky-page-header-details><a href="#">Solomon Hurley</a></sky-page-header-details>
  </sky-page-header>
  <sky-page-content>
    <app-record-page-content />
  </sky-page-content>
</sky-page>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { SkyHelpTestingController, SkyHelpTestingModule } from '@skyux/core/testing';
import { SkyPageHarness } from '@skyux/pages/testing';

import { PagesPageRecordPageBlocksLayoutExampleComponent } from './example.component';

describe('Record page blocks layout example', () => {
  async function setupTest(): Promise<{
    pageHarness: SkyPageHarness;
    fixture: ComponentFixture<PagesPageRecordPageBlocksLayoutExampleComponent>;
    helpController: SkyHelpTestingController;
  }> {
    const fixture = TestBed.createComponent(PagesPageRecordPageBlocksLayoutExampleComponent);

    const loader = TestbedHarnessEnvironment.documentRootLoader(fixture);
    const pageHarness = await loader.getHarness(SkyPageHarness);
    const helpController = TestBed.inject(SkyHelpTestingController);

    return { pageHarness, fixture, helpController };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [PagesPageRecordPageBlocksLayoutExampleComponent, SkyHelpTestingModule],
      providers: [provideRouter([])],
    });
  });

  it('should have a blocks layout', async () => {
    const { pageHarness, fixture } = await setupTest();

    fixture.detectChanges();

    await expectAsync(pageHarness.getLayout()).toBeResolvedTo('blocks');
  });

  it('should have the correct page header text', async () => {
    const { pageHarness } = await setupTest();

    const pageHeaderHarness = await pageHarness.getPageHeader();

    await expectAsync(pageHeaderHarness.getPageTitle()).toBeResolvedTo('$500 pledge');
  });

  it('should have the correct help key', async () => {
    const { helpController } = await setupTest();

    helpController.expectCurrentHelpKey('example-help');
  });
});
```

#### record-page-content.component.html

```html
<sky-fluid-grid gutterSize="medium">
  <sky-row>
    <sky-column [screenMedium]="4" [screenSmall]="12">
      <sky-box class="sky-theme-margin-bottom-xl" headingText="Details">
        <sky-box-controls>
          <sky-button buttonStyle="icon-borderless" iconName="edit" labelHidden labelText="Edit button for details" />
        </sky-box-controls>
        <sky-box-content>
          <sky-description-list mode="vertical">
            @for (recordDetail of recordDetails; track recordDetail.detail) {
            <sky-description-list-content>
              <sky-description-list-term> {{ recordDetail.detail }} </sky-description-list-term>
              <sky-description-list-description> {{ recordDetail.info }} </sky-description-list-description>
            </sky-description-list-content>
            }
          </sky-description-list>
        </sky-box-content>
      </sky-box>
    </sky-column>
    <sky-column [screenMedium]="4" [screenSmall]="12">
      <sky-box class="sky-theme-margin-bottom-xl" headingText="Payments">
        <sky-box-content>
          <div class="box-2-content">
            <div class="box-2-actuals">
              <h3 class="sky-theme-font-heading-4">Actuals</h3>
              @for ( actual of actualPayments; track actual.category; let i = $index ) {
              <sky-key-info
                [ngClass]="{
                    'sky-margin-stacked-lg': i < actualPayments.length - 1
                  }"
              >
                <sky-key-info-value class="sky-theme-font-display-3"> {{ actual.value }} </sky-key-info-value>
                <sky-key-info-label>{{ actual.category }}</sky-key-info-label>
              </sky-key-info>
              }
            </div>
            <div class="box-2-projected">
              <h3 class="sky-theme-font-heading-4">Projected</h3>
              @for ( projected of projectedPayments; track projected; let i = $index ) {
              <sky-key-info
                [ngClass]="{
                    'sky-margin-stacked-lg': i < projectedPayments.length - 1
                  }"
              >
                <sky-key-info-value class="sky-theme-font-display-3"> {{ projected.value }} </sky-key-info-value>
                <sky-key-info-label> {{ projected.category }} </sky-key-info-label>
              </sky-key-info>
              }
            </div>
          </div>
        </sky-box-content>
      </sky-box>
    </sky-column>
    <sky-column [screenMedium]="4" [screenSmall]="12">
      <sky-box headingText="Recent activity">
        <sky-box-content>
          <sky-repeater>
            @for (activity of recentActivity; track activity.date) {
            <sky-repeater-item>
              <sky-repeater-item-content>
                <div class="sky-theme-margin-bottom-xs">{{ activity.activity }}</div>
                <div class="sky-theme-font-body-deemphasized-m">{{ activity.date }}</div>
              </sky-repeater-item-content>
            </sky-repeater-item>
            }
          </sky-repeater>
        </sky-box-content>
      </sky-box>
    </sky-column>
  </sky-row>
</sky-fluid-grid>
```

#### record-page-content.component.scss

```css
.box-2-content {
  display: flex;

  div {
    display: flex;
    flex-direction: column;
    flex-grow: 1;
  }

  .box-2-actuals {
    margin-right: 60px;
  }
}
```

#### record-page-content.component.ts

```typescript
import { CommonModule } from '@angular/common';
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyButton } from '@skyux/forms';
import { SkyKeyInfoModule } from '@skyux/indicators';
import { SkyBoxModule, SkyDescriptionListModule, SkyFluidGridModule } from '@skyux/layout';
import { SkyRepeaterModule } from '@skyux/lists';

@Component({
  selector: 'app-record-page-content',
  templateUrl: './record-page-content.component.html',
  styleUrls: ['./record-page-content.component.scss'],
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [
    CommonModule,
    SkyBoxModule,
    SkyButton,
    SkyDescriptionListModule,
    SkyFluidGridModule,
    SkyKeyInfoModule,
    SkyRepeaterModule,
  ],
})
export class RecordPageContentComponent {
  protected recordDetails = [
    {
      detail: 'Designation',
      info: 'General operating',
    },
    {
      detail: 'Source',
      info: 'Online donation form',
    },
    {
      detail: 'Status',
      info: 'Active',
    },
    {
      detail: 'Due date',
      info: '12/12/2023',
    },
    {
      detail: 'Create date',
      info: '01/05/2023',
    },
    {
      detail: 'Frequency',
      info: 'Quarterly',
    },
  ];

  protected actualPayments = [
    {
      category: 'Amount',
      value: '$845.00',
    },
    {
      category: 'Assigned',
      value: '$800.00',
    },
    {
      category: 'Applied',
      value: '$800.00',
    },
    {
      category: 'Payments',
      value: 25,
    },
  ];

  protected projectedPayments = [
    {
      category: 'Amount',
      value: '$0',
    },
    {
      category: 'Line items',
      value: 0,
    },
  ];

  protected recentActivity = [
    {
      activity: '$250.00 payment processed successfully.',
      date: '07/01/2023 12:02 am',
    },
    {
      activity: '$150.00 payment processed successfully.',
      date: '06/15/2023 12:02 am',
    },
    {
      activity: '$250.00 payment processed successfully.',
      date: '04/01/2023 12:02 am',
    },
  ];
}
```

### Record page with tabs layout using data manager

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyAvatarModule } from '@skyux/avatar';
import { SkyButton } from '@skyux/forms';
import { SkyAlertModule, SkyLabelModule } from '@skyux/indicators';
import { SkyPageModule } from '@skyux/pages';

import { RecordPageContentComponent } from './record-page-content.component';

/**
 * @title Record page with tabs layout using data manager
 * @docsDemoHidden
 */
@Component({
  selector: 'app-pages-page-record-page-tabs-layout-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [RecordPageContentComponent, SkyAlertModule, SkyAvatarModule, SkyButton, SkyLabelModule, SkyPageModule],
})
export class PagesPageRecordPageTabsLayoutExampleComponent {}
```

#### attachment-link-cell-renderer.component.ts

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';

import { ICellRendererAngularComp } from 'ag-grid-angular';
import { ICellRendererParams } from 'ag-grid-community';

import { Attachment } from './attachment';

/**
 * Cell renderer for attachment name links.
 */
@Component({
  selector: 'app-attachment-link-cell-renderer',
  template: `<a href="/" [attr.aria-label]="'View attachment details for ' + value">{{ value }}</a>`,
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class AttachmentLinkCellRendererComponent implements ICellRendererAngularComp {
  protected value = '';

  public agInit(params: ICellRendererParams<Attachment, string>): void {
    this.value = params.value || '';
  }

  public refresh(params: ICellRendererParams<Attachment, string>): boolean {
    this.value = params.value || '';
    return true;
  }
}
```

#### attachment.ts

```typescript
export interface Attachment {
  name: string;
  description: string;
  size: string;
  dateAdded: string;
}
```

#### attachments-grid-context-menu.component.html

```html
<sky-dropdown buttonType="context-menu" [label]="'context menu for ' + attachmentName">
  <sky-dropdown-menu>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="'Edit ' + attachmentName">Edit</button>
    </sky-dropdown-item>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="'Delete ' + attachmentName">Delete</button>
    </sky-dropdown-item>
  </sky-dropdown-menu>
</sky-dropdown>
```

#### attachments-grid-context-menu.component.ts

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyDropdownModule } from '@skyux/popovers';

import { ICellRendererAngularComp } from 'ag-grid-angular';
import { ICellRendererParams } from 'ag-grid-community';

import { Attachment } from './attachment';

@Component({
  selector: 'app-attachments-grid-context-menu',
  templateUrl: './attachments-grid-context-menu.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [SkyDropdownModule],
})
export class AttachmentsGridContextMenuComponent implements ICellRendererAngularComp {
  protected attachmentName = '';

  public agInit(params: ICellRendererParams<Attachment>): void {
    this.attachmentName = params.data?.name ?? '';
  }

  public refresh(): boolean {
    return false;
  }
}
```

#### detail.ts

```typescript
export interface Detail {
  detail: string;
  info: string;
}
```

#### example.component.html

```html
<sky-page layout="tabs" helpKey="example-help">
  <sky-page-header pageTitle="Charlene Conners">
    <sky-page-header-alerts>
      <sky-alert alertType="warning" descriptionType="warning"> Missing phone number for Charlene Conners. </sky-alert>
    </sky-page-header-alerts>
    <sky-page-header-avatar>
      <sky-avatar name="Charlene Conners" />
    </sky-page-header-avatar>
    <sky-page-header-details>
      <sky-label labelType="info" descriptionType="important-info"> VIP </sky-label>
    </sky-page-header-details>
    <sky-page-header-actions>
      <sky-button labelText="Email contact" />
      <sky-button labelText="Add to my contacts" />
    </sky-page-header-actions>
  </sky-page-header>
  <sky-page-content>
    <app-record-page-content />
  </sky-page-content>
</sky-page>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { SkyHelpTestingController, SkyHelpTestingModule } from '@skyux/core/testing';
import { SkyPageHarness } from '@skyux/pages/testing';

import { provideSkyAgGridTesting } from '@skyux/ag-grid/testing';
import { PagesPageRecordPageTabsLayoutExampleComponent } from './example.component';

describe('Record page tabs layout example', () => {
  async function setupTest(): Promise<{
    pageHarness: SkyPageHarness;
    fixture: ComponentFixture<PagesPageRecordPageTabsLayoutExampleComponent>;
    helpController: SkyHelpTestingController;
  }> {
    const fixture = TestBed.createComponent(PagesPageRecordPageTabsLayoutExampleComponent);

    const loader = TestbedHarnessEnvironment.documentRootLoader(fixture);
    const pageHarness = await loader.getHarness(SkyPageHarness);
    const helpController = TestBed.inject(SkyHelpTestingController);

    return { pageHarness, fixture, helpController };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [PagesPageRecordPageTabsLayoutExampleComponent, SkyHelpTestingModule],
      providers: [provideRouter([]), provideSkyAgGridTesting()],
    });
  });

  it('should have a tabs layout', async () => {
    const { pageHarness, fixture } = await setupTest();

    fixture.detectChanges();

    await expectAsync(pageHarness.getLayout()).toBeResolvedTo('tabs');
  });

  it('should have the correct page header text', async () => {
    const { pageHarness } = await setupTest();

    const pageHeaderHarness = await pageHarness.getPageHeader();

    await expectAsync(pageHeaderHarness.getPageTitle()).toBeResolvedTo('Charlene Conners');
  });

  it('should have the correct help key', async () => {
    const { helpController } = await setupTest();

    helpController.expectCurrentHelpKey('example-help');
  });
});
```

#### record-page-attachments-tab.component.html

```html
<sky-data-manager>
  <div class="sky-theme-margin-bottom-xs">
    <sky-data-manager-toolbar>
      <sky-data-manager-toolbar-primary-item>
        <sky-button ariaLabel="New attachment" iconName="add" labelText="New" />
      </sky-data-manager-toolbar-primary-item>
    </sky-data-manager-toolbar>
  </div>
  <div class="sky-theme-margin-bottom-s">
    <sky-key-info layout="horizontal" class="sky-theme-padding-right-s sky-theme-padding-left-s">
      <sky-key-info-value class="sky-theme-font-display-4"> {{ items.length }} </sky-key-info-value>
      <sky-key-info-label> Attachments </sky-key-info-label>
    </sky-key-info>
  </div>
  <sky-data-view skyAgGridDataManagerAdapter viewId="gridView">
    <sky-ag-grid-wrapper>
      <ag-grid-angular [gridOptions]="gridOptions" [rowData]="items" />
    </sky-ag-grid-wrapper>
  </sky-data-view>
</sky-data-manager>
```

#### record-page-attachments-tab.component.ts

```typescript
import { ChangeDetectionStrategy, Component, OnInit, inject } from '@angular/core';
import { SkyAgGridModule, SkyAgGridService } from '@skyux/ag-grid';
import {
  SkyDataManagerModule,
  SkyDataManagerService,
  SkyDataManagerState,
  SkyDataViewConfig,
} from '@skyux/data-manager';
import { SkyButton } from '@skyux/forms';
import { SkyKeyInfoModule } from '@skyux/indicators';

import { AgGridAngular } from 'ag-grid-angular';
import { AllCommunityModule, ColDef, GridOptions, ModuleRegistry } from 'ag-grid-community';

import { Attachment } from './attachment';
import { AttachmentLinkCellRendererComponent } from './attachment-link-cell-renderer.component';
import { AttachmentsGridContextMenuComponent } from './attachments-grid-context-menu.component';

ModuleRegistry.registerModules([AllCommunityModule]);

@Component({
  selector: 'app-record-page-attachments-tab',
  templateUrl: './record-page-attachments-tab.component.html',
  providers: [SkyDataManagerService],
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [AgGridAngular, SkyAgGridModule, SkyButton, SkyDataManagerModule, SkyKeyInfoModule],
})
export class RecordPageAttachmentsTabComponent implements OnInit {
  protected items: Attachment[] = [
    {
      name: 'Agreement.pdf',
      description: 'Cardholder agreement',
      size: '10 KB',
      dateAdded: '01/28/2023',
    },
    {
      name: 'Appendix.pdf',
      description: 'Updated terms 2023',
      size: '25 KB',
      dateAdded: '05/05/2023',
    },
  ];
  protected gridOptions: GridOptions;

  #dataManagerService = inject(SkyDataManagerService);
  #agGridSvc = inject(SkyAgGridService);

  #columnDefs: ColDef[] = [
    {
      colId: 'contextMenu',
      headerName: '',
      sortable: false,
      cellRenderer: AttachmentsGridContextMenuComponent,
      maxWidth: 55,
    },
    {
      colId: 'name',
      field: 'name',
      headerName: 'Name',
      width: 150,
      cellRenderer: AttachmentLinkCellRendererComponent,
    },
    {
      colId: 'description',
      field: 'description',
      headerName: 'Description',
    },
    {
      colId: 'size',
      field: 'size',
      headerName: 'Size',
    },
    {
      colId: 'dateAdded',
      field: 'dateAdded',
      headerName: 'Date Added',
    },
  ];

  #viewConfig: SkyDataViewConfig = {
    id: 'gridView',
    name: 'Grid View',
    searchEnabled: true,
  };

  constructor() {
    this.gridOptions = this.#agGridSvc.getGridOptions({
      gridOptions: {
        columnDefs: this.#columnDefs,
      },
    });
  }

  public ngOnInit(): void {
    this.#dataManagerService.initDataManager({
      activeViewId: 'gridView',
      dataManagerConfig: {},
      defaultDataState: new SkyDataManagerState({
        views: [
          {
            viewId: 'gridView',
            displayedColumnIds: ['contextMenu', 'name', 'description', 'size', 'dateAdded'],
          },
        ],
      }),
    });

    this.#dataManagerService.initDataView(this.#viewConfig);
  }
}
```

#### record-page-content.component.html

```html
<sky-tabset [(active)]="activeTabIndex">
  <sky-tab tabHeading="Overview" layout="blocks">
    <app-record-page-overview-tab />
  </sky-tab>
  <sky-tab tabHeading="Notes" layout="list">
    <app-record-page-notes-tab />
  </sky-tab>
  <sky-tab tabHeading="Attachments" layout="list">
    @if (activeTabIndex === 2) {
    <app-record-page-attachments-tab />
    }
  </sky-tab>
</sky-tabset>
```

#### record-page-content.component.ts

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyTabIndex, SkyTabsModule } from '@skyux/tabs';

import { RecordPageAttachmentsTabComponent } from './record-page-attachments-tab.component';
import { RecordPageNotesTabComponent } from './record-page-notes-tab.component';
import { RecordPageOverviewTabComponent } from './record-page-overview-tab.component';

@Component({
  selector: 'app-record-page-content',
  templateUrl: './record-page-content.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [
    RecordPageAttachmentsTabComponent,
    RecordPageNotesTabComponent,
    RecordPageOverviewTabComponent,
    SkyTabsModule,
  ],
})
export class RecordPageContentComponent {
  protected activeTabIndex: SkyTabIndex = 0;
}
```

#### record-page-notes-tab.component.html

```html
<div class="sky-theme-margin-bottom-xs">
  <sky-toolbar>
    <sky-toolbar-item>
      <sky-button ariaLabel="New note" iconName="add" labelText="New" />
    </sky-toolbar-item>
    <sky-toolbar-item>
      <sky-sort [showButtonText]="true">
        <sky-sort-item>
          <span aria-label="Sort notes by date created (newest first)"> Date created (newest first) </span>
        </sky-sort-item>
        <sky-sort-item>
          <span aria-label="Sort notes by date created (oldest first)"> Date created (oldest first) </span>
        </sky-sort-item>
      </sky-sort>
    </sky-toolbar-item>
    <sky-toolbar-item>
      <sky-button ariaLabel="Export notes" iconName="document-xls" labelText="Export" />
    </sky-toolbar-item>
    <sky-toolbar-item>
      <sky-search placeholderText="Find in notes" />
    </sky-toolbar-item>
  </sky-toolbar>
</div>
<div class="sky-theme-margin-bottom-s">
  <sky-key-info layout="horizontal">
    <sky-key-info-value class="sky-theme-font-display-4"> {{ notes.length }} </sky-key-info-value>
    <sky-key-info-label> Notes </sky-key-info-label>
  </sky-key-info>
</div>
<sky-repeater>
  @for (note of notes; track note.noteNumber) {
  <sky-repeater-item>
    <sky-repeater-item-context-menu>
      <sky-dropdown
        buttonType="context-menu"
        [label]="
            'Context menu for note ' + note.noteNumber + ' from ' + note.date
          "
      >
        <sky-dropdown-menu>
          <sky-dropdown-item>
            <button
              type="button"
              [attr.aria-label]="
                  'Edit note ' + note.noteNumber + ' from ' + note.date
                "
            >
              Edit
            </button>
          </sky-dropdown-item>
          <sky-dropdown-item>
            <button
              type="button"
              [attr.aria-label]="
                  'Delete note ' + note.noteNumber + ' from ' + note.date
                "
            >
              Delete
            </button>
          </sky-dropdown-item>
        </sky-dropdown-menu>
      </sky-dropdown>
    </sky-repeater-item-context-menu>
    <sky-repeater-item-content>
      <div class="sky-theme-margin-bottom-xs">{{ note.content }}</div>
      <div class="sky-theme-font-body-deemphasized-m">{{ note.date }}</div>
    </sky-repeater-item-content>
  </sky-repeater-item>
  }
</sky-repeater>
```

#### record-page-notes-tab.component.ts

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyButton } from '@skyux/forms';
import { SkyKeyInfoModule } from '@skyux/indicators';
import { SkyToolbarModule } from '@skyux/layout';
import { SkyRepeaterModule, SkySortModule } from '@skyux/lists';
import { SkySearchModule } from '@skyux/lookup';
import { SkyDropdownModule } from '@skyux/popovers';

@Component({
  selector: 'app-record-page-notes-tab',
  templateUrl: './record-page-notes-tab.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [
    SkyButton,
    SkyDropdownModule,
    SkyKeyInfoModule,
    SkyRepeaterModule,
    SkySearchModule,
    SkySortModule,
    SkyToolbarModule,
  ],
})
export class RecordPageNotesTabComponent {
  protected notes = [
    {
      noteNumber: 1,
      content: 'Attended our gala last year and had a great time.',
      date: '11/17/2024',
    },
    {
      noteNumber: 2,
      content: 'Is a business owner and has a lot of connections in the community.',
      date: '10/11/2024',
    },
  ];
}
```

#### record-page-overview-tab.component.html

```html
<sky-fluid-grid gutterSize="medium">
  <sky-row>
    <sky-column [screenSmall]="4" [screenXSmall]="12">
      <sky-box class="sky-theme-margin-bottom-xl" headingText="Details">
        <sky-box-controls>
          <sky-button buttonStyle="icon-borderless" iconName="edit" labelHidden labelText="Edit button for details" />
        </sky-box-controls>
        <sky-box-content>
          <sky-description-list mode="vertical">
            @for (recordDetail of recordDetails; track recordDetail.detail) {
            <sky-description-list-content>
              <sky-description-list-term> {{ recordDetail.detail }} </sky-description-list-term>
              <sky-description-list-description> {{ recordDetail.info }} </sky-description-list-description>
            </sky-description-list-content>
            }
          </sky-description-list>
        </sky-box-content>
      </sky-box>
    </sky-column>
    <sky-column [screenSmall]="4" [screenXSmall]="12">
      <sky-box class="sky-theme-margin-bottom-xl" headingText="Payments">
        <sky-box-content>
          <div class="box-2-content">
            <div class="box-2-actuals">
              <h3 class="sky-theme-font-heading-4">Actuals</h3>
              @for ( actual of actualPayments; track actual.category; let i = $index ) {
              <sky-key-info
                [ngClass]="{
                    'sky-margin-stacked-lg': i < actualPayments.length - 1
                  }"
              >
                <sky-key-info-value class="sky-theme-font-display-3"> {{ actual.value }} </sky-key-info-value>
                <sky-key-info-label>{{ actual.category }}</sky-key-info-label>
              </sky-key-info>
              }
            </div>
            <div class="box-2-projected">
              <h3 class="sky-theme-font-heading-4">Projected</h3>
              @for ( projected of projectedPayments; track projected; let i = $index ) {
              <sky-key-info
                [ngClass]="{
                    'sky-margin-stacked-lg': i < projectedPayments.length - 1
                  }"
              >
                <sky-key-info-value class="sky-theme-font-display-3"> {{ projected.value }} </sky-key-info-value>
                <sky-key-info-label> {{ projected.category }} </sky-key-info-label>
              </sky-key-info>
              }
            </div>
          </div>
        </sky-box-content>
      </sky-box>
    </sky-column>
    <sky-column [screenSmall]="4" [screenXSmall]="12">
      <sky-box headingText="Recent activity">
        <sky-box-content>
          <sky-repeater>
            @for (activity of recentActivity; track activity.id) {
            <sky-repeater-item>
              <sky-repeater-item-content>
                <div class="sky-theme-margin-bottom-xs">{{ activity.activity }}</div>
                <div class="sky-theme-font-body-deemphasized-m">{{ activity.date }}</div>
              </sky-repeater-item-content>
            </sky-repeater-item>
            }
          </sky-repeater>
        </sky-box-content>
      </sky-box>
    </sky-column>
  </sky-row>
</sky-fluid-grid>
```

#### record-page-overview-tab.component.scss

```css
.box-2-content {
  display: flex;

  div {
    display: flex;
    flex-direction: column;
    flex-grow: 1;
  }

  .box-2-actuals {
    margin-right: 60px;
  }
}
```

#### record-page-overview-tab.component.ts

```typescript
import { CommonModule } from '@angular/common';
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyButton } from '@skyux/forms';
import { SkyKeyInfoModule } from '@skyux/indicators';
import { SkyBoxModule, SkyDescriptionListModule, SkyFluidGridModule } from '@skyux/layout';
import { SkyRepeaterModule } from '@skyux/lists';

import { Detail } from './detail';

@Component({
  selector: 'app-record-page-overview-tab',
  templateUrl: './record-page-overview-tab.component.html',
  styleUrls: ['./record-page-overview-tab.component.scss'],
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [
    CommonModule,
    SkyBoxModule,
    SkyButton,
    SkyDescriptionListModule,
    SkyFluidGridModule,
    SkyKeyInfoModule,
    SkyRepeaterModule,
  ],
})
export class RecordPageOverviewTabComponent {
  protected recordDetails: Detail[] = [
    {
      detail: 'Designation',
      info: 'General operating',
    },
    {
      detail: 'Source',
      info: 'Online donation form',
    },
    {
      detail: 'Status',
      info: 'Active',
    },
    {
      detail: 'Due date',
      info: '12/12/2023',
    },
    {
      detail: 'Create date',
      info: '01/05/2023',
    },
    {
      detail: 'Frequency',
      info: 'Quarterly',
    },
  ];

  protected actualPayments = [
    {
      category: 'Amount',
      value: '$845.00',
    },
    {
      category: 'Assigned',
      value: '$800.00',
    },
    {
      category: 'Applied',
      value: '$800.00',
    },
    {
      category: 'Payments',
      value: 25,
    },
  ];

  protected projectedPayments = [
    {
      category: 'Amount',
      value: '$0',
    },
    {
      category: 'Line items',
      value: 0,
    },
  ];

  protected recentActivity = [
    {
      id: 1,
      activity: '$250.00 payment processed successfully.',
      date: '07/01/2023 12:02 am',
    },
    {
      id: 2,
      activity: '$150.00 payment processed successfully.',
      date: '06/15/2023 12:02 am',
    },
    {
      id: 3,
      activity: '$250.00 payment processed successfully.',
      date: '04/01/2023 12:02 am',
    },
  ];
}
```

### Split view page with fit layout

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyButton } from '@skyux/forms';
import { SkyAlertModule } from '@skyux/indicators';
import { SkyPageModule } from '@skyux/pages';

import { SplitViewPageContentComponent } from './split-view-page-content.component';

/**
 * @title Split view page with fit layout
 * @docsDemoHidden
 */
@Component({
  selector: 'app-pages-page-split-view-page-fit-layout-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [SkyAlertModule, SkyButton, SkyPageModule, SplitViewPageContentComponent],
})
export class PagesPageSplitViewPageFitLayoutExampleComponent {}
```

#### example.component.html

```html
<sky-page layout="fit" helpKey="example-help">
  <sky-page-header
    pageTitle="Expenses to approve"
    [parentLink]="{
      label: 'Expenses',
      permalink: {
        route: {
          commands: ['/']
        }
      }
    }"
  >
    <sky-page-header-alerts>
      <sky-alert alertType="warning" descriptionType="warning">
        There are multiple expense approvals due soon.
      </sky-alert>
    </sky-page-header-alerts>
    <sky-page-header-actions>
      <sky-button labelText="Approve all" />
    </sky-page-header-actions>
  </sky-page-header>
  <sky-page-content>
    <app-split-view-page-content />
  </sky-page-content>
</sky-page>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { SkyHelpTestingController, SkyHelpTestingModule } from '@skyux/core/testing';
import { SkyPageHarness } from '@skyux/pages/testing';

import { PagesPageSplitViewPageFitLayoutExampleComponent } from './example.component';

describe('Split view page fit layout example', () => {
  async function setupTest(): Promise<{
    pageHarness: SkyPageHarness;
    fixture: ComponentFixture<PagesPageSplitViewPageFitLayoutExampleComponent>;
    helpController: SkyHelpTestingController;
  }> {
    const fixture = TestBed.createComponent(PagesPageSplitViewPageFitLayoutExampleComponent);

    const loader = TestbedHarnessEnvironment.documentRootLoader(fixture);
    const pageHarness = await loader.getHarness(SkyPageHarness);
    const helpController = TestBed.inject(SkyHelpTestingController);

    return { pageHarness, fixture, helpController };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [PagesPageSplitViewPageFitLayoutExampleComponent, SkyHelpTestingModule],
      providers: [provideRouter([])],
    });
  });

  it('should have a fit layout', async () => {
    const { pageHarness, fixture } = await setupTest();

    fixture.detectChanges();

    await expectAsync(pageHarness.getLayout()).toBeResolvedTo('fit');
  });

  it('should have the correct help key', async () => {
    const { helpController } = await setupTest();

    helpController.expectCurrentHelpKey('example-help');
  });
});
```

#### split-view-page-content.component.html

```html
<sky-split-view dock="fill" [messageStream]="splitViewStream">
  <sky-split-view-drawer [ariaLabel]="'Transaction list'" [width]="listWidth">
    <sky-repeater [activeIndex]="activeIndex">
      @for (item of items; track item.id; let i = $index) {
      <sky-repeater-item (click)="onItemClick(i)" (keyup.enter)="onItemClick(i)">
        <sky-repeater-item-content>
          {{ item.amount }} <br />
          {{ item.date }} <br />
          {{ item.vendor }}
        </sky-repeater-item-content>
      </sky-repeater-item>
      }
    </sky-repeater>
  </sky-split-view-drawer>

  <sky-split-view-workspace ariaLabel="Transaction form">
    <sky-split-view-workspace-content class="sky-theme-padding-inset-balanced-xl">
      <form [formGroup]="splitViewDemoForm" (ngSubmit)="onApprove()">
        <sky-description-list class="sky-theme-margin-bottom-xl">
          <sky-description-list-content>
            <sky-description-list-term> Receipt amount </sky-description-list-term>
            <sky-description-list-description> {{ activeRecord.amount }} </sky-description-list-description>
          </sky-description-list-content>
          <sky-description-list-content>
            <sky-description-list-term> Date </sky-description-list-term>
            <sky-description-list-description> {{ activeRecord.date }} </sky-description-list-description>
          </sky-description-list-content>
          <sky-description-list-content>
            <sky-description-list-term> Vendor </sky-description-list-term>
            <sky-description-list-description> {{ activeRecord.vendor }} </sky-description-list-description>
          </sky-description-list-content>
          <sky-description-list-content>
            <sky-description-list-term> Receipt image </sky-description-list-term>
            <sky-description-list-description> {{ activeRecord.receiptImage }} </sky-description-list-description>
          </sky-description-list-content>
        </sky-description-list>
        <div>
          <sky-input-box stacked="true" labelText="Approved amount">
            <input formControlName="approvedAmount" name="approvedAmount" type="text" />
          </sky-input-box>
        </div>

        <div>
          <sky-input-box stacked="true" labelText="Comments">
            <textarea formControlName="comments" name="comments"></textarea>
          </sky-input-box>
        </div>
      </form>
    </sky-split-view-workspace-content>
    <sky-split-view-workspace-footer>
      <sky-summary-action-bar>
        <sky-summary-action-bar-actions>
          <sky-summary-action-bar-primary-action (actionClick)="onApprove()">
            Approve expense
          </sky-summary-action-bar-primary-action>
          <sky-summary-action-bar-secondary-actions>
            <sky-summary-action-bar-secondary-action (actionClick)="onDeny()">
              Deny expense
            </sky-summary-action-bar-secondary-action>
          </sky-summary-action-bar-secondary-actions>
        </sky-summary-action-bar-actions>
      </sky-summary-action-bar>
    </sky-split-view-workspace-footer>
  </sky-split-view-workspace>
</sky-split-view>
```

#### split-view-page-content.component.ts

```typescript
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { FormBuilder, FormsModule, ReactiveFormsModule } from '@angular/forms';
import { SkySummaryActionBarModule } from '@skyux/action-bars';
import { SkyInputBoxModule } from '@skyux/forms';
import { SkyDescriptionListModule } from '@skyux/layout';
import { SkyRepeaterModule } from '@skyux/lists';
import { SkyConfirmService, SkyConfirmType } from '@skyux/modals';
import { SkySplitViewMessage, SkySplitViewMessageType, SkySplitViewModule } from '@skyux/split-view';

import { Subject } from 'rxjs';

interface WorkspaceItem {
  id: number;
  amount: number;
  date: string;
  vendor: string;
  receiptImage: string;
  approvedAmount: number;
  comments: string;
}

@Component({
  selector: 'app-split-view-page-content',
  templateUrl: './split-view-page-content.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [
    FormsModule,
    ReactiveFormsModule,
    SkyDescriptionListModule,
    SkyInputBoxModule,
    SkyRepeaterModule,
    SkySplitViewModule,
    SkySummaryActionBarModule,
  ],
})
export class SplitViewPageContentComponent {
  protected set activeIndex(value: number) {
    this.#_activeIndex = value;
    this.activeRecord = this.items[this.#_activeIndex];
    this.#loadFormGroup(this.activeRecord);
  }

  protected get activeIndex(): number {
    return this.#_activeIndex;
  }

  protected items: WorkspaceItem[] = [
    {
      id: 1,
      amount: 73.19,
      date: '5/13/2020',
      vendor: 'amazon.com',
      receiptImage: 'amzn-office-supply-order-5-13-19.png',
      approvedAmount: 73.19,
      comments: '',
    },
    {
      id: 2,
      amount: 214.12,
      date: '5/14/2020',
      vendor: 'Office Max',
      receiptImage: 'office-max-order.png',
      approvedAmount: 214.12,
      comments: '',
    },
    {
      id: 3,
      amount: 29.99,
      date: '5/14/2020',
      vendor: 'amazon.com',
      receiptImage: 'amzn-office-supply-order-5-14-19.png',
      approvedAmount: 29.99,
      comments: '',
    },
    {
      id: 4,
      amount: 1500,
      date: '5/15/2020',
      vendor: 'Fresh Catering, LLC',
      receiptImage: 'fresh-catering-llc-order.png',
      approvedAmount: 1500,
      comments: '',
    },
    {
      id: 5,
      amount: 456.24,
      date: '5/16/2020',
      vendor: 'Wish',
      receiptImage: 'wish-delivery-order.png',
      approvedAmount: 456.24,
      comments: '',
    },
    {
      id: 6,
      amount: 62.37,
      date: '5/16/2020',
      vendor: 'Staples',
      receiptImage: 'staples-paper-bulk-order.png',
      approvedAmount: 62.37,
      comments: '',
    },
    {
      id: 7,
      amount: 51.84,
      date: '5/17/2020',
      vendor: 'amazon.com',
      receiptImage: 'amzn-office-supply-order-5-17-19.png',
      approvedAmount: 51.84,
      comments: '',
    },
    {
      id: 8,
      amount: 92.55,
      date: '5/18/2020',
      vendor: 'Home Depot',
      receiptImage: 'home-depot-order.png',
      approvedAmount: 0.0,
      comments: '',
    },
    {
      id: 9,
      amount: 38.29,
      date: '5/18/2020',
      vendor: 'Papa Johns',
      receiptImage: 'papa-johns-order.png',
      approvedAmount: 38.29,
      comments: '',
    },
  ];

  protected activeRecord = this.items[0];
  protected listWidth: number | undefined;
  protected splitViewStream = new Subject<SkySplitViewMessage>();

  protected splitViewDemoForm = inject(FormBuilder).group({
    approvedAmount: [this.activeRecord.approvedAmount],
    comments: [this.activeRecord.comments],
  });

  #_activeIndex = 0;

  #confirmSvc = inject(SkyConfirmService);

  protected onItemClick(index: number): void {
    // Prevent workspace from loading new data if the current workspace form is dirty.
    if (this.splitViewDemoForm.dirty && index !== this.activeIndex) {
      this.#openConfirmModal(index);
    } else {
      this.#loadWorkspace(index);
    }
  }

  protected onApprove(): void {
    console.log('Approved clicked!');
    this.#saveForm();
  }

  protected onDeny(): void {
    console.log('Denied clicked!');
  }

  #loadFormGroup(record: WorkspaceItem): void {
    this.splitViewDemoForm.setValue({
      approvedAmount: record.approvedAmount,
      comments: record.comments,
    });
  }

  #loadWorkspace(index: number): void {
    this.activeIndex = index;
    this.#setFocusInWorkspace();
  }

  #openConfirmModal(index: number): void {
    this.#confirmSvc
      .open({
        message: 'You have unsaved work. Would you like to save it before you change records?',
        type: SkyConfirmType.Custom,
        buttons: [
          {
            action: 'yes',
            text: 'Yes',
            styleType: 'primary',
          },
          {
            action: 'discard',
            text: 'Discard changes',
            styleType: 'link',
          },
        ],
      })
      .closed.subscribe((closeArgs) => {
        if (closeArgs.action === 'yes') {
          this.#saveForm();
        }

        this.#loadWorkspace(index);
      });
  }

  #saveForm(): void {
    this.activeRecord = Object.assign(this.activeRecord, this.splitViewDemoForm.value);

    this.splitViewDemoForm.markAsPristine();
  }

  #setFocusInWorkspace(): void {
    this.splitViewStream.next({
      type: SkySplitViewMessageType.FocusWorkspace,
    });
  }
}
```

### Data manager with split view in a fit layout page.

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, OnInit, inject } from '@angular/core';
import { FormControl, FormGroup, FormsModule, ReactiveFormsModule } from '@angular/forms';
import { SkySummaryActionBarModule } from '@skyux/action-bars';
import {
  SkyDataManagerDockType,
  SkyDataManagerModule,
  SkyDataManagerService,
  SkyDataManagerState,
  SkyDataViewConfig,
} from '@skyux/data-manager';
import { SkyInputBoxModule } from '@skyux/forms';
import { SkyDescriptionListModule } from '@skyux/layout';
import { SkyRepeaterModule } from '@skyux/lists';
import { SkyConfirmService, SkyConfirmType } from '@skyux/modals';
import { SkyPageModule } from '@skyux/pages';
import { SkySplitViewMessage, SkySplitViewMessageType, SkySplitViewModule } from '@skyux/split-view';

import { Subject } from 'rxjs';

import { Record } from './record';

interface DemoForm {
  approvedAmount: FormControl<number>;
  comments: FormControl<string>;
}

/**
 * @title Data manager with split view in a fit layout page.
 * @docsDemoHidden
 */
@Component({
  selector: 'app-pages-page-split-view-data-manager-example',
  templateUrl: './example.component.html',
  imports: [
    SkyPageModule,
    SkyDataManagerModule,
    FormsModule,
    ReactiveFormsModule,
    SkyDescriptionListModule,
    SkyInputBoxModule,
    SkyRepeaterModule,
    SkySplitViewModule,
    SkySummaryActionBarModule,
  ],
  changeDetection: ChangeDetectionStrategy.Eager,
  providers: [SkyDataManagerService],
})
export class PagesPageDataManagerSplitViewFitLayoutExampleComponent implements OnInit {
  public set activeIndex(value: number) {
    this.#_activeIndex = value;
    this.activeRecord = this.items[this.#_activeIndex];
    this.#loadFormGroup(this.activeRecord);
  }

  public get activeIndex(): number {
    return this.#_activeIndex;
  }

  public items = [
    {
      id: 1,
      amount: 73.19,
      date: '5/13/2020',
      vendor: 'amazon.com',
      receiptImage: 'amzn-office-supply-order-5-13-19.png',
      approvedAmount: 73.19,
      comments: '',
    },
    {
      id: 2,
      amount: 214.12,
      date: '5/14/2020',
      vendor: 'Office Max',
      receiptImage: 'office-max-order.png',
      approvedAmount: 214.12,
      comments: '',
    },
    {
      id: 3,
      amount: 29.99,
      date: '5/14/2020',
      vendor: 'amazon.com',
      receiptImage: 'amzn-office-supply-order-5-14-19.png',
      approvedAmount: 29.99,
      comments: '',
    },
    {
      id: 4,
      amount: 1500,
      date: '5/15/2020',
      vendor: 'Fresh Catering, LLC',
      receiptImage: 'fresh-catering-llc-order.png',
      approvedAmount: 1500,
      comments: '',
    },
  ];

  public activeRecord: Record;
  public splitViewDemoForm: FormGroup<DemoForm>;
  public splitViewStream = new Subject<SkySplitViewMessage>();

  public dock: SkyDataManagerDockType = 'fill';

  #splitViewConfig: SkyDataViewConfig = {
    id: 'dataManagerView',
    name: 'Split View Data Manager View',
    sortEnabled: true,
    searchEnabled: true,
  };

  #_activeIndex = 0;

  readonly #dataManagerService = inject(SkyDataManagerService);
  readonly #confirmSvc = inject(SkyConfirmService);

  constructor() {
    // Start with the first item selected.
    this.activeIndex = 0;
    this.activeRecord = this.items[this.activeIndex];

    this.splitViewDemoForm = new FormGroup({
      approvedAmount: new FormControl(this.activeRecord.approvedAmount, {
        nonNullable: true,
      }),
      comments: new FormControl(this.activeRecord.comments, {
        nonNullable: true,
      }),
    });
  }

  public ngOnInit(): void {
    this.#dataManagerService.initDataManager({
      activeViewId: 'dataManagerView',
      dataManagerConfig: {},
      defaultDataState: new SkyDataManagerState({
        views: [
          {
            viewId: 'dataManagerView',
          },
        ],
      }),
    });
    this.#dataManagerService.initDataView(this.#splitViewConfig);
  }

  public onItemClick(index: number): void {
    // Prevent workspace from loading new data if the current workspace form is dirty.
    if (this.splitViewDemoForm.dirty && index !== this.activeIndex) {
      this.#openConfirmModal(index);
    } else {
      this.#loadWorkspace(index);
    }
  }

  public onApprove(): void {
    console.log('Approved clicked!');
    this.#saveForm();
  }

  public onDeny(): void {
    console.log('Denied clicked!');
  }

  #loadFormGroup(record: Record): void {
    this.splitViewDemoForm = new FormGroup({
      approvedAmount: new FormControl(record.approvedAmount, {
        nonNullable: true,
      }),
      comments: new FormControl(record.comments, { nonNullable: true }),
    });
  }

  #loadWorkspace(index: number): void {
    this.activeIndex = index;
    this.#setFocusInWorkspace();
  }

  #openConfirmModal(index: number): void {
    this.#confirmSvc
      .open({
        message: 'You have unsaved work. Would you like to save it before you change records?',
        type: SkyConfirmType.Custom,
        buttons: [
          {
            action: 'yes',
            text: 'Yes',
            styleType: 'primary',
          },
          {
            action: 'discard',
            text: 'Discard changes',
            styleType: 'link',
          },
        ],
      })
      .closed.subscribe((closeArgs) => {
        if (closeArgs.action.toLowerCase() === 'yes') {
          this.#saveForm();
        }

        this.#loadWorkspace(index);
      });
  }

  #saveForm(): void {
    this.activeRecord.approvedAmount = this.splitViewDemoForm.value.approvedAmount ?? 0;
    this.activeRecord.comments = this.splitViewDemoForm.value.comments ?? '';

    this.splitViewDemoForm.reset(this.splitViewDemoForm.value);
  }

  #setFocusInWorkspace(): void {
    const message: SkySplitViewMessage = {
      type: SkySplitViewMessageType.FocusWorkspace,
    };
    this.splitViewStream.next(message);
  }
}
```

#### example.component.html

```html
<sky-page layout="fit">
  <sky-page-header pageTitle="Split view with data manager" />
  <sky-page-content>
    <sky-data-manager [dock]="dock">
      <sky-data-manager-toolbar />
      <sky-data-view viewId="dataManagerView">
        <sky-split-view dock="fill" [messageStream]="splitViewStream">
          <sky-split-view-drawer [ariaLabel]="'Transaction list'">
            <sky-repeater [activeIndex]="activeIndex">
              @for (item of items; track item; let i = $index) {
              <sky-repeater-item (click)="onItemClick(i)" (keyup.enter)="onItemClick(i)">
                <sky-repeater-item-content>
                  {{ item.amount }} <br />
                  {{ item.date }} <br />
                  {{ item.vendor }}
                </sky-repeater-item-content>
              </sky-repeater-item>
              }
            </sky-repeater>
          </sky-split-view-drawer>

          <sky-split-view-workspace ariaLabel="Transaction form">
            <sky-split-view-workspace-content class="sky-theme-padding-inset-balanced-xl">
              <form [formGroup]="splitViewDemoForm" (ngSubmit)="onApprove()">
                <sky-description-list labelWidth="150px">
                  <sky-description-list-content>
                    <sky-description-list-term> Receipt amount </sky-description-list-term>
                    <sky-description-list-description> {{ activeRecord.amount }} </sky-description-list-description>
                  </sky-description-list-content>
                  <sky-description-list-content>
                    <sky-description-list-term> Date </sky-description-list-term>
                    <sky-description-list-description> {{ activeRecord.date }} </sky-description-list-description>
                  </sky-description-list-content>
                  <sky-description-list-content>
                    <sky-description-list-term> Vendor </sky-description-list-term>
                    <sky-description-list-description> {{ activeRecord.vendor }} </sky-description-list-description>
                  </sky-description-list-content>
                  <sky-description-list-content>
                    <sky-description-list-term> Receipt image </sky-description-list-term>
                    <sky-description-list-description>
                      {{ activeRecord.receiptImage }}
                    </sky-description-list-description>
                  </sky-description-list-content>
                </sky-description-list>
                <sky-input-box labelText="Approved amount" stacked="true">
                  <input formControlName="approvedAmount" type="text" />
                </sky-input-box>
                <sky-input-box labelText="Comments">
                  <textarea formControlName="comments"></textarea>
                </sky-input-box>
              </form>
            </sky-split-view-workspace-content>
            <sky-split-view-workspace-footer>
              <sky-summary-action-bar>
                <sky-summary-action-bar-actions>
                  <sky-summary-action-bar-primary-action (actionClick)="onApprove()">
                    Approve expense
                  </sky-summary-action-bar-primary-action>
                  <sky-summary-action-bar-secondary-actions>
                    <sky-summary-action-bar-secondary-action (actionClick)="onDeny()">
                      Deny expense
                    </sky-summary-action-bar-secondary-action>
                  </sky-summary-action-bar-secondary-actions>
                </sky-summary-action-bar-actions>
              </sky-summary-action-bar>
            </sky-split-view-workspace-footer>
          </sky-split-view-workspace>
        </sky-split-view>
      </sky-data-view>
    </sky-data-manager>
  </sky-page-content>
</sky-page>
```

#### example.component.spec.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyDataManagerHarness } from '@skyux/data-manager/testing';
import { SkyInputBoxHarness } from '@skyux/forms/testing';
import { SkyRepeaterHarness } from '@skyux/lists/testing';
import { SkyPageHarness } from '@skyux/pages/testing';
import { SkySplitViewHarness } from '@skyux/split-view/testing';

import { PagesPageDataManagerSplitViewFitLayoutExampleComponent } from './example.component';

describe('Data manager with split view in a fit layout page example', () => {
  async function setupTest(): Promise<{
    fixture: ComponentFixture<PagesPageDataManagerSplitViewFitLayoutExampleComponent>;
    loader: HarnessLoader;
    component: PagesPageDataManagerSplitViewFitLayoutExampleComponent;
  }> {
    await TestBed.configureTestingModule({
      imports: [PagesPageDataManagerSplitViewFitLayoutExampleComponent],
    }).compileComponents();

    const fixture = TestBed.createComponent(PagesPageDataManagerSplitViewFitLayoutExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const component = fixture.componentInstance;

    return { fixture, loader, component };
  }

  it('should create the component', async () => {
    const { fixture, component } = await setupTest();

    fixture.detectChanges();

    expect(component).toBeTruthy();
  });

  it('should have correct page layout', async () => {
    const { fixture, loader } = await setupTest();

    fixture.detectChanges();

    const pageHarness = await loader.getHarness(SkyPageHarness);
    await expectAsync(pageHarness.getLayout()).toBeResolvedTo('fit');
  });

  it('should initialize with first item selected', async () => {
    const { fixture, component } = await setupTest();

    fixture.detectChanges();

    expect(component.activeIndex).toBe(0);
    expect(component.activeRecord).toEqual(component.items[0]);
  });

  it('should set up data manager with correct configuration', async () => {
    const { fixture, loader } = await setupTest();

    fixture.detectChanges();

    const dataManagerHarness = await loader.getHarness(SkyDataManagerHarness);

    // Verify dock type is 'fill'
    await expectAsync(dataManagerHarness.getDockType()).toBeResolvedTo('fill');

    // Get the data view
    const dataView = await dataManagerHarness.getView({
      viewId: 'dataManagerView',
    });
    expect(dataView).toBeTruthy();
  });

  it('should set up split view with correct configuration', async () => {
    const { fixture, loader } = await setupTest();

    fixture.detectChanges();

    const splitViewHarness = await loader.getHarness(SkySplitViewHarness);

    // Verify dock type is 'fill'
    await expectAsync(splitViewHarness.getDockType()).toBeResolvedTo('fill');

    // Verify both drawer and workspace are visible
    await expectAsync(splitViewHarness.getDrawerIsVisible()).toBeResolvedTo(true);
    await expectAsync(splitViewHarness.getWorkspaceIsVisible()).toBeResolvedTo(true);

    // Get drawer and workspace harnesses
    const drawerHarness = await splitViewHarness.getDrawer();
    const workspaceHarness = await splitViewHarness.getWorkspace();

    // Verify aria labels
    await expectAsync(drawerHarness.getAriaLabel()).toBeResolvedTo('Transaction list');
    await expectAsync(workspaceHarness.getAriaLabel()).toBeResolvedTo('Transaction form');
  });

  it('should display repeater items in the drawer', async () => {
    const { fixture, loader, component } = await setupTest();

    fixture.detectChanges();
    await fixture.whenStable();

    const splitViewHarness = await loader.getHarness(SkySplitViewHarness);
    const drawerHarness = await splitViewHarness.getDrawer();

    // Get the repeater harness from the drawer
    const repeaterHarness = await drawerHarness.queryHarness(SkyRepeaterHarness);
    expect(repeaterHarness).toBeTruthy();

    // Verify all items are displayed
    const repeaterItems = await repeaterHarness.getRepeaterItems();
    expect(repeaterItems.length).toBe(4);

    // Verify the active index is properly set in the component (first item should be active initially)
    expect(component.activeIndex).toBe(0);
  });

  it('should display form fields in the workspace', async () => {
    const { fixture, loader, component } = await setupTest();

    fixture.detectChanges();
    await fixture.whenStable();

    const splitViewHarness = await loader.getHarness(SkySplitViewHarness);
    const workspaceHarness = await splitViewHarness.getWorkspace();
    const contentHarness = await workspaceHarness.getContent();

    // Get input box harnesses
    const inputBoxes = await contentHarness.queryHarnesses(SkyInputBoxHarness);
    expect(inputBoxes.length).toBe(2);

    // Verify the input labels
    await expectAsync(inputBoxes[0].getLabelText()).toBeResolvedTo('Approved amount');
    await expectAsync(inputBoxes[1].getLabelText()).toBeResolvedTo('Comments');

    // Verify initial values match the first item using form controls
    const approvedAmountControl = component.splitViewDemoForm.controls.approvedAmount;
    const commentsControl = component.splitViewDemoForm.controls.comments;

    expect(approvedAmountControl.value).toBe(73.19);
    expect(commentsControl.value).toBe('');
  });

  it('should switch active record when clicking repeater items', async () => {
    const { fixture, loader, component } = await setupTest();

    fixture.detectChanges();
    await fixture.whenStable();

    const splitViewHarness = await loader.getHarness(SkySplitViewHarness);
    const drawerHarness = await splitViewHarness.getDrawer();
    const repeaterHarness = await drawerHarness.queryHarness(SkyRepeaterHarness);
    const repeaterItems = await repeaterHarness.getRepeaterItems();

    // Verify initial state
    expect(component.activeIndex).toBe(0);
    expect(component.activeRecord.id).toBe(1);

    // Click on the second item (index 1)
    await repeaterItems[1].click();
    fixture.detectChanges();
    await fixture.whenStable();

    // Verify the active record changed
    expect(component.activeIndex).toBe(1);
    expect(component.activeRecord.id).toBe(2);
    expect(component.activeRecord.vendor).toBe('Office Max');

    // Verify form was updated with new record data
    const approvedAmountControl = component.splitViewDemoForm.controls.approvedAmount;
    const commentsControl = component.splitViewDemoForm.controls.comments;

    expect(approvedAmountControl.value).toBe(214.12);
    expect(commentsControl.value).toBe('');
  });

  it('should update form when editing form fields', async () => {
    const { fixture, component } = await setupTest();

    fixture.detectChanges();
    await fixture.whenStable();

    // Get form controls
    const approvedAmountControl = component.splitViewDemoForm.controls.approvedAmount;
    const commentsControl = component.splitViewDemoForm.controls.comments;

    // Verify initial values
    expect(approvedAmountControl.value).toBe(73.19);
    expect(commentsControl.value).toBe('');
    expect(component.splitViewDemoForm.dirty).toBe(false);

    // Update form values - setValue() doesn't mark form as dirty, so we need to mark it explicitly
    approvedAmountControl.setValue(100.0);
    approvedAmountControl.markAsDirty();
    commentsControl.setValue('Test comment');
    commentsControl.markAsDirty();

    fixture.detectChanges();

    // Verify form is dirty after changes
    expect(component.splitViewDemoForm.dirty).toBe(true);

    // Verify new values
    expect(approvedAmountControl.value).toBe(100.0);
    expect(commentsControl.value).toBe('Test comment');
  });
});
```

#### record.ts

```typescript
export interface Record {
  id: number;
  amount: number;
  date: string;
  vendor: string;
  receiptImage: string;
  approvedAmount: number;
  comments: string;
}
```

### Data grid with data manager in a fit layout page for large datasets

#### example.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, computed, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { SkyDataGrid, SkyDataGridColumn } from '@skyux/data-grid';
import { SkyDataManagerModule, SkyDataManagerService, SkyDataManagerState } from '@skyux/data-manager';
import { SkyPageModule } from '@skyux/pages';

import { map } from 'rxjs';

import { TRANSACTIONS } from './data';

/**
 * Docking the data grid to fill a fit layout page lets the grid render only the
 * rows in view, so it can load a large dataset at once instead of paging
 * through it. This requires the grid to be the predominant element on the page.
 * @title Data grid with data manager in a fit layout page for large datasets
 * @docsDemoHidden
 */
@Component({
  selector: 'app-pages-page-data-manager-data-grid-fit-layout-example',
  templateUrl: './example.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [SkyDataGrid, SkyDataGridColumn, SkyDataManagerModule, SkyPageModule],
  providers: [SkyDataManagerService],
})
export class PagesPageDataManagerDataGridFitLayoutExample {
  protected readonly viewId = 'gridView';

  readonly #dataManagerSvc = inject(SkyDataManagerService);
  readonly #searchText = toSignal(
    this.#dataManagerSvc.getDataStateUpdates(this.viewId).pipe(map((state) => state.searchText ?? '')),
    { initialValue: '' },
  );

  protected readonly data = computed(() => {
    const searchText = this.#searchText().toLowerCase();
    return TRANSACTIONS.filter(({ vendor, category, reference }) =>
      [vendor, category, reference].some((value) => value.toLowerCase().includes(searchText)),
    );
  });

  constructor() {
    this.#dataManagerSvc.initDataManager({
      activeViewId: this.viewId,
      dataManagerConfig: {},
      defaultDataState: new SkyDataManagerState({}),
    });

    this.#dataManagerSvc.initDataView({
      id: this.viewId,
      name: 'Grid View',
      columnPickerEnabled: true,
      searchEnabled: true,
    });
  }
}
```

#### data.ts

```typescript
const VENDORS = ['Acme Office Supply', 'Blue Ridge Catering', 'City Print Shop', 'Delta Travel', 'Evergreen Utilities'];

const CATEGORIES = ['Catering', 'Office', 'Printing', 'Travel', 'Utilities'];

export const TRANSACTIONS = Array.from({ length: 1000 }, (_, i) => ({
  id: String(i + 1),
  date: `2026-${String((i % 12) + 1).padStart(2, '0')}-${String((i % 28) + 1).padStart(2, '0')}`,
  vendor: VENDORS[i % VENDORS.length],
  category: CATEGORIES[(i * 3) % CATEGORIES.length],
  amount: ((i * 37) % 2000) + 0.99,
  reference: `TXN-${String(i + 1).padStart(5, '0')}`,
}));
```

#### example.html

```html
<sky-page layout="fit">
  <sky-page-header pageTitle="Transactions">
    <sky-page-header-details>
      All 1,000 transactions load at once. The grid fills the page and renders only the rows in view, so no paging is
      needed.
    </sky-page-header-details>
  </sky-page-header>
  <sky-page-content>
    <sky-data-manager dock="fill">
      <sky-data-manager-toolbar />
      <sky-data-view [viewId]="viewId">
        <sky-data-grid
          data-sky-id="transactions-grid"
          dock="fill"
          skyDataManagerViewController
          labelText="Transactions"
          [data]="data()"
        >
          <sky-data-grid-column dataType="date" field="date" flexWidth="1" headingText="Date" />
          <sky-data-grid-column field="vendor" flexWidth="2" headingText="Vendor" />
          <sky-data-grid-column field="category" flexWidth="1" headingText="Category" />
          <sky-data-grid-column dataType="number" field="amount" flexWidth="1" headingText="Amount" />
          <sky-data-grid-column columnHidden field="reference" flexWidth="1" headingText="Reference" />
        </sky-data-grid>
      </sky-data-view>
    </sky-data-manager>
  </sky-page-content>
</sky-page>
```

#### example.spec.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyDataGridHarness } from '@skyux/data-grid/testing';
import { SkyDataManagerHarness } from '@skyux/data-manager/testing';
import { SkyPageHarness } from '@skyux/pages/testing';

import { PagesPageDataManagerDataGridFitLayoutExample } from './example';

describe('Data grid with data manager in a fit layout page example', () => {
  async function setupTest(): Promise<{
    dataManagerHarness: SkyDataManagerHarness;
    gridHarness: SkyDataGridHarness;
    loader: HarnessLoader;
  }> {
    TestBed.configureTestingModule({
      imports: [PagesPageDataManagerDataGridFitLayoutExample],
      providers: [provideNoopSkyAnimations()],
    });

    const fixture = TestBed.createComponent(PagesPageDataManagerDataGridFitLayoutExample);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    return {
      dataManagerHarness: await loader.getHarness(SkyDataManagerHarness),
      gridHarness: await loader.getHarness(SkyDataGridHarness.with({ dataSkyId: 'transactions-grid' })),
      loader,
    };
  }

  it('should dock the data manager and grid to fill a fit layout page', async () => {
    const { dataManagerHarness, gridHarness, loader } = await setupTest();

    const pageHarness = await loader.getHarness(SkyPageHarness);

    await expectAsync(pageHarness.getLayout()).toBeResolvedTo('fit');
    await expectAsync(dataManagerHarness.getDockType()).toBeResolvedTo('fill');
    await expectAsync(gridHarness.getDockType()).toBeResolvedTo('fill');
  });

  it('should load every row without paging', async () => {
    const { gridHarness } = await setupTest();

    await expectAsync(gridHarness.isGridReady()).toBeResolvedTo(true);
    await expectAsync(gridHarness.isLoading()).toBeResolvedTo(false);
    await expectAsync(gridHarness.getDisplayedRowCount()).toBeResolvedTo(1000);
    await expectAsync(gridHarness.getPagingOrNull()).toBeResolvedTo(null);
  });

  it('should hide the column marked columnHidden', async () => {
    const { gridHarness } = await setupTest();

    await expectAsync(gridHarness.getDisplayedColumnIds()).toBeResolvedTo(['date', 'vendor', 'category', 'amount']);
    await expectAsync(gridHarness.getDisplayedColumnHeaderNames()).toBeResolvedTo([
      'Date',
      'Vendor',
      'Category',
      'Amount',
    ]);
  });

  it('should show and hide columns using the column picker', async () => {
    const { dataManagerHarness, gridHarness } = await setupTest();

    const toolbarHarness = await dataManagerHarness.getToolbar();
    const columnPickerHarness = await toolbarHarness.openColumnPicker();

    await (await columnPickerHarness.getColumn({ titleText: 'Category' })).deselect();
    await (await columnPickerHarness.getColumn({ titleText: 'Reference' })).select();
    await columnPickerHarness.saveAndClose();

    await expectAsync(gridHarness.getDisplayedColumnIds()).toBeResolvedTo(['date', 'vendor', 'amount', 'reference']);
  });

  it('should filter the rows using the search', async () => {
    const { dataManagerHarness, gridHarness } = await setupTest();

    const toolbarHarness = await dataManagerHarness.getToolbar();
    const searchHarness = await toolbarHarness.getSearch();
    if (!searchHarness) {
      throw new Error('Expected the toolbar to display a search.');
    }

    await searchHarness.enterText('delta');
    await expectAsync(gridHarness.getDisplayedRowCount()).toBeResolvedTo(200);

    await searchHarness.enterText('TXN-00001');
    await expectAsync(gridHarness.getDisplayedRowCount()).toBeResolvedTo(1);

    await searchHarness.clear();
    await expectAsync(gridHarness.getDisplayedRowCount()).toBeResolvedTo(1000);
  });
});
```
