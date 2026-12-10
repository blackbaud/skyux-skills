---
Title: Data grid (advanced)
Reference: https://developer.blackbaud.com/skyux/components/data-grid
---

# Data grid (advanced)

A new [data grid](./data-grid-component.md) component that simplifies the implementation of data grids will replace this component for common use cases. It is currently in preview mode, and we plan to finish development and officially release it in SKY UX v15.

Data grids provide a SKY UX-themed layout for tabular data. Combine data grids with [data managers](./data-manager.md) to allow users to manipulate larger data sets.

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

When you use default vertical sizing to display all rows in a data grid instead of docking the grid to its container by setting `domLayout: 'normal'`, move the horizontal scrollbar to the top of the grid so that users don't need to scroll to the bottom to access it.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/data-grid/data-grid-top-scrollbar.3bd89a32.png)

## Behavior and states

### Fit

The fit determines how to place data grids within their containers. If a container is wider than the data grid, the fit stretches the data grid to fill the container.

The `scroll` option provides a horizontal scrollbar when data grids are wider than their containers, while the `width` option resizes data grid columns to fit in the fixed width of the container. The `scroll` option is useful for data grids with many columns, and the `width` option is useful for simple grids in small containers where content fits neatly in the allotted space.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/data-grid/data-grid-horizontal-scroll.3e5dbeb1.png)

Data grids with many columns use horizontal scrollbars to fit in narrower containers.

### Reordering columns

To reorder columns, users can drag and drop the columns, or they can hold down the shift key and use the left and right arrow keys when the column header is focused.

### Resizing columns

To resize columns, users can select and drag, or hold down alt or option and use the left and right arrow keys when the column header is focused.

### Responsiveness

Data grids perform poorly in small viewports, such as mobile devices. Columns in fixed-width grids shrink to the point of being unreadable, and grids with horizontal scrollbars require a great deal of effort to view content. If you expect users to view content in small viewports, use [repeaters](./repeater.md) or another pattern instead.

## Accessibility

To provide a text equivalent for screen readers [to support accessibility](../learn/accessibility/README.md), provide `headerName` on every column. Screen readers announce this column header as users navigate cells. Without it, the row context is lost. To render a column without a visible header, set `headerHidden` to `true`. For example, in a column of row actions, this hides the column header in the visual layout while keeping `headerName` available to assistive technology.

## Related information

### Components

- [Data entry grid](./data-entry-grid.md)
- [Data grid (preview)](./data-grid-component.md)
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

