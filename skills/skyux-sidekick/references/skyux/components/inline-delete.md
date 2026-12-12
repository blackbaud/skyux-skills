---
Title: Inline delete confirmation
Reference: https://developer.blackbaud.com/skyux/components/inline-delete
---

# Inline delete confirmation

The inline delete confirmation appears when users delete an item in a list and requires them to confirm that they want to delete the item.

## Usage

### Use when

Use the inline delete confirmation when users need to confirm that they want to delete an item from a list.

Keep in mind that you should not delete items from lists when they are complex enough to have their own record pages. For lists with such items, do not include delete actions in the [context-menu dropdowns](./dropdown.md).

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/layout/img/guidelines/inline-delete/inline-delete-usage-1.5c68033d.png)

Do use inline delete confirmation when deleting an item from a list.

### Don't use when

Don't use inline delete confirmation when users need to confirm that they want to delete an item outside of a list. Use a [confirm dialog](./confirm.md) instead.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/layout/img/guidelines/inline-delete/inline-delete-usage-2.1450df16.png)

Don't use inline delete confirmation for an item outside of a list.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/layout/img/guidelines/inline-delete/inline-delete-usage-3.99e55657.png)

Do use a confirm dialog when users need to confirm that they want to delete an item outside of a list.

## Anatomy

1

Delete button

2

Cancel button

3

Overlay

![image](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/layout/img/guidelines/inline-delete/inline-delete-anatomy.44c968ca.png)

## Behavior and states

### Delete button

The inline delete confirmation uses the `sky-btn-danger` (red) style for the Delete button to visually indicate that the action deletes existing data.

## Related information

### Components

- [Confirm](./confirm.md)
- [Dropdown](./dropdown.md)

### Guidelines

- [Manage records](../design/guidelines/managing-records.md)

## Installation

NPM package

