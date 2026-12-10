---
Title: Data entry grid
Reference: https://developer.blackbaud.com/skyux/components/data-entry-grid
---

# Data entry grid

Data entry grids use the third-party [AG Grid library](https://www.ag-grid.com/angular-getting-started/) to provide a spreadsheet-like user interface to enter and edit large amounts of data. SKY UX provides styles, a service for default grid options, and components to render and edit cells. To learn about AG Grid and its capabilities, see the [getting-started guide](https://www.ag-grid.com/angular-getting-started/) and [additional documentation.](https://www.ag-grid.com/documentation-main/documentation.php)

## Choosing the right data grid

For guidance on choosing the appropriate data grid for your use case, see [Grids](./grids.md).

## Usage

### Use when

Use data entry grids when:

- Users have experience working with spreadsheets.
- Users edit many values at the same time.
- The dataset is large.

### Don't use when

Don't use data entry grids when:

- Data is view-only. Use [data grid](./data-grid.md) instead.
- Users need guidance for the task they are completing.
- Users only edit a small number of values at a time.
- The dataset is small.

## Anatomy

1

Header cell

2

Editable cell

3

Focused cell

4

Help button (optional)

5

Read-only cell (optional)

![image](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/data-entry-grid/anatomy.1d30011d.png)

## Options

### Disabled columns

To prevent users from editing the data in particular columns, disable the columns.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/data-entry-grid/options-disabled.b5acebc7.png)

### Help button

When you need to supplement a data entry grid column header with additional information but don't require persistent inline help, you can place a [help button](./help-inline.md) beside the header to invoke contextual user assistance.

### Validation

To call attention to incorrect formats in cells, such as incorrect dates or currency values, enable validation. The component handles the styling automatically, so you don't need to worry about rendering the styling, but you do need to provide validation messages.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/data-entry-grid/options-validation.3516b3b1.png)

## Accessibility

To provide a text equivalent for screen readers [to support accessibility](../learn/accessibility/README.md), provide a `headerName` on every column. Screen readers announce this column header as users navigate cells. Without it, the row context is lost. To render a column without a visible header, set `headerHidden` to `true`. For example, in a column of row actions, this hides the column header in the visual layout while keeping `headerName` available to assistive technology.

When a lookup cell needs an accessible name that is distinct from the column header, set `ariaLabel` or `ariaLabelledBy` on `SkyAgGridLookupProperties`. Otherwise the cell falls back to the column's `headerName`, `headerTooltip`, `field`, or `colId`, in that order.

## Related information

### Components

- [Data grid (preview)](./data-grid-component.md)
- [Data grid (advanced)](./data-grid.md)
- [Data manager](./data-manager.md)

### Guidelines

- [Form design](../design/guidelines/form-design.md)

## Installation

NPM package