`@skyux/ag-grid`[View in NPM](https://www.npmjs.com/package/@skyux/ag-grid) | [View in GitHub](https://github.com/blackbaud/skyux/blob/main/libs/components/ag-grid/src/lib/modules/ag-grid/ag-grid.module.ts#L38)

Install with NPM

`npm install --save-exact @skyux/ag-grid`

## Setup

In addition to the `@skyux/ag-grid` package, you need to install the [`ag-grid-angular`](https://www.ag-grid.com/angular-grid/) and [`ag-grid-community`](https://www.npmjs.com/package/ag-grid-community) packages.

If you use the data grid with [the enterprise version of AG Grid instead of the free community version](https://www.ag-grid.com/documentation/angular/licensing/), the data grid turns on all enterprise features by default.

## AG Grid styles

To add the SKY UX styles for AG Grid to your SPA, run `ng g @skyux/packages:add-ag-grid-styles --project _my-app_`.

## AG Grid wrapper component

The `sky-ag-grid-wrapper` component provides WCAG-compliant keyboard navigation and sticky column headers for grids that use auto height. Use the `sky-ag-grid-wrapper` component to wrap all instances of `ag-grid-angular`. The wrapper does not constrain standard AG Grid functionality.

## Data manager directive

If you use a data grid within a [data manager component](./data-manager.md), the `skyAgGridDataManagerAdapter` directive can manage some standard interactions between the data grid and the data manager service. Add the directive to the `sky-data-view` element that contains the data grid to initialize properties from the data state and keep the data grid in sync with the data state. When the data grid changes, the data state is updated, and when the data state changes, the data grid responds to the changes. The directive manages:

- column visibility and order
- selected rows
- active sort state when selected by column header

Other properties of the data state, such as filters and applying the sort, still need to be implemented for each use.

## Using other SKY UX components in columns

For full control over a SKY UX component rendered in a cell, you can create your own [cell renderer](https://www.ag-grid.com/angular-data-grid/component-cell-renderer/) and place the component inside it. For example, to include a context menu in your grid, you create a cell renderer and place the context menu in the cell renderer. See the demo for an example.

Additionally, you can inject content into a SKY UX template ref column type. This is especially useful for data grids with row actions that need to be usable while editing neighboring cells. See the code examples for more information.

## SkyAgGridModule

Type: Module

`import { SkyAgGridModule } from '@skyux/ag-grid';`

Provides `SkyAgGridWrapperComponent` and `SkyAgGridRowDeleteDirective`, but to use AG Grid in your application, you must also load `AgGridAngular` from `ag-grid-angular` and `ModuleRegistry` from `ag-grid-community`. For more information, see [AG Grid modules](https://www.ag-grid.com/angular-data-grid/modules/).

### Example

SkyAgGridModule example - TypeScript

    ModuleRegistry.registerModules([AllCommunityModule]);

## SkyAgGridWrapperComponent

Type: Component

Selector: `sky-ag-grid-wrapper`

### Inputs

#### `compact: InputSignalWithTransform<boolean, unknown>`

Enable a compact layout for the grid when using modern theme. Compact layout uses a smaller font size and row height to display more data in a smaller space.

#### `minHeight: InputSignalWithTransform<number, unknown>`

The minimum height of the grid in pixels. The default value is `50`.

## SkyAgGridService

Type: Service

`SkyAgGridService` provides methods to get AG Grid `gridOptions` to ensure grids match SKY UX functionality. The `gridOptions` can be overridden, and include registered SKY UX column types.

Locale text combines AG Grid's stock translations for the app's locale with SKY UX resource strings, and is resolved once, when the grid options are created. [AG Grid does not re-read locale text after a grid is created](https://www.ag-grid.com/angular-data-grid/localisation/), so an application that changes locale at runtime must call this service again and destroy and recreate the grid. Setting `gridOptions.getLocaleText` replaces SKY UX locale text entirely — use `gridOptions.localeText` to override individual strings instead.

### Methods

#### `getEditableGridOptions(args: SkyGetGridOptionsArgs<T>): GridOptions<T>`

Returns [AG Grid `gridOptions`](https://www.ag-grid.com/angular-data-grid/grid-options/) with default SKY UX options, styling, and cell editors registered for editable grids.

Locale text is resolved once, at call time. If the application's locale changes at runtime, destroy and recreate the grid to pick up the new locale text.

#### Parameters

##### `args: SkyGetGridOptionsArgs<T>`

#### Returns

`GridOptions<T>`

#### `getGridOptions(args: SkyGetGridOptionsArgs<T>): GridOptions<T>`

Returns [AG Grid `gridOptions`](https://www.ag-grid.com/angular-data-grid/grid-options/) with default SKY UX options, styling, and cell renderers registered for read-only grids.

Locale text is resolved once, at call time. If the application's locale changes at runtime, destroy and recreate the grid to pick up the new locale text.

#### Parameters

##### `args: SkyGetGridOptionsArgs<T>`

#### Returns

`GridOptions<T>`

## SkyGetGridOptionsArgs

Type: Interface

SkyGetGridOptionsArgs - TypeScript

    interface SkyGetGridOptionsArgs {
      dateFormat?: string;
      gridOptions: GridOptions<T>;
      locale?: string;
    }

### Properties

#### `dateFormat?: string`

The format to use for formatting date strings in the `SkyCellType.Date` column.

#### `gridOptions: GridOptions<T>`

The [AG Grid `gridOptions`](https://www.ag-grid.com/angular-data-grid/grid-options/) that override default SKY UX `gridOptions`. SKY UX column types for components and column `cellClassRules` enforce required cell styling and cannot be overridden.

#### `locale?: string`

The locale for location-specific formatting, such as date values for the `SkyCellType.Date` column.

## SkyAgGridRowDeleteDirective

Type: Directive

Selector: `[skyAgGridRowDelete]`

Enables inline row delete functionality for an AG Grid when included on the `SkyAgGridWrapperComponent` element. The directive uses `rowDeleteIds` to determine which rows to add inline delete options to.

### Inputs

#### `rowDeleteIds: ModelSignal<string[]>`

The IDs of the data in the rows where the inline delete appears.

### Outputs

#### `rowDeleteCancel: OutputEmitterRef<SkyAgGridRowDeleteCancelArgs>`

Emits a `SkyAgGridRowDeleteCancelArgs` object when a row's inline delete is cancelled.

#### `rowDeleteConfirm: OutputEmitterRef<SkyAgGridRowDeleteConfirmArgs>`

Emits a `SkyAgGridRowDeleteConfirmArgs` object when a row's inline delete is confirmed.

## SkyAgGridRowDeleteConfirmArgs

Type: Interface

Information regarding a row whose deletion has been confirmed.

SkyAgGridRowDeleteConfirmArgs - TypeScript

    interface SkyAgGridRowDeleteConfirmArgs {
      id: string;
    }

### Properties

#### `id: string`

The id of the data in the row whose deletion has been confirmed.

## SkyAgGridRowDeleteCancelArgs

Type: Interface

Information regarding a row whose deletion has been cancelled.

SkyAgGridRowDeleteCancelArgs - TypeScript

    interface SkyAgGridRowDeleteCancelArgs {
      id: string;
    }

### Properties

#### `id: string`

The id of the data in the row whose deletion has been cancelled.

## SkyAgGridCellEditorInitialAction

Type: Enumeration

The initial action that a cell editor should take when initialized.

SkyAgGridCellEditorInitialAction - TypeScript

    enum SkyAgGridCellEditorInitialAction {
      Delete = 0,
      Highlighted = 1,
      Replace = 2,
      Untouched = 3,
    }

### Properties

#### `SkyAgGridCellEditorInitialAction.Delete`

The cell should be cleared.

#### `SkyAgGridCellEditorInitialAction.Highlighted`

The cell value should be highlighted.

#### `SkyAgGridCellEditorInitialAction.Replace`

The cell value should be replaced with the initializing value.

#### `SkyAgGridCellEditorInitialAction.Untouched`

The cell should not be modified and the cursor is placed at the end of the value.

## SkyAgGridCellEditorUtils

Type: Class

### Methods

#### `SkyAgGridCellEditorUtils.getEditorInitialAction(params: ICellEditorParams<any, any, any> | undefined): SkyAgGridCellEditorInitialAction`

Gets the initial action that a cell editor should take when initialized.

#### Parameters

##### `params: ICellEditorParams<any, any, any> | undefined`

The editor's initializing parameters.

#### Returns

`SkyAgGridCellEditorInitialAction`

#### `SkyAgGridCellEditorUtils.subtractOrZero(minuend: number | null | undefined, subtrahend: number): number`

Returns the difference between the minuend and subtrahend. If the minuend is not defined, returns 0.

#### Parameters

##### `minuend: number | null | undefined`

The number from which another number is subtracted.

##### `subtrahend: number`

The number that is subtracted from the minuend.

#### Returns

`number`

## SkyCellType

Type: Enumeration

These column types can be used by setting the AG Grid [column definition `type`](https://www.ag-grid.com/angular-data-grid/column-properties/#reference-editing) to one of the following values. Any [SKY UX component](./README.md) can be made into a [cell editor](https://www.ag-grid.com/angular-data-grid/cell-editors/) or [cell renderer](https://www.ag-grid.com/angular-data-grid/component-cell-renderer/) component. If you would like to use a component that does not have a column definition yet, please consider [contributing it](https://github.com/blackbaud/skyux/blob/main/CONTRIBUTING.md) to the SKY UX data entry grid module. Use `defineSkyAgGridColDef()` to validate a column definition's `cellEditorParams` and `cellRendererParams` against its cell type.

SkyCellType - TypeScript

    enum SkyCellType {
      Autocomplete = "skyCellAutocomplete",
      Currency = "skyCellCurrency",
      CurrencyValidator = "skyCellCurrencyValidator",
      Date = "skyCellDate",
      Lookup = "skyCellLookup",
      Number = "skyCellNumber",
      NumberValidator = "skyCellNumberValidator",
      RightAligned = "skyCellRightAligned",
      RowSelector = "skyCellRowSelector",
      Template = "skyCellTemplate",
      Text = "skyCellText",
      Validator = "skyCellValidator",
    }

### Properties

#### `SkyCellType.Autocomplete`

**Edit mode**

Cells in the column will be edited as [SKY UX autocomplete components](./autocomplete.md). You can set any of the autocomplete component's properties by passing `SkyCellEditorAutocompleteParams` in the [column definition's `cellEditorParams` property](https://www.ag-grid.com/angular-data-grid/column-properties/#reference-editing). These params can be updated as other cell edits are made or [provided dynamically](https://www.ag-grid.com/angular-data-grid/cell-editing/) based on other cell values. See the demo for an example. Text can be entered and a value selected from the provided list.

**Read-only mode**

Cells the column will display the currently selected value's name property by default. If the autocomplete needs to show a different property or needs to be formatted in any way, you can [define a `valueFormatter`](https://www.ag-grid.com/angular-data-grid/value-formatters/) on the column definition.

#### `SkyCellType.Currency`

**Edit mode**

Cells in the column will be edited as a currency amount.

**Read-only mode**

Formats the display as currency using [SKY UX numeric components](./numeric.md).

#### `SkyCellType.CurrencyValidator`

**Edit and read-only modes**

Combines [SkyCellType](./data-grid.md#enum_sky-cell-type).Currency and [SkyCellType](./data-grid.md#enum_sky-cell-type).Validator, where the value is displayed as a currency and passed to a validator function.

#### `SkyCellType.Date`

**Edit mode**

Cells in the column will be edited as [SKY UX datepicker components](./datepicker.md). You can set any of the datepicker component's properties by passing `SkyCellEditorDatepickerParams` in the [column definition's `cellEditorParams` property](https://www.ag-grid.com/angular-data-grid/column-properties/#reference-editing). These params can be updated as other cell edits are made or [provided dynamically](https://www.ag-grid.com/angular-data-grid/cell-editing/) based on other cell values. See the demo for an example. Date values can be entered.

**Read-only mode**

Cells in the column will display the currently selected date formatted as `MM-DD-YYYY`, or the date format of the locale passed to `getGridOptions()`. If you would like to overwrite this format, you can [define a `valueFormatter`](https://www.ag-grid.com/angular-data-grid/value-formatters/) on the column definition. See the demo for an example.

#### `SkyCellType.Lookup`

**Edit mode**

Cells in the column will be edited as SKY UX lookup components. You can set any of the lookup component's properties by passing `SkyCellEditorLookupParams` in the [column definition's `cellEditorParams` property](https://www.ag-grid.com/angular-data-grid/column-properties/#reference-editing). These params can be updated as other cell edits are made or [provided dynamically](https://www.ag-grid.com/angular-data-grid/cell-editing/) based on other cell values. See the demo for an example. Text can be entered and a value selected from the provided list.

**Read-only mode**

Cells in the column will display, by default, either: the name(s) of the selected value(s) if there are less than 6, or a summary count of the values if there are more than 5. If the lookup needs to show a different property or needs to be formatted in any way, you can [define a `valueFormatter`](https://www.ag-grid.com/angular-data-grid/value-formatters/) on the column definition.

#### `SkyCellType.Number`

**Edit mode**

Cells in the column will be edited as HTML number `inputs`. Only numbers can be entered.

**Read-only mode**

Cells in the column will render as the number value.

#### `SkyCellType.NumberValidator`

**Edit and read-only modes**

Combines [SkyCellType](./data-grid.md#enum_sky-cell-type).Number and [SkyCellType](./data-grid.md#enum_sky-cell-type).Validator, where the value is displayed as a number and passed to a validator function.

#### `SkyCellType.RightAligned`

**Edit and read-only modes**

The header and cells in the column will render right aligned.

#### `SkyCellType.RowSelector`

**Edit and read-only modes**

Cells in the column will render as [SKY UX checkbox components](./checkbox.md). It allows the user to select multiple rows, and adds a highlight to selected rows. The [Ag Grid `rowNode`](https://www.ag-grid.com/angular-data-grid/row-object/) will be updated to reflect the selected state.

#### `SkyCellType.Template`

**Read-only mode**

Cells in the column will render in a `TemplateRef` passed in the column definition's `cellRendererParams.template` property, with `value` and `row` context. See the demo for an example.

#### `SkyCellType.Text`

**Edit mode**

Cells in the column will be edited as HTML text `inputs`. Any characters can be entered.

**Read-only mode**

Cells in the column will render as their string value.

#### `SkyCellType.Validator`

**Edit and read-only modes**

Cells in the column will be passed to a validator function that flags erroneous entries. You can set the validator function and message by passing a `SkyAgGridValidatorProperties` object as `skyComponentProperties` to [column definition's `cellRendererParams` property](https://www.ag-grid.com/angular-data-grid/column-properties/#reference-editing), like `skyComponentProperties.validator` and `skyComponentProperties.validatorMessage`. [SkyCellType](./data-grid.md#enum_sky-cell-type).Validator can be combined with other cell types, such as [SkyCellType](./data-grid.md#enum_sky-cell-type).Autocomplete or [SkyCellType](./data-grid.md#enum_sky-cell-type).Date, by using the array syntax for the [column definition's `type` property](https://www.ag-grid.com/angular-data-grid/column-properties/#reference-editing).

## SkyAgGridHeaderInfo

Type: Service

To display a help button beside the column header, create a component containing [`sky-help-inline`](./help-inline.md), and inject SkyAgGridHeaderInfo to access the column information, such as display name. Add the component to the `headerComponentParams.inlineHelpComponent` property of the [column definition](https://www.ag-grid.com/angular-data-grid/column-definitions/).

### Properties

#### `column: Column<any> | undefined`

[Column information from AG Grid](https://www.ag-grid.com/angular-data-grid/column-object/).

#### `context: any`

AG Grid's [`context` field](https://www.ag-grid.com/angular-data-grid/context/).

#### `displayName: string | undefined`

Display name of the column.

## SkyAgGridHeaderParams

Type: Interface

Interface to use for the [`headerComponentParams`](https://www.ag-grid.com/angular-data-grid/column-properties/#reference-header-headerComponentParams) property on `ColDef`.

SkyAgGridHeaderParams - TypeScript

    interface SkyAgGridHeaderParams {
      headerHidden?: boolean;
      inlineHelpComponent?: Type<unknown>;
    }

### Properties

#### `headerHidden?: boolean`

Hides the column header text. Each column should have a `headerName` defined in the column definition for accessibility. This option allows that text to be hidden from view while still being available to screen readers.

#### `inlineHelpComponent?: Type<unknown>`

The component to display as inline help beside the column header.

## SkyAgGridHeaderGroupInfo

Type: Service

To display a help button beside the column group header, create a component containing [`sky-help-inline`](./help-inline.md), and inject SkyAgGridHeaderGroupInfo to access the column group information, such as display name. Add the component to the `headerGroupComponentParams.inlineHelpComponent` property of the [column group definition](https://www.ag-grid.com/angular-data-grid/column-groups/).

### Properties

#### `columnGroup: ColumnGroup<any> | undefined`

[Column group information from AG Grid](https://www.ag-grid.com/angular-data-grid/column-object-group/).

#### `context: any`

AG Grid's [`context` field](https://www.ag-grid.com/angular-data-grid/context/).

#### `displayName: string | undefined`

Display name of the column group.

## SkyAgGridHeaderGroupParams

Type: Interface

Interface to use for the [`headerGroupComponentParams`](https://www.ag-grid.com/angular-data-grid/column-properties/#reference-groupsHeader-headerGroupComponentParams) property on `ColGroupDef`.

SkyAgGridHeaderGroupParams - TypeScript

    interface SkyAgGridHeaderGroupParams {
      inlineHelpComponent?: Type<unknown>;
    }

### Properties

#### `inlineHelpComponent?: Type<unknown>`

The component to display as inline help beside the column group header.

## SkyAgGridAutocompleteProperties

Type: Interface

SkyAgGridAutocompleteProperties - TypeScript

    interface SkyAgGridAutocompleteProperties {
      allowAnyValue?: boolean;
      data?: unknown[];
      debounceTime?: number;
      descriptorProperty?: string;
      highlightSearchText?: boolean;
      propertiesToSearch?: string[];
      search?: (searchText: string, data?: unknown[]) => unknown[] | Promise<unknown[]>;
      searchFilters?: ((searchText: string, item: unknown) => boolean)[];
      searchResultsLimit?: number;
      searchResultTemplate?: TemplateRef<unknown>;
      searchTextMinimumCharacters?: number;
      selectionChange?: (event: SkyAutocompleteSelectionChange) => void;
    }

### Properties

#### `allowAnyValue?: boolean`

Allows users to specify arbitrary values not in the search results.

#### `data?: unknown[]`

The static data source for the autocomplete cell to search when users enter text. For a dynamic data source, such as an array that changes due to server calls, use search instead. You can specify static data, such as an array of objects, or you can pull data from a database.

#### `debounceTime?: number`

How many milliseconds to wait before searching while users enter text in the autocomplete field.

#### `descriptorProperty?: string`

The object property to display in the text input after users select an item in the dropdown list.

#### `highlightSearchText?: boolean`

Highlights the search text in each search result. Set this to `false` when your search returns results that aren't exact text matches, such as returning "Bob" for "Robert."

#### `propertiesToSearch?: string[]`

The array of object properties to search when utilizing the `data` property and the built-in search function.

#### `search?: (searchText: string, data?: unknown[]) => unknown[] | Promise<unknown[]>`

The function that dynamically manages the data to display in search results when users change the text in the autocomplete cell. The search function must return an array or a promise of an array.

#### `searchFilters?: ((searchText: string, item: unknown) => boolean)[]`

The array of functions to call against each search result. This filters the search results when using the `data` input and the default search function. When the `search` property specifies a custom search function, you must manually apply filters inside that function. The function must return `true` or `false` for each result to indicate whether to display it in the dropdown list.

#### `searchResultsLimit?: number`

The maximum number of search results to display in the dropdown list. By default, the autocomplete component displays all matching results.

#### `searchResultTemplate?: TemplateRef<unknown>`

The template that formats each search result in the dropdown list. The autocomplete component injects search result values into the template as `item` variables that reference all of the object properties of the search results.

#### `searchTextMinimumCharacters?: number`

The minimum number of characters that users must enter before the autocomplete component searches the data source and displays search results in the dropdown list.

#### `selectionChange?: (event: SkyAutocompleteSelectionChange) => void`

Output that fires when users select items in the dropdown list.

## SkyAutocompleteProperties

Type: Interface

Warning: **Deprecated.** Use [SkyAgGridAutocompleteProperties](./data-grid.md#interface_sky-ag-grid-autocomplete-properties) instead.

SkyAutocompleteProperties - TypeScript

    interface SkyAutocompleteProperties {
      allowAnyValue?: boolean;
      data?: unknown[];
      debounceTime?: number;
      descriptorProperty?: string;
      highlightSearchText?: boolean;
      propertiesToSearch?: string[];
      search?: (searchText: string, data?: unknown[]) => unknown[] | Promise<unknown[]>;
      searchFilters?: ((searchText: string, item: unknown) => boolean)[];
      searchResultsLimit?: number;
      searchResultTemplate?: TemplateRef<unknown>;
      searchTextMinimumCharacters?: number;
      selectionChange?: (event: SkyAutocompleteSelectionChange) => void;
    }

### Properties

#### `allowAnyValue?: boolean`

Allows users to specify arbitrary values not in the search results.

#### `data?: unknown[]`

The static data source for the autocomplete cell to search when users enter text. For a dynamic data source, such as an array that changes due to server calls, use search instead. You can specify static data, such as an array of objects, or you can pull data from a database.

#### `debounceTime?: number`

How many milliseconds to wait before searching while users enter text in the autocomplete field.

#### `descriptorProperty?: string`

The object property to display in the text input after users select an item in the dropdown list.

#### `highlightSearchText?: boolean`

Highlights the search text in each search result. Set this to `false` when your search returns results that aren't exact text matches, such as returning "Bob" for "Robert."

#### `propertiesToSearch?: string[]`

The array of object properties to search when utilizing the `data` property and the built-in search function.

#### `search?: (searchText: string, data?: unknown[]) => unknown[] | Promise<unknown[]>`

The function that dynamically manages the data to display in search results when users change the text in the autocomplete cell. The search function must return an array or a promise of an array.

#### `searchFilters?: ((searchText: string, item: unknown) => boolean)[]`

The array of functions to call against each search result. This filters the search results when using the `data` input and the default search function. When the `search` property specifies a custom search function, you must manually apply filters inside that function. The function must return `true` or `false` for each result to indicate whether to display it in the dropdown list.

#### `searchResultsLimit?: number`

The maximum number of search results to display in the dropdown list. By default, the autocomplete component displays all matching results.

#### `searchResultTemplate?: TemplateRef<unknown>`

The template that formats each search result in the dropdown list. The autocomplete component injects search result values into the template as `item` variables that reference all of the object properties of the search results.

#### `searchTextMinimumCharacters?: number`

The minimum number of characters that users must enter before the autocomplete component searches the data source and displays search results in the dropdown list.

#### `selectionChange?: (event: SkyAutocompleteSelectionChange) => void`

Output that fires when users select items in the dropdown list.

## SkyCellEditorAutocompleteParams

Type: Interface

SkyCellEditorAutocompleteParams - TypeScript

    interface SkyCellEditorAutocompleteParams {
      skyComponentProperties?: SkyAgGridAutocompleteProperties | SkyAutocompleteProperties;
    }

### Properties

#### `skyComponentProperties?: SkyAgGridAutocompleteProperties | SkyAutocompleteProperties`

The parameters provided to the autocomplete component.

## SkyAgGridCurrencyProperties

Type: Interface

SkyAgGridCurrencyProperties - TypeScript

    interface SkyAgGridCurrencyProperties {
      currencySymbol?: string;
      decimalPlaces?: string | number;
      negativeBracketsTypeOnBlur?: "(,)" | "[,]" | "<,>" | "{,}" | "〈,〉" | "｢,｣" | "⸤,⸥" | "⟦,⟧" | "‹,›" | "«,»" | null;
    }

### Properties

#### `currencySymbol?: string`

The currency symbol to display in the cell.

#### `decimalPlaces?: string | number`

The number of decimal places to display on the currency.

#### `negativeBracketsTypeOnBlur?: "(,)" | "[,]" | "<,>" | "{,}" | "〈,〉" | "｢,｣" | "⸤,⸥" | "⟦,⟧" | "‹,›" | "«,»" | null`

Adds the specified brackets around negative values when unfocused.

## SkyAgGridDatepickerProperties

Type: Interface

SkyAgGridDatepickerProperties - TypeScript

    interface SkyAgGridDatepickerProperties {
      dateFormat?: string;
      disabled?: boolean;
      maxDate?: Date;
      minDate?: Date;
      skyDatepickerNoValidate?: boolean;
      startingDay?: number;
    }

### Properties

#### `dateFormat?: string`

The date format for the input.

#### `disabled?: boolean`

Whether to disable the datepicker cell.

#### `maxDate?: Date`

The latest date that is available in the calendar.

#### `minDate?: Date`

The earliest date that is available in the calendar. To avoid validation errors, the time associated with the minimum date is midnight. This is necessary because the datepicker automatically sets the time on the Date object for selected dates to midnight in the current user's time zone.

#### `skyDatepickerNoValidate?: boolean`

Whether to disable date validation on the datepicker input.

#### `startingDay?: number`

The starting day of the week in the calendar. `0` sets the starting day to Sunday.

## SkyDatepickerProperties

Type: Interface

Warning: **Deprecated.** Use [SkyAgGridDatepickerProperties](./data-grid.md#interface_sky-ag-grid-datepicker-properties) instead.

SkyDatepickerProperties - TypeScript

    interface SkyDatepickerProperties {
      dateFormat?: string;
      disabled?: boolean;
      maxDate?: Date;
      minDate?: Date;
      skyDatepickerNoValidate?: boolean;
      startingDay?: number;
    }

### Properties

#### `dateFormat?: string`

The date format for the input.

#### `disabled?: boolean`

Whether to disable the datepicker cell.

#### `maxDate?: Date`

The latest date that is available in the calendar.

#### `minDate?: Date`

The earliest date that is available in the calendar. To avoid validation errors, the time associated with the minimum date is midnight. This is necessary because the datepicker automatically sets the time on the Date object for selected dates to midnight in the current user's time zone.

#### `skyDatepickerNoValidate?: boolean`

Whether to disable date validation on the datepicker input.

#### `startingDay?: number`

The starting day of the week in the calendar. `0` sets the starting day to Sunday.

## SkyCellEditorDatepickerParams

Type: Interface

SkyCellEditorDatepickerParams - TypeScript

    interface SkyCellEditorDatepickerParams {
      skyComponentProperties?: SkyAgGridDatepickerProperties | SkyDatepickerProperties;
    }

### Properties

#### `skyComponentProperties?: SkyAgGridDatepickerProperties | SkyDatepickerProperties`

The parameters provided to the datepicker component.

## SkyAgGridLookupProperties

Type: Interface

SkyAgGridLookupProperties - TypeScript

    interface SkyAgGridLookupProperties {
      addClick?: (args: SkyLookupAddClickEventArgs) => void;
      ariaLabel?: string;
      ariaLabelledBy?: string;
      autocompleteAttribute?: string;
      data?: unknown[];
      debounceTime?: number;
      descriptorProperty?: string;
      disabled?: boolean;
      enableShowMore?: boolean;
      idProperty?: string;
      placeholderText?: string;
      propertiesToSearch?: string[];
      search?: SkyAutocompleteSearchFunction;
      searchAsync?: (args: SkyAutocompleteSearchAsyncArgs) => void;
      searchFilters?: SkyAutocompleteSearchFunctionFilter[];
      searchResultsLimit?: number;
      searchResultTemplate?: TemplateRef<unknown>;
      searchTextMinimumCharacters?: number;
      selectMode?: SkyLookupSelectModeType;
      showAddButton?: boolean;
      showMoreConfig?: SkyLookupShowMoreConfig;
    }

### Properties

#### `addClick?: (args: SkyLookupAddClickEventArgs) => void`

Fires when users select the button to add options to the list. When the button opens a modal, include `wrapperClass: 'ag-custom-component-popup'` in the [modal configuration](./modal.md#interface_sky-modal-configuration-interface) to ensure proper focus behavior.

#### `ariaLabel?: string`

The `aria-label` text for the lookup cell. If neither `ariaLabel` nor `ariaLabelledBy` are specified, the `aria-label` defaults to the column's `headerName`, `headerTooltip`, `field`, or `colId`.

#### `ariaLabelledBy?: string`

The ID of the HTML element that labels the lookup cell. If neither `ariaLabel` nor `ariaLabelledBy` are specified, the `aria-label` defaults to the column's `headerName`, `headerTooltip`, `field`, or `colId`.

#### `autocompleteAttribute?: string`

The value to provide to the autocomplete attribute on the form input.

#### `data?: unknown[]`

Warning: **Deprecated.** Use the `searchAsync` event emitter and callback instead to provide data to the lookup component.

The data source for the lookup cell to search when users enter text. You can specify static data, such as an array of objects, or you can pull data from a database.

#### `debounceTime?: number`

How many milliseconds to wait before searching while users enter text in the lookup field.

#### `descriptorProperty?: string`

The object property to display in the text input after users select an item in the dropdown list.

#### `disabled?: boolean`

Whether to disable the lookup cell.

#### `enableShowMore?: boolean`

Whether to enable users to open a picker where they can view all options.

#### `idProperty?: string`

The property that represents the object's unique identifier. Specifying this property enables token animations and more efficient rendering. This property is required when using `enableShowMore` and `searchAsync` together.

#### `placeholderText?: string`

Placeholder text to display in the lookup field.

#### `propertiesToSearch?: string[]`

Warning: **Deprecated.** Use the `searchAsync` event emitter and callback instead to provide data to the lookup component.

The array of object properties to search when using the `data` property and the built-in search function.

#### `search?: SkyAutocompleteSearchFunction`

Warning: **Deprecated.** Use the `searchAsync` event emitter and callback instead to provide searched data to the lookup component.

The function that dynamically manages the data to display in search results when users change the text in the lookup cell. The search function must return an array or a promise of an array.

#### `searchAsync?: (args: SkyAutocompleteSearchAsyncArgs) => void`

Fires when users enter new search information and allows results to be returned via an observable. The event is also fired when the "Show more" picker is opened without search text.

#### `searchFilters?: SkyAutocompleteSearchFunctionFilter[]`

Warning: **Deprecated.** Use the `searchAsync` event emitter and callback instead to provide searched data to the lookup component.

The array of functions to call against each search result. This filters the search results when using the `data` input and the default search function. When the `search` property specifies a custom search function, you must manually apply filters inside that function. The function must return `true` or `false` for each result to indicate whether to display it in the dropdown list.

#### `searchResultsLimit?: number`

The maximum number of search results to display in the dropdown list. By default, the lookup component displays all matching results. This property has no effect on the results in the "Show more" picker.

#### `searchResultTemplate?: TemplateRef<unknown>`

The template that formats each option in the dropdown list. The lookup component injects values into the template as `item` variables that reference all of the object properties of the search results.

#### `searchTextMinimumCharacters?: number`

The minimum number of characters that users must enter before the lookup component searches the data source and displays search results in the dropdown list.

#### `selectMode?: SkyLookupSelectModeType`

The ability for users to select one option or multiple options.

#### `showAddButton?: boolean`

Whether to display a button that lets users add options to the list.

#### `showMoreConfig?: SkyLookupShowMoreConfig`

Configuration options for the picker that displays all options.

## SkyCellEditorLookupParams

Type: Interface

SkyCellEditorLookupParams - TypeScript

    interface SkyCellEditorLookupParams {
      skyComponentProperties?: SkyAgGridLookupProperties;
    }

### Properties

#### `skyComponentProperties?: SkyAgGridLookupProperties`

The parameters provided to the lookup component.

## SkyAgGridNumberProperties

Type: Interface

SkyAgGridNumberProperties - TypeScript

    interface SkyAgGridNumberProperties {
      max?: number;
      min?: number;
    }

### Properties

#### `max?: number`

The maximum number that users can enter in the cell.

#### `min?: number`

The minimum number that users can enter in the cell.

## SkyAgGridTextProperties

Type: Interface

SkyAgGridTextProperties - TypeScript

    interface SkyAgGridTextProperties {
      maxlength?: number;
    }

### Properties

#### `maxlength?: number`

The maximum length of the text that users can enter into the cell.

## SkyAgGridValidatorProperties

Type: Interface

SkyAgGridValidatorProperties - TypeScript

    interface SkyAgGridValidatorProperties {
      validator?: (value: TValue, data?: TData, rowIndex?: number | null) => boolean;
      validatorMessage?: string | Signal<string> | ((value: TValue, data?: TData, rowIndex?: number | null) => string);
      valueResourceObservable?: (value: TValue, data?: TData, rowIndex?: number | null) => Observable<string>;
    }

### Properties

#### `validator?: (value: TValue, data?: TData, rowIndex?: number | null) => boolean`

A function that returns true if the value is valid, or false if it is not. Invalid values will be highlighted and display a validation message.

#### `validatorMessage?: string | Signal<string> | ((value: TValue, data?: TData, rowIndex?: number | null) => string)`

A string signal function, a string, or a function that returns a string. The message to display when the value is invalid.

#### `valueResourceObservable?: (value: TValue, data?: TData, rowIndex?: number | null) => Observable<string>`

An optional function that returns an observable that emits a string. Can be used with resources to localize the value displayed in the cell.

## defineSkyAgGridColDef

Type: FunctionBuilds a column definition whose `cellEditorParams` and `cellRendererParams` are validated against the SKY UX cell types in the `type` property. The cell type is inferred, so no type arguments are needed:

    defineSkyAgGridColDef({
      field: 'endDate',
      type: [SkyCellType.Date, SkyCellType.Validator],
      cellRendererParams: { skyComponentProperties: { validator: ... } },
    })

defineSkyAgGridColDef - TypeScript

    function defineSkyAgGridColDef(colDef: C & Omit<ColDef<any, any>, "type" | "cellEditorParams" | "cellRendererParams"> & { cellEditorParams?: UnionToIntersection<SkyCellEditorParamsByType[T]> | ((params: ICellEditorParams<any, any>) => UnionToIntersection<SkyCellEditorParamsByType[T]>); cellRendererParams?: UnionToIntersection<SkyCellRendererParamsByType<any, any>[T]> | ((params: ICellRendererParams<any, any>) => UnionToIntersection<SkyCellRendererParamsByType<any, any>[T]>); type: T | T[] } & { field?: F } & Record<Exclude<keyof C, "sort" | "filter" | "width" | "type" | "hide" | "context" | "comparator" | "initialHide" | "field" | "suppressAutoSize" | "singleClickEdit" | "loadingCellRenderer" | "loadingCellRendererParams" | "loadingCellRendererSelector" | "rowDragText" | "sortingOrder" | "unSortIcon" | "icons" | "onCellValueChanged" | "onCellClicked" | "onCellDoubleClicked" | "onCellContextMenu" | "cellEditor" | "rowGroup" | "pivot" | "colId" | "cellDataType" | "allowFormula" | "calculatedExpression" | "valueGetter" | "valueFormatter" | "refData" | "keyCreator" | "equals" | "tooltip" | "tooltipField" | "tooltipValueGetter" | "tooltipComponentSelector" | "checkboxSelection" | "showDisabledCheckboxes" | "suppressNavigable" | "suppressNoteActions" | "suppressKeyboardEvent" | "suppressPaste" | "suppressFillHandle" | "lockVisible" | "lockPosition" | "suppressMovable" | "useValueFormatterForExport" | "editable" | "groupRowEditable" | "groupRowValueSetter" | "valueSetter" | "valueParser" | "cellEditorParams" | "cellEditorSelector" | "cellEditorPopup" | "cellEditorPopupPosition" | "useValueParserForImport" | "getQuickFilterText" | "filterValueGetter" | "floatingFilter" | "suppressFloatingFilterButton" | "dateComponent" | "dateComponentParams" | "getFindText" | "headerComponent" | "headerComponentParams" | "menuTabs" | "columnChooserParams" | "suppressHeaderMenuButton" | "suppressHeaderFilterButton" | "mainMenuItems" | "columnMenuItems" | "contextMenuItems" | "headerCheckboxSelection" | "headerCheckboxSelectionFilteredOnly" | "headerCheckboxSelectionCurrentPageOnly" | "chartDataType" | "pinned" | "initialPinned" | "lockPinned" | "initialPivot" | "pivotIndex" | "initialPivotIndex" | "pivotComparator" | "pivotSort" | "initialPivotSort" | "enablePivot" | "cellStyle" | "cellClass" | "cellClassRules" | "cellRenderer" | "cellRendererParams" | "cellRendererSelector" | "autoHeight" | "wrapText" | "enableCellChangeFlash" | "rowDrag" | "dndSource" | "dndSourceOnRowDrag" | "initialRowGroup" | "rowGroupIndex" | "initialRowGroupIndex" | "enableRowGroup" | "enableValue" | "aggFunc" | "initialAggFunc" | "valueIndex" | "initialValueIndex" | "defaultAggFunc" | "allowedAggFuncs" | "showValuesAs" | "initialShowValuesAs" | "showValuesAsDef" | "enableShowValuesAs" | "rowGroupingHierarchy" | "groupHierarchy" | "showRowGroup" | "sortable" | "initialSort" | "sortIndex" | "initialSortIndex" | "colSpan" | "rowSpan" | "spanRows" | "initialWidth" | "minWidth" | "maxWidth" | "flex" | "initialFlex" | "resizable" | "suppressSizeToFit" | "pivotValueColumn" | "pivotTotalColumnIds" | "suppressSpanHeaderHeight" | "headerName" | "headerNameEditable" | "headerValueGetter" | "headerTooltip" | "headerTooltipValueGetter" | "headerStyle" | "headerClass" | "suppressHeaderKeyboardEvent" | "columnGroupShow" | "toolPanelClass" | "suppressColumnsToolPanel" | "suppressFiltersToolPanel" | "tooltipComponent" | "tooltipComponentParams" | "pivotKeys" | "cellAriaRole" | "wrapHeaderText" | "autoHeaderHeight" | "suppressHeaderContextMenu" | "filterParams" | "floatingFilterComponent" | "floatingFilterComponentParams">, never>): C & { field?: F }

### Parameters

#### `colDef: C & Omit<ColDef<any, any>, "type" | "cellEditorParams" | "cellRendererParams"> & { cellEditorParams?: UnionToIntersection<SkyCellEditorParamsByType[T]> | ((params: ICellEditorParams<any, any>) => UnionToIntersection<SkyCellEditorParamsByType[T]>); cellRendererParams?: UnionToIntersection<SkyCellRendererParamsByType<any, any>[T]> | ((params: ICellRendererParams<any, any>) => UnionToIntersection<SkyCellRendererParamsByType<any, any>[T]>); type: T | T[] } & { field?: F } & Record<Exclude<keyof C, "sort" | "filter" | "width" | "type" | "hide" | "context" | "comparator" | "initialHide" | "field" | "suppressAutoSize" | "singleClickEdit" | "loadingCellRenderer" | "loadingCellRendererParams" | "loadingCellRendererSelector" | "rowDragText" | "sortingOrder" | "unSortIcon" | "icons" | "onCellValueChanged" | "onCellClicked" | "onCellDoubleClicked" | "onCellContextMenu" | "cellEditor" | "rowGroup" | "pivot" | "colId" | "cellDataType" | "allowFormula" | "calculatedExpression" | "valueGetter" | "valueFormatter" | "refData" | "keyCreator" | "equals" | "tooltip" | "tooltipField" | "tooltipValueGetter" | "tooltipComponentSelector" | "checkboxSelection" | "showDisabledCheckboxes" | "suppressNavigable" | "suppressNoteActions" | "suppressKeyboardEvent" | "suppressPaste" | "suppressFillHandle" | "lockVisible" | "lockPosition" | "suppressMovable" | "useValueFormatterForExport" | "editable" | "groupRowEditable" | "groupRowValueSetter" | "valueSetter" | "valueParser" | "cellEditorParams" | "cellEditorSelector" | "cellEditorPopup" | "cellEditorPopupPosition" | "useValueParserForImport" | "getQuickFilterText" | "filterValueGetter" | "floatingFilter" | "suppressFloatingFilterButton" | "dateComponent" | "dateComponentParams" | "getFindText" | "headerComponent" | "headerComponentParams" | "menuTabs" | "columnChooserParams" | "suppressHeaderMenuButton" | "suppressHeaderFilterButton" | "mainMenuItems" | "columnMenuItems" | "contextMenuItems" | "headerCheckboxSelection" | "headerCheckboxSelectionFilteredOnly" | "headerCheckboxSelectionCurrentPageOnly" | "chartDataType" | "pinned" | "initialPinned" | "lockPinned" | "initialPivot" | "pivotIndex" | "initialPivotIndex" | "pivotComparator" | "pivotSort" | "initialPivotSort" | "enablePivot" | "cellStyle" | "cellClass" | "cellClassRules" | "cellRenderer" | "cellRendererParams" | "cellRendererSelector" | "autoHeight" | "wrapText" | "enableCellChangeFlash" | "rowDrag" | "dndSource" | "dndSourceOnRowDrag" | "initialRowGroup" | "rowGroupIndex" | "initialRowGroupIndex" | "enableRowGroup" | "enableValue" | "aggFunc" | "initialAggFunc" | "valueIndex" | "initialValueIndex" | "defaultAggFunc" | "allowedAggFuncs" | "showValuesAs" | "initialShowValuesAs" | "showValuesAsDef" | "enableShowValuesAs" | "rowGroupingHierarchy" | "groupHierarchy" | "showRowGroup" | "sortable" | "initialSort" | "sortIndex" | "initialSortIndex" | "colSpan" | "rowSpan" | "spanRows" | "initialWidth" | "minWidth" | "maxWidth" | "flex" | "initialFlex" | "resizable" | "suppressSizeToFit" | "pivotValueColumn" | "pivotTotalColumnIds" | "suppressSpanHeaderHeight" | "headerName" | "headerNameEditable" | "headerValueGetter" | "headerTooltip" | "headerTooltipValueGetter" | "headerStyle" | "headerClass" | "suppressHeaderKeyboardEvent" | "columnGroupShow" | "toolPanelClass" | "suppressColumnsToolPanel" | "suppressFiltersToolPanel" | "tooltipComponent" | "tooltipComponentParams" | "pivotKeys" | "cellAriaRole" | "wrapHeaderText" | "autoHeaderHeight" | "suppressHeaderContextMenu" | "filterParams" | "floatingFilterComponent" | "floatingFilterComponentParams">, never>`

## SkyAgGridColDef

Type: Type alias

A column definition that validates `cellEditorParams` and `cellRendererParams` against the SKY UX cell types in the column's `type` property. Combine cell types by passing a union of `SkyCellType` values, like `SkyAgGridColDef<SkyCellType.Number | SkyCellType.Validator>`.

SkyAgGridColDef - TypeScript

    type SkyAgGridColDef = Omit<ColDef<TData, TValue>, "type" | "cellEditorParams" | "cellRendererParams"> & { cellEditorParams?: UnionToIntersection<SkyCellEditorParamsByType[T]> | ((params: ICellEditorParams<TData, TValue>) => UnionToIntersection<SkyCellEditorParamsByType[T]>); cellRendererParams?: UnionToIntersection<SkyCellRendererParamsByType<TData, TValue>[T]> | ((params: ICellRendererParams<TData, TValue>) => UnionToIntersection<SkyCellRendererParamsByType<TData, TValue>[T]>); type: T | T[] }

## SkyCellEditorParamsByType

Type: Interface

The parameters that each SKY UX cell type accepts in the [column definition's `cellEditorParams` property](https://www.ag-grid.com/angular-data-grid/column-properties/#reference-editing-cellEditorParams). Cell types that map to `never` do not accept editor parameters. Use `defineSkyAgGridColDef()` to validate `cellEditorParams` against the column's cell type.

SkyCellEditorParamsByType - TypeScript

    interface SkyCellEditorParamsByType {
      skyCellAutocomplete: { skyComponentProperties?: SkyAgGridAutocompleteProperties | SkyAutocompleteProperties };
      skyCellCurrency: { skyComponentProperties?: SkyAgGridCurrencyProperties };
      skyCellCurrencyValidator: { skyComponentProperties?: SkyAgGridCurrencyProperties };
      skyCellDate: { skyComponentProperties?: SkyAgGridDatepickerProperties | SkyDatepickerProperties };
      skyCellLookup: { skyComponentProperties?: SkyAgGridLookupProperties };
      skyCellNumber: { skyComponentProperties?: SkyAgGridNumberProperties };
      skyCellNumberValidator: { skyComponentProperties?: SkyAgGridNumberProperties };
      skyCellRightAligned: never;
      skyCellRowSelector: never;
      skyCellTemplate: never;
      skyCellText: { skyComponentProperties?: SkyAgGridTextProperties };
      skyCellValidator: never;
    }

### Properties

#### `skyCellAutocomplete: { skyComponentProperties?: SkyAgGridAutocompleteProperties | SkyAutocompleteProperties }`

#### `skyCellCurrency: { skyComponentProperties?: SkyAgGridCurrencyProperties }`

#### `skyCellCurrencyValidator: { skyComponentProperties?: SkyAgGridCurrencyProperties }`

#### `skyCellDate: { skyComponentProperties?: SkyAgGridDatepickerProperties | SkyDatepickerProperties }`

#### `skyCellLookup: { skyComponentProperties?: SkyAgGridLookupProperties }`

#### `skyCellNumber: { skyComponentProperties?: SkyAgGridNumberProperties }`

#### `skyCellNumberValidator: { skyComponentProperties?: SkyAgGridNumberProperties }`

#### `skyCellRightAligned: never`

#### `skyCellRowSelector: never`

#### `skyCellTemplate: never`

#### `skyCellText: { skyComponentProperties?: SkyAgGridTextProperties }`

#### `skyCellValidator: never`

## SkyCellRendererParamsByType

Type: Interface

The parameters that each SKY UX cell type accepts in the [column definition's `cellRendererParams` property](https://www.ag-grid.com/angular-data-grid/column-properties/#reference-styling-cellRendererParams). Cell types that map to `never` do not accept renderer parameters. Use `defineSkyAgGridColDef()` to validate `cellRendererParams` against the column's cell type.

SkyCellRendererParamsByType - TypeScript

    interface SkyCellRendererParamsByType {
      skyCellAutocomplete: never;
      skyCellCurrency: { skyComponentProperties?: SkyNumericOptions & SkyAgGridValidatorProperties<TValue, TData> };
      skyCellCurrencyValidator: { skyComponentProperties?: SkyNumericOptions & SkyAgGridValidatorProperties<TValue, TData> };
      skyCellDate: never;
      skyCellLookup: { skyComponentProperties?: SkyAgGridLookupProperties };
      skyCellNumber: { skyComponentProperties?: SkyAgGridValidatorProperties<TValue, TData> };
      skyCellNumberValidator: { skyComponentProperties?: SkyAgGridValidatorProperties<TValue, TData> };
      skyCellRightAligned: never;
      skyCellRowSelector: { label?: string | ((data: TData) => string | Observable<string>) };
      skyCellTemplate: { template: TemplateRef<unknown> | Signal<TemplateRef<unknown> | undefined> };
      skyCellText: { skyComponentProperties?: SkyAgGridValidatorProperties<TValue, TData> };
      skyCellValidator: { skyComponentProperties?: SkyAgGridValidatorProperties<TValue, TData> };
    }

### Properties

#### `skyCellAutocomplete: never`

#### `skyCellCurrency: { skyComponentProperties?: SkyNumericOptions & SkyAgGridValidatorProperties<TValue, TData> }`

#### `skyCellCurrencyValidator: { skyComponentProperties?: SkyNumericOptions & SkyAgGridValidatorProperties<TValue, TData> }`

#### `skyCellDate: never`

#### `skyCellLookup: { skyComponentProperties?: SkyAgGridLookupProperties }`

#### `skyCellNumber: { skyComponentProperties?: SkyAgGridValidatorProperties<TValue, TData> }`

#### `skyCellNumberValidator: { skyComponentProperties?: SkyAgGridValidatorProperties<TValue, TData> }`

#### `skyCellRightAligned: never`

#### `skyCellRowSelector: { label?: string | ((data: TData) => string | Observable<string>) }`

#### `skyCellTemplate: { template: TemplateRef<unknown> | Signal<TemplateRef<unknown> | undefined> }`

#### `skyCellText: { skyComponentProperties?: SkyAgGridValidatorProperties<TValue, TData> }`

#### `skyCellValidator: { skyComponentProperties?: SkyAgGridValidatorProperties<TValue, TData> }`

## SkyCellRendererTemplateContext

Type: Interface

The context provided to the template of a template cell renderer.

SkyCellRendererTemplateContext - TypeScript

    interface SkyCellRendererTemplateContext {
      row: object | undefined;
      value: unknown;
    }

### Properties

#### `row: object | undefined`

The row's data.

#### `value: unknown`

The cell's value.

SKY UX test harnesses are built upon Angular CDK component harnesses. For more information see the [Angular CDK component harness documentation](https://material.angular.io/cdk/test-harnesses/overview).

## SkyAgGridWrapperHarness

Type: Class

`import { SkyAgGridWrapperHarness } from '@skyux/ag-grid/testing';`

Harness for interacting with SKY UX AG Grid components in tests. Add `provideSkyAgGridTesting()` to the spec's providers so the harness can wait for the grid to finish rendering; without it, render-readiness waits are skipped.

### Methods

#### `getDisplayedCellValues(columnId: string): Promise<string[]>`

Retrieves the formatted values of a column for the rows the grid currently displays, in display order.

#### Parameters

##### `columnId: string`

The ID of the column.

#### Returns

`Promise<string[]>`

#### `getDisplayedColumnHeaderNames(): Promise<string[]>`

Retrieves the header names of the currently displayed columns.

#### Returns

`Promise<string[]>`

#### `getDisplayedColumnIds(): Promise<string[]>`

Retrieves the IDs of the currently displayed columns.

#### Returns

`Promise<string[]>`

#### `getRowInlineDelete(rowId: string): Promise<SkyInlineDeleteHarness | null>`

Gets the inline delete confirmation shown for a row by the `skyAgGridRowDelete` directive, or `null` if the row is not showing one.

#### Parameters

##### `rowId: string`

The ID of the row.

#### Returns

`Promise<SkyInlineDeleteHarness | null>`

#### `isGridReady(): Promise<boolean>`

Checks whether the grid is ready.

#### Returns

`Promise<boolean>`

#### `waitUntilRendered(action?: () => void | Promise<void>): Promise<void>`

Waits until the grid finishes rendering. Use this instead of `fixture.whenStable()`, since AG Grid renders outside the Angular zone. Requires `provideSkyAgGridTesting()`; without it, this resolves without waiting.

#### Parameters

##### `action?: () => void | Promise<void>`

An action that causes the grid to render again, such as entering search text. When provided, the action runs first, and this waits for the render it causes.

#### Returns

`Promise<void>`

#### `SkyAgGridWrapperHarness.with(filters: SkyAgGridWrapperHarnessFilters): HarnessPredicate<SkyAgGridWrapperHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyAgGridWrapperHarness` that meets certain criteria

#### Parameters

##### `filters: SkyAgGridWrapperHarnessFilters`

#### Returns

`HarnessPredicate<SkyAgGridWrapperHarness>`

## SkyAgGridWrapperHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkyAgGridWrapperHarness` instances.

SkyAgGridWrapperHarnessFilters - TypeScript

    interface SkyAgGridWrapperHarnessFilters {
      dataSkyId?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## provideSkyAgGridTesting

Type: Function Preview

Configures every grid built through `SkyAgGridService` to disable AG Grid's row/column virtualization and to opt out of AG Grid's Angular test-zone detection while the test is running, so grid work completes without hanging `whenStable()`. The previous test-zone setting is restored when the test's injector is destroyed, so specs that don't opt in aren't affected by ones that do. Add to the spec's `TestBed.configureTestingModule` providers.

### Example

provideSkyAgGridTesting example - TypeScript

    TestBed.configureTestingModule({

provideSkyAgGridTesting - TypeScript

    function provideSkyAgGridTesting(): Provider[]

## Code Examples

### Basic setup (without data manager)

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { SkyAgGridModule, SkyAgGridService, SkyCellType } from '@skyux/ag-grid';

import { AgGridAngular } from 'ag-grid-angular';
import { AllCommunityModule, ColDef, GridOptions, ModuleRegistry, ValueFormatterParams } from 'ag-grid-community';

import { ContextMenuComponent } from './context-menu.component';
import { AG_GRID_DEMO_DATA, AgGridDemoRow } from './data';

ModuleRegistry.registerModules([AllCommunityModule]);

/**
 * @title Basic setup (without data manager)
 */
@Component({
  selector: 'app-ag-grid-data-grid-basic-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [AgGridAngular, SkyAgGridModule],
})
export class AgGridDataGridBasicExampleComponent {
  protected gridData = AG_GRID_DEMO_DATA;
  protected gridOptions: GridOptions;

  #columnDefs: ColDef[] = [
    {
      colId: 'context',
      maxWidth: 50,
      sortable: false,
      cellRenderer: ContextMenuComponent,
    },
    {
      field: 'name',
      headerName: 'Name',
    },
    {
      field: 'age',
      headerName: 'Age',
      type: SkyCellType.Number,
      maxWidth: 60,
    },
    {
      field: 'startDate',
      headerName: 'Start date',
      type: SkyCellType.Date,
      sort: 'asc',
    },
    {
      field: 'endDate',
      headerName: 'End date',
      type: SkyCellType.Date,
      valueFormatter: (params: ValueFormatterParams<AgGridDemoRow, Date>) => this.#endDateFormatter(params),
    },
    {
      field: 'department',
      headerName: 'Department',
      type: SkyCellType.Autocomplete,
    },
    {
      field: 'jobTitle',
      headerName: 'Title',
      type: SkyCellType.Autocomplete,
    },
  ];

  readonly #agGridSvc = inject(SkyAgGridService);

  constructor() {
    const gridOptions: GridOptions = {
      columnDefs: this.#columnDefs,
      rowSelection: { mode: 'singleRow' },
    };

    this.gridOptions = this.#agGridSvc.getGridOptions({
      gridOptions,
    });
  }

  #endDateFormatter(params: ValueFormatterParams<AgGridDemoRow, Date>): string {
    return params.value
      ? params.value.toLocaleDateString('en-us', {
          year: 'numeric',
          month: '2-digit',
          day: '2-digit',
        })
      : 'N/A';
  }
}
```

#### context-menu.component.html

```html
<sky-dropdown buttonType="context-menu" [label]="contextMenuAriaLabel">
  <sky-dropdown-menu>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="deleteAriaLabel" (click)="actionClicked('Delete')">Delete</button>
    </sky-dropdown-item>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="markInactiveAriaLabel" (click)="actionClicked('Mark inactive')">
        Mark inactive
      </button>
    </sky-dropdown-item>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="moreInfoAriaLabel" (click)="actionClicked('More info')">
        More info
      </button>
    </sky-dropdown-item>
  </sky-dropdown-menu>
</sky-dropdown>
```

#### context-menu.component.ts

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyDropdownModule } from '@skyux/popovers';

import { ICellRendererAngularComp } from 'ag-grid-angular';
import { ICellRendererParams } from 'ag-grid-community';

import { AgGridDemoRow } from './data';

@Component({
  selector: 'app-context-menu',
  templateUrl: './context-menu.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [SkyDropdownModule],
})
export class ContextMenuComponent implements ICellRendererAngularComp {
  public contextMenuAriaLabel = '';
  public deleteAriaLabel = '';
  public markInactiveAriaLabel = '';
  public moreInfoAriaLabel = '';

  #name: string | undefined;

  public agInit(params: ICellRendererParams<AgGridDemoRow>): void {
    this.#name = params.data?.name;
    this.contextMenuAriaLabel = `Context menu for ${this.#name}`;
    this.deleteAriaLabel = `Delete ${this.#name}`;
    this.markInactiveAriaLabel = `Mark ${this.#name} inactive`;
    this.moreInfoAriaLabel = `More info for ${this.#name}`;
  }

  public refresh(): boolean {
    return false;
  }

  protected actionClicked(action: string): void {
    alert(`${action} clicked for ${this.#name}`);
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

export interface AgGridDemoRow {
  selected?: boolean;
  name: string;
  age: number;
  startDate: Date;
  endDate?: Date;
  department: AutocompleteOption;
  jobTitle?: AutocompleteOption;
}

export const AG_GRID_DEMO_DATA = [
  {
    name: 'Billy Bob',
    age: 55,
    startDate: new Date('12/1/1994'),
    department: DEPARTMENTS[3],
    jobTitle: JOB_TITLES['Customer Support'][1],
  },
  {
    name: 'Jane Deere',
    age: 33,
    startDate: new Date('7/15/2009'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][2],
  },
  {
    name: 'John Doe',
    age: 38,
    startDate: new Date('9/1/2017'),
    endDate: new Date('9/30/2017'),
    department: DEPARTMENTS[1],
  },
  {
    name: 'David Smith',
    age: 51,
    startDate: new Date('1/1/2012'),
    endDate: new Date('6/15/2018'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][4],
  },
  {
    name: 'Emily Johnson',
    age: 41,
    startDate: new Date('1/15/2014'),
    department: DEPARTMENTS[0],
    jobTitle: JOB_TITLES['Marketing'][2],
  },
  {
    name: 'Nicole Davidson',
    age: 22,
    startDate: new Date('11/1/2019'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][0],
  },
  {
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
<sky-ag-grid-wrapper data-sky-id="basic-grid">
  <ag-grid-angular [gridOptions]="gridOptions" [rowData]="gridData" />
</sky-ag-grid-wrapper>
```

#### example.component.spec.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { SkyAgGridWrapperHarness, provideSkyAgGridTesting } from '@skyux/ag-grid/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyDropdownHarness } from '@skyux/popovers/testing';

import { AgGridDataGridBasicExampleComponent } from './example.component';

describe('AG Grid data grid basic example', () => {
  async function setupTest(): Promise<{
    gridHarness: SkyAgGridWrapperHarness;
    loader: HarnessLoader;
  }> {
    await TestBed.configureTestingModule({
      imports: [AgGridDataGridBasicExampleComponent],
      providers: [provideSkyAgGridTesting(), provideNoopSkyAnimations()],
    }).compileComponents();

    const fixture = TestBed.createComponent(AgGridDataGridBasicExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    fixture.detectChanges();

    const gridHarness = await loader.getHarness(SkyAgGridWrapperHarness.with({ dataSkyId: 'basic-grid' }));
    // AG Grid renders outside the Angular zone, so wait on the harness rather than `whenStable()`.
    await gridHarness.waitUntilRendered();

    return { gridHarness, loader };
  }

  it('should render the grid sorted by start date', async () => {
    const { gridHarness } = await setupTest();

    await expectAsync(gridHarness.getDisplayedColumnHeaderNames()).toBeResolvedTo([
      '',
      'Name',
      'Age',
      'Start date',
      'End date',
      'Department',
      'Title',
    ]);
    await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo([
      'Billy Bob',
      'Jane Deere',
      'David Smith',
      'Emily Johnson',
      'John Doe',
      'Nicole Davidson',
      'Carl Roberts',
    ]);
    await expectAsync(gridHarness.getDisplayedCellValues('endDate')).toBeResolvedTo([
      'N/A',
      'N/A',
      '06/15/2018',
      'N/A',
      '09/30/2017',
      'N/A',
      'N/A',
    ]);
  });

  it('should alert when a context menu action is clicked', async () => {
    const { loader } = await setupTest();
    const alertSpy = spyOn(window, 'alert');

    const contextMenu = await loader.getHarness(
      SkyDropdownHarness.with({
        selector: '.ag-row[row-index="0"] sky-dropdown',
      }),
    );
    await contextMenu.clickDropdownButton();

    const menu = await contextMenu.getDropdownMenu();
    const items = await menu.getItems();
    await expectAsync(Promise.all(items.map((item) => item.getText()))).toBeResolvedTo([
      'Delete',
      'Mark inactive',
      'More info',
    ]);

    await (await menu.getItem({ text: 'Delete' })).click();

    expect(alertSpy).toHaveBeenCalledWith('Delete clicked for Billy Bob');
  });
});
```

### Basic multiselect setup (without data manager)

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { SkyAgGridModule, SkyAgGridService, SkyCellType, defineSkyAgGridColDef } from '@skyux/ag-grid';

import { AgGridAngular } from 'ag-grid-angular';
import { AllCommunityModule, ColDef, GridOptions, ModuleRegistry, ValueFormatterParams } from 'ag-grid-community';
import { of } from 'rxjs';

import { ContextMenuComponent } from './context-menu.component';
import { AG_GRID_DEMO_DATA, AgGridDemoRow } from './data';

ModuleRegistry.registerModules([AllCommunityModule]);

/**
 * @title Basic multiselect setup (without data manager)
 */
@Component({
  selector: 'app-ag-grid-data-grid-basic-multiselect-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [AgGridAngular, SkyAgGridModule],
})
export class AgGridDataGridBasicMultiselectExampleComponent {
  // Copy the rows because the row selector writes the `selected` field back to each row.
  protected gridData = AG_GRID_DEMO_DATA.map((row) => ({ ...row }));
  protected gridOptions: GridOptions;

  #columnDefs: ColDef[] = [
    defineSkyAgGridColDef({
      field: 'selected',
      type: SkyCellType.RowSelector,
      cellRendererParams: {
        // Could be a SkyAppResourcesService.getString call that returns an observable.
        label: (data: AgGridDemoRow) => of(`Select ${data.name}`),
      },
    }),
    {
      colId: 'context',
      maxWidth: 50,
      sortable: false,
      cellRenderer: ContextMenuComponent,
    },
    {
      field: 'name',
      headerName: 'Name',
    },
    {
      field: 'age',
      headerName: 'Age',
      type: SkyCellType.Number,
      maxWidth: 60,
    },
    {
      field: 'startDate',
      headerName: 'Start date',
      type: SkyCellType.Date,
      sort: 'asc',
    },
    {
      field: 'endDate',
      headerName: 'End date',
      type: SkyCellType.Date,
      valueFormatter: (params: ValueFormatterParams<AgGridDemoRow, Date>) => this.#endDateFormatter(params),
    },
    {
      field: 'department',
      headerName: 'Department',
      type: SkyCellType.Autocomplete,
    },
    {
      field: 'jobTitle',
      headerName: 'Title',
      type: SkyCellType.Autocomplete,
    },
  ];

  readonly #agGridSvc = inject(SkyAgGridService);

  constructor() {
    const gridOptions: GridOptions = {
      columnDefs: this.#columnDefs,
    };

    this.gridOptions = this.#agGridSvc.getGridOptions({
      gridOptions,
    });
  }

  #endDateFormatter(params: ValueFormatterParams<AgGridDemoRow, Date>): string {
    return params.value
      ? params.value.toLocaleDateString('en-us', {
          year: 'numeric',
          month: '2-digit',
          day: '2-digit',
        })
      : 'N/A';
  }
}
```

#### context-menu.component.html

```html
<sky-dropdown buttonType="context-menu" [label]="contextMenuAriaLabel">
  <sky-dropdown-menu>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="deleteAriaLabel" (click)="actionClicked('Delete')">Delete</button>
    </sky-dropdown-item>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="markInactiveAriaLabel" (click)="actionClicked('Mark inactive')">
        Mark inactive
      </button>
    </sky-dropdown-item>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="moreInfoAriaLabel" (click)="actionClicked('More info')">
        More info
      </button>
    </sky-dropdown-item>
  </sky-dropdown-menu>
</sky-dropdown>
```

#### context-menu.component.ts

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyDropdownModule } from '@skyux/popovers';

import { ICellRendererAngularComp } from 'ag-grid-angular';
import { ICellRendererParams } from 'ag-grid-community';

import { AgGridDemoRow } from './data';

@Component({
  selector: 'app-context-menu',
  templateUrl: './context-menu.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [SkyDropdownModule],
})
export class ContextMenuComponent implements ICellRendererAngularComp {
  public contextMenuAriaLabel = '';
  public deleteAriaLabel = '';
  public markInactiveAriaLabel = '';
  public moreInfoAriaLabel = '';

  #name: string | undefined;

  public agInit(params: ICellRendererParams<AgGridDemoRow>): void {
    this.#name = params.data?.name;
    this.contextMenuAriaLabel = `Context menu for ${this.#name}`;
    this.deleteAriaLabel = `Delete ${this.#name}`;
    this.markInactiveAriaLabel = `Mark ${this.#name} inactive`;
    this.moreInfoAriaLabel = `More info for ${this.#name}`;
  }

  public refresh(): boolean {
    return false;
  }

  protected actionClicked(action: string): void {
    alert(`${action} clicked for ${this.#name}`);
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

export interface AgGridDemoRow {
  selected?: boolean;
  name: string;
  age: number;
  startDate: Date;
  endDate?: Date;
  department: AutocompleteOption;
  jobTitle?: AutocompleteOption;
}

export const AG_GRID_DEMO_DATA = [
  {
    selected: false,
    name: 'Billy Bob',
    age: 55,
    startDate: new Date('12/1/1994'),
    department: DEPARTMENTS[3],
    jobTitle: JOB_TITLES['Customer Support'][1],
  },
  {
    selected: false,
    name: 'Jane Deere',
    age: 33,
    startDate: new Date('7/15/2009'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][2],
  },
  {
    selected: false,
    name: 'John Doe',
    age: 38,
    startDate: new Date('9/1/2017'),
    endDate: new Date('9/30/2017'),
    department: DEPARTMENTS[1],
  },
  {
    selected: false,
    name: 'David Smith',
    age: 51,
    startDate: new Date('1/1/2012'),
    endDate: new Date('6/15/2018'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][4],
  },
  {
    selected: true,
    name: 'Emily Johnson',
    age: 41,
    startDate: new Date('1/15/2014'),
    department: DEPARTMENTS[0],
    jobTitle: JOB_TITLES['Marketing'][2],
  },
  {
    selected: false,
    name: 'Nicole Davidson',
    age: 22,
    startDate: new Date('11/1/2019'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][0],
  },
  {
    selected: false,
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
<sky-ag-grid-wrapper data-sky-id="basic-multiselect-grid">
  <ag-grid-angular [gridOptions]="gridOptions" [rowData]="gridData" />
</sky-ag-grid-wrapper>
```

#### example.component.spec.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { SkyAgGridWrapperHarness, provideSkyAgGridTesting } from '@skyux/ag-grid/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyCheckboxHarness } from '@skyux/forms/testing';
import { SkyDropdownHarness } from '@skyux/popovers/testing';

import { AgGridDataGridBasicMultiselectExampleComponent } from './example.component';

describe('AG Grid basic multiselect example', () => {
  async function setupTest(): Promise<{
    gridHarness: SkyAgGridWrapperHarness;
    loader: HarnessLoader;
  }> {
    await TestBed.configureTestingModule({
      imports: [AgGridDataGridBasicMultiselectExampleComponent],
      providers: [provideSkyAgGridTesting(), provideNoopSkyAnimations()],
    }).compileComponents();

    const fixture = TestBed.createComponent(AgGridDataGridBasicMultiselectExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    fixture.detectChanges();

    const gridHarness = await loader.getHarness(SkyAgGridWrapperHarness.with({ dataSkyId: 'basic-multiselect-grid' }));
    // AG Grid renders outside the Angular zone, so wait on the harness rather than `whenStable()`.
    await gridHarness.waitUntilRendered();

    return { gridHarness, loader };
  }

  async function getRowCheckbox(loader: HarnessLoader, rowIndex: number): Promise<SkyCheckboxHarness> {
    return await loader.getHarness(
      SkyCheckboxHarness.with({
        dataSkyId: 'row-checkbox',
        ancestor: `.ag-row[row-index="${rowIndex}"]`,
      }),
    );
  }

  async function getCheckedRowLabels(loader: HarnessLoader): Promise<string[]> {
    const rowCheckboxes = await loader.getAllHarnesses(SkyCheckboxHarness.with({ dataSkyId: 'row-checkbox' }));
    const checkedLabels: string[] = [];

    for (const checkbox of rowCheckboxes) {
      if (await checkbox.isChecked()) {
        checkedLabels.push((await checkbox.getLabelText()) ?? '');
      }
    }

    return checkedLabels;
  }

  it('should render the grid sorted by start date', async () => {
    const { gridHarness } = await setupTest();

    await expectAsync(gridHarness.getDisplayedColumnHeaderNames()).toBeResolvedTo([
      '',
      '',
      'Name',
      'Age',
      'Start date',
      'End date',
      'Department',
      'Title',
    ]);
    await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo([
      'Billy Bob',
      'Jane Deere',
      'David Smith',
      'Emily Johnson',
      'John Doe',
      'Nicole Davidson',
      'Carl Roberts',
    ]);
  });

  it('should select rows with the row and header checkboxes', async () => {
    const { loader } = await setupTest();
    const emilyCheckbox = await getRowCheckbox(loader, 3);
    const johnCheckbox = await getRowCheckbox(loader, 4);

    await expectAsync(emilyCheckbox.getLabelText()).toBeResolvedTo('Select Emily Johnson');
    await expectAsync(emilyCheckbox.isChecked()).toBeResolvedTo(true);

    await johnCheckbox.check();
    await emilyCheckbox.uncheck();
    await expectAsync(getCheckedRowLabels(loader)).toBeResolvedTo(['Select John Doe']);

    const headerCheckbox = await loader.getHarness(SkyCheckboxHarness.with({ dataSkyId: 'header-row-selector' }));
    await headerCheckbox.check();
    expect((await getCheckedRowLabels(loader)).length).toBe(7);

    await headerCheckbox.uncheck();
    await expectAsync(getCheckedRowLabels(loader)).toBeResolvedTo([]);
  });

  it('should alert when a context menu action is clicked', async () => {
    const { loader } = await setupTest();
    const alertSpy = spyOn(window, 'alert');

    const contextMenu = await loader.getHarness(
      SkyDropdownHarness.with({
        selector: '.ag-row[row-index="0"] sky-dropdown',
      }),
    );
    await contextMenu.clickDropdownButton();

    const menu = await contextMenu.getDropdownMenu();
    const items = await menu.getItems();
    await expectAsync(Promise.all(items.map((item) => item.getText()))).toBeResolvedTo([
      'Delete',
      'Mark inactive',
      'More info',
    ]);

    await (await menu.getItem({ text: 'Delete' })).click();

    expect(alertSpy).toHaveBeenCalledWith('Delete clicked for Billy Bob');
  });
});
```

### Data manager setup

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { SkyDataManagerModule, SkyDataManagerService, SkyDataManagerState } from '@skyux/data-manager';
import { SkyFilterBarModule, SkyFilterItemLookupSearchAsyncArgs } from '@skyux/filter-bar';
import { SkyListSummaryModule } from '@skyux/lists';

import { map } from 'rxjs';

import { AG_GRID_DEMO_DATA } from './data';
import { ExampleService } from './example.service';
import { SalesModalComponent } from './sales-modal.component';
import { ViewGridComponent } from './view-grid.component';

const SOURCE_ID = 'data_grid_data_manager_example_id';

/**
 * @title Data manager setup
 */
@Component({
  selector: 'app-ag-grid-data-grid-data-manager-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  providers: [SkyDataManagerService],
  imports: [SkyDataManagerModule, SkyFilterBarModule, SkyListSummaryModule, ViewGridComponent],
})
export class AgGridDataGridDataManagerExampleComponent {
  protected items = AG_GRID_DEMO_DATA;
  protected salesModal = SalesModalComponent;

  readonly #dataManagerSvc = inject(SkyDataManagerService);
  readonly #exampleSvc = inject(ExampleService);

  protected readonly recordCount = toSignal(
    this.#dataManagerSvc.getDataSummaryUpdates(SOURCE_ID).pipe(map((summary) => summary.itemsMatching)),
    { initialValue: 0 },
  );

  constructor() {
    this.#dataManagerSvc.initDataManager({
      activeViewId: 'dataGridWithDataManagerView',
      dataManagerConfig: {
        sortOptions: [
          {
            id: 'az',
            label: 'Name (A - Z)',
            descending: false,
            propertyName: 'name',
          },
          {
            id: 'za',
            label: 'Name (Z - A)',
            descending: true,
            propertyName: 'name',
          },
        ],
      },
      defaultDataState: new SkyDataManagerState({
        filterData: {
          filters: {},
        },
        views: [
          {
            viewId: 'dataGridWithDataManagerView',
            displayedColumnIds: ['context', 'name', 'age', 'startDate', 'endDate', 'department', 'jobTitle'],
          },
        ],
      }),
    });
  }

  public onJobTitleSearchAsync(args: SkyFilterItemLookupSearchAsyncArgs): void {
    // In a real-world application the search service might return an Observable
    // created by calling HttpClient.get(). Assigning that Observable to the result
    // allows the lookup component to cancel the web request if it does not complete
    // before the user searches again.
    args.result = this.#exampleSvc.search(args.searchText);
  }
}
```

#### context-menu.component.html

```html
<sky-dropdown buttonType="context-menu" [label]="contextMenuAriaLabel">
  <sky-dropdown-menu>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="deleteAriaLabel" (click)="actionClicked('Delete')">Delete</button>
    </sky-dropdown-item>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="markInactiveAriaLabel" (click)="actionClicked('Mark inactive')">
        Mark inactive
      </button>
    </sky-dropdown-item>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="moreInfoAriaLabel" (click)="actionClicked('More info')">
        More info
      </button>
    </sky-dropdown-item>
  </sky-dropdown-menu>
</sky-dropdown>
```

#### context-menu.component.ts

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyDropdownModule } from '@skyux/popovers';

import { ICellRendererAngularComp } from 'ag-grid-angular';
import { ICellRendererParams } from 'ag-grid-community';

import { AgGridDemoRow } from './data';

@Component({
  selector: 'app-context-menu',
  templateUrl: './context-menu.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [SkyDropdownModule],
})
export class ContextMenuComponent implements ICellRendererAngularComp {
  public contextMenuAriaLabel = '';
  public deleteAriaLabel = '';
  public markInactiveAriaLabel = '';
  public moreInfoAriaLabel = '';

  #name: string | undefined;

  public agInit(params: ICellRendererParams<AgGridDemoRow>): void {
    this.#name = params.data?.name;
    this.contextMenuAriaLabel = `Context menu for ${this.#name}`;
    this.deleteAriaLabel = `Delete ${this.#name}`;
    this.markInactiveAriaLabel = `Mark ${this.#name} inactive`;
    this.moreInfoAriaLabel = `More info for ${this.#name}`;
  }

  public refresh(): boolean {
    return false;
  }

  protected actionClicked(action: string): void {
    alert(`${action} clicked for ${this.#name}`);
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

export interface AgGridDemoRow {
  id: string;
  selected?: boolean;
  name: string;
  age: number;
  startDate: Date;
  endDate?: Date;
  department: AutocompleteOption;
  jobTitle?: AutocompleteOption;
}

export const AG_GRID_DEMO_DATA: AgGridDemoRow[] = [
  {
    id: '4b7f07b6-d8d3-41cd-84ad-f3ed51cee5c0',
    name: 'Billy Bob',
    age: 55,
    startDate: new Date('12/1/1994'),
    department: DEPARTMENTS[3],
    jobTitle: JOB_TITLES['Customer Support'][1],
  },
  {
    id: 'aea50a38-aa1e-44e0-94b5-52d3f577767f',
    name: 'Jane Deere',
    age: 33,
    startDate: new Date('7/15/2009'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][2],
  },
  {
    id: 'e74afbe4-5016-4a20-9803-30a301835c4f',
    name: 'John Doe',
    age: 38,
    startDate: new Date('9/1/2017'),
    endDate: new Date('9/30/2017'),
    department: DEPARTMENTS[1],
    jobTitle: JOB_TITLES['Sales'][1],
  },
  {
    id: '0274faf9-388e-497d-bced-f2bef3eafcfd',
    name: 'David Smith',
    age: 51,
    startDate: new Date('1/1/2012'),
    endDate: new Date('6/15/2018'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][4],
  },
  {
    id: '09b7da69-0272-4fe0-ace3-658a6d8f175c',
    selected: true,
    name: 'Emily Johnson',
    age: 41,
    startDate: new Date('1/15/2014'),
    department: DEPARTMENTS[0],
    jobTitle: JOB_TITLES['Marketing'][2],
  },
  {
    id: '3accf076-fff1-4229-bad3-7d2d42d2c42a',
    name: 'Nicole Davidson',
    age: 22,
    startDate: new Date('11/1/2019'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][0],
  },
  {
    id: 'a8456cf4-4f8d-40ee-a91a-ece9c2327fe4',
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
<sky-data-manager data-sky-id="employees-data-manager">
  <sky-data-manager-toolbar>
    <sky-filter-bar data-sky-id="employees-filter-bar" skyDataManagerFilterController>
      <sky-filter-item-modal
        filterId="hideSales"
        labelText="Hide sales"
        modalSize="small"
        [modalComponent]="salesModal"
      />
      <sky-filter-item-lookup
        filterId="jobTitle"
        labelText="Job title"
        searchDescriptorProperty="name"
        searchIdProperty="id"
        (searchAsync)="onJobTitleSearchAsync($event)"
      />
    </sky-filter-bar>
    <sky-list-summary data-sky-id="employees-summary">
      <sky-list-summary-item [labelText]="recordCount() === 1 ? 'Record' : 'Records'" [value]="recordCount()" />
    </sky-list-summary>
  </sky-data-manager-toolbar>
  <app-view-grid [items]="items" />
</sky-data-manager>
```

#### example.component.spec.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { SkyAgGridWrapperHarness, provideSkyAgGridTesting } from '@skyux/ag-grid/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyDataManagerHarness, SkyDataManagerToolbarHarness } from '@skyux/data-manager/testing';
import { SkyFilterBarHarness } from '@skyux/filter-bar/testing';
import { SkyButtonHarness, SkyCheckboxHarness } from '@skyux/forms/testing';
import { SkyListSummaryHarness } from '@skyux/lists/testing';
import { SkySelectionModalHarness } from '@skyux/lookup/testing';
import { SkyConfirmHarness } from '@skyux/modals/testing';
import { SkyDropdownHarness } from '@skyux/popovers/testing';

import { of } from 'rxjs';

import { JOB_TITLES } from './data';
import { AgGridDataGridDataManagerExampleComponent } from './example.component';
import { ExampleService } from './example.service';

describe('Data grid with data manager example', () => {
  async function setupTest(): Promise<{
    docLoader: HarnessLoader;
    filterBarHarness: SkyFilterBarHarness;
    gridHarness: SkyAgGridWrapperHarness;
    loader: HarnessLoader;
    toolbarHarness: SkyDataManagerToolbarHarness;
  }> {
    // In a real-world application the search service would make a web request,
    // which should be avoided in unit tests.
    const mockSvc = jasmine.createSpyObj<ExampleService>('ExampleService', ['search']);
    mockSvc.search.and.callFake((searchText) => {
      const items = Object.values(JOB_TITLES)
        .flat()
        .filter((job) => job.name.toUpperCase().includes(searchText.toUpperCase()));

      return of({ hasMore: false, items, totalCount: items.length });
    });

    await TestBed.configureTestingModule({
      imports: [AgGridDataGridDataManagerExampleComponent],
      providers: [
        provideSkyAgGridTesting(),
        provideNoopSkyAnimations(),
        { provide: ExampleService, useValue: mockSvc },
      ],
    }).compileComponents();

    const fixture = TestBed.createComponent(AgGridDataGridDataManagerExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const docLoader = TestbedHarnessEnvironment.documentRootLoader(fixture);

    const dataManagerHarness = await loader.getHarness(
      SkyDataManagerHarness.with({ dataSkyId: 'employees-data-manager' }),
    );
    const dataViewHarness = await dataManagerHarness.getView({
      viewId: 'dataGridWithDataManagerView',
    });
    const gridHarness = await dataViewHarness.queryHarness(
      SkyAgGridWrapperHarness.with({ dataSkyId: 'employees-grid' }),
    );

    // AG Grid renders outside the Angular zone, so wait for its first render
    // before inspecting the grid's cells.
    await gridHarness.waitUntilRendered();

    return {
      docLoader,
      filterBarHarness: await loader.getHarness(SkyFilterBarHarness.with({ dataSkyId: 'employees-filter-bar' })),
      gridHarness,
      loader,
      toolbarHarness: await dataManagerHarness.getToolbar(),
    };
  }

  async function getRecordCount(loader: HarnessLoader): Promise<string> {
    const listSummaryHarness = await loader.getHarness(SkyListSummaryHarness.with({ dataSkyId: 'employees-summary' }));
    const [summaryItem] = await listSummaryHarness.getSummaryItems();

    return `${await summaryItem.getValueText()} ${await summaryItem.getLabelText()}`;
  }

  async function setHideSales(
    docLoader: HarnessLoader,
    filterBarHarness: SkyFilterBarHarness,
    buttonDataSkyId: 'apply-button' | 'cancel-button',
  ): Promise<void> {
    await (await filterBarHarness.getItem({ filterId: 'hideSales' })).click();
    await (await docLoader.getHarness(SkyCheckboxHarness.with({ dataSkyId: 'hide-sales-checkbox' }))).check();

    await (await docLoader.getHarness(SkyButtonHarness.with({ dataSkyId: buttonDataSkyId }))).click();
  }

  it('should render employees sorted by start date', async () => {
    const { gridHarness, loader } = await setupTest();

    await expectAsync(gridHarness.getDisplayedColumnHeaderNames()).toBeResolvedTo([
      '',
      'Name',
      'Age',
      'Start date',
      'End date',
      'Department',
      'Title',
    ]);
    await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo([
      'Billy Bob',
      'Jane Deere',
      'David Smith',
      'Emily Johnson',
      'John Doe',
      'Nicole Davidson',
      'Carl Roberts',
    ]);
    await expectAsync(getRecordCount(loader)).toBeResolvedTo('7 Records');
  });

  it('should alert when a context menu action is clicked', async () => {
    const { loader } = await setupTest();
    const alertSpy = spyOn(window, 'alert');

    const contextMenu = await loader.getHarness(
      SkyDropdownHarness.with({
        selector: '.ag-row[row-index="0"] sky-dropdown',
      }),
    );
    await contextMenu.clickDropdownButton();

    const menu = await contextMenu.getDropdownMenu();
    const items = await menu.getItems();
    await expectAsync(Promise.all(items.map((item) => item.getText()))).toBeResolvedTo([
      'Delete',
      'Mark inactive',
      'More info',
    ]);

    await (await menu.getItem({ text: 'Mark inactive' })).click();
    expect(alertSpy).toHaveBeenCalledWith('Mark inactive clicked for Billy Bob');
  });

  it('should search employees by name', async () => {
    const { gridHarness, loader, toolbarHarness } = await setupTest();
    const searchHarness = await toolbarHarness.getSearch();

    await gridHarness.waitUntilRendered(() => searchHarness?.enterText('JO'));

    await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo(['Emily Johnson', 'John Doe']);
    await expectAsync(getRecordCount(loader)).toBeResolvedTo('2 Records');

    await gridHarness.waitUntilRendered(() => searchHarness?.clear());

    await expectAsync(getRecordCount(loader)).toBeResolvedTo('7 Records');
  });

  it('should hide columns deselected in the column picker', async () => {
    const { gridHarness, toolbarHarness } = await setupTest();

    const columnPicker = await toolbarHarness.openColumnPicker();
    await (await columnPicker.getColumn({ titleText: 'Age' })).deselect();
    await (await columnPicker.getColumn({ titleText: 'Department' })).deselect();
    await gridHarness.waitUntilRendered(() => columnPicker.saveAndClose());

    await expectAsync(gridHarness.getDisplayedColumnHeaderNames()).toBeResolvedTo([
      '',
      'Name',
      'Start date',
      'End date',
      'Title',
    ]);
  });

  describe('filters', () => {
    it('should hide sales employees', async () => {
      const { docLoader, filterBarHarness, gridHarness } = await setupTest();

      await gridHarness.waitUntilRendered(() => setHideSales(docLoader, filterBarHarness, 'apply-button'));

      await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo([
        'Billy Bob',
        'Jane Deere',
        'David Smith',
        'Emily Johnson',
        'Nicole Davidson',
        'Carl Roberts',
      ]);
    });

    it('should not apply the sales filter when the modal is cancelled', async () => {
      const { docLoader, filterBarHarness, loader } = await setupTest();

      await setHideSales(docLoader, filterBarHarness, 'cancel-button');

      await expectAsync(filterBarHarness.hasActiveFilters()).toBeResolvedTo(false);
      await expectAsync(getRecordCount(loader)).toBeResolvedTo('7 Records');
    });

    it('should filter employees by job title and clear filters', async () => {
      const { docLoader, filterBarHarness, gridHarness, loader } = await setupTest();

      await (await filterBarHarness.getItem({ filterId: 'jobTitle' })).click();

      const selectionModal = await docLoader.getHarness(SkySelectionModalHarness);
      await selectionModal.enterSearchText('software engineer');
      await selectionModal.selectSearchResult({
        contentText: /^(Software|Principal Software) Engineer$/,
      });
      await gridHarness.waitUntilRendered(() => selectionModal.saveAndClose());

      await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo(['Jane Deere', 'Nicole Davidson']);

      await filterBarHarness.clickClearFilters();
      const confirmHarness = await docLoader.getHarness(SkyConfirmHarness);
      await gridHarness.waitUntilRendered(() => confirmHarness.clickCustomButton({ text: 'Clear values' }));

      await expectAsync(filterBarHarness.hasActiveFilters()).toBeResolvedTo(false);
      await expectAsync(getRecordCount(loader)).toBeResolvedTo('7 Records');
    });
  });
});
```

#### example.service.spec.ts

```typescript
import { TestBed, fakeAsync, tick } from '@angular/core/testing';
import { SkyFilterItemLookupSearchAsyncResult } from '@skyux/filter-bar';

import { ExampleService } from './example.service';

describe('Data grid data manager example service', () => {
  function search(searchText: string): SkyFilterItemLookupSearchAsyncResult | undefined {
    let result: SkyFilterItemLookupSearchAsyncResult | undefined;

    TestBed.inject(ExampleService)
      .search(searchText)
      .subscribe((value) => (result = value));

    // The service simulates network latency.
    expect(result).toBeUndefined();
    tick(800);

    return result;
  }

  it('should return job titles that match the search text regardless of case', fakeAsync(() => {
    expect(search('SOFTWARE engineer')).toEqual({
      hasMore: false,
      items: [
        { id: '6', name: 'Software Engineer' },
        { id: '7', name: 'Senior Software Engineer' },
        { id: '8', name: 'Principal Software Engineer' },
      ],
      totalCount: 3,
    });
  }));

  it('should return every job title when the search text is empty', fakeAsync(() => {
    expect(search('')?.totalCount).toBe(13);
  }));

  it('should return no job titles when nothing matches', fakeAsync(() => {
    expect(search('astronaut')).toEqual({
      hasMore: false,
      items: [],
      totalCount: 0,
    });
  }));
});
```

#### example.service.ts

```typescript
import { Injectable } from '@angular/core';
import { SkyFilterItemLookupSearchAsyncResult } from '@skyux/filter-bar';

import { Observable, of } from 'rxjs';
import { delay } from 'rxjs/operators';

import { JOB_TITLES } from './data';

@Injectable({
  providedIn: 'root',
})
export class ExampleService {
  #jobs = Object.values(JOB_TITLES).flat();

  public search(searchText: string): Observable<SkyFilterItemLookupSearchAsyncResult> {
    searchText = searchText.toUpperCase();

    const matchingJobs = this.#jobs.filter((job) => job.name?.toUpperCase().includes(searchText));

    // Simulate a network call with latency. A real-world application might
    // use Angular's HttpClient to create an Observable from a call to a
    // web service.
    return of({
      hasMore: false,
      items: matchingJobs,
      totalCount: matchingJobs.length,
    }).pipe(delay(800));
  }
}
```

#### filters.ts

```typescript
export interface Filters {
  jobTitle?: string;
  hideSales?: boolean;
}
```

#### sales-modal.component.html

```html
<sky-modal data-sky-id="sales-modal" [headingText]="modalLabel">
  <sky-modal-content>
    <sky-checkbox data-sky-id="hide-sales-checkbox" labelText="Hide Sales employees" [(ngModel)]="hideSales" />
  </sky-modal-content>
  <sky-modal-footer>
    <sky-button buttonStyle="primary" data-sky-id="apply-button" labelText="Apply" (buttonClick)="applyFilters()" />
    <sky-button buttonStyle="link" data-sky-id="cancel-button" labelText="Cancel" (buttonClick)="cancel()" />
  </sky-modal-footer>
</sky-modal>
```

#### sales-modal.component.ts

```typescript
import { ChangeDetectionStrategy, ChangeDetectorRef, Component, inject } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { SkyFilterBarFilterValue, SkyFilterItemModal, SkyFilterItemModalInstance } from '@skyux/filter-bar';
import { SkyButton, SkyCheckboxModule } from '@skyux/forms';
import { SkyModalModule } from '@skyux/modals';

@Component({
  selector: 'app-sales-modal',
  templateUrl: './sales-modal.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [FormsModule, SkyButton, SkyCheckboxModule, SkyModalModule],
})
export class SalesModalComponent implements SkyFilterItemModal {
  public readonly modalInstance = inject(SkyFilterItemModalInstance);

  protected hideSales = false;
  protected modalLabel: string;

  readonly #changeDetectorRef = inject(ChangeDetectorRef);
  readonly #context = this.modalInstance.context;

  constructor() {
    this.modalLabel = this.#context.filterLabelText;

    if (this.#context.filterValue) {
      this.hideSales = !!this.#context.filterValue.value;
    }

    this.#changeDetectorRef.markForCheck();
  }

  protected applyFilters(): void {
    let result: SkyFilterBarFilterValue | undefined;

    if (this.hideSales) {
      result = {
        value: true,
        displayValue: 'True',
      };
    }

    this.modalInstance.save({ filterValue: result });
  }

  protected cancel(): void {
    this.modalInstance.cancel();
  }
}
```

#### view-grid.component.html

```html
<sky-data-view skyAgGridDataManagerAdapter [viewId]="viewId">
  <sky-ag-grid-wrapper data-sky-id="employees-grid">
    <ag-grid-angular [gridOptions]="gridOptions" />
  </sky-ag-grid-wrapper>
</sky-data-view>
```

#### view-grid.component.ts

```typescript
import { ChangeDetectionStrategy, Component, computed, effect, inject, input, signal } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { SkyAgGridModule, SkyAgGridService, SkyCellType } from '@skyux/ag-grid';
import { SkyDataManagerModule, SkyDataManagerService, SkyDataManagerState } from '@skyux/data-manager';
import { SkyFilterBarFilterState } from '@skyux/filter-bar';

import { AgGridAngular } from 'ag-grid-angular';
import { AllCommunityModule, ColDef, GridApi, ModuleRegistry, ValueFormatterParams } from 'ag-grid-community';

import { ContextMenuComponent } from './context-menu.component';
import { AgGridDemoRow, AutocompleteOption } from './data';

ModuleRegistry.registerModules([AllCommunityModule]);

@Component({
  selector: 'app-view-grid',
  templateUrl: './view-grid.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [AgGridAngular, SkyAgGridModule, SkyDataManagerModule],
})
export class ViewGridComponent {
  public readonly items = input<AgGridDemoRow[]>([]);

  protected readonly viewId = 'dataGridWithDataManagerView';

  readonly #columnDefs: ColDef[] = [
    {
      colId: 'context',
      maxWidth: 50,
      sortable: false,
      cellRenderer: ContextMenuComponent,
    },
    {
      field: 'name',
      headerName: 'Name',
    },
    {
      field: 'age',
      headerName: 'Age',
      type: SkyCellType.Number,
      maxWidth: 60,
    },
    {
      field: 'startDate',
      headerName: 'Start date',
      type: SkyCellType.Date,
      sort: 'asc',
    },
    {
      field: 'endDate',
      headerName: 'End date',
      type: SkyCellType.Date,
      valueFormatter: (params: ValueFormatterParams<AgGridDemoRow, Date>) => this.#endDateFormatter(params),
    },
    {
      field: 'department',
      headerName: 'Department',
      type: SkyCellType.Autocomplete,
    },
    {
      field: 'jobTitle',
      headerName: 'Title',
      type: SkyCellType.Autocomplete,
    },
  ];

  readonly #dataManagerSvc = inject(SkyDataManagerService);
  readonly #dataState = toSignal(this.#dataManagerSvc.getDataStateUpdates(this.viewId), {
    initialValue: new SkyDataManagerState({}),
  });
  readonly #gridApi = signal<GridApi | undefined>(undefined);

  protected readonly displayedItems = computed(() => this.#filterItems(this.#searchItems(this.items())));
  protected readonly gridOptions = inject(SkyAgGridService).getGridOptions({
    gridOptions: {
      columnDefs: this.#columnDefs,
      rowSelection: { mode: 'singleRow' },
      onGridReady: (params) => {
        this.#gridApi.set(params.api);
      },
      onGridPreDestroyed: () => {
        this.#gridApi.set(undefined);
      },
    },
  });

  constructor() {
    effect(() => {
      this.#dataManagerSvc.updateDataSummary(
        {
          totalItems: this.items().length,
          itemsMatching: this.displayedItems().length,
        },
        this.viewId,
      );
    });
    effect(() => {
      const gridApi = this.#gridApi();
      const rowData = this.displayedItems();
      gridApi?.setGridOption('rowData', rowData);
    });
    this.#dataManagerSvc.initDataView({
      id: this.viewId,
      name: 'Data Grid View',
      iconName: 'table',
      searchEnabled: true,
      columnPickerEnabled: true,
      columnOptions: [
        {
          id: 'context',
          label: '',
          alwaysDisplayed: true,
        },
        {
          id: 'name',
          label: 'Name',
          description: 'The name of the employee.',
        },
        {
          id: 'age',
          label: 'Age',
          description: 'The age of the employee.',
        },
        {
          id: 'startDate',
          label: 'Start date',
          description: 'The start date of the employee.',
        },
        {
          id: 'endDate',
          label: 'End date',
          description: 'The end date of the employee.',
        },
        {
          id: 'department',
          label: 'Department',
          description: 'The department of the employee',
        },
        {
          id: 'jobTitle',
          label: 'Title',
          description: 'The job title of the employee.',
        },
      ],
    });
  }

  #endDateFormatter(params: ValueFormatterParams<AgGridDemoRow, Date>): string {
    return params.value
      ? params.value.toLocaleDateString('en-us', {
          year: 'numeric',
          month: '2-digit',
          day: '2-digit',
        })
      : 'N/A';
  }

  #filterItems(items: AgGridDemoRow[]): AgGridDemoRow[] {
    let filteredItems = items;
    const filterState = this.#dataState().filterData?.filters as SkyFilterBarFilterState | undefined;

    if (filterState?.appliedFilters) {
      const filters = filterState.appliedFilters;
      const hideSales = filters.some((filter) => filter.filterId === 'hideSales' && !!filter.filterValue?.value);
      const jobTitleFilter = filters.find((f) => f.filterId === 'jobTitle');
      const selectedTypes: string[] = Array.isArray(jobTitleFilter?.filterValue?.value)
        ? (jobTitleFilter.filterValue.value as AutocompleteOption[]).map((v) => v.id)
        : [];

      filteredItems = items.filter((item: AgGridDemoRow) => {
        if (hideSales && item.department.name === 'Sales') {
          return false;
        }
        return !(selectedTypes.length && (!item.jobTitle || !selectedTypes.includes(item.jobTitle.id)));
      });
    }

    return filteredItems;
  }

  #searchItems(items: AgGridDemoRow[]): AgGridDemoRow[] {
    let searchedItems = items;
    const searchText = this.#dataState().searchText;

    if (searchText) {
      searchedItems = items.filter((item: AgGridDemoRow) => {
        let property: keyof typeof item;
        for (property in item) {
          if (Object.prototype.hasOwnProperty.call(item, property) && property === 'name') {
            const propertyText = item[property]?.toLowerCase();
            if (propertyText.includes(searchText.toLowerCase())) {
              return true;
            }
          }
        }

        return false;
      });
    }

    return searchedItems;
  }
}
```

### Data manager setup with multiselect

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { SkyDataManagerModule, SkyDataManagerService, SkyDataManagerState } from '@skyux/data-manager';
import { SkyFilterBarModule, SkyFilterItemLookupSearchAsyncArgs } from '@skyux/filter-bar';
import { SkyListSummaryModule } from '@skyux/lists';

import { map } from 'rxjs';

import { AG_GRID_DEMO_DATA } from './data';
import { ExampleService } from './example.service';
import { SalesModalComponent } from './sales-modal.component';
import { ViewGridComponent } from './view-grid.component';

const SOURCE_ID = 'data_grid_data_manager_multiselect_example_id';

/**
 * @title Data manager setup with multiselect
 */
@Component({
  selector: 'app-ag-grid-data-grid-data-manager-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  providers: [SkyDataManagerService],
  imports: [SkyDataManagerModule, SkyFilterBarModule, SkyListSummaryModule, ViewGridComponent],
})
export class AgGridDataGridDataManagerMultiselectExampleComponent {
  // Copy the rows because the row selector writes the `selected` field back to each row.
  protected items = AG_GRID_DEMO_DATA.map((row) => ({ ...row }));
  protected salesModal = SalesModalComponent;

  readonly #dataManagerSvc = inject(SkyDataManagerService);
  readonly #exampleSvc = inject(ExampleService);

  protected readonly recordCount = toSignal(
    this.#dataManagerSvc.getDataSummaryUpdates(SOURCE_ID).pipe(map((summary) => summary.itemsMatching)),
    { initialValue: 0 },
  );

  constructor() {
    this.#dataManagerSvc.initDataManager({
      activeViewId: 'dataGridMultiselectWithDataManagerView',
      dataManagerConfig: {
        sortOptions: [
          {
            id: 'az',
            label: 'Name (A - Z)',
            descending: false,
            propertyName: 'name',
          },
          {
            id: 'za',
            label: 'Name (Z - A)',
            descending: true,
            propertyName: 'name',
          },
        ],
      },
      defaultDataState: new SkyDataManagerState({
        filterData: {
          filters: {},
        },
        views: [
          {
            viewId: 'dataGridMultiselectWithDataManagerView',
            displayedColumnIds: [
              'selected',
              'context',
              'name',
              'age',
              'startDate',
              'endDate',
              'department',
              'jobTitle',
            ],
          },
        ],
      }),
    });
  }

  public onJobTitleSearchAsync(args: SkyFilterItemLookupSearchAsyncArgs): void {
    // In a real-world application the search service might return an Observable
    // created by calling HttpClient.get(). Assigning that Observable to the result
    // allows the lookup component to cancel the web request if it does not complete
    // before the user searches again.
    args.result = this.#exampleSvc.search(args.searchText);
  }
}
```

#### context-menu.component.html

```html
<sky-dropdown buttonType="context-menu" [label]="contextMenuAriaLabel">
  <sky-dropdown-menu>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="deleteAriaLabel" (click)="actionClicked('Delete')">Delete</button>
    </sky-dropdown-item>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="markInactiveAriaLabel" (click)="actionClicked('Mark inactive')">
        Mark inactive
      </button>
    </sky-dropdown-item>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="moreInfoAriaLabel" (click)="actionClicked('More info')">
        More info
      </button>
    </sky-dropdown-item>
  </sky-dropdown-menu>
</sky-dropdown>
```

#### context-menu.component.ts

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyDropdownModule } from '@skyux/popovers';

import { ICellRendererAngularComp } from 'ag-grid-angular';
import { ICellRendererParams } from 'ag-grid-community';

import { AgGridDemoRow } from './data';

@Component({
  selector: 'app-context-menu',
  templateUrl: './context-menu.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [SkyDropdownModule],
})
export class ContextMenuComponent implements ICellRendererAngularComp {
  public contextMenuAriaLabel = '';
  public deleteAriaLabel = '';
  public markInactiveAriaLabel = '';
  public moreInfoAriaLabel = '';

  #name: string | undefined;

  public agInit(params: ICellRendererParams<AgGridDemoRow>): void {
    this.#name = params.data?.name;
    this.contextMenuAriaLabel = `Context menu for ${this.#name}`;
    this.deleteAriaLabel = `Delete ${this.#name}`;
    this.markInactiveAriaLabel = `Mark ${this.#name} inactive`;
    this.moreInfoAriaLabel = `More info for ${this.#name}`;
  }

  public refresh(): boolean {
    return false;
  }

  protected actionClicked(action: string): void {
    alert(`${action} clicked for ${this.#name}`);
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

export interface AgGridDemoRow {
  id: string;
  selected?: boolean;
  name: string;
  age: number;
  startDate: Date;
  endDate?: Date;
  department: AutocompleteOption;
  jobTitle?: AutocompleteOption;
}

export const AG_GRID_DEMO_DATA: AgGridDemoRow[] = [
  {
    id: '4b7f07b6-d8d3-41cd-84ad-f3ed51cee5c0',
    name: 'Billy Bob',
    age: 55,
    startDate: new Date('12/1/1994'),
    department: DEPARTMENTS[3],
    jobTitle: JOB_TITLES['Customer Support'][1],
  },
  {
    id: 'aea50a38-aa1e-44e0-94b5-52d3f577767f',
    name: 'Jane Deere',
    age: 33,
    startDate: new Date('7/15/2009'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][2],
  },
  {
    id: 'e74afbe4-5016-4a20-9803-30a301835c4f',
    name: 'John Doe',
    age: 38,
    startDate: new Date('9/1/2017'),
    endDate: new Date('9/30/2017'),
    department: DEPARTMENTS[1],
    jobTitle: JOB_TITLES['Sales'][1],
  },
  {
    id: '0274faf9-388e-497d-bced-f2bef3eafcfd',
    name: 'David Smith',
    age: 51,
    startDate: new Date('1/1/2012'),
    endDate: new Date('6/15/2018'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][4],
  },
  {
    id: '09b7da69-0272-4fe0-ace3-658a6d8f175c',
    selected: true,
    name: 'Emily Johnson',
    age: 41,
    startDate: new Date('1/15/2014'),
    department: DEPARTMENTS[0],
    jobTitle: JOB_TITLES['Marketing'][2],
  },
  {
    id: '3accf076-fff1-4229-bad3-7d2d42d2c42a',
    name: 'Nicole Davidson',
    age: 22,
    startDate: new Date('11/1/2019'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][0],
  },
  {
    id: 'a8456cf4-4f8d-40ee-a91a-ece9c2327fe4',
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
<sky-data-manager data-sky-id="employees-data-manager">
  <sky-data-manager-toolbar>
    <sky-filter-bar data-sky-id="employees-filter-bar" skyDataManagerFilterController>
      <sky-filter-item-modal
        filterId="hideSales"
        labelText="Hide sales"
        modalSize="small"
        [modalComponent]="salesModal"
      />
      <sky-filter-item-lookup
        filterId="jobTitle"
        labelText="Job title"
        searchDescriptorProperty="name"
        searchIdProperty="id"
        (searchAsync)="onJobTitleSearchAsync($event)"
      />
    </sky-filter-bar>
    <sky-list-summary data-sky-id="employees-summary">
      <sky-list-summary-item [labelText]="recordCount() === 1 ? 'Record' : 'Records'" [value]="recordCount()" />
    </sky-list-summary>
  </sky-data-manager-toolbar>
  <app-view-grid [items]="items" />
</sky-data-manager>
```

#### example.component.spec.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyAgGridWrapperHarness, provideSkyAgGridTesting } from '@skyux/ag-grid/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyDataManagerService } from '@skyux/data-manager';
import { SkyDataManagerHarness, SkyDataManagerToolbarHarness, SkyDataViewHarness } from '@skyux/data-manager/testing';
import { SkyFilterBarHarness } from '@skyux/filter-bar/testing';
import { SkyButtonHarness, SkyCheckboxHarness } from '@skyux/forms/testing';
import { SkyListSummaryHarness } from '@skyux/lists/testing';
import { SkySelectionModalHarness } from '@skyux/lookup/testing';
import { SkyConfirmHarness } from '@skyux/modals/testing';
import { SkyDropdownHarness } from '@skyux/popovers/testing';

import { firstValueFrom, of } from 'rxjs';

import { AG_GRID_DEMO_DATA, JOB_TITLES } from './data';
import { AgGridDataGridDataManagerMultiselectExampleComponent } from './example.component';
import { ExampleService } from './example.service';

const EMILY_ID = '09b7da69-0272-4fe0-ace3-658a6d8f175c';
const JANE_ID = 'aea50a38-aa1e-44e0-94b5-52d3f577767f';

describe('AG Grid data manager multiselect example', () => {
  async function setupTest(): Promise<{
    dataViewHarness: SkyDataViewHarness;
    docLoader: HarnessLoader;
    filterBarHarness: SkyFilterBarHarness;
    fixture: ComponentFixture<AgGridDataGridDataManagerMultiselectExampleComponent>;
    gridHarness: SkyAgGridWrapperHarness;
    loader: HarnessLoader;
    toolbarHarness: SkyDataManagerToolbarHarness;
  }> {
    // In a real-world application the search service would make a web request,
    // which should be avoided in unit tests.
    const mockSvc = jasmine.createSpyObj<ExampleService>('ExampleService', ['search']);
    mockSvc.search.and.callFake((searchText) => {
      const items = Object.values(JOB_TITLES)
        .flat()
        .filter((job) => job.name.toUpperCase().includes(searchText.toUpperCase()));

      return of({ hasMore: false, items, totalCount: items.length });
    });

    await TestBed.configureTestingModule({
      imports: [AgGridDataGridDataManagerMultiselectExampleComponent],
      providers: [
        provideSkyAgGridTesting(),
        provideNoopSkyAnimations(),
        { provide: ExampleService, useValue: mockSvc },
      ],
    }).compileComponents();

    const fixture = TestBed.createComponent(AgGridDataGridDataManagerMultiselectExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const docLoader = TestbedHarnessEnvironment.documentRootLoader(fixture);

    const dataManagerHarness = await loader.getHarness(
      SkyDataManagerHarness.with({ dataSkyId: 'employees-data-manager' }),
    );
    const dataViewHarness = await dataManagerHarness.getView({
      viewId: 'dataGridMultiselectWithDataManagerView',
    });
    const gridHarness = await dataViewHarness.queryHarness(
      SkyAgGridWrapperHarness.with({ dataSkyId: 'employees-grid' }),
    );

    // AG Grid renders outside the Angular zone, so `whenStable()` doesn't
    // wait for it.
    await gridHarness.waitUntilRendered();

    return {
      dataViewHarness,
      docLoader,
      filterBarHarness: await loader.getHarness(SkyFilterBarHarness.with({ dataSkyId: 'employees-filter-bar' })),
      fixture,
      gridHarness,
      loader,
      toolbarHarness: await dataManagerHarness.getToolbar(),
    };
  }

  async function getRecordCount(loader: HarnessLoader): Promise<string> {
    const summaryHarness = await loader.getHarness(SkyListSummaryHarness.with({ dataSkyId: 'employees-summary' }));
    const [summaryItem] = await summaryHarness.getSummaryItems();

    return `${await summaryItem.getValueText()} ${await summaryItem.getLabelText()}`;
  }

  async function getSelectedIds(fixture: ComponentFixture<unknown>): Promise<string[] | undefined> {
    const dataState = await firstValueFrom(
      fixture.debugElement.injector.get(SkyDataManagerService).getDataStateUpdates('spec'),
    );

    return dataState.selectedIds;
  }

  async function getRowSelector(dataViewHarness: SkyDataViewHarness, rowIndex: number): Promise<SkyCheckboxHarness> {
    return await dataViewHarness.queryHarness(
      SkyCheckboxHarness.with({
        selector: `.ag-row[row-index="${rowIndex}"] sky-checkbox`,
      }),
    );
  }

  async function setHideSales(
    docLoader: HarnessLoader,
    filterBarHarness: SkyFilterBarHarness,
    buttonDataSkyId: 'apply-button' | 'cancel-button',
  ): Promise<void> {
    await (await filterBarHarness.getItem({ filterId: 'hideSales' })).click();
    await (await docLoader.getHarness(SkyCheckboxHarness.with({ dataSkyId: 'hide-sales-checkbox' }))).check();

    await (await docLoader.getHarness(SkyButtonHarness.with({ dataSkyId: buttonDataSkyId }))).click();
  }

  it('should render employees sorted by start date', async () => {
    const { gridHarness, loader } = await setupTest();

    await expectAsync(gridHarness.getDisplayedColumnHeaderNames()).toBeResolvedTo([
      '',
      '',
      'Name',
      'Age',
      'Start date',
      'End date',
      'Department',
      'Title',
    ]);
    await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo([
      'Billy Bob',
      'Jane Deere',
      'David Smith',
      'Emily Johnson',
      'John Doe',
      'Nicole Davidson',
      'Carl Roberts',
    ]);
    await expectAsync(getRecordCount(loader)).toBeResolvedTo('7 Records');
  });

  it('should alert when a context menu action is clicked', async () => {
    const { loader } = await setupTest();
    const alertSpy = spyOn(window, 'alert');

    const contextMenu = await loader.getHarness(
      SkyDropdownHarness.with({
        selector: '.ag-row[row-index="0"] sky-dropdown',
      }),
    );
    await contextMenu.clickDropdownButton();

    const menu = await contextMenu.getDropdownMenu();
    const items = await menu.getItems();
    await expectAsync(Promise.all(items.map((item) => item.getText()))).toBeResolvedTo([
      'Delete',
      'Mark inactive',
      'More info',
    ]);

    await (await menu.getItem({ text: 'More info' })).click();
    expect(alertSpy).toHaveBeenCalledWith('More info clicked for Billy Bob');
  });

  describe('multiselect', () => {
    it('should sync row selection with the data manager state', async () => {
      const { dataViewHarness, fixture } = await setupTest();
      const janeSelector = await getRowSelector(dataViewHarness, 1);
      const emilySelector = await getRowSelector(dataViewHarness, 3);

      await expectAsync(emilySelector.isChecked()).toBeResolvedTo(true);
      await expectAsync(getSelectedIds(fixture)).toBeResolvedTo([EMILY_ID]);

      await janeSelector.check();
      await emilySelector.uncheck();

      await expectAsync(getSelectedIds(fixture)).toBeResolvedTo([JANE_ID]);
    });

    it('should select and clear all rows from the toolbar', async () => {
      const { fixture, toolbarHarness } = await setupTest();

      await toolbarHarness.clickSelectAll();

      await expectAsync(getSelectedIds(fixture)).toBeResolvedTo(
        jasmine.arrayWithExactContents(AG_GRID_DEMO_DATA.map((d) => d.id)),
      );

      await toolbarHarness.clickClearAll();

      await expectAsync(getSelectedIds(fixture)).toBeResolvedTo([]);
    });

    it('should only show selected rows', async () => {
      const { dataViewHarness, gridHarness, toolbarHarness } = await setupTest();

      await (await getRowSelector(dataViewHarness, 1)).check();

      const onlyShowSelected = await toolbarHarness.getOnlyShowSelected();
      await gridHarness.waitUntilRendered(() => onlyShowSelected?.check());

      await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo(['Jane Deere', 'Emily Johnson']);
    });
  });

  it('should search employees by name', async () => {
    const { gridHarness, loader, toolbarHarness } = await setupTest();
    const searchHarness = await toolbarHarness.getSearch();

    await gridHarness.waitUntilRendered(() => searchHarness?.enterText('JO'));

    await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo(['Emily Johnson', 'John Doe']);

    await gridHarness.waitUntilRendered(() => searchHarness?.clear());

    await expectAsync(getRecordCount(loader)).toBeResolvedTo('7 Records');
  });

  it('should hide columns deselected in the column picker', async () => {
    const { gridHarness, toolbarHarness } = await setupTest();

    const columnPicker = await toolbarHarness.openColumnPicker();
    await (await columnPicker.getColumn({ titleText: 'Age' })).deselect();
    await (await columnPicker.getColumn({ titleText: 'Title' })).deselect();
    await gridHarness.waitUntilRendered(() => columnPicker.saveAndClose());

    await expectAsync(gridHarness.getDisplayedColumnHeaderNames()).toBeResolvedTo([
      '',
      '',
      'Name',
      'Start date',
      'End date',
      'Department',
    ]);
  });

  describe('filters', () => {
    it('should hide sales employees', async () => {
      const { docLoader, filterBarHarness, gridHarness } = await setupTest();

      await gridHarness.waitUntilRendered(() => setHideSales(docLoader, filterBarHarness, 'apply-button'));

      await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo([
        'Billy Bob',
        'Jane Deere',
        'David Smith',
        'Emily Johnson',
        'Nicole Davidson',
        'Carl Roberts',
      ]);
    });

    it('should not apply the sales filter when the modal is cancelled', async () => {
      const { docLoader, filterBarHarness, loader } = await setupTest();

      await setHideSales(docLoader, filterBarHarness, 'cancel-button');

      await expectAsync(filterBarHarness.hasActiveFilters()).toBeResolvedTo(false);
      await expectAsync(getRecordCount(loader)).toBeResolvedTo('7 Records');
    });

    it('should filter employees by job title and clear filters', async () => {
      const { docLoader, filterBarHarness, gridHarness, loader } = await setupTest();

      await (await filterBarHarness.getItem({ filterId: 'jobTitle' })).click();

      const selectionModal = await docLoader.getHarness(SkySelectionModalHarness);
      await selectionModal.enterSearchText('software engineer');
      await selectionModal.selectSearchResult({
        contentText: /^(Software|Principal Software) Engineer$/,
      });
      await gridHarness.waitUntilRendered(() => selectionModal.saveAndClose());

      await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo(['Jane Deere', 'Nicole Davidson']);

      await filterBarHarness.clickClearFilters();
      const confirmHarness = await docLoader.getHarness(SkyConfirmHarness);
      await gridHarness.waitUntilRendered(() => confirmHarness.clickCustomButton({ text: 'Clear values' }));

      await expectAsync(filterBarHarness.hasActiveFilters()).toBeResolvedTo(false);
      await expectAsync(getRecordCount(loader)).toBeResolvedTo('7 Records');
    });
  });
});
```

#### example.service.spec.ts

```typescript
import { TestBed, fakeAsync, tick } from '@angular/core/testing';
import { SkyFilterItemLookupSearchAsyncResult } from '@skyux/filter-bar';

import { ExampleService } from './example.service';

describe('Data manager multiselect example service', () => {
  function search(searchText: string): SkyFilterItemLookupSearchAsyncResult | undefined {
    let result: SkyFilterItemLookupSearchAsyncResult | undefined;

    TestBed.inject(ExampleService)
      .search(searchText)
      .subscribe((value) => (result = value));

    // The service simulates network latency.
    expect(result).toBeUndefined();
    tick(800);

    return result;
  }

  it('should return job titles that match the search text regardless of case', fakeAsync(() => {
    expect(search('SOFTWARE engineer')).toEqual({
      hasMore: false,
      items: [
        { id: '6', name: 'Software Engineer' },
        { id: '7', name: 'Senior Software Engineer' },
        { id: '8', name: 'Principal Software Engineer' },
      ],
      totalCount: 3,
    });
  }));

  it('should return every job title when the search text is empty', fakeAsync(() => {
    expect(search('')?.totalCount).toBe(13);
  }));

  it('should return no job titles when nothing matches', fakeAsync(() => {
    expect(search('astronaut')).toEqual({
      hasMore: false,
      items: [],
      totalCount: 0,
    });
  }));
});
```

#### example.service.ts

```typescript
import { Injectable } from '@angular/core';
import { SkyFilterItemLookupSearchAsyncResult } from '@skyux/filter-bar';

import { Observable, of } from 'rxjs';
import { delay } from 'rxjs/operators';

import { JOB_TITLES } from './data';

@Injectable({
  providedIn: 'root',
})
export class ExampleService {
  #jobs = Object.values(JOB_TITLES).flat();

  public search(searchText: string): Observable<SkyFilterItemLookupSearchAsyncResult> {
    searchText = searchText.toUpperCase();

    const matchingJobs = this.#jobs.filter((job) => job.name?.toUpperCase().includes(searchText));

    // Simulate a network call with latency. A real-world application might
    // use Angular's HttpClient to create an Observable from a call to a
    // web service.
    return of({
      hasMore: false,
      items: matchingJobs,
      totalCount: matchingJobs.length,
    }).pipe(delay(800));
  }
}
```

#### filters.ts

```typescript
export interface Filters {
  jobTitle?: string;
  hideSales?: boolean;
}
```

#### sales-modal.component.html

```html
<sky-modal data-sky-id="sales-modal" [headingText]="modalLabel">
  <sky-modal-content>
    <sky-checkbox data-sky-id="hide-sales-checkbox" labelText="Hide Sales employees" [(ngModel)]="hideSales" />
  </sky-modal-content>
  <sky-modal-footer>
    <sky-button buttonStyle="primary" data-sky-id="apply-button" labelText="Apply" (buttonClick)="applyFilters()" />
    <sky-button buttonStyle="link" data-sky-id="cancel-button" labelText="Cancel" (buttonClick)="cancel()" />
  </sky-modal-footer>
</sky-modal>
```

#### sales-modal.component.ts

```typescript
import { ChangeDetectionStrategy, ChangeDetectorRef, Component, inject } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { SkyFilterBarFilterValue, SkyFilterItemModal, SkyFilterItemModalInstance } from '@skyux/filter-bar';
import { SkyButton, SkyCheckboxModule } from '@skyux/forms';
import { SkyModalModule } from '@skyux/modals';

@Component({
  selector: 'app-sales-modal',
  templateUrl: './sales-modal.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [FormsModule, SkyButton, SkyCheckboxModule, SkyModalModule],
})
export class SalesModalComponent implements SkyFilterItemModal {
  public readonly modalInstance = inject(SkyFilterItemModalInstance);

  protected hideSales = false;
  protected modalLabel: string;

  readonly #changeDetectorRef = inject(ChangeDetectorRef);
  readonly #context = this.modalInstance.context;

  constructor() {
    this.modalLabel = this.#context.filterLabelText;

    if (this.#context.filterValue) {
      this.hideSales = !!this.#context.filterValue.value;
    }

    this.#changeDetectorRef.markForCheck();
  }

  protected applyFilters(): void {
    let result: SkyFilterBarFilterValue | undefined;

    if (this.hideSales) {
      result = {
        value: true,
        displayValue: 'True',
      };
    }

    this.modalInstance.save({ filterValue: result });
  }

  protected cancel(): void {
    this.modalInstance.cancel();
  }
}
```

#### view-grid.component.html

```html
<sky-data-view skyAgGridDataManagerAdapter [viewId]="viewId">
  <sky-ag-grid-wrapper data-sky-id="employees-grid">
    <ag-grid-angular [gridOptions]="gridOptions" [overlayNoRowsTemplate]="noRowsTemplate" />
  </sky-ag-grid-wrapper>
</sky-data-view>
```

#### view-grid.component.ts

```typescript
import { ChangeDetectionStrategy, Component, computed, effect, inject, input, signal } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { SkyAgGridModule, SkyAgGridService, SkyCellType, defineSkyAgGridColDef } from '@skyux/ag-grid';
import { SkyDataManagerModule, SkyDataManagerService, SkyDataManagerState } from '@skyux/data-manager';
import { SkyFilterBarFilterState } from '@skyux/filter-bar';

import { AgGridAngular } from 'ag-grid-angular';
import { AllCommunityModule, ColDef, GridApi, ModuleRegistry, ValueFormatterParams } from 'ag-grid-community';
import { of } from 'rxjs';

import { ContextMenuComponent } from './context-menu.component';
import { AgGridDemoRow, AutocompleteOption } from './data';

ModuleRegistry.registerModules([AllCommunityModule]);

@Component({
  selector: 'app-view-grid',
  templateUrl: './view-grid.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [AgGridAngular, SkyAgGridModule, SkyDataManagerModule],
})
export class ViewGridComponent {
  public readonly items = input<AgGridDemoRow[]>([]);

  protected readonly viewId = 'dataGridMultiselectWithDataManagerView';

  protected noRowsTemplate = `<div class="sky-deemphasized">No results found.</div>`;

  readonly #columnDefs: ColDef[] = [
    defineSkyAgGridColDef({
      field: 'selected',
      type: SkyCellType.RowSelector,
      suppressMovable: true,
      lockPosition: true,
      lockVisible: true,
      cellRendererParams: {
        // Could be a SkyAppResourcesService.getString call that returns an observable.
        label: (data: AgGridDemoRow) => of(`Select ${data.name}`),
      },
    }),
    {
      colId: 'context',
      maxWidth: 50,
      sortable: false,
      cellRenderer: ContextMenuComponent,
    },
    {
      field: 'name',
      headerName: 'Name',
    },
    {
      field: 'age',
      headerName: 'Age',
      type: SkyCellType.Number,
      maxWidth: 60,
    },
    {
      field: 'startDate',
      headerName: 'Start date',
      type: SkyCellType.Date,
      sort: 'asc',
    },
    {
      field: 'endDate',
      headerName: 'End date',
      type: SkyCellType.Date,
      valueFormatter: (params: ValueFormatterParams<AgGridDemoRow, Date>) => this.#endDateFormatter(params),
    },
    {
      field: 'department',
      headerName: 'Department',
      type: SkyCellType.Autocomplete,
    },
    {
      field: 'jobTitle',
      headerName: 'Title',
      type: SkyCellType.Autocomplete,
    },
  ];
  readonly #dataManagerSvc = inject(SkyDataManagerService);
  // The grid adapter publishes row selection changes using the view ID as its
  // source, so subscribe with a different ID to receive them.
  readonly #dataState = toSignal(this.#dataManagerSvc.getDataStateUpdates('viewGrid'), {
    initialValue: new SkyDataManagerState({}),
  });
  readonly #gridApi = signal<GridApi | undefined>(undefined);

  protected readonly displayedItems = computed(() =>
    this.#onlyShowSelectedItems(this.#filterItems(this.#searchItems(this.items()))),
  );
  protected readonly gridOptions = inject(SkyAgGridService).getGridOptions({
    gridOptions: {
      columnDefs: this.#columnDefs,
      onGridReady: (params) => {
        this.#gridApi.set(params.api);
      },
      onGridPreDestroyed: () => {
        this.#gridApi.set(undefined);
      },
    },
  });

  constructor() {
    effect(() => {
      this.#dataManagerSvc.updateDataSummary(
        {
          totalItems: this.items().length,
          itemsMatching: this.displayedItems().length,
        },
        this.viewId,
      );
    });
    effect(() => {
      const gridApi = this.#gridApi();
      const rowData = this.displayedItems();
      gridApi?.setGridOption('rowData', rowData);
    });
    this.#dataManagerSvc.initDataView({
      id: this.viewId,
      name: 'Data Grid View',
      iconName: 'table',
      searchEnabled: true,
      columnPickerEnabled: true,
      multiselectToolbarEnabled: true,
      columnOptions: [
        {
          id: 'selected',
          label: '',
          alwaysDisplayed: true,
        },
        {
          id: 'context',
          label: '',
          alwaysDisplayed: true,
        },
        {
          id: 'name',
          label: 'Name',
          description: 'The name of the employee.',
        },
        {
          id: 'age',
          label: 'Age',
          description: 'The age of the employee.',
        },
        {
          id: 'startDate',
          label: 'Start date',
          description: 'The start date of the employee.',
        },
        {
          id: 'endDate',
          label: 'End date',
          description: 'The end date of the employee.',
        },
        {
          id: 'department',
          label: 'Department',
          description: 'The department of the employee',
        },
        {
          id: 'jobTitle',
          label: 'Title',
          description: 'The job title of the employee.',
        },
      ],
    });
  }

  #endDateFormatter(params: ValueFormatterParams<AgGridDemoRow, Date>): string {
    return params.value
      ? params.value.toLocaleDateString('en-us', {
          year: 'numeric',
          month: '2-digit',
          day: '2-digit',
        })
      : 'N/A';
  }

  #filterItems(items: AgGridDemoRow[]): AgGridDemoRow[] {
    let filteredItems = items;
    const filterState = this.#dataState().filterData?.filters as SkyFilterBarFilterState | undefined;

    if (filterState?.appliedFilters) {
      const filters = filterState.appliedFilters;
      const hideSales = filters.some((filter) => filter.filterId === 'hideSales' && !!filter.filterValue?.value);
      const jobTitleFilter = filters.find((f) => f.filterId === 'jobTitle');
      const selectedTypes: string[] = Array.isArray(jobTitleFilter?.filterValue?.value)
        ? (jobTitleFilter.filterValue.value as AutocompleteOption[]).map((v) => v.id)
        : [];

      filteredItems = items.filter((item: AgGridDemoRow) => {
        if (hideSales && item.department.name === 'Sales') {
          return false;
        }
        return !(selectedTypes.length && (!item.jobTitle || !selectedTypes.includes(item.jobTitle.id)));
      });
    }

    return filteredItems;
  }

  #onlyShowSelectedItems(items: AgGridDemoRow[]): AgGridDemoRow[] {
    const dataState = this.#dataState();

    if (dataState.onlyShowSelected) {
      return items.filter((item) => dataState.selectedIds?.includes(item.id));
    }

    return items;
  }

  #searchItems(items: AgGridDemoRow[]): AgGridDemoRow[] {
    let searchedItems = items;
    const searchText = this.#dataState().searchText;

    if (searchText) {
      searchedItems = items.filter((item: AgGridDemoRow) => {
        let property: keyof typeof item;
        for (property in item) {
          if (Object.prototype.hasOwnProperty.call(item, property) && property === 'name') {
            const propertyText = item[property]?.toLowerCase();
            if (propertyText.includes(searchText.toLowerCase())) {
              return true;
            }
          }
        }

        return false;
      });
    }

    return searchedItems;
  }
}
```

### Basic setup with inline help (without data manager)

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, inject, signal } from '@angular/core';
import { SkyAgGridModule, SkyAgGridService, SkyCellType, defineSkyAgGridColDef } from '@skyux/ag-grid';
import { SkyToolbarModule } from '@skyux/layout';
import { SkySearchModule } from '@skyux/lookup';

import { AgGridAngular } from 'ag-grid-angular';
import {
  AllCommunityModule,
  ColDef,
  GridOptions,
  ModelUpdatedEvent,
  ModuleRegistry,
  ValueFormatterParams,
} from 'ag-grid-community';
import { of } from 'rxjs';

import { ContextMenuComponent } from './context-menu.component';
import { AG_GRID_DEMO_DATA, AgGridDemoRow } from './data';
import { InlineHelpComponent } from './inline-help.component';

ModuleRegistry.registerModules([AllCommunityModule]);

/**
 * @title Basic setup with inline help (without data manager)
 */
@Component({
  selector: 'app-ag-grid-data-grid-inline-help-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [AgGridAngular, SkyAgGridModule, SkySearchModule, SkyToolbarModule],
})
export class AgGridDataGridInlineHelpExampleComponent {
  protected gridData = AG_GRID_DEMO_DATA;
  protected gridOptions: GridOptions;
  protected readonly searchText = signal('');
  protected noRowsTemplate: string;

  #columnDefs: ColDef[] = [
    defineSkyAgGridColDef({
      field: 'selected',
      type: SkyCellType.RowSelector,
      cellRendererParams: {
        // Could be a SkyAppResourcesService.getString call that returns an observable.
        label: (data: AgGridDemoRow) => of(`Select ${data.name}`),
      },
    }),
    {
      colId: 'context',
      maxWidth: 50,
      sortable: false,
      cellRenderer: ContextMenuComponent,
    },
    {
      field: 'name',
      headerName: 'Name',
      headerComponentParams: {
        inlineHelpComponent: InlineHelpComponent,
      },
    },
    {
      field: 'age',
      headerName: 'Age',
      type: SkyCellType.Number,
      maxWidth: 60,
      headerComponentParams: {
        inlineHelpComponent: InlineHelpComponent,
      },
    },
    {
      field: 'startDate',
      headerName: 'Start date',
      type: SkyCellType.Date,
      sort: 'asc',
      headerComponentParams: {
        inlineHelpComponent: InlineHelpComponent,
      },
    },
    {
      field: 'endDate',
      headerName: 'End date',
      type: SkyCellType.Date,
      valueFormatter: (params: ValueFormatterParams<AgGridDemoRow, Date>) => this.#endDateFormatter(params),
      headerComponentParams: {
        inlineHelpComponent: InlineHelpComponent,
      },
    },
    {
      field: 'department',
      headerName: 'Department',
      type: SkyCellType.Autocomplete,
      headerComponentParams: {
        inlineHelpComponent: InlineHelpComponent,
      },
    },
    {
      field: 'jobTitle',
      headerName: 'Title',
      type: SkyCellType.Autocomplete,
      headerComponentParams: {
        inlineHelpComponent: InlineHelpComponent,
      },
    },
  ];

  readonly #agGridSvc = inject(SkyAgGridService);

  constructor() {
    this.noRowsTemplate = `<div class="sky-theme-font-body-deemphasized-m">No results found.</div>`;

    this.gridOptions = this.#agGridSvc.getGridOptions({
      gridOptions: {
        columnDefs: this.#columnDefs,
      },
    });
  }

  protected searchApplied(searchText: string | void): void {
    this.searchText.set(searchText ?? '');
  }

  protected showOverlayWhenEmpty({ api }: ModelUpdatedEvent): void {
    if (api.getDisplayedRowCount() > 0) {
      api.hideOverlay();
    } else {
      api.showNoRowsOverlay();
    }
  }

  #endDateFormatter(params: ValueFormatterParams<AgGridDemoRow, Date>): string {
    return params.value
      ? params.value.toLocaleDateString('en-us', {
          year: 'numeric',
          month: '2-digit',
          day: '2-digit',
        })
      : 'N/A';
  }
}
```

#### context-menu.component.html

```html
<sky-dropdown buttonType="context-menu" [label]="contextMenuAriaLabel">
  <sky-dropdown-menu>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="deleteAriaLabel" (click)="actionClicked('Delete')">Delete</button>
    </sky-dropdown-item>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="markInactiveAriaLabel" (click)="actionClicked('Mark inactive')">
        Mark inactive
      </button>
    </sky-dropdown-item>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="moreInfoAriaLabel" (click)="actionClicked('More info')">
        More info
      </button>
    </sky-dropdown-item>
  </sky-dropdown-menu>
</sky-dropdown>
```

#### context-menu.component.ts

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyDropdownModule } from '@skyux/popovers';

import { ICellRendererAngularComp } from 'ag-grid-angular';
import { ICellRendererParams } from 'ag-grid-community';

import { AgGridDemoRow } from './data';

@Component({
  selector: 'app-context-menu',
  templateUrl: './context-menu.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [SkyDropdownModule],
})
export class ContextMenuComponent implements ICellRendererAngularComp {
  public contextMenuAriaLabel = '';
  public deleteAriaLabel = '';
  public markInactiveAriaLabel = '';
  public moreInfoAriaLabel = '';

  #name: string | undefined;

  public agInit(params: ICellRendererParams<AgGridDemoRow>): void {
    this.#name = params.data?.name;
    this.contextMenuAriaLabel = `Context menu for ${this.#name}`;
    this.deleteAriaLabel = `Delete ${this.#name}`;
    this.markInactiveAriaLabel = `Mark ${this.#name} inactive`;
    this.moreInfoAriaLabel = `More info for ${this.#name}`;
  }

  public refresh(): boolean {
    return false;
  }

  protected actionClicked(action: string): void {
    alert(`${action} clicked for ${this.#name}`);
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

export interface AgGridDemoRow {
  selected?: boolean;
  name: string;
  age: number;
  startDate: Date;
  endDate?: Date;
  department: AutocompleteOption;
  jobTitle?: AutocompleteOption;
}

export const AG_GRID_DEMO_DATA = [
  {
    name: 'Billy Bob',
    age: 55,
    startDate: new Date('12/1/1994'),
    department: DEPARTMENTS[3],
    jobTitle: JOB_TITLES['Customer Support'][1],
  },
  {
    name: 'Jane Deere',
    age: 33,
    startDate: new Date('7/15/2009'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][2],
  },
  {
    name: 'John Doe',
    age: 38,
    startDate: new Date('9/1/2017'),
    endDate: new Date('9/30/2017'),
    department: DEPARTMENTS[1],
  },
  {
    name: 'David Smith',
    age: 51,
    startDate: new Date('1/1/2012'),
    endDate: new Date('6/15/2018'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][4],
  },
  {
    name: 'Emily Johnson',
    age: 41,
    startDate: new Date('1/15/2014'),
    department: DEPARTMENTS[0],
    jobTitle: JOB_TITLES['Marketing'][2],
  },
  {
    name: 'Nicole Davidson',
    age: 22,
    startDate: new Date('11/1/2019'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][0],
  },
  {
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
<sky-toolbar>
  <sky-toolbar-item>
    <sky-search
      data-sky-id="inline-help-search"
      [debounceTime]="250"
      [searchText]="searchText()"
      (searchApply)="searchApplied($event)"
      (searchChange)="searchApplied($event)"
      (searchClear)="searchApplied($event)"
    />
  </sky-toolbar-item>
</sky-toolbar>

<sky-ag-grid-wrapper data-sky-id="inline-help-grid">
  <ag-grid-angular
    [gridOptions]="gridOptions"
    [overlayNoRowsTemplate]="noRowsTemplate"
    [quickFilterText]="searchText()"
    [rowData]="gridData"
    (modelUpdated)="showOverlayWhenEmpty($event)"
  />
</sky-ag-grid-wrapper>
```

#### example.component.spec.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyAgGridWrapperHarness, provideSkyAgGridTesting } from '@skyux/ag-grid/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyHelpInlineHarness } from '@skyux/help-inline/testing';
import { SkySearchHarness } from '@skyux/lookup/testing';
import { SkyDropdownHarness } from '@skyux/popovers/testing';

import { AgGridDataGridInlineHelpExampleComponent } from './example.component';

describe('AG Grid data grid inline help example', () => {
  async function setupTest(): Promise<{
    fixture: ComponentFixture<AgGridDataGridInlineHelpExampleComponent>;
    gridHarness: SkyAgGridWrapperHarness;
    loader: HarnessLoader;
  }> {
    await TestBed.configureTestingModule({
      imports: [AgGridDataGridInlineHelpExampleComponent],
      providers: [provideSkyAgGridTesting(), provideNoopSkyAnimations()],
    }).compileComponents();

    const fixture = TestBed.createComponent(AgGridDataGridInlineHelpExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    fixture.detectChanges();

    const gridHarness = await loader.getHarness(SkyAgGridWrapperHarness.with({ dataSkyId: 'inline-help-grid' }));
    // AG Grid renders outside the Angular zone, so wait for it to finish.
    await gridHarness.waitUntilRendered();

    return { fixture, gridHarness, loader };
  }

  it('should render the grid sorted by start date', async () => {
    const { gridHarness } = await setupTest();

    await expectAsync(gridHarness.getDisplayedColumnHeaderNames()).toBeResolvedTo([
      '',
      '',
      'Name',
      'Age',
      'Start date',
      'End date',
      'Department',
      'Title',
    ]);
    await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo([
      'Billy Bob',
      'Jane Deere',
      'David Smith',
      'Emily Johnson',
      'John Doe',
      'Nicole Davidson',
      'Carl Roberts',
    ]);
  });

  it('should alert when a column header inline help button is clicked', async () => {
    const { loader } = await setupTest();
    const alertSpy = spyOn(window, 'alert');
    const helpInlineHarness = await loader.getHarness(
      SkyHelpInlineHarness.with({
        ancestor: '.ag-header-cell[col-id="startDate"]',
      }),
    );

    await expectAsync(helpInlineHarness.getAriaLabel()).toBeResolvedTo('Information about Start date');
    await helpInlineHarness.click();

    expect(alertSpy).toHaveBeenCalledWith('Help was clicked for Start date.');
  });

  it('should filter rows when a search is applied and restore them when cleared', async () => {
    const { loader, gridHarness } = await setupTest();
    const searchHarness = await loader.getHarness(SkySearchHarness.with({ dataSkyId: 'inline-help-search' }));

    await gridHarness.waitUntilRendered(() => searchHarness.enterText('son'));

    await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo(['Emily Johnson', 'Nicole Davidson']);

    await gridHarness.waitUntilRendered(() => searchHarness.clickClearButton());

    expect((await gridHarness.getDisplayedCellValues('name')).length).toBe(7);
  });

  it('should show a message when no rows match the search', async () => {
    const { fixture, gridHarness, loader } = await setupTest();
    const searchHarness = await loader.getHarness(SkySearchHarness.with({ dataSkyId: 'inline-help-search' }));

    await gridHarness.waitUntilRendered(() => searchHarness.enterText('xyz'));

    await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo([]);
    // The no-rows overlay has no harness, so check its text directly.
    expect((fixture.nativeElement as HTMLElement).querySelector('.ag-overlay')?.textContent?.trim()).toBe(
      'No results found.',
    );
  });

  it('should alert when a context menu action is clicked', async () => {
    const { loader } = await setupTest();
    const alertSpy = spyOn(window, 'alert');

    const contextMenu = await loader.getHarness(
      SkyDropdownHarness.with({
        selector: '.ag-row[row-index="0"] sky-dropdown',
      }),
    );
    await contextMenu.clickDropdownButton();

    const menu = await contextMenu.getDropdownMenu();
    const items = await menu.getItems();
    await expectAsync(Promise.all(items.map((item) => item.getText()))).toBeResolvedTo([
      'Delete',
      'Mark inactive',
      'More info',
    ]);

    await (await menu.getItem({ text: 'Delete' })).click();

    expect(alertSpy).toHaveBeenCalledWith('Delete clicked for Billy Bob');
  });
});
```

#### inline-help.component.html

```html
<sky-help-inline
  ariaLabel="Information about {{ displayName }}"
  class="sky-control-help"
  (actionClick)="onHelpClick()"
/>
```

#### inline-help.component.ts

```typescript
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { SkyAgGridHeaderInfo } from '@skyux/ag-grid';
import { SkyHelpInlineModule } from '@skyux/help-inline';

@Component({
  selector: 'app-inline-help',
  templateUrl: './inline-help.component.html',
  styles: [
    `
      :host {
        display: block;
      }
    `,
  ],
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [SkyHelpInlineModule],
})
export class InlineHelpComponent {
  protected displayName: string | undefined;
  readonly #headerInfo = inject(SkyAgGridHeaderInfo);

  constructor() {
    this.displayName = this.#headerInfo.displayName;
  }

  protected onHelpClick(): void {
    alert(`Help was clicked for ${this.displayName}.`);
  }
}
```

### Basic setup with paging (without data manager)

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, effect, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { ActivatedRoute, NavigationEnd, Router } from '@angular/router';
import { SkyAgGridModule, SkyAgGridService, SkyCellType } from '@skyux/ag-grid';
import { SkyPagingModule } from '@skyux/lists';

import { AgGridAngular } from 'ag-grid-angular';
import {
  AllCommunityModule,
  ColDef,
  GridApi,
  GridOptions,
  GridReadyEvent,
  ModuleRegistry,
  ValueFormatterParams,
} from 'ag-grid-community';
import { filter, map } from 'rxjs/operators';

import { ContextMenuComponent } from './context-menu.component';
import { AG_GRID_DEMO_DATA, AgGridDemoRow } from './data';

ModuleRegistry.registerModules([AllCommunityModule]);

/**
 * @title Basic setup with paging (without data manager)
 */
@Component({
  selector: 'app-ag-grid-data-grid-paging-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [AgGridAngular, SkyAgGridModule, SkyPagingModule],
})
export class AgGridDataGridPagingExampleComponent {
  protected currentPage = 1;
  protected readonly pageSize = 3;

  #columnDefs: ColDef[] = [
    {
      colId: 'context',
      maxWidth: 50,
      sortable: false,
      cellRenderer: ContextMenuComponent,
    },
    {
      field: 'name',
      headerName: 'Name',
    },
    {
      field: 'age',
      headerName: 'Age',
      type: SkyCellType.Number,
      maxWidth: 60,
    },
    {
      field: 'startDate',
      headerName: 'Start date',
      type: SkyCellType.Date,
      sort: 'asc',
    },
    {
      field: 'endDate',
      headerName: 'End date',
      type: SkyCellType.Date,
      valueFormatter: (params: ValueFormatterParams<AgGridDemoRow, Date>) => this.#endDateFormatter(params),
    },
    {
      field: 'department',
      headerName: 'Department',
      type: SkyCellType.Autocomplete,
    },
    {
      field: 'jobTitle',
      headerName: 'Title',
      type: SkyCellType.Autocomplete,
    },
  ];

  protected gridData = AG_GRID_DEMO_DATA;
  protected gridOptions: GridOptions;

  #gridApi: GridApi | undefined;

  readonly #activatedRoute = inject(ActivatedRoute);
  readonly #agGridSvc = inject(SkyAgGridService);
  readonly #router = inject(Router);

  readonly #pageFromRoute = toSignal(
    this.#activatedRoute.queryParamMap.pipe(map((params) => Number(params.get('page') ?? '1'))),
    { initialValue: 1 },
  );

  readonly #navigationEnd = toSignal(this.#router.events.pipe(filter((event) => event instanceof NavigationEnd)));

  constructor() {
    const gridOptions: GridOptions = {
      columnDefs: this.#columnDefs,
      onGridReady: (gridReadyEvent): void => {
        this.onGridReady(gridReadyEvent);
      },
      rowSelection: { mode: 'singleRow' },
      pagination: true,
      suppressPaginationPanel: true,
      paginationPageSize: this.pageSize,
    };

    this.gridOptions = this.#agGridSvc.getGridOptions({
      gridOptions,
    });

    effect(() => {
      const page = this.#pageFromRoute();
      this.currentPage = page;
      this.#gridApi?.paginationGoToPage(this.currentPage - 1);
    });

    effect(() => {
      this.#navigationEnd();
      const page = this.#activatedRoute.snapshot.paramMap.get('page');
      if (page) {
        this.currentPage = Number(page);
        this.#gridApi?.paginationGoToPage(this.currentPage - 1);
      }
    });
  }

  public onGridReady(gridReadyEvent: GridReadyEvent): void {
    this.#gridApi = gridReadyEvent.api;
    this.#gridApi.paginationGoToPage(this.currentPage - 1);
  }

  protected async onPageChange(page: number): Promise<void> {
    await this.#router.navigate(['.'], {
      relativeTo: this.#activatedRoute,
      queryParams: { page: page.toString(10) },
      queryParamsHandling: 'merge',
    });
  }

  #endDateFormatter(params: ValueFormatterParams<AgGridDemoRow, Date>): string {
    return params.value
      ? params.value.toLocaleDateString('en-us', {
          year: 'numeric',
          month: '2-digit',
          day: '2-digit',
        })
      : 'N/A';
  }
}
```

#### context-menu.component.html

```html
<sky-dropdown buttonType="context-menu" [label]="contextMenuAriaLabel">
  <sky-dropdown-menu>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="deleteAriaLabel" (click)="actionClicked('Delete')">Delete</button>
    </sky-dropdown-item>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="markInactiveAriaLabel" (click)="actionClicked('Mark inactive')">
        Mark inactive
      </button>
    </sky-dropdown-item>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="moreInfoAriaLabel" (click)="actionClicked('More info')">
        More info
      </button>
    </sky-dropdown-item>
  </sky-dropdown-menu>
</sky-dropdown>
```

#### context-menu.component.ts

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyDropdownModule } from '@skyux/popovers';

import { ICellRendererAngularComp } from 'ag-grid-angular';
import { ICellRendererParams } from 'ag-grid-community';

import { AgGridDemoRow } from './data';

@Component({
  selector: 'app-context-menu',
  templateUrl: './context-menu.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [SkyDropdownModule],
})
export class ContextMenuComponent implements ICellRendererAngularComp {
  public contextMenuAriaLabel = '';
  public deleteAriaLabel = '';
  public markInactiveAriaLabel = '';
  public moreInfoAriaLabel = '';

  #name: string | undefined;

  public agInit(params: ICellRendererParams<AgGridDemoRow>): void {
    this.#name = params.data?.name;
    this.contextMenuAriaLabel = `Context menu for ${this.#name}`;
    this.deleteAriaLabel = `Delete ${this.#name}`;
    this.markInactiveAriaLabel = `Mark ${this.#name} inactive`;
    this.moreInfoAriaLabel = `More info for ${this.#name}`;
  }

  public refresh(): boolean {
    return false;
  }

  protected actionClicked(action: string): void {
    alert(`${action} clicked for ${this.#name}`);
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

export interface AgGridDemoRow {
  selected?: boolean;
  name: string;
  age: number;
  startDate: Date;
  endDate?: Date;
  department: AutocompleteOption;
  jobTitle?: AutocompleteOption;
}

export const AG_GRID_DEMO_DATA = [
  {
    name: 'Billy Bob',
    age: 55,
    startDate: new Date('12/1/1994'),
    department: DEPARTMENTS[3],
    jobTitle: JOB_TITLES['Customer Support'][1],
  },
  {
    name: 'Jane Deere',
    age: 33,
    startDate: new Date('7/15/2009'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][2],
  },
  {
    name: 'John Doe',
    age: 38,
    startDate: new Date('9/1/2017'),
    endDate: new Date('9/30/2017'),
    department: DEPARTMENTS[1],
  },
  {
    name: 'David Smith',
    age: 51,
    startDate: new Date('1/1/2012'),
    endDate: new Date('6/15/2018'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][4],
  },
  {
    name: 'Emily Johnson',
    age: 41,
    startDate: new Date('1/15/2014'),
    department: DEPARTMENTS[0],
    jobTitle: JOB_TITLES['Marketing'][2],
  },
  {
    name: 'Nicole Davidson',
    age: 22,
    startDate: new Date('11/1/2019'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][0],
  },
  {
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
<sky-ag-grid-wrapper data-sky-id="paging-grid">
  <ag-grid-angular [gridOptions]="gridOptions" [rowData]="gridData" />
</sky-ag-grid-wrapper>

<sky-paging
  data-sky-id="paging-grid-paging"
  [currentPage]="currentPage"
  [itemCount]="gridData.length"
  [pageSize]="pageSize"
  (currentPageChange)="onPageChange($event)"
/>
```

#### example.component.spec.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { RouterTestingHarness } from '@angular/router/testing';
import { SkyAgGridWrapperHarness, provideSkyAgGridTesting } from '@skyux/ag-grid/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyPagingHarness } from '@skyux/lists/testing';
import { SkyDropdownHarness } from '@skyux/popovers/testing';

import { AgGridDataGridPagingExampleComponent } from './example.component';

describe('AG Grid data grid paging example', () => {
  async function setupTest(route?: { path: string; url: string }): Promise<{
    gridHarness: SkyAgGridWrapperHarness;
    loader: HarnessLoader;
    pagingHarness: SkyPagingHarness;
  }> {
    TestBed.configureTestingModule({
      imports: [AgGridDataGridPagingExampleComponent],
      providers: [
        provideRouter(
          route
            ? [
                {
                  path: route.path,
                  component: AgGridDataGridPagingExampleComponent,
                },
              ]
            : [],
        ),
        provideSkyAgGridTesting(),
        provideNoopSkyAnimations(),
      ],
    });

    // Route tests navigate to the example so it can read the page from the URL.
    const fixture = route
      ? (await RouterTestingHarness.create(route.url)).fixture
      : TestBed.createComponent(AgGridDataGridPagingExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    fixture.detectChanges();

    const gridHarness = await loader.getHarness(SkyAgGridWrapperHarness.with({ dataSkyId: 'paging-grid' }));
    // AG Grid renders outside the Angular zone, so wait on the harness rather than `whenStable()`.
    await gridHarness.waitUntilRendered();

    const pagingHarness = await loader.getHarness(SkyPagingHarness.with({ dataSkyId: 'paging-grid-paging' }));

    return { gridHarness, loader, pagingHarness };
  }

  it('should render the first page of the grid', async () => {
    const { gridHarness, pagingHarness } = await setupTest();

    await expectAsync(gridHarness.getDisplayedColumnHeaderNames()).toBeResolvedTo([
      '',
      'Name',
      'Age',
      'Start date',
      'End date',
      'Department',
      'Title',
    ]);
    await expectAsync(pagingHarness.getCurrentPage()).toBeResolvedTo(1);
    await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo([
      'Billy Bob',
      'Jane Deere',
      'David Smith',
    ]);
    await expectAsync(gridHarness.getDisplayedCellValues('endDate')).toBeResolvedTo(['N/A', 'N/A', '06/15/2018']);
  });

  it('should page through the grid rows', async () => {
    const { gridHarness, pagingHarness } = await setupTest();

    await pagingHarness.clickNextButton();
    await expectAsync(pagingHarness.getCurrentPage()).toBeResolvedTo(2);
    await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo([
      'Emily Johnson',
      'John Doe',
      'Nicole Davidson',
    ]);

    await pagingHarness.clickPreviousButton();
    await expectAsync(pagingHarness.getCurrentPage()).toBeResolvedTo(1);
    await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo([
      'Billy Bob',
      'Jane Deere',
      'David Smith',
    ]);
  });

  it('should open the page specified by the "page" query parameter', async () => {
    const { gridHarness, pagingHarness } = await setupTest({
      path: '',
      url: '/?page=3',
    });

    await expectAsync(pagingHarness.getCurrentPage()).toBeResolvedTo(3);
    await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo(['Carl Roberts']);
  });

  it('should open the page specified by the "page" route parameter', async () => {
    const { gridHarness, pagingHarness } = await setupTest({
      path: ':page',
      url: '/2',
    });

    await expectAsync(pagingHarness.getCurrentPage()).toBeResolvedTo(2);
    await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo([
      'Emily Johnson',
      'John Doe',
      'Nicole Davidson',
    ]);
  });

  it('should alert when a context menu action is clicked', async () => {
    const { loader } = await setupTest();
    const alertSpy = spyOn(window, 'alert');

    const contextMenu = await loader.getHarness(
      SkyDropdownHarness.with({
        selector: '.ag-row[row-index="0"] sky-dropdown',
      }),
    );
    await contextMenu.clickDropdownButton();

    const menu = await contextMenu.getDropdownMenu();
    const items = await menu.getItems();
    await expectAsync(Promise.all(items.map((item) => item.getText()))).toBeResolvedTo([
      'Delete',
      'Mark inactive',
      'More info',
    ]);

    await (await menu.getItem({ text: 'Delete' })).click();

    expect(alertSpy).toHaveBeenCalledWith('Delete clicked for Billy Bob');
  });
});
```

### Basic setup with template ref column type (without data manager)

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, TemplateRef, inject, viewChild } from '@angular/core';
import { SkyAgGridModule, SkyAgGridService, SkyCellType, defineSkyAgGridColDef } from '@skyux/ag-grid';

import { AgGridAngular } from 'ag-grid-angular';
import { AllCommunityModule, ModuleRegistry } from 'ag-grid-community';

import { AG_GRID_DEMO_DATA, AgGridDemoRow } from './data';

ModuleRegistry.registerModules([AllCommunityModule]);

/**
 * @title Basic setup with template ref column type (without data manager)
 */
@Component({
  selector: 'app-ag-grid-data-grid-template-ref-column-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [AgGridAngular, SkyAgGridModule],
})
export class AgGridDataGridTemplateRefColumnExampleComponent {
  protected readonly boldColumn = viewChild<TemplateRef<unknown>>('boldColumn');
  protected readonly emphasizedColumn = viewChild<TemplateRef<unknown>>('emphasizedColumn');
  protected gridOptions = inject(SkyAgGridService).getGridOptions<AgGridDemoRow>({
    gridOptions: {
      columnDefs: [
        {
          field: 'name',
          headerName: 'Name',
          initialWidth: 150,
        },
        {
          field: 'age',
          headerName: 'Age',
          type: SkyCellType.Number,
          maxWidth: 80,
          resizable: false,
        },
        defineSkyAgGridColDef({
          field: 'department',
          headerName: 'Department',
          type: SkyCellType.Template,
          cellRendererParams: {
            template: this.boldColumn,
          },
          initialWidth: 220,
        }),
        defineSkyAgGridColDef({
          field: 'jobTitle',
          headerName: 'Title',
          type: SkyCellType.Template,
          cellRendererParams: {
            template: this.emphasizedColumn,
          },
          initialWidth: 220,
        }),
      ],
      rowData: AG_GRID_DEMO_DATA,
    },
  });
}
```

#### data.ts

```typescript
export interface AgGridDemoRow {
  name: string;
  age: number;
  department: string;
  jobTitle: string;
}

export const AG_GRID_DEMO_DATA = [
  {
    name: 'Billy Bob',
    age: 55,
    department: 'Customer Support',
    jobTitle: 'Customer Support Representative',
    jobLevel: '🥈',
  },
  {
    name: 'Jane Deere',
    age: 33,
    department: 'Engineering',
    jobTitle: 'Software Engineer',
    jobLevel: '🥇',
  },
  {
    name: 'John Doe',
    age: 38,
    department: 'Engineering',
    jobTitle: 'UX Designer',
  },
  {
    name: 'David Smith',
    age: 51,
    department: 'Engineering',
    jobTitle: 'Software Engineer',
    jobLevel: '🥉',
  },
  {
    name: 'Emily Johnson',
    age: 41,
    department: 'Marketing',
    jobTitle: 'Customer Support Representative',
  },
  {
    name: 'Nicole Davidson',
    age: 22,
    startDate: new Date('11/1/2019'),
    department: 'Marketing',
    jobTitle: 'Account Manager',
    jobLevel: '🥈',
  },
  {
    name: 'Carl Roberts',
    age: 23,
    startDate: new Date('11/1/2019'),
    department: 'Marketing',
    jobTitle: 'Social Media Coordinator',
    jobLevel: '🥇',
  },
];
```

#### example.component.html

```html
<ng-template #boldColumn let-value="value">
  <strong>{{ value }}</strong>
</ng-template>
<ng-template #emphasizedColumn let-value="value" let-row="row">
  @if (row['jobLevel']) {
  <span class="sky-theme-margin-right-s sky-pull-right">{{ row['jobLevel'] }}</span>
  }
  <em>{{ value }}</em>
</ng-template>
<sky-ag-grid-wrapper data-sky-id="template-ref-column-grid">
  <ag-grid-angular [gridOptions]="gridOptions" />
</sky-ag-grid-wrapper>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { SkyAgGridWrapperHarness, provideSkyAgGridTesting } from '@skyux/ag-grid/testing';
import { provideNoopSkyAnimations } from '@skyux/core';

import { AgGridDataGridTemplateRefColumnExampleComponent } from './example.component';

describe('AG Grid data grid template ref column example', () => {
  async function setupTest(): Promise<{
    gridHarness: SkyAgGridWrapperHarness;
    gridElement: HTMLElement;
  }> {
    await TestBed.configureTestingModule({
      imports: [AgGridDataGridTemplateRefColumnExampleComponent],
      providers: [provideSkyAgGridTesting(), provideNoopSkyAnimations()],
    }).compileComponents();

    const fixture = TestBed.createComponent(AgGridDataGridTemplateRefColumnExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    fixture.detectChanges();

    const gridHarness = await loader.getHarness(
      SkyAgGridWrapperHarness.with({ dataSkyId: 'template-ref-column-grid' }),
    );
    // AG Grid renders outside the Angular zone, so wait on the harness rather than `whenStable()`.
    await gridHarness.waitUntilRendered();
    fixture.detectChanges();

    return { gridHarness, gridElement: fixture.nativeElement as HTMLElement };
  }

  it('should render the grid with the expected columns', async () => {
    const { gridHarness } = await setupTest();

    await expectAsync(gridHarness.getDisplayedColumnHeaderNames()).toBeResolvedTo([
      'Name',
      'Age',
      'Department',
      'Title',
    ]);
  });

  it('should render cells using the template ref columns', async () => {
    const { gridElement } = await setupTest();
    // The templates' markup has no harness, so query the first row's cells directly.
    const departmentCell = gridElement.querySelector('.ag-row[row-index="0"] [col-id="department"]');
    const jobTitleCell = gridElement.querySelector('.ag-row[row-index="0"] [col-id="jobTitle"]');

    expect(departmentCell?.querySelector('strong')?.textContent?.trim()).toBe('Customer Support');
    expect(jobTitleCell?.querySelector('em')?.textContent?.trim()).toBe('Customer Support Representative');
    expect(jobTitleCell?.querySelector('.sky-pull-right')?.textContent?.trim()).toBe('🥈');
  });
});
```

### Basic setup with top scrollbar (without data manager)

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, inject, signal } from '@angular/core';
import { SkyAgGridModule, SkyAgGridService, SkyCellType, defineSkyAgGridColDef } from '@skyux/ag-grid';
import { SkyToolbarModule } from '@skyux/layout';
import { SkySearchModule } from '@skyux/lookup';

import { AgGridAngular } from 'ag-grid-angular';
import {
  AllCommunityModule,
  ColDef,
  GridOptions,
  ModelUpdatedEvent,
  ModuleRegistry,
  ValueFormatterParams,
} from 'ag-grid-community';
import { of } from 'rxjs';

import { ContextMenuComponent } from './context-menu.component';
import { AG_GRID_DEMO_DATA, AgGridDemoRow } from './data';

ModuleRegistry.registerModules([AllCommunityModule]);

/**
 * @title Basic setup with top scrollbar (without data manager)
 */
@Component({
  selector: 'app-ag-grid-data-grid-top-scroll-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [AgGridAngular, SkyAgGridModule, SkySearchModule, SkyToolbarModule],
})
export class AgGridDataGridTopScrollExampleComponent {
  protected gridData = AG_GRID_DEMO_DATA;
  protected gridOptions: GridOptions;
  protected readonly searchText = signal('');
  protected noRowsTemplate = `<div class="sky-theme-font-body-deemphasized-m">No results found.</div>`;

  #columnDefs: ColDef[] = [
    {
      colId: 'context',
      maxWidth: 50,
      sortable: false,
      cellRenderer: ContextMenuComponent,
    },
    defineSkyAgGridColDef({
      field: 'selected',
      type: SkyCellType.RowSelector,
      cellRendererParams: {
        // Could be a SkyAppResourcesService.getString call that returns an observable.
        label: (data: AgGridDemoRow) => of(`Select ${data.name}`),
      },
    }),
    {
      field: 'name',
      headerName: 'Name',
    },
    {
      field: 'age',
      headerName: 'Age',
      type: SkyCellType.Number,
      maxWidth: 60,
    },
    {
      field: 'startDate',
      headerName: 'Start date',
      type: SkyCellType.Date,
      sort: 'asc',
    },
    {
      field: 'endDate',
      headerName: 'End date',
      type: SkyCellType.Date,
      valueFormatter: (params: ValueFormatterParams<AgGridDemoRow, Date>) => this.#endDateFormatter(params),
    },
    {
      field: 'department',
      headerName: 'Department',
      type: SkyCellType.Autocomplete,
    },
    {
      field: 'jobTitle',
      headerName: 'Title',
      type: SkyCellType.Autocomplete,
    },
  ];

  readonly #agGridSvc = inject(SkyAgGridService);

  constructor() {
    this.gridOptions = this.#agGridSvc.getGridOptions({
      gridOptions: {
        columnDefs: this.#columnDefs,
        context: {
          enableTopScroll: true,
        },
      },
    });
  }

  protected searchApplied(searchText: string | void): void {
    this.searchText.set(searchText ?? '');
  }

  protected showOverlayWhenEmpty({ api }: ModelUpdatedEvent): void {
    if (api.getDisplayedRowCount() > 0) {
      api.hideOverlay();
    } else {
      api.showNoRowsOverlay();
    }
  }

  #endDateFormatter(params: ValueFormatterParams<AgGridDemoRow, Date>): string {
    return params.value
      ? params.value.toLocaleDateString('en-us', {
          year: 'numeric',
          month: '2-digit',
          day: '2-digit',
        })
      : 'N/A';
  }
}
```

#### context-menu.component.html

```html
<sky-dropdown buttonType="context-menu" [label]="contextMenuAriaLabel">
  <sky-dropdown-menu>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="deleteAriaLabel" (click)="actionClicked('Delete')">Delete</button>
    </sky-dropdown-item>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="markInactiveAriaLabel" (click)="actionClicked('Mark inactive')">
        Mark inactive
      </button>
    </sky-dropdown-item>
    <sky-dropdown-item>
      <button type="button" [attr.aria-label]="moreInfoAriaLabel" (click)="actionClicked('More info')">
        More info
      </button>
    </sky-dropdown-item>
  </sky-dropdown-menu>
</sky-dropdown>
```

#### context-menu.component.ts

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyDropdownModule } from '@skyux/popovers';

import { ICellRendererAngularComp } from 'ag-grid-angular';
import { ICellRendererParams } from 'ag-grid-community';

import { AgGridDemoRow } from './data';

@Component({
  selector: 'app-context-menu',
  templateUrl: './context-menu.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [SkyDropdownModule],
})
export class ContextMenuComponent implements ICellRendererAngularComp {
  public contextMenuAriaLabel = '';
  public deleteAriaLabel = '';
  public markInactiveAriaLabel = '';
  public moreInfoAriaLabel = '';

  #name: string | undefined;

  public agInit(params: ICellRendererParams<AgGridDemoRow>): void {
    this.#name = params.data?.name;
    this.contextMenuAriaLabel = `Context menu for ${this.#name}`;
    this.deleteAriaLabel = `Delete ${this.#name}`;
    this.markInactiveAriaLabel = `Mark ${this.#name} inactive`;
    this.moreInfoAriaLabel = `More info for ${this.#name}`;
  }

  public refresh(): boolean {
    return false;
  }

  protected actionClicked(action: string): void {
    alert(`${action} clicked for ${this.#name}`);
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

export interface AgGridDemoRow {
  selected?: boolean;
  name: string;
  age: number;
  startDate: Date;
  endDate?: Date;
  department: AutocompleteOption;
  jobTitle?: AutocompleteOption;
}

export const AG_GRID_DEMO_DATA = [
  {
    selected: true,
    name: 'Billy Bob',
    age: 55,
    startDate: new Date('12/1/1994'),
    department: DEPARTMENTS[3],
    jobTitle: JOB_TITLES['Customer Support'][1],
  },
  {
    selected: false,
    name: 'Jane Deere',
    age: 33,
    startDate: new Date('7/15/2009'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][2],
  },
  {
    selected: false,
    name: 'John Doe',
    age: 38,
    startDate: new Date('9/1/2017'),
    endDate: new Date('9/30/2017'),
    department: DEPARTMENTS[1],
  },
  {
    selected: false,
    name: 'David Smith',
    age: 51,
    startDate: new Date('1/1/2012'),
    endDate: new Date('6/15/2018'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][4],
  },
  {
    selected: true,
    name: 'Emily Johnson',
    age: 41,
    startDate: new Date('1/15/2014'),
    department: DEPARTMENTS[0],
    jobTitle: JOB_TITLES['Marketing'][2],
  },
  {
    selected: false,
    name: 'Nicole Davidson',
    age: 22,
    startDate: new Date('11/1/2019'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][0],
  },
  {
    selected: false,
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
<sky-toolbar>
  <sky-toolbar-item>
    <sky-search
      data-sky-id="top-scroll-search"
      [debounceTime]="250"
      [searchText]="searchText()"
      (searchApply)="searchApplied($event)"
      (searchChange)="searchApplied($event)"
      (searchClear)="searchApplied($event)"
    />
  </sky-toolbar-item>
</sky-toolbar>
<sky-ag-grid-wrapper data-sky-id="top-scroll-grid">
  <ag-grid-angular
    [gridOptions]="gridOptions"
    [overlayNoRowsTemplate]="noRowsTemplate"
    [quickFilterText]="searchText()"
    [rowData]="gridData"
    (modelUpdated)="showOverlayWhenEmpty($event)"
  />
</sky-ag-grid-wrapper>
```

#### example.component.spec.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyAgGridWrapperHarness, provideSkyAgGridTesting } from '@skyux/ag-grid/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkySearchHarness } from '@skyux/lookup/testing';
import { SkyDropdownHarness } from '@skyux/popovers/testing';

import { AgGridDataGridTopScrollExampleComponent } from './example.component';

describe('AG Grid data grid top scroll example', () => {
  async function setupTest(): Promise<{
    fixture: ComponentFixture<AgGridDataGridTopScrollExampleComponent>;
    loader: HarnessLoader;
    gridHarness: SkyAgGridWrapperHarness;
  }> {
    await TestBed.configureTestingModule({
      imports: [AgGridDataGridTopScrollExampleComponent],
      providers: [provideSkyAgGridTesting(), provideNoopSkyAnimations()],
    }).compileComponents();

    const fixture = TestBed.createComponent(AgGridDataGridTopScrollExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    fixture.detectChanges();

    const gridHarness = await loader.getHarness(SkyAgGridWrapperHarness.with({ dataSkyId: 'top-scroll-grid' }));
    // AG Grid renders outside the Angular zone, so wait for it to finish.
    await gridHarness.waitUntilRendered();

    return { fixture, loader, gridHarness };
  }

  it('should render the grid sorted by start date', async () => {
    const { gridHarness } = await setupTest();

    await expectAsync(gridHarness.getDisplayedColumnHeaderNames()).toBeResolvedTo([
      '',
      '',
      'Name',
      'Age',
      'Start date',
      'End date',
      'Department',
      'Title',
    ]);
    await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo([
      'Billy Bob',
      'Jane Deere',
      'David Smith',
      'Emily Johnson',
      'John Doe',
      'Nicole Davidson',
      'Carl Roberts',
    ]);
  });

  it('should show a scrollbar at the top of the grid', async () => {
    const { fixture } = await setupTest();

    expect(
      (fixture.nativeElement as HTMLElement).querySelector('[data-sky-id="top-scroll-grid"] .sky-ag-grid'),
    ).toHaveClass('sky-ag-grid-top-scrollbar');
  });

  it('should filter rows when a search is applied and restore them when cleared', async () => {
    const { loader, gridHarness } = await setupTest();
    const searchHarness = await loader.getHarness(SkySearchHarness.with({ dataSkyId: 'top-scroll-search' }));

    await gridHarness.waitUntilRendered(() => searchHarness.enterText('son'));

    await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo(['Emily Johnson', 'Nicole Davidson']);

    await gridHarness.waitUntilRendered(() => searchHarness.clickClearButton());

    expect((await gridHarness.getDisplayedCellValues('name')).length).toBe(7);
  });

  it('should show a message when no rows match the search', async () => {
    const { fixture, gridHarness, loader } = await setupTest();
    const searchHarness = await loader.getHarness(SkySearchHarness.with({ dataSkyId: 'top-scroll-search' }));

    await gridHarness.waitUntilRendered(() => searchHarness.enterText('xyz'));

    await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo([]);
    // The no-rows overlay has no harness, so check its text directly.
    expect((fixture.nativeElement as HTMLElement).querySelector('.ag-overlay')?.textContent?.trim()).toBe(
      'No results found.',
    );
  });

  it('should alert when a context menu action is clicked', async () => {
    const { loader } = await setupTest();
    const alertSpy = spyOn(window, 'alert');

    const contextMenu = await loader.getHarness(
      SkyDropdownHarness.with({
        selector: '.ag-row[row-index="0"] sky-dropdown',
      }),
    );
    await contextMenu.clickDropdownButton();

    const menu = await contextMenu.getDropdownMenu();
    const items = await menu.getItems();
    await expectAsync(Promise.all(items.map((item) => item.getText()))).toBeResolvedTo([
      'Delete',
      'Mark inactive',
      'More info',
    ]);

    await (await menu.getItem({ text: 'Delete' })).click();

    expect(alertSpy).toHaveBeenCalledWith('Delete clicked for Billy Bob');
  });
});
```
