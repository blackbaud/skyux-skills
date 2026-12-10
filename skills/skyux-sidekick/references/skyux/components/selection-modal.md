---
Title: Selection modal
Reference: https://developer.blackbaud.com/skyux/components/selection-modal
---

# Selection modal

Selection modals let users select from a list of options. The [lookup component](./lookup.md) is preferable for most selection tasks, but selection modals are useful when users need to take immediate action on selections.

## Usage

### Use when

Use selection modals when users need to select options from a long or unpredictable list and then immediately interact with the selections. If users only need to select options, use the [lookup component](./lookup.md) instead.

Use buttons to open selection modals. After users select options, display selections in a format or pattern that supports the next interaction.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/selection-modal/selection-modal-usage-1.70e74c72.png)

Do use selection modals when users select options and then immediately interact with the selections.

### Don't use when

Don't use selection modals when users only need to select options. Instead, use [lookup fields](./lookup.md).

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/selection-modal/selection-modal-usage-3.5730deda.png)

Don't use selection modals for basic selection tasks.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/selection-modal/selection-modal-usage-4.01c4abf5.png)

Do use lookup fields for basic selection tasks.

Don't use selection modals for five or fewer options. Instead, use [checkboxes](./checkbox.md) or [radio buttons](./radio.md).

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/selection-modal/selection-modal-usage-5.d10074a1.png)

Don't use selection modals for a few options.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/radio-button/radio-button-usage-2.69522665.png)

Do use checkboxes or radio buttons for small sets of options.

Don't use selection modals when a list of options requires a format other than a simple selectable [repeater](./repeater.md). If a list requires a different format, such as a custom repeater template or a [tree view](./angular-tree.md), or if users require filters to find and select options, create a custom modal with the appropriate features.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/lookup/lookup-options-4.3c3c9a2e.png)

Do use other formats, such as custom modals with tree views, instead of selection modals when lists of options require filtering or special list formats.

## Anatomy

1

Modal

2

Search

3

Multiselect toolbar (multiselect only)

4

Unselected option

5

Selected option

6

New button (optional)

![image](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/selection-modal/selection-modal-anatomy.9928b310.png)

## Options

### Single-select and multiselect

Use single-select mode to limit users to a single option, and use multiselect mode to let them select multiple options.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/selection-modal/selection-modal-single.2bb24d37.png)

Use single-select mode when users can only select one option.

### Button to create options

If users may need to add options to the list, include a button to start the workflow to create options. After users create options, they are selected in the selection modal.

## Behavior and states

### List scrolling

Long lists inside selection modals use [infinite scroll](./infinite-scroll.md).

### Presentation of selected options

Selection modals don't provide a default presentation of selected options. When users close selection modals, present the selected options in a format that matches the needs of the scenario.

## Content

### Modal title text

Use the following format for selection modal titles, and use plural objects when using multiselect:

Select <direct object>

### Modal footer buttons

Use **Select** as the standard label for the primary button. Use **Cancel** as the standard label for the link button.

## Related information

### Components

- [Checkbox](./checkbox.md)
- [Lookup](./lookup.md)
- [Radio button](./radio.md)

### Guidelines

- [Form design](../design/guidelines/form-design.md)

## Installation

NPM package

