---
Title: Spot illustration
Reference: https://developer.blackbaud.com/skyux/components/illustration
---

# Spot illustration

Spot illustrations orient users and focus their attention across various experiences.

Blackbaud's spot illustration library is only available for internal Blackbaud consumers. External consumers can source their own assets to use with the spot illustration component.

## Usage

### Use when

Use spot illustrations to focus user attention and shape visual hierarchy. Refer to the [spot illustration design guidelines](../design/guidelines/spot-illustrations.md) page to learn about their principles and role.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/spot-illustrations/spot-illustration-sizing-do.dc83872c.png)

Do use spot illustrations for illustrative purposes.

### Don't use when

Don't use spot illustrations as a visual shorthand to supplement action labels. Use [icons](./icon.md) instead.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/spot-illustrations/spot-illustration-dont-use.c6aeb65e.png)

Don't use spot illustrations in place of icons.

## Options

### Size

Spot illustrations have four sizes: small, medium, large, and extra large.

To determine the size to use for a spot illustration, consider its placement within a page’s visual hierarchy, its use case, and the other elements that it's paired with.

#### Small

In small containers with limited text, such as [boxes](./box.md) or small [modals](./modal.md), use the small size. Most SKY UX experiences should use small illustrations.

#### Medium

In small containers where small spot illustrations lose emphasis in the visual hierarchy due to a large amount of text, use the medium size.

#### Large

In large containers with lots of text, such as large [modals](./modal.md), use the large size. Also, on pages where spot illustrations stand alone with a small amount of text, use the large size.

#### Extra Large

In general, don't use the extra large size. But on pages with no other content, you can pair extra large spot illustrations with text to communicate important messages.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/spot-illustrations/spot-illustration-sizing.be33d7ff.png)

Spot illustrations have four size variations.

## Layout

When placing spot illustrations within components or other page elements, follow the below design specifications to ensure their effectiveness.

### Background color

Spot illustrations are duotone and use Blackbaud's color palette. To ensure clarity, only use spot illustrations on the SKY UX page background (`sky-theme-color-background-page`) and the base container background (`sky-theme-color-background-container-default`).

### Alignment

To maintain visual balance, align spot illustrations vertically or horizontally with other elements, such as text, in the components and patterns where they appear.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/spot-illustrations/spot-illustration-alignment-horizontal.e1f8e599.png)

You can align spot illustrations horizontally to the left of other elements.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/spot-illustrations/spot-illustration-alignment-vertical.e0e1542e.png)

Illustrations can be centered vertically on top of accompanying text.

### Standard layouts

To maintain visual balance, use SKY UX spacing values to separate elements.

#### Box call-to-action

Use small spot illustrations in this horizontal layout to draw user attention to important actions.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/spot-illustrations/spot-illustration-spacing-left-aligned.7fc7861c.png)

Spacing for left-aligned illustrations and text.

#### Page-level content

Use large spot illustrations within boxes to anchor content on page-level compositions.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/spot-illustrations/spot-illustration-size-spacing-scaling.84623703.png)

Spacing values should scale with illustration size.

#### Split view empty state

Use medium spot illustrations in this vertical layout when split view lists include no remaining items.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/spot-illustrations/spot-illustration-spacing-center-aligned.50099112.png)

Spacing for center-aligned illustrations and text.

## Related information

### Components

- [Box](./box.md)
- [Icon](./icon.md)

### Guidelines

- [Page design](../design/guidelines/page-layouts/README.md)

## Installation

NPM package

