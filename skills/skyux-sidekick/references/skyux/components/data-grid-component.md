---
Title: Data grid (preview)
Reference: https://developer.blackbaud.com/skyux/components/data-grid-component
---

# Data grid (preview)

We created this new data grid component to simplify the implementation of data grids for common use cases. It is currently in [preview mode](../learn/preview.md) and isn't fully implemented or documented. We plan to finish the development of this component after the SKY UX v15 release and will then remove the component from preview mode.

The `sky-data-grid` component provides a declarative, signal-based grid for tabular data: supply a `data` array of rows and a `<sky-data-grid-column />` for each column, and the grid handles sorting, paging, multiselect, loading states, and more.

## Choosing the right data grid

For guidance on choosing the appropriate data grid for your use case, see [Grids](./grids.md).

## Usage

### Use when

Use data grids to display large amounts of data when users need to compare values between rows or scan for specific values or outliers.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/data-grid/data-grid-do-use.fad6b74d.png)

Do use data grids to help users scan data and compare values.

### Don't use when

Don't use data grids to display content that requires a complex layout. To display multiple templated columns, visual content such as graphs or images, or content that users are likely to view in small viewports such as phones, use [repeaters](./repeater.md) instead.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/data-grid/data-grid-dont-use.f169e260.png)

Don't use data grids to display visual content or other complex layouts.

## Anatomy

1

Header row

2

Row divider

3

[Data manager](./data-manager.md) toolbar (optional)

4

[Filter bar](./filter-bar.md) (optional)

5

[List summary](./list-summary.md) (optional)

6

[Data manager](./data-manager.md) multiselect toolbar (optional)

7

[Help inline button](./help-inline.md) (optional)

8

Row selection checkbox (optional)

9

[Context-menu dropdown](./dropdown.md) button (optional)

10

Selected row (optional)

11

[Pagination](./paging.md) (optional)

12

[Summary action bar](./summary-action-bar.md) (optional)

![image](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/data-grid/data-grid-anatomy.5b66888f.png)

## Options

### Filter bar

To present users with inline filter options that allow them to apply structured criteria that narrows down the list to the items they are interested in, use the [filter bar](./filter-bar.md).

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/data-grid/data-grid-filter.367e29dd.png)

### List summary

To highlight important information that users should know at a glance, including a list count, use the [list summary](./list-summary.md).

### Multiselect

To let users select multiple rows in a data grid, use a [data manager](./data-manager.md) and enable multiselect.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/data-grid/data-grid-multiselect.8ac8c329.png)

Do use multiselect to let users select multiple rows.

To let users perform actions on the multiple rows that they select in a data grid, include the [summary action bar](./summary-action-bar.md) at the bottom of the data grid's container. Only use multiselect with a summary action bar when the container is a [page](./page.md), [modal](./modal.md), [split view workspace](./split-view.md), or [flyout](./flyout.md). Don't use multiselect with a summary action bar when the data grid is in a container, such as a [tile](./tile.md) or [box](./box.md).

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/data-grid/data-grid-multiselect-actions.c90ab344.png)

Do use multiselect to let users perform actions on multiple rows.

### Help inline button

When you need to supplement a data grid column heading with additional information but don't require persistent inline help, you can place a [help inline button](./help-inline.md) beside the heading to invoke contextual user assistance.

### Context-menu dropdown

To display actions that affect individual items in the data grid, use [context-menu dropdowns](./dropdown.md).

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/data-grid/data-grid-context-menu.91ed3dcd.png)

### Sorting

Make column headers sortable. Sort by the leftmost column or the primary record column in the data grid. Always indicate a data grid's sort order.

Only include the [sort button](./sort.md) in the toolbar if the list includes other views in addition to the data grid (e.g., repeater) or it contains templated columns where users need to sort by another property in that column.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/data-grid/data-grid-double-sort.77632d7a.png)

Don't use a sort button if the list only uses data grid view and not templated columns. Rely on column headers for sorting.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/data-grid/data-grid-multiple-view-sort.b3261ef0.png)

Do use a sort button when there are other views of the data in addition to a data grid to supporting sorting in those views (without column headers).

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/data-grid/data-grid-templated-sort.06353de6.png)

Do use a sort button when there are templated columns to provide sort options for multiple properties within a single templated column (e.g., First name and last name).

### Templated items

To display composite information instead of single values, use templated columns.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/data-grid/data-grid-templated-items.98d8a20d.png)

### Top scrollbar

When you use default vertical sizing to display all rows in a data grid instead of docking the grid to its container with the `dock="fill"` input, move the horizontal scrollbar to the top of the grid with `topScrollEnabled` so that users don't need to scroll to the bottom to access it.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/data-grid/data-grid-top-scrollbar.3bd89a32.png)

## Behavior and states

### Fit

The fit determines how to place data grids within their containers. If a container is wider than the data grid, the fit stretches the data grid to fill the container.

The `columnFit` property on `sky-data-grid` controls how columns are auto-sized, where `container` prioritizes constraining the grid to fit its container and `content` sizes the grid to fit the content, scrolling if needed. Individual `sky-data-grid-column` elements can use the `flexWidth` option to set a relative size or `width` to set a fixed size. If the grid is wider than its container, it scrolls horizontally.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/data-grid/data-grid-horizontal-scroll.3e5dbeb1.png)

Data grids with many columns use horizontal scrollbars to fit in narrower containers.

### Reordering columns

To reorder columns, users can drag and drop the columns, or they can hold down the shift key and use the left and right arrow keys when the column header is focused.

### Resizing columns

To resize columns, users can select and drag, or hold down alt or option and use the left and right arrow keys when the column header is focused.

### Responsiveness

Data grids perform poorly in small viewports, such as mobile devices. Columns in fixed-width grids shrink to the point of being unreadable, and grids with horizontal scrollbars require a great deal of effort to view content. If you expect users to view content in small viewports, use [repeaters](./repeater.md) or another pattern instead.

## Accessibility

To provide a text equivalent for screen readers [to support accessibility](../learn/accessibility/README.md), set `labelText` on `sky-data-grid` to provide an accessible name for the grid, and provide `headingText` on every `sky-data-grid-column`. Screen readers announce this column header as users navigate cells. Without it, the row context is lost. To render a column without a visible header, add `headingHidden`. For example, in a column of row actions, this hides the column header in the visual layout while keeping `headingText` available to assistive technology.

## Related information

### Components

- [Data entry grid](./data-entry-grid.md)
- [Data grid (advanced)](./data-grid.md)
- [Data manager](./data-manager.md)
- [Dropdown](./dropdown.md)
- [Filter bar](./filter-bar.md)
- [Help inline button](./help-inline.md)
- [Infinite scroll](./infinite-scroll.md)
- [List summary](./list-summary.md)
- [Paging](./paging.md)
- [Repeater](./repeater.md)
- [Sort](./sort.md)
- [Summary action bar](./summary-action-bar.md)

### Guidelines

- [Filter lists](../design/guidelines/filtering-lists.md)
- [Form design](../design/guidelines/form-design.md)
- [List page](../design/guidelines/page-layouts/list-page.md)
- [Page design](../design/guidelines/page-layouts/README.md)

## Installation

NPM package