`@skyux/lookup`[View in NPM](https://www.npmjs.com/package/@skyux/lookup) | [View in GitHub](https://github.com/blackbaud/skyux/blob/main/libs/components/lookup/src/lib/modules/selection-modal/selection-modal.service.ts#L22)

Install with NPM

`npm install --save-exact @skyux/lookup`

## SkySelectionModalService

Type: Service

Displays a modal for selecting one or more values.

### Methods

#### `open(args: SkySelectionModalOpenArgs): SkySelectionModalInstance`

Opens the selection modal.

#### Parameters

##### `args: SkySelectionModalOpenArgs`

Parameters for the selection modal.

#### Returns

`SkySelectionModalInstance`

## SkySelectionModalInstance

Type: Class

Represents an instance of a selection modal.

### Properties

#### `closed: Observable<SkySelectionModalCloseArgs>`

An event that the selection modal instance emits when it closes. It emits a `SkySelectionModalCloseArgs` object with a `selectedItems` property that includes items selected by users on close or save and a `reason` property that indicates whether the selection modal was saved or closed without saving. The `reason` property accepts `"cancel"`, `"close"`, and `"save"`.

## SkyLookupSelectModeType

Type: Type alias

SkyLookupSelectModeType - TypeScript

    type SkyLookupSelectModeType = "single" | "multiple"

## SkySelectionModalAddCallbackArgs

Type: Interface

Specifies the information for the callback used when adding a new item to a selection modal instance.

SkySelectionModalAddCallbackArgs - TypeScript

    interface SkySelectionModalAddCallbackArgs {
      item: any;
    }

### Properties

#### `item: any`

The new item which has been added to the data. This item will be automatically selected.

## SkySelectionModalAddClickEventArgs

Type: Interface

Specifies a callback function for the consumer to use to notify the selection modal that a new item has been added.

SkySelectionModalAddClickEventArgs - TypeScript

    interface SkySelectionModalAddClickEventArgs {
      itemAdded: (args: SkySelectionModalAddCallbackArgs) => void;
    }

### Properties

#### `itemAdded: (args: SkySelectionModalAddCallbackArgs) => void`

A callback function for the consumer to use to notify the selection modal that a new item has been added.

## SkySelectionModalCloseArgs

Type: Interface

The result from the selection modal.

SkySelectionModalCloseArgs - TypeScript

    interface SkySelectionModalCloseArgs {
      reason: "cancel" | "close" | "save";
      selectedItems?: unknown[];
    }

### Properties

#### `reason: "cancel" | "close" | "save"`

Indicates why the selection modal was closed.

#### `selectedItems?: unknown[]`

A collection of items the user selected. This property is only set when the `result` property is set to `save`.

## SkySelectionModalOpenArgs

Type: Interface

Parameters for the selection modal.

SkySelectionModalOpenArgs - TypeScript

    interface SkySelectionModalOpenArgs {
      addClick?: (args: SkySelectionModalAddClickEventArgs) => void;
      descriptorProperty: string;
      idProperty: string;
      initialSearch?: string;
      itemTemplate?: TemplateRef<unknown>;
      searchAsync: (args: SkySelectionModalSearchArgs) => Observable<SkySelectionModalSearchResult> | undefined;
      selectionDescriptor?: string;
      selectMode: SkyLookupSelectModeType;
      showAddButton?: boolean;
      title?: string;
      value?: unknown[];
      wrapperClass?: string;
    }

### Properties

#### `addClick?: (args: SkySelectionModalAddClickEventArgs) => void`

Called when users select the button to add options to the list.

#### `descriptorProperty: string`

Specifies an object property to display in the text input after users select an item in the dropdown list.

#### `idProperty: string`

An object property that represents the object's unique identifier.

#### `initialSearch?: string`

The initial search text.

#### `itemTemplate?: TemplateRef<unknown>`

The template to format each option in the search results. The selection modal injects values into the template as `item` variables that reference all the object properties of the options. If you do not specify a template, the item's descriptor property value is displayed.

#### `searchAsync: (args: SkySelectionModalSearchArgs) => Observable<SkySelectionModalSearchResult> | undefined`

Called when users enter new search information and returns results via an observable.

#### `selectionDescriptor?: string`

A descriptor for the item or items being selected. Use a plural term when `selectMode` is set to `multiple`; otherwise, use a singular term. The descriptor helps set the selection modal's `aria-label` attributes for the multiselect toolbar controls, the search input, and the save button to provide text equivalents for screen readers [to support accessibility](./checkbox.md#accessibility). For example, when the descriptor is "constituents," the search input's `aria-label` is "Search constituents." For more information about the `aria-label` attribute, see the [WAI-ARIA definition](https://www.w3.org/TR/wai-aria/#aria-label).

#### `selectMode: SkyLookupSelectModeType`

Specifies whether users can select one option or multiple options.

#### `showAddButton?: boolean`

Whether to display a button that lets users add options to the list.

#### `title?: string`

Warning: **Deprecated.** Use the `selectionDescriptor` input to give context to the title and accessibility labels instead.

The title for the selection modal.

#### `value?: unknown[]`

The initial value for the selection modal.

#### `wrapperClass?: string`

The CSS class, such as `ag-custom-component-popup`, to add to the modal that you open from a cell in the data entry grid.

## SkySelectionModalResult

Type: Interface

The result from the selection modal.

SkySelectionModalResult - TypeScript

    interface SkySelectionModalResult {
      result: "cancel" | "save";
      selectedItems?: unknown[];
    }

### Properties

#### `result: "cancel" | "save"`

Indicates whether the user saved or canceled the modal.

#### `selectedItems?: unknown[]`

A collection of items the user selected. This property is only set when the `result` property is set to `save`.

## SkySelectionModalSearchArgs

Type: Interface

Arguments passed when an asynchronous search is executed from the selection modal service.

SkySelectionModalSearchArgs - TypeScript

    interface SkySelectionModalSearchArgs {
      continuationData?: unknown;
      offset: number;
      searchText: string;
    }

### Properties

#### `continuationData?: unknown`

A continuation token which can be set and then will be passed back with any future searches. This is helpful for applications which utilize a token instead of an offset when fetching data.

#### `offset: number`

The offset index of the first result to return. When search is executed as a result of an infinite scroll event, for example, offset will be set to the number of items already displayed.

#### `searchText: string`

The search text entered by the user.

## SkySelectionModalSearchResult

Type: Interface

The result of searching for items to display in a selection modal.

SkySelectionModalSearchResult - TypeScript

    interface SkySelectionModalSearchResult {
      continuationData?: unknown;
      hasMore?: boolean;
      items: unknown[];
      totalCount: number;
    }

### Properties

#### `continuationData?: unknown`

Data provided on "load more" search result requests. Use this property for information such as a continuation token for paged database queries.

#### `hasMore?: boolean`

Indicates whether there are more results that match the search criteria.

#### `items: unknown[]`

A list of items matching the search criteria. When there are more items that match the search criteria, set the `hasMore` property to `true` more records can be lazy-loaded as the user scrolls through the search results.

#### `totalCount: number`

The total number of records that match the search criteria, including items not returned in the current list of items.

SKY UX test harnesses are built upon Angular CDK component harnesses. For more information see the [Angular CDK component harness documentation](https://material.angular.io/cdk/test-harnesses/overview).

## SkySelectionModalHarness

Type: Class

`import { SkySelectionModalHarness } from '@skyux/lookup/testing';`

Harness for interacting with a selection modal in tests.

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

#### `getSearchResults(filters?: SkySelectionModalSearchResultHarnessFilters): Promise<SkySelectionModalSearchResultHarness[]>`

Gets an array of search results based on the filter criteria. If no filter is provided, returns all search results.

#### Parameters

##### `filters?: SkySelectionModalSearchResultHarnessFilters`

The optional filter criteria.

#### Returns

`Promise<SkySelectionModalSearchResultHarness[]>`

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

#### `selectSearchResult(filters?: SkySelectionModalSearchResultHarnessFilters): Promise<void>`

Selects multiple search results based on a set of criteria.

#### Parameters

##### `filters?: SkySelectionModalSearchResultHarnessFilters`

#### Returns

`Promise<void>`

## SkySelectionModalSearchResultHarness

Type: Class

`import { SkySelectionModalSearchResultHarness } from '@skyux/lookup/testing';`

Harness for interacting with a selection modal's search results in tests.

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

#### `SkySelectionModalSearchResultHarness.with(filters: SkyRepeaterItemHarnessFilters): HarnessPredicate<SkyRepeaterItemHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyRepeaterItemHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyRepeaterItemHarnessFilters`

#### Returns

`HarnessPredicate<SkyRepeaterItemHarness>`

## SkySelectionModalSearchResultHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkySelectionModalSearchResultHarness` instances.

SkySelectionModalSearchResultHarnessFilters - TypeScript

    interface SkySelectionModalSearchResultHarnessFilters {
      contentText?: string | RegExp;
      dataSkyId?: string | RegExp;
    }

### Properties

#### `contentText?: string | RegExp`

Only find instances whose content matches the given value.

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## Code Examples

### Selection modal with basic setup

#### example.component.ts (primary file)

```typescript
import { Component, inject, signal } from '@angular/core';
import { SkyButton } from '@skyux/forms';
import { SkySelectionModalSearchResult, SkySelectionModalService } from '@skyux/lookup';

import { map } from 'rxjs/operators';

import { ExampleService } from './example.service';
import { Person } from './person';

/**
 * @title Selection modal with basic setup
 */
@Component({
  selector: 'app-lookup-selection-modal-basic-example',
  templateUrl: './example.component.html',
  imports: [SkyButton],
})
export class LookupSelectionModalBasicExampleComponent {
  readonly #searchSvc = inject(ExampleService);
  readonly #selectionModalSvc = inject(SkySelectionModalService);

  protected readonly selectedPeople = signal<Person[]>([]);

  protected showSelectionModal(): void {
    const instance = this.#selectionModalSvc.open({
      descriptorProperty: 'name',
      idProperty: 'id',
      selectionDescriptor: 'person',
      searchAsync: (args) =>
        this.#searchSvc.search(args.searchText).pipe(
          map(
            (results): SkySelectionModalSearchResult => ({
              hasMore: results.hasMore,
              items: results.people,
              totalCount: results.totalCount,
            }),
          ),
        ),
      selectMode: 'single',
    });

    instance.closed.subscribe((args) => {
      if (args.reason === 'save') {
        this.selectedPeople.set(args.selectedItems as Person[]);
      }
    });
  }
}
```

#### example.component.html

```html
<div class="sky-theme-margin-bottom-xl">
  <sky-button
    ariaHasPopup="dialog"
    data-sky-id="show-selection-modal-button"
    labelText="Select a value"
    (buttonClick)="showSelectionModal()"
  />
</div>

@if (selectedPeople().length) {
<div>
  Selected people:
  <ul class="selection-modal-example-selected">
    @for (selectedPerson of selectedPeople(); track selectedPerson.id) {
    <li>{{ selectedPerson.name }}</li>
    }
  </ul>
</div>
}
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyButtonHarness } from '@skyux/forms/testing';
import { SkySelectionModalHarness } from '@skyux/lookup/testing';

import { of } from 'rxjs';

import { LookupSelectionModalBasicExampleComponent } from './example.component';
import { ExampleService } from './example.service';

describe('Selection modal example', () => {
  let mockSvc: jasmine.SpyObj<ExampleService>;

  async function setupTest(): Promise<{
    harness: SkySelectionModalHarness;
    el: HTMLElement;
    fixture: ComponentFixture<LookupSelectionModalBasicExampleComponent>;
  }> {
    const fixture = TestBed.createComponent(LookupSelectionModalBasicExampleComponent);
    const el = fixture.nativeElement as HTMLElement;
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const rootLoader = TestbedHarnessEnvironment.documentRootLoader(fixture);

    const openButtonHarness = await loader.getHarness(
      SkyButtonHarness.with({ dataSkyId: 'show-selection-modal-button' }),
    );

    await openButtonHarness.click();

    const harness = await rootLoader.getHarness(SkySelectionModalHarness);
    return { harness, el, fixture };
  }

  beforeEach(() => {
    // Create a mock search service. In a real-world application, the search
    // service would make a web request which should be avoided in unit tests.
    mockSvc = jasmine.createSpyObj<ExampleService>('ExampleService', ['search']);

    mockSvc.search.and.callFake((searchText) => {
      return of({
        hasMore: false,
        people:
          searchText === 'ra'
            ? [
                {
                  id: '1',
                  name: 'Rachel',
                },
              ]
            : [],
        totalCount: 1,
      });
    });

    TestBed.configureTestingModule({
      imports: [LookupSelectionModalBasicExampleComponent],
      providers: [{ provide: ExampleService, useValue: mockSvc }],
    });
  });

  it('should update the selected items list when an item is selected', async () => {
    const { harness, el } = await setupTest();

    await harness.enterSearchText('ra');
    await harness.selectSearchResult({
      contentText: 'Rachel',
    });
    await harness.saveAndClose();

    const selectedItemEls = el.querySelectorAll<HTMLLIElement>('.selection-modal-example-selected li');

    expect(selectedItemEls).toHaveSize(1);
    expect(selectedItemEls[0].innerText.trim()).toBe('Rachel');
  });

  it('should not update the selected items list when the user cancels the selection modal', async () => {
    const { harness, el } = await setupTest();

    await harness.enterSearchText('ra');
    await harness.selectSearchResult({
      contentText: 'Rachel',
    });
    await harness.cancel();

    const selectedItemEls = el.querySelectorAll<HTMLLIElement>('.selection-modal-example-selected li');

    expect(selectedItemEls).toHaveSize(0);
  });

  it('should respect the selection descriptor', async () => {
    const { harness } = await setupTest();

    await expectAsync(harness.getSearchAriaLabel()).toBeResolvedTo('Search person');
    await expectAsync(harness.getSaveButtonAriaLabel()).toBeResolvedTo('Select person');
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
export class ExampleService {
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

### Selection modal with add item functionality

#### example.component.ts (primary file)

```typescript
import { Component, DestroyRef, inject, signal } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { SkyButton } from '@skyux/forms';
import {
  SkySelectionModalAddClickEventArgs,
  SkySelectionModalCloseArgs,
  SkySelectionModalSearchResult,
  SkySelectionModalService,
} from '@skyux/lookup';
import { SkyModalService } from '@skyux/modals';

import { map } from 'rxjs/operators';

import { AddItemModalComponent } from './add-item-modal.component';
import { ExampleService } from './example.service';
import { Person } from './person';

/**
 * @title Selection modal with add item functionality
 */
@Component({
  selector: 'app-lookup-selection-modal-add-item-example',
  templateUrl: './example.component.html',
  imports: [SkyButton],
})
export class LookupSelectionModalAddItemExampleComponent {
  protected readonly selectedPeople = signal<Person[]>([]);

  readonly #destroyRef = inject(DestroyRef);
  readonly #modalSvc = inject(SkyModalService);
  readonly #searchSvc = inject(ExampleService);
  readonly #selectionModalSvc = inject(SkySelectionModalService);

  protected showSelectionModal(): void {
    const instance = this.#selectionModalSvc.open({
      descriptorProperty: 'name',
      idProperty: 'id',
      selectionDescriptor: 'person',
      searchAsync: (args) =>
        this.#searchSvc.search(args.searchText).pipe(
          map(
            (results): SkySelectionModalSearchResult => ({
              hasMore: results.hasMore,
              items: results.people,
              totalCount: results.totalCount,
            }),
          ),
        ),
      selectMode: 'single',
      showAddButton: true,
      addClick: (args: SkySelectionModalAddClickEventArgs) => {
        const modal = this.#modalSvc.open(AddItemModalComponent);

        modal.closed.pipe(takeUntilDestroyed(this.#destroyRef)).subscribe((close) => {
          if (close.reason === 'save') {
            const person = close.data as Person;
            this.#searchSvc.addItem(person);
            args.itemAdded({ item: person });
          }
        });
      },
    });

    instance.closed.pipe(takeUntilDestroyed(this.#destroyRef)).subscribe((args: SkySelectionModalCloseArgs) => {
      if (args.reason === 'save') {
        this.selectedPeople.set(args.selectedItems as Person[]);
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
      <sky-input-box data-sky-id="add-item-name-field" labelText="Name">
        <input type="text" autocapitalize="words" autocomplete="off" formControlName="name" />
      </sky-input-box>
    </sky-modal-content>
    <sky-modal-footer>
      <sky-button buttonStyle="primary" buttonType="submit" data-sky-id="add-item-button" labelText="Add" />
      <sky-button buttonStyle="link" labelText="Cancel" (buttonClick)="close()" />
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
<div class="sky-theme-margin-bottom-xl">
  <sky-button
    ariaHasPopup="dialog"
    data-sky-id="show-selection-modal-button"
    labelText="Select a value"
    (buttonClick)="showSelectionModal()"
  />
</div>

@if (selectedPeople().length) {
<div>
  Selected people:
  <ul class="selection-modal-example-selected">
    @for (selectedPerson of selectedPeople(); track selectedPerson.id) {
    <li>{{ selectedPerson.name }}</li>
    }
  </ul>
</div>
}
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyButtonHarness, SkyInputBoxHarness } from '@skyux/forms/testing';
import { SkySelectionModalHarness } from '@skyux/lookup/testing';

import { of } from 'rxjs';

import { LookupSelectionModalAddItemExampleComponent } from './example.component';
import { ExampleService } from './example.service';

describe('Selection modal example', () => {
  let mockSvc: jasmine.SpyObj<ExampleService>;

  async function setupTest(): Promise<{
    harness: SkySelectionModalHarness;
    el: HTMLElement;
    fixture: ComponentFixture<LookupSelectionModalAddItemExampleComponent>;
  }> {
    const fixture = TestBed.createComponent(LookupSelectionModalAddItemExampleComponent);
    const el = fixture.nativeElement as HTMLElement;

    const loader = TestbedHarnessEnvironment.loader(fixture);
    const rootLoader = TestbedHarnessEnvironment.documentRootLoader(fixture);

    const openButtonHarness = await loader.getHarness(
      SkyButtonHarness.with({ dataSkyId: 'show-selection-modal-button' }),
    );

    await openButtonHarness.click();

    const harness = await rootLoader.getHarness(SkySelectionModalHarness);
    return { harness, el, fixture };
  }

  beforeEach(() => {
    // Create a mock search service. In a real-world application, the search
    // service would make a web request which should be avoided in unit tests.
    mockSvc = jasmine.createSpyObj<ExampleService>('ExampleService', ['addItem', 'search']);

    mockSvc.search.and.callFake((searchText) => {
      return of({
        hasMore: false,
        people:
          searchText === 'ra'
            ? [
                {
                  id: '1',
                  name: 'Rachel',
                },
              ]
            : [],
        totalCount: 1,
      });
    });

    TestBed.configureTestingModule({
      imports: [LookupSelectionModalAddItemExampleComponent],
      providers: [{ provide: ExampleService, useValue: mockSvc }, provideNoopSkyAnimations()],
    });
  });

  it('should update the selected items list when an item is selected', async () => {
    const { harness, el } = await setupTest();

    await harness.enterSearchText('ra');
    await harness.selectSearchResult({
      contentText: 'Rachel',
    });
    await harness.saveAndClose();

    const selectedItemEls = el.querySelectorAll<HTMLLIElement>('.selection-modal-example-selected li');

    expect(selectedItemEls).toHaveSize(1);
    expect(selectedItemEls[0].innerText.trim()).toBe('Rachel');
  });

  it('should not update the selected items list when the user cancels the selection modal', async () => {
    const { harness, el } = await setupTest();

    await harness.enterSearchText('ra');
    await harness.selectSearchResult({
      contentText: 'Rachel',
    });
    await harness.cancel();

    const selectedItemEls = el.querySelectorAll<HTMLLIElement>('.selection-modal-example-selected li');

    expect(selectedItemEls).toHaveSize(0);
  });

  it('should respect the selection descriptor', async () => {
    const { harness } = await setupTest();

    await expectAsync(harness.getSearchAriaLabel()).toBeResolvedTo('Search person');
    await expectAsync(harness.getSaveButtonAriaLabel()).toBeResolvedTo('Select person');
  });

  describe('add item modal', () => {
    it('should select a newly added person', async () => {
      const { harness, el, fixture } = await setupTest();
      await harness.clickAddButton();

      const rootLoader = TestbedHarnessEnvironment.documentRootLoader(fixture);
      const nameInputBoxHarness = await rootLoader.getHarness(
        SkyInputBoxHarness.with({ dataSkyId: 'add-item-name-field' }),
      );
      const addButtonHarness = await rootLoader.getHarness(SkyButtonHarness.with({ dataSkyId: 'add-item-button' }));

      await (await nameInputBoxHarness.querySelector('input')).sendKeys('Newman');
      await addButtonHarness.click();

      expect(mockSvc.addItem.calls.mostRecent().args[0]).toEqual(jasmine.objectContaining({ name: 'Newman' }));

      await harness.saveAndClose();

      const selectedItemEls = el.querySelectorAll<HTMLLIElement>('.selection-modal-example-selected li');

      expect(selectedItemEls).toHaveSize(1);
      expect(selectedItemEls[0].innerText.trim()).toBe('Newman');
    });

    it('should require a name before adding', async () => {
      const { harness, fixture } = await setupTest();
      await harness.clickAddButton();

      const rootLoader = TestbedHarnessEnvironment.documentRootLoader(fixture);
      const nameInputBoxHarness = await rootLoader.getHarness(
        SkyInputBoxHarness.with({ dataSkyId: 'add-item-name-field' }),
      );
      const addButtonHarness = await rootLoader.getHarness(SkyButtonHarness.with({ dataSkyId: 'add-item-button' }));

      await addButtonHarness.click();

      await expectAsync(nameInputBoxHarness.hasRequiredError()).toBeResolvedTo(true);
      expect(mockSvc.addItem.calls.count()).toBe(0);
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
export class ExampleService {
  public addItem(item: Person): void {
    people.push(item);
  }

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