`@skyux/indicators`[View in NPM](https://www.npmjs.com/package/@skyux/indicators) | [View in GitHub](https://github.com/blackbaud/skyux/blob/main/libs/components/indicators/src/lib/modules/illustration/illustration.module.ts#L9)

Install with NPM

`npm install --save-exact @skyux/indicators`

## SkyIllustrationModule

Type: Module

`import { SkyIllustrationModule } from '@skyux/indicators';`

## SkyIllustrationComponent

Type: Component

Selector: `sky-illustration`

Displays a spot illustration at the specified size.

### Inputs

#### `name: InputSignal<string>`

Required

The name of the illustration to display.

#### `size: InputSignal<SkyIllustrationSize>`

Required

The size of the illustration.

## SkyIllustrationSize

Type: Type alias

SkyIllustrationSize - TypeScript

    type SkyIllustrationSize = "sm" | "md" | "lg" | "xl"

## SkyIllustrationResolverService

Type: Service

Resolves information about spot illustrations.

### Methods

#### `getNames(): Promise<string[]>`

Gets the names of all available illustrations.

#### Returns

`Promise<string[]>`

#### `resolveHref(name: string): Promise<string>`

Resolves the `href` of the SVG element to reference in `use`. If both an `href` and a URL are resolved, the SVG with `href` will be rendered.

#### Parameters

##### `name: string`

#### Returns

`Promise<string>`

#### `resolveUrl(name: string): Promise<string>`

Resolves a URL for the specified illustration name to render in an `img`.

#### Parameters

##### `name: string`

#### Returns

`Promise<string>`

SKY UX test harnesses are built upon Angular CDK component harnesses. For more information see the [Angular CDK component harness documentation](https://material.angular.io/cdk/test-harnesses/overview).

## SkyIllustrationHarness

Type: Class

`import { SkyIllustrationHarness } from '@skyux/indicators/testing';`

Harness for interacting with an illustration component in tests.

### Methods

#### `getName(): Promise<string>`

Gets the specified name of the illustration.

#### Returns

`Promise<string>`

#### `getSize(): Promise<SkyIllustrationSize>`

Gets the specified size of the illustration.

#### Returns

`Promise<SkyIllustrationSize>`

#### `SkyIllustrationHarness.with(filters: SkyIllustrationHarnessFilters): HarnessPredicate<SkyIllustrationHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyIllustrationHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyIllustrationHarnessFilters`

#### Returns

`HarnessPredicate<SkyIllustrationHarness>`

## SkyIllustrationHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of `SkyIllustrationHarness` instances.

SkyIllustrationHarnessFilters - TypeScript

    interface SkyIllustrationHarnessFilters {
      dataSkyId?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## Code Examples

### Spot illustration with basic setup

#### example.component.ts (primary file)

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { SkyIllustrationModule, SkyIllustrationResolverService } from '@skyux/indicators';

import { IllustrationDemoResolverService } from './illustration-demo-resolver.service';

/**
 * @title Spot illustration with basic setup
 */
@Component({
  selector: 'app-indicators-illustration-basic-example',
  templateUrl: './example.component.html',
  imports: [SkyIllustrationModule],
  // This service is provided here as an example; your implementation of `SkyIllustrationResolverService`
  // should be provided at the application level.
  changeDetection: ChangeDetectionStrategy.Eager,
  providers: [
    {
      provide: SkyIllustrationResolverService,
      useClass: IllustrationDemoResolverService,
    },
  ],
})
export class IndicatorsIllustrationBasicExampleComponent {}
```

#### example.component.html

```html
<sky-illustration data-sky-id="illustration-example" name="analytics-graph" size="md" />
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyIllustrationHarness } from '@skyux/indicators/testing';

import { IndicatorsIllustrationBasicExampleComponent } from './example.component';

describe('Basic illustration', () => {
  async function setupTest(): Promise<{
    illustrationHarness: SkyIllustrationHarness;
    fixture: ComponentFixture<IndicatorsIllustrationBasicExampleComponent>;
  }> {
    const fixture = TestBed.createComponent(IndicatorsIllustrationBasicExampleComponent);

    const loader = TestbedHarnessEnvironment.loader(fixture);

    const illustrationHarness = await loader.getHarness(
      SkyIllustrationHarness.with({ dataSkyId: 'illustration-example' }),
    );

    return { illustrationHarness, fixture };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [IndicatorsIllustrationBasicExampleComponent],
    });
  });

  it('should display a medium-size analytics graph illustration', async () => {
    const { illustrationHarness } = await setupTest();

    await expectAsync(illustrationHarness.getName()).toBeResolvedTo('analytics-graph');

    await expectAsync(illustrationHarness.getSize()).toBeResolvedTo('md');
  });
});
```

#### illustration-demo-resolver.service.ts

```typescript
import { Injectable } from '@angular/core';
import { SkyIllustrationResolverService } from '@skyux/indicators';

