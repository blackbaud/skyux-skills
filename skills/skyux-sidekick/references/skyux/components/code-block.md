---
Title: Code block (preview)
Reference: https://developer.blackbaud.com/skyux/components/code-block
---

# Code block (preview)

The code block component is currently in [preview mode](../learn/preview.md). We plan to officially support it in an upcoming minor version of SKY UX v15.

Code blocks display multiple lines of code with syntax highlighting and a button to copy the code.

## Usage

### Use when

Use code blocks to display code that spans multiple lines, such as examples of component templates or classes.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/code-block/code-block-usage-1.fc199501.png)

Do use code blocks for multiline code samples.

Use code blocks to display code that users should copy and paste themselves as part of their workflow, such as terminal commands and content for configuration files.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/code-block/code-block-usage-2.aa167713.png)

Do use code blocks for terminal commands and configuration file contents.

### Don't use when

Don't use code blocks to set text apart from surrounding body text or to highlight important information. Use SKY UX [typography](../design/styles/typography.md) or other [callout patterns](../design/guidelines/call-out-info.md) instead.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/code-block/code-block-usage-3.3680742e.png)

Don't use code blocks to highlight text.

Don't use code blocks for short code references, such as file names or property names, within surrounding body text. Use the [code component](./code.md) instead.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/code/code-usage-1.9097699e.png)

Do use code components instead of code blocks for code snippets within a body of text.

## Anatomy

1

Header

2

Label

3

Language

4

Code

5

Copy button (optional)

![image](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/code-block/code-block-anatomy.e1645740.png)

## Options

### Language

To specify the language of the code, set the `languageType` input. The code block uses the language to highlight the syntax and displays the language name in the header. If the code isn't in a supported language, set `languageType` to `plaintext`.

### Label

Code blocks require a label. Set the `labelText` input to a file name or a short description of the code. The label appears in the header before the language, and the copy button uses it in its accessible label.

When displaying code blocks from multiple files that are connected parts of a single example, consider using [tabs](./tabs.md) or [vertical tabs](./vertical-tabs.md) to navigate between the files.

### Copy to clipboard button

By default, the header includes a button to copy the code block to the clipboard. To hide the copy button, set the `copyButtonHidden` input.

To set the button's style, set the `copyButtonStyle` input. Use the default secondary button with a visible label when copying the code is essential to completing the task, such as a command users must run or a snippet they must add to their project. Use `icon-borderless` for an icon-only button when the code is mainly for reference and copying it is only a convenience.

## Content

Only place code inside code blocks. Explain the code in the surrounding body text unless the explanation is a code comment.

Keep code samples short and focused on what you want users to learn. Use consistent indentation and line breaks so the code is easy to read and works when users copy it.

## Related information

### Components

- [Code](./code.md)

### Guidelines and styles

- [Call out information](../design/guidelines/call-out-info.md)
- [Typography](../design/styles/typography.md)

## Installation

NPM package

