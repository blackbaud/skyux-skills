---
Title: Card
Reference: https://developer.blackbaud.com/skyux/components/card
---

# Card

Cards create small containers that highlight important information, and you group cards together to display information about related items.

## Usage

Cards can handle a variety of scenarios, but multiple cards are generally grouped together to display information about related items. For example, cards can present a stack or carousel of to-do items or a matrix of images.

Cards frequently present users with a call to action. They can use visual cues to alert users about the need for action, and they can also include actions directly on the cards.

## Installation

NPM package

`@skyux/layout`[View in NPM](https://www.npmjs.com/package/@skyux/layout) | [View in GitHub](https://github.com/blackbaud/skyux/blob/main/libs/components/layout/src/lib/modules/card/card.module.ts#L35)

Install with NPM

`npm install --save-exact @skyux/layout`

## SkyCardModule

Type: Module

`import { SkyCardModule } from '@skyux/layout';`

## SkyCardComponent

Type: Component

Selector: `sky-card`

Creates a small container to highlight important information.

### Inputs

#### `selectable: boolean | undefined`

Whether to display a checkbox to the right of the card title. Users can select multiple checkboxes and perform actions on the selected cards.

Default: `false`

#### `selected: boolean | undefined`

Whether the card is selected. This only applies to card where `selectable` is set to `true`.

Default: `false`

#### `size: string`

The size of the card. The valid options are `"large"` and `"small"`.

Default: `"large"`

### Outputs

#### `selectedChange: EventEmitter<boolean>`

Fires when users select or deselect the card.

## SkyCardTitleComponent

Type: Component

Selector: `sky-card-title`

Specifies a title to identify what the card represents.

## SkyCardContentComponent

Type: Component

Selector: `sky-card-content`

Specifies the content to display in the body of the card.

## SkyCardActionsComponent

Type: Component

Selector: `sky-card-actions`

Specifies an action that users can perform on the card.

## Code Examples

### Card with basic setup

#### example.component.ts (primary file)

```typescript
import { Component, signal } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { SkyButton, SkyCheckboxModule } from '@skyux/forms';
import { SkyCardModule } from '@skyux/layout';
import { SkyDropdownModule } from '@skyux/popovers';

/**
 * @title Card with basic setup
 */
@Component({
  selector: 'app-layout-card-basic-example',
  templateUrl: './example.component.html',
  imports: [FormsModule, SkyButton, SkyCardModule, SkyCheckboxModule, SkyDropdownModule],
})
export class LayoutCardBasicExampleComponent {
  protected readonly showAction = signal(true);
  protected readonly showCheckbox = signal(true);
  protected readonly showContent = signal(true);
  protected readonly showTitle = signal(true);

  protected triggerAlert(): void {
    alert('Action clicked!');
  }
}
```

#### example.component.html

```html
<sky-card [selectable]="showCheckbox()">
  @if (showTitle()) {
  <sky-card-title> Large card </sky-card-title>
  } @if (showContent()) {
  <sky-card-content>
    This card examplenstrates the amount of space that is available for a card that uses the default large size. If the
    content does not require this much space, you can set the card size to small. The type of content to display in the
    body of a card varies based on what the card represents and whether it prompts users to action.
  </sky-card-content>
  } @if (showAction()) {
  <sky-card-actions>
    <sky-button data-sky-id="card-action-button" labelText="Action" (buttonClick)="triggerAlert()" />
  </sky-card-actions>
  }
</sky-card>
<sky-card size="small" [selectable]="showCheckbox()">
  @if (showTitle()) {
  <sky-card-title> Small card </sky-card-title>
  } @if (showContent()) {
  <sky-card-content>
    This card examplenstrates the reduced amount of space that is available when you set the card size to small.
  </sky-card-content>
  } @if (showAction()) {
  <sky-card-actions>
    <sky-dropdown buttonType="context-menu">
      <sky-dropdown-menu>
        <sky-dropdown-item>
          <button type="button" (click)="triggerAlert()">Action</button>
        </sky-dropdown-item>
      </sky-dropdown-menu>
    </sky-dropdown>
  </sky-card-actions>
  }
</sky-card>

<ul class="sky-theme-list-unstyled">
  <li>
    <sky-checkbox data-sky-id="show-title-checkbox" labelText="Show title" [(ngModel)]="showTitle" />
  </li>
  <li>
    <sky-checkbox data-sky-id="show-content-checkbox" labelText="Show content" [(ngModel)]="showContent" />
  </li>
  <li>
    <sky-checkbox data-sky-id="show-action-checkbox" labelText="Show action" [(ngModel)]="showAction" />
  </li>
  <li>
    <sky-checkbox data-sky-id="show-checkbox-checkbox" labelText="Show checkbox" [(ngModel)]="showCheckbox" />
  </li>
</ul>
```

#### example.component.spec.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyButtonHarness, SkyCheckboxHarness } from '@skyux/forms/testing';
import { SkyDropdownHarness } from '@skyux/popovers/testing';

import { LayoutCardBasicExampleComponent } from './example.component';

describe('Basic card example', () => {
  async function setupTest(): Promise<{
    element: HTMLElement;
    loader: HarnessLoader;
  }> {
    await TestBed.configureTestingModule({
      imports: [LayoutCardBasicExampleComponent],
      providers: [provideNoopSkyAnimations()],
    }).compileComponents();

    const fixture = TestBed.createComponent(LayoutCardBasicExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    fixture.detectChanges();
    await fixture.whenStable();

    return { element: fixture.nativeElement as HTMLElement, loader };
  }

  it('should hide the card titles', async () => {
    const { element, loader } = await setupTest();

    expect(element.textContent).toContain('Large card');
    expect(element.textContent).toContain('Small card');

    await (await loader.getHarness(SkyCheckboxHarness.with({ dataSkyId: 'show-title-checkbox' }))).uncheck();

    expect(element.textContent).not.toContain('Large card');
    expect(element.textContent).not.toContain('Small card');
  });

  it('should hide the card content', async () => {
    const { element, loader } = await setupTest();

    expect(element.textContent).toContain('amount of space');

    await (await loader.getHarness(SkyCheckboxHarness.with({ dataSkyId: 'show-content-checkbox' }))).uncheck();

    expect(element.textContent).not.toContain('amount of space');
  });

  it('should hide the card actions', async () => {
    const { loader } = await setupTest();

    await (await loader.getHarness(SkyCheckboxHarness.with({ dataSkyId: 'show-action-checkbox' }))).uncheck();

    await expectAsync(
      loader.getHarnessOrNull(SkyButtonHarness.with({ dataSkyId: 'card-action-button' })),
    ).toBeResolvedTo(null);
    await expectAsync(loader.getHarnessOrNull(SkyDropdownHarness)).toBeResolvedTo(null);
  });

  it('should hide the card checkboxes', async () => {
    const { loader } = await setupTest();

    // The four example controls plus one selection checkbox per card.
    expect((await loader.getAllHarnesses(SkyCheckboxHarness)).length).toBe(6);

    await (await loader.getHarness(SkyCheckboxHarness.with({ dataSkyId: 'show-checkbox-checkbox' }))).uncheck();

    expect((await loader.getAllHarnesses(SkyCheckboxHarness)).length).toBe(4);
  });

  it('should alert when the large card action is clicked', async () => {
    const { loader } = await setupTest();
    const alertSpy = spyOn(window, 'alert');

    await (await loader.getHarness(SkyButtonHarness.with({ dataSkyId: 'card-action-button' }))).click();

    expect(alertSpy).toHaveBeenCalledOnceWith('Action clicked!');
  });

  it('should alert when the small card action is clicked', async () => {
    const { loader } = await setupTest();
    const alertSpy = spyOn(window, 'alert');
    const dropdown = await loader.getHarness(SkyDropdownHarness);

    await dropdown.clickDropdownButton();
    await (await (await dropdown.getDropdownMenu()).getItem({ text: 'Action' })).click();

    expect(alertSpy).toHaveBeenCalledOnceWith('Action clicked!');
  });
});
```
