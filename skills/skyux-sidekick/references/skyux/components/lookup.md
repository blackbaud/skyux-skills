---
Title: Lookup
Reference: https://developer.blackbaud.com/skyux/components/lookup
---

# Lookup

The lookup text input lets users search a long list of options and make selections. Lookup fields must be wrapped in [input boxes](./input-box.md) to provide styling, ordering, and positioning within forms.

## Usage

### Use when

Use lookup fields when users must choose one or more options from a very long list or from an unpredictable list with unfamiliar options. Lookup fields allow users to enter search criteria to narrow their options, so they are useful when lists are unique to the system. For example, use lookup fields for user-defined lists such as code tables where the options are unpredictable and for system-defined lists such as templates where the options are unique to the organization.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/lookup/lookup-usage-1.9b8ef00b.png)

Do use lookup fields when users choose from long lists of options.

Use lookup fields when users can choose multiple options from a long list.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/lookup/lookup-usage-2.11884979.png)

Do use lookup fields when users may need to select multiple options.

Use lookup fields when users can add options to the list during their tasks.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/lookup/lookup-usage-3.8c73bcb9.png)

Do use lookup fields when users may need to add options to the list.

### Don't use when

Don't use lookup fields when short lists include 5 options or fewer, especially if it is valuable for users to see all options at once. Use [checkboxes](./checkbox.md) or [radio buttons](./radio.md) instead.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/lookup/lookup-usage-4.e9e761a1.png)

Don't use lookup fields when users choose options from a short list.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/lookup/lookup-usage-5.f0ed25a1.png)

Do use different selection inputs for a short list of options.

Don't use lookup fields when options are highly predictable or when users can easily browse options in an expected order. Use HTML select fields instead. For example, while a list of states is long, it's predictable and most users are familiar with the options, so the native HTML select field is the preferable option.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/lookup/lookup-usage-6.ad9182c0.png)

Don't use lookup fields when users likely know all the options.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/lookup/lookup-usage-7.5618c47a.png)

Do use HTML select fields for predictable or common sets of options.

Don't use lookup fields when users need to interact with the selected options or when the options require more depth than lookup tokens provide. Instead, use a button to open a [selection modal](./selection-modal.md) where users can select options, and then display selections in whatever format is needed.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/lookup/lookup-usage-8.bae9529c.png)

Don't use lookup fields for more than basic selection.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/lookup/selection-modal-usage-2.3ca3edb4.png)

Do use selection modals to let users interact with selections.

## Anatomy

1

Label

2

Search button

3

Input field

4

Required field marker (optional)

5

Help inline button (optional)

6

Hint text (optional)

![image](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/lookup/lookup-anatomy.9bca7f20.png)

### Search results

1

Lookup menu

2

Search results

3

'Show all/matches' button

4

'New' button (optional)

![image](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/lookup/lookup-anatomy-results.fc50658b.png)

## Options

### Single-select and multi-select

Use a single-select to let users select a single option and multi-select to let users select multiple options.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/lookup/lookup-options-1.c346a56f.png)

### Required field marker

When a lookup field is required, a red asterisk appears to the right of the label. It includes the appropriate ARIA attributes to support users of assistive technologies. For more information about required fields, see the [form design guidelines](../design/guidelines/form-design.md#validation-and-error-handling).

### Help inline button

When you need to supplement a lookup field with additional information but don't require persistent inline help, you can place a [help inline button](./help-inline.md) beside the label to invoke contextual user assistance.

### Hint text

To highlight important considerations about a lookup field, use hint text. This persistent inline help can explain details such as:

- The correct format
- Any constraints on the input
- Additional instructions or context, such as how data is used

### Stacked margin

For consistent vertical spacing when a lookup field is immediately followed by another form input, use `stacked` to add a bottom margin that visually separates the lookup from the form input under it. For more information about spacing on forms, see the [form layout guidelines](../design/guidelines/form-design.md#form-layout).

Don't use `stacked` when the lookup:

- Is the last input before a [field group](./field-group.md)
- Is the last input on a form
- Is followed by one or more conditional fields (use `sky-theme-margin-bottom-s` instead for closely related fields)

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/lookup/lookup-options-stacked.c1e7dd22.png)

### Button to view all options

The 'Show all/matches' button in the lookup menu lets users open a picker that either displays all options or just the options that match their search string. This button is technically optional for backwards compatibility, but we strongly recommend that you enable it in all instances.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/lookup/lookup-options-2.db8d96f1.png)

### Custom results template

Use a custom results template when users need more information in the search results to help them select the correct options.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/lookup/lookup-options-3.692ba41d.png)

### Custom picker

By default, the search and "Show all/matches" buttons display a [selection modal](./selection-modal.md) with a selectable [repeater](./repeater.md). When different presentations are valuable, use custom pickers, such as custom repeaters or [tree views](./angular-tree.md). By default, both the native picker and custom pickers format options based on the same template as the dropdown list, but you can specify a different template to format the picker options as necessary.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/lookup/lookup-options-4.3c3c9a2e.png)

## Behavior and states

### Behavior

When users place focus on lookup fields, the lookup menu displays the 'Show all #' button. It also displays the 'New' button if that is enabled.

When users enter the minimum number of characters for search, the lookup menu displays search results and highlights the search string. The “Show all #” button label changes to “Show matches (#)."

At any time, users can select the search or 'Show all/matches' buttons to open a picker that either displays all options or the options that match their search string.

When users choose an option in single-select mode, the lookup menu or picker closes, and the selected option appears as text in the lookup field.

When users choose options in multi-select mode, the selected options appear as tokens in the text input field, and focus returns to the lookup field. The lookup menu displays the 'Show all #' button but does not display search results until users enter the minimum number of characters.

When users remove focus before selecting an option, the lookup field deletes any text.

## Accessibility

To enable standard form features, always wrap lookup fields in [input boxes](./input-box.md). This [supports accessibility](../learn/accessibility/README.md) by providing text equivalents for screen readers. When you set `labelText` on the input box, it uses that value to handle labeling for the text input, search results, and show-all picker.

To provide text equivalents for multi-select pickers that open the show-all dialog, set `selectionDescriptor` on `SkyLookupShowMoreNativePickerConfig`. This handles labeling for screen readers for the picker's toolbar, search input, and save button. Use a noun that describes the items. Use a singular noun for single-select and a plural noun for multi-select.

## Related information

### Components

- [Checkbox](./checkbox.md)
- [Field group](./field-group.md)
- [Help inline button](./help-inline.md)
- [Input box](./input-box.md)
- [Radio button](./radio.md)
- [Selection modal](./selection-modal.md)

### Guidelines

- [Form design](../design/guidelines/form-design.md)

## Installation

NPM package

