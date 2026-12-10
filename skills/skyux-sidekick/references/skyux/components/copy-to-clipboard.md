---
Title: Copy to clipboard (preview)
Reference: https://developer.blackbaud.com/skyux/components/copy-to-clipboard
---

# Copy to clipboard (preview)

The copy to clipboard component is currently in [preview mode](../learn/preview.md). We plan to officially support it in an upcoming minor version of SKY UX v15.

Copy to clipboard buttons copy text, such as a link or a code, to the clipboard so that users can paste it elsewhere.

## Usage

### Use when

Use copy to clipboard buttons when users need to paste text somewhere else, such as in another application or a configuration file. For example, use copy to clipboard buttons for:

- Links that users share with others, such as event links.
- Values that users enter elsewhere to set up a connection, such as URLs, IDs, and keys.
- Snippets that users paste into another site, such as code to embed a form.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/copy-to-clipboard/copy-to-clipboard-usage-1.fc6ebe4a.png)

Use copy to clipboard buttons when users must paste text somewhere else to achieve their goal.

Use the borderless icon style for copy to clipboard buttons when users might want to copy text for transferring or sharing, but copying isn't a goal of the workflow.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/copy-to-clipboard/copy-to-clipboard-usage-2.670ca3a5.png)

Use a borderless icon copy to clipboard when text might be helpful to paste somewhere else.

### Don't use when

Don't add copy to clipboard buttons to code blocks. The [code block component](./code-block.md) includes its own copy to clipboard button.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/code-block/code-block-usage-2.aa167713.png)

Code blocks include a built-in copy to clipboard button.

## Anatomy

1

Copy to clipboard button

2

Popover

![image](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/copy-to-clipboard/copy-to-clipboard-anatomy.88a4f910.png)

## Options

### Button style

By default, copy to clipboard buttons are secondary buttons with a copy icon and a visible **Copy** label. Use this default style when copying is essential to a task, such as to copy a value to configure a connection or to copy a snippet to embed a form on a website.

To display a smaller, icon-only button without a border, set the `buttonStyle` input to `icon-borderless`. Use the borderless icon style when copying is helpful but isn't required, such as when users might want to share a link.

### Content to copy

To designate the content to copy, specify an element with the `copyTarget` input. For user inputs, such as `input` or `textarea` elements, the copy to clipboard button copies the current value. For static elements, the button copies all text except leading or trailing spaces. The component reads the content when users select the button to ensure it always copies what users see.

## Behavior

### Success

When content is copied, a popover displays a message to confirm the action. The popover closes automatically after six seconds, or when users click elsewhere on the page.

### Failure

If the content can't be copied, a popover displays an error message to indicate the failure. For example, copying can fail if a user denied the browser access to the clipboard. To ensure users have time to read the message, this popover doesn't close automatically.

Because the copy can fail, always display the content to copy so that users can select and copy it themselves.

## Content

Always display the text to copy. Place copy to clipboard buttons directly after the content they copy.

When the text to copy is very long, such as a long URL, use the [text expand](./text-expand.md) component to truncate the text and avoid clutter. Don't completely omit long text in case users need to copy it manually.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/copy-to-clipboard/copy-to-clipboard-text-expand.118981a6.png)

Truncate long text with the text expand component.

## Accessibility

Every copy to clipboard button has the accessible label **Copy _descriptor_ to clipboard**. To complete the label, set the `copyTargetDescriptor` input to a short, lowercase description of the content, such as `event link` or `confirmation code`. When a page includes several copy to clipboard buttons, use a different descriptor for each button so that screen reader users can tell them apart.

Screen readers announce when the copy succeeds or fails.

## Related information

### Components

- [Button](./button.md)
- [Code block](./code-block.md)
- [Popover](./popover.md)
- [Text expand](./text-expand.md)

### Guidelines and styles

- [Buttons and links](../design/guidelines/buttons-links.md)

## Installation

NPM package