`@skyux/layout`[View in NPM](https://www.npmjs.com/package/@skyux/layout) | [View in GitHub](https://github.com/blackbaud/skyux/blob/main/libs/components/layout/src/lib/modules/inline-delete/inline-delete.module.ts#L18)

Install with NPM

`npm install --save-exact @skyux/layout`

## SkyInlineDeleteModule

Type: Module

`import { SkyInlineDeleteModule } from '@skyux/layout';`

## SkyInlineDeleteComponent

Type: Component

Selector: `sky-inline-delete`

### Inputs

#### `pending: boolean | undefined`

Whether the deletion is pending.

Default: `false`

### Outputs

#### `cancelTriggered: EventEmitter<void>`

Fires when users click the cancel button.

#### `deleteTriggered: EventEmitter<void>`

Fires when users click the delete button.

SKY UX test harnesses are built upon Angular CDK component harnesses. For more information see the [Angular CDK component harness documentation](https://material.angular.io/cdk/test-harnesses/overview).

## SkyInlineDeleteHarness

Type: Class

`import { SkyInlineDeleteHarness } from '@skyux/layout/testing';`

Harness for interacting with an inline delete component in tests.

### Methods

#### `clickCancelButton(): Promise<void>`

Clicks the cancel button.

#### Returns

`Promise<void>`

#### `clickDeleteButton(): Promise<void>`

Clicks the delete button.

#### Returns

`Promise<void>`

#### `isPending(): Promise<boolean>`

Whether the inline delete is pending.

#### Returns

`Promise<boolean>`

#### `SkyInlineDeleteHarness.with(filters: SkyInlineDeleteHarnessFilters): HarnessPredicate<SkyInlineDeleteHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyInlineDeleteHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyInlineDeleteHarnessFilters`

#### Returns

`HarnessPredicate<SkyInlineDeleteHarness>`

## SkyInlineDeleteHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkyInlineDeleteHarness` instances.

SkyInlineDeleteHarnessFilters - TypeScript

    interface SkyInlineDeleteHarnessFilters {
      dataSkyId?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## Code Examples

### Inline delete with repeater

#### example.component.ts (primary file)

```typescript
import { Component, signal } from '@angular/core';
import { SkyButton } from '@skyux/forms';
import { SkyInlineDeleteModule } from '@skyux/layout';
import { SkyRepeaterModule } from '@skyux/lists';
import { SkyDropdownModule } from '@skyux/popovers';

interface InlineRepeaterDemoItem {
  title: string;
  cost: string;
  description: string;
}

/**
 * @title Inline delete with repeater
 */
@Component({
  selector: 'app-layout-inline-delete-repeater-example',
  templateUrl: './example.component.html',
  imports: [SkyButton, SkyDropdownModule, SkyInlineDeleteModule, SkyRepeaterModule],
})
export class LayoutInlineDeleteRepeaterExampleComponent {
  protected originalRepeaterDemoItems: InlineRepeaterDemoItem[] = [
    {
      title: 'Individual',
      cost: '$75.00',
      description: '1 ticket',
    },
    {
      title: 'Foursome',
      cost: '$250.00',
      description: '4 tickets',
    },
    {
      title: 'Hole sponsor',
      cost: '$1,000.00',
      description: '8 tickets',
    },
  ];

  protected readonly repeaterDemoItems = signal(this.originalRepeaterDemoItems);
  protected readonly repeaterDemoShownInlineDeletes = signal<string[]>([]);

  protected showInlineDelete(title: string): void {
    this.repeaterDemoShownInlineDeletes.update((titles) => [...titles, title]);
  }

  protected deleteItem(title: string): void {
    this.repeaterDemoItems.update((items) =>
      items.filter((exampleItem: InlineRepeaterDemoItem) => exampleItem.title !== title),
    );

    this.repeaterDemoShownInlineDeletes.update((titles) =>
      titles.filter((exampleItem: string) => exampleItem !== title),
    );
  }

  protected cancelDeletion(title: string): void {
    this.repeaterDemoShownInlineDeletes.update((titles) =>
      titles.filter((exampleItem: string) => exampleItem !== title),
    );
  }

  protected onResetClick(): void {
    this.repeaterDemoItems.set(this.originalRepeaterDemoItems);
    this.repeaterDemoShownInlineDeletes.set([]);
  }
}
```

#### example.component.html

```html
<sky-repeater>
  @for (item of repeaterDemoItems(); track item.title) {
  <sky-repeater-item>
    <sky-repeater-item-context-menu>
      <sky-dropdown buttonType="context-menu">
        <sky-dropdown-menu>
          <sky-dropdown-item>
            <button type="button" (click)="showInlineDelete(item.title)">Delete</button>
          </sky-dropdown-item>
        </sky-dropdown-menu>
      </sky-dropdown>
    </sky-repeater-item-context-menu>
    <sky-repeater-item-title>
      <div>{{ item.title }}</div>
      <div>{{ item.cost }}</div>
    </sky-repeater-item-title>
    <sky-repeater-item-content> {{ item.description }} </sky-repeater-item-content>
    @if (repeaterDemoShownInlineDeletes().indexOf(item.title) >= 0) {
    <sky-inline-delete (cancelTriggered)="cancelDeletion(item.title)" (deleteTriggered)="deleteItem(item.title)" />
    }
  </sky-repeater-item>
  }
</sky-repeater>

<sky-button
  buttonStyle="primary"
  data-sky-id="reset-button"
  labelText="Reset Repeater"
  (buttonClick)="onResetClick()"
/>
```

#### example.component.spec.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyButtonHarness } from '@skyux/forms/testing';
import { SkyInlineDeleteHarness } from '@skyux/layout/testing';
import { SkyRepeaterHarness, SkyRepeaterItemHarness } from '@skyux/lists/testing';

import { LayoutInlineDeleteRepeaterExampleComponent } from './example.component';

describe('Custom component inline delete example', () => {
  async function setupTest(): Promise<{
    loader: HarnessLoader;
    repeaterHarness: SkyRepeaterHarness;
  }> {
    TestBed.configureTestingModule({
      imports: [LayoutInlineDeleteRepeaterExampleComponent],
      providers: [provideNoopSkyAnimations()],
    });
    const fixture = TestBed.createComponent(LayoutInlineDeleteRepeaterExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const repeaterHarness = await loader.getHarness(SkyRepeaterHarness);

    return { loader, repeaterHarness };
  }

  async function showInlineDelete(item: SkyRepeaterItemHarness): Promise<SkyInlineDeleteHarness> {
    const dropdown = await item.getContextMenuDropdown();
    await dropdown.clickDropdownButton();

    const menu = await dropdown.getDropdownMenu();
    const [deleteMenuItem] = await menu.getItems();
    await deleteMenuItem.click();

    return await item.queryHarness(SkyInlineDeleteHarness);
  }

  it('should delete the repeater item', async () => {
    const { repeaterHarness } = await setupTest();

    const [item] = await repeaterHarness.getRepeaterItems({
      titleText: /^Individual/,
    });
    const deleteHarness = await showInlineDelete(item);

    await deleteHarness.clickDeleteButton();

    expect((await repeaterHarness.getRepeaterItems()).length).toBe(2);
    expect((await repeaterHarness.getRepeaterItems({ titleText: /^Individual/ })).length).toBe(0);
  });

  it('should keep the repeater item when the deletion is canceled', async () => {
    const { repeaterHarness } = await setupTest();

    const [item] = await repeaterHarness.getRepeaterItems({
      titleText: /^Foursome/,
    });
    const deleteHarness = await showInlineDelete(item);

    await deleteHarness.clickCancelButton();

    expect((await repeaterHarness.getRepeaterItems()).length).toBe(3);
    await expectAsync(item.queryHarnessOrNull(SkyInlineDeleteHarness)).toBeResolvedTo(null);
  });

  it('should restore deleted repeater items when reset', async () => {
    const { loader, repeaterHarness } = await setupTest();

    const [item] = await repeaterHarness.getRepeaterItems({
      titleText: /^Individual/,
    });
    await (await showInlineDelete(item)).clickDeleteButton();

    const resetButton = await loader.getHarness(SkyButtonHarness.with({ dataSkyId: 'reset-button' }));
    await resetButton.click();

    expect((await repeaterHarness.getRepeaterItems()).length).toBe(3);
    expect((await repeaterHarness.getRepeaterItems({ titleText: /^Individual/ })).length).toBe(1);
  });
});
```

### Inline delete with custom elements

#### example.component.ts (primary file)

```typescript
import { Component, signal } from '@angular/core';
import { SkyButton } from '@skyux/forms';
import { SkyInlineDeleteModule } from '@skyux/layout';

/**
 * @title Inline delete with custom elements
 */
@Component({
  selector: 'app-layout-inline-delete-custom-example',
  templateUrl: './example.component.html',
  styleUrls: ['./example.component.scss'],
  imports: [SkyButton, SkyInlineDeleteModule],
})
export class LayoutInlineDeleteCustomExampleComponent {
  protected readonly deleting = signal(false);
  protected readonly pending = signal(false);

  protected deleteItem(): void {
    this.deleting.set(true);
  }

  protected onCancelTriggered(): void {
    this.deleting.set(false);
  }

  protected onDeleteTriggered(): void {
    setTimeout(() => {
      this.pending.set(false);
      this.deleting.set(false);

      alert(
        'Custom element deletion was triggered. In a real scenario the item would be removed. Item was not removed just for example purposes.',
      );
    }, 3000);

    this.pending.set(true);
  }
}
```

#### example.component.html

```html
<div class="inline-delete-container">
  <strong>Custom content</strong>
  <div>
    <sky-button
      buttonStyle="danger"
      block
      class="inline-delete-trigger"
      data-sky-id="delete-trigger"
      iconName="delete"
      labelHidden
      labelText="Delete"
      (buttonClick)="deleteItem()"
    />
  </div>
  @if (deleting()) {
  <sky-inline-delete
    data-sky-id="inline-delete-custom"
    [pending]="pending()"
    (cancelTriggered)="onCancelTriggered()"
    (deleteTriggered)="onDeleteTriggered()"
  />
  }
</div>
```

#### example.component.scss

```css
.inline-delete-container {
  padding: 15px;
  background-color: white;
  border: black solid 1px;
  height: 400px;
  width: 400px;
  position: relative;
}

.inline-delete-trigger {
  position: absolute;
  bottom: 10px;
  left: 0;
  width: 100%;
}
```

#### example.component.spec.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyButtonHarness } from '@skyux/forms/testing';
import { SkyInlineDeleteHarness } from '@skyux/layout/testing';

import { LayoutInlineDeleteCustomExampleComponent } from './example.component';

describe('Custom component inline delete example', () => {
  async function setupTest(): Promise<{
    deleteHarness: SkyInlineDeleteHarness;
    fixture: ComponentFixture<LayoutInlineDeleteCustomExampleComponent>;
    loader: HarnessLoader;
  }> {
    TestBed.configureTestingModule({
      imports: [LayoutInlineDeleteCustomExampleComponent],
      providers: [provideNoopSkyAnimations()],
    });
    const fixture = TestBed.createComponent(LayoutInlineDeleteCustomExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const deleteTrigger = await loader.getHarness(SkyButtonHarness.with({ dataSkyId: 'delete-trigger' }));
    await deleteTrigger.click();

    const deleteHarness = await loader.getHarness(SkyInlineDeleteHarness.with({ dataSkyId: 'inline-delete-custom' }));

    return { deleteHarness, fixture, loader };
  }

  it('should mark delete as pending when the delete button is clicked', async () => {
    const { deleteHarness } = await setupTest();

    await deleteHarness.clickDeleteButton();
    await expectAsync(deleteHarness.isPending()).toBeResolvedTo(true);
  });

  it('should hide the inline delete when the deletion finishes', async () => {
    const { deleteHarness, fixture, loader } = await setupTest();
    const alertSpy = spyOn(window, 'alert');

    jasmine.clock().install();
    try {
      await deleteHarness.clickDeleteButton();
      jasmine.clock().tick(3000);
    } finally {
      jasmine.clock().uninstall();
    }
    await fixture.whenStable();

    expect(alertSpy).toHaveBeenCalled();
    await expectAsync(loader.getHarnessOrNull(SkyInlineDeleteHarness)).toBeResolvedTo(null);
  });

  it('should hide the inline delete when the deletion is canceled', async () => {
    const { deleteHarness, loader } = await setupTest();

    await deleteHarness.clickCancelButton();

    await expectAsync(loader.getHarnessOrNull(SkyInlineDeleteHarness)).toBeResolvedTo(null);
  });
});
```