`@skyux/data-grid`[View in NPM](https://www.npmjs.com/package/@skyux/data-grid) | [View in GitHub](https://github.com/blackbaud/skyux/blob/main/libs/components/data-grid/src/lib/modules/data-grid/data-grid.ts#L168)

Install with NPM

`npm install --save-exact @skyux/data-grid`

## Setup

In addition to the `@skyux/data-grid` package, you need to install the [`ag-grid-angular`](https://www.ag-grid.com/angular-grid/) and [`ag-grid-community`](https://www.npmjs.com/package/ag-grid-community) packages.

To add the SKY UX styles for AG Grid to your SPA, run `ng g @skyux/packages:add-ag-grid-styles --project _my-app_`.

## Data manager directive

If you use a data grid within a [data manager component](./data-manager.md), the `skyDataManagerViewController` directive can manage some standard interactions between the data grid and the data manager service. Add the directive to the `sky-data-grid` element to initialize properties from the data state and keep the data grid in sync with the data state. When the data grid changes, the data state is updated, and when the data state changes, the data grid responds to the changes. The directive manages:

- column visibility and order
- selected rows
- active sort state when selected by column header

Other properties of the data state, such as filters and applying the sort, still need to be implemented for each use.

## SkyDataGrid

Type: Component Preview

Selector: `sky-data-grid`

Displays tabular data in a grid using a declarative set of columns and inputs. Provide the `data` array and one `sky-data-grid-column` for each column to render.

### Inputs

#### `autoPage: InputSignalWithTransform<boolean, unknown>`

Whether the items in `data` represent the full result set used for paging. This applies only when `pageSize` is greater than zero. When `true` (the default), the grid pages through `data` on the client. When `false`, the `rowCount` input is required to size the paging controls, and `data` should be updated to the rows for the current page whenever `page` emits a new value (server-side paging).

Default: `true`

#### `autoSort: InputSignalWithTransform<boolean, unknown>`

Whether the grid sorts the data order when a column header is clicked. When `autoSort` is set to `false`, the data grid will not modify the sort order, `sort` will emit a new value, and `data` will need to be updated. Use this option when the data is returned from the server already sorted, such as sorting a "name" column using last name.

Default: `true`

#### `columnFit: InputSignal<"container" | "content">`

How the grid columns are sized. The valid options are `container`, which attempts to fit the grid to the parent's full width, and `content`, which attempts to optimize columns to display their contents and may exceed the parent's width. If the grid does not have enough columns to fill the parent's width, it always stretches to the parent's full width. This property is applied when the grid initializes; changes after initialization are not reflected.

Default: `'container'`

#### `compact: InputSignalWithTransform<boolean, unknown>`

Whether to enable a compact layout for the grid when using modern theme. Compact layout uses a smaller font size and row height to display more data in a smaller space.

Default: `false`

#### `data: InputSignal<SkyDataGridRowData[] | null | undefined>`

The data for the grid. Each item must implement `SkyDataGridRowData`, and other properties should map to a `field` of the grid columns. When `data` is `null` or `undefined`, the grid will show a loading indicator, and when `data` is an empty array, the grid will show a "no rows" message.

#### `dock: InputSignal<SkyDataGridDockType>`

How the data grid docks to the page. Use `fill` to dock the data grid to the container's size where the container is a `sky-page` component with its `layout` set to `fit`, or where the container is another element with a relative or absolute position and a fixed size. This property is applied when the grid initializes; changes after initialization are not reflected.

Default: `"none"`

#### `labelText: InputSignal<string | undefined>`

The text to read to screen readers to describe the grid. This sets the `aria-label` attribute on the grid container.

#### `loading: InputSignalWithTransform<boolean, unknown>`

Whether data is being loaded. When `loading` is true or when `data` is nullish, the grid shows a waiting overlay and is not interactive.

Default: `false`

#### `minHeight: InputSignalWithTransform<number, unknown>`

The minimum height of the grid in pixels. This property does not apply when `dock` is set to `fill`.

Default: `50`

#### `multiselect: InputSignalWithTransform<boolean, unknown>`

Whether to enable the multiselect feature to display a column of checkboxes on the left side of the grid.

Default: `false`

#### `page: ModelSignal<number>`

The current page number of the grid when `pageSize` has been set. This is two-way bindable: it updates as the user navigates pages, and you can set it to change the current page. When `autoPage` is `false`, update `data` to the rows for the new page whenever this changes.

Default: `1`

#### `pageQueryParam: InputSignal<string | undefined>`

The query parameter name that stores the current page number. When set, the grid syncs page changes to the URL for deep linking, and there should only be one grid on the page.

#### `pageSize: InputSignalWithTransform<number | undefined, unknown>`

The number of items to display per page. Setting a value greater than zero enables paging. When `autoPage` is `true` (the default), the grid pages through `data` on the client; when `autoPage` is `false`, set `rowCount` to the total number of rows and update `data` as `page` changes.

#### `rowCount: InputSignalWithTransform<number | undefined, unknown>`

The total number of rows to page through, used to calculate how many pages the paging controls display. Required when `pageSize` is greater than zero and `autoPage` is `false`; ignored when `autoPage` is `true` because the length of `data` is used instead.

#### `rowDeleteIds: ModelSignal<string[]>`

The IDs of the rows that display an inline delete confirmation. This is two-way bindable: an ID is removed when the user cancels the deletion of its row, or when its row is no longer in the grid.

Default: `[]`

#### `selectedColumnIds: ModelSignal<string[] | undefined>`

The IDs of the columns to display, in display order. Columns that are not included are hidden. An ID that does not match a column is ignored until a column with that ID is declared. This is two-way bindable: once set, it emits a new value when the user reorders columns. When `undefined`, every column displays in declaration order except those marked `columnHidden`. Displayed locked columns come first.

#### `selectedRowIds: ModelSignal<string[]>`

The set of IDs for the rows to select in a multiselect grid. Rows with IDs that are not included are de-selected in the grid. This is two-way bindable: it emits the updated set of IDs when the user changes the selection.

Default: `[]`

#### `sort: ModelSignal<SkyDataGridSort | undefined>`

The current sort applied to the grid. This is two-way bindable: it emits a new value whenever the user sorts a column, and you can set it to sort the grid programmatically. When `autoSort` is `false`, the grid emits the new value here but does not reorder the data itself, leaving it to you to update `data`.

#### `stacked: InputSignalWithTransform<boolean, unknown>`

Whether the data grid is stacked with another element below it. When specified, the appropriate vertical spacing is automatically added to the data grid. This property does not apply when `dock` is set to `fill`.

Default: `false`

#### `topScrollEnabled: InputSignalWithTransform<boolean, unknown>`

Whether to move the horizontal scrollbar to just below the header row. This property is applied when the grid initializes; changes after initialization are not reflected.

Default: `false`

### Outputs

#### `rowDeleteCancel: OutputEmitterRef<SkyDataGridRowDeleteArgs>`

Fires when the user cancels the deletion of a row.

#### `rowDeleteConfirm: OutputEmitterRef<SkyDataGridRowDeleteArgs>`

Fires when the user confirms the deletion of a row. To complete the deletion, remove the row from `data`.

## SkyDataGridColumn

Type: Component Preview

Selector: `sky-data-grid-column`

Defines a single column in a `SkyDataGrid`. Add one `sky-data-grid-column` for each column to render.

### Inputs

#### `headingText: InputSignal<string>`

Required

Text to display in the column header.

#### `columnHidden: InputSignalWithTransform<boolean, unknown>`

Whether the column is hidden. When the grid's `selectedColumnIds` is set, it determines which columns display instead. In a data manager's column picker, the column starts hidden and users can choose to display it.

Default: `false`

#### `columnId: InputSignal<string | undefined>`

The unique ID for the column. You must provide either the `columnId` or `field` property for every column, but do not provide both. Use `columnId` when the column does not map directly to a field in the data set.

#### `dataType: InputSignal<"number" | "boolean" | "text" | "date">`

The data type of the column used for sorting and rendering when a template is not provided.

Default: `'text'`

#### `description: InputSignal<string | undefined>`

The text to display beneath the column's `headingText` in a data manager's column picker.

#### `field: InputSignal<string | undefined>`

The property to retrieve cell information from an entry on the grid `data` array. You must provide either the `columnId` or `field` property for every column, but do not provide both. When a column maps directly to a property on the data, use `field`; the column's ID defaults to the `field` value.

#### `flexWidth: InputSignalWithTransform<number | undefined, unknown>`

When set, `flexWidth` takes precedence over `width` for sizing and works like [CSS flex-grow](https://developer.mozilla.org/en-US/docs/Web/CSS/flex-grow), where a column with `flexWidth="2"` is twice the width of a column with `flexWidth="1"`, and `flexWidth="0"` does not auto-expand. If `width` is also set, it acts as the column's minimum width.

#### `headingHidden: InputSignalWithTransform<boolean, unknown>`

Whether to visually hide `headingText` while keeping it available to assistive technologies. The header cell still renders, so its sorting and resizing controls remain available.

Default: `false`

#### `helpKey: InputSignal<string | undefined>`

A help key that identifies the global help content to display. When specified, a [help inline](./help-inline.md) button is added to the column header. Clicking the button invokes [global help](../learn/develop/global-help.md) as configured by the application.

#### `helpPopoverContent: InputSignal<string | TemplateRef<unknown> | undefined>`

The content of the help popover. When specified, a [help inline](./help-inline.md) button is added to the column header. The help inline button displays a [popover](./popover.md) when clicked using the specified content and optional title.

#### `helpPopoverTitle: InputSignal<string | undefined>`

The title of the help popover. This property only applies when `helpPopoverContent` is also specified.

#### `locked: InputSignalWithTransform<boolean, unknown>`

Whether the column is locked. The intent is to display locked columns first on the left side of the grid. If set to `true`, then users cannot drag the column to another position or drag other columns before it. In a data manager's column picker, a locked column always displays and is not offered as an option.

Default: `false`

#### `resizable: InputSignalWithTransform<boolean, unknown>`

Whether the column can be resized by dragging the column header border.

Default: `true`

#### `sortable: InputSignalWithTransform<boolean, unknown>`

Whether the column sorts the grid when users click the column header.

Default: `true`

#### `template: InputSignal<TemplateRef<unknown> | undefined>`

The template for a column. This can be assigned as a reference to the `template` input, or it can be assigned as an `<ng-template>` child of the `sky-data-grid-column` component. The template has access to the `value` variable, which contains the value passed to the column, and the `row` variable, which contains the entire row data.

#### `width: InputSignalWithTransform<number | undefined, unknown>`

The width of the column in pixels. Used as the column's initial width; the column can still be resized and is included when columns are sized to fit the grid's width. When `flexWidth` is also set, `width` instead acts as the column's minimum width. When no width is set, the column width is evenly distributed.

#### `wrapText: InputSignalWithTransform<boolean, unknown>`

Whether text in this column should wrap to multiple lines.

Default: `false`

## SkyDataGridDockType

Type: Type alias Preview

How a `SkyDataGrid` docks to its container.

SkyDataGridDockType - TypeScript

    type SkyDataGridDockType = "none" | "fill"

## SkyDataGridRowDeleteArgs

Type: Interface Preview

Information regarding a row whose deletion has been cancelled or confirmed.

SkyDataGridRowDeleteArgs - TypeScript

    interface SkyDataGridRowDeleteArgs {
      id: string;
    }

### Properties

#### `id: string`

The ID of the row whose deletion has been cancelled or confirmed.

## SkyDataGridSort

Type: Interface Preview

Applies a sort to a `SkyDataGrid` and reflects updates when the grid's sort changes.

SkyDataGridSort - TypeScript

    interface SkyDataGridSort {
      direction: "desc" | "asc";
      field: string;
    }

### Properties

#### `direction: "desc" | "asc"`

Direction of the sort.

#### `field: string`

The field or column ID to sort by.

SKY UX test harnesses are built upon Angular CDK component harnesses. For more information see the [Angular CDK component harness documentation](https://material.angular.io/cdk/test-harnesses/overview).

## SkyDataGridHarness

Type: Class Preview

`import { SkyDataGridHarness } from '@skyux/data-grid/testing';`

Harness for interacting with SKY UX data grid components in tests. Add `provideSkyDataGridTesting()` to the spec's providers so the harness can wait for the grid to finish rendering; without it, render-readiness waits are skipped.

### Methods

#### `clickColumnHelpInline(column: string): Promise<void>`

Clicks the help inline button in a column header.

#### Parameters

##### `column: string`

The column's `columnId`, or its `field` if no `columnId` is set.

#### Returns

`Promise<void>`

#### `clickColumnSortButton(column: string): Promise<void>`

Clicks the column header sort button and waits for the grid to re-render the sorted rows, and for a consumer's own `[(sort)]` binding to reflect the change, before resolving.

#### Parameters

##### `column: string`

The column's `columnId`, or its `field` if no `columnId` is set.

#### Returns

`Promise<void>`

#### `getColumnHelpPopoverContent(column: string): Promise<string | undefined>`

Gets the help popover content for a column header.

#### Parameters

##### `column: string`

The column's `columnId`, or its `field` if no `columnId` is set.

#### Returns

`Promise<string | undefined>`

#### `getColumnHelpPopoverTitle(column: string): Promise<string | undefined>`

Gets the help popover title for a column header.

#### Parameters

##### `column: string`

The column's `columnId`, or its `field` if no `columnId` is set.

#### Returns

`Promise<string | undefined>`

#### `getDisplayedColumnHeaderNames(): Promise<string[]>`

Retrieves the header names of the currently displayed columns.

#### Returns

`Promise<string[]>`

#### `getDisplayedColumnIds(): Promise<string[]>`

Retrieves the IDs of the currently displayed columns.

#### Returns

`Promise<string[]>`

#### `getDisplayedRowCount(): Promise<number>`

Retrieves the total number of displayed rows.

#### Returns

`Promise<number>`

#### `getDockType(): Promise<SkyDataGridDockType>`

Gets the type of dock style on the data grid.

#### Returns

`Promise<SkyDataGridDockType>`

#### `getPaging(): Promise<SkyPagingHarness>`

Gets the paging harness for the data grid. Throws if the grid is not paged.

#### Returns

`Promise<SkyPagingHarness>`

#### `getPagingOrNull(): Promise<SkyPagingHarness | null>`

Gets the paging harness for the data grid, or `null` if the grid is not paged.

#### Returns

`Promise<SkyPagingHarness | null>`

#### `getRowInlineDelete(rowId: string): Promise<SkyInlineDeleteHarness | null>`

Gets the inline delete confirmation shown for a row whose ID is in the data grid's `rowDeleteIds`, or `null` if the row is not showing one.

#### Parameters

##### `rowId: string`

The ID of the row.

#### Returns

`Promise<SkyInlineDeleteHarness | null>`

#### `getWait(): Promise<SkyWaitHarness>`

Gets the wait harness for the data grid.

#### Returns

`Promise<SkyWaitHarness>`

#### `isGridReady(): Promise<boolean>`

Checks whether the grid is ready.

#### Returns

`Promise<boolean>`

#### `isLoading(): Promise<boolean>`

Checks whether the grid is loading.

#### Returns

`Promise<boolean>`

#### `queryHarness(query: HarnessQuery<T>): Promise<T>`

Returns a child harness after the grid has finished rendering, or throws an error if the harness is not found.

#### Parameters

##### `query: HarnessQuery<T>`

#### Returns

`Promise<T>`

#### `queryHarnesses(query: HarnessQuery<T>): Promise<T[]>`

Returns all child harnesses that match after the grid has finished rendering.

#### Parameters

##### `query: HarnessQuery<T>`

#### Returns

`Promise<T[]>`

#### `queryHarnessOrNull(query: HarnessQuery<T>): Promise<T | null>`

Returns a child harness after the grid has finished rendering, or `null` if not found.

#### Parameters

##### `query: HarnessQuery<T>`

#### Returns

`Promise<T | null>`

#### `querySelector(selector: string): Promise<TestElement>`

Returns a child test element after the grid has finished rendering, or throws an error if not found.

#### Parameters

##### `selector: string`

#### Returns

`Promise<TestElement>`

#### `querySelectorAll(selector: string): Promise<TestElement[]>`

Returns all child test elements that match after the grid has finished rendering.

#### Parameters

##### `selector: string`

#### Returns

`Promise<TestElement[]>`

#### `querySelectorOrNull(selector: string): Promise<TestElement | null>`

Returns a child test element after the grid has finished rendering, or `null` if not found.

#### Parameters

##### `selector: string`

#### Returns

`Promise<TestElement | null>`

#### `SkyDataGridHarness.with(filters: SkyDataGridHarnessFilters): HarnessPredicate<SkyDataGridHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyDataGridHarness` that meets certain criteria

#### Parameters

##### `filters: SkyDataGridHarnessFilters`

#### Returns

`HarnessPredicate<SkyDataGridHarness>`

## SkyDataGridHarnessFilters

Type: Interface Preview

A set of criteria that can be used to filter a list of `SkyDataGridHarness` instances.

SkyDataGridHarnessFilters - TypeScript

    interface SkyDataGridHarnessFilters {
      dataSkyId?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## provideSkyDataGridTesting

Type: Function Preview

Configures every data grid in the test to disable AG Grid's row/column virtualization and to opt out of AG Grid's Angular test-zone detection so `SkyDataGridHarness` can reliably wait for the grid to finish rendering. Add to the spec's `TestBed.configureTestingModule` providers.

provideSkyDataGridTesting - TypeScript

    function provideSkyDataGridTesting(): Provider[]

Loading complete.

## Code Examples

### Basic data grid

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, computed, model, signal } from '@angular/core';
import { SkyDataGrid, SkyDataGridColumn, SkyDataGridRowDeleteArgs } from '@skyux/data-grid';
import { SkyBoxModule } from '@skyux/layout';
import { SkyDropdownModule } from '@skyux/popovers';

import { DATA_GRID_DEMO_DATA, DataGridDemoRow } from './data';

/**
 * @title Basic data grid
 */
@Component({
  selector: 'app-data-grid-basic-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [SkyBoxModule, SkyDataGrid, SkyDataGridColumn, SkyDropdownModule],
})
export class DataGridBasicExampleComponent {
  protected readonly gridData = signal<DataGridDemoRow[]>(DATA_GRID_DEMO_DATA);
  protected readonly rowDeleteIds = signal<string[]>([]);
  protected readonly selectedRowIds = model<string[]>([]);

  protected readonly selectedNames = computed(() => {
    const selectedRowIds = this.selectedRowIds();
    return this.gridData()
      .filter((row) => selectedRowIds.includes(row.id))
      .map((row: DataGridDemoRow) => row.name)
      .sort((a, b) => a.localeCompare(b))
      .join(', ');
  });

  public actionClicked(row: DataGridDemoRow, action: string): void {
    alert(`${action} clicked for ${row.name}`);
  }

  protected deleteRow(row: DataGridDemoRow): void {
    this.rowDeleteIds.update((ids) => [...ids, row.id]);
  }

  protected onRowDeleteConfirm(args: SkyDataGridRowDeleteArgs): void {
    // Removing the row from the data also removes its ID from `rowDeleteIds`.
    this.gridData.update((rows) => rows.filter((row) => row.id !== args.id));
  }
}
```

#### data.ts

```typescript
export interface AutocompleteOption {
  id: string;
  name: string;
}

export const DEPARTMENTS = [
  {
    id: '1',
    name: 'Marketing',
  },
  {
    id: '2',
    name: 'Sales',
  },
  {
    id: '3',
    name: 'Engineering',
  },
  {
    id: '4',
    name: 'Customer Support',
  },
];

export const JOB_TITLES: Record<string, AutocompleteOption[]> = {
  Marketing: [
    {
      id: '1',
      name: 'Social Media Coordinator',
    },
    {
      id: '2',
      name: 'Blog Manager',
    },
    {
      id: '3',
      name: 'Events Manager',
    },
  ],
  Sales: [
    {
      id: '4',
      name: 'Business Development Representative',
    },
    {
      id: '5',
      name: 'Account Executive',
    },
  ],
  Engineering: [
    {
      id: '6',
      name: 'Software Engineer',
    },
    {
      id: '7',
      name: 'Senior Software Engineer',
    },
    {
      id: '8',
      name: 'Principal Software Engineer',
    },
    {
      id: '9',
      name: 'UX Designer',
    },
    {
      id: '10',
      name: 'Product Manager',
    },
  ],
  'Customer Support': [
    {
      id: '11',
      name: 'Customer Support Representative',
    },
    {
      id: '12',
      name: 'Account Manager',
    },
    {
      id: '13',
      name: 'Customer Support Specialist',
    },
  ],
};

export interface DataGridDemoRow {
  id: string;
  selected?: boolean;
  name: string;
  age: number;
  startDate: Date;
  endDate?: Date;
  department: AutocompleteOption;
  jobTitle?: AutocompleteOption;
}

export const DATA_GRID_DEMO_DATA = [
  {
    id: '1',
    name: 'Billy Bob',
    age: 55,
    startDate: new Date('12/1/1994'),
    department: DEPARTMENTS[3],
    jobTitle: JOB_TITLES['Customer Support'][1],
  },
  {
    id: '2',
    name: 'Jane Deere',
    age: 33,
    startDate: new Date('7/15/2009'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][2],
  },
  {
    id: '3',
    name: 'John Doe',
    age: 38,
    startDate: new Date('9/1/2017'),
    endDate: new Date('9/30/2017'),
    department: DEPARTMENTS[1],
  },
  {
    id: '4',
    name: 'David Smith',
    age: 51,
    startDate: new Date('1/1/2012'),
    endDate: new Date('6/15/2018'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][4],
  },
  {
    id: '5',
    name: 'Emily Johnson',
    age: 41,
    startDate: new Date('1/15/2014'),
    department: DEPARTMENTS[0],
    jobTitle: JOB_TITLES['Marketing'][2],
  },
  {
    id: '6',
    name: 'Nicole Davidson',
    age: 22,
    startDate: new Date('11/1/2019'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][0],
  },
  {
    id: '7',
    name: 'Carl Roberts',
    age: 23,
    startDate: new Date('11/1/2019'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][3],
  },
];
```

#### example.component.html

```html
@let names = selectedNames();

<sky-box class="sky-theme-margin-bottom-l">
  <sky-box-content>
    Selected rows: {{ names }} @if (!names) {
    <em class="sky-theme-font-body-deemphasized-m">no rows selected</em>
    }
  </sky-box-content>
</sky-box>

<sky-data-grid
  data-sky-id="example-data-grid"
  multiselect
  [data]="gridData()"
  [(rowDeleteIds)]="rowDeleteIds"
  [(selectedRowIds)]="selectedRowIds"
  (rowDeleteConfirm)="onRowDeleteConfirm($event)"
>
  <sky-data-grid-column
    columnId="context"
    headingText="Context menu"
    headingHidden
    width="50"
    [resizable]="false"
    [sortable]="false"
    [template]="contextMenu"
  />
  <sky-data-grid-column field="name" headingText="Name" />
  <sky-data-grid-column
    field="age"
    headingText="Age"
    dataType="number"
    width="60"
    helpPopoverTitle="Age"
    helpPopoverContent="The team member's current age, in years."
  />
  <sky-data-grid-column field="startDate" headingText="Start date" dataType="date" helpKey="start-date-help" />
  <sky-data-grid-column field="endDate" headingText="End date" dataType="date" />
  <sky-data-grid-column field="department" headingText="Department">
    <ng-template let-row="row">{{ row.department?.name }}</ng-template>
  </sky-data-grid-column>
  <sky-data-grid-column field="jobTitle" headingText="Title">
    <ng-template let-row="row">{{ row.jobTitle?.name }}</ng-template>
  </sky-data-grid-column>
</sky-data-grid>

<ng-template #contextMenu let-row="row">
  <sky-dropdown
    buttonType="context-menu"
    [attr.data-sky-id]="'context-menu-' + row.id"
    [label]="`Context menu for ${row?.name}`"
  >
    <sky-dropdown-menu>
      <sky-dropdown-item>
        <button
          type="button"
          [attr.aria-label]="`Mark ${row?.name} inactive`"
          (click)="actionClicked(row, 'Mark inactive')"
        >
          Mark inactive
        </button>
      </sky-dropdown-item>
      <sky-dropdown-item>
        <button
          type="button"
          [attr.aria-label]="`More info for ${row?.name}`"
          (click)="actionClicked(row, 'More info')"
        >
          More info
        </button>
      </sky-dropdown-item>
      <sky-dropdown-item>
        <button type="button" [attr.aria-label]="`Delete ${row?.name}`" (click)="deleteRow(row)">Delete</button>
      </sky-dropdown-item>
    </sky-dropdown-menu>
  </sky-dropdown>
</ng-template>
```

#### example.component.spec.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyDataGridHarness, provideSkyDataGridTesting } from '@skyux/data-grid/testing';
import { SkyInlineDeleteHarness } from '@skyux/layout/testing';
import { SkyDropdownHarness, SkyDropdownMenuHarness } from '@skyux/popovers/testing';

import { DataGridBasicExampleComponent } from './example.component';

describe('Basic data grid example', () => {
  async function setupTest(): Promise<{
    fixture: ComponentFixture<DataGridBasicExampleComponent>;
    loader: HarnessLoader;
    docLoader: HarnessLoader;
  }> {
    await TestBed.configureTestingModule({
      imports: [DataGridBasicExampleComponent],
      providers: [provideSkyDataGridTesting()],
    }).compileComponents();
    const fixture = TestBed.createComponent(DataGridBasicExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const docLoader = TestbedHarnessEnvironment.documentRootLoader(fixture);
    fixture.detectChanges();

    return { fixture, loader, docLoader };
  }

  it('should create the component and show data', async () => {
    const { fixture, loader } = await setupTest();
    expect(fixture.componentInstance).toBeDefined();
    const gridHarness = await loader.getHarness(
      SkyDataGridHarness.with({
        dataSkyId: 'example-data-grid',
      }),
    );
    const waitHarness = await gridHarness.getWait();
    await expectAsync(waitHarness.isWaiting()).toBeResolvedTo(false);
    await expectAsync(gridHarness.isGridReady()).toBeResolvedTo(true);
    await expectAsync(gridHarness.getDisplayedColumnIds()).toBeResolvedTo([
      'ag-Grid-SelectionColumn',
      'context',
      'name',
      'age',
      'startDate',
      'endDate',
      'department',
      'jobTitle',
    ]);

    // Not using paging.
    await expectAsync(gridHarness.getPagingOrNull()).toBeResolvedTo(null);
    await expectAsync(gridHarness.getPaging()).toBeRejectedWithError(
      'Unable to retrieve paging. The data grid is not paged.',
    );

    await expectAsync(gridHarness.getDisplayedColumnHeaderNames()).toBeResolvedTo([
      '',
      'Context menu',
      'Name',
      'Age',
      'Start date',
      'End date',
      'Department',
      'Title',
    ]);
  });

  it('should show context menu and handle item click', async () => {
    const { loader, docLoader } = await setupTest();
    const gridHarness = await loader.getHarness(
      SkyDataGridHarness.with({
        dataSkyId: 'example-data-grid',
      }),
    );
    const menuButtonHarness = await gridHarness.queryHarness(
      SkyDropdownHarness.with({
        dataSkyId: 'context-menu-2',
      }),
    );
    await menuButtonHarness.clickDropdownButton();
    const menuHarness = await docLoader.getHarness(SkyDropdownMenuHarness);

    const moreInfoButton = await menuHarness.querySelector('button[aria-label="More info for Jane Deere"]');
    expect(moreInfoButton).toBeTruthy();
    const moreInfoActionSpy = spyOn(window, 'alert').and.stub();
    await moreInfoButton?.click();
    expect(moreInfoActionSpy).toHaveBeenCalledWith('More info clicked for Jane Deere');
  });

  describe('row delete', () => {
    async function showRowDelete(): Promise<{
      gridHarness: SkyDataGridHarness;
      inlineDeleteHarness: SkyInlineDeleteHarness;
    }> {
      const { loader } = await setupTest();
      const gridHarness = await loader.getHarness(
        SkyDataGridHarness.with({
          dataSkyId: 'example-data-grid',
        }),
      );
      await expectAsync(gridHarness.getRowInlineDelete('2')).toBeResolvedTo(null);

      const menuButtonHarness = await gridHarness.queryHarness(
        SkyDropdownHarness.with({
          dataSkyId: 'context-menu-2',
        }),
      );
      await menuButtonHarness.clickDropdownButton();
      const menuHarness = await menuButtonHarness.getDropdownMenu();
      const deleteItem = await menuHarness.getItem({ text: 'Delete' });
      await deleteItem.click();

      const inlineDeleteHarness = await gridHarness.getRowInlineDelete('2');
      if (!inlineDeleteHarness) {
        throw new Error('Expected an inline delete for row 2.');
      }

      return { gridHarness, inlineDeleteHarness };
    }

    it('should remove the row when the deletion is confirmed', async () => {
      const { gridHarness, inlineDeleteHarness } = await showRowDelete();
      await expectAsync(gridHarness.getDisplayedRowCount()).toBeResolvedTo(7);
      await expectAsync(inlineDeleteHarness.isPending()).toBeResolvedTo(false);

      await inlineDeleteHarness.clickDeleteButton();

      await expectAsync(gridHarness.getDisplayedRowCount()).toBeResolvedTo(6);
      await expectAsync(gridHarness.getRowInlineDelete('2')).toBeResolvedTo(null);
    });

    it('should keep the row when the deletion is cancelled', async () => {
      const { gridHarness, inlineDeleteHarness } = await showRowDelete();

      await inlineDeleteHarness.clickCancelButton();

      await expectAsync(gridHarness.getDisplayedRowCount()).toBeResolvedTo(7);
      await expectAsync(gridHarness.getRowInlineDelete('2')).toBeResolvedTo(null);
    });
  });
});
```

### Data grid with a data manager column picker and search

#### example.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, computed, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { SkyDataGrid, SkyDataGridColumn } from '@skyux/data-grid';
import { SkyDataManagerModule, SkyDataManagerService, SkyDataManagerState } from '@skyux/data-manager';

import { map } from 'rxjs';

import { DATA_GRID_DEMO_DATA } from './data';

/**
 * @title Data grid with a data manager column picker and search
 */
@Component({
  selector: 'app-data-grid-data-manager-example',
  templateUrl: './example.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [SkyDataGrid, SkyDataGridColumn, SkyDataManagerModule],
  providers: [SkyDataManagerService],
})
export class DataGridDataManagerExample {
  protected readonly viewId = 'gridView';

  readonly #dataManagerSvc = inject(SkyDataManagerService);
  readonly #searchText = toSignal(
    this.#dataManagerSvc.getDataStateUpdates(this.viewId).pipe(map((state) => state.searchText ?? '')),
    { initialValue: '' },
  );

  protected readonly data = computed(() => {
    const searchText = this.#searchText().toLowerCase();
    return DATA_GRID_DEMO_DATA.filter(({ name, type, color }) =>
      [name, type, color].some((value) => value.toLowerCase().includes(searchText)),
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
export const DATA_GRID_DEMO_DATA = [
  { id: '1', name: 'Apple', type: 'Pome', color: 'Red', quantity: 12 },
  { id: '2', name: 'Banana', type: 'Berry', color: 'Yellow', quantity: 8 },
  { id: '3', name: 'Cherry', type: 'Drupe', color: 'Red', quantity: 45 },
  { id: '4', name: 'Date', type: 'Drupe', color: 'Brown', quantity: 3 },
  { id: '5', name: 'Elderberry', type: 'Berry', color: 'Purple', quantity: 22 },
  { id: '6', name: 'Fig', type: 'Syconium', color: 'Purple', quantity: 17 },
  { id: '7', name: 'Grape', type: 'Berry', color: 'Green', quantity: 60 },
];
```

#### example.html

```html
<sky-data-manager>
  <sky-data-manager-toolbar />
  <sky-data-view [viewId]="viewId">
    <sky-data-grid skyDataManagerViewController labelText="Fruit" [data]="data()">
      <sky-data-grid-column field="name" flexWidth="2" headingText="Name" />
      <sky-data-grid-column
        description="The botanical classification of the fruit."
        field="type"
        flexWidth="4"
        headingText="Type"
      />
      <sky-data-grid-column field="color" flexWidth="4" headingText="Color" />
      <sky-data-grid-column columnHidden dataType="number" field="quantity" flexWidth="1" headingText="Quantity" />
    </sky-data-grid>
  </sky-data-view>
</sky-data-manager>
```

#### example.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyDataGridHarness } from '@skyux/data-grid/testing';
import { SkyDataManagerHarness } from '@skyux/data-manager/testing';

import { DataGridDataManagerExample } from './example';

describe('Data grid data manager example', () => {
  async function setupTest(): Promise<{
    dataManagerHarness: SkyDataManagerHarness;
    gridHarness: SkyDataGridHarness;
  }> {
    TestBed.configureTestingModule({
      imports: [DataGridDataManagerExample],
      providers: [provideNoopSkyAnimations()],
    });

    const fixture = TestBed.createComponent(DataGridDataManagerExample);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    return {
      dataManagerHarness: await loader.getHarness(SkyDataManagerHarness),
      gridHarness: await loader.getHarness(SkyDataGridHarness),
    };
  }

  it('should hide the column marked columnHidden', async () => {
    const { gridHarness } = await setupTest();

    await expectAsync(gridHarness.getDisplayedColumnIds()).toBeResolvedTo(['name', 'type', 'color']);
  });

  it('should show and hide columns using the column picker', async () => {
    const { dataManagerHarness, gridHarness } = await setupTest();

    const toolbarHarness = await dataManagerHarness.getToolbar();
    const columnPickerHarness = await toolbarHarness.openColumnPicker();

    await (await columnPickerHarness.getColumn({ titleText: 'Color' })).deselect();
    await (await columnPickerHarness.getColumn({ titleText: 'Quantity' })).select();
    await columnPickerHarness.saveAndClose();

    await expectAsync(gridHarness.getDisplayedColumnIds()).toBeResolvedTo(['name', 'type', 'quantity']);
  });

  it('should filter the rows using the search', async () => {
    const { dataManagerHarness, gridHarness } = await setupTest();

    const toolbarHarness = await dataManagerHarness.getToolbar();
    const searchHarness = await toolbarHarness.getSearch();
    if (!searchHarness) {
      throw new Error('Expected the toolbar to display a search.');
    }

    await expectAsync(gridHarness.getDisplayedRowCount()).toBeResolvedTo(7);

    await searchHarness.enterText('purple');
    await expectAsync(gridHarness.getDisplayedRowCount()).toBeResolvedTo(2);

    await searchHarness.enterText('DRUPE');
    await expectAsync(gridHarness.getDisplayedRowCount()).toBeResolvedTo(2);

    await searchHarness.enterText('fig');
    await expectAsync(gridHarness.getDisplayedRowCount()).toBeResolvedTo(1);

    await searchHarness.enterText('kiwi');
    await expectAsync(gridHarness.getDisplayedRowCount()).toBeResolvedTo(0);

    await searchHarness.clear();
    await expectAsync(gridHarness.getDisplayedRowCount()).toBeResolvedTo(7);
  });
});
```

### Data grid with a server-side resource data source

#### example.component.ts (primary file)

```typescript
import {
  afterNextRender,
  ChangeDetectionStrategy,
  Component,
  effect,
  inject,
  input,
  resource,
  signal,
} from '@angular/core';
import { SkyDataGrid, SkyDataGridColumn, SkyDataGridSort } from '@skyux/data-grid';
import { SkyButton } from '@skyux/forms';

import { DATA_LOADER, DemoBehavior } from './data';

/**
 * @title Data grid with a server-side resource data source
 */
@Component({
  selector: 'app-data-grid-loading-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [SkyButton, SkyDataGrid, SkyDataGridColumn],
})
export class DataGridLoadingExampleComponent {
  // Simulate network latency.
  public readonly delay = input(600);

  protected readonly pageSize = 5;
  protected readonly page = signal(1);

  protected readonly sort = signal<SkyDataGridSort | undefined>({
    field: 'name',
    direction: 'asc',
  });

  // The total number of rows available on the server, used to size the paging
  // controls. It is held in its own signal so it persists across page loads.
  protected readonly rowCount = signal(0);

  // Demonstration resource. An actual SPA might use [httpResource](https://angular.dev/api/common/http/httpResource)
  // to load remote data. The server applies the sort and returns one page at a
  // time, so `autoSort` and `autoPage` are disabled on the grid below.
  protected readonly data = resource({
    params: () => ({
      behavior: this.#behavior(),
      delay: this.delay(),
      page: this.page(),
      pageSize: this.pageSize,
      sort: this.sort(),
    }),
    loader: inject(DATA_LOADER),
  });

  readonly #behavior = signal<DemoBehavior>('data');

  constructor() {
    afterNextRender(() => {
      this.data.reload();
    });

    // Keep the paging controls in sync with the server's most recent total.
    effect(() => {
      const value = this.data.value();
      if (value) {
        this.rowCount.set(value.totalCount);
      }
    });
  }

  protected showData(): void {
    this.page.set(1);
    this.#behavior.set('data');
  }

  protected showEmpty(): void {
    this.#behavior.set('empty');
  }

  protected showLoading(): void {
    this.#behavior.set('loading');
  }
}
```

#### data.ts

```typescript
import { InjectionToken, ResourceLoader } from '@angular/core';

import { SkyDataGridSort } from '@skyux/data-grid';

export type DemoBehavior = 'data' | 'empty' | 'loading';

/**
 * An injection token that can be overridden in a test.
 */
export const DATA_LOADER = new InjectionToken('DATA_LOADER', {
  providedIn: 'root',
  factory: (): ResourceLoader<DataGridServerPage, DataGridServerParams> => {
    return async ({
      params,
      abortSignal,
    }: {
      params: DataGridServerParams;
      abortSignal: AbortSignal;
    }): Promise<DataGridServerPage> => {
      switch (params.behavior) {
        case 'data':
          await new Promise((resolve) => setTimeout(resolve, params.delay));
          return getServerPage(params);
        case 'empty':
          await new Promise((resolve) => setTimeout(resolve, params.delay));
          return { items: [], totalCount: 0 };
        case 'loading':
          return await new Promise((resolve) => {
            abortSignal.addEventListener('abort', () => {
              resolve({ items: [], totalCount: 0 });
            });
          });
        default:
          throw new Error();
      }
    };
  },
});

export interface DataGridLoadingRow {
  id: string;
  name: string;
  age: number;
  startDate: Date;
}

/**
 * Parameters available to the loader.
 */
export interface DataGridServerParams {
  behavior: DemoBehavior;
  delay: number;
  page: number;
  pageSize: number;
  sort: SkyDataGridSort | undefined;
}

/**
 * A single page of rows returned from the server, along with the total number
 * of rows available so the grid can size its paging controls.
 */
export interface DataGridServerPage {
  items: DataGridLoadingRow[];
  totalCount: number;
}

const DATA_GRID_DEMO_DATA: DataGridLoadingRow[] = [
  { id: '1', name: 'Billy Bob', age: 55, startDate: new Date('12/1/1994') },
  { id: '2', name: 'Jane Deere', age: 33, startDate: new Date('7/15/2009') },
  { id: '3', name: 'John Doe', age: 38, startDate: new Date('9/1/2017') },
  { id: '4', name: 'David Smith', age: 51, startDate: new Date('1/1/2012') },
  { id: '5', name: 'Emily Johnson', age: 41, startDate: new Date('1/15/2014') },
  {
    id: '6',
    name: 'Nicole Davidson',
    age: 22,
    startDate: new Date('11/1/2019'),
  },
  { id: '7', name: 'Carl Roberts', age: 23, startDate: new Date('11/1/2019') },
  { id: '8', name: 'Maria Garcia', age: 47, startDate: new Date('3/12/2003') },
  { id: '9', name: 'Liang Chen', age: 36, startDate: new Date('5/30/2015') },
  { id: '10', name: 'Aisha Khan', age: 29, startDate: new Date('8/4/2018') },
  { id: '11', name: 'Tom Anderson', age: 60, startDate: new Date('2/2/1989') },
  { id: '12', name: 'Sofia Rossi', age: 44, startDate: new Date('10/20/2006') },
  {
    id: '13',
    name: 'Noah Williams',
    age: 31,
    startDate: new Date('6/18/2013'),
  },
  { id: '14', name: 'Priya Patel', age: 27, startDate: new Date('4/9/2020') },
  { id: '15', name: 'Lucas Martin', age: 39, startDate: new Date('7/1/2011') },
  { id: '16', name: 'Hannah Lee', age: 34, startDate: new Date('9/22/2016') },
  { id: '17', name: 'Omar Haddad', age: 49, startDate: new Date('1/5/2001') },
  { id: '18', name: 'Grace Kim', age: 26, startDate: new Date('12/12/2021') },
  { id: '19', name: 'Ethan Brown', age: 53, startDate: new Date('3/30/1998') },
  {
    id: '20',
    name: 'Olivia Wilson',
    age: 42,
    startDate: new Date('5/14/2008'),
  },
  { id: '21', name: 'Diego Torres', age: 37, startDate: new Date('8/27/2014') },
  { id: '22', name: 'Mei Tanaka', age: 30, startDate: new Date('2/16/2017') },
  { id: '23', name: 'Samuel Owens', age: 58, startDate: new Date('11/3/1992') },
];

function compareRows(a: DataGridLoadingRow, b: DataGridLoadingRow, field: SkyDataGridSort['field']): number {
  switch (field) {
    case 'age':
      return a.age - b.age;
    case 'startDate':
      return a.startDate.getTime() - b.startDate.getTime();
    default:
      return a.name.localeCompare(b.name);
  }
}

/**
 * Simulates a server request for a single page of sorted data. A real SPA would
 * issue this request to its backend and let the server apply the sort and paging.
 */
export function getServerPage(options: {
  page: number;
  pageSize: number;
  sort: SkyDataGridSort | undefined;
}): DataGridServerPage {
  const { page, pageSize, sort } = options;
  const sorted = [...DATA_GRID_DEMO_DATA];
  if (sort) {
    sorted.sort((a, b) => compareRows(a, b, sort.field));
    if (sort.direction === 'desc') {
      sorted.reverse();
    }
  }
  const start = (page - 1) * pageSize;
  return {
    items: sorted.slice(start, start + pageSize),
    totalCount: DATA_GRID_DEMO_DATA.length,
  };
}
```

#### example.component.html

```html
<div class="sky-theme-margin-bottom-l">
  <sky-button
    class="sky-theme-margin-right-s"
    data-sky-id="show-data-button"
    labelText="Show data"
    (buttonClick)="showData()"
  />
  <sky-button
    class="sky-theme-margin-right-s"
    data-sky-id="show-empty-button"
    labelText="Show empty state"
    (buttonClick)="showEmpty()"
  />
  <sky-button
    class="sky-theme-margin-right-s"
    data-sky-id="show-loading-button"
    labelText="Show loading state"
    (buttonClick)="showLoading()"
  />
</div>

<sky-data-grid
  data-sky-id="example-data-grid"
  autoSort="false"
  autoPage="false"
  minHeight="100"
  [data]="data.value()?.items ?? []"
  [loading]="data.isLoading()"
  [pageSize]="pageSize"
  [rowCount]="rowCount()"
  [(page)]="page"
  [(sort)]="sort"
>
  <sky-data-grid-column
    field="name"
    headingText="Name"
    helpPopoverTitle="Server-side sorting and paging"
    helpPopoverContent="Each sort or page change issues a new request to the server."
  />
  <sky-data-grid-column
    field="age"
    headingText="Age"
    dataType="number"
    width="80"
    helpPopoverTitle="Age"
    helpPopoverContent="The team member's current age, in years."
  />
  <sky-data-grid-column field="startDate" headingText="Start date" dataType="date" helpKey="start-date-help" />
</sky-data-grid>
```

#### example.component.spec.ts

```typescript
import { HarnessLoader, manualChangeDetection } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideSkyDataGridTesting, SkyDataGridHarness } from '@skyux/data-grid/testing';
import { SkyButtonHarness } from '@skyux/forms/testing';

import { Provider, ResourceLoader } from '@angular/core';
import { DATA_LOADER, DataGridServerPage, DataGridServerParams } from './data';
import { DataGridLoadingExampleComponent } from './example.component';

describe('Data grid loading example', () => {
  async function setupTest(options?: {
    dataLoader?: ResourceLoader<DataGridServerPage, DataGridServerParams>;
  }): Promise<{
    fixture: ComponentFixture<DataGridLoadingExampleComponent>;
    loader: HarnessLoader;
    gridHarness: SkyDataGridHarness;
  }> {
    const providers: Provider[] = [provideSkyDataGridTesting()];
    if (options?.dataLoader) {
      providers.push({
        provide: DATA_LOADER,
        useValue: options.dataLoader,
      });
    }
    await TestBed.configureTestingModule({
      imports: [DataGridLoadingExampleComponent],
      providers,
    }).compileComponents();
    const fixture = TestBed.createComponent(DataGridLoadingExampleComponent);
    fixture.componentRef.setInput('delay', 0);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    fixture.detectChanges();
    const gridHarness = await loader.getHarness(SkyDataGridHarness.with({ dataSkyId: 'example-data-grid' }));

    return { fixture, loader, gridHarness };
  }

  async function settle(fixture: ComponentFixture<unknown>): Promise<void> {
    await fixture.whenStable();
    fixture.detectChanges();
    await new Promise((resolve) => setTimeout(resolve));
    fixture.detectChanges();
  }

  async function clickButton(
    fixture: ComponentFixture<DataGridLoadingExampleComponent>,
    loader: HarnessLoader,
    dataSkyId: string,
  ): Promise<void> {
    const button = await loader.getHarness(SkyButtonHarness.with({ dataSkyId }));
    await button.click();
    await settle(fixture);
  }

  it('should create the component and show the first page of data', async () => {
    const { fixture, gridHarness } = await setupTest();
    expect(fixture.componentInstance).toBeDefined();
    await expectAsync(gridHarness.isGridReady()).toBeResolvedTo(true);

    const wait = await gridHarness.getWait();
    await expectAsync(wait.isWaiting()).toBeResolvedTo(false);
    // The server returns one page (pageSize = 5) at a time.
    expect(await gridHarness.getDisplayedRowCount()).toBe(5);
  });

  it('should page through the server-side data', async () => {
    const { fixture, gridHarness } = await setupTest();
    const paging = await gridHarness.getPaging();
    await expectAsync(paging.getCurrentPage()).toBeResolvedTo(1);

    await paging.clickNextButton();
    await settle(fixture);

    await expectAsync(paging.getCurrentPage()).toBeResolvedTo(2);
    expect(await gridHarness.getDisplayedRowCount()).toBe(5);
  });

  it('should clear rows and hide paging for the empty state', async () => {
    const { fixture, loader, gridHarness } = await setupTest();
    await clickButton(fixture, loader, 'show-empty-button');
    expect(await gridHarness.getDisplayedRowCount()).toBe(0);
    await expectAsync(gridHarness.getPagingOrNull()).toBeResolvedTo(null);
  });

  it('should show the loading overlay for the loading state', async () => {
    const emptyPage: DataGridServerPage = { items: [], totalCount: 0 };
    // The production loader's "loading" behavior never resolves until
    // aborted, so use a spy that mirrors that: resolve immediately for
    // every behavior except "loading", which hangs forever to keep the
    // grid in a sustained loading state for the assertion below.
    const loader = jasmine.createSpy('loader').and.callFake((args: { params: DataGridServerParams }) =>
      args.params.behavior === 'loading'
        ? new Promise<DataGridServerPage>(() => {
            // never resolves: sustained loading
          })
        : Promise.resolve(emptyPage),
    );
    const { fixture, gridHarness, loader: harnessLoader } = await setupTest({ dataLoader: loader });

    // Confirm the grid's render-readiness handshake has already completed
    // before introducing a load that never resolves. The data grid also
    // renders its own render-readiness wait through `SkyWaitHarness`
    // (separate from the loading overlay under test below); settling here,
    // while the initial "data" load still resolves immediately, ensures
    // that wait has already cleared before `manualChangeDetection` disables
    // further automatic stabilization.
    await settle(fixture);
    const readyWait = await gridHarness.getWait();
    await expectAsync(readyWait.isWaiting()).toBeResolvedTo(false);

    const showLoadingButton = await harnessLoader.getHarness(
      SkyButtonHarness.with({ dataSkyId: 'show-loading-button' }),
    );

    // The "loading" behavior's resource load never resolves, so it leaves
    // an Angular `PendingTasks` entry open indefinitely. `fixture.whenStable()`
    // - used by `clickButton`/`settle`, and internally by every CDK harness
    // query via `forceStabilize()` - awaits that same pending-task signal,
    // so it would hang forever here. `manualChangeDetection()` suspends the
    // harness environment's automatic stabilization for its duration, so
    // change detection must be driven manually below.
    await manualChangeDetection(async () => {
      await showLoadingButton.click();
      fixture.detectChanges();

      // AG Grid mounts its loading overlay component outside the Angular
      // zone, so poll on a bounded, real-time basis (not zone/PendingTasks
      // stability) to give it a chance to appear.
      const deadline = Date.now() + 2000;
      while (!(await gridHarness.isLoading()) && Date.now() < deadline) {
        await new Promise((resolve) => setTimeout(resolve, 25));
        fixture.detectChanges();
      }

      await expectAsync(gridHarness.isLoading()).toBeResolvedTo(true);
    });

    expect(loader).toHaveBeenCalledWith({
      params: jasmine.objectContaining({
        behavior: 'loading',
        delay: 0,
        pageSize: 5,
        page: 1,
      }),
      abortSignal: jasmine.any(AbortSignal),
      previous: { status: 'resolved' },
    });
  });

  it('should restore rows when data is shown again', async () => {
    const { fixture, loader, gridHarness } = await setupTest();
    await clickButton(fixture, loader, 'show-empty-button');
    expect(await gridHarness.getDisplayedRowCount()).toBe(0);

    await clickButton(fixture, loader, 'show-data-button');
    expect(await gridHarness.getDisplayedRowCount()).toBe(5);
  });
});
```

### Data grid with paging using router query parameters

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { SkyDataGrid, SkyDataGridColumn } from '@skyux/data-grid';

import { DATA_GRID_DEMO_DATA } from './data';

/**
 * @title Data grid with paging using router query parameters
 */
@Component({
  selector: 'app-data-grid-paging-example',
  imports: [SkyDataGrid, SkyDataGridColumn],
  changeDetection: ChangeDetectionStrategy.OnPush,
  templateUrl: './example.component.html',
})
export class DataGridPagingExampleComponent {
  protected readonly data = DATA_GRID_DEMO_DATA;

  // For demo purposes, only use the query string if we're running the demo in its own SPA as a route and not on the documentation site.
  protected readonly pageQueryParam =
    inject(ActivatedRoute, { optional: true })?.component === DataGridPagingExampleComponent ? 'page' : '';
}
```

#### data.ts

```typescript
export interface AutocompleteOption {
  id: string;
  name: string;
}

export const DEPARTMENTS = [
  {
    id: '1',
    name: 'Marketing',
  },
  {
    id: '2',
    name: 'Sales',
  },
  {
    id: '3',
    name: 'Engineering',
  },
  {
    id: '4',
    name: 'Customer Support',
  },
];

export const JOB_TITLES: Record<string, AutocompleteOption[]> = {
  Marketing: [
    {
      id: '1',
      name: 'Social Media Coordinator',
    },
    {
      id: '2',
      name: 'Blog Manager',
    },
    {
      id: '3',
      name: 'Events Manager',
    },
  ],
  Sales: [
    {
      id: '4',
      name: 'Business Development Representative',
    },
    {
      id: '5',
      name: 'Account Executive',
    },
  ],
  Engineering: [
    {
      id: '6',
      name: 'Software Engineer',
    },
    {
      id: '7',
      name: 'Senior Software Engineer',
    },
    {
      id: '8',
      name: 'Principal Software Engineer',
    },
    {
      id: '9',
      name: 'UX Designer',
    },
    {
      id: '10',
      name: 'Product Manager',
    },
  ],
  'Customer Support': [
    {
      id: '11',
      name: 'Customer Support Representative',
    },
    {
      id: '12',
      name: 'Account Manager',
    },
    {
      id: '13',
      name: 'Customer Support Specialist',
    },
  ],
};

export const DATA_GRID_DEMO_DATA = [
  {
    id: '1',
    name: 'Billy Bob',
    age: 55,
    startDate: new Date('12/1/1994'),
    department: DEPARTMENTS[3],
    jobTitle: JOB_TITLES['Customer Support'][1],
    active: true,
  },
  {
    id: '2',
    name: 'Jane Deere',
    age: 33,
    startDate: new Date('7/15/2009'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][2],
    active: true,
  },
  {
    id: '3',
    name: 'John Doe',
    age: 38,
    startDate: new Date('9/1/2017'),
    endDate: new Date('9/30/2017'),
    department: DEPARTMENTS[1],
    active: true,
  },
  {
    id: '4',
    name: 'David Smith',
    age: 51,
    startDate: new Date('1/1/2012'),
    endDate: new Date('6/15/2018'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][4],
    active: false,
  },
  {
    id: '5',
    name: 'Emily Johnson',
    age: 41,
    startDate: new Date('1/15/2014'),
    department: DEPARTMENTS[0],
    jobTitle: JOB_TITLES['Marketing'][2],
    active: true,
  },
  {
    id: '6',
    name: 'Nicole Davidson',
    age: 22,
    startDate: new Date('11/1/2019'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][0],
    active: true,
  },
  {
    id: '7',
    name: 'Carl Roberts',
    age: 23,
    startDate: new Date('11/1/2019'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][3],
    active: true,
  },
];
```

#### example.component.html

```html
<sky-data-grid data-sky-id="example-data-grid" pageSize="5" [data]="data" [pageQueryParam]="pageQueryParam">
  <sky-data-grid-column field="name" flexWidth="3" headingText="Name" />
  <sky-data-grid-column
    field="age"
    headingText="Age"
    dataType="number"
    flexWidth="1"
    helpPopoverTitle="Age"
    helpPopoverContent="The team member's current age, in years."
  />
  <sky-data-grid-column
    field="startDate"
    headingText="Start date"
    dataType="date"
    helpKey="start-date-help"
    flexWidth="2"
  />
  <sky-data-grid-column field="endDate" headingText="End date" dataType="date" flexWidth="2" />
  <sky-data-grid-column field="department" headingText="Department" flexWidth="3">
    <ng-template let-value="value">{{ value?.name ?? '' }}</ng-template>
  </sky-data-grid-column>
  <sky-data-grid-column field="jobTitle" headingText="Job title" flexWidth="4">
    <ng-template let-value="value">{{ value?.name ?? '' }}</ng-template>
  </sky-data-grid-column>
  <sky-data-grid-column field="active" headingText="Active" dataType="boolean" flexWidth="1" />
</sky-data-grid>
```

#### example.component.spec.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { provideSkyDataGridTesting, SkyDataGridHarness } from '@skyux/data-grid/testing';

import { DataGridPagingExampleComponent } from './example.component';

describe('Data grid paging example', () => {
  async function setupTest(): Promise<{
    fixture: ComponentFixture<DataGridPagingExampleComponent>;
    loader: HarnessLoader;
  }> {
    await TestBed.configureTestingModule({
      imports: [DataGridPagingExampleComponent],
      providers: [provideRouter([]), provideSkyDataGridTesting()],
    }).compileComponents();
    const fixture = TestBed.createComponent(DataGridPagingExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    fixture.detectChanges();

    return { fixture, loader };
  }

  it('should create the component and show data', async () => {
    const { fixture, loader } = await setupTest();
    expect(fixture.componentInstance).toBeDefined();
    const gridHarness = await loader.getHarness(
      SkyDataGridHarness.with({
        dataSkyId: 'example-data-grid',
      }),
    );
    await expectAsync(gridHarness.isGridReady()).toBeResolvedTo(true);
    await expectAsync(gridHarness.getDisplayedColumnIds()).toBeResolvedTo([
      'name',
      'age',
      'startDate',
      'endDate',
      'department',
      'jobTitle',
      'active',
    ]);
    await expectAsync(gridHarness.getDisplayedColumnHeaderNames()).toBeResolvedTo([
      'Name',
      'Age',
      'Start date',
      'End date',
      'Department',
      'Job title',
      'Active',
    ]);
  });

  it('should page through the data grid', async () => {
    const { loader } = await setupTest();
    const gridHarness = await loader.getHarness(
      SkyDataGridHarness.with({
        dataSkyId: 'example-data-grid',
      }),
    );

    // Access the paging harness directly from the data grid harness.
    const pagingHarness = await gridHarness.getPaging();

    await expectAsync(pagingHarness.getCurrentPage()).toBeResolvedTo(1);

    await pagingHarness.clickNextButton();
    await expectAsync(pagingHarness.getCurrentPage()).toBeResolvedTo(2);

    await pagingHarness.clickPreviousButton();
    await expectAsync(pagingHarness.getCurrentPage()).toBeResolvedTo(1);

    await pagingHarness.clickPageButton(2);
    await expectAsync(pagingHarness.getCurrentPage()).toBeResolvedTo(2);
  });
});
```

### Data grid with two-way sort binding

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, computed, signal } from '@angular/core';
import { SkyDataGrid, SkyDataGridColumn, SkyDataGridSort } from '@skyux/data-grid';
import { SkyButton } from '@skyux/forms';
import { SkyBoxModule } from '@skyux/layout';

import { DATA_GRID_DEMO_DATA, DataGridSortingRow } from './data';

/**
 * @title Data grid with two-way sort binding
 */
@Component({
  selector: 'app-data-grid-sorting-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [SkyBoxModule, SkyButton, SkyDataGrid, SkyDataGridColumn],
})
export class DataGridSortingExampleComponent {
  protected readonly data: DataGridSortingRow[] = DATA_GRID_DEMO_DATA;

  protected readonly sort = signal<SkyDataGridSort | undefined>({
    field: 'name',
    direction: 'asc',
  });

  protected readonly sortDescription = computed(() => {
    const sort = this.sort();
    if (!sort) {
      return '(no sort applied)';
    }
    return `${sort.field} (${sort.direction === 'desc' ? 'descending' : 'ascending'})`;
  });

  protected sortByAgeDescending(): void {
    this.sort.set({ field: 'age', direction: 'desc' });
  }

  protected clearSort(): void {
    this.sort.set(undefined);
  }
}
```

#### data.ts

```typescript
export interface DataGridSortingRow {
  id: string;
  name: string;
  age: number;
  startDate: Date;
}

export const DATA_GRID_DEMO_DATA: DataGridSortingRow[] = [
  { id: '1', name: 'Billy Bob', age: 55, startDate: new Date('12/1/1994') },
  { id: '2', name: 'Jane Deere', age: 33, startDate: new Date('7/15/2009') },
  { id: '3', name: 'John Doe', age: 38, startDate: new Date('9/1/2017') },
  { id: '4', name: 'David Smith', age: 51, startDate: new Date('1/1/2012') },
  { id: '5', name: 'Emily Johnson', age: 41, startDate: new Date('1/15/2014') },
];
```

#### example.component.html

```html
<sky-box class="sky-theme-margin-bottom-l">
  <sky-box-content>
    Current sort:
    <strong data-sky-id="current-sort" class="sky-theme-margin-right-s">{{ sortDescription() }}</strong>
    <sky-button
      class="sky-theme-margin-right-s"
      data-sky-id="sort-by-age-button"
      labelText="Sort by age (descending)"
      (buttonClick)="sortByAgeDescending()"
    />
    <sky-button data-sky-id="clear-sort-button" labelText="Clear sort" (buttonClick)="clearSort()" />
  </sky-box-content>
</sky-box>

<sky-data-grid data-sky-id="example-data-grid" [data]="data" [(sort)]="sort">
  <sky-data-grid-column field="name" headingText="Name" />
  <sky-data-grid-column
    field="age"
    headingText="Age"
    dataType="number"
    width="80"
    helpPopoverTitle="Age"
    helpPopoverContent="The team member's current age, in years."
  />
  <sky-data-grid-column field="startDate" headingText="Start date" dataType="date" helpKey="start-date-help" />
</sky-data-grid>
```

#### example.component.spec.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideSkyDataGridTesting, SkyDataGridHarness } from '@skyux/data-grid/testing';
import { SkyButtonHarness } from '@skyux/forms/testing';

import { DataGridSortingExampleComponent } from './example.component';

describe('Data grid sorting example', () => {
  async function setupTest(): Promise<{
    fixture: ComponentFixture<DataGridSortingExampleComponent>;
    loader: HarnessLoader;
  }> {
    await TestBed.configureTestingModule({
      imports: [DataGridSortingExampleComponent],
      providers: [provideSkyDataGridTesting()],
    }).compileComponents();
    const fixture = TestBed.createComponent(DataGridSortingExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    fixture.detectChanges();

    return { fixture, loader };
  }

  function getSortText(fixture: ComponentFixture<DataGridSortingExampleComponent>): string {
    return (fixture.nativeElement as HTMLElement).querySelector('[data-sky-id="current-sort"]')?.textContent ?? '';
  }

  it('should create the component and show the initial sort', async () => {
    const { fixture, loader } = await setupTest();
    expect(fixture.componentInstance).toBeDefined();
    const gridHarness = await loader.getHarness(SkyDataGridHarness.with({ dataSkyId: 'example-data-grid' }));
    await expectAsync(gridHarness.isGridReady()).toBeResolvedTo(true);
    expect(getSortText(fixture)).toContain('name (ascending)');
  });

  it('should update the bound sort when the button is clicked', async () => {
    const { fixture, loader } = await setupTest();
    const sortByAgeButton = await loader.getHarness(SkyButtonHarness.with({ dataSkyId: 'sort-by-age-button' }));
    await sortByAgeButton.click();
    await fixture.whenStable();
    fixture.detectChanges();
    expect(getSortText(fixture)).toContain('age (descending)');
  });

  it('should update the bound sort when a column header is clicked', async () => {
    const { fixture, loader } = await setupTest();
    const gridHarness = await loader.getHarness(SkyDataGridHarness.with({ dataSkyId: 'example-data-grid' }));
    await expectAsync(gridHarness.isGridReady()).toBeResolvedTo(true);

    // SKY grids default to a `[null, 'desc', 'asc']` sort order, so the first
    // click on an unsorted column sorts it descending.
    await gridHarness.clickColumnSortButton('age');
    await fixture.whenStable();
    fixture.detectChanges();
    expect(getSortText(fixture)).toContain('age (descending)');
  });

  it('should clear the bound sort when the clear button is clicked', async () => {
    const { fixture, loader } = await setupTest();
    expect(getSortText(fixture)).toContain('name (ascending)');

    const clearSortButton = await loader.getHarness(SkyButtonHarness.with({ dataSkyId: 'clear-sort-button' }));
    await clearSortButton.click();
    await fixture.whenStable();
    fixture.detectChanges();
    expect(getSortText(fixture)).toContain('no sort applied');
  });
});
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