@Injectable()
export class IllustrationDemoResolverService extends SkyIllustrationResolverService {
  public override resolveUrl(name: string): Promise<string> {
    const url =
      name === 'analytics-graph'
        ? 'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii0yIC0yIDk2IDk2IiBoZWlnaHQ9Ijk2IiB3aWR0aD0iOTYiPjxkZWZzPjwvZGVmcz48cGF0aCBkPSJNOTAuMDgzMzMzMzMzMzMzMzQgOTAuMDgzMzMzMzMzMzMzMzRIMy44MzMzMzMzMzMzMzMzMzM1YTEuOTE2NjY2NjY2NjY2NjY2NyAxLjkxNjY2NjY2NjY2NjY2NjcgMCAwIDEgLTEuOTE2NjY2NjY2NjY2NjY2NyAtMS45MTY2NjY2NjY2NjY2NjY3VjEuOTE2NjY2NjY2NjY2NjY2NyIgc3Ryb2tlPSIjMDA0MDU0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiIGZpbGw9Im5vbmUiIHN0cm9rZS13aWR0aD0iNCI+PC9wYXRoPjxwYXRoIGQ9Ik0yOC43NSA2OUE1Ljc1IDUuNzUgMCAxIDAgMjMgNjMuMjUgNS43NSA1Ljc1IDAgMCAwIDI4Ljc1IDY5WiIgZmlsbD0iIzZkZThhYiIgc3Ryb2tlPSIjMDA0MDU0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiIHN0cm9rZS13aWR0aD0iNCI+PC9wYXRoPjxwYXRoIGQ9Im02NC44NTIzMzMzMzMzMzMzMyAzMS44ODE4MzMzMzMzMzMzMzYgMTUuNjI0NjY2NjY2NjY2NjY2IC0xOS45NjAxNjY2NjY2NjY2NjYiIHN0cm9rZT0iIzAwNDA1NCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIiBmaWxsPSJub25lIiBzdHJva2Utd2lkdGg9IjQiPjwvcGF0aD48cGF0aCBkPSJtMzguMDg0MTY2NjY2NjY2NjcgMjguNTk2NjY2NjY2NjY2NjY4IDE3LjcwMjMzMzMzMzMzMzMzNSA2LjMxNzMzMzMzMzMzMzMzMyIgc3Ryb2tlPSIjMDA0MDU0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiIGZpbGw9Im5vbmUiIHN0cm9rZS13aWR0aD0iNCI+PC9wYXRoPjxwYXRoIGQ9Im0xLjkxNjY2NjY2NjY2NjY2NjcgNDUuMTc1ODMzMzMzMzMzMzQgMjUuNzU2MTY2NjY2NjY2NjcgLTE1LjMzMzMzMzMzMzMzMzMzNCIgc3Ryb2tlPSIjMDA0MDU0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiIGZpbGw9Im5vbmUiIHN0cm9rZS13aWR0aD0iNCI+PC9wYXRoPjxwYXRoIGQ9Im02Mi40ODMzMzMzMzMzMzMzNCA2MC4zOTggMTYuODg1ODMzMzMzMzMzMzM0IC05LjU4MzMzMzMzMzMzMzMzNCIgc3Ryb2tlPSIjMDA0MDU0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiIGZpbGw9Im5vbmUiIHN0cm9rZS13aWR0aD0iNCI+PC9wYXRoPjxwYXRoIGQ9Ik0zNC41IDYzLjI1aDE3LjI1IiBzdHJva2U9IiMwMDQwNTQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIgZmlsbD0ibm9uZSIgc3Ryb2tlLXdpZHRoPSI0Ij48L3BhdGg+PHBhdGggZD0ibTEuOTE2NjY2NjY2NjY2NjY2NyA4MC41IDIxLjkwMzY2NjY2NjY2NjY3IC0xNC4yOTgzMzMzMzMzMzMzMzQiIHN0cm9rZT0iIzAwNDA1NCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIiBmaWxsPSJub25lIiBzdHJva2Utd2lkdGg9IjQiPjwvcGF0aD48cGF0aCBkPSJNMzIuNTgzMzMzMzMzMzMzMzM2IDMyLjU4MzMzMzMzMzMzMzMzNkE1Ljc1IDUuNzUgMCAxIDAgMjYuODMzMzMzMzMzMzMzMzM2IDI2LjgzMzMzMzMzMzMzMzMzNmE1Ljc1IDUuNzUgMCAwIDAgNS43NSA1Ljc1WiIgZmlsbD0iIzZkZThhYiIgc3Ryb2tlPSIjMDA0MDU0IiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiIHN0cm9rZS13aWR0aD0iNCI+PC9wYXRoPjxwYXRoIGQ9Ik02MS4zMzMzMzMzMzMzMzMzMzYgNDIuMTY2NjY2NjY2NjY2NjdhNS43NSA1Ljc1IDAgMSAwIC01Ljc1IC01Ljc1QTUuNzUgNS43NSAwIDAgMCA2MS4zMzMzMzMzMzMzMzMzMzYgNDIuMTY2NjY2NjY2NjY2NjdaIiBmaWxsPSIjNmRlOGFiIiBzdHJva2U9IiMwMDQwNTQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIgc3Ryb2tlLXdpZHRoPSI0Ij48L3BhdGg+PHBhdGggZD0iTTg0LjMzMzMzMzMzMzMzMzM0IDEzLjQxNjY2NjY2NjY2NjY2OEE1Ljc1IDUuNzUgMCAxIDAgNzguNTgzMzMzMzMzMzMzMzQgNy42NjY2NjY2NjY2NjY2NjcgNS43NSA1Ljc1IDAgMCAwIDg0LjMzMzMzMzMzMzMzMzM0IDEzLjQxNjY2NjY2NjY2NjY2OFoiIGZpbGw9IiM2ZGU4YWIiIHN0cm9rZT0iIzAwNDA1NCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIiBzdHJva2Utd2lkdGg9IjQiPjwvcGF0aD48cGF0aCBkPSJNODQuMzMzMzMzMzMzMzMzMzQgNTMuNjY2NjY2NjY2NjY2NjdhNS43NSA1Ljc1IDAgMSAwIC01Ljc1IC01Ljc1QTUuNzUgNS43NSAwIDAgMCA4NC4zMzMzMzMzMzMzMzMzNCA1My42NjY2NjY2NjY2NjY2N1oiIGZpbGw9IiM2ZGU4YWIiIHN0cm9rZT0iIzAwNDA1NCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIiBzdHJva2Utd2lkdGg9IjQiPjwvcGF0aD48cGF0aCBkPSJNNTcuNSA2OWE1Ljc1IDUuNzUgMCAxIDAgLTUuNzUgLTUuNzVBNS43NSA1Ljc1IDAgMCAwIDU3LjUgNjlaIiBmaWxsPSIjNmRlOGFiIiBzdHJva2U9IiMwMDQwNTQiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIgc3Ryb2tlLXdpZHRoPSI0Ij48L3BhdGg+PC9zdmc+'
        : '';

    return Promise.resolve(url);
  }

  public override async resolveHref(): Promise<string> {
    return await Promise.resolve('');
  }
}
```