`@skyux/forms`[View in NPM](https://www.npmjs.com/package/@skyux/forms) | [View in GitHub](https://github.com/blackbaud/skyux/blob/main/libs/components/forms/src/lib/modules/copy-to-clipboard/copy-to-clipboard.ts#L40)

Install with NPM

`npm install --save-exact @skyux/forms`

## SkyCopyToClipboard

Type: Component Preview

Selector: `sky-copy-to-clipboard`

Displays a button that copies text to the clipboard and shows whether the copy succeeded.

### Inputs

#### `buttonStyle: InputSignal<SkyCopyToClipboardButtonStyle>`

The display style of the button. Use `default` for a secondary button with a visible label when copying is essential to completing the task, such as copying a value to configure a connection or a snippet to embed a form on a website. Use `icon-borderless` for an icon-only button when copying is helpful but not required.

Default: `"default"`

#### `copyTarget: InputSignal<HTMLElement>`

The element that contains the content to copy. For an `input` or `textarea` element, its current value is copied; for any other element, its text content is copied without leading or trailing whitespace. The content is read when the button is clicked.

#### `copyTargetDescriptor: InputSignal<string>`

A short description of the content in `copyTarget`, such as `event link`. It completes the button's accessible label, "Copy {copyTargetDescriptor} to clipboard", so screen reader users can tell copy to clipboard buttons apart. The visible label is always "Copy".

## SkyCopyToClipboardButtonStyle

Type: Type alias Preview

The display style of the copy to clipboard button.

SkyCopyToClipboardButtonStyle - TypeScript

    type SkyCopyToClipboardButtonStyle = "default" | "icon-borderless"

SKY UX test harnesses are built upon Angular CDK component harnesses. For more information see the [Angular CDK component harness documentation](https://material.angular.io/cdk/test-harnesses/overview).

## SkyCopyToClipboardHarness

Type: Class Preview

`import { SkyCopyToClipboardHarness } from '@skyux/forms/testing';`

Harness for interacting with a copy to clipboard component in tests.

### Methods

#### `click(): Promise<void>`

Clicks the button to copy the content of the copy target to the clipboard.

#### Returns

`Promise<void>`

#### `getAriaLabel(): Promise<string | null>`

Gets the button's accessible label, such as "Copy event link to clipboard".

#### Returns

`Promise<string | null>`

#### `getButtonStyle(): Promise<"default" | "icon-borderless">`

Gets the display style of the button.

#### Returns

`Promise<"default" | "icon-borderless">`

#### `getResult(): Promise<"success" | "failure" | undefined>`

Gets the result of the last copy while its message is showing, or `undefined` when no message is showing.

#### Returns

`Promise<"success" | "failure" | undefined>`

#### `SkyCopyToClipboardHarness.with(filters: SkyCopyToClipboardHarnessFilters): HarnessPredicate<SkyCopyToClipboardHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyCopyToClipboardHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyCopyToClipboardHarnessFilters`

#### Returns

`HarnessPredicate<SkyCopyToClipboardHarness>`

## SkyCopyToClipboardHarnessFilters

Type: Interface Preview

A set of criteria that can be used to filter a list of `SkyCopyToClipboardHarness` instances.

SkyCopyToClipboardHarnessFilters - TypeScript

    interface SkyCopyToClipboardHarnessFilters {
      dataSkyId?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## Code Examples

### Copy to clipboard as a borderless icon button

#### example.ts (primary file)

```typescript
import { Component } from '@angular/core';
import { SkyCode } from '@skyux/code';
import { SkyCopyToClipboard } from '@skyux/forms';

/**
 * @title Copy to clipboard as a borderless icon button
 */
@Component({
  selector: 'app-forms-copy-to-clipboard-borderless-icon-button-example',
  templateUrl: './example.html',
  imports: [SkyCode, SkyCopyToClipboard],
})
export class FormsCopyToClipboardBorderlessIconButtonExample {
  protected readonly eventUrl = 'https://www.example.com/events/annual-gala';
  protected readonly confirmationCode = 'GALA-2026-0412';
}
```

#### example.html

```html
<p>
  <span #eventLink>{{ eventUrl }}</span>
  <sky-copy-to-clipboard
    buttonStyle="icon-borderless"
    class="sky-theme-margin-left-xs"
    data-sky-id="copy-event-link"
    copyTargetDescriptor="event link"
    [copyTarget]="eventLink"
  />
</p>
<p>
  <sky-code>
    <span #confirmationCodeValue>{{ confirmationCode }}</span>
  </sky-code>
  <sky-copy-to-clipboard
    buttonStyle="icon-borderless"
    class="sky-theme-margin-left-xs"
    data-sky-id="copy-confirmation-code"
    copyTargetDescriptor="confirmation code"
    [copyTarget]="confirmationCodeValue"
  />
</p>
```

#### example.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyCopyToClipboardHarness } from '@skyux/forms/testing';

import { FormsCopyToClipboardBorderlessIconButtonExample } from './example';

describe('Copy to clipboard as a borderless icon button example', () => {
  async function setupTest(dataSkyId: string): Promise<{
    copyButtonHarness: SkyCopyToClipboardHarness;
  }> {
    TestBed.configureTestingModule({
      providers: [provideNoopSkyAnimations()],
    });

    const fixture = TestBed.createComponent(FormsCopyToClipboardBorderlessIconButtonExample);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const copyButtonHarness = await loader.getHarness(SkyCopyToClipboardHarness.with({ dataSkyId }));

    return { copyButtonHarness };
  }

  it('should copy the event link', async () => {
    const { copyButtonHarness } = await setupTest('copy-event-link');
    const writeTextSpy = spyOn(navigator.clipboard, 'writeText').and.resolveTo();

    await expectAsync(copyButtonHarness.getAriaLabel()).toBeResolvedTo('Copy event link to clipboard');

    await copyButtonHarness.click();

    expect(writeTextSpy).toHaveBeenCalledOnceWith('https://www.example.com/events/annual-gala');
    await expectAsync(copyButtonHarness.getResult()).toBeResolvedTo('success');
  });

  it('should tell the user to copy the confirmation code manually when copying fails', async () => {
    const { copyButtonHarness } = await setupTest('copy-confirmation-code');
    spyOn(navigator.clipboard, 'writeText').and.rejectWith(new DOMException('Denied', 'NotAllowedError'));

    await copyButtonHarness.click();

    await expectAsync(copyButtonHarness.getResult()).toBeResolvedTo('failure');
  });
});
```

### Copy to clipboard as a secondary button

#### example.ts (primary file)

```typescript
import { Component } from '@angular/core';
import { SkyCopyToClipboard } from '@skyux/forms';

/**
 * @title Copy to clipboard as a secondary button
 */
@Component({
  selector: 'app-forms-copy-to-clipboard-secondary-button-example',
  templateUrl: './example.html',
  imports: [SkyCopyToClipboard],
})
export class FormsCopyToClipboardSecondaryButtonExample {
  protected readonly eventUrl = 'https://www.example.com/events/annual-gala';
}
```

#### example.html

```html
<p>
  <span #eventLink>{{ eventUrl }}</span>
  <sky-copy-to-clipboard
    class="sky-theme-margin-left-s"
    data-sky-id="copy-event-link"
    copyTargetDescriptor="event link"
    [copyTarget]="eventLink"
  />
</p>
```

#### example.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyCopyToClipboardHarness } from '@skyux/forms/testing';

import { FormsCopyToClipboardSecondaryButtonExample } from './example';

describe('Copy to clipboard as a secondary button example', () => {
  async function setupTest(): Promise<{
    copyButtonHarness: SkyCopyToClipboardHarness;
  }> {
    TestBed.configureTestingModule({
      providers: [provideNoopSkyAnimations()],
    });

    const fixture = TestBed.createComponent(FormsCopyToClipboardSecondaryButtonExample);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const copyButtonHarness = await loader.getHarness(SkyCopyToClipboardHarness.with({ dataSkyId: 'copy-event-link' }));

    return { copyButtonHarness };
  }

  it('should label the Copy button for the event link', async () => {
    const { copyButtonHarness } = await setupTest();

    await expectAsync(copyButtonHarness.getAriaLabel()).toBeResolvedTo('Copy event link to clipboard');
  });

  it('should copy the event link and confirm it was copied', async () => {
    const { copyButtonHarness } = await setupTest();
    const writeTextSpy = spyOn(navigator.clipboard, 'writeText').and.resolveTo();

    await copyButtonHarness.click();

    expect(writeTextSpy).toHaveBeenCalledOnceWith('https://www.example.com/events/annual-gala');
    await expectAsync(copyButtonHarness.getResult()).toBeResolvedTo('success');
  });
});
```