`@skyux/ag-grid`[View in NPM](https://www.npmjs.com/package/@skyux/ag-grid) | [View in GitHub](https://github.com/blackbaud/skyux/blob/main/libs/components/ag-grid/src/lib/modules/ag-grid/ag-grid.module.ts#L38)

Install with NPM

`npm install --save-exact @skyux/ag-grid`

## Setup

In addition to the `@skyux/ag-grid` package, you need to install the [`ag-grid-angular`](https://www.ag-grid.com/angular-grid/) and [`ag-grid-community`](https://www.npmjs.com/package/ag-grid-community) packages.

If you use the data entry grid with [the enterprise version of AG Grid instead of the free community version](https://www.ag-grid.com/documentation/angular/licensing/), the data entry grid turns on all enterprise features by default.

## AG Grid styles

To add the SKY UX styles for AG Grid to your SPA, run `ng g @skyux/packages:add-ag-grid-styles --project _my-app_`. For editable grids, include the class `sky-ag-grid-editable` on the `ag-grid-angular` element.

## AG Grid wrapper component

The `sky-ag-grid-wrapper` component provides WCAG-compliant keyboard navigation and sticky column headers for grids that use auto height. Use the `sky-ag-grid-wrapper` component to wrap all instances of `ag-grid-angular`. The wrapper does not constrain standard AG Grid functionality.

## Data manager directive

If you use a data entry grid within a [data manager component](./data-manager.md), the `skyAgGridDataManagerAdapter` directive can manage some standard interactions between the data entry grid and the data manager service. Add the directive to the `sky-data-view` element that contains the data entry grid to initialize properties from the data state and keep the data entry grid in sync with the data state. When the data entry grid changes, the data state is updated, and when the data state changes, the data entry grid responds to the changes. The directive manages:

- column visibility and order
- selected rows
- active sort state when selected by column header

Other properties of the data state, such as filters and applying the sort, still need to be implemented for each use.

## Passing cell editor parameters

You can pass inputs to the SKY UX components used in cell editors via the [column definition's `cellEditorParams` property.](https://www.ag-grid.com/angular-data-grid/column-properties/) The component properties are nested under `skyComponentProperties`. All component properties should be supported, and you can see the defined types by importing `SkyCellEditorDatepickerProperties` or `SkyCellEditorAutocompleteProperties`. `cellEditorParams` can also be a function that returns a param object for dynamic editing params. See the demo for examples of using an object or a function.

## Using other SKY UX components in columns

For full control over a SKY UX component rendered in a cell, you can create your own [cell renderer](https://www.ag-grid.com/angular-data-grid/component-cell-renderer/) and place the component inside it. For example, to include a context menu in your grid, you create a cell renderer and place the context menu in the cell renderer. See the demo for an example.

Additionally, you can inject content into a SKY UX template ref column type. This is especially useful for data entry grids with row actions that need to be usable while editing neighboring cells. See the code examples for more information.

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

Combines [SkyCellType](./data-entry-grid.md#enum_sky-cell-type).Currency and [SkyCellType](./data-entry-grid.md#enum_sky-cell-type).Validator, where the value is displayed as a currency and passed to a validator function.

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

Combines [SkyCellType](./data-entry-grid.md#enum_sky-cell-type).Number and [SkyCellType](./data-entry-grid.md#enum_sky-cell-type).Validator, where the value is displayed as a number and passed to a validator function.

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

Cells in the column will be passed to a validator function that flags erroneous entries. You can set the validator function and message by passing a `SkyAgGridValidatorProperties` object as `skyComponentProperties` to [column definition's `cellRendererParams` property](https://www.ag-grid.com/angular-data-grid/column-properties/#reference-editing), like `skyComponentProperties.validator` and `skyComponentProperties.validatorMessage`. [SkyCellType](./data-entry-grid.md#enum_sky-cell-type).Validator can be combined with other cell types, such as [SkyCellType](./data-entry-grid.md#enum_sky-cell-type).Autocomplete or [SkyCellType](./data-entry-grid.md#enum_sky-cell-type).Date, by using the array syntax for the [column definition's `type` property](https://www.ag-grid.com/angular-data-grid/column-properties/#reference-editing).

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

Warning: **Deprecated.** Use [SkyAgGridAutocompleteProperties](./data-entry-grid.md#interface_sky-ag-grid-autocomplete-properties) instead.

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

Warning: **Deprecated.** Use [SkyAgGridDatepickerProperties](./data-entry-grid.md#interface_sky-ag-grid-datepicker-properties) instead.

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
import { ChangeDetectionStrategy, Component, inject, signal } from '@angular/core';
import { SkyAgGridModule, SkyAgGridService, SkyCellType, defineSkyAgGridColDef } from '@skyux/ag-grid';
import { SkyButton } from '@skyux/forms';
import { SkyToolbarModule } from '@skyux/layout';
import { SkySearchModule } from '@skyux/lookup';
import { SkyModalConfigurationInterface, SkyModalService } from '@skyux/modals';

import { AgGridAngular } from 'ag-grid-angular';
import { AllCommunityModule, ColDef, ModuleRegistry, ValueFormatterParams } from 'ag-grid-community';
import { of } from 'rxjs';

import { ContextMenuComponent } from './context-menu.component';
import { AG_GRID_DEMO_DATA, AgGridDemoRow } from './data';
import { EditModalContext } from './edit-modal-context';
import { EditModalComponent } from './edit-modal.component';

ModuleRegistry.registerModules([AllCommunityModule]);

/**
 * @title Basic setup (without data manager)
 */
@Component({
  selector: 'app-ag-grid-data-entry-grid-basic-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [AgGridAngular, SkyButton, SkyAgGridModule, SkySearchModule, SkyToolbarModule],
})
export class AgGridDataEntryGridBasicExampleComponent {
  // Copy the rows because the row selector writes the `selected` field back to each row.
  protected readonly gridData = signal<AgGridDemoRow[]>(AG_GRID_DEMO_DATA.map((row) => ({ ...row })));
  protected readonly searchText = signal('');

  readonly #columnDefs: ColDef[] = [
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
      headerName: 'Context menu',
      headerComponentParams: {
        headerHidden: true,
      },
    },
    defineSkyAgGridColDef({
      field: 'name',
      headerName: 'Name',
      type: SkyCellType.Text,
      cellRendererParams: {
        skyComponentProperties: {
          validator: (value: string): boolean => String(value).length <= 10,
          validatorMessage: `Value exceeds maximum length`,
        },
      },
    }),
    defineSkyAgGridColDef({
      field: 'age',
      headerName: 'Age',
      type: SkyCellType.Number,
      cellRendererParams: {
        skyComponentProperties: {
          validator: (value: number): boolean => value >= 18,
          validatorMessage: `Age must be 18+`,
        },
      },
      maxWidth: 60,
    }),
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
    {
      colId: 'validationCurrency',
      field: 'validationCurrency',
      headerName: 'Validation currency',
      type: [SkyCellType.CurrencyValidator],
    },
    defineSkyAgGridColDef({
      colId: 'validationDate',
      field: 'validationDate',
      headerName: 'Validation date',
      type: [SkyCellType.Date, SkyCellType.Validator],
      cellRendererParams: {
        skyComponentProperties: {
          validator: (value: Date): boolean => !!value && value > new Date(1985, 9, 26),
          validatorMessage: 'Enter a future date',
        },
      },
    }),
  ];

  readonly #modalSvc = inject(SkyModalService);

  protected gridOptions = inject(SkyAgGridService).getGridOptions({
    gridOptions: {
      columnDefs: this.#columnDefs,
    },
  });

  protected openModal(): void {
    const context = new EditModalContext();
    context.gridData = structuredClone(this.gridData());

    const options: SkyModalConfigurationInterface = {
      providers: [
        {
          provide: EditModalContext,
          useValue: context,
        },
      ],
      size: 'large',
    };

    const modalInstance = this.#modalSvc.open(EditModalComponent, options);

    modalInstance.closed.subscribe((result) => {
      if (result.reason === 'cancel' || result.reason === 'close') {
        alert('Edits canceled!');
      } else {
        this.gridData.set(result.data as AgGridDemoRow[]);
      }
    });
  }

  protected searchApplied(searchText: string | void): void {
    this.searchText.set(searchText ?? '');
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
  protected contextMenuAriaLabel = '';
  protected deleteAriaLabel = '';
  protected markInactiveAriaLabel = '';
  protected moreInfoAriaLabel = '';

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
    console.error(`${action} clicked for ${this.#name}`);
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
  department?: AutocompleteOption;
  jobTitle?: AutocompleteOption;
  validationCurrency?: number;
  validationDate?: Date;
}

export const AG_GRID_DEMO_DATA: AgGridDemoRow[] = [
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

#### edit-modal-context.ts

```typescript
import { AgGridDemoRow } from './data';

export class EditModalContext {
  public gridData: AgGridDemoRow[] = [];
}
```

#### edit-modal.component.html

```html
<sky-modal data-sky-id="edit-modal" headingText="Edit employee information">
  <sky-modal-content>
    <sky-ag-grid-wrapper data-sky-id="edit-grid">
      <ag-grid-angular class="sky-ag-grid-editable" [gridOptions]="gridOptions" [rowData]="gridData" />
    </sky-ag-grid-wrapper>
  </sky-modal-content>
  <sky-modal-footer>
    <sky-button
      buttonStyle="primary"
      data-sky-id="save-button"
      labelText="Save"
      (buttonClick)="instance.save(gridData)"
    />
    <sky-button buttonStyle="link" data-sky-id="cancel-button" labelText="Cancel" (buttonClick)="instance.cancel()" />
  </sky-modal-footer>
</sky-modal>
<ng-template #markInactiveAction let-value="value" let-row="row">
  <app-mark-inactive [name]="row?.name" />
</ng-template>
```

#### edit-modal.component.ts

```typescript
import { ChangeDetectionStrategy, Component, TemplateRef, inject, viewChild } from '@angular/core';
import {
  SkyAgGridAutocompleteProperties,
  SkyAgGridDatepickerProperties,
  SkyAgGridModule,
  SkyAgGridService,
  SkyCellType,
  defineSkyAgGridColDef,
} from '@skyux/ag-grid';
import { SkyButton } from '@skyux/forms';
import { SkyModalInstance, SkyModalModule } from '@skyux/modals';

import { AgGridAngular } from 'ag-grid-angular';
import { AllCommunityModule, ICellEditorParams, ModuleRegistry, ValueSetterParams } from 'ag-grid-community';

import { AgGridDemoRow, AutocompleteOption, DEPARTMENTS, JOB_TITLES } from './data';
import { EditModalContext } from './edit-modal-context';
import { MarkInactiveComponent } from './mark-inactive.component';

ModuleRegistry.registerModules([AllCommunityModule]);

@Component({
  selector: 'app-edit-modal',
  templateUrl: './edit-modal.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [AgGridAngular, SkyButton, SkyAgGridModule, SkyModalModule, MarkInactiveComponent],
})
export class EditModalComponent {
  protected readonly markInactiveAction = viewChild<TemplateRef<unknown>>('markInactiveAction');

  protected gridData = inject(EditModalContext).gridData;
  protected gridOptions = inject(SkyAgGridService).getEditableGridOptions<AgGridDemoRow>({
    gridOptions: {
      columnDefs: [
        defineSkyAgGridColDef({
          colId: 'markInactiveAction',
          headerName: 'Mark inactive',
          type: SkyCellType.Template,
          editable: true,
          cellRendererParams: {
            template: this.markInactiveAction,
          },
        }),
        defineSkyAgGridColDef({
          field: 'name',
          headerName: 'Name',
          type: SkyCellType.Text,
          cellRendererParams: {
            skyComponentProperties: {
              validator: (value: string): boolean => String(value).length <= 10,
              validatorMessage: `Value exceeds maximum length`,
            },
          },
          cellEditorParams: {
            skyComponentProperties: {
              maxlength: 10,
            },
          },
          editable: true,
        }),
        defineSkyAgGridColDef({
          field: 'age',
          headerName: 'Age',
          type: SkyCellType.Number,
          cellRendererParams: {
            skyComponentProperties: {
              validator: (value: number): boolean => value >= 18,
              validatorMessage: `Age must be 18+`,
            },
          },
          maxWidth: 60,
          cellEditorParams: {
            skyComponentProperties: {
              min: 18,
            },
          },
          editable: true,
        }),
        {
          field: 'startDate',
          headerName: 'Start date',
          type: SkyCellType.Date,
          sort: 'asc',
        },
        defineSkyAgGridColDef({
          field: 'endDate',
          headerName: 'End date',
          type: SkyCellType.Date,
          editable: true,
          cellEditorParams: (
            params: ICellEditorParams<AgGridDemoRow>,
          ): { skyComponentProperties: SkyAgGridDatepickerProperties } => {
            return {
              skyComponentProperties: { minDate: params.data.startDate },
            };
          },
        }),
        defineSkyAgGridColDef({
          field: 'department',
          headerName: 'Department',
          type: SkyCellType.Autocomplete,
          editable: true,
          cellEditorParams: {
            skyComponentProperties: {
              data: DEPARTMENTS,
            },
          },
          valueSetter: (params: ValueSetterParams<AgGridDemoRow, AutocompleteOption>): boolean => {
            if (params.newValue?.name === params.oldValue?.name) {
              return false;
            }

            params.data.department = params.newValue ?? undefined;
            // Job titles belong to a department, so clear the title when the
            // department changes. This must happen here rather than in
            // `onCellValueChanged`, because tabbing to the next cell starts
            // the job title editor before that event fires.
            params.data.jobTitle = undefined;
            params.api.refreshCells({ columns: ['jobTitle'] });

            return true;
          },
        }),
        defineSkyAgGridColDef({
          field: 'jobTitle',
          headerName: 'Title',
          type: SkyCellType.Autocomplete,
          editable: true,
          cellEditorParams: (
            params: ICellEditorParams<AgGridDemoRow>,
          ): { skyComponentProperties: SkyAgGridAutocompleteProperties } => {
            const department = params.data.department?.name;

            return {
              skyComponentProperties: {
                data: department ? JOB_TITLES[department] : [],
              },
            };
          },
        }),
        {
          colId: 'validationCurrency',
          field: 'validationCurrency',
          headerName: 'Validation currency',
          type: [SkyCellType.CurrencyValidator],
          editable: true,
        },
        defineSkyAgGridColDef({
          colId: 'validationDate',
          field: 'validationDate',
          headerName: 'Validation date',
          type: [SkyCellType.Date, SkyCellType.Validator],
          cellRendererParams: {
            skyComponentProperties: {
              validator: (value: Date): boolean => !!value && value > new Date(1985, 9, 26),
              validatorMessage: 'Please enter a future date',
            },
          },
          editable: true,
        }),
      ],
      stopEditingWhenCellsLoseFocus: true,
    },
  });

  protected readonly instance = inject(SkyModalInstance);
}
```

#### example.component.html

```html
<sky-toolbar>
  <sky-toolbar-item>
    <sky-button
      buttonStyle="primary"
      ariaHasPopup="dialog"
      data-sky-id="edit-button"
      labelText="Edit"
      (buttonClick)="openModal()"
    />
  </sky-toolbar-item>
  <sky-toolbar-item>
    <sky-search
      data-sky-id="employee-search"
      [debounceTime]="250"
      (searchApply)="searchApplied($event)"
      (searchChange)="searchApplied($event)"
      (searchClear)="searchApplied($event)"
    />
  </sky-toolbar-item>
</sky-toolbar>
<sky-ag-grid-wrapper data-sky-id="employee-grid">
  <ag-grid-angular [gridOptions]="gridOptions" [quickFilterText]="searchText()" [rowData]="gridData()" />
</sky-ag-grid-wrapper>
```

#### example.component.spec.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyAgGridWrapperHarness, provideSkyAgGridTesting } from '@skyux/ag-grid/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyButtonHarness, SkyCheckboxHarness } from '@skyux/forms/testing';
import { SkyAutocompleteHarness, SkySearchHarness } from '@skyux/lookup/testing';
import { SkyDropdownHarness } from '@skyux/popovers/testing';

import { AgGridDataEntryGridBasicExampleComponent } from './example.component';
import {
  clickButton,
  clickElement,
  enterValue,
  openEditModal,
  pressTab,
  startEditing,
  typeIntoEditor,
} from './spec-helpers';

describe('AG Grid data entry grid basic example', () => {
  async function setupTest(): Promise<{
    docLoader: HarnessLoader;
    fixture: ComponentFixture<AgGridDataEntryGridBasicExampleComponent>;
    gridHarness: SkyAgGridWrapperHarness;
    loader: HarnessLoader;
  }> {
    await TestBed.configureTestingModule({
      imports: [AgGridDataEntryGridBasicExampleComponent],
      providers: [provideSkyAgGridTesting(), provideNoopSkyAnimations()],
    }).compileComponents();

    const fixture = TestBed.createComponent(AgGridDataEntryGridBasicExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const docLoader = TestbedHarnessEnvironment.documentRootLoader(fixture);
    fixture.detectChanges();

    const gridHarness = await loader.getHarness(SkyAgGridWrapperHarness.with({ dataSkyId: 'employee-grid' }));

    // AG Grid renders outside the Angular zone, so wait for the grid itself
    // rather than relying on `fixture.whenStable()`.
    await gridHarness.waitUntilRendered();

    return { docLoader, fixture, gridHarness, loader };
  }

  function isCellInvalid(rowIndex: number, colId: string): boolean {
    return !!document
      .querySelector(`[data-sky-id="employee-grid"] .ag-row[row-index="${rowIndex}"] [col-id="${colId}"]`)
      ?.classList.contains('sky-ag-grid-cell-invalid');
  }

  it('should render employees sorted by start date', async () => {
    const { gridHarness } = await setupTest();

    await expectAsync(gridHarness.getDisplayedColumnHeaderNames()).toBeResolvedTo([
      '',
      'Context menu',
      'Name',
      'Age',
      'Start date',
      'End date',
      'Department',
      'Title',
      'Validation currency',
      'Validation date',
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
    // Billy Bob has no end date.
    const [billyBobEndDate] = await gridHarness.getDisplayedCellValues('endDate');
    expect(billyBobEndDate).toBe('N/A');
  });

  it('should flag cells that fail validation', async () => {
    await setupTest();

    // "Billy Bob" is within the 10 character limit.
    expect(isCellInvalid(0, 'name')).toBeFalse();
    // "Nicole Davidson" exceeds the 10 character limit.
    expect(isCellInvalid(5, 'name')).toBeTrue();
    // No validation date has been entered yet.
    expect(isCellInvalid(0, 'validationDate')).toBeTrue();
  });

  it('should toggle row selection', async () => {
    const { loader } = await setupTest();

    const billyBobCheckbox = await loader.getHarness(
      SkyCheckboxHarness.with({
        dataSkyId: 'row-checkbox',
        ancestor: '.ag-row[row-index="0"]',
      }),
    );
    await expectAsync(billyBobCheckbox.getLabelText()).toBeResolvedTo('Select Billy Bob');

    await expectAsync(billyBobCheckbox.isChecked()).toBeResolvedTo(true);

    await billyBobCheckbox.uncheck();
    await expectAsync(billyBobCheckbox.isChecked()).toBeResolvedTo(false);
  });

  it('should filter rows using the search', async () => {
    const { gridHarness, loader } = await setupTest();
    const search = await loader.getHarness(SkySearchHarness.with({ dataSkyId: 'employee-search' }));

    await gridHarness.waitUntilRendered(async () => {
      await search.enterText('Billy');
      await search.clickSubmitButton();
    });

    await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo(['Billy Bob']);

    await gridHarness.waitUntilRendered(() => search.clickClearButton());

    const names = await gridHarness.getDisplayedCellValues('name');
    expect(names.length).toBe(7);
  });

  it('should log the selected context menu action', async () => {
    const { loader } = await setupTest();
    const consoleSpy = spyOn(console, 'error');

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

    expect(consoleSpy).toHaveBeenCalledWith('Mark inactive clicked for Billy Bob');
  });

  describe('edit modal', () => {
    let alertSpy: jasmine.Spy;

    beforeEach(() => {
      alertSpy = spyOn(window, 'alert');
    });

    it('should log when a row is marked inactive', async () => {
      const { docLoader } = await setupTest();
      const consoleSpy = spyOn(console, 'error');
      await openEditModal(docLoader);

      const markInactiveButton = await docLoader.getHarness(
        SkyButtonHarness.with({ dataSkyId: 'mark-inactive-button' }),
      );
      await expectAsync(markInactiveButton.getAriaLabel()).toBeResolvedTo('Mark Billy Bob inactive');
      await markInactiveButton.click();

      expect(consoleSpy).toHaveBeenCalledWith('Mark inactive action clicked for Billy Bob');

      await clickButton(docLoader, 'cancel-button');
    });

    it('should save edits to the grid', async () => {
      const { docLoader, fixture, gridHarness } = await setupTest();
      await openEditModal(docLoader);

      await typeIntoEditor(fixture, await startEditing(fixture, 0, 'name'), 'Bobby');
      await typeIntoEditor(fixture, await startEditing(fixture, 0, 'validationDate'), '01/01/2020');

      await gridHarness.waitUntilRendered(() => clickButton(docLoader, 'save-button'));

      const [billyBobName] = await gridHarness.getDisplayedCellValues('name');
      expect(billyBobName).toBe('Bobby');
      expect(isCellInvalid(0, 'validationDate')).toBeFalse();
    });

    it('should alert when edits are canceled or the modal is closed', async () => {
      const { docLoader, fixture, gridHarness } = await setupTest();

      await openEditModal(docLoader);
      await typeIntoEditor(fixture, await startEditing(fixture, 0, 'name'), 'Discarded');
      await clickButton(docLoader, 'cancel-button');

      expect(alertSpy).toHaveBeenCalledOnceWith('Edits canceled!');
      const [billyBobName] = await gridHarness.getDisplayedCellValues('name');
      expect(billyBobName).toBe('Billy Bob');

      await openEditModal(docLoader);
      await clickElement(fixture, '.sky-modal-btn-close');

      expect(alertSpy).toHaveBeenCalledTimes(2);
    });

    it('should not allow an end date before the start date', async () => {
      const { docLoader, fixture } = await setupTest();
      await openEditModal(docLoader);

      // Billy Bob started on 12/1/1994.
      const endDateEditor = await startEditing(fixture, 0, 'endDate');

      await enterValue(fixture, endDateEditor, '01/01/1990');
      expect(endDateEditor).toHaveClass('ng-invalid');

      await enterValue(fixture, endDateEditor, '01/01/2000');
      expect(endDateEditor).not.toHaveClass('ng-invalid');

      await clickButton(docLoader, 'cancel-button');
    });

    it('should clear the job title when the department changes', async () => {
      const { docLoader, fixture } = await setupTest();
      const modalGridHarness = await openEditModal(docLoader);

      await startEditing(fixture, 0, 'department');
      const department = await docLoader.getHarness(SkyAutocompleteHarness);
      await (await department.getControl()).setValue('Sales');
      await department.selectSearchResult({ text: 'Sales' });
      // Tab saves the department and starts editing the job title.
      await modalGridHarness.waitUntilRendered(() => pressTab(fixture));

      const [billyBobJobTitle] = await modalGridHarness.getDisplayedCellValues('jobTitle');
      expect(billyBobJobTitle).toBe('');

      // Job title options are limited to the selected department.
      const jobTitle = await docLoader.getHarness(SkyAutocompleteHarness);
      await (await jobTitle.getControl()).setValue('e');
      await expectAsync(jobTitle.getSearchResultsText()).toBeResolvedTo([
        'Business Development Representative',
        'Account Executive',
      ]);

      await clickButton(docLoader, 'cancel-button');
    });

    it('should keep the job title when the department does not change', async () => {
      const { docLoader, fixture } = await setupTest();
      const modalGridHarness = await openEditModal(docLoader);

      await startEditing(fixture, 0, 'department');
      const department = await docLoader.getHarness(SkyAutocompleteHarness);
      await (await department.getControl()).setValue('Customer Support');
      await department.selectSearchResult({ text: 'Customer Support' });
      await pressTab(fixture);

      const [billyBobJobTitle] = await modalGridHarness.getDisplayedCellValues('jobTitle');
      expect(billyBobJobTitle).toBe('Account Manager');

      await clickButton(docLoader, 'cancel-button');
    });

    it('should not offer job titles when the department is cleared', async () => {
      const { docLoader, fixture } = await setupTest();
      const modalGridHarness = await openEditModal(docLoader);

      await startEditing(fixture, 0, 'department');
      const department = await docLoader.getHarness(SkyAutocompleteHarness);
      await (await department.getControl()).clear();
      await modalGridHarness.waitUntilRendered(() => pressTab(fixture));

      const jobTitle = await docLoader.getHarness(SkyAutocompleteHarness);
      await (await jobTitle.getControl()).setValue('e');
      await expectAsync(jobTitle.getSearchResultsText()).toBeResolvedTo([]);

      await clickButton(docLoader, 'cancel-button');
    });
  });
});
```

#### mark-inactive.component.html

```html
<sky-button
  buttonStyle="link-inline"
  data-sky-id="mark-inactive-button"
  labelText="Mark inactive"
  [ariaLabel]="markInactiveAriaLabel"
  (buttonClick)="markInactive()"
/>
```

#### mark-inactive.component.ts

```typescript
import { ChangeDetectionStrategy, Component, Input } from '@angular/core';
import { SkyButton } from '@skyux/forms';

@Component({
  selector: 'app-mark-inactive',
  templateUrl: './mark-inactive.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [SkyButton],
})
export class MarkInactiveComponent {
  @Input()
  public set name(value: string | undefined) {
    this.#_name = value;
    if (value) {
      this.markInactiveAriaLabel = `Mark ${value} inactive`;
    }
  }

  public get name(): string | undefined {
    return this.#_name;
  }

  protected markInactiveAriaLabel = '';

  #_name: string | undefined;

  protected markInactive(): void {
    console.error(`Mark inactive action clicked for ${this.name}`);
  }
}
```

#### spec-helpers.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { ComponentFixture } from '@angular/core/testing';
import { SkyAgGridWrapperHarness } from '@skyux/ag-grid/testing';
import { SkyButtonHarness } from '@skyux/forms/testing';

async function settle(fixture: ComponentFixture<unknown>): Promise<void> {
  fixture.detectChanges();
  await fixture.whenStable();
}

export async function clickButton(docLoader: HarnessLoader, dataSkyId: string): Promise<void> {
  const button = await docLoader.getHarness(SkyButtonHarness.with({ dataSkyId }));
  await button.click();
}

export async function openEditModal(docLoader: HarnessLoader): Promise<SkyAgGridWrapperHarness> {
  await clickButton(docLoader, 'edit-button');

  const modalGridHarness = await docLoader.getHarness(SkyAgGridWrapperHarness.with({ dataSkyId: 'edit-grid' }));
  await modalGridHarness.waitUntilRendered();

  return modalGridHarness;
}

/**
 * Starts editing a modal grid cell the way a keyboard user would, by focusing
 * the cell and pressing Enter, and returns the editor's input.
 */
export async function startEditing(
  fixture: ComponentFixture<unknown>,
  rowIndex: number,
  colId: string,
): Promise<HTMLInputElement> {
  const cell = document.querySelector<HTMLElement>(
    `[data-sky-id="edit-grid"] .ag-row[row-index="${rowIndex}"] [col-id="${colId}"]`,
  )!;
  cell.focus();
  cell.dispatchEvent(new KeyboardEvent('keydown', { key: 'Enter', bubbles: true }));
  await settle(fixture);

  return document.activeElement as HTMLInputElement;
}

export async function enterValue(
  fixture: ComponentFixture<unknown>,
  editor: HTMLInputElement,
  value: string,
): Promise<void> {
  editor.value = value;
  editor.dispatchEvent(new Event('input', { bubbles: true }));
  editor.dispatchEvent(new Event('change', { bubbles: true }));
  await settle(fixture);
}

/**
 * Types a value into a cell editor and presses Enter to save it.
 */
export async function typeIntoEditor(
  fixture: ComponentFixture<unknown>,
  editor: HTMLInputElement,
  value: string,
): Promise<void> {
  await enterValue(fixture, editor, value);
  editor.dispatchEvent(new KeyboardEvent('keydown', { key: 'Enter', bubbles: true }));
  await settle(fixture);
}

export async function pressTab(fixture: ComponentFixture<unknown>): Promise<void> {
  document.activeElement?.dispatchEvent(new KeyboardEvent('keydown', { key: 'Tab', bubbles: true }));
  await settle(fixture);
}

/**
 * Clicks an element that has no harness, such as the modal's close button.
 */
export async function clickElement(fixture: ComponentFixture<unknown>, selector: string): Promise<void> {
  document.querySelector<HTMLElement>(selector)?.click();
  await settle(fixture);
}
```

### Data manager setup

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, ChangeDetectorRef, Component, inject, signal } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { SkyDataManagerModule, SkyDataManagerService, SkyDataManagerState } from '@skyux/data-manager';
import { SkyFilterBarModule, SkyFilterItemLookupSearchAsyncArgs } from '@skyux/filter-bar';
import { SkyButton } from '@skyux/forms';
import { SkyListSummaryModule } from '@skyux/lists';
import { SkyModalConfigurationInterface, SkyModalService } from '@skyux/modals';

import { map } from 'rxjs';

import { AG_GRID_DEMO_DATA, AgGridDemoRow } from './data';
import { EditModalContext } from './edit-modal-context';
import { EditModalComponent } from './edit-modal.component';
import { ExampleService } from './example.service';
import { SalesModalComponent } from './sales-modal.component';
import { ViewGridComponent } from './view-grid.component';

const SOURCE_ID = 'data_entry_grid_data_manager_example_id';

/**
 * @title Data manager setup
 */
@Component({
  selector: 'app-ag-grid-data-entry-grid-data-manager-added-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  providers: [SkyDataManagerService],
  imports: [ViewGridComponent, SkyButton, SkyDataManagerModule, SkyFilterBarModule, SkyListSummaryModule],
})
export class AgGridDataEntryGridDataManagerAddedExampleComponent {
  protected readonly items = signal<AgGridDemoRow[]>(AG_GRID_DEMO_DATA);

  protected readonly salesModal = SalesModalComponent;

  readonly #dataManagerConfig = {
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
  };

  readonly #changeDetectorRef = inject(ChangeDetectorRef);
  readonly #dataManagerSvc = inject(SkyDataManagerService);
  readonly #exampleSvc = inject(ExampleService);
  readonly #modalSvc = inject(SkyModalService);

  protected readonly recordCount = toSignal(
    this.#dataManagerSvc.getDataSummaryUpdates(SOURCE_ID).pipe(map((summary) => summary.itemsMatching)),
    { initialValue: 0 },
  );

  constructor() {
    this.#dataManagerSvc.initDataManager({
      activeViewId: 'dataEntryGridWithDataManagerView',
      dataManagerConfig: this.#dataManagerConfig,
      defaultDataState: new SkyDataManagerState({}),
    });
  }

  protected openModal(): void {
    const context = new EditModalContext();
    context.gridData = structuredClone(this.items());

    this.#changeDetectorRef.markForCheck();

    const options: SkyModalConfigurationInterface = {
      providers: [
        {
          provide: EditModalContext,
          useValue: context,
        },
      ],
      size: 'large',
    };

    const modalInstance = this.#modalSvc.open(EditModalComponent, options);

    modalInstance.closed.subscribe((result) => {
      if (result.reason === 'cancel' || result.reason === 'close') {
        alert('Edits canceled!');
      } else {
        this.items.set(result.data as AgGridDemoRow[]);
      }
      this.#changeDetectorRef.markForCheck();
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
  department?: AutocompleteOption;
  jobTitle?: AutocompleteOption;
  validationCurrency?: number;
  validationDate?: Date;
}

export const AG_GRID_DEMO_DATA: AgGridDemoRow[] = [
  {
    id: '4b7f07b6-d8d3-41cd-84ad-f3ed51cee5c0',
    selected: true,
    name: 'Billy Bob',
    age: 55,
    startDate: new Date('12/1/1994'),
    department: DEPARTMENTS[3],
    jobTitle: JOB_TITLES['Customer Support'][1],
  },
  {
    id: 'aea50a38-aa1e-44e0-94b5-52d3f577767f',
    selected: false,
    name: 'Jane Deere',
    age: 33,
    startDate: new Date('7/15/2009'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][2],
  },
  {
    id: 'e74afbe4-5016-4a20-9803-30a301835c4f',
    selected: false,
    name: 'John Doe',
    age: 38,
    startDate: new Date('9/1/2017'),
    endDate: new Date('9/30/2017'),
    department: DEPARTMENTS[1],
    jobTitle: JOB_TITLES['Sales'][1],
  },
  {
    id: '0274faf9-388e-497d-bced-f2bef3eafcfd',
    selected: false,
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
    selected: false,
    name: 'Nicole Davidson',
    age: 22,
    startDate: new Date('11/1/2019'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][0],
  },
  {
    id: 'a8456cf4-4f8d-40ee-a91a-ece9c2327fe4',
    selected: false,
    name: 'Carl Roberts',
    age: 23,
    startDate: new Date('11/1/2019'),
    department: DEPARTMENTS[2],
    jobTitle: JOB_TITLES['Engineering'][3],
  },
];
```

#### edit-modal-context.ts

```typescript
import { AgGridDemoRow } from './data';

export class EditModalContext {
  public gridData: AgGridDemoRow[] = [];
}
```

#### edit-modal.component.html

```html
<sky-modal headingText="Edit employee information">
  <sky-modal-content>
    <sky-ag-grid-wrapper data-sky-id="edit-employees-grid">
      <ag-grid-angular class="sky-ag-grid-editable" [gridOptions]="gridOptions" />
    </sky-ag-grid-wrapper>
  </sky-modal-content>
  <sky-modal-footer>
    <sky-button buttonStyle="primary" data-sky-id="save-button" labelText="Save" (buttonClick)="saveData()" />
    <sky-button buttonStyle="link" data-sky-id="cancel-button" labelText="Cancel" (buttonClick)="instance.cancel()" />
  </sky-modal-footer>
</sky-modal>
```

#### edit-modal.component.ts

```typescript
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import {
  SkyAgGridAutocompleteProperties,
  SkyAgGridDatepickerProperties,
  SkyAgGridModule,
  SkyAgGridService,
  SkyCellType,
  defineSkyAgGridColDef,
} from '@skyux/ag-grid';
import { SkyButton } from '@skyux/forms';
import { SkyModalInstance, SkyModalModule } from '@skyux/modals';

import { AgGridAngular } from 'ag-grid-angular';
import { AllCommunityModule, ICellEditorParams, ModuleRegistry, ValueSetterParams } from 'ag-grid-community';

import { AgGridDemoRow, AutocompleteOption, DEPARTMENTS, JOB_TITLES } from './data';
import { EditModalContext } from './edit-modal-context';

ModuleRegistry.registerModules([AllCommunityModule]);

@Component({
  selector: 'app-edit-modal',
  templateUrl: './edit-modal.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [AgGridAngular, SkyButton, SkyAgGridModule, SkyModalModule],
})
export class EditModalComponent {
  protected readonly gridData = inject(EditModalContext).gridData;
  protected readonly gridOptions = inject(SkyAgGridService).getEditableGridOptions<AgGridDemoRow>({
    gridOptions: {
      columnDefs: [
        {
          field: 'name',
          headerName: 'Name',
        },
        {
          field: 'age',
          headerName: 'Age',
          type: SkyCellType.Number,
          maxWidth: 60,
          editable: true,
        },
        {
          field: 'startDate',
          headerName: 'Start date',
          type: SkyCellType.Date,
          sort: 'asc',
        },
        defineSkyAgGridColDef({
          field: 'endDate',
          headerName: 'End date',
          type: SkyCellType.Date,
          editable: true,
          cellEditorParams: (
            params: ICellEditorParams<AgGridDemoRow>,
          ): { skyComponentProperties: SkyAgGridDatepickerProperties } => {
            return {
              skyComponentProperties: {
                minDate: params.data.startDate,
              },
            };
          },
        }),
        defineSkyAgGridColDef({
          field: 'department',
          headerName: 'Department',
          type: SkyCellType.Autocomplete,
          editable: true,
          cellEditorParams: {
            skyComponentProperties: {
              data: DEPARTMENTS,
            },
          },
          valueSetter: (params: ValueSetterParams<AgGridDemoRow, AutocompleteOption>): boolean => {
            if (params.newValue?.name === params.oldValue?.name) {
              return false;
            }

            params.data.department = params.newValue ?? undefined;
            // Job titles belong to a department, so clear the title when the
            // department changes. This must happen here rather than in
            // `onCellValueChanged`, because tabbing to the next cell starts
            // the job title editor before that event fires.
            params.data.jobTitle = undefined;
            params.api.refreshCells({ columns: ['jobTitle'] });

            return true;
          },
        }),
        defineSkyAgGridColDef({
          field: 'jobTitle',
          headerName: 'Title',
          type: SkyCellType.Autocomplete,
          editable: true,
          cellEditorParams: (
            params: ICellEditorParams<AgGridDemoRow>,
          ): { skyComponentProperties: SkyAgGridAutocompleteProperties } => {
            const department = params.data.department?.name;

            return {
              skyComponentProperties: {
                data: department ? JOB_TITLES[department] : [],
              },
            };
          },
        }),
        {
          colId: 'validationCurrency',
          field: 'validationCurrency',
          headerName: 'Validation currency',
          type: [SkyCellType.CurrencyValidator],
          editable: true,
        },
        defineSkyAgGridColDef({
          colId: 'validationDate',
          field: 'validationDate',
          headerName: 'Validation date',
          type: [SkyCellType.Date, SkyCellType.Validator],
          cellRendererParams: {
            skyComponentProperties: {
              validator: (value: Date): boolean => !!value && value > new Date(1985, 9, 26),
              validatorMessage: 'Enter a future date.',
            },
          },
          editable: true,
        }),
      ],
      rowData: this.gridData,
      stopEditingWhenCellsLoseFocus: true,
    },
  });

  protected readonly instance = inject(SkyModalInstance);

  protected saveData(): void {
    this.instance.save(this.gridData);
  }
}
```

#### example.component.html

```html
<sky-data-manager data-sky-id="employees-data-manager">
  <sky-data-manager-toolbar>
    <sky-data-manager-toolbar-left-item>
      <sky-button
        buttonStyle="primary"
        ariaHasPopup="dialog"
        data-sky-id="edit-button"
        labelText="Edit"
        (buttonClick)="openModal()"
      />
    </sky-data-manager-toolbar-left-item>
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
    <sky-list-summary data-sky-id="employees-list-summary">
      <sky-list-summary-item [labelText]="recordCount() === 1 ? 'Record' : 'Records'" [value]="recordCount()" />
    </sky-list-summary>
  </sky-data-manager-toolbar>
  <app-view-grid [items]="items()" />
</sky-data-manager>
```

#### example.component.spec.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyAgGridWrapperHarness, provideSkyAgGridTesting } from '@skyux/ag-grid/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyDataManagerHarness } from '@skyux/data-manager/testing';
import { SkyFilterBarHarness } from '@skyux/filter-bar/testing';
import { SkyCheckboxHarness } from '@skyux/forms/testing';
import { SkyListSummaryHarness } from '@skyux/lists/testing';
import { SkyAutocompleteHarness, SkySelectionModalHarness } from '@skyux/lookup/testing';
import { SkyConfirmHarness } from '@skyux/modals/testing';
import { SkyDropdownHarness } from '@skyux/popovers/testing';

import { of } from 'rxjs';

import { JOB_TITLES } from './data';
import { AgGridDataEntryGridDataManagerAddedExampleComponent } from './example.component';
import { ExampleService } from './example.service';
import {
  clickButton,
  clickElement,
  enterValue,
  openEditModal,
  pressTab,
  startEditing,
  typeIntoEditor,
} from './spec-helpers';

describe('AG Grid data entry grid data manager example', () => {
  // The grid sorts rows by start date by default.
  const DEFAULT_ORDER = [
    'Billy Bob',
    'Jane Deere',
    'David Smith',
    'Emily Johnson',
    'John Doe',
    'Nicole Davidson',
    'Carl Roberts',
  ];

  async function setupTest(): Promise<{
    fixture: ComponentFixture<AgGridDataEntryGridDataManagerAddedExampleComponent>;
    loader: HarnessLoader;
    docLoader: HarnessLoader;
    dataManagerHarness: SkyDataManagerHarness;
    gridHarness: SkyAgGridWrapperHarness;
  }> {
    await TestBed.configureTestingModule({
      imports: [AgGridDataEntryGridDataManagerAddedExampleComponent],
      providers: [provideSkyAgGridTesting(), provideNoopSkyAnimations()],
    }).compileComponents();

    const fixture = TestBed.createComponent(AgGridDataEntryGridDataManagerAddedExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const docLoader = TestbedHarnessEnvironment.documentRootLoader(fixture);
    fixture.detectChanges();

    const dataManagerHarness = await loader.getHarness(
      SkyDataManagerHarness.with({ dataSkyId: 'employees-data-manager' }),
    );
    const gridHarness = await loader.getHarness(SkyAgGridWrapperHarness.with({ dataSkyId: 'employees-grid' }));

    // AG Grid renders outside the Angular zone, so wait for the grid itself
    // rather than relying on `fixture.whenStable()`.
    await gridHarness.waitUntilRendered();

    return { fixture, loader, docLoader, dataManagerHarness, gridHarness };
  }

  async function getFilterBar(loader: HarnessLoader): Promise<SkyFilterBarHarness> {
    return await loader.getHarness(SkyFilterBarHarness.with({ dataSkyId: 'employees-filter-bar' }));
  }

  it('should render employees sorted by start date with a record count', async () => {
    const { gridHarness, loader } = await setupTest();

    await expectAsync(gridHarness.getDisplayedColumnHeaderNames()).toBeResolvedTo([
      '',
      'Context menu',
      'Name',
      'Age',
      'Start date',
      'End date',
      'Department',
      'Title',
      'Validation currency',
      'Validation date',
    ]);
    await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo(DEFAULT_ORDER);
    // Billy Bob has no end date.
    const [billyBobEndDate] = await gridHarness.getDisplayedCellValues('endDate');
    expect(billyBobEndDate).toBe('N/A');

    const listSummary = await loader.getHarness(SkyListSummaryHarness.with({ dataSkyId: 'employees-list-summary' }));
    const [recordCount] = await listSummary.getSummaryItems();
    await expectAsync(recordCount.getValueText()).toBeResolvedTo('7');
    await expectAsync(recordCount.getLabelText()).toBeResolvedTo('Records');
  });

  it('should alert the selected context menu action', async () => {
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

  describe('data manager toolbar', () => {
    it('should search rows by name', async () => {
      const { dataManagerHarness, gridHarness } = await setupTest();
      const search = await (await dataManagerHarness.getToolbar()).getSearch();

      await gridHarness.waitUntilRendered(async () => {
        await search?.enterText('john');
        await search?.clickSubmitButton();
      });

      await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo(['Emily Johnson', 'John Doe']);

      await gridHarness.waitUntilRendered(async () => {
        await search?.clickClearButton();
      });

      await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo(DEFAULT_ORDER);
    });

    it('should show and hide columns using the column picker', async () => {
      const { dataManagerHarness, gridHarness } = await setupTest();
      const columnPicker = await (await dataManagerHarness.getToolbar()).openColumnPicker();

      await columnPicker.clearAll();
      await columnPicker.selectColumns({ titleText: 'Name' });
      await gridHarness.waitUntilRendered(() => columnPicker.saveAndClose());

      // Columns that are always displayed are not listed in the column picker.
      await expectAsync(gridHarness.getDisplayedColumnIds()).toBeResolvedTo(['selected', 'context', 'name']);
    });
  });

  describe('filter bar', () => {
    it('should hide sales employees', async () => {
      const { docLoader, gridHarness, loader } = await setupTest();
      const filterBar = await getFilterBar(loader);

      await (await filterBar.getItem({ filterId: 'hideSales' })).click();
      await (await docLoader.getHarness(SkyCheckboxHarness.with({ dataSkyId: 'hide-sales-checkbox' }))).check();
      await gridHarness.waitUntilRendered(() => clickButton(docLoader, 'apply-button'));

      await expectAsync(filterBar.hasActiveFilters()).toBeResolvedTo(true);
      await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo(
        DEFAULT_ORDER.filter((name) => name !== 'John Doe'),
      );
    });

    it('should not change the filter when the sales modal is canceled', async () => {
      const { docLoader, loader } = await setupTest();
      const filterBar = await getFilterBar(loader);

      await (await filterBar.getItem({ filterId: 'hideSales' })).click();
      await (await docLoader.getHarness(SkyCheckboxHarness.with({ dataSkyId: 'hide-sales-checkbox' }))).check();
      await clickButton(docLoader, 'cancel-button');

      await expectAsync(filterBar.hasActiveFilters()).toBeResolvedTo(false);
    });

    it('should filter by job title and clear the filters', async () => {
      const { docLoader, gridHarness, loader } = await setupTest();

      // Avoid the service's simulated network latency. A real-world service
      // would make a web request, which should be avoided in unit tests.
      spyOn(TestBed.inject(ExampleService), 'search').and.callFake((searchText) => {
        const items = Object.values(JOB_TITLES)
          .flat()
          .filter((job) => job.name.toLowerCase().includes(searchText.toLowerCase()));

        return of({ hasMore: false, items, totalCount: items.length });
      });

      const filterBar = await getFilterBar(loader);
      await (await filterBar.getItem({ filterId: 'jobTitle' })).click();

      const selectionModal = await docLoader.getHarness(SkySelectionModalHarness);
      await selectionModal.enterSearchText('software engineer');
      await selectionModal.selectSearchResult({
        contentText: 'Principal Software Engineer',
      });
      await selectionModal.selectSearchResult({
        contentText: 'Software Engineer',
      });
      await gridHarness.waitUntilRendered(() => selectionModal.saveAndClose());

      await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo(['Jane Deere', 'Nicole Davidson']);

      await filterBar.clickClearFilters();
      const confirm = await docLoader.getHarness(SkyConfirmHarness);
      await gridHarness.waitUntilRendered(() => confirm.clickCustomButton({ text: 'Clear values' }));

      await expectAsync(filterBar.hasActiveFilters()).toBeResolvedTo(false);
      await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo(DEFAULT_ORDER);
    });
  });

  describe('edit modal', () => {
    let alertSpy: jasmine.Spy;

    beforeEach(() => {
      alertSpy = spyOn(window, 'alert');
    });

    it('should update the grid when edits are saved', async () => {
      const { docLoader, fixture, gridHarness } = await setupTest();
      await openEditModal(docLoader);

      await typeIntoEditor(fixture, await startEditing(fixture, 0, 'age'), '56');
      await gridHarness.waitUntilRendered(() => clickButton(docLoader, 'save-button'));

      const [billyBobAge] = await gridHarness.getDisplayedCellValues('age');
      expect(billyBobAge).toBe('56');
    });

    it('should alert when edits are canceled or the modal is closed', async () => {
      const { docLoader, fixture } = await setupTest();

      await openEditModal(docLoader);
      await clickButton(docLoader, 'cancel-button');

      expect(alertSpy).toHaveBeenCalledOnceWith('Edits canceled!');

      await openEditModal(docLoader);
      await clickElement(fixture, '.sky-modal-btn-close');

      expect(alertSpy).toHaveBeenCalledTimes(2);
    });

    it('should not allow an end date before the start date', async () => {
      const { docLoader, fixture } = await setupTest();
      await openEditModal(docLoader);

      // Billy Bob started on 12/1/1994.
      const endDateEditor = await startEditing(fixture, 0, 'endDate');

      await enterValue(fixture, endDateEditor, '01/01/1990');
      expect(endDateEditor).toHaveClass('ng-invalid');

      await enterValue(fixture, endDateEditor, '01/01/2000');
      expect(endDateEditor).not.toHaveClass('ng-invalid');

      await clickButton(docLoader, 'cancel-button');
    });

    it('should clear the job title when the department changes', async () => {
      const { docLoader, fixture } = await setupTest();
      const editGrid = await openEditModal(docLoader);

      await startEditing(fixture, 0, 'department');
      const department = await docLoader.getHarness(SkyAutocompleteHarness);
      await (await department.getControl()).setValue('Sales');
      await department.selectSearchResult({ text: 'Sales' });
      // Tab saves the department and starts editing the job title.
      await editGrid.waitUntilRendered(() => pressTab(fixture));

      const [billyBobJobTitle] = await editGrid.getDisplayedCellValues('jobTitle');
      expect(billyBobJobTitle).toBe('');

      // Job title options are limited to the selected department.
      const jobTitle = await docLoader.getHarness(SkyAutocompleteHarness);
      await (await jobTitle.getControl()).setValue('e');
      await expectAsync(jobTitle.getSearchResultsText()).toBeResolvedTo(JOB_TITLES['Sales'].map((title) => title.name));

      await clickButton(docLoader, 'cancel-button');
    });

    it('should keep the job title when the department does not change', async () => {
      const { docLoader, fixture } = await setupTest();
      const editGrid = await openEditModal(docLoader);

      await startEditing(fixture, 0, 'department');
      const department = await docLoader.getHarness(SkyAutocompleteHarness);
      await (await department.getControl()).setValue('Customer Support');
      await department.selectSearchResult({ text: 'Customer Support' });
      await pressTab(fixture);

      const [billyBobJobTitle] = await editGrid.getDisplayedCellValues('jobTitle');
      expect(billyBobJobTitle).toBe('Account Manager');

      await clickButton(docLoader, 'cancel-button');
    });

    it('should not offer job titles when the department is cleared', async () => {
      const { docLoader, fixture } = await setupTest();
      const editGrid = await openEditModal(docLoader);

      await startEditing(fixture, 0, 'department');
      const department = await docLoader.getHarness(SkyAutocompleteHarness);
      await (await department.getControl()).clear();
      await editGrid.waitUntilRendered(() => pressTab(fixture));

      const jobTitle = await docLoader.getHarness(SkyAutocompleteHarness);
      await (await jobTitle.getControl()).setValue('e');
      await expectAsync(jobTitle.getSearchResultsText()).toBeResolvedTo([]);

      await clickButton(docLoader, 'cancel-button');
    });

    it('should flag validation dates that are not in the future', async () => {
      const { docLoader, fixture, gridHarness } = await setupTest();
      await openEditModal(docLoader);

      await typeIntoEditor(fixture, await startEditing(fixture, 0, 'validationDate'), '01/01/1980');
      await typeIntoEditor(fixture, await startEditing(fixture, 1, 'validationDate'), '01/01/2020');
      await gridHarness.waitUntilRendered(() => clickButton(docLoader, 'save-button'));

      const getValidationDateCell = (rowIndex: number): Element | null =>
        (fixture.nativeElement as HTMLElement).querySelector(
          `.ag-row[row-index="${rowIndex}"] [col-id="validationDate"]`,
        );
      expect(getValidationDateCell(0)).toHaveClass('sky-ag-grid-cell-invalid');
      expect(getValidationDateCell(1)).not.toHaveClass('sky-ag-grid-cell-invalid');
    });
  });
});
```

#### example.service.spec.ts

```typescript
import { TestBed, fakeAsync, tick } from '@angular/core/testing';
import { SkyFilterItemLookupSearchAsyncResult } from '@skyux/filter-bar';

import { ExampleService } from './example.service';

describe('AG Grid data entry grid data manager example service', () => {
  function search(searchText: string): SkyFilterItemLookupSearchAsyncResult | undefined {
    let result: SkyFilterItemLookupSearchAsyncResult | undefined;

    TestBed.inject(ExampleService)
      .search(searchText)
      .subscribe((value) => (result = value));

    // The service simulates network latency of 800 milliseconds.
    tick(800);

    return result;
  }

  it('should return job titles that contain the search text, ignoring case', fakeAsync(() => {
    expect(search('aCcOuNt')).toEqual({
      hasMore: false,
      items: [
        { id: '5', name: 'Account Executive' },
        { id: '12', name: 'Account Manager' },
      ],
      totalCount: 2,
    });
  }));

  it('should return all job titles when the search text is empty', fakeAsync(() => {
    expect(search('')?.totalCount).toBe(13);
  }));

  it('should return an empty result when nothing matches', fakeAsync(() => {
    expect(search('astronaut')?.items).toEqual([]);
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
<sky-modal [headingText]="modalLabel">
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

#### spec-helpers.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { ComponentFixture } from '@angular/core/testing';
import { SkyAgGridWrapperHarness } from '@skyux/ag-grid/testing';
import { SkyButtonHarness } from '@skyux/forms/testing';

async function settle(fixture: ComponentFixture<unknown>): Promise<void> {
  fixture.detectChanges();
  await fixture.whenStable();
}

export async function clickButton(docLoader: HarnessLoader, dataSkyId: string): Promise<void> {
  const button = await docLoader.getHarness(SkyButtonHarness.with({ dataSkyId }));
  await button.click();
}

export async function openEditModal(docLoader: HarnessLoader): Promise<SkyAgGridWrapperHarness> {
  await clickButton(docLoader, 'edit-button');

  const modalGridHarness = await docLoader.getHarness(
    SkyAgGridWrapperHarness.with({ dataSkyId: 'edit-employees-grid' }),
  );
  await modalGridHarness.waitUntilRendered();

  return modalGridHarness;
}

/**
 * Starts editing a modal grid cell the way a keyboard user would, by focusing
 * the cell and pressing Enter, and returns the editor's input.
 */
export async function startEditing(
  fixture: ComponentFixture<unknown>,
  rowIndex: number,
  colId: string,
): Promise<HTMLInputElement> {
  const cell = document.querySelector<HTMLElement>(
    `[data-sky-id="edit-employees-grid"] .ag-row[row-index="${rowIndex}"] [col-id="${colId}"]`,
  )!;
  cell.focus();
  cell.dispatchEvent(new KeyboardEvent('keydown', { key: 'Enter', bubbles: true }));
  await settle(fixture);

  return document.activeElement as HTMLInputElement;
}

export async function enterValue(
  fixture: ComponentFixture<unknown>,
  editor: HTMLInputElement,
  value: string,
): Promise<void> {
  editor.value = value;
  editor.dispatchEvent(new Event('input', { bubbles: true }));
  editor.dispatchEvent(new Event('change', { bubbles: true }));
  await settle(fixture);
}

/**
 * Types a value into a cell editor and presses Enter to save it.
 */
export async function typeIntoEditor(
  fixture: ComponentFixture<unknown>,
  editor: HTMLInputElement,
  value: string,
): Promise<void> {
  await enterValue(fixture, editor, value);
  editor.dispatchEvent(new KeyboardEvent('keydown', { key: 'Enter', bubbles: true }));
  await settle(fixture);
}

export async function pressTab(fixture: ComponentFixture<unknown>): Promise<void> {
  document.activeElement?.dispatchEvent(new KeyboardEvent('keydown', { key: 'Tab', bubbles: true }));
  await settle(fixture);
}

/**
 * Clicks an element that has no harness, such as the modal's close button.
 */
export async function clickElement(fixture: ComponentFixture<unknown>, selector: string): Promise<void> {
  document.querySelector<HTMLElement>(selector)?.click();
  await settle(fixture);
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

  protected readonly viewId = 'dataEntryGridWithDataManagerView';

  readonly #columnDefs: ColDef[] = [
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
      headerName: 'Context menu',
      headerComponentParams: {
        headerHidden: true,
      },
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
    {
      field: 'validationCurrency',
      headerName: 'Validation currency',
      type: [SkyCellType.CurrencyValidator],
    },
    defineSkyAgGridColDef({
      field: 'validationDate',
      headerName: 'Validation date',
      type: [SkyCellType.Date, SkyCellType.Validator],
      cellRendererParams: {
        skyComponentProperties: {
          validator: (value: Date): boolean => !!value && value > new Date(1985, 9, 26),
          validatorMessage: 'Please enter a future date',
        },
      },
    }),
  ];

  protected noRowsTemplate = `<div class="sky-theme-font-body-deemphasized-m">No results found.</div>`;
  readonly #dataManagerSvc = inject(SkyDataManagerService);
  readonly #dataState = toSignal(this.#dataManagerSvc.getDataStateUpdates(this.viewId), {
    initialValue: new SkyDataManagerState({}),
  });
  readonly #gridApi = signal<GridApi | undefined>(undefined);

  protected readonly displayedItems = computed(() => this.#filterItems(this.#searchItems(this.items())));
  protected gridOptions = inject(SkyAgGridService).getGridOptions({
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
        {
          id: 'validationCurrency',
          label: 'Validation currency',
          description: 'An example column for currency validation.',
        },
        {
          id: 'validationDate',
          label: 'Validation date',
          description: 'An example column for date validation.',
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
        if (hideSales && item.department?.name === 'Sales') {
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

### Setting initial focus for keyboard navigation

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { SkyAgGridModule, SkyAgGridService, SkyCellType, defineSkyAgGridColDef } from '@skyux/ag-grid';
import { SkyInputBoxModule } from '@skyux/forms';

import { AgGridAngular } from 'ag-grid-angular';
import { AllCommunityModule, ModuleRegistry, ValueFormatterParams } from 'ag-grid-community';

import { AG_GRID_DEMO_DATA, AgGridDemoRow } from './data';

ModuleRegistry.registerModules([AllCommunityModule]);

/**
 * @title Setting initial focus for keyboard navigation
 */
@Component({
  selector: 'app-ag-grid-data-entry-grid-focus-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [AgGridAngular, SkyAgGridModule, SkyInputBoxModule],
})
export class AgGridDataEntryGridFocusExampleComponent {
  protected gridOptions = inject(SkyAgGridService).getEditableGridOptions<AgGridDemoRow>({
    gridOptions: {
      columnDefs: [
        defineSkyAgGridColDef({
          field: 'name',
          headerName: 'Name',
          type: SkyCellType.Text,
          editable: true,
          cellRendererParams: {
            skyComponentProperties: {
              validator: (value: string): boolean => String(value).length <= 10,
              validatorMessage: `Value exceeds maximum length`,
            },
          },
        }),
        defineSkyAgGridColDef({
          field: 'age',
          headerName: 'Age',
          type: SkyCellType.Number,
          editable: true,
          cellRendererParams: {
            skyComponentProperties: {
              validator: (value: number): boolean => value >= 18,
              validatorMessage: `Age must be 18+`,
            },
          },
          maxWidth: 60,
        }),
        {
          field: 'startDate',
          headerName: 'Start date',
          type: SkyCellType.Date,
          editable: true,
          sort: 'asc',
        },
        {
          field: 'endDate',
          headerName: 'End date',
          type: SkyCellType.Date,
          editable: true,
          valueFormatter: (params: ValueFormatterParams<AgGridDemoRow, Date>): string => this.#endDateFormatter(params),
        },
        {
          field: 'department',
          headerName: 'Department',
          type: SkyCellType.Autocomplete,
          editable: true,
        },
        {
          field: 'jobTitle',
          headerName: 'Title',
          type: SkyCellType.Autocomplete,
          editable: true,
        },
        {
          colId: 'validationCurrency',
          field: 'validationCurrency',
          headerName: 'Validation currency',
          type: [SkyCellType.CurrencyValidator],
          editable: true,
        },
        defineSkyAgGridColDef({
          colId: 'validationDate',
          field: 'validationDate',
          headerName: 'Validation date',
          type: [SkyCellType.Date, SkyCellType.Validator],
          editable: true,
          cellRendererParams: {
            skyComponentProperties: {
              validator: (value: Date): boolean => !!value && value > new Date(1985, 9, 26),
              validatorMessage: 'Enter a future date',
            },
          },
        }),
      ],
      focusGridInnerElement: (params) => {
        params.api.startEditingCell({
          rowIndex: 0,
          colKey: 'name',
        });
        return true;
      },
      rowData: AG_GRID_DEMO_DATA,
    },
  });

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
  validationCurrency?: number;
  validationDate?: Date;
}

export const AG_GRID_DEMO_DATA: AgGridDemoRow[] = [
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
<sky-input-box data-sky-id="focus-start-input" labelText="Start here" helpPopoverContent="Then tab to the grid" stacked>
  <input type="text" />
</sky-input-box>
<div class="sky-theme-margin-bottom-m">
  <sky-ag-grid-wrapper data-sky-id="focus-grid">
    <ag-grid-angular class="sky-ag-grid-editable" [gridOptions]="gridOptions" />
  </sky-ag-grid-wrapper>
</div>
<sky-input-box
  data-sky-id="focus-end-input"
  labelText="Or start here"
  helpPopoverContent="Then tab backwards to the grid"
  stacked
>
  <input type="text" />
</sky-input-box>
```

#### example.component.spec.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyAgGridWrapperHarness, provideSkyAgGridTesting } from '@skyux/ag-grid/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyInputBoxHarness } from '@skyux/forms/testing';

import { AgGridDataEntryGridFocusExampleComponent } from './example.component';

describe('AG Grid data entry grid focus example', () => {
  async function setupTest(): Promise<{
    fixture: ComponentFixture<AgGridDataEntryGridFocusExampleComponent>;
    loader: HarnessLoader;
    gridHarness: SkyAgGridWrapperHarness;
  }> {
    await TestBed.configureTestingModule({
      imports: [AgGridDataEntryGridFocusExampleComponent],
      providers: [provideSkyAgGridTesting(), provideNoopSkyAnimations()],
    }).compileComponents();

    const fixture = TestBed.createComponent(AgGridDataEntryGridFocusExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    fixture.detectChanges();

    const gridHarness = await loader.getHarness(SkyAgGridWrapperHarness.with({ dataSkyId: 'focus-grid' }));
    // AG Grid renders outside the Angular zone, so wait for it to finish.
    await gridHarness.waitUntilRendered();

    return { fixture, loader, gridHarness };
  }

  function getCell(fixture: ComponentFixture<unknown>, rowIndex: number, colId: string): HTMLElement {
    return (fixture.nativeElement as HTMLElement).querySelector<HTMLElement>(
      `.ag-row[row-index="${rowIndex}"] .ag-cell[col-id="${colId}"]`,
    )!;
  }

  /**
   * Edits a cell the way a keyboard user would: focus the cell, press Enter to
   * open its editor, type a value, then press Enter to save it.
   */
  async function editCell(
    fixture: ComponentFixture<unknown>,
    rowIndex: number,
    colId: string,
    value: string,
  ): Promise<void> {
    const cell = getCell(fixture, rowIndex, colId);
    cell.focus();
    cell.dispatchEvent(new KeyboardEvent('keydown', { key: 'Enter', bubbles: true }));
    fixture.detectChanges();
    await fixture.whenStable();

    const editor = document.activeElement as HTMLInputElement;
    editor.value = value;
    editor.dispatchEvent(new Event('input', { bubbles: true }));
    editor.dispatchEvent(new Event('change', { bubbles: true }));
    editor.dispatchEvent(new KeyboardEvent('keydown', { key: 'Enter', bubbles: true }));
    fixture.detectChanges();
    await fixture.whenStable();
  }

  it('should render the grid with editable columns', async () => {
    const { fixture, gridHarness } = await setupTest();

    await expectAsync(gridHarness.getDisplayedColumnHeaderNames()).toBeResolvedTo([
      'Name',
      'Age',
      'Start date',
      'End date',
      'Department',
      'Title',
      'Validation currency',
      'Validation date',
    ]);

    expect(getCell(fixture, 0, 'name')).toHaveClass('sky-ag-grid-cell-editable');
  });

  it('should flag validation dates that are not after October 26, 1985', async () => {
    const { fixture } = await setupTest();

    await editCell(fixture, 0, 'validationDate', '01/01/1980');
    await editCell(fixture, 1, 'validationDate', '01/01/2000');

    expect(getCell(fixture, 0, 'validationDate')).toHaveClass('sky-ag-grid-cell-invalid');
    expect(getCell(fixture, 1, 'validationDate')).not.toHaveClass('sky-ag-grid-cell-invalid');
  });

  it('should flag names longer than 10 characters', async () => {
    const { fixture } = await setupTest();

    expect(getCell(fixture, 0, 'name')).not.toHaveClass('sky-ag-grid-cell-invalid');

    await editCell(fixture, 0, 'name', 'Billy Bob Thornton');

    expect(getCell(fixture, 0, 'name')).toHaveClass('sky-ag-grid-cell-invalid');
  });

  describe('surrounding input boxes', () => {
    it('should direct users to tab into the grid', async () => {
      const { loader } = await setupTest();

      const startInputBox = await loader.getHarness(SkyInputBoxHarness.with({ dataSkyId: 'focus-start-input' }));
      await expectAsync(startInputBox.getLabelText()).toBeResolvedTo('Start here');
      await startInputBox.clickHelpInline();
      await expectAsync(startInputBox.getHelpPopoverContent()).toBeResolvedTo('Then tab to the grid');

      const endInputBox = await loader.getHarness(SkyInputBoxHarness.with({ dataSkyId: 'focus-end-input' }));
      await expectAsync(endInputBox.getLabelText()).toBeResolvedTo('Or start here');
      await endInputBox.clickHelpInline();
      await expectAsync(endInputBox.getHelpPopoverContent()).toBeResolvedTo('Then tab backwards to the grid');
    });
  });

  describe('initial focus', () => {
    it('should start editing the first name cell when focus enters the grid', async () => {
      const { fixture } = await setupTest();

      expect((fixture.nativeElement as HTMLElement).querySelector('.ag-cell-inline-editing')).toBeNull();

      // AG Grid calls `focusGridInnerElement` when its tab guard receives
      // focus, which is what happens when a user tabs into the grid.
      const tabGuard = (fixture.nativeElement as HTMLElement).querySelector<HTMLElement>(
        'sky-ag-grid-wrapper .ag-tab-guard-top',
      );
      tabGuard?.focus();
      await fixture.whenStable();

      expect(getCell(fixture, 0, 'name')).toHaveClass('ag-cell-inline-editing');
      expect(document.activeElement).toBe(getCell(fixture, 0, 'name').querySelector('input'));
    });
  });
});
```

### Basic setup with inline help (without data manager)

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, inject, signal } from '@angular/core';
import { SkyAgGridModule, SkyAgGridService, SkyCellType, defineSkyAgGridColDef } from '@skyux/ag-grid';
import { SkyButton } from '@skyux/forms';
import { SkyToolbarModule } from '@skyux/layout';
import { SkySearchModule } from '@skyux/lookup';
import { SkyModalConfigurationInterface, SkyModalService } from '@skyux/modals';

import { AgGridAngular } from 'ag-grid-angular';
import { AllCommunityModule, GridOptions, ModuleRegistry, ValueFormatterParams } from 'ag-grid-community';
import { of } from 'rxjs';

import { ContextMenuComponent } from './context-menu.component';
import { AG_GRID_DEMO_DATA, AgGridDemoRow } from './data';
import { EditModalContext } from './edit-modal-context';
import { EditModalComponent } from './edit-modal.component';
import { InlineHelpComponent } from './inline-help.component';

ModuleRegistry.registerModules([AllCommunityModule]);

/**
 * @title Basic setup with inline help (without data manager)
 */
@Component({
  selector: 'app-ag-grid-data-entry-grid-inline-help-example',
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [AgGridAngular, SkyButton, SkyAgGridModule, SkySearchModule, SkyToolbarModule],
})
export class AgGridDataEntryGridInlineHelpExampleComponent {
  protected readonly gridData = signal<AgGridDemoRow[]>(AG_GRID_DEMO_DATA);
  protected gridOptions: GridOptions<AgGridDemoRow> = inject(SkyAgGridService).getGridOptions({
    gridOptions: {
      columnDefs: [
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
          headerName: 'Context menu',
          headerComponentParams: {
            headerHidden: true,
          },
        },
        defineSkyAgGridColDef({
          field: 'name',
          headerName: 'Name',
          type: SkyCellType.Text,
          cellRendererParams: {
            skyComponentProperties: {
              validator: (value: string): boolean => String(value).length <= 10,
              validatorMessage: `Value exceeds maximum length`,
            },
          },
          headerComponentParams: {
            inlineHelpComponent: InlineHelpComponent,
          },
        }),
        defineSkyAgGridColDef({
          field: 'age',
          headerName: 'Age',
          type: SkyCellType.Number,
          cellRendererParams: {
            skyComponentProperties: {
              validator: (value: number): boolean => value >= 18,
              validatorMessage: `Age must be 18+`,
            },
          },
          maxWidth: 60,
          headerComponentParams: {
            inlineHelpComponent: InlineHelpComponent,
          },
        }),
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
        {
          colId: 'validationCurrency',
          field: 'validationCurrency',
          headerName: 'Validation currency',
          type: [SkyCellType.CurrencyValidator],
          headerComponentParams: {
            inlineHelpComponent: InlineHelpComponent,
          },
        },
        defineSkyAgGridColDef({
          colId: 'validationDate',
          field: 'validationDate',
          headerName: 'Validation date',
          type: [SkyCellType.Date, SkyCellType.Validator],
          cellRendererParams: {
            skyComponentProperties: {
              validator: (value: Date): boolean => !!value && value > new Date(1985, 9, 26),
              validatorMessage: 'Enter a future date',
            },
          },
          headerComponentParams: {
            inlineHelpComponent: InlineHelpComponent,
          },
        }),
      ],
    },
  });

  protected readonly searchText = signal('');

  readonly #modalSvc = inject(SkyModalService);

  protected openModal(): void {
    const context = new EditModalContext();
    context.gridData = structuredClone(this.gridData());

    const options: SkyModalConfigurationInterface = {
      providers: [
        {
          provide: EditModalContext,
          useValue: context,
        },
      ],
      size: 'large',
    };

    const modalInstance = this.#modalSvc.open(EditModalComponent, options);

    modalInstance.closed.subscribe((result) => {
      if (result.reason === 'cancel' || result.reason === 'close') {
        alert('Edits canceled!');
      } else {
        this.gridData.set(result.data as AgGridDemoRow[]);
      }
    });
  }

  protected searchApplied(searchText: string | void): void {
    this.searchText.set(searchText ?? '');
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
  department?: AutocompleteOption;
  jobTitle?: AutocompleteOption;
  validationCurrency?: number;
  validationDate?: Date;
}

export const AG_GRID_DEMO_DATA: AgGridDemoRow[] = [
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

#### edit-modal-context.ts

```typescript
import { AgGridDemoRow } from './data';

export class EditModalContext {
  public gridData: AgGridDemoRow[] = [];
}
```

#### edit-modal.component.html

```html
<sky-modal data-sky-id="edit-modal" headingText="Edit employee information">
  <sky-modal-content>
    <sky-ag-grid-wrapper data-sky-id="edit-modal-grid">
      <ag-grid-angular class="sky-ag-grid-editable" [gridOptions]="gridOptions" [rowData]="gridData" />
    </sky-ag-grid-wrapper>
  </sky-modal-content>
  <sky-modal-footer>
    <sky-button buttonStyle="primary" data-sky-id="save-button" labelText="Save" (buttonClick)="saveData()" />
    <sky-button buttonStyle="link" data-sky-id="cancel-button" labelText="Cancel" (buttonClick)="instance.cancel()" />
  </sky-modal-footer>
</sky-modal>
```

#### edit-modal.component.ts

```typescript
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import {
  SkyAgGridAutocompleteProperties,
  SkyAgGridDatepickerProperties,
  SkyAgGridModule,
  SkyAgGridService,
  SkyCellType,
  defineSkyAgGridColDef,
} from '@skyux/ag-grid';
import { SkyButton } from '@skyux/forms';
import { SkyModalInstance, SkyModalModule } from '@skyux/modals';

import { AgGridAngular } from 'ag-grid-angular';
import { AllCommunityModule, ColDef, ICellEditorParams, ModuleRegistry, ValueSetterParams } from 'ag-grid-community';

import { AgGridDemoRow, AutocompleteOption, DEPARTMENTS, JOB_TITLES } from './data';
import { EditModalContext } from './edit-modal-context';

ModuleRegistry.registerModules([AllCommunityModule]);

@Component({
  selector: 'app-edit-modal',
  templateUrl: './edit-modal.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [AgGridAngular, SkyButton, SkyAgGridModule, SkyModalModule],
})
export class EditModalComponent {
  protected gridData = inject(EditModalContext).gridData;
  protected gridOptions = inject(SkyAgGridService).getEditableGridOptions({
    gridOptions: {
      columnDefs: [
        defineSkyAgGridColDef({
          field: 'name',
          headerName: 'Name',
          type: SkyCellType.Text,
          cellRendererParams: {
            skyComponentProperties: {
              validator: (value: string): boolean => String(value).length <= 10,
              validatorMessage: `Value exceeds maximum length`,
            },
          },
          cellEditorParams: {
            skyComponentProperties: {
              maxlength: 10,
            },
          },
          editable: true,
        }),
        defineSkyAgGridColDef({
          field: 'age',
          headerName: 'Age',
          type: SkyCellType.Number,
          cellRendererParams: {
            skyComponentProperties: {
              validator: (value: number): boolean => value >= 18,
              validatorMessage: `Age must be 18+`,
            },
          },
          maxWidth: 60,
          cellEditorParams: {
            skyComponentProperties: {
              min: 18,
            },
          },
          editable: true,
        }),
        {
          field: 'startDate',
          headerName: 'Start date',
          type: SkyCellType.Date,
          sort: 'asc',
        },
        defineSkyAgGridColDef({
          field: 'endDate',
          headerName: 'End date',
          type: SkyCellType.Date,
          editable: true,
          cellEditorParams: (
            params: ICellEditorParams<AgGridDemoRow>,
          ): { skyComponentProperties: SkyAgGridDatepickerProperties } => {
            return {
              skyComponentProperties: { minDate: params.data.startDate },
            };
          },
        }),
        defineSkyAgGridColDef({
          field: 'department',
          headerName: 'Department',
          type: SkyCellType.Autocomplete,
          editable: true,
          cellEditorParams: {
            skyComponentProperties: {
              data: DEPARTMENTS,
            },
          },
          valueSetter: (params: ValueSetterParams<AgGridDemoRow, AutocompleteOption>): boolean => {
            if (params.newValue?.name === params.oldValue?.name) {
              return false;
            }

            params.data.department = params.newValue ?? undefined;
            // Job titles belong to a department, so clear the title when the
            // department changes. This must happen here rather than in
            // `onCellValueChanged`, because tabbing to the next cell starts
            // the job title editor before that event fires.
            params.data.jobTitle = undefined;
            params.api.refreshCells({ columns: ['jobTitle'] });

            return true;
          },
        }),
        defineSkyAgGridColDef({
          field: 'jobTitle',
          headerName: 'Title',
          type: SkyCellType.Autocomplete,
          editable: true,
          cellEditorParams: (
            params: ICellEditorParams<AgGridDemoRow>,
          ): { skyComponentProperties: SkyAgGridAutocompleteProperties } => {
            const department = params.data.department?.name;

            return {
              skyComponentProperties: {
                data: department ? JOB_TITLES[department] : [],
              },
            };
          },
        }),
        {
          colId: 'validationCurrency',
          field: 'validationCurrency',
          headerName: 'Validation currency',
          type: [SkyCellType.CurrencyValidator],
          editable: true,
        },
        defineSkyAgGridColDef({
          colId: 'validationDate',
          field: 'validationDate',
          headerName: 'Validation date',
          type: [SkyCellType.Date, SkyCellType.Validator],
          cellRendererParams: {
            skyComponentProperties: {
              validator: (value: Date): boolean => !!value && value > new Date(1985, 9, 26),
              validatorMessage: 'Please enter a future date',
            },
          },
          editable: true,
        }),
      ] as ColDef<AgGridDemoRow>[],
      stopEditingWhenCellsLoseFocus: true,
    },
  });

  protected readonly instance = inject(SkyModalInstance);

  protected saveData(): void {
    this.instance.save(this.gridData);
  }
}
```

#### example.component.html

```html
<sky-toolbar>
  <sky-toolbar-item>
    <sky-button
      buttonStyle="primary"
      ariaHasPopup="dialog"
      data-sky-id="edit-button"
      labelText="Edit"
      (buttonClick)="openModal()"
    />
  </sky-toolbar-item>
  <sky-toolbar-item>
    <sky-search
      data-sky-id="grid-search"
      [debounceTime]="250"
      (searchApply)="searchApplied($event)"
      (searchChange)="searchApplied($event)"
      (searchClear)="searchApplied($event)"
    />
  </sky-toolbar-item>
</sky-toolbar>

<sky-ag-grid-wrapper data-sky-id="inline-help-grid">
  <ag-grid-angular [gridOptions]="gridOptions" [quickFilterText]="searchText()" [rowData]="gridData()" />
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
import { SkyAutocompleteHarness, SkySearchHarness } from '@skyux/lookup/testing';
import { SkyDropdownHarness } from '@skyux/popovers/testing';

import { AgGridDataEntryGridInlineHelpExampleComponent } from './example.component';
import {
  clickButton,
  clickElement,
  enterValue,
  openEditModal,
  pressTab,
  startEditing,
  typeIntoEditor,
} from './spec-helpers';

describe('AG Grid data entry grid inline help example', () => {
  async function setupTest(): Promise<{
    fixture: ComponentFixture<AgGridDataEntryGridInlineHelpExampleComponent>;
    loader: HarnessLoader;
    docLoader: HarnessLoader;
    gridHarness: SkyAgGridWrapperHarness;
  }> {
    await TestBed.configureTestingModule({
      imports: [AgGridDataEntryGridInlineHelpExampleComponent],
      providers: [provideSkyAgGridTesting(), provideNoopSkyAnimations()],
    }).compileComponents();

    const fixture = TestBed.createComponent(AgGridDataEntryGridInlineHelpExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const docLoader = TestbedHarnessEnvironment.documentRootLoader(fixture);
    fixture.detectChanges();

    const gridHarness = await loader.getHarness(SkyAgGridWrapperHarness.with({ dataSkyId: 'inline-help-grid' }));

    // AG Grid renders outside the Angular zone, so wait for the grid itself
    // rather than relying on `fixture.whenStable()`.
    await gridHarness.waitUntilRendered();

    return { fixture, loader, docLoader, gridHarness };
  }

  it('should render the grid', async () => {
    const { gridHarness } = await setupTest();

    await expectAsync(gridHarness.getDisplayedColumnHeaderNames()).toBeResolvedTo([
      '',
      'Context menu',
      'Name',
      'Age',
      'Start date',
      'End date',
      'Department',
      'Title',
      'Validation currency',
      'Validation date',
    ]);
    // Billy Bob, who started first, has no end date.
    const [billyBobEndDate] = await gridHarness.getDisplayedCellValues('endDate');
    expect(billyBobEndDate).toBe('N/A');
  });

  it('should show inline help in the column headers', async () => {
    const { loader } = await setupTest();
    const alertSpy = spyOn(window, 'alert');

    const helpButtons = await loader.getAllHarnesses(SkyHelpInlineHarness);
    await expectAsync(Promise.all(helpButtons.map((helpButton) => helpButton.getAriaLabel()))).toBeResolvedTo([
      'Information about Name',
      'Information about Age',
      'Information about Start date',
      'Information about End date',
      'Information about Department',
      'Information about Title',
      'Information about Validation currency',
      'Information about Validation date',
    ]);

    await helpButtons[0].click();

    expect(alertSpy).toHaveBeenCalledWith('Help was clicked for Name.');
  });

  it('should alert the selected context menu action', async () => {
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

  it('should filter rows using the search', async () => {
    const { gridHarness, loader } = await setupTest();
    const search = await loader.getHarness(SkySearchHarness.with({ dataSkyId: 'grid-search' }));

    await gridHarness.waitUntilRendered(async () => {
      await search.enterText('Jane');
      await search.clickSubmitButton();
    });

    await expectAsync(gridHarness.getDisplayedCellValues('name')).toBeResolvedTo(['Jane Deere']);

    await gridHarness.waitUntilRendered(() => search.clickClearButton());

    const names = await gridHarness.getDisplayedCellValues('name');
    expect(names.length).toBe(7);
  });

  describe('edit modal', () => {
    let alertSpy: jasmine.Spy;

    beforeEach(() => {
      alertSpy = spyOn(window, 'alert');
    });

    it('should alert when edits are canceled or the modal is closed', async () => {
      const { fixture, docLoader } = await setupTest();

      await openEditModal(docLoader);
      await clickButton(docLoader, 'cancel-button');

      expect(alertSpy).toHaveBeenCalledOnceWith('Edits canceled!');

      await openEditModal(docLoader);
      await clickElement(fixture, '.sky-modal-btn-close');

      expect(alertSpy).toHaveBeenCalledTimes(2);
    });

    it('should update the grid with saved edits', async () => {
      const { fixture, docLoader, gridHarness } = await setupTest();
      const modalGridHarness = await openEditModal(docLoader);

      // Jane Deere is the second row, sorted by start date.
      await startEditing(fixture, 1, 'department');
      const department = await docLoader.getHarness(SkyAutocompleteHarness);
      await (await department.getControl()).setValue('Mark');
      await department.selectSearchResult({ text: 'Marketing' });
      // Tab saves the department and starts editing the job title.
      await modalGridHarness.waitUntilRendered(() => pressTab(fixture));

      // Job title options are limited to the selected department.
      const jobTitle = await docLoader.getHarness(SkyAutocompleteHarness);
      await (await jobTitle.getControl()).setValue('Manager');
      await expectAsync(jobTitle.getSearchResultsText()).toBeResolvedTo(['Blog Manager', 'Events Manager']);

      await typeIntoEditor(fixture, await startEditing(fixture, 1, 'validationDate'), '01/01/2020');

      await gridHarness.waitUntilRendered(() => clickButton(docLoader, 'save-button'));

      const departments = await gridHarness.getDisplayedCellValues('department');
      const jobTitles = await gridHarness.getDisplayedCellValues('jobTitle');
      const validationDates = await gridHarness.getDisplayedCellValues('validationDate');
      expect(departments[1]).toBe('Marketing');
      // Changing the department clears the job title.
      expect(jobTitles[1]).toBe('');
      expect(validationDates[1]).toBe('1/1/2020');
    });

    it('should not allow an end date before the start date', async () => {
      const { fixture, docLoader } = await setupTest();
      await openEditModal(docLoader);

      // Billy Bob started on 12/1/1994.
      const endDateEditor = await startEditing(fixture, 0, 'endDate');

      await enterValue(fixture, endDateEditor, '01/01/1990');
      expect(endDateEditor).toHaveClass('ng-invalid');

      await enterValue(fixture, endDateEditor, '01/01/2000');
      expect(endDateEditor).not.toHaveClass('ng-invalid');

      await clickButton(docLoader, 'cancel-button');
    });

    it('should keep the job title when the department does not change', async () => {
      const { fixture, docLoader } = await setupTest();
      const modalGridHarness = await openEditModal(docLoader);

      await startEditing(fixture, 0, 'department');
      const department = await docLoader.getHarness(SkyAutocompleteHarness);
      await (await department.getControl()).setValue('Customer Support');
      await department.selectSearchResult({ text: 'Customer Support' });
      await pressTab(fixture);

      const [billyBobJobTitle] = await modalGridHarness.getDisplayedCellValues('jobTitle');
      expect(billyBobJobTitle).toBe('Account Manager');

      await clickButton(docLoader, 'cancel-button');
    });

    it('should not offer job titles when the department is cleared', async () => {
      const { fixture, docLoader } = await setupTest();
      const modalGridHarness = await openEditModal(docLoader);

      await startEditing(fixture, 0, 'department');
      const department = await docLoader.getHarness(SkyAutocompleteHarness);
      await (await department.getControl()).clear();
      await modalGridHarness.waitUntilRendered(() => pressTab(fixture));

      const jobTitle = await docLoader.getHarness(SkyAutocompleteHarness);
      await (await jobTitle.getControl()).setValue('e');
      await expectAsync(jobTitle.getSearchResultsText()).toBeResolvedTo([]);

      await clickButton(docLoader, 'cancel-button');
    });
  });
});
```

#### inline-help.component.html

```html
<sky-help-inline
  class="sky-control-help"
  [ariaLabel]="'Information about ' + displayName"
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

#### spec-helpers.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { ComponentFixture } from '@angular/core/testing';
import { SkyAgGridWrapperHarness } from '@skyux/ag-grid/testing';
import { SkyButtonHarness } from '@skyux/forms/testing';

async function settle(fixture: ComponentFixture<unknown>): Promise<void> {
  fixture.detectChanges();
  await fixture.whenStable();
}

export async function clickButton(docLoader: HarnessLoader, dataSkyId: string): Promise<void> {
  const button = await docLoader.getHarness(SkyButtonHarness.with({ dataSkyId }));
  await button.click();
}

export async function openEditModal(docLoader: HarnessLoader): Promise<SkyAgGridWrapperHarness> {
  await clickButton(docLoader, 'edit-button');

  const modalGridHarness = await docLoader.getHarness(SkyAgGridWrapperHarness.with({ dataSkyId: 'edit-modal-grid' }));
  await modalGridHarness.waitUntilRendered();

  return modalGridHarness;
}

/**
 * Starts editing a modal grid cell the way a keyboard user would, by focusing
 * the cell and pressing Enter, and returns the editor's input.
 */
export async function startEditing(
  fixture: ComponentFixture<unknown>,
  rowIndex: number,
  colId: string,
): Promise<HTMLInputElement> {
  const cell = document.querySelector<HTMLElement>(
    `[data-sky-id="edit-modal-grid"] .ag-row[row-index="${rowIndex}"] [col-id="${colId}"]`,
  )!;
  cell.focus();
  cell.dispatchEvent(new KeyboardEvent('keydown', { key: 'Enter', bubbles: true }));
  await settle(fixture);

  return document.activeElement as HTMLInputElement;
}

export async function enterValue(
  fixture: ComponentFixture<unknown>,
  editor: HTMLInputElement,
  value: string,
): Promise<void> {
  editor.value = value;
  editor.dispatchEvent(new Event('input', { bubbles: true }));
  editor.dispatchEvent(new Event('change', { bubbles: true }));
  await settle(fixture);
}

/**
 * Types a value into a cell editor and presses Enter to save it.
 */
export async function typeIntoEditor(
  fixture: ComponentFixture<unknown>,
  editor: HTMLInputElement,
  value: string,
): Promise<void> {
  await enterValue(fixture, editor, value);
  editor.dispatchEvent(new KeyboardEvent('keydown', { key: 'Enter', bubbles: true }));
  await settle(fixture);
}

export async function pressTab(fixture: ComponentFixture<unknown>): Promise<void> {
  document.activeElement?.dispatchEvent(new KeyboardEvent('keydown', { key: 'Tab', bubbles: true }));
  await settle(fixture);
}

/**
 * Clicks an element that has no harness, such as the modal's close button.
 */
export async function clickElement(fixture: ComponentFixture<unknown>, selector: string): Promise<void> {
  document.querySelector<HTMLElement>(selector)?.click();
  await settle(fixture);
}
```