`@skyux/code`[View in NPM](https://www.npmjs.com/package/@skyux/code) | [View in GitHub](https://github.com/blackbaud/skyux/blob/main/libs/components/code/src/lib/modules/code-block/code-block.ts#L89)

Install with NPM

`npm install --save-exact @skyux/code`

## SkyCodeBlock

Type: Component Preview

Selector: `sky-code-block`

Displays a block of formatted code with syntax highlighting, a header that labels the code, and a button to copy the code.

### Inputs

#### `code: InputSignal<string>`

The code to display. Bind this input to a property in your component when the code spans multiple lines or contains characters that Angular templates treat specially.

#### `copyButtonHidden: InputSignalWithTransform<boolean, unknown>`

Whether the button that copies the code is hidden.

Default: `false`

#### `copyButtonStyle: InputSignal<SkyCodeBlockCopyButtonStyle>`

The display style of the button that copies the code. Use `default` for a secondary button with a visible label when copying the code is essential to completing the task, such as a command users must run or a snippet they must add to their project. Use `icon-borderless` for an icon-only button when the code is mainly for reference and copying it is only a convenience.

Default: `"default"`

#### `labelText: InputSignal<string>`

The label that describes the code, such as the name of the file that contains it, displayed in the header. The copy button's screen reader label also uses it: "Copy {labelText} to clipboard".

#### `languageType: InputSignal<SkyCodeBlockLanguageType>`

The language of the code, which determines its syntax highlighting and the language name in the header.

## SkyCodeBlockCopyButtonStyle

Type: Type alias Preview

The display style of the button that copies a code block's code.

SkyCodeBlockCopyButtonStyle - TypeScript

    type SkyCodeBlockCopyButtonStyle = "default" | "icon-borderless"

## SkyCodeBlockLanguageType

Type: Type alias Preview

The languages that a code block can highlight.

SkyCodeBlockLanguageType - TypeScript

    type SkyCodeBlockLanguageType = "arduino" | "asciidoc" | "bash" | "csharp" | "css" | "dos" | "gherkin" | "html" | "http" | "java" | "javascript" | "json" | "markdown" | "php" | "plaintext" | "powershell" | "python" | "sql" | "typescript" | "xml" | "yaml"

SKY UX test harnesses are built upon Angular CDK component harnesses. For more information see the [Angular CDK component harness documentation](https://material.angular.io/cdk/test-harnesses/overview).

## SkyCodeBlockHarness

Type: Class Preview

`import { SkyCodeBlockHarness } from '@skyux/code/testing';`

Harness for interacting with a code block component in tests.

### Methods

#### `clickCopyButton(): Promise<void>`

Clicks the button that copies the code.

#### Returns

`Promise<void>`

#### `getCode(): Promise<string>`

Gets the code as displayed, without its syntax highlighting.

#### Returns

`Promise<string>`

#### `getLabelText(): Promise<string>`

Gets the label text displayed in the header.

#### Returns

`Promise<string>`

#### `getLanguageName(): Promise<string>`

Gets the name of the code's language displayed in the header.

#### Returns

`Promise<string>`

#### `SkyCodeBlockHarness.with(filters: SkyCodeBlockHarnessFilters): HarnessPredicate<SkyCodeBlockHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyCodeBlockHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyCodeBlockHarnessFilters`

#### Returns

`HarnessPredicate<SkyCodeBlockHarness>`

## SkyCodeBlockHarnessFilters

Type: Interface Preview

A set of criteria that can be used to filter a list of `SkyCodeBlockHarness` instances.

SkyCodeBlockHarnessFilters - TypeScript

    interface SkyCodeBlockHarnessFilters {
      dataSkyId?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## Code Examples

### Code block with a file name

#### example.ts (primary file)

```typescript
import { Component } from '@angular/core';
import { SkyCodeBlock } from '@skyux/code';

/**
 * @title Code block with a file name
 */
@Component({
  selector: 'app-code-code-block-file-name-example',
  templateUrl: './example.html',
  imports: [SkyCodeBlock],
})
export class CodeCodeBlockFileNameExample {
  protected readonly code = `
    export function greet(name: string): string {
      return \`Hello, \${name}!\`;
    }
  `;
}
```

#### example.html

```html
<sky-code-block data-sky-id="greeting-code" labelText="greeting.ts" languageType="typescript" [code]="code" />
```

#### example.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { SkyCodeBlockHarness } from '@skyux/code/testing';
import { provideNoopSkyAnimations } from '@skyux/core';

import { CodeCodeBlockFileNameExample } from './example';

describe('Code block with a file name example', () => {
  async function setupTest(): Promise<{
    codeBlockHarness: SkyCodeBlockHarness;
  }> {
    TestBed.configureTestingModule({
      providers: [provideNoopSkyAnimations()],
    });

    const fixture = TestBed.createComponent(CodeCodeBlockFileNameExample);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    const codeBlockHarness = await loader.getHarness(SkyCodeBlockHarness.with({ dataSkyId: 'greeting-code' }));

    return { codeBlockHarness };
  }

  it('should show the TypeScript code with its file name as the label', async () => {
    const { codeBlockHarness } = await setupTest();

    await expectAsync(codeBlockHarness.getLabelText()).toBeResolvedTo('greeting.ts');
    await expectAsync(codeBlockHarness.getLanguageName()).toBeResolvedTo('TypeScript');
    await expectAsync(codeBlockHarness.getCode()).toBeResolvedTo(
      ['export function greet(name: string): string {', `  return \`Hello, \${name}!\`;`, '}'].join('\n'),
    );
  });

  it('should copy the code to the clipboard', async () => {
    const { codeBlockHarness } = await setupTest();
    const writeTextSpy = spyOn(navigator.clipboard, 'writeText').and.resolveTo();

    await codeBlockHarness.clickCopyButton();

    expect(writeTextSpy).toHaveBeenCalledOnceWith(await codeBlockHarness.getCode());
  });
});
```