`@skyux/lookup`[View in NPM](https://www.npmjs.com/package/@skyux/lookup) | [View in GitHub](https://github.com/blackbaud/skyux/blob/main/libs/components/lookup/src/lib/modules/lookup/lookup.module.ts#L24)

Install with NPM

`npm install --save-exact @skyux/lookup`

## Recommended pattern

To enable standard form features, always wrap the lookup component in an [input box](./input-box.md). Then use the input box to provide the label, hint text, required marker, help inline button, and error messaging within the form.

- Place `sky-lookup` inside `sky-input-box`.
- Set `labelText` on the input box, not the lookup.
- To display persistent inline help, such as _"Search by name or email,"_ add `hintText` to the input box.
- To display a help inline button, add `helpKey` to the input box along with `labelText`.
- To surface the required marker and validation, add `required` to the lookup. The input box detects the required state and displays the required marker automatically.
- To provide a custom validation message, place `sky-form-error` inside the input box instead of rendering an [alert](./alert.md) alongside the lookup.
- To group multiple inputs, place the input box in a [field group](./field-group.md) so that related controls share spacing and a heading.
- To provide vertical spacing between components, add `stacked` to the input box.

For multi-select lookups in long lists, see [selection modal](./selection-modal.md). For short, well-defined lists, use [checkboxes](./checkbox.md), [radio buttons](./radio.md), or HTML `<select>` elements in input boxes instead of lookups.

## SkyLookupModule

Type: Module

`import { SkyLookupModule } from '@skyux/lookup';`

## SkyLookupComponent

Type: Component

Selector: `sky-lookup`

### Inputs

#### `ariaLabel: string | undefined`

Warning: **Deprecated.** Use the input box `labelText` input instead.

The ARIA label for the typeahead search input. This sets the input's `aria-label` attribute to provide a text equivalent for [to support accessibility](../learn/accessibility/README.md). If the input includes a visible label, use `ariaLabelledBy` instead. For more information about the `aria-label` attribute, see the [WAI-ARIA definition](https://www.w3.org/TR/wai-aria/#aria-label).

#### `ariaLabelledBy: string | undefined`

Warning: **Deprecated.** Use the input box `labelText` input instead.

The HTML element ID of the element that labels the typeahead search input. This sets the input's `aria-labelledby` attribute to provide a text equivalent for [to support accessibility](../learn/accessibility/README.md). If the input does not include a visible label, use `ariaLabel` instead. For more information about the `aria-labelledby` attribute, see the [WAI-ARIA definition](https://www.w3.org/TR/wai-aria/#aria-labelledby).

#### `autocompleteAttribute: string | undefined`

Warning: **Deprecated.** SKY UX only supports browser autofill on components where the direct input matches the return value. This input may not behave as expected due to the dropdown selection interaction.

The value to provide to the `autocomplete` attribute on the form input.

Default: `'off'`

#### `data: any[]`

Warning: **Deprecated.** Use the `searchAsync` event emitter and callback instead to provide data to the lookup component.

The data source for the lookup component to search when users enter text. You can specify static data, such as an array of objects, or you can pull data from a database.

Default: `[]`

#### `debounceTime: number | undefined`

How many milliseconds to wait before searching while users enter text in the lookup field.

Default: `0`

#### `descriptorProperty: string`

The object property to display in the text input after users select an item in the dropdown list.

Default: `"name"`

#### `disabled: boolean`

Whether to disable the lookup field on template-driven forms. Don't use this input on reactive forms because they may overwrite the input or leave the control out of sync. To set the disabled state on reactive forms, use the `FormControl` instead.

Default: `false`

#### `enableShowMore: InputSignalWithTransform<boolean, unknown>`

Whether to enable users to open a picker where they can view all options.

Default: `false`

#### `idProperty: string | undefined`

The object property that represents the object's unique identifier. Specifying this property enables token animations and more efficient rendering. This property is required when using `enableShowMore` and `searchAsync` together.

#### `placeholderText: string | undefined`

Placeholder text to display in the lookup field.

#### `propertiesToSearch: string[]`

Warning: **Deprecated.** Use the `searchAsync` event emitter and callback instead to provide data to the lookup component.

The array of object properties to search when utilizing the `data` property and the built-in search function.

Default: `["name"]`

#### `required: boolean`

Whether the lookup field is required.

Default: `false`

#### `search: SkyAutocompleteSearchFunction | undefined`

Warning: **Deprecated.** Use the `searchAsync` event emitter and callback instead to provide searched data to the lookup component.

The function that dynamically manages the data to display in search results when users change the text in the lookup field. The search function must return an array or a promise of an array. The `search` property is particularly useful when the data source does not live in the source code.

#### `searchFilters: SkyAutocompleteSearchFunctionFilter[] | undefined`

Warning: **Deprecated.** Use the `searchAsync` event emitter and callback instead to provide searched data to the lookup component.

The array of functions to call against each search result in order to filter the search results when using the `data` input and the default search function. When using a custom search function via the `search` property filters must be applied manually inside that function. The function must return `true` or `false` for each result to indicate whether to display it in the dropdown list.

#### `searchResultTemplate: TemplateRef<unknown> | undefined`

The template that formats each option in the dropdown list. The lookup component injects values into the template as `item` variables that reference all of the object properties of the search results.

#### `searchResultsLimit: number | undefined`

The maximum number of search results to display in the dropdown list. By default, the lookup component displays all matching results. This property has no effect on the results in the "Show more" picker.

#### `searchTextMinimumCharacters: number | undefined`

The minimum number of characters that users must enter before the lookup component searches the data source and displays search results in the dropdown list.

Default: `1`

#### `selectMode: SkyLookupSelectModeType`

The ability for users to select one option or multiple options.

Default: `"multiple"`

#### `showAddButton: boolean`

Whether to display a button that lets users add options to the list.

Default: `false`

#### `showMoreConfig: SkyLookupShowMoreConfig | undefined`

Configuration options for the picker that displays all options.

### Outputs

#### `addClick: EventEmitter<SkyLookupAddClickEventArgs>`

Fires when users select the button to add options to the list.

#### `searchAsync: EventEmitter<SkyAutocompleteSearchAsyncArgs>`

Fires when users enter new search information and allows results to be returned via an observable. The event is also fired when the "Show more" picker is opened without search text.

## SkyLookupAddCallbackArgs

Type: Interface

Specifies the information for the callback used when adding a new item to the lookup component.

SkyLookupAddCallbackArgs - TypeScript

    interface SkyLookupAddCallbackArgs {
      data?: any[];
      item: any;
    }

### Properties

#### `data?: any[]`

The new state of the data source for the lookup component to search when users enter text. If not specified, the component will use the current state of the lookup component's `data` input; however, if this is not yet updated the new item will not be automatically selected.

#### `item: any`

The new item which has been added to the data. This item will be automatically selected.

## SkyLookupAddClickEventArgs

Type: Interface

Specifies a callback function for the consumer to use to notify the lookup that a new item has been added.

SkyLookupAddClickEventArgs - TypeScript

    interface SkyLookupAddClickEventArgs {
      itemAdded: (args: SkyLookupAddCallbackArgs) => void;
    }

### Properties

#### `itemAdded: (args: SkyLookupAddCallbackArgs) => void`

A callback function for the consumer to use to notify the lookup that a new item has been added.

## SkyLookupSelectModeType

Type: Type alias

SkyLookupSelectModeType - TypeScript

    type SkyLookupSelectModeType = "single" | "multiple"

## SkyLookupShowMoreConfig

Type: Interface

Specifies configuration options for the picker to display when users select the button to view all options. You can use a native, out-of-the-box modal picker, or you can create a custom picker. If you provide configuration options for both, the lookup component uses the custom configuration.

SkyLookupShowMoreConfig - TypeScript

    interface SkyLookupShowMoreConfig {
      customPicker?: SkyLookupShowMoreCustomPicker;
      nativePickerConfig?: SkyLookupShowMoreNativePickerConfig;
    }

### Properties

#### `customPicker?: SkyLookupShowMoreCustomPicker`

The configuration object to display a custom picker.

#### `nativePickerConfig?: SkyLookupShowMoreNativePickerConfig`

Configuration options for the native picker.

## SkyLookupShowMoreCustomPickerContext

Type: Class

Specifies configuration options to launch a custom picker when users select the button to view all options.

### Properties

#### `initialSearch: string`

Search text to filter the contents of the custom picker.

#### `initialValue: any`

The current selections in the lookup field.

#### `items: any[]`

The options that users can select in the custom picker.

## SkyLookupShowMoreCustomPicker

Type: Interface

Defines a custom picker to display when users select the button to view all options.

SkyLookupShowMoreCustomPicker - TypeScript

    interface SkyLookupShowMoreCustomPicker {
      open: (pickerContext: SkyLookupShowMoreCustomPickerContext) => void;
    }

### Properties

#### `open: (pickerContext: SkyLookupShowMoreCustomPickerContext) => void`

## SkyLookupShowMoreNativePickerConfig

Type: Interface

Specifies configuration options to display the native picker when users select the button to view all options.

SkyLookupShowMoreNativePickerConfig - TypeScript

    interface SkyLookupShowMoreNativePickerConfig {
      itemTemplate?: TemplateRef<unknown>;
      selectionDescriptor?: string;
      title?: string;
    }

### Properties

#### `itemTemplate?: TemplateRef<unknown>`

The template that formats each option in the picker. The lookup component injects values into the template as `item` variables that reference all the object properties of the options, and `checkboxId` when using multi-select, suitable for using with `<label [for]="checkboxId">...` to toggle selection. If you do not specify a template, the picker uses the same template as the dropdown list.

#### `selectionDescriptor?: string`

A descriptor for the item or items being selected. Use a plural term when the lookup's `selectMode` is set to `'multiple'`; otherwise, use a singular term. The descriptor helps set the picker's `aria-label` attributes for the multiselect toolbar controls, the search input, and the save button to provide text equivalents for screen readers [to support accessibility](./checkbox.md#accessibility). For example, when the descriptor is "constituents," the search input's `aria-label` is "Search constituents." For more information about the `aria-label` attribute, see the [WAI-ARIA definition](https://www.w3.org/TR/wai-aria/#aria-label).

#### `title?: string`

Warning: **Deprecated.** Use the `selectionDescriptor` input to give context to the title and accessibility labels instead.

The title for the picker.

## SkyAutocompleteSearchArgs

Type: Interface

SkyAutocompleteSearchArgs - TypeScript

    interface SkyAutocompleteSearchArgs {
      context?: SkyAutocompleteSearchContext;
    }

### Properties

#### `context?: SkyAutocompleteSearchContext`

## SkyAutocompleteSearchAsyncArgs

Type: Interface

Arguments passed when an asynchronous search is executed from the autocomplete or lookup component.

SkyAutocompleteSearchAsyncArgs - TypeScript

    interface SkyAutocompleteSearchAsyncArgs {
      continuationData?: unknown;
      displayType: AutocompleteSearchAsyncResultDisplayType;
      offset: number;
      result?: Observable<SkyAutocompleteSearchAsyncResult>;
      searchText: string;
    }

### Properties

#### `continuationData?: unknown`

A continuation token which can be set and then will be passed back with any future searches. This is helpful for applications which utilize a token instead of an offset when fetching data.

#### `displayType: AutocompleteSearchAsyncResultDisplayType`

How the search results will be displayed. Use this value to determine how many results to return.

#### `offset: number`

The offset index of the first result to return. When search is executed as a result of an infinite scroll event, for example, offset will be set to the number of items already displayed.

#### `result?: Observable<SkyAutocompleteSearchAsyncResult>`

An Observable representing the search results. Consumers should set this when the event fires so the autocomplete or lookup component can subscribe to it and then display the results.

#### `searchText: string`

The search text entered by the user.

## AutocompleteSearchAsyncResultDisplayType

Type: Type alias

AutocompleteSearchAsyncResultDisplayType - TypeScript

    type AutocompleteSearchAsyncResultDisplayType = "popover" | "modal"

## SkyAutocompleteSearchAsyncResult

Type: Interface

The result of searching for items to display in an autocomplete or lookup field.

SkyAutocompleteSearchAsyncResult - TypeScript

    interface SkyAutocompleteSearchAsyncResult {
      continuationData?: unknown;
      hasMore?: boolean;
      items: unknown[];
      totalCount: number;
    }

### Properties

#### `continuationData?: unknown`

Data provided on "load more" search result requests. Use this property for information such as a continuation token for paged database queries.

#### `hasMore?: boolean`

Whether there are more results that match the search criteria.

#### `items: unknown[]`

A list of items matching the search criteria. When there are more items that match the search criteria, set the `hasMore` property to `true` more records can be lazy-loaded as the user scrolls through the search results.

#### `totalCount: number`

The total number of records that match the search criteria, including items not returned in the current list of items.

## SkyAutocompleteSearchContext

Type: Type alias

SkyAutocompleteSearchContext - TypeScript

    type SkyAutocompleteSearchContext = "popover" | "modal"

## SkyAutocompleteSearchFunctionFilter

Type: Type alias

SkyAutocompleteSearchFunctionFilter - TypeScript

    type SkyAutocompleteSearchFunctionFilter = (searchText: string, item: any, args?: SkyAutocompleteSearchArgs) => boolean

## SkyAutocompleteSearchFunctionResponse

Type: Type alias

SkyAutocompleteSearchFunctionResponse - TypeScript

    type SkyAutocompleteSearchFunctionResponse = any[] | Promise<any[]>

## SkyAutocompleteSearchFunction

Type: Type alias

SkyAutocompleteSearchFunction - TypeScript

    type SkyAutocompleteSearchFunction = (searchText: string, data: any[], args?: SkyAutocompleteSearchArgs) => SkyAutocompleteSearchFunctionResponse

SKY UX test harnesses are built upon Angular CDK component harnesses. For more information see the [Angular CDK component harness documentation](https://material.angular.io/cdk/test-harnesses/overview).

## SkyLookupHarness

Type: Class

`import { SkyLookupHarness } from '@skyux/lookup/testing';`

Harness for interacting with a lookup component in tests.

### Methods

#### `blur(): Promise<void>`

Warning: **Deprecated.** Call `await (await lookup.getControl()).blur()` instead.

Blurs the lookup input.

#### Returns

`Promise<void>`

#### `clear(): Promise<void>`

Warning: **Deprecated.** Call `await (await lookup.getControl()).clear()` instead.

Clears the lookup input value.

#### Returns

`Promise<void>`

#### `clickAddButton(): Promise<void>`

Clicks the "Add" button on the search results panel.

#### Returns

`Promise<void>`

#### `clickShowMoreButton(): Promise<void>`

Clicks the "Show more" button on the search results panel.

#### Returns

`Promise<void>`

#### `dismissSelections(): Promise<void>`

Dismisses the selections made with a multiselect lookup.

#### Returns

`Promise<void>`

#### `enterText(value: string): Promise<void>`

Warning: **Deprecated.** Call `await (await lookup.getControl()).setValue()` instead.

Enters text into the lookup input.

#### Parameters

##### `value: string`

#### Returns

`Promise<void>`

#### `focus(): Promise<void>`

Warning: **Deprecated.** Call `await (await lookup.getControl()).focus()` instead.

Focuses the lookup input.

#### Returns

`Promise<void>`

#### `getAriaLabelledby(): Promise<string | null>`

Warning: **Deprecated.** Don't use this property. It returns a value from a deprecated input that lookup no longer uses.

Gets the lookup `aria-labelledby` value.

#### Returns

`Promise<string | null>`

#### `getControl(): Promise<SkyAutocompleteInputHarness>`

Gets the autocomplete input harness.

#### Returns

`Promise<SkyAutocompleteInputHarness>`

#### `getNoResultsFoundText(): Promise<string>`

Gets the text displayed when no search results are found.

#### Returns

`Promise<string>`

#### `getSearchResult(filters: SkyLookupSearchResultHarnessFilters): Promise<SkyLookupSearchResultHarness>`

Gets a specific lookup search result based on the filter criteria.

#### Parameters

##### `filters: SkyLookupSearchResultHarnessFilters`

The filter criteria.

#### Returns

`Promise<SkyLookupSearchResultHarness>`

#### `getSearchResults(filters?: SkyLookupSearchResultHarnessFilters): Promise<SkyLookupSearchResultHarness[]>`

Gets an array of lookup search results based on the filter criteria. If no filter is provided, returns all lookup search results.

#### Parameters

##### `filters?: SkyLookupSearchResultHarnessFilters`

The optional filter criteria.

#### Returns

`Promise<SkyLookupSearchResultHarness[]>`

#### `getSearchResultsText(filters?: SkyLookupSearchResultHarnessFilters): Promise<string[]>`

Returns the text content for each lookup search result.

#### Parameters

##### `filters?: SkyLookupSearchResultHarnessFilters`

#### Returns

`Promise<string[]>`

#### `getSelections(): Promise<SkyLookupSelectionHarness[]>`

Gets a list of selections made with a multiselect lookup.

#### Returns

`Promise<SkyLookupSelectionHarness[]>`

#### `getSelectionsText(): Promise<string[]>`

Gets the text content of all selections made with a multiselect lookup.

#### Returns

`Promise<string[]>`

#### `getShowMorePicker(): Promise<SkyLookupShowMorePickerHarness>`

Gets the "Show more" picker harness.

#### Returns

`Promise<SkyLookupShowMorePickerHarness>`

#### `getValue(): Promise<string>`

Warning: **Deprecated.** Call `await (await lookup.getControl()).getValue()` instead.

Gets the value of the lookup input.

#### Returns

`Promise<string>`

#### `isDisabled(): Promise<boolean>`

Warning: **Deprecated.** Call `await (await lookup.getControl()).isDisabled()` instead.

Whether the lookup input is disabled.

#### Returns

`Promise<boolean>`

#### `isFocused(): Promise<boolean>`

Warning: **Deprecated.** Call `await (await lookup.getControl()).isFocused()` instead.

Whether the lookup input is focused.

#### Returns

`Promise<boolean>`

#### `isMultiselect(): Promise<boolean>`

Whether the lookup allows for multiple selections.

#### Returns

`Promise<boolean>`

#### `isOpen(): Promise<boolean>`

Whether the lookup is open.

#### Returns

`Promise<boolean>`

#### `selectSearchResult(filters: SkyLookupSearchResultHarnessFilters): Promise<void>`

Selects a search result.

#### Parameters

##### `filters: SkyLookupSearchResultHarnessFilters`

#### Returns

`Promise<void>`

#### `SkyLookupHarness.with(filters: SkyLookupHarnessFilters): HarnessPredicate<SkyLookupHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyLookupHarness` that meets certain criteria.

These filters only work for standalone lookups. For lookups wrapped inside `sky-input-box`, place filters on the input box instead and query the datepicker using a `SkyInputBoxHarness`. For the input box implementation, see the code example.

#### Parameters

##### `filters: SkyLookupHarnessFilters`

#### Returns

`HarnessPredicate<SkyLookupHarness>`

## SkyLookupHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkyLookupHarness` instances.

SkyLookupHarnessFilters - TypeScript

    interface SkyLookupHarnessFilters {
      dataSkyId?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## SkyLookupSearchResultHarness

Type: Class

`import { SkyLookupSearchResultHarness } from '@skyux/lookup/testing';`

Harness for interacting with an autocomplete search result in tests.

### Methods

#### `getDescriptorValue(): Promise<string>`

Returns the value of the search result's descriptor property.

#### Returns

`Promise<string>`

#### `getText(): Promise<string>`

Returns the text of the search result.

#### Returns

`Promise<string>`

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

#### `select(): Promise<void>`

Selects the search result.

#### Returns

`Promise<void>`

#### `SkyLookupSearchResultHarness.with(filters: SkyLookupSearchResultHarnessFilters): HarnessPredicate<SkyLookupSearchResultHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyLookupSearchResultHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyLookupSearchResultHarnessFilters`

#### Returns

`HarnessPredicate<SkyLookupSearchResultHarness>`

## SkyLookupSearchResultHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkyLookupSearchResultHarness` instances.

SkyLookupSearchResultHarnessFilters - TypeScript

    interface SkyLookupSearchResultHarnessFilters {
      text?: string | RegExp;
    }

### Properties

#### `text?: string | RegExp`

Only find instances whose content matches the given value.

## SkyLookupSelectionHarness

Type: Class

`import { SkyLookupSelectionHarness } from '@skyux/lookup/testing';`

Harness for interacting with a multiselect lookup selection in tests.

### Methods

#### `dismiss(): Promise<void>`

Dismisses the token.

#### Returns

`Promise<void>`

#### `getText(): Promise<string>`

Returns the text content of the token.

#### Returns

`Promise<string>`

#### `isDisabled(): Promise<boolean>`

Whether the token is disabled.

#### Returns

`Promise<boolean>`

#### `isDismissible(): Promise<boolean>`

Whether the token is dismissible.

#### Returns

`Promise<boolean>`

#### `isFocused(): Promise<boolean>`

Whether the token is focused.

#### Returns

`Promise<boolean>`

#### `select(): Promise<void>`

Selects the token.

#### Returns

`Promise<void>`

#### `SkyLookupSelectionHarness.with(filters: SkyTokenHarnessFilters): HarnessPredicate<SkyTokenHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyTokenHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyTokenHarnessFilters`

#### Returns

`HarnessPredicate<SkyTokenHarness>`

## SkyLookupShowMorePickerHarness

Type: Class

`import { SkyLookupShowMorePickerHarness } from '@skyux/lookup/testing';`

Harness for interacting with a lookup's "Show more" picker in tests.

### Methods

#### `cancel(): Promise<void>`

Closes the picker without saving any selections made.

#### Returns

`Promise<void>`

#### `clearAll(): Promise<void>`

Clears all selections made.

#### Returns

`Promise<void>`

#### `clearSearchText(): Promise<void>`

Clears the text of the search input.

#### Returns

`Promise<void>`

#### `clickAddButton(): Promise<void>`

Clicks the add button.

#### Returns

`Promise<void>`

#### `enterSearchText(value: string): Promise<void>`

Enters text into the search input and performs a search.

#### Parameters

##### `value: string`

#### Returns

`Promise<void>`

#### `getClearAllButtonAriaLabel(): Promise<string | null>`

Gets the clear all button's aria-label.

#### Returns

`Promise<string | null>`

#### `getHeadingText(): Promise<string | undefined>`

Gets the selection modal's heading text.

#### Returns

`Promise<string | undefined>`

#### `getOnlyShowSelectedAriaLabel(): Promise<string | null>`

Gets the "Only show selected" checkbox's aria-label

#### Returns

`Promise<string | null>`

#### `getSaveButtonAriaLabel(): Promise<string | null>`

Gets the save button's aria-label.

#### Returns

`Promise<string | null>`

#### `getSearchAriaLabel(): Promise<string | null>`

Gets the search input's aria-label.

#### Returns

`Promise<string | null>`

#### `getSearchResult(filter: SkySelectionModalSearchResultHarnessFilters): Promise<SkySelectionModalSearchResultHarness>`

Gets a specific search result based on the filter criteria.

#### Parameters

##### `filter: SkySelectionModalSearchResultHarnessFilters`

The filter criteria.

#### Returns

`Promise<SkySelectionModalSearchResultHarness>`

#### `getSearchResults(filters?: SkyLookupShowMorePickerSearchResultHarnessFilters): Promise<SkyLookupShowMorePickerSearchResultHarness[]>`

Gets a list of search results.

#### Parameters

##### `filters?: SkyLookupShowMorePickerSearchResultHarnessFilters`

#### Returns

`Promise<SkyLookupShowMorePickerSearchResultHarness[]>`

#### `getSelectAllButtonAriaLabel(): Promise<string | null>`

Gets the select all button's aria-label.

#### Returns

`Promise<string | null>`

#### `hasAddButton(): Promise<boolean>`

Whether the selection modal is configured to show the add button.

#### Returns

`Promise<boolean>`

#### `isMultiselect(): Promise<boolean>`

Whether the selection modal is configured to allow multiple selections.

#### Returns

`Promise<boolean>`

#### `loadMore(): Promise<void>`

Loads more results in the picker.

#### Returns

`Promise<void>`

#### `saveAndClose(): Promise<void>`

Saves any selections made and closes the modal.

#### Returns

`Promise<void>`

#### `selectAll(): Promise<void>`

Selects all search results.

#### Returns

`Promise<void>`

#### `selectSearchResult(filters?: SkyLookupShowMorePickerSearchResultHarnessFilters): Promise<void>`

Selects multiple search results based on a set of criteria.

#### Parameters

##### `filters?: SkyLookupShowMorePickerSearchResultHarnessFilters`

#### Returns

`Promise<void>`

#### `SkyLookupShowMorePickerHarness.with(filters: SkyLookupShowMorePickerHarnessFilters): HarnessPredicate<SkyLookupShowMorePickerHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyLookupShowMorePickerHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyLookupShowMorePickerHarnessFilters`

#### Returns

`HarnessPredicate<SkyLookupShowMorePickerHarness>`

## SkyLookupShowMorePickerHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkyLookupShowMorePickerHarness` instances.

SkyLookupShowMorePickerHarnessFilters - TypeScript

    interface SkyLookupShowMorePickerHarnessFilters {}

## SkyLookupShowMorePickerSearchResultHarness

Type: Class

`import { SkyLookupShowMorePickerSearchResultHarness } from '@skyux/lookup/testing';`

Harness for interacting with a lookup's "Show more" picker search results in tests.

### Methods

#### `click(): Promise<void>`

Clicks on the repeater item.

#### Returns

`Promise<void>`

#### `collapse(): Promise<void>`

Collapses the repeater item, or does nothing if already collapsed.

#### Returns

`Promise<void>`

#### `deselect(): Promise<void>`

Deselects the repeater item. Throws an error if the item belongs to a single-select repeater, since a single-select item can only be replaced by selecting a different item, not cleared directly.

#### Returns

`Promise<void>`

#### `expand(): Promise<void>`

Expands the repeater item, or does nothing if already expanded.

#### Returns

`Promise<void>`

#### `getContentText(): Promise<string>`

Gets the text of the repeater item content.

#### Returns

`Promise<string>`

#### `getContextMenuDropdown(filters?: SkyDropdownHarnessFilters): Promise<SkyDropdownHarness>`

Gets a harness for the dropdown inside the context menu.

#### Parameters

##### `filters?: SkyDropdownHarnessFilters`

#### Returns

`Promise<SkyDropdownHarness>`

#### `getInlineForm(): Promise<SkyInlineFormHarness>`

Gets the inline form harness.

#### Returns

`Promise<SkyInlineFormHarness>`

#### `getItemName(): Promise<string | null>`

Gets the item name.

#### Returns

`Promise<string | null>`

#### `getTitleText(): Promise<string>`

Gets the text of the repeater item title.

#### Returns

`Promise<string>`

#### `isCollapsible(): Promise<boolean>`

Whether the repeater item is collapsible.

#### Returns

`Promise<boolean>`

#### `isDisabled(): Promise<boolean>`

Whether a selectable repeater item is disabled, either via a checkbox's disabled state, or, for a single-select repeater item, via the `aria-disabled` attribute on the item's row.

#### Returns

`Promise<boolean>`

#### `isExpanded(): Promise<boolean>`

Whether the repeater item is expanded, or throws an error informing of the lack of collapsibility.

#### Returns

`Promise<boolean>`

#### `isReorderable(): Promise<boolean>`

Whether the repeater item is reorderable.

#### Returns

`Promise<boolean>`

#### `isSelectable(): Promise<boolean>`

Whether a repeater item has selection enabled, either via a checkbox (the repeater's `selectionMode` property set to `multiple` or the item's deprecated `selectable` property) or via the repeater's `selectionMode` property set to `single`.

#### Returns

`Promise<boolean>`

#### `isSelected(): Promise<boolean>`

Whether a selectable repeater item is selected. Throws an error if the item is not selectable.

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

#### `select(): Promise<void>`

Selects the repeater item. For a checkbox-selectable item, checks its checkbox. For a single-select repeater item, clicks the item, which also clears any previously selected item.

#### Returns

`Promise<void>`

#### `sendToTop(): Promise<void>`

Moves the repeater item to the top of the list

#### Returns

`Promise<void>`

#### `SkyLookupShowMorePickerSearchResultHarness.with(filters: SkyRepeaterItemHarnessFilters): HarnessPredicate<SkyRepeaterItemHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyRepeaterItemHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyRepeaterItemHarnessFilters`

#### Returns

`HarnessPredicate<SkyRepeaterItemHarness>`

## SkyLookupShowMorePickerSearchResultHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkyLookupShowMorePickerSearchResultHarness` instances.

SkyLookupShowMorePickerSearchResultHarnessFilters - TypeScript

    interface SkyLookupShowMorePickerSearchResultHarnessFilters {
      contentText?: string | RegExp;
      dataSkyId?: string | RegExp;
    }

### Properties

#### `contentText?: string | RegExp`

Only find instances whose content matches the given value.

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## SkyAutocompleteInputHarness

Type: Class

`import { SkyAutocompleteInputHarness } from '@skyux/lookup/testing';`

Harness to interact with the autocomplete input harness.

### Methods

#### `blur(): Promise<void>`

Blurs the input.

#### Returns

`Promise<void>`

#### `clear(): Promise<void>`

Clears the input value.

#### Returns

`Promise<void>`

#### `focus(): Promise<void>`

Focuses the input.

#### Returns

`Promise<void>`

#### `getAriaControls(): Promise<string | null>`

Returns the value of the input's `aria-controls` attribute.

#### Returns

`Promise<string | null>`

#### `getValue(): Promise<string>`

Gets the value of the input.

#### Returns

`Promise<string>`

#### `isDisabled(): Promise<boolean>`

Whether the input is disabled.

#### Returns

`Promise<boolean>`

#### `isFocused(): Promise<boolean>`

Whether the input is focused.

#### Returns

`Promise<boolean>`

#### `setValue(value: string): Promise<void>`

Sets the value of the input. The value will be set by simulating key presses that correspond to the given value.

#### Parameters

##### `value: string`

#### Returns

`Promise<void>`

## Code Examples

### Lookup in single select mode

#### example.component.ts (primary file)

```typescript
import { JsonPipe } from '@angular/common';
import { Component, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { AbstractControl, FormControl, FormGroup, ReactiveFormsModule, ValidationErrors } from '@angular/forms';
import { SkyButton, SkyFormErrorModule, SkyInputBoxModule } from '@skyux/forms';
import { SkyWaitService } from '@skyux/indicators';
import {
  SkyAutocompleteSearchAsyncArgs,
  SkyLookupAddClickEventArgs,
  SkyLookupModule,
  SkyLookupShowMoreConfig,
} from '@skyux/lookup';

import { map } from 'rxjs/operators';

import { DemoService } from './example.service';
import { Person } from './person';

/**
 * @title Lookup in single select mode
 */
@Component({
  selector: 'app-lookup-single-select-example',
  templateUrl: './example.component.html',
  imports: [JsonPipe, ReactiveFormsModule, SkyButton, SkyFormErrorModule, SkyInputBoxModule, SkyLookupModule],
})
export class LookupSingleSelectExampleComponent {
  readonly #svc = inject(DemoService);
  readonly #waitSvc = inject(SkyWaitService);

  protected readonly favoritesForm = new FormGroup({
    favoriteName: new FormControl<Person[]>([{ name: 'Shirley' }], {
      validators: [
        (control: AbstractControl<Person[] | null>): ValidationErrors => {
          if (control.value?.some((person) => /e/i.exec(person.name) === null)) {
            return { letterE: true };
          }

          return {};
        },
      ],
    }),
  });

  protected readonly showMoreConfig: SkyLookupShowMoreConfig = {
    nativePickerConfig: {
      selectionDescriptor: 'names',
    },
  };

  constructor() {
    // If you need to execute some logic after the lookup values change,
    // subscribe to Angular's built-in value changes observable.
    this.favoritesForm.valueChanges.pipe(takeUntilDestroyed()).subscribe((changes) => {
      console.log('Lookup value changes:', changes);
    });
  }

  protected onSubmit(): void {
    alert('Form submitted with: ' + JSON.stringify(this.favoritesForm.value));
  }

  protected searchAsync(args: SkyAutocompleteSearchAsyncArgs): void {
    // In a real-world application the search service might return an Observable
    // created by calling HttpClient.get(). Assigning that Observable to the result
    // allows the lookup component to cancel the web request if it does not complete
    // before the user searches again.
    args.result = this.#svc.search(args.searchText).pipe(
      map((result) => ({
        hasMore: result.hasMore,
        items: result.people,
        totalCount: result.totalCount,
      })),
    );
  }

  protected addClick(args: SkyLookupAddClickEventArgs): void {
    const person: Person = {
      name: 'Newman',
    };

    this.#waitSvc.blockingWrap(this.#svc.addPerson(person)).subscribe(() => {
      args.itemAdded({
        item: person,
      });
    });
  }
}
```

#### example.component.html

```html
<form class="sky-theme-padding-inset-balanced-m" novalidate [formGroup]="favoritesForm" (ngSubmit)="onSubmit()">
  <sky-input-box
    data-sky-id="favorite-names-field"
    helpPopoverContent="A name can be selected from the list or added as a new name."
    hintText="Choose a name from the list or add a new name."
    labelText="Favorite name"
    stacked
  >
    <sky-lookup
      formControlName="favoriteName"
      idProperty="name"
      [enableShowMore]="true"
      [selectMode]="'single'"
      [showAddButton]="true"
      [showMoreConfig]="showMoreConfig"
      (searchAsync)="searchAsync($event)"
      (addClick)="addClick($event)"
    />
    @if (favoritesForm.controls.favoriteName.errors?.['letterE']) {
    <sky-form-error errorName="letterE" errorText="Please only choose a name that contain the letter E" />
    }
  </sky-input-box>
  <div
    class="sky-theme-border-container-default sky-theme-border-radius-s sky-theme-padding-inset-balanced-m sky-theme-margin-bottom-l"
  >
    <strong>Form model:</strong>
    <pre>{{ favoritesForm.value | json }}</pre>
  </div>
  <sky-button buttonType="submit" labelText="Submit" />
</form>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { SkyInputBoxHarness } from '@skyux/forms/testing';
import { SkyLookupHarness } from '@skyux/lookup/testing';

import { delay, of } from 'rxjs';

import { LookupSingleSelectExampleComponent } from './example.component';
import { DemoService } from './example.service';

describe('Lookup single-select example', () => {
  let mockSvc!: jasmine.SpyObj<DemoService>;

  async function setupTest(): Promise<{
    inputBoxHarness: SkyInputBoxHarness;
    lookupHarness: SkyLookupHarness;
  }> {
    const fixture = TestBed.createComponent(LookupSingleSelectExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const inputBoxHarness = await loader.getHarness(SkyInputBoxHarness.with({ dataSkyId: 'favorite-names-field' }));
    const lookupHarness = await inputBoxHarness.queryHarness(SkyLookupHarness);

    return { inputBoxHarness, lookupHarness };
  }

  beforeEach(() => {
    // Create a mock search service. In a real-world application, the search
    // service would make a web request which should be avoided in unit tests.
    mockSvc = jasmine.createSpyObj<DemoService>('DemoService', ['addPerson', 'search']);

    TestBed.configureTestingModule({
      imports: [LookupSingleSelectExampleComponent],
      providers: [
        {
          provide: DemoService,
          useValue: mockSvc,
        },
      ],
    });
  });

  it('should set the expected initial value', async () => {
    const { lookupHarness } = await setupTest();

    await expectAsync((await lookupHarness.getControl()).getValue()).toBeResolvedTo('Shirley');
  });

  it('should update the form control when a favorite name is selected', async () => {
    const { lookupHarness } = await setupTest();

    mockSvc.search.and.callFake((searchText) =>
      of({
        hasMore: false,
        people:
          searchText === 'b'
            ? [
                {
                  name: 'Bernard',
                },
              ]
            : [],
        totalCount: 1,
      }),
    );

    const ctrl = await lookupHarness.getControl();

    await ctrl.setValue('b');
    await lookupHarness.selectSearchResult({
      text: 'Bernard',
    });

    await expectAsync(ctrl.getValue()).toBeResolvedTo('Bernard');
  });

  it('should respect the selection descriptor', async () => {
    const { lookupHarness } = await setupTest();

    mockSvc.search.and.callFake(() =>
      of({
        hasMore: false,
        people: [
          {
            id: '21',
            name: 'Bernard',
          },
        ],
        totalCount: 1,
      }),
    );

    await lookupHarness.clickShowMoreButton();

    const picker = await lookupHarness.getShowMorePicker();

    await expectAsync(picker.getSearchAriaLabel()).toBeResolvedTo('Search names');
    await expectAsync(picker.getSaveButtonAriaLabel()).toBeResolvedTo('Select names');
  });

  it('should select a newly added name', async () => {
    const { lookupHarness } = await setupTest();

    mockSvc.search.and.returnValue(of({ hasMore: false, people: [], totalCount: 0 }));
    // Respond asynchronously, like a web request.
    mockSvc.addPerson.and.returnValue(of(1).pipe(delay(10)));

    // The add button is displayed in the lookup's search results dropdown.
    const ctrl = await lookupHarness.getControl();

    await ctrl.setValue('n');
    await lookupHarness.clickAddButton();

    await expectAsync(ctrl.getValue()).toBeResolvedTo('Newman');
  });

  it('should show an error when a name without the letter E is selected', async () => {
    const { inputBoxHarness, lookupHarness } = await setupTest();

    mockSvc.search.and.returnValue(of({ hasMore: false, people: [{ name: 'Troy' }], totalCount: 1 }));

    await expectAsync(inputBoxHarness.hasCustomFormError('letterE')).toBeResolvedTo(false);

    await (await lookupHarness.getControl()).setValue('t');
    await lookupHarness.selectSearchResult({ text: 'Troy' });

    await expectAsync(inputBoxHarness.hasCustomFormError('letterE')).toBeResolvedTo(true);
  });
});
```

#### example.service.ts

```typescript
import { Injectable } from '@angular/core';

import { Observable, of } from 'rxjs';
import { delay } from 'rxjs/operators';

import { Person } from './person';
import { LookupAsyncDemoSearchResults } from './search-results';

const people: Person[] = [
  { name: 'Abed' },
  { name: 'Alex' },
  { name: 'Ben' },
  { name: 'Britta' },
  { name: 'Buzz' },
  { name: 'Craig' },
  { name: 'Elroy' },
  { name: 'Garrett' },
  { name: 'Ian' },
  { name: 'Jeff' },
  { name: 'Leonard' },
  { name: 'Neil' },
  { name: 'Pierce' },
  { name: 'Preston' },
  { name: 'Rachel' },
  { name: 'Shirley' },
  { name: 'Todd' },
  { name: 'Troy' },
  { name: 'Vaughn' },
  { name: 'Vicki' },
];

@Injectable({
  providedIn: 'root',
})
export class DemoService {
  public search(searchText: string): Observable<LookupAsyncDemoSearchResults> {
    // Simulate a network call with latency. A real-world application might
    // use Angular's HttpClient to create an Observable from a call to a
    // web service.
    searchText = searchText.toUpperCase();

    const matchingPeople = people.filter((person) => person.name.toUpperCase().includes(searchText));

    return of({
      hasMore: false,
      people: matchingPeople,
      totalCount: matchingPeople.length,
    }).pipe(delay(800));
  }

  public addPerson(person: Person): Observable<number> {
    // Simulate adding a person with a network call.
    if (!people.some((item) => item.name === person.name)) {
      people.unshift(person);
    }

    return of(1).pipe(delay(800));
  }
}
```

#### person.ts

```typescript
export interface Person {
  name: string;
}
```

#### search-results.ts

```typescript
import { Person } from './person';

export interface LookupAsyncDemoSearchResults {
  hasMore: boolean;
  people: Person[];
  totalCount: number;
}
```

### Lookup in multiple select mode

#### example.component.ts (primary file)

```typescript
import { JsonPipe } from '@angular/common';
import { Component, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { AbstractControl, FormControl, FormGroup, ReactiveFormsModule, ValidationErrors } from '@angular/forms';
import { SkyButton, SkyFormErrorModule, SkyInputBoxModule } from '@skyux/forms';
import { SkyWaitService } from '@skyux/indicators';
import {
  SkyAutocompleteSearchAsyncArgs,
  SkyLookupAddClickEventArgs,
  SkyLookupModule,
  SkyLookupShowMoreConfig,
} from '@skyux/lookup';

import { map } from 'rxjs/operators';

import { DemoService } from './example.service';
import { Person } from './person';

/**
 * @title Lookup in multiple select mode
 */
@Component({
  selector: 'app-lookup-multi-select-example',
  templateUrl: './example.component.html',
  imports: [JsonPipe, ReactiveFormsModule, SkyButton, SkyFormErrorModule, SkyInputBoxModule, SkyLookupModule],
})
export class LookupMultiSelectExampleComponent {
  readonly #svc = inject(DemoService);
  readonly #waitSvc = inject(SkyWaitService);

  protected readonly favoritesForm = new FormGroup({
    favoriteNames: new FormControl<Person[]>([{ name: 'Shirley' }], {
      validators: [
        (control: AbstractControl<Person[] | null>): ValidationErrors => {
          if (control.value?.some((person) => /e/i.exec(person.name) === null)) {
            return { letterE: true };
          }

          return {};
        },
      ],
    }),
  });

  protected readonly showMoreConfig: SkyLookupShowMoreConfig = {
    nativePickerConfig: {
      selectionDescriptor: 'names',
    },
  };

  constructor() {
    // If you need to execute some logic after the lookup values change,
    // subscribe to Angular's built-in value changes observable.
    this.favoritesForm.valueChanges.pipe(takeUntilDestroyed()).subscribe((changes) => {
      console.log('Lookup value changes:', changes);
    });
  }

  protected onSubmit(): void {
    alert('Form submitted with: ' + JSON.stringify(this.favoritesForm.value));
  }

  protected searchAsync(args: SkyAutocompleteSearchAsyncArgs): void {
    // In a real-world application the search service might return an Observable
    // created by calling HttpClient.get(). Assigning that Observable to the result
    // allows the lookup component to cancel the web request if it does not complete
    // before the user searches again.
    args.result = this.#svc.search(args.searchText).pipe(
      map((result) => ({
        hasMore: result.hasMore,
        items: result.people,
        totalCount: result.totalCount,
      })),
    );
  }

  protected addClick(args: SkyLookupAddClickEventArgs): void {
    const person: Person = {
      name: 'Newman',
    };

    this.#waitSvc.blockingWrap(this.#svc.addPerson(person)).subscribe(() => {
      args.itemAdded({
        item: person,
      });
    });
  }
}
```

#### example.component.html

```html
<form class="sky-theme-padding-inset-balanced-m" novalidate [formGroup]="favoritesForm" (ngSubmit)="onSubmit()">
  <sky-input-box
    data-sky-id="favorite-names-field"
    helpPopoverContent="A name can be selected from the list or added as a new name."
    hintText="Choose a name from the list or add a new name."
    labelText="Favorite name(s)"
    stacked
  >
    <sky-lookup
      formControlName="favoriteNames"
      idProperty="name"
      [enableShowMore]="true"
      [showAddButton]="true"
      [showMoreConfig]="showMoreConfig"
      (searchAsync)="searchAsync($event)"
      (addClick)="addClick($event)"
    />
    @if (favoritesForm.controls.favoriteNames.errors?.['letterE']) {
    <sky-form-error errorName="letterE" errorText="Please only choose names that contain the letter E" />
    }
  </sky-input-box>
  <div
    class="sky-theme-border-container-default sky-theme-border-radius-s sky-theme-padding-inset-balanced-m sky-theme-margin-bottom-l"
  >
    <strong>Form model:</strong>
    <pre>{{ favoritesForm.value | json }}</pre>
  </div>
  <sky-button buttonType="submit" labelText="Submit" />
</form>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { SkyInputBoxHarness } from '@skyux/forms/testing';
import { SkyLookupHarness } from '@skyux/lookup/testing';

import { of } from 'rxjs';

import { LookupMultiSelectExampleComponent } from './example.component';
import { DemoService } from './example.service';

describe('Lookup multi-select example', () => {
  let mockSvc!: jasmine.SpyObj<DemoService>;

  async function setupTest(): Promise<{
    lookupHarness: SkyLookupHarness;
  }> {
    const fixture = TestBed.createComponent(LookupMultiSelectExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const lookupHarness = await (
      await loader.getHarness(SkyInputBoxHarness.with({ dataSkyId: 'favorite-names-field' }))
    ).queryHarness(SkyLookupHarness);

    return { lookupHarness };
  }

  beforeEach(() => {
    // Create a mock search service. In a real-world application, the search
    // service would make a web request which should be avoided in unit tests.
    mockSvc = jasmine.createSpyObj<DemoService>('DemoService', ['search']);

    TestBed.configureTestingModule({
      imports: [LookupMultiSelectExampleComponent],
      providers: [
        {
          provide: DemoService,
          useValue: mockSvc,
        },
      ],
    });
  });

  it('should set the expected initial value', async () => {
    const { lookupHarness } = await setupTest();

    await expectAsync(lookupHarness.getSelectionsText()).toBeResolvedTo(['Shirley']);
  });

  it('should update the form control when a favorite name is selected', async () => {
    const { lookupHarness } = await setupTest();

    mockSvc.search.and.callFake((searchText) =>
      of({
        hasMore: false,
        people:
          searchText === 'b'
            ? [
                {
                  name: 'Bernard',
                },
              ]
            : [],
        totalCount: 1,
      }),
    );

    await (await lookupHarness.getControl()).setValue('b');
    await lookupHarness.selectSearchResult({
      text: 'Bernard',
    });

    await expectAsync(lookupHarness.getSelectionsText()).toBeResolvedTo(['Shirley', 'Bernard']);
  });

  it('should respect the selection descriptor', async () => {
    const { lookupHarness } = await setupTest();

    mockSvc.search.and.callFake(() =>
      of({
        hasMore: false,
        people: [
          {
            id: '21',
            name: 'Bernard',
          },
        ],
        totalCount: 1,
      }),
    );

    await lookupHarness.clickShowMoreButton();

    const picker = await lookupHarness.getShowMorePicker();

    await expectAsync(picker.getSearchAriaLabel()).toBeResolvedTo('Search names');
    await expectAsync(picker.getSaveButtonAriaLabel()).toBeResolvedTo('Select names');
  });
});
```

#### example.service.ts

```typescript
import { Injectable } from '@angular/core';

import { Observable, of } from 'rxjs';
import { delay } from 'rxjs/operators';

import { Person } from './person';
import { LookupAsyncDemoSearchResults } from './search-results';

const people: Person[] = [
  { name: 'Abed' },
  { name: 'Alex' },
  { name: 'Ben' },
  { name: 'Britta' },
  { name: 'Buzz' },
  { name: 'Craig' },
  { name: 'Elroy' },
  { name: 'Garrett' },
  { name: 'Ian' },
  { name: 'Jeff' },
  { name: 'Leonard' },
  { name: 'Neil' },
  { name: 'Pierce' },
  { name: 'Preston' },
  { name: 'Rachel' },
  { name: 'Shirley' },
  { name: 'Todd' },
  { name: 'Troy' },
  { name: 'Vaughn' },
  { name: 'Vicki' },
];

@Injectable({
  providedIn: 'root',
})
export class DemoService {
  public search(searchText: string): Observable<LookupAsyncDemoSearchResults> {
    // Simulate a network call with latency. A real-world application might
    // use Angular's HttpClient to create an Observable from a call to a
    // web service.
    searchText = searchText.toUpperCase();

    const matchingPeople = people.filter((person) => person.name.toUpperCase().includes(searchText));

    return of({
      hasMore: false,
      people: matchingPeople,
      totalCount: matchingPeople.length,
    }).pipe(delay(800));
  }

  public addPerson(person: Person): Observable<number> {
    // Simulate adding a person with a network call.
    if (!people.some((item) => item.name === person.name)) {
      people.unshift(person);
    }

    return of(1).pipe(delay(800));
  }
}
```

#### person.ts

```typescript
export interface Person {
  name: string;
}
```

#### search-results.ts

```typescript
import { Person } from './person';

export interface LookupAsyncDemoSearchResults {
  hasMore: boolean;
  people: Person[];
  totalCount: number;
}
```

### Lookup with custom search results template

#### example.component.ts (primary file)

```typescript
import { JsonPipe } from '@angular/common';
import { Component, TemplateRef, computed, inject, viewChild } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { FormControl, FormGroup, ReactiveFormsModule } from '@angular/forms';
import { SkyButton, SkyInputBoxModule } from '@skyux/forms';
import { SkyWaitService } from '@skyux/indicators';
import {
  SkyAutocompleteSearchAsyncArgs,
  SkyLookupAddClickEventArgs,
  SkyLookupModule,
  SkyLookupShowMoreConfig,
} from '@skyux/lookup';

import { map } from 'rxjs/operators';

import { DemoService } from './example.service';
import { Person } from './person';

/**
 * @title Lookup with custom search results template
 */
@Component({
  selector: 'app-lookup-result-templates-example',
  templateUrl: './example.component.html',
  imports: [JsonPipe, ReactiveFormsModule, SkyButton, SkyInputBoxModule, SkyLookupModule],
})
export class LookupResultTemplatesExampleComponent {
  readonly #svc = inject(DemoService);
  readonly #waitSvc = inject(SkyWaitService);

  protected readonly favoritesForm = new FormGroup({
    favoriteNames: new FormControl<Person[]>([
      {
        name: 'Shirley',
        formal: 'Ms. Bennett',
      },
    ]),
  });

  protected readonly modalItemTemplate = viewChild.required<TemplateRef<unknown>>('modalItemTemplate');

  protected readonly showMoreConfig = computed<SkyLookupShowMoreConfig>(() => ({
    nativePickerConfig: {
      itemTemplate: this.modalItemTemplate(),
      selectionDescriptor: 'names',
    },
  }));

  constructor() {
    // If you need to execute some logic after the lookup values change,
    // subscribe to Angular's built-in value changes observable.
    this.favoritesForm.valueChanges.pipe(takeUntilDestroyed()).subscribe((changes) => {
      console.log('Lookup value changes:', changes);
    });
  }

  protected searchAsync(args: SkyAutocompleteSearchAsyncArgs): void {
    // In a real-world application the search service might return an Observable
    // created by calling HttpClient.get(). Assigning that Observable to the result
    // allows the lookup component to cancel the web request if it does not complete
    // before the user searches again.
    args.result = this.#svc.search(args.searchText).pipe(
      map((result) => ({
        hasMore: result.hasMore,
        items: result.people,
        totalCount: result.totalCount,
      })),
    );
  }

  protected addClick(args: SkyLookupAddClickEventArgs): void {
    const person: Person = {
      name: 'Newman',
      formal: 'Mr. Parker',
    };

    this.#waitSvc.blockingWrap(this.#svc.addPerson(person)).subscribe(() => {
      args.itemAdded({
        item: person,
      });
    });
  }

  protected onSubmit(): void {
    alert('Form submitted with: ' + JSON.stringify(this.favoritesForm.value));
  }
}
```

#### example.component.html

```html
<form class="lookup-example-form" novalidate [formGroup]="favoritesForm" (ngSubmit)="onSubmit()">
  <sky-input-box
    data-sky-id="favorite-names-field"
    helpPopoverContent="A name can be selected from the list or added as a new name."
    hintText="Choose a name from the list or add a new name."
    labelText="Favorite names"
    stacked
  >
    <sky-lookup
      formControlName="favoriteNames"
      idProperty="name"
      [enableShowMore]="true"
      [searchResultTemplate]="dropdownItemTemplate"
      [showAddButton]="true"
      [showMoreConfig]="showMoreConfig()"
      (addClick)="addClick($event)"
      (searchAsync)="searchAsync($event)"
    />
  </sky-input-box>
  <div
    class="sky-theme-border-container-default sky-theme-border-radius-s sky-theme-padding-inset-balanced-m sky-theme-margin-bottom-l"
  >
    <strong>Form model:</strong>
    <pre>{{ favoritesForm.value | json }}</pre>
  </div>
  <sky-button buttonType="submit" labelText="Submit" />
</form>

<ng-template #dropdownItemTemplate let-item="item">
  <span class="lookup-example-template-item">
    <strong class="lookup-example-template-name">{{ item.name }}</strong><br />
    <span class="lookup-example-template-formal-name"> {{ item.formal }} </span>
  </span>
</ng-template>
<ng-template #modalItemTemplate let-item="item">
  <span class="lookup-example-template-item">
    <span class="lookup-example-template-name">{{ item.name }}</span><br />
    <i class="lookup-example-template-formal-name">{{ item.formal }}</i>
  </span>
</ng-template>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { SkyInputBoxHarness } from '@skyux/forms/testing';
import { SkyLookupHarness } from '@skyux/lookup/testing';

import { of } from 'rxjs';

import { LookupResultTemplatesExampleComponent } from './example.component';
import { DemoService } from './example.service';
import { ItemHarness } from './item-harness';

describe('Lookup result templates example', () => {
  let mockSvc!: jasmine.SpyObj<DemoService>;

  async function setupTest(): Promise<{
    lookupHarness: SkyLookupHarness;
  }> {
    const fixture = TestBed.createComponent(LookupResultTemplatesExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const lookupHarness = await (
      await loader.getHarness(SkyInputBoxHarness.with({ dataSkyId: 'favorite-names-field' }))
    ).queryHarness(SkyLookupHarness);

    return { lookupHarness };
  }

  beforeEach(() => {
    // Create a mock search service. In a real-world application, the search
    // service would make a web request which should be avoided in unit tests.
    mockSvc = jasmine.createSpyObj<DemoService>('DemoService', ['search']);

    TestBed.configureTestingModule({
      imports: [LookupResultTemplatesExampleComponent],
      providers: [
        {
          provide: DemoService,
          useValue: mockSvc,
        },
      ],
    });
  });

  it('should set the expected initial value', async () => {
    const { lookupHarness } = await setupTest();

    await expectAsync(lookupHarness.getSelectionsText()).toBeResolvedTo(['Shirley']);
  });

  it('should use the expected dropdown item template', async () => {
    const { lookupHarness } = await setupTest();

    mockSvc.search.and.callFake(() =>
      of({
        hasMore: false,
        people: [
          {
            name: 'Abed',
            formal: 'Mr. Nadir',
          },
        ],
        totalCount: 1,
      }),
    );

    await (await lookupHarness.getControl()).setValue('be');

    const results = await lookupHarness.getSearchResults();
    const templateItemHarness = results && (await results[0].queryHarness(ItemHarness));

    await expectAsync(templateItemHarness.getName()).toBeResolvedTo('Abed');
    await expectAsync(templateItemHarness.getFormalName()).toBeResolvedTo('Mr. Nadir');
  });

  it('should use the expected modal item template', async () => {
    const { lookupHarness } = await setupTest();

    mockSvc.search.and.callFake(() =>
      of({
        hasMore: false,
        people: [
          {
            name: 'Abed',
            formal: 'Mr. Nadir',
          },
        ],
        totalCount: 1,
      }),
    );

    await lookupHarness.clickShowMoreButton();

    const pickerHarness = await lookupHarness.getShowMorePicker();
    await pickerHarness.enterSearchText('be');

    const results = await pickerHarness.getSearchResults();
    const templateItemHarness = results && (await results[0].queryHarness(ItemHarness));

    await expectAsync(templateItemHarness.getName()).toBeResolvedTo('Abed');
    await expectAsync(templateItemHarness.getFormalName()).toBeResolvedTo('Mr. Nadir');
  });

  it('should update the form control when a favorite name is selected', async () => {
    const { lookupHarness } = await setupTest();

    mockSvc.search.and.callFake(() =>
      of({
        hasMore: false,
        people: [
          {
            name: 'Abed',
            formal: 'Mr. Nadir',
          },
        ],
        totalCount: 1,
      }),
    );

    await (await lookupHarness.getControl()).setValue('be');

    const allResultHarnesses = await lookupHarness.getSearchResults();
    const firstResultHarness = allResultHarnesses[0];
    await firstResultHarness.select();

    await expectAsync(lookupHarness.getSelectionsText()).toBeResolvedTo(['Shirley', 'Abed']);
  });

  it('should respect the selection descriptor', async () => {
    const { lookupHarness } = await setupTest();

    mockSvc.search.and.callFake(() =>
      of({
        hasMore: false,
        people: [
          {
            name: 'Abed',
            formal: 'Mr. Nadir',
          },
        ],
        totalCount: 1,
      }),
    );

    await lookupHarness.clickShowMoreButton();

    const picker = await lookupHarness.getShowMorePicker();

    await expectAsync(picker.getSearchAriaLabel()).toBeResolvedTo('Search names');
    await expectAsync(picker.getSaveButtonAriaLabel()).toBeResolvedTo('Select names');
  });
});
```

#### example.service.ts

```typescript
import { Injectable } from '@angular/core';

import { Observable, of } from 'rxjs';
import { delay } from 'rxjs/operators';

import { Person } from './person';
import { LookupAsyncDemoSearchResults } from './search-results';

const people: Person[] = [
  {
    name: 'Abed',
    formal: 'Mr. Nadir',
  },
  {
    name: 'Alex',
    formal: 'Mr. Osbourne',
  },
  {
    name: 'Ben',
    formal: 'Mr. Chang',
  },
  {
    name: 'Britta',
    formal: 'Ms. Perry',
  },
  {
    name: 'Buzz',
    formal: 'Mr. Hickey',
  },
  {
    name: 'Craig',
    formal: 'Mr. Pelton',
  },
  {
    name: 'Elroy',
    formal: 'Mr. Patashnik',
  },
  {
    name: 'Garrett',
    formal: 'Mr. Lambert',
  },
  {
    name: 'Ian',
    formal: 'Mr. Duncan',
  },
  {
    name: 'Jeff',
    formal: 'Mr. Winger',
  },
  {
    name: 'Leonard',
    formal: 'Mr. Rodriguez',
  },
  {
    name: 'Neil',
    formal: 'Mr. Neil',
  },
  {
    name: 'Pierce',
    formal: 'Mr. Hawthorne',
  },
  {
    name: 'Preston',
    formal: 'Mr. Koogler',
  },
  {
    name: 'Rachel',
    formal: 'Ms. Rachel',
  },
  {
    name: 'Shirley',
    formal: 'Ms. Bennett',
  },
  {
    name: 'Todd',
    formal: 'Mr. Jacobson',
  },
  {
    name: 'Troy',
    formal: 'Mr. Barnes',
  },
  {
    name: 'Vaughn',
    formal: 'Mr. Miller',
  },
  {
    name: 'Vicki',
    formal: 'Ms. Jenkins',
  },
];

@Injectable({
  providedIn: 'root',
})
export class DemoService {
  public search(searchText: string): Observable<LookupAsyncDemoSearchResults> {
    // Simulate a network call with latency. A real-world application might
    // use Angular's HttpClient to create an Observable from a call to a
    // web service.
    searchText = searchText.toUpperCase();

    const matchingPeople = people.filter((person) => person.name.toUpperCase().includes(searchText));

    return of({
      hasMore: false,
      people: matchingPeople,
      totalCount: matchingPeople.length,
    }).pipe(delay(800));
  }

  public addPerson(person: Person): Observable<number> {
    // Simulate adding a person with a network call.
    if (!people.some((item) => item.name === person.name)) {
      people.unshift(person);
    }

    return of(1).pipe(delay(800));
  }
}
```

#### item-harness.ts

```typescript
import { ComponentHarness } from '@angular/cdk/testing';

/**
 * Harness for interacting with a lookup component in tests.
 * @internal
 */
export class ItemHarness extends ComponentHarness {
  /**
   * @internal
   */
  public static hostSelector = '.lookup-example-template-item';

  #getName = this.locatorFor('.lookup-example-template-name');
  #getFormalName = this.locatorFor('.lookup-example-template-formal-name');

  public async getName(): Promise<string> {
    return await (await this.#getName()).text();
  }

  public async getFormalName(): Promise<string> {
    return await (await this.#getFormalName()).text();
  }
}
```

#### person.ts

```typescript
export interface Person {
  name: string;
  formal?: string;
}
```

#### search-results.ts

```typescript
import { Person } from './person';

export interface LookupAsyncDemoSearchResults {
  hasMore: boolean;
  people: Person[];
  totalCount: number;
}
```

### Lookup with a custom picker

#### example.component.ts (primary file)

```typescript
import { JsonPipe } from '@angular/common';
import { Component, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { FormControl, FormGroup, ReactiveFormsModule } from '@angular/forms';
import { SkyButton, SkyInputBoxModule } from '@skyux/forms';
import { SkyWaitService } from '@skyux/indicators';
import {
  SkyAutocompleteSearchAsyncArgs,
  SkyLookupAddClickEventArgs,
  SkyLookupModule,
  SkyLookupShowMoreConfig,
  SkyLookupShowMoreCustomPickerContext,
} from '@skyux/lookup';
import { SkyModalService } from '@skyux/modals';

import { map } from 'rxjs/operators';

import { DemoService } from './example.service';
import { Person } from './person';
import { PickerModalComponent } from './picker-modal.component';

/**
 * @title Lookup with a custom picker
 */
@Component({
  selector: 'app-lookup-custom-picker-example',
  templateUrl: './example.component.html',
  imports: [JsonPipe, ReactiveFormsModule, SkyButton, SkyInputBoxModule, SkyLookupModule],
})
export class LookupCustomPickerExampleComponent {
  readonly #modalSvc = inject(SkyModalService);
  readonly #svc = inject(DemoService);
  readonly #waitSvc = inject(SkyWaitService);

  protected readonly favoritesForm = new FormGroup({
    favoriteNames: new FormControl<Person[]>([
      {
        name: 'Shirley',
        formal: 'Ms. Bennett',
      },
    ]),
  });

  protected readonly showMoreConfig: SkyLookupShowMoreConfig = {
    customPicker: {
      open: (context): void => {
        const instance = this.#modalSvc.open(PickerModalComponent, {
          providers: [
            {
              provide: SkyLookupShowMoreCustomPickerContext,
              useValue: context,
            },
          ],
          size: 'large',
        });

        instance.closed.subscribe((closeArgs) => {
          if (closeArgs.reason === 'save') {
            this.favoritesForm.controls.favoriteNames.setValue(closeArgs.data as Person[]);
          }
        });
      },
    },
  };

  constructor() {
    // If you need to execute some logic after the lookup values change,
    // subscribe to Angular's built-in value changes observable.
    this.favoritesForm.valueChanges.pipe(takeUntilDestroyed()).subscribe((changes) => {
      console.log('Lookup value changes:', changes);
    });
  }

  protected searchAsync(args: SkyAutocompleteSearchAsyncArgs): void {
    // In a real-world application the search service might return an Observable
    // created by calling HttpClient.get(). Assigning that Observable to the result
    // allows the lookup component to cancel the web request if it does not complete
    // before the user searches again.
    args.result = this.#svc.search(args.searchText).pipe(
      map((result) => ({
        hasMore: result.hasMore,
        items: result.people,
        totalCount: result.totalCount,
      })),
    );
  }

  protected addClick(args: SkyLookupAddClickEventArgs): void {
    const person: Person = {
      name: 'Newman',
      formal: 'Mr. Parker',
    };

    this.#waitSvc.blockingWrap(this.#svc.addPerson(person)).subscribe(() => {
      args.itemAdded({
        item: person,
      });
    });
  }

  protected onSubmit(): void {
    alert('Form submitted with: ' + JSON.stringify(this.favoritesForm.value));
  }
}
```

#### example.component.html

```html
<form class="sky-theme-padding-inset-balanced-m" novalidate [formGroup]="favoritesForm" (ngSubmit)="onSubmit()">
  <sky-input-box
    data-sky-id="favorite-names-field"
    helpPopoverContent="A name can be selected from the list or added as a new name."
    hintText="Choose a name from the list or add a new name."
    labelText="Favorite names"
    stacked
  >
    <sky-lookup
      formControlName="favoriteNames"
      idProperty="name"
      [enableShowMore]="true"
      [showAddButton]="true"
      [showMoreConfig]="showMoreConfig"
      (searchAsync)="searchAsync($event)"
      (addClick)="addClick($event)"
    />
  </sky-input-box>
  <div
    class="sky-theme-border-container-default sky-theme-border-radius-s sky-theme-padding-inset-balanced-m sky-theme-margin-bottom-l"
  >
    <strong>Form model:</strong>
    <pre>{{ favoritesForm.value | json }}</pre>
  </div>
  <sky-button buttonType="submit" labelText="Submit" />
</form>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyInputBoxHarness } from '@skyux/forms/testing';
import { SkyLookupHarness } from '@skyux/lookup/testing';

import { delay, of } from 'rxjs';

import { LookupCustomPickerExampleComponent } from './example.component';
import { DemoService } from './example.service';
import { Person } from './person';
import { PickerHarness } from './picker-harness';

const people: Person[] = [
  {
    name: 'Abed',
    formal: 'Mr. Nadir',
  },
  {
    name: 'Alex',
    formal: 'Mr. Osbourne',
  },
  {
    name: 'Ben',
    formal: 'Mr. Chang',
  },
  {
    name: 'Britta',
    formal: 'Ms. Perry',
  },
  {
    name: 'Buzz',
    formal: 'Mr. Hickey',
  },
  {
    name: 'Craig',
    formal: 'Mr. Pelton',
  },
  {
    name: 'Elroy',
    formal: 'Mr. Patashnik',
  },
  {
    name: 'Garrett',
    formal: 'Mr. Lambert',
  },
  {
    name: 'Ian',
    formal: 'Mr. Duncan',
  },
  {
    name: 'Jeff',
    formal: 'Mr. Winger',
  },
  {
    name: 'Leonard',
    formal: 'Mr. Rodriguez',
  },
  {
    name: 'Neil',
    formal: 'Mr. Neil',
  },
  {
    name: 'Pierce',
    formal: 'Mr. Hawthorne',
  },
  {
    name: 'Preston',
    formal: 'Mr. Koogler',
  },
  {
    name: 'Rachel',
    formal: 'Ms. Rachel',
  },
  {
    name: 'Shirley',
    formal: 'Ms. Bennett',
  },
  {
    name: 'Todd',
    formal: 'Mr. Jacobson',
  },
  {
    name: 'Troy',
    formal: 'Mr. Barnes',
  },
  {
    name: 'Vaughn',
    formal: 'Mr. Miller',
  },
  {
    name: 'Vicki',
    formal: 'Ms. Jenkins',
  },
];

describe('Lookup custom picker example', () => {
  let mockSvc!: jasmine.SpyObj<DemoService>;

  async function setupTest(): Promise<{
    lookupHarness: SkyLookupHarness;
    fixture: ComponentFixture<LookupCustomPickerExampleComponent>;
  }> {
    const fixture = TestBed.createComponent(LookupCustomPickerExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const lookupHarness = await (
      await loader.getHarness(SkyInputBoxHarness.with({ dataSkyId: 'favorite-names-field' }))
    ).queryHarness(SkyLookupHarness);

    return { lookupHarness, fixture };
  }

  beforeEach(() => {
    // Create a mock search service. In a real-world application, the search
    // service would make a web request which should be avoided in unit tests.
    mockSvc = jasmine.createSpyObj<DemoService>('DemoService', ['search']);

    TestBed.configureTestingModule({
      imports: [LookupCustomPickerExampleComponent],
      providers: [
        {
          provide: DemoService,
          useValue: mockSvc,
        },
      ],
    });
  });

  it('should set the expected initial value', async () => {
    const { lookupHarness } = await setupTest();

    await expectAsync(lookupHarness.getSelectionsText()).toBeResolvedTo(['Shirley']);
  });

  it('should update the form control when a favorite name is selected', async () => {
    const { lookupHarness } = await setupTest();

    mockSvc.search.and.callFake(() =>
      of({
        hasMore: false,
        people: [
          {
            name: 'Abed',
            formal: 'Mr. Nadir',
          },
        ],
        totalCount: 1,
      }),
    );

    await (await lookupHarness.getControl()).setValue('Be');

    const allResultHarnesses = await lookupHarness.getSearchResults();
    const firstResultHarness = allResultHarnesses[0];

    if (firstResultHarness) {
      await firstResultHarness.select();
    }

    await expectAsync(lookupHarness.getSelectionsText()).toBeResolvedTo(['Shirley', 'Abed']);
  });

  it('should use a custom picker', async () => {
    const { lookupHarness, fixture } = await setupTest();

    // Respond asynchronously, like a web request.
    mockSvc.search.and.callFake(() =>
      of({
        hasMore: false,
        people: people,
        totalCount: 20,
      }).pipe(delay(10)),
    );

    // Show the custom picker.
    await lookupHarness.clickShowMoreButton();

    // Use the custom picker harness to validate that selecting/deselecting items
    // updates the lookup form field.
    const loader = TestbedHarnessEnvironment.documentRootLoader(fixture);
    const customPickerHarness = await loader.getHarness(PickerHarness);

    await customPickerHarness.checkItemAt(2); // Ben (Mr. Chang)
    await customPickerHarness.checkItemAt(7); // Garret (Mr. Lambert)
    await customPickerHarness.uncheckItemAt(15); // Shirley (Ms. Bennett)

    await customPickerHarness.save();

    await expectAsync(lookupHarness.getSelectionsText()).toBeResolvedTo(['Ben', 'Garrett']);
  });
});
```

#### example.service.ts

```typescript
import { Injectable } from '@angular/core';

import { Observable, of } from 'rxjs';
import { delay } from 'rxjs/operators';

import { Person } from './person';
import { LookupAsyncDemoSearchResults } from './search-results';

const people: Person[] = [
  {
    name: 'Abed',
    formal: 'Mr. Nadir',
  },
  {
    name: 'Alex',
    formal: 'Mr. Osbourne',
  },
  {
    name: 'Ben',
    formal: 'Mr. Chang',
  },
  {
    name: 'Britta',
    formal: 'Ms. Perry',
  },
  {
    name: 'Buzz',
    formal: 'Mr. Hickey',
  },
  {
    name: 'Craig',
    formal: 'Mr. Pelton',
  },
  {
    name: 'Elroy',
    formal: 'Mr. Patashnik',
  },
  {
    name: 'Garrett',
    formal: 'Mr. Lambert',
  },
  {
    name: 'Ian',
    formal: 'Mr. Duncan',
  },
  {
    name: 'Jeff',
    formal: 'Mr. Winger',
  },
  {
    name: 'Leonard',
    formal: 'Mr. Rodriguez',
  },
  {
    name: 'Neil',
    formal: 'Mr. Neil',
  },
  {
    name: 'Pierce',
    formal: 'Mr. Hawthorne',
  },
  {
    name: 'Preston',
    formal: 'Mr. Koogler',
  },
  {
    name: 'Rachel',
    formal: 'Ms. Rachel',
  },
  {
    name: 'Shirley',
    formal: 'Ms. Bennett',
  },
  {
    name: 'Todd',
    formal: 'Mr. Jacobson',
  },
  {
    name: 'Troy',
    formal: 'Mr. Barnes',
  },
  {
    name: 'Vaughn',
    formal: 'Mr. Miller',
  },
  {
    name: 'Vicki',
    formal: 'Ms. Jenkins',
  },
];

@Injectable({
  providedIn: 'root',
})
export class DemoService {
  public search(searchText: string): Observable<LookupAsyncDemoSearchResults> {
    // Simulate a network call with latency. A real-world application might
    // use Angular's HttpClient to create an Observable from a call to a
    // web service.
    searchText = searchText.toUpperCase();

    const matchingPeople = people.filter((person) => person.name.toUpperCase().includes(searchText));

    return of({
      hasMore: false,
      people: matchingPeople,
      totalCount: matchingPeople.length,
    }).pipe(delay(800));
  }

  public addPerson(person: Person): Observable<number> {
    // Simulate adding a person with a network call.
    if (!people.some((item) => item.name === person.name)) {
      people.unshift(person);
    }

    return of(1).pipe(delay(800));
  }
}
```

#### person.ts

```typescript
export interface Person {
  name: string;
  formal?: string;
}
```

#### picker-harness.ts

```typescript
import { ComponentHarness } from '@angular/cdk/testing';
import { SkyButtonHarness, SkyCheckboxHarness } from '@skyux/forms/testing';

export class PickerHarness extends ComponentHarness {
  /**
   * @internal
   */
  public static hostSelector = '.lookup-custom-picker-modal';

  #getCheckboxes = this.locatorForAll(SkyCheckboxHarness);
  #getSaveButton = this.locatorFor(SkyButtonHarness.with({ dataSkyId: 'custom-picker-save-button' }));

  public async checkItemAt(index: number): Promise<void> {
    await (await this.#getCheckboxes())[index].check();
  }

  public async uncheckItemAt(index: number): Promise<void> {
    await (await this.#getCheckboxes())[index].uncheck();
  }

  public async save(): Promise<void> {
    await (await this.#getSaveButton()).click();
  }
}
```

#### picker-modal.component.html

```html
<sky-modal class="lookup-custom-picker-modal" headingText="Names">
  <sky-modal-content>
    @if (peopleForm(); as peopleForm) {
    <form [formGroup]="peopleForm">
      <sky-selection-box-grid>
        @for (person of people(); track person.name; let i = $index) {
        <sky-selection-box [control]="checkbox">
          <sky-icon iconName="person" />
          <sky-selection-box-header> {{ person.name }} </sky-selection-box-header>
          <sky-selection-box-description> {{ person.formal }} </sky-selection-box-description>
          <sky-checkbox
            #checkbox
            labelHidden
            [formControl]="peopleForm.controls.people.at(i)"
            [labelText]="person.name"
          />
        </sky-selection-box>
        }
      </sky-selection-box-grid>
    </form>
    } @else {
    <div class="wait-container">
      <sky-wait [isWaiting]="true" />
    </div>
    }
  </sky-modal-content>
  <sky-modal-footer>
    <sky-button buttonStyle="primary" data-sky-id="custom-picker-save-button" labelText="Save" (buttonClick)="save()" />
  </sky-modal-footer>
</sky-modal>
```

#### picker-modal.component.scss

```css
.wait-container {
  height: 100px;
}
```

#### picker-modal.component.ts

```typescript
import { Component, computed, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { FormArray, FormControl, FormGroup, ReactiveFormsModule } from '@angular/forms';
import { SkyButton, SkyCheckboxModule, SkySelectionBoxModule } from '@skyux/forms';
import { SkyIconModule } from '@skyux/icon';
import { SkyWaitModule } from '@skyux/indicators';
import { SkyLookupShowMoreCustomPickerContext } from '@skyux/lookup';
import { SkyModalInstance, SkyModalModule } from '@skyux/modals';

import { map } from 'rxjs/operators';

import { DemoService } from './example.service';
import { Person } from './person';

@Component({
  selector: 'app-picker-modal',
  templateUrl: './picker-modal.component.html',
  styleUrls: ['./picker-modal.component.scss'],
  imports: [
    ReactiveFormsModule,
    SkyButton,
    SkyCheckboxModule,
    SkyIconModule,
    SkyModalModule,
    SkySelectionBoxModule,
    SkyWaitModule,
  ],
})
export class PickerModalComponent {
  protected readonly context = inject(SkyLookupShowMoreCustomPickerContext);
  readonly #modalInstance = inject(SkyModalInstance);
  readonly #svc = inject(DemoService);

  // This list of people will be rendered as selection boxes.
  protected readonly people = toSignal(this.#svc.search('').pipe(map((results) => results.people)));

  // Create a control for each selection box once the people are loaded.
  protected readonly peopleForm = computed(() => {
    const people = this.people();

    if (!people) {
      return undefined;
    }

    return new FormGroup({
      people: new FormArray(
        people.map(
          (item: Person) =>
            new FormControl(
              (this.context.initialValue as Person[]).some((initialItem) => initialItem.name === item.name),
              { nonNullable: true },
            ),
        ),
      ),
    });
  });

  protected save(): void {
    // Return a list of selected people to the lookup component.
    const selectedPeople = (this.people() ?? []).filter((_, index) => this.peopleForm()?.value.people?.[index]);

    this.#modalInstance.save(selectedPeople);
  }
}
```

#### search-results.ts

```typescript
import { Person } from './person';

export interface LookupAsyncDemoSearchResults {
  hasMore: boolean;
  people: Person[];
  totalCount: number;
}
```

### Lookup with add item button

#### example.component.ts (primary file)

```typescript
import { JsonPipe } from '@angular/common';
import { Component, DestroyRef, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { FormControl, FormGroup, ReactiveFormsModule } from '@angular/forms';
import { SkyIdModule } from '@skyux/core';
import { SkyButton, SkyInputBoxModule } from '@skyux/forms';
import { SkyWaitService } from '@skyux/indicators';
import {
  SkyAutocompleteSearchAsyncArgs,
  SkyLookupAddClickEventArgs,
  SkyLookupModule,
  SkyLookupShowMoreConfig,
} from '@skyux/lookup';
import { SkyModalService } from '@skyux/modals';

import { map } from 'rxjs/operators';

import { AddItemModalComponent } from './add-item-modal.component';
import { DemoService } from './example.service';
import { Person } from './person';

/**
 * @title Lookup with add item button
 */
@Component({
  selector: 'app-lookup-add-item-example',
  templateUrl: './example.component.html',
  imports: [JsonPipe, ReactiveFormsModule, SkyButton, SkyIdModule, SkyInputBoxModule, SkyLookupModule],
})
export class LookupAddItemExampleComponent {
  protected readonly favoritesForm = new FormGroup({
    favoriteNames: new FormControl<Person[]>([{ id: '16', name: 'Shirley' }]),
  });

  protected readonly showMoreConfig: SkyLookupShowMoreConfig = {
    nativePickerConfig: {
      selectionDescriptor: 'names',
    },
  };

  readonly #destroyRef = inject(DestroyRef);
  readonly #svc = inject(DemoService);
  readonly #modalSvc = inject(SkyModalService);
  readonly #waitSvc = inject(SkyWaitService);

  constructor() {
    // If you need to execute some logic after the lookup values change,
    // subscribe to Angular's built-in value changes observable.
    this.favoritesForm.valueChanges.pipe(takeUntilDestroyed()).subscribe((changes) => {
      console.log('Lookup value changes:', changes);
    });
  }

  protected onSubmit(): void {
    alert('Form submitted with: ' + JSON.stringify(this.favoritesForm.value));
  }

  protected searchAsync(args: SkyAutocompleteSearchAsyncArgs): void {
    // In a real-world application the search service might return an Observable
    // created by calling HttpClient.get(). Assigning that Observable to the result
    // allows the lookup component to cancel the web request if it does not complete
    // before the user searches again.
    args.result = this.#svc.search(args.searchText).pipe(
      map((result) => ({
        hasMore: result.hasMore,
        items: result.people,
        totalCount: result.totalCount,
      })),
    );
  }

  protected addClick(args: SkyLookupAddClickEventArgs): void {
    const modal = this.#modalSvc.open(AddItemModalComponent);

    modal.closed.pipe(takeUntilDestroyed(this.#destroyRef)).subscribe((close) => {
      if (close.reason === 'save') {
        const person = close.data as Person;

        this.#waitSvc
          .blockingWrap(this.#svc.addPerson(person))
          .pipe(takeUntilDestroyed(this.#destroyRef))
          .subscribe((data) => {
            args.itemAdded({
              item: person,
              data,
            });
          });
      }
    });
  }
}
```

#### add-item-modal.component.html

```html
<form novalidate [formGroup]="formGroup" (ngSubmit)="save()">
  <sky-modal headingText="Add Item">
    <sky-modal-content>
      <sky-input-box data-sky-id="add-item-name-field" labelText="Name" hintText="Find an individual by first name">
        <input type="text" autocapitalize="words" autocomplete="off" formControlName="name" />
      </sky-input-box>
    </sky-modal-content>
    <sky-modal-footer>
      <sky-button labelText="Cancel" (buttonClick)="close()" />
      <sky-button buttonStyle="primary" buttonType="submit" data-sky-id="add-item-button" labelText="Add" />
    </sky-modal-footer>
  </sky-modal>
</form>
```

#### add-item-modal.component.ts

```typescript
import { Component, inject } from '@angular/core';
import { FormControl, FormGroup, ReactiveFormsModule, Validators } from '@angular/forms';
import { SkyButton, SkyInputBoxModule } from '@skyux/forms';
import { SkyModalInstance, SkyModalModule } from '@skyux/modals';

let nextId = 21;

@Component({
  selector: 'app-add-item-modal',
  templateUrl: './add-item-modal.component.html',
  imports: [ReactiveFormsModule, SkyButton, SkyInputBoxModule, SkyModalModule],
})
export class AddItemModalComponent {
  protected readonly formGroup = new FormGroup({
    id: new FormControl(`${nextId++}`),
    name: new FormControl('', Validators.required),
  });

  readonly #modal = inject(SkyModalInstance);

  protected close(): void {
    this.#modal.close();
  }

  protected save(): void {
    if (this.formGroup.valid) {
      this.#modal.close(this.formGroup.value, 'save');
    } else {
      this.formGroup.markAllAsTouched();
    }
  }
}
```

#### example.component.html

```html
<form class="sky-theme-padding-inset-balanced-m" novalidate [formGroup]="favoritesForm" (ngSubmit)="onSubmit()">
  <sky-input-box
    data-sky-id="favorite-names-field"
    helpPopoverContent="A name can be selected from the list or added as a new name."
    hintText="Choose a name from the list or add a new name."
    labelText="Favorite name(s)"
    stacked
  >
    <sky-lookup
      formControlName="favoriteNames"
      idProperty="name"
      [enableShowMore]="true"
      [showAddButton]="true"
      [showMoreConfig]="showMoreConfig"
      (addClick)="addClick($event)"
      (searchAsync)="searchAsync($event)"
    />
  </sky-input-box>
  <div
    class="sky-theme-border-container-default sky-theme-border-radius-s sky-theme-padding-inset-balanced-m sky-theme-margin-bottom-l"
  >
    <strong>Form model:</strong>
    <pre>{{ favoritesForm.value | json }}</pre>
  </div>
  <sky-button buttonType="submit" labelText="Submit" />
</form>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyButtonHarness, SkyInputBoxHarness } from '@skyux/forms/testing';
import { SkyLookupHarness } from '@skyux/lookup/testing';
import { SkyModalHarness } from '@skyux/modals/testing';

import { of } from 'rxjs';

import { LookupAddItemExampleComponent } from './example.component';
import { DemoService } from './example.service';

describe('Lookup asynchronous search example', () => {
  let mockSvc!: jasmine.SpyObj<DemoService>;

  async function setupTest(): Promise<{
    lookupHarness: SkyLookupHarness;
    fixture: ComponentFixture<LookupAddItemExampleComponent>;
  }> {
    const fixture = TestBed.createComponent(LookupAddItemExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const lookupHarness = await (
      await loader.getHarness(SkyInputBoxHarness.with({ dataSkyId: 'favorite-names-field' }))
    ).queryHarness(SkyLookupHarness);

    return { lookupHarness, fixture };
  }

  beforeEach(() => {
    // Create a mock search service. In a real-world application, the search
    // service would make a web request which should be avoided in unit tests.
    mockSvc = jasmine.createSpyObj<DemoService>('DemoService', ['addPerson', 'search']);

    mockSvc.search.and.returnValue(of({ hasMore: false, people: [], totalCount: 0 }));
    mockSvc.addPerson.and.callFake((person) => of([person]));

    TestBed.configureTestingModule({
      imports: [LookupAddItemExampleComponent],
      providers: [
        {
          provide: DemoService,
          useValue: mockSvc,
        },
        provideNoopSkyAnimations(),
      ],
    });
  });

  it('should set the expected initial value', async () => {
    const { lookupHarness } = await setupTest();

    await expectAsync(lookupHarness.getSelectionsText()).toBeResolvedTo(['Shirley']);
  });

  it('should update the form control when a favorite name is selected', async () => {
    const { lookupHarness } = await setupTest();

    mockSvc.search.and.callFake((searchText) =>
      of({
        hasMore: false,
        people:
          searchText === 'b'
            ? [
                {
                  id: '21',
                  name: 'Bernard',
                },
              ]
            : [],
        totalCount: 1,
      }),
    );

    await (await lookupHarness.getControl()).setValue('b');
    await lookupHarness.selectSearchResult({
      text: 'Bernard',
    });

    await expectAsync(lookupHarness.getSelectionsText()).toBeResolvedTo(['Shirley', 'Bernard']);
  });

  it('should respect the selection descriptor', async () => {
    const { lookupHarness } = await setupTest();

    mockSvc.search.and.callFake(() =>
      of({
        hasMore: false,
        people: [
          {
            id: '21',
            name: 'Bernard',
          },
        ],
        totalCount: 1,
      }),
    );

    await lookupHarness.clickShowMoreButton();

    const picker = await lookupHarness.getShowMorePicker();

    await expectAsync(picker.getSearchAriaLabel()).toBeResolvedTo('Search names');
    await expectAsync(picker.getSaveButtonAriaLabel()).toBeResolvedTo('Select names');
  });

  describe('add item modal', () => {
    async function openAddItemModal(
      fixture: ComponentFixture<LookupAddItemExampleComponent>,
      lookupHarness: SkyLookupHarness,
    ): Promise<{
      modalHarness: SkyModalHarness;
      nameInputBoxHarness: SkyInputBoxHarness;
      addButtonHarness: SkyButtonHarness;
    }> {
      // The add button is displayed in the lookup's search results dropdown.
      await (await lookupHarness.getControl()).setValue('n');
      await lookupHarness.clickAddButton();

      const rootLoader = TestbedHarnessEnvironment.documentRootLoader(fixture);

      return {
        modalHarness: await rootLoader.getHarness(SkyModalHarness),
        nameInputBoxHarness: await rootLoader.getHarness(SkyInputBoxHarness.with({ dataSkyId: 'add-item-name-field' })),
        addButtonHarness: await rootLoader.getHarness(SkyButtonHarness.with({ dataSkyId: 'add-item-button' })),
      };
    }

    it('should add a new name to the lookup', async () => {
      const { lookupHarness, fixture } = await setupTest();
      const { modalHarness, nameInputBoxHarness, addButtonHarness } = await openAddItemModal(fixture, lookupHarness);

      await expectAsync(modalHarness.getHeadingText()).toBeResolvedTo('Add Item');

      await (await nameInputBoxHarness.querySelector('input')).sendKeys('Newman');
      await addButtonHarness.click();

      expect(mockSvc.addPerson.calls.mostRecent().args[0]).toEqual(jasmine.objectContaining({ name: 'Newman' }));
      await expectAsync(lookupHarness.getSelectionsText()).toBeResolvedTo(['Shirley', 'Newman']);
    });

    it('should require a name before adding', async () => {
      const { lookupHarness, fixture } = await setupTest();
      const { nameInputBoxHarness, addButtonHarness } = await openAddItemModal(fixture, lookupHarness);

      await addButtonHarness.click();

      await expectAsync(nameInputBoxHarness.hasRequiredError()).toBeResolvedTo(true);
      expect(mockSvc.addPerson.calls.count()).toBe(0);
    });
  });
});
```

#### example.service.ts

```typescript
import { Injectable } from '@angular/core';

import { Observable, of } from 'rxjs';
import { delay } from 'rxjs/operators';

import { Person } from './person';
import { SearchResults } from './search-results';

const people: Person[] = [
  { id: '1', name: 'Abed' },
  { id: '2', name: 'Alex' },
  { id: '3', name: 'Ben' },
  { id: '4', name: 'Britta' },
  { id: '5', name: 'Buzz' },
  { id: '6', name: 'Craig' },
  { id: '7', name: 'Elroy' },
  { id: '8', name: 'Garrett' },
  { id: '9', name: 'Ian' },
  { id: '10', name: 'Jeff' },
  { id: '11', name: 'Leonard' },
  { id: '12', name: 'Neil' },
  { id: '13', name: 'Pierce' },
  { id: '14', name: 'Preston' },
  { id: '15', name: 'Rachel' },
  { id: '16', name: 'Shirley' },
  { id: '17', name: 'Todd' },
  { id: '18', name: 'Troy' },
  { id: '19', name: 'Vaughn' },
  { id: '20', name: 'Vicki' },
];

@Injectable({
  providedIn: 'root',
})
export class DemoService {
  public search(searchText: string): Observable<SearchResults> {
    // Simulate a network call with latency. A real-world application might
    // use Angular's HttpClient to create an Observable from a call to a
    // web service.
    searchText = searchText.toUpperCase();

    const matchingPeople = people.filter((person) => person.name.toUpperCase().includes(searchText));

    return of({
      hasMore: false,
      people: matchingPeople,
      totalCount: matchingPeople.length,
    }).pipe(delay(800));
  }

  public addPerson(person: Person): Observable<Person[]> {
    // Simulate adding a person with a network call.
    if (!people.some((item) => item.name === person.name)) {
      people.unshift(person);
    }

    return of(people.slice()).pipe(delay(800));
  }
}
```

#### person.ts

```typescript
export interface Person {
  id: string;
  name: string;
}
```

#### search-results.ts

```typescript
import { Person } from './person';

export interface SearchResults {
  hasMore: boolean;
  people: Person[];
  totalCount: number;
}
```
