---
Title: Wait
Reference: https://developer.blackbaud.com/skyux/components/wait
---

# Wait

The wait component and service create waits on individual elements and on pages.

## Accessibility

### Text equivalents

The wait component provides default text equivalents for screen readers to [support accessibility](../learn/accessibility/README.md). These ARIA values are available when users tab to a wait icon, when a wait loads, and when a wait closes. For page-level waits, the default values are sufficient for most scenarios, but for element-level waits, we recommend more specific text equivalents to describe the elements.

For example, element-level nonblocking waits default to "Loading." when they initially load and to "Loading complete." when loading finishes. If multiple elements on a page require waits, then screen readers repeat these generic messages. To support users of assistive technologies, we recommend more descriptive values, such as "Gift details loading." and "Loading complete for gift details."

### Focus

When a focused element on a page is placed in a waiting state, focus automatically shifts to the page's `body` element. If the waiting state for that element finishes before any additional change in focus, then the focus automatically reverts to the previously focused element.

## Installation

NPM package

`@skyux/indicators`[View in NPM](https://www.npmjs.com/package/@skyux/indicators) | [View in GitHub](https://github.com/blackbaud/skyux/blob/main/libs/components/indicators/src/lib/modules/wait/wait.module.ts#L9)

Install with NPM

`npm install --save-exact @skyux/indicators`

## SkyWaitModule

Type: Module

`import { SkyWaitModule } from '@skyux/indicators';`

## SkyWaitComponent

Type: Component

Selector: `sky-wait`

### Inputs

#### `ariaLabel: string | undefined`

The ARIA label for the wait icon. This sets the icon's `aria-label` attribute to provide a text equivalent for screen readers [to support accessibility](../learn/accessibility/README.md) when an element or page loads and when users tab to a wait icon. The default value varies based on whether the wait is for an element or a page and whether it is a blocking wait. For example, the default for a page-level blocking wait is "Page loading. Please wait." For element-level waits, we recommend that consumers overwrite the default to describe the specific element. "For more information, see the Design tab and the [WAI-ARIA `aria-label` definition](https://www.w3.org/TR/wai-aria/#aria-label).

#### `isFullPage: boolean | undefined`

When set to `true`, wait indication appears on the page level instead of the parent element level. We recommend that you use the `beginBlockingPageWait` or `beginNonBlockingPageWait` functions of the `SkyWaitService` instead of setting this on the component level.

Default: `false`

#### `isNonBlocking: boolean | undefined`

When set to `true`, wait indication appears in the bottom left corner of the element instead of hiding the entire parent element.

Default: `false`

#### `isWaiting: boolean | undefined`

When set to `true`, wait indication appears on the parent element of the `sky-wait` component.

#### `screenReaderCompletedText: string | undefined`

Screen reader text [to support accessibility](../learn/accessibility/README.md) when the wait toggles off. The default varies based on whether the wait is for an element or a page. For example, the default for a page-level wait is "Page loading complete." For element-level waits, we recommend that consumers overwrite the default to describe the specific element. For more information, see the Design tab and the [WCAG documentation on status messages](https://www.w3.org/WAI/WCAG21/Understanding/status-messages.html).

## SkyWaitService

Type: Service

### Methods

#### `beginBlockingPageWait(): void`

Starts a blocking page wait on the page.

#### Returns

`void`

#### `beginNonBlockingPageWait(): void`

Starts a non-blocking page wait on the page.

#### Returns

`void`

#### `blockingWrap(observable: Observable<T>): Observable<T>`

Launches a page wait and automatically stops when the specific asynchronous event completes.

#### Parameters

##### `observable: Observable<T>`

#### Returns

`Observable<T>`

#### `clearAllPageWaits(): void`

Clears all blocking and non-blocking page waits on the page.

#### Returns

`void`

#### `endBlockingPageWait(): void`

Ends a blocking page wait on the page. Blocking page wait indication is removed when all running blocking page waits are ended.

#### Returns

`void`

#### `endNonBlockingPageWait(): void`

Ends a non-blocking page wait on the page. Non-blocking page wait indication is removed when all running non-blocking page waits are ended.

#### Returns

`void`

#### `nonBlockingWrap(observable: Observable<T>): Observable<T>`

Launches a non-blocking page wait and automatically stops when the specific asynchronous event completes.

#### Parameters

##### `observable: Observable<T>`

#### Returns

`Observable<T>`

SKY UX test harnesses are built upon Angular CDK component harnesses. For more information see the [Angular CDK component harness documentation](https://material.angular.io/cdk/test-harnesses/overview).

## SkyWaitHarness

Type: Class

`import { SkyWaitHarness } from '@skyux/indicators/testing';`

Harness for interacting with a wait component in tests.

### Methods

#### `getAriaLabel(): Promise<string>`

Gets the ARIA label for the wait component or throws an error if not waiting.

#### Returns

`Promise<string>`

#### `isFullPage(): Promise<boolean>`

Gets the full page state of the wait component.

#### Returns

`Promise<boolean>`

#### `isNonBlocking(): Promise<boolean>`

Gets the blocking state of the wait component.

#### Returns

`Promise<boolean>`

#### `isWaiting(): Promise<boolean>`

Gets the waiting state of the wait component.

#### Returns

`Promise<boolean>`

#### `SkyWaitHarness.with(filters: SkyWaitHarnessFilters): HarnessPredicate<SkyWaitHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyWaitHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyWaitHarnessFilters`

#### Returns

`HarnessPredicate<SkyWaitHarness>`

## SkyWaitHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of [SkyWaitHarness](./wait.md#class_sky-wait-harness) instances.

SkyWaitHarnessFilters - TypeScript

    interface SkyWaitHarnessFilters {
      dataSkyId?: string | RegExp;
      servicePageWaitType?: "blocking" | "non-blocking";
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

#### `servicePageWaitType?: "blocking" | "non-blocking"`

Only find blocking or non-blocking instances created by the `SkyWaitService`.

## Code Examples

### Wait applied to an element

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyCode } from '@skyux/code';
import { SkyButton } from '@skyux/forms';
import { SkyWaitModule } from '@skyux/indicators';

/**
 * @title Wait applied to an element
 */
@Component({
  selector: 'app-indicators-wait-element-example',
  styles: `
    .wrapper {
      height: 200px;
      width: 200px;
      margin: 10px;
    }
  `,
  templateUrl: './example.component.html',
  changeDetection: ChangeDetectionStrategy.Eager,
  imports: [SkyButton, SkyCode, SkyWaitModule],
})
export class IndicatorsWaitElementExampleComponent {
  protected isWaiting = false;
}
```

#### example.component.html

```html
<sky-button data-sky-id="toggle-wait-button" labelText="Toggle wait" (buttonClick)="isWaiting = !isWaiting" />

<div class="wrapper">
  The <sky-code>sky-wait</sky-code> directive can apply to a large area.
  <sky-wait data-sky-id="wait-example" [isWaiting]="isWaiting" />
</div>
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { SkyButtonHarness } from '@skyux/forms/testing';
import { SkyWaitHarness } from '@skyux/indicators/testing';

import { IndicatorsWaitElementExampleComponent } from './example.component';

describe('Basic wait', () => {
  async function setupTest(): Promise<{
    waitHarness: SkyWaitHarness;
    toggleButtonHarness: SkyButtonHarness;
  }> {
    const fixture = TestBed.createComponent(IndicatorsWaitElementExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const waitHarness = await loader.getHarness(SkyWaitHarness.with({ dataSkyId: 'wait-example' }));
    const toggleButtonHarness = await loader.getHarness(SkyButtonHarness.with({ dataSkyId: 'toggle-wait-button' }));

    return { waitHarness, toggleButtonHarness };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [IndicatorsWaitElementExampleComponent],
    });
  });

  it('should show the wait component when the user performs an action', async () => {
    const { waitHarness, toggleButtonHarness } = await setupTest();

    await toggleButtonHarness.click();

    await expectAsync(waitHarness.isWaiting()).toBeResolvedTo(true);
    await expectAsync(waitHarness.isFullPage()).toBeResolvedTo(false);
    await expectAsync(waitHarness.isNonBlocking()).toBeResolvedTo(false);
  });
});
```

### Wait applied to a page

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component, OnDestroy, inject } from '@angular/core';
import { SkyButton } from '@skyux/forms';
import { SkyWaitService } from '@skyux/indicators';

/**
 * @title Wait applied to a page
 */
@Component({
  selector: 'app-indicators-wait-page-example',
  changeDetection: ChangeDetectionStrategy.Eager,
  templateUrl: './example.component.html',
  imports: [SkyButton],
})
export class IndicatorsWaitPageExampleComponent implements OnDestroy {
  protected isWaiting = false;

  readonly #waitSvc = inject(SkyWaitService);

  public ngOnDestroy(): void {
    this.#waitSvc.dispose();
  }

  protected togglePageWait(isBlocking: boolean): void {
    if (!this.isWaiting) {
      if (isBlocking) {
        this.#waitSvc.beginBlockingPageWait();
      } else {
        this.#waitSvc.beginNonBlockingPageWait();
      }
    } else if (isBlocking) {
      this.#waitSvc.endBlockingPageWait();
    } else {
      this.#waitSvc.endNonBlockingPageWait();
    }

    this.isWaiting = !this.isWaiting;
  }
}
```

#### example.component.html

```html
<sky-button
  class="sky-theme-margin-right-s"
  data-sky-id="show-page-wait-button"
  labelText="Show page wait"
  (buttonClick)="togglePageWait(true)"
/>

<sky-button
  class="sky-theme-margin-right-s"
  data-sky-id="show-non-blocking-page-wait-button"
  labelText="Show non-blocking page wait"
  (buttonClick)="togglePageWait(false)"
/>
```

#### example.component.spec.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { SkyButtonHarness } from '@skyux/forms/testing';
import { SkyWaitHarness } from '@skyux/indicators/testing';

import { IndicatorsWaitPageExampleComponent } from './example.component';

describe('Page wait', () => {
  function setupTest(): {
    loader: HarnessLoader;
    rootLoader: HarnessLoader;
  } {
    const fixture = TestBed.createComponent(IndicatorsWaitPageExampleComponent);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const rootLoader = TestbedHarnessEnvironment.documentRootLoader(fixture);

    return { loader, rootLoader };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [IndicatorsWaitPageExampleComponent],
    });
  });

  it('should show the page wait component when the user performs an action', async () => {
    const { loader, rootLoader } = setupTest();

    const buttonHarness = await loader.getHarness(SkyButtonHarness.with({ dataSkyId: 'show-page-wait-button' }));

    await buttonHarness.click();

    const waitHarness = await rootLoader.getHarness(SkyWaitHarness.with({ servicePageWaitType: 'blocking' }));

    await expectAsync(waitHarness.isWaiting()).toBeResolvedTo(true);
    await expectAsync(waitHarness.isFullPage()).toBeResolvedTo(true);
    await expectAsync(waitHarness.isNonBlocking()).toBeResolvedTo(false);
  });

  it('should show the non-blocking page wait component when the user performs an action', async () => {
    const { loader, rootLoader } = setupTest();

    const buttonHarness = await loader.getHarness(
      SkyButtonHarness.with({
        dataSkyId: 'show-non-blocking-page-wait-button',
      }),
    );

    await buttonHarness.click();

    const waitHarness = await rootLoader.getHarness(SkyWaitHarness.with({ servicePageWaitType: 'non-blocking' }));

    await expectAsync(waitHarness.isWaiting()).toBeResolvedTo(true);
    await expectAsync(waitHarness.isFullPage()).toBeResolvedTo(true);
    await expectAsync(waitHarness.isNonBlocking()).toBeResolvedTo(true);
  });
});
```
