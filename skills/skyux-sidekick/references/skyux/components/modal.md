---
Title: Modal
Reference: https://developer.blackbaud.com/skyux/components/modal
---

# Modal

The modal component and service launch modals in a consistent way in SKY UX applications.

## Usage

### Use modals when

Use modals when tasks are functionally modal and users must finish them before doing anything else.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/modal/modal-usage1.9ba1a379.png)

Do use modals when users must complete tasks before they proceed.

Use modals when displaying forms inline would lead to substantial content shifting or require users to scroll to complete the forms.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/modal/modal-usage2.6171a0b3.png)

Do use modals when displaying long forms.

Use modals when users need to add records from paginated lists or infinite scroll lists.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/modal/modal-usage3.f079dc2a.png)

Do use modals to add records from paginated lists or infinite scroll lists.

Use large modals when housing a large component that best utilizes the horizontal space, such as [sectioned forms](./sectioned-form.md) or [wizards](./tabs-wizard.md).

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/modal/modal-usage4.9576bb3d.png)

Do use large modals with sectioned forms and wizards.

### Use full-screen modals when

Use full-screen modals when users usually perform self-contained tasks in a large viewport, and a full-screen modal can optimize the use of space.

Use full-screen modals when forms display feedback based on user entries or selections. For example, forms may display running totals or preview emails as they are constructed.

Use full-screen modals when forms support complex tasks for lists of objects such as filling out report cards for a class.

Use full-screen modals when tasks include subtasks that users need to complete in context.

## Anatomy

1

Heading

2

Close button

3

Content

4

Footer

5

Buttons

6

Help inline button (optional)

![image](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/modal/modal-anatomy.107b344c.png)

## Options

### Help inline button

When you need to supplement a modal header with additional information but don't require persistent inline help, you can place a [help inline button](./help-inline.md) beside the header to invoke contextual user assistance.

## Behavior and states

### Unsaved data

If users close a modal before saving their changes, use `SkyModalIsDirtyDirective` to warn them about losing the unsaved data with a [confirmation dialog](./confirm.md).

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/formdesign/modal-close-confirm.f756192f.png)

## Content

### Modal heading text

Modal headings use sentence-case capitalization and the following format:

<Verb> <direct object> for <indirect object>

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/modal/modal-with-object.2c333b61.png)

If there is not an indirect object or the user is the implied indirect object, exclude it:

<Verb> <direct object>

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/modal/modal-without-object.faba5d6e.png)

### Buttons in the modal action bar

Button labels should clearly indicate the actions that occur when users select buttons. For example, use **Save** as the standard label for actions where users save information to the database, but use **Submit** or another alternative if you need to indicate that an action sends data somewhere else. Make sure to use the label that is most accurate for all contexts. For example, while **Cancel** and **Close** both indicate that actions close modals, **Cancel** more clearly indicates that the actions do not save changes to modals; **Cancel** should be used in most cases.

Use a [primary button](./button.md) for the most important action that users take, secondary buttons for less important actions, and a link button for the **Cancel** action. Follow the [form design guidelines](../design/guidelines/form-design.md) and disable the primary action until all required inputs have valid values. If a modal has only one action, use the [confirm component](./confirm.md) instead.

## Accessibility

To provide a text equivalent for screen readers [to support accessibility](../learn/accessibility/README.md), always set `headingText` on `sky-modal`. SKY UX uses it to wire the dialog's `aria-labelledby` attribute so screen readers announce the modal with a meaningful name when it opens. The standalone `ariaLabelledBy` and `ariaDescribedBy` inputs are deprecated in favor of `headingText`.

The modal handles dialog interaction patterns automatically:

- Focus moves to the modal when it opens.
- Focus is trapped in the modal until it closes.
- The Escape key closes the modal unless consumers cancel via the close handler or the `SkyModalIsDirtyDirective` intercepts.
- When the modal closes, focus returns to the element that opened it.

To ensure the readability of modal content, write clear button labels (see **Buttons in the modal action bar** above); preserve a sensible focus order between fields; and use [input box](./input-box.md) and [field group](./field-group.md) so that labels, hint text, and error messages are announced with their inputs.

## Related information

### Components

- [Buttons](./button.md)
- [Confirmation dialog](./confirm.md)
- [Input box](./input-box.md)

### Guidelines

- [Form design](../design/guidelines/form-design.md)

## Installation

NPM package

`@skyux/modals`[View in NPM](https://www.npmjs.com/package/@skyux/modals) | [View in GitHub](https://github.com/blackbaud/skyux/blob/main/libs/components/modals/src/lib/modules/modal/modal.module.ts#L25)

Install with NPM

`npm install --save-exact @skyux/modals`

## SkyModalModule

Type: Module

`import { SkyModalModule } from '@skyux/modals';`

## SkyModalComponent

Type: Component

Selector: `sky-modal`

Provides a common look-and-feel for modal content with options to display a common modal header, specify body content, and display a common modal footer and buttons.

### Inputs

#### `formErrors: SkyModalError[] | undefined`

A list of form-level errors to display to the user.

#### `headingHidden: InputSignalWithTransform<boolean, unknown>`

Whether to hide the modal's header, including the heading from `headingText`, the help inline button if `helpKey` is provided, and the close button in the top right. Reserve this property for specific use cases where you need a banner image in place of the header.

#### `headingText: string | undefined`

The text to display as the modal's heading.

#### `helpKey: string | undefined`

A help key that identifies the global help content to display. When specified along with `headingText`, a [help inline](./help-inline.md) button is added to the modal header. Clicking the button invokes [global help](../learn/develop/global-help.md) as configured by the application. This property only applies when `headingText` is also specified.

#### `helpPopoverContent: string | TemplateRef<unknown> | undefined`

The content of the help popover. When specified along with `headingText`, a [help inline](./help-inline.md) button is added to the modal header. The help inline button displays a [popover](./popover.md) when clicked using the specified content and optional title. This property only applies when `headingText` is also specified.

#### `helpPopoverTitle: string | undefined`

The title of the help popover. This property only applies when `helpPopoverContent` is also specified.

#### `layout: InputSignal<"none" | "fit">`

## SkyModalContentComponent

Type: Component

Selector: `sky-modal-content`

Specifies content to display in the modal's body.

## SkyModalFooterComponent

Type: Component

Selector: `sky-modal-footer`

Specifies content to display in the modal's footer.

## SkyModalIsDirtyDirective

Type: Directive

Selector: `sky-modal[isDirty]`

Provides a way to mark a modal as "dirty" and displays a confirmation message when a user closes the modal without saving.

### Inputs

#### `isDirty: boolean`

Required

Whether the user edited an input on the modal.

Default: `false`

## SkyModalService

Type: Service

A service that launches modals.

### Methods

#### `open(component: any, config?: any[] | SkyModalConfigurationInterface): SkyModalInstance`

Opens a modal using the specified component.

#### Parameters

##### `component: any`

Determines the component to render.

##### `config?: any[] | SkyModalConfigurationInterface`

Specifies configuration options for the modal.

#### Returns

`SkyModalInstance`

## SkyModalConfigurationInterface

Type: Interface

Specifies configuration options for creating a modal.

SkyModalConfigurationInterface - TypeScript

    interface SkyModalConfigurationInterface {
      ariaDescribedBy?: string;
      ariaLabelledBy?: string;
      ariaRole?: string;
      fullPage?: boolean;
      helpKey?: string;
      providers?: StaticProvider[];
      size?: string;
      tiledBody?: boolean;
      wrapperClass?: string;
    }

### Properties

#### `ariaDescribedBy?: string`

Warning: **Deprecated.** Set `headingText` on the modal component instead.

The HTML element ID of the element that describes the modal. This sets the modal's `aria-describedby` attribute to provide a text equivalent for [to support accessibility](../learn/accessibility/README.md). The description typically includes text on the modal but not on items that users interact with, such as buttons and forms. If you do not specify an ID, the default description is the content of the `sky-modal-content` component. For more information about the `aria-describedby` attribute, see the [WAI-ARIA definition](https://www.w3.org/TR/wai-aria/#aria-describedby).

#### `ariaLabelledBy?: string`

Warning: **Deprecated.** Set `headingText` on the modal component instead.

The HTML element ID of the element that labels the modal. This sets the `aria-labelledby` attribute for the modal to provide a text equivalent for [to support accessibility](../learn/accessibility/README.md). This is typically a header element, and if you do not specify an ID, the default value is the content of the `sky-modal-header` component. For more information about the `aria-labelledby` attribute, see the [WAI-ARIA definition](https://www.w3.org/TR/wai-aria/#aria-labelledby).

#### `ariaRole?: string`

The ARIA role for the modal [to support accessibility](../learn/accessibility/README.md) by indicating how the modal functions and what it controls. For information about how an ARIA role indicates what an item represents on a web page, see the [WAI-ARIA roles model](http://www.w3.org/WAI/PF/aria/#roles). By default, modals set the ARIA role to `dialog`.

#### `fullPage?: boolean`

Whether to display the modal full screen. This property defaults to `false`.

#### `helpKey?: string`

Warning: **Deprecated.** To display a help button in the modal header, set either the `helpKey` or `helpPopoverContent` inputs on the modal component.

The `helpKey` string. This property displays the help inline button in the modal header. When users click this button, the `helpOpened` event broadcasts the `helpKey` parameter. Blackbaud developers can use the Help Widget, which is for internal Blackbaud use only, to [display help content in a flyout panel](https://docs.blackbaud.com/bb-help-docs/components/modal-header).

#### `providers?: StaticProvider[]`

An array property of `providers`. In Angular, a provider is something that can create or deliver a service. This property can be used to pass context values from the component that launches the modal to the modal component.

#### `size?: string`

The size for the modal. The valid options are `small`, `medium`, and `large`. This property defaults to `medium`.

#### `tiledBody?: boolean`

Warning: **Deprecated.** Tiles inside modals are no longer a recommended design pattern. For complex forms, use [sectioned forms](./sectioned-form.md) or [other form containers](../design/guidelines/form-design.md) instead.

Whether the modal uses tiles. When set to `true`, the modal's background switches to `$sky-background-color-neutral-light` and tile headings are styled as subsection headings. This property defaults to `false`.

#### `wrapperClass?: string`

The CSS class, such as `ag-custom-component-popup`, to add to the modal that you open from a cell in the data entry grid.

## SkyModalInstance

Type: Class

### Properties

#### `componentInstance: any`

A direct reference to the provided component's class.

#### `beforeClose: Observable<SkyModalBeforeCloseHandler>`

An event that the modal instance emits when it is about to close. It emits a `SkyModalBeforeCloseHandler` object with a `closeModal` method that closes the modal. If a subscription exists for this event, the modal does not close until the subscriber calls the `closeModal` method.

#### `closed: Observable<SkyModalCloseArgs>`

An event that the modal instance emits when it closes. It emits a `SkyModalCloseArgs` object with a `data` property that includes data passed from users on close or save and a `reason` property that indicates whether the modal was saved or closed without saving. The `reason` property accepts any string value. Common examples include `"cancel"`, `"close"`, and `"save"`.

#### `helpOpened: Observable<string>`

An event that the modal instance emits when users click the help inline button. If a `helpKey` parameter was specified, the `helpOpened` event broadcasts the `helpKey`.

### Methods

#### `cancel(result?: any): void`

Closes the modal instance with `reason="cancel"`.

#### Parameters

##### `result?: any`

Specifies an object to emit to subscribers of the `closed` event of the modal instance. The `SkyModalInstance` provider can be injected into a component's constructor so that this cancel function can be called from a button in the `sky-modal-footer`.

#### Returns

`void`

#### `close(result?: any, reason?: string, ignoreBeforeClose?: boolean): void`

Closes the modal instance.

#### Parameters

##### `result?: any`

Specifies an object to emit to subscribers of the `closed` event of the modal instance. The `SkyModalInstance` provider can be injected into a component's constructor so that this `close` function can be called from a button in the `sky-modal-footer`.

##### `reason?: string`

Specifies the reason for the modal closing, with the default reason of `"close"`.

##### `ignoreBeforeClose?: boolean`

Indicates whether to ignore the modal instance's `beforeClose` event.

#### Returns

`void`

#### `openHelp(helpKey: string): void`

Triggers the `helpOpened` event that broadcasts a `helpKey` parameter to open when users click the help inline button.

#### Parameters

##### `helpKey: string`

Specifies a string to emit to subscribers of the modal instance's `helpOpened` event. Consumers can inject the `SkyModalInstance` provider into a component's constructor to call the `openHelp` function in the modal template.

#### Returns

`void`

#### `save(result?: any): void`

Closes the modal instance with `reason="save"`.

#### Parameters

##### `result?: any`

Specifies an object to emit to subscribers of the `closed` event of the modal instance. The `SkyModalInstance` provider can be injected into a component's constructor so that this `save` function can be called from a button in `the sky-modal-footer`.

#### Returns

`void`

#### `scrollContentToTop(): void`

Scrolls the modal content area to the top of its scrollable area.

#### Returns

`void`

## SkyModalCloseArgs

Type: Class

Contains an object with the data passed from users when a modal is closed and the reason that the modal was closed.

### Properties

#### `data: any`

The data passed from users when the modal is closed.

#### `reason: string | undefined`

The reason the modal was closed. Options include `"close"`, `"save"`, and `"cancel"`.

## SkyModalBeforeCloseHandler

Type: Class

Properties about the modal close action and a method to close the modal.

### Properties

#### `closeArgs: SkyModalCloseArgs`

The object that would be emitted by a modal's `closed` event. This object can be used to determine whether to prompt the user for confirmation, such as when the user closes a modal form after entering data.

#### `closeModal: () => void`

Function to call to close the modal. Neglecting to call this function effectively cancels the close modal action.

## SkyModalError

Type: Interface

Contains an object with properties for displaying form-level errors in the modal.

SkyModalError - TypeScript

    interface SkyModalError {
      message: string;
    }

### Properties

#### `message: string`

The error message to display.

SKY UX test harnesses are built upon Angular CDK component harnesses. For more information see the [Angular CDK component harness documentation](https://material.angular.io/cdk/test-harnesses/overview).

## SkyModalHarness

Type: Class

`import { SkyModalHarness } from '@skyux/modals/testing';`

Harness for interacting with a modal component in tests.

### Methods

#### `clickHelpInline(): Promise<void>`

Clicks the help inline button.

#### Returns

`Promise<void>`

#### `getAriaDescribedBy(): Promise<string | null>`

Gets the aria-describedBy property of the modal.

#### Returns

`Promise<string | null>`

#### `getAriaLabelledBy(): Promise<string | null>`

Gets the aria-labelledBy property of the modal.

#### Returns

`Promise<string | null>`

#### `getAriaRole(): Promise<string | null>`

Gets the role of the modal.

#### Returns

`Promise<string | null>`

#### `getBanner(): Promise<SkyModalBannerHarness | null>`

Gets the modal banner harness, or `null` if no banner is present.

#### Returns

`Promise<SkyModalBannerHarness | null>`

#### `getHeadingText(): Promise<string | undefined>`

Gets the modal's heading text.

#### Returns

`Promise<string | undefined>`

#### `getHelpPopoverContent(): Promise<string | undefined>`

Gets the help popover content.

#### Returns

`Promise<string | undefined>`

#### `getHelpPopoverTitle(): Promise<string | undefined>`

Gets the help popover title.

#### Returns

`Promise<string | undefined>`

#### `getSize(): Promise<string>`

Gets the modal size.

#### Returns

`Promise<string>`

#### `getWrapperClass(): Promise<string | undefined>`

Gets the wrapper class of the modal.

#### Returns

`Promise<string | undefined>`

#### `isDirty(): Promise<boolean>`

Whether the modal has [SkyModalIsDirtyDirective](./modal.md#class_sky-modal-is-dirty-directive).isDirty set to dirty.

#### Returns

`Promise<boolean>`

#### `isFullPage(): Promise<boolean>`

Whether the modal is full page.

#### Returns

`Promise<boolean>`

#### `SkyModalHarness.with(filters: SkyModalHarnessFilters): HarnessPredicate<SkyModalHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyModalHarness` that meets certain criteria

#### Parameters

##### `filters: SkyModalHarnessFilters`

#### Returns

`HarnessPredicate<SkyModalHarness>`

## SkyModalHarnessFilters

Type: Interface

A set of criteria that can be used to filter a list of [SkyModalHarness](./modal.md#class_sky-modal-harness) instances.

SkyModalHarnessFilters - TypeScript

    interface SkyModalHarnessFilters {
      dataSkyId?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## SkyModalTestingModule

Type: Module

`import { SkyModalTestingModule } from '@skyux/modals/testing';`

Configures the `SkyModalTestingController` as the implementation for the `SkyModalService`.

## SkyModalTestingController

Type: Class

A controller to be injected into tests, which mocks the modal service and handles interactions with modal instances. For testing interactions with the modal component itself, use the `SkyModalHarness`.

### Methods

#### `closeTopModal(args?: SkyModalCloseArgs): void`

Closes the topmost modal with the provided arguments.

#### Parameters

##### `args?: SkyModalCloseArgs`

Arguments to pass to the modal's close event.

#### Returns

`void`

#### `expectCount(value: number): void`

Throws if the provided value does not match the number of open modals.

#### Parameters

##### `value: number`

#### Returns

`void`

#### `expectNone(): void`

Throws if modals are open.

#### Returns

`void`

#### `expectOpen(component: Type<TComponent>): void`

Throws if the given criteria does not match the topmost open modal.

#### Parameters

##### `component: Type<TComponent>`

#### Returns

`void`

## Code Examples

### Modal with basic setup, tested with controller

#### example.component.ts (primary file)

```typescript
import { Component, DestroyRef, inject } from '@angular/core';
import { SkyHelpService } from '@skyux/core';
import { SkyButton } from '@skyux/forms';
import { SkyModalInstance, SkyModalService } from '@skyux/modals';

import { MyHelpService } from './help.service';
import { ModalContext } from './modal-context';
import { ModalComponent } from './modal.component';

/**
 * @title Modal with basic setup, tested with controller
 */
@Component({
  selector: 'app-modals-modal-basic-with-controller-example',
  imports: [SkyButton],
  template: `<sky-button ariaHasPopup="dialog" labelText="Open modal" (buttonClick)="openModal()" />`,
})
export class ModalsModalBasicWithControllerExampleComponent {
  readonly #instances: SkyModalInstance[] = [];
  readonly #modalSvc = inject(SkyModalService);

  constructor() {
    inject(DestroyRef).onDestroy(() => {
      this.#instances.forEach((i) => {
        i.close();
      });
    });
  }

  protected openModal(): void {
    const instance = this.#modalSvc.open(ModalComponent, {
      providers: [
        {
          provide: ModalContext,
          useValue: { data: { value1: 'Hello!' } },
        },
        // NOTE: The help service is normally provided at the application root, but
        // it is added here purely for demonstration purposes.
        // See: https://developer.blackbaud.com/skyux/learn/develop/global-help
        {
          provide: SkyHelpService,
          useExisting: MyHelpService,
        },
      ],
    });

    this.#instances.push(instance);
  }
}
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyButtonHarness, SkyInputBoxHarness } from '@skyux/forms/testing';
import { SkyModalTestingController, SkyModalTestingModule } from '@skyux/modals/testing';

import { ModalsModalBasicWithControllerExampleComponent } from './example.component';
import { ModalComponent } from './modal.component';

describe('Modal example using testing controller', () => {
  async function setupTest(): Promise<{
    modalController: SkyModalTestingController;
    openButton: SkyButtonHarness;
  }> {
    const fixture = TestBed.createComponent(ModalsModalBasicWithControllerExampleComponent);
    const modalController = TestBed.inject(SkyModalTestingController);
    const openButton = await TestbedHarnessEnvironment.loader(fixture).getHarness(SkyButtonHarness);

    return { modalController, openButton };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [SkyModalTestingModule, ModalsModalBasicWithControllerExampleComponent],
    });
  });

  it('should expect a modal to be open, close it, and expect none', async () => {
    const { modalController, openButton } = await setupTest();

    await openButton.click();

    modalController.expectCount(1);
    modalController.expectOpen(ModalComponent);
    modalController.closeTopModal({
      data: {},
      reason: 'save',
    });
    modalController.expectNone();
  });
});

describe('Modal example using the modal service', () => {
  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [ModalsModalBasicWithControllerExampleComponent],
      providers: [provideNoopSkyAnimations()],
    });
  });

  it('should open the modal with the value from its context', async () => {
    const fixture = TestBed.createComponent(ModalsModalBasicWithControllerExampleComponent);
    const openButton = await TestbedHarnessEnvironment.loader(fixture).getHarness(SkyButtonHarness);

    await openButton.click();

    const inputBoxHarness = await TestbedHarnessEnvironment.documentRootLoader(fixture).getHarness(SkyInputBoxHarness);
    const input = await inputBoxHarness.querySelector('input');

    await expectAsync(input.getProperty('value')).toBeResolvedTo('Hello!');
  });
});
```

#### help.service.ts

```typescript
import { Injectable } from '@angular/core';
import { SkyHelpOpenArgs, SkyHelpService, SkyHelpUpdateArgs } from '@skyux/core';

/**
 * This is a mock implementation of the help service. In a production scenario,
 * the `SkyHelpService` would be provided at the application root.
 * @see: https://developer.blackbaud.com/skyux/learn/develop/global-help
 */
@Injectable({ providedIn: 'root' })
export class MyHelpService extends SkyHelpService {
  public override openHelp(args?: SkyHelpOpenArgs): void {
    if (args) {
      console.error(`Open help panel to key: ${args.helpKey}`);
    }
  }

  public override updateHelp(args: SkyHelpUpdateArgs): void {
    if ('helpKey' in args) {
      console.error(`help key update: ${args.helpKey}`);
    }

    if ('pageDefaultHelpKey' in args) {
      console.error(`page default help key update: ${args.pageDefaultHelpKey}`);
    }
  }
}
```

#### modal-context.ts

```typescript
import { Injectable } from '@angular/core';

@Injectable()
export class ModalContext {
  public data:
    | {
        value1: string;
      }
    | undefined;
}
```

#### modal.component.spec.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyButtonHarness, SkyInputBoxHarness } from '@skyux/forms/testing';
import { SkyModalInstance } from '@skyux/modals';

import { ModalContext } from './modal-context';
import { ModalComponent } from './modal.component';

describe('Modal component opened by the testing controller example', () => {
  function setupTest(): {
    loader: HarnessLoader;
    modalInstance: SkyModalInstance;
  } {
    const fixture = TestBed.createComponent(ModalComponent);

    return {
      loader: TestbedHarnessEnvironment.loader(fixture),
      modalInstance: TestBed.inject(SkyModalInstance),
    };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [ModalComponent],
      providers: [
        SkyModalInstance,
        {
          provide: ModalContext,
          useValue: { data: { value1: 'Hello!' } },
        },
        provideNoopSkyAnimations(),
      ],
    });
  });

  it('should show the value passed in the modal context', async () => {
    const { loader } = setupTest();

    const inputBoxHarness = await loader.getHarness(SkyInputBoxHarness);
    const input = await inputBoxHarness.querySelector('input');

    await expectAsync(input.getProperty('value')).toBeResolvedTo('Hello!');
  });

  it('should save the modal when the save button is clicked', async () => {
    const { loader, modalInstance } = setupTest();
    const saveSpy = spyOn(modalInstance, 'save');

    const saveButton = await loader.getHarness(SkyButtonHarness.with({ dataSkyId: 'modal-save-button' }));
    await saveButton.click();

    expect(saveSpy).toHaveBeenCalledWith({});
  });

  it('should cancel the modal when the cancel button is clicked', async () => {
    const { loader, modalInstance } = setupTest();
    const cancelSpy = spyOn(modalInstance, 'cancel');

    const cancelButton = await loader.getHarness(SkyButtonHarness.with({ dataSkyId: 'modal-cancel-button' }));
    await cancelButton.click();

    expect(cancelSpy).toHaveBeenCalled();
  });
});
```

#### modal.component.ts

```typescript
import { Component, inject } from '@angular/core';
import { FormControl, FormGroup, ReactiveFormsModule } from '@angular/forms';
import { SkyButton, SkyInputBoxModule } from '@skyux/forms';
import { SkyModalInstance, SkyModalModule } from '@skyux/modals';

import { ModalContext } from './modal-context';

@Component({
  imports: [ReactiveFormsModule, SkyButton, SkyInputBoxModule, SkyModalModule],
  template: `
    <form [formGroup]="exampleForm" (submit)="saveForm()">
      <sky-modal headingText="Modal title" helpKey="help.html">
        <sky-modal-content>
          <sky-input-box labelText="Some field">
            <input formControlName="value1" type="text" />
          </sky-input-box>
        </sky-modal-content>
        <sky-modal-footer>
          <sky-button buttonStyle="primary" buttonType="submit" data-sky-id="modal-save-button" labelText="Save" />
          <sky-button
            buttonStyle="link"
            data-sky-id="modal-cancel-button"
            labelText="Cancel"
            (buttonClick)="cancelForm()"
          />
        </sky-modal-footer>
      </sky-modal>
    </form>
  `,
})
export class ModalComponent {
  readonly #context = inject(ModalContext);
  readonly #instance = inject(SkyModalInstance);

  protected readonly exampleForm = new FormGroup({
    value1: new FormControl(this.#context.data?.value1),
  });

  protected cancelForm(): void {
    this.#instance.cancel();
  }

  protected saveForm(): void {
    this.#instance.save({});
  }
}
```

### Modal with basic setup, tested with harness

#### example.component.ts (primary file)

```typescript
import { Component, DestroyRef, inject, signal } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { SkyButton } from '@skyux/forms';
import { SkyWaitService } from '@skyux/indicators';
import { SkyModalConfigurationInterface, SkyModalService } from '@skyux/modals';

import { ModalDemoContext } from './context';
import { ModalDemoData } from './data';
import { ModalDemoDataService } from './data.service';
import { ModalComponent } from './modal.component';

/**
 * @title Modal with basic setup, tested with harness
 */
@Component({
  selector: 'app-modals-modal-basic-with-harness-example',
  templateUrl: './example.component.html',
  imports: [SkyButton],
})
export class ModalsModalBasicWithHarnessExampleComponent {
  protected modalSize = 'medium';
  protected readonly exampleValue = signal<string | null | undefined>(undefined);

  readonly #dataSvc = inject(ModalDemoDataService);
  readonly #destroyRef = inject(DestroyRef);
  readonly #modalSvc = inject(SkyModalService);
  readonly #waitSvc = inject(SkyWaitService);

  protected onOpenModalClick(): void {
    // Display a blocking wait while data is loaded from the data service.
    this.#waitSvc
      .blockingWrap(this.#dataSvc.load())
      .pipe(takeUntilDestroyed(this.#destroyRef))
      .subscribe((data) => {
        const options: SkyModalConfigurationInterface = {
          providers: [
            {
              provide: ModalDemoContext,
              useValue: new ModalDemoContext(data),
            },
          ],
          size: this.modalSize,
        };

        // Show the modal after data is loaded.
        const instance = this.#modalSvc.open(ModalComponent, options);

        instance.closed.subscribe((result) => {
          if (result.reason === 'save') {
            // Display the updated value.
            this.exampleValue.set((result.data as ModalDemoData).value1);
          }
        });
      });
  }
}
```

#### context.ts

```typescript
import { ModalDemoData } from './data';

export class ModalDemoContext {
  constructor(public data: ModalDemoData) {}
}
```

#### data.service.ts

```typescript
import { Injectable } from '@angular/core';

import { Observable, of } from 'rxjs';
import { delay } from 'rxjs/operators';

import { ModalDemoData } from './data';

@Injectable({
  providedIn: 'root',
})
export class ModalDemoDataService {
  #data: ModalDemoData = {
    value1: 'Hello world',
  };

  public load(): Observable<ModalDemoData> {
    // Simulate a network request to get data.
    return of(this.#data).pipe(delay(1000));
  }

  public save(data: ModalDemoData): Observable<ModalDemoData> {
    this.#data = data;

    // Simulate a network request to save data.
    return of(this.#data).pipe(delay(1000));
  }
}
```

#### data.ts

```typescript
export interface ModalDemoData {
  value1?: string | null;
}
```

#### example.component.html

```html
<sky-button ariaHasPopup="dialog" labelText="Open modal example" (buttonClick)="onOpenModalClick()" />
@if (exampleValue()) {
<div>The user entered {{ exampleValue() }}</div>
}
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyButtonHarness, SkyInputBoxHarness } from '@skyux/forms/testing';
import { SkyWaitService } from '@skyux/indicators';
import { SkyModalHarness } from '@skyux/modals/testing';

import { Observable, of } from 'rxjs';

import { ModalDemoData } from './data';
import { ModalDemoDataService } from './data.service';
import { ModalsModalBasicWithHarnessExampleComponent } from './example.component';

class MockWaitService {
  public blockingWrap<T>(observable: Observable<T>): Observable<T> {
    return observable;
  }
}

// Return data synchronously instead of simulating network latency.
class MockModalDemoDataService {
  public load(): Observable<ModalDemoData> {
    return of({ value1: 'Hello world' });
  }

  public save(data: ModalDemoData): Observable<ModalDemoData> {
    return of(data);
  }
}

describe('Basic modal', () => {
  async function setupTest(): Promise<{
    modalHarness: SkyModalHarness;
    fixture: ComponentFixture<ModalsModalBasicWithHarnessExampleComponent>;
  }> {
    const fixture = TestBed.createComponent(ModalsModalBasicWithHarnessExampleComponent);
    const openButton = await TestbedHarnessEnvironment.loader(fixture).getHarness(SkyButtonHarness);
    await openButton.click();

    const loader = TestbedHarnessEnvironment.documentRootLoader(fixture);
    const modalHarness = await loader.getHarness(
      SkyModalHarness.with({
        dataSkyId: 'modal-example',
      }),
    );

    return { modalHarness, fixture };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [ModalsModalBasicWithHarnessExampleComponent],
      providers: [
        {
          provide: SkyWaitService,
          useClass: MockWaitService,
        },
        {
          provide: ModalDemoDataService,
          useClass: MockModalDemoDataService,
        },
        provideNoopSkyAnimations(),
      ],
    });
  });

  it('should open the correct modal', async () => {
    const { modalHarness, fixture } = await setupTest();

    fixture.detectChanges();

    await expectAsync(modalHarness.getAriaRole()).toBeResolvedTo('dialog');
    await expectAsync(modalHarness.getSize()).toBeResolvedTo('medium');
    await expectAsync(modalHarness.isFullPage()).toBeResolvedTo(false);
    await expectAsync(modalHarness.getHeadingText()).toBeResolvedTo('Modal title');

    await modalHarness.clickHelpInline();

    await expectAsync(modalHarness.getHelpPopoverContent()).toBeResolvedTo(
      'Use the help inline component to invoke contextual user assistance.',
    );
  });

  it('should display the saved value after the modal is closed', async () => {
    const { fixture } = await setupTest();
    const rootLoader = TestbedHarnessEnvironment.documentRootLoader(fixture);

    const input = await (await rootLoader.getHarness(SkyInputBoxHarness)).querySelector('input');

    await expectAsync(input.getProperty('value')).toBeResolvedTo('Hello world');

    await input.clear();
    await input.sendKeys('Hello there');

    const buttons = await rootLoader.getAllHarnesses(SkyButtonHarness);
    const labels = await Promise.all(buttons.map((b) => b.getLabelText()));
    await buttons[labels.indexOf('Save')].click();

    fixture.detectChanges();
    await fixture.whenStable();

    expect((fixture.nativeElement as HTMLElement).textContent).toContain('The user entered Hello there');
  });
});
```

#### modal.component.html

```html
<form [formGroup]="exampleForm" (submit)="saveForm()">
  <sky-modal
    data-sky-id="modal-example"
    headingText="Modal title"
    helpPopoverContent="Use the help inline component to invoke contextual user assistance."
    [isDirty]="exampleForm.dirty"
  >
    <sky-modal-content>
      <sky-input-box labelText="An input inside a modal">
        <input formControlName="value1" type="text" />
      </sky-input-box>
    </sky-modal-content>
    <sky-modal-footer>
      <sky-button buttonStyle="primary" buttonType="submit" labelText="Save" />
      <sky-button buttonStyle="link" labelText="Cancel" (buttonClick)="cancelForm()" />
    </sky-modal-footer>
  </sky-modal>
</form>
```

#### modal.component.ts

```typescript
import { Component, inject } from '@angular/core';
import { FormControl, FormGroup, ReactiveFormsModule } from '@angular/forms';
import { SkyButton, SkyInputBoxModule } from '@skyux/forms';
import { SkyWaitService } from '@skyux/indicators';
import { SkyModalInstance, SkyModalModule } from '@skyux/modals';

import { ModalDemoContext } from './context';
import { ModalDemoDataService } from './data.service';

@Component({
  selector: 'app-modal',
  templateUrl: './modal.component.html',
  imports: [ReactiveFormsModule, SkyButton, SkyInputBoxModule, SkyModalModule],
})
export class ModalComponent {
  readonly #context = inject(ModalDemoContext);
  readonly #dataSvc = inject(ModalDemoDataService);
  readonly #instance = inject(SkyModalInstance);
  readonly #waitSvc = inject(SkyWaitService);

  protected readonly exampleForm = new FormGroup({
    value1: new FormControl(this.#context.data.value1),
  });

  protected saveForm(): void {
    // Use the data service to save the data.

    this.#waitSvc.blockingWrap(this.#dataSvc.save(this.exampleForm.value)).subscribe((data) => {
      // Notify the modal instance that data was saved and return the saved data.
      this.#instance.save(data);
    });
  }

  protected cancelForm(): void {
    this.#instance.cancel();
  }
}
```

### Modal with a help key

#### example.component.ts (primary file)

```typescript
import { Component, DestroyRef, inject, signal } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { SkyButton } from '@skyux/forms';
import { SkyWaitService } from '@skyux/indicators';
import { SkyModalConfigurationInterface, SkyModalService } from '@skyux/modals';

import { ModalDemoContext } from './context';
import { ModalDemoData } from './data';
import { ModalDemoDataService } from './data.service';
import { ModalComponent } from './modal.component';

/**
 * @title Modal with a help key
 */
@Component({
  selector: 'app-modals-modal-basic-with-harness-help-key-example',
  templateUrl: './example.component.html',
  imports: [SkyButton],
})
export class ModalsModalBasicWithHarnessHelpKeyExampleComponent {
  protected modalSize = 'medium';
  protected readonly exampleValue = signal<string | null | undefined>(undefined);

  readonly #dataSvc = inject(ModalDemoDataService);
  readonly #destroyRef = inject(DestroyRef);
  readonly #modalSvc = inject(SkyModalService);
  readonly #waitSvc = inject(SkyWaitService);

  protected onOpenModalClick(): void {
    // Display a blocking wait while data is loaded from the data service.
    this.#waitSvc
      .blockingWrap(this.#dataSvc.load())
      .pipe(takeUntilDestroyed(this.#destroyRef))
      .subscribe((data) => {
        const options: SkyModalConfigurationInterface = {
          providers: [
            {
              provide: ModalDemoContext,
              useValue: new ModalDemoContext(data),
            },
          ],
          size: this.modalSize,
        };

        // Show the modal after data is loaded.
        const instance = this.#modalSvc.open(ModalComponent, options);

        instance.closed.subscribe((result) => {
          if (result.reason === 'save') {
            // Display the updated value.
            this.exampleValue.set((result.data as ModalDemoData).value1);
          }
        });
      });
  }
}
```

#### context.ts

```typescript
import { ModalDemoData } from './data';

export class ModalDemoContext {
  constructor(public data: ModalDemoData) {}
}
```

#### data.service.ts

```typescript
import { Injectable } from '@angular/core';

import { Observable, of } from 'rxjs';
import { delay } from 'rxjs/operators';

import { ModalDemoData } from './data';

@Injectable({
  providedIn: 'root',
})
export class ModalDemoDataService {
  #data: ModalDemoData = {
    value1: 'Hello world',
  };

  public load(): Observable<ModalDemoData> {
    // Simulate a network request to get data.
    return of(this.#data).pipe(delay(1000));
  }

  public save(data: ModalDemoData): Observable<ModalDemoData> {
    this.#data = data;

    // Simulate a network request to save data.
    return of(this.#data).pipe(delay(1000));
  }
}
```

#### data.ts

```typescript
export interface ModalDemoData {
  value1?: string | null;
}
```

#### example.component.html

```html
<sky-button ariaHasPopup="dialog" labelText="Open modal example" (buttonClick)="onOpenModalClick()" />
@if (exampleValue()) {
<div>The user entered {{ exampleValue() }}</div>
}
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyHelpTestingController, SkyHelpTestingModule } from '@skyux/core/testing';
import { SkyButtonHarness, SkyInputBoxHarness } from '@skyux/forms/testing';
import { SkyWaitService } from '@skyux/indicators';
import { SkyModalHarness } from '@skyux/modals/testing';

import { Observable, of } from 'rxjs';

import { ModalDemoData } from './data';
import { ModalDemoDataService } from './data.service';
import { ModalsModalBasicWithHarnessHelpKeyExampleComponent } from './example.component';

class MockWaitService {
  public blockingWrap<T>(observable: Observable<T>): Observable<T> {
    return observable;
  }
}

// Return data synchronously instead of simulating network latency.
class MockModalDemoDataService {
  public load(): Observable<ModalDemoData> {
    return of({ value1: 'Hello world' });
  }

  public save(data: ModalDemoData): Observable<ModalDemoData> {
    return of(data);
  }
}

describe('Modal with a help key example', () => {
  async function setupTest(): Promise<{
    modalHarness: SkyModalHarness;
    fixture: ComponentFixture<ModalsModalBasicWithHarnessHelpKeyExampleComponent>;
    helpController: SkyHelpTestingController;
  }> {
    const fixture = TestBed.createComponent(ModalsModalBasicWithHarnessHelpKeyExampleComponent);
    const openButton = await TestbedHarnessEnvironment.loader(fixture).getHarness(SkyButtonHarness);
    await openButton.click();

    const loader = TestbedHarnessEnvironment.documentRootLoader(fixture);
    const modalHarness = await loader.getHarness(
      SkyModalHarness.with({
        dataSkyId: 'modal-example',
      }),
    );
    const helpController = TestBed.inject(SkyHelpTestingController);

    return { modalHarness, fixture, helpController };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [ModalsModalBasicWithHarnessHelpKeyExampleComponent, SkyHelpTestingModule],
      providers: [
        {
          provide: SkyWaitService,
          useClass: MockWaitService,
        },
        {
          provide: ModalDemoDataService,
          useClass: MockModalDemoDataService,
        },
        provideNoopSkyAnimations(),
      ],
    });
  });

  it('should have the correct help key', async () => {
    const { modalHarness, helpController } = await setupTest();

    await modalHarness.clickHelpInline();

    helpController.expectCurrentHelpKey('modal-help');
  });

  it('should display the saved value after the modal is closed', async () => {
    const { fixture } = await setupTest();
    const rootLoader = TestbedHarnessEnvironment.documentRootLoader(fixture);

    const input = await (await rootLoader.getHarness(SkyInputBoxHarness)).querySelector('input');

    await expectAsync(input.getProperty('value')).toBeResolvedTo('Hello world');

    await input.clear();
    await input.sendKeys('Hello there');

    const buttons = await rootLoader.getAllHarnesses(SkyButtonHarness);
    const labels = await Promise.all(buttons.map((b) => b.getLabelText()));
    await buttons[labels.indexOf('Save')].click();

    fixture.detectChanges();
    await fixture.whenStable();

    expect((fixture.nativeElement as HTMLElement).textContent).toContain('The user entered Hello there');
  });
});
```

#### modal.component.html

```html
<form [formGroup]="exampleForm" (submit)="saveForm()">
  <sky-modal data-sky-id="modal-example" headingText="Modal title" helpKey="modal-help" [isDirty]="exampleForm.dirty">
    <sky-modal-content>
      <sky-input-box labelText="An input inside a modal">
        <input formControlName="value1" type="text" />
      </sky-input-box>
    </sky-modal-content>
    <sky-modal-footer>
      <sky-button buttonStyle="primary" buttonType="submit" labelText="Save" />
      <sky-button buttonStyle="link" labelText="Cancel" (buttonClick)="cancelForm()" />
    </sky-modal-footer>
  </sky-modal>
</form>
```

#### modal.component.ts

```typescript
import { Component, inject } from '@angular/core';
import { FormControl, FormGroup, ReactiveFormsModule } from '@angular/forms';
import { SkyButton, SkyInputBoxModule } from '@skyux/forms';
import { SkyWaitService } from '@skyux/indicators';
import { SkyModalInstance, SkyModalModule } from '@skyux/modals';

import { ModalDemoContext } from './context';
import { ModalDemoDataService } from './data.service';

@Component({
  selector: 'app-modal',
  templateUrl: './modal.component.html',
  imports: [ReactiveFormsModule, SkyButton, SkyInputBoxModule, SkyModalModule],
})
export class ModalComponent {
  readonly #context = inject(ModalDemoContext);
  readonly #dataSvc = inject(ModalDemoDataService);
  readonly #instance = inject(SkyModalInstance);
  readonly #waitSvc = inject(SkyWaitService);

  protected readonly exampleForm = new FormGroup({
    value1: new FormControl(this.#context.data.value1),
  });

  protected saveForm(): void {
    // Use the data service to save the data.

    this.#waitSvc.blockingWrap(this.#dataSvc.save(this.exampleForm.value)).subscribe((data) => {
      // Notify the modal instance that data was saved and return the saved data.
      this.#instance.save(data);
    });
  }

  protected cancelForm(): void {
    this.#instance.cancel();
  }
}
```

### Modal with form errors

#### example.component.ts (primary file)

```typescript
import { Component, DestroyRef, inject, signal } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { SkyButton } from '@skyux/forms';
import { SkyWaitService } from '@skyux/indicators';
import { SkyModalConfigurationInterface, SkyModalService } from '@skyux/modals';

import { ModalDemoContext } from './context';
import { ModalDemoData } from './data';
import { ModalDemoDataService } from './data.service';
import { ModalComponent } from './modal.component';

/**
 * @title Modal with form errors
 */
@Component({
  selector: 'app-modals-modal-with-error-example',
  templateUrl: './example.component.html',
  imports: [SkyButton],
})
export class ModalsModalWithErrorExampleComponent {
  protected modalSize = 'medium';
  protected readonly exampleValue = signal<string | null | undefined>(undefined);

  readonly #dataSvc = inject(ModalDemoDataService);
  readonly #destroyRef = inject(DestroyRef);
  readonly #modalSvc = inject(SkyModalService);
  readonly #waitSvc = inject(SkyWaitService);

  protected onOpenModalClick(): void {
    // Display a blocking wait while data is loaded from the data service.
    this.#waitSvc
      .blockingWrap(this.#dataSvc.load())
      .pipe(takeUntilDestroyed(this.#destroyRef))
      .subscribe((data) => {
        const options: SkyModalConfigurationInterface = {
          providers: [
            {
              provide: ModalDemoContext,
              useValue: new ModalDemoContext(data),
            },
          ],
          size: this.modalSize,
        };

        // Show the modal after data is loaded.
        const instance = this.#modalSvc.open(ModalComponent, options);

        instance.closed.subscribe((result) => {
          if (result.reason === 'save') {
            // Display the updated value.
            this.exampleValue.set((result.data as ModalDemoData).value1);
          }
        });
      });
  }
}
```

#### context.ts

```typescript
import { ModalDemoData } from './data';

export class ModalDemoContext {
  constructor(public data: ModalDemoData) {}
}
```

#### data.service.ts

```typescript
import { Injectable } from '@angular/core';

import { Observable, of } from 'rxjs';
import { delay } from 'rxjs/operators';

import { ModalDemoData } from './data';

@Injectable({
  providedIn: 'root',
})
export class ModalDemoDataService {
  #data: ModalDemoData = {
    value1: 'Hello world',
  };

  public load(): Observable<ModalDemoData> {
    // Simulate a network request to get data.
    return of(this.#data).pipe(delay(1000));
  }

  public save(data: ModalDemoData, error = false): Observable<ModalDemoData> {
    if (!error) {
      this.#data = data;
    }

    // Simulate a network request to save data.
    return of(this.#data).pipe(delay(1000));
  }
}
```

#### data.ts

```typescript
export interface ModalDemoData {
  value1?: string | null;
}
```

#### example.component.html

```html
<sky-button ariaHasPopup="dialog" labelText="Open modal example" (buttonClick)="onOpenModalClick()" />
@if (exampleValue()) {
<div>The user entered {{ exampleValue() }}</div>
}
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyButtonHarness, SkyInputBoxHarness } from '@skyux/forms/testing';
import { SkyWaitService } from '@skyux/indicators';
import { SkyStatusIndicatorHarness } from '@skyux/indicators/testing';
import { SkyModalHarness } from '@skyux/modals/testing';

import { Observable, of } from 'rxjs';

import { ModalDemoData } from './data';
import { ModalDemoDataService } from './data.service';
import { ModalsModalWithErrorExampleComponent } from './example.component';

class MockWaitService {
  public blockingWrap<T>(observable: Observable<T>): Observable<T> {
    return observable;
  }
}

// Return data synchronously instead of simulating network latency.
class MockModalDemoDataService {
  public load(): Observable<ModalDemoData> {
    return of({ value1: 'Hello world' });
  }

  public save(data: ModalDemoData): Observable<ModalDemoData> {
    return of(data);
  }
}

describe('Modal with form errors example', () => {
  async function setupTest(): Promise<{
    modalHarness: SkyModalHarness;
    fixture: ComponentFixture<ModalsModalWithErrorExampleComponent>;
  }> {
    const fixture = TestBed.createComponent(ModalsModalWithErrorExampleComponent);
    const openButton = await TestbedHarnessEnvironment.loader(fixture).getHarness(SkyButtonHarness);
    await openButton.click();

    const loader = TestbedHarnessEnvironment.documentRootLoader(fixture);
    const modalHarness = await loader.getHarness(
      SkyModalHarness.with({
        dataSkyId: 'modal-example',
      }),
    );

    return { modalHarness, fixture };
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [ModalsModalWithErrorExampleComponent],
      providers: [
        {
          provide: SkyWaitService,
          useClass: MockWaitService,
        },
        {
          provide: ModalDemoDataService,
          useClass: MockModalDemoDataService,
        },
        provideNoopSkyAnimations(),
      ],
    });
  });

  it('should open the correct modal', async () => {
    const { modalHarness, fixture } = await setupTest();

    fixture.detectChanges();

    await expectAsync(modalHarness.getAriaRole()).toBeResolvedTo('dialog');
    await expectAsync(modalHarness.getSize()).toBeResolvedTo('medium');
    await expectAsync(modalHarness.isFullPage()).toBeResolvedTo(false);
  });

  it('should display the saved value after the modal is closed', async () => {
    const { fixture } = await setupTest();
    const rootLoader = TestbedHarnessEnvironment.documentRootLoader(fixture);

    const input = await (await rootLoader.getHarness(SkyInputBoxHarness)).querySelector('input');

    await expectAsync(input.getProperty('value')).toBeResolvedTo('Hello world');

    await input.clear();
    await input.sendKeys('Hello there');

    const buttons = await rootLoader.getAllHarnesses(SkyButtonHarness);
    const labels = await Promise.all(buttons.map((b) => b.getLabelText()));
    await buttons[labels.indexOf('Save')].click();

    fixture.detectChanges();
    await fixture.whenStable();

    expect((fixture.nativeElement as HTMLElement).textContent).toContain('The user entered Hello there');
  });

  it('should display a form error when the save fails', async () => {
    const { fixture } = await setupTest();
    const rootLoader = TestbedHarnessEnvironment.documentRootLoader(fixture);

    await expectAsync(rootLoader.getAllHarnesses(SkyStatusIndicatorHarness)).toBeResolvedTo([]);

    const buttons = await rootLoader.getAllHarnesses(SkyButtonHarness);
    const labels = await Promise.all(buttons.map((b) => b.getLabelText()));
    await buttons[labels.indexOf('Save form with an error')].click();

    const errorIndicator = await rootLoader.getHarness(SkyStatusIndicatorHarness);
    await expectAsync(errorIndicator.getText()).toBeResolvedTo('There was an error saving the form.');
    await expectAsync(errorIndicator.getIndicatorType()).toBeResolvedTo('danger');
    await expectAsync(errorIndicator.getDescriptionType()).toBeResolvedTo('error');
  });
});
```

#### modal.component.html

```html
<form [formGroup]="exampleForm" (submit)="saveForm()">
  <sky-modal
    data-sky-id="modal-example"
    headingText="Modal title"
    [isDirty]="exampleForm.dirty"
    [formErrors]="errors()"
  >
    <sky-modal-content>
      <sky-input-box labelText="An input inside a modal">
        <input formControlName="value1" type="text" />
      </sky-input-box>
    </sky-modal-content>
    <sky-modal-footer>
      <sky-button buttonStyle="primary" buttonType="submit" labelText="Save" />
      <sky-button buttonStyle="link" labelText="Save form with an error" (buttonClick)="saveFormWithFormError()" />
      <sky-button buttonStyle="link" labelText="Cancel" (buttonClick)="cancelForm()" />
    </sky-modal-footer>
  </sky-modal>
</form>
```

#### modal.component.ts

```typescript
import { Component, inject, signal } from '@angular/core';
import { FormControl, FormGroup, ReactiveFormsModule } from '@angular/forms';
import { SkyButton, SkyInputBoxModule } from '@skyux/forms';
import { SkyWaitService } from '@skyux/indicators';
import { SkyModalError, SkyModalInstance, SkyModalModule } from '@skyux/modals';

import { ModalDemoContext } from './context';
import { ModalDemoDataService } from './data.service';

@Component({
  selector: 'app-modal',
  templateUrl: './modal.component.html',
  imports: [ReactiveFormsModule, SkyButton, SkyInputBoxModule, SkyModalModule],
})
export class ModalComponent {
  readonly #context = inject(ModalDemoContext);
  readonly #dataSvc = inject(ModalDemoDataService);
  readonly #instance = inject(SkyModalInstance);
  readonly #waitSvc = inject(SkyWaitService);

  protected readonly errors = signal<SkyModalError[]>([]);

  protected readonly exampleForm = new FormGroup({
    value1: new FormControl(this.#context.data.value1),
  });

  protected saveForm(): void {
    // Use the data service to save the data.

    this.#waitSvc.blockingWrap(this.#dataSvc.save(this.exampleForm.value)).subscribe((data) => {
      // Notify the modal instance that data was saved and return the saved data.
      this.#instance.save(data);
    });
  }

  protected saveFormWithFormError(): void {
    // Use the data service to save the data.

    this.#waitSvc.blockingWrap(this.#dataSvc.save(this.exampleForm.value, true)).subscribe(() => {
      this.errors.set([{ message: 'There was an error saving the form.' }]);
    });
  }

  protected cancelForm(): void {
    this.#instance.cancel();
  }
}
```

### Modal with banner

#### example.component.ts (primary file)

```typescript
import { Component, DestroyRef, inject } from '@angular/core';
import { SkyButton } from '@skyux/forms';
import { SkyModalInstance, SkyModalService } from '@skyux/modals';

import { ModalComponent } from './modal.component';

/**
 * @title Modal with banner
 */
@Component({
  selector: 'app-modals-modal-with-banner-example',
  imports: [SkyButton],
  template: `<sky-button ariaHasPopup="dialog" labelText="Open modal example" (buttonClick)="openModal()" />`,
})
export class ModalsModalBasicWithBannerExampleComponent {
  readonly #instances: SkyModalInstance[] = [];
  readonly #modalSvc = inject(SkyModalService);

  constructor() {
    inject(DestroyRef).onDestroy(() => {
      this.#instances.forEach((i) => {
        i.close();
      });
    });
  }

  protected openModal(): void {
    const instance = this.#modalSvc.open(ModalComponent);

    this.#instances.push(instance);
  }
}
```

#### example.component.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyButtonHarness } from '@skyux/forms/testing';
import { SkyModalHarness } from '@skyux/modals/testing';

import { ModalsModalBasicWithBannerExampleComponent } from './example.component';

describe('Modal with banner', () => {
  async function setupTest(): Promise<{
    fixture: ComponentFixture<ModalsModalBasicWithBannerExampleComponent>;
    openButton: SkyButtonHarness;
  }> {
    const fixture = TestBed.createComponent(ModalsModalBasicWithBannerExampleComponent);

    const openButton = await TestbedHarnessEnvironment.loader(fixture).getHarness(SkyButtonHarness);

    return { fixture, openButton };
  }

  async function getModals(
    fixture: ComponentFixture<ModalsModalBasicWithBannerExampleComponent>,
  ): Promise<SkyModalHarness[]> {
    return await TestbedHarnessEnvironment.documentRootLoader(fixture).getAllHarnesses(
      SkyModalHarness.with({ dataSkyId: 'modal-with-banner-example' }),
    );
  }

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [ModalsModalBasicWithBannerExampleComponent],
      providers: [provideNoopSkyAnimations()],
    });
  });

  it('should mark the open button as opening a dialog', async () => {
    const { openButton } = await setupTest();

    await expectAsync(openButton.getAriaHasPopup()).toBeResolvedTo('dialog');
  });

  it('should open a modal with a banner image', async () => {
    const { fixture, openButton } = await setupTest();

    await openButton.click();

    const [modalHarness] = await getModals(fixture);

    await expectAsync(modalHarness.getHeadingText()).toBeResolvedTo('New feature: Modal with banner support');

    const banner = await modalHarness.getBanner();

    expect(banner).not.toBeNull();
    expect(await banner?.getImageSrc()).toMatch(/^data:image\/svg\+xml;base64,/);

    await expectAsync((await modalHarness.host()).text()).toBeResolvedTo(
      jasmine.stringContaining('Modals can now display a banner that extends the full width'),
    );
  });

  it('should close the modal when the close button is clicked', async () => {
    const { fixture, openButton } = await setupTest();

    await openButton.click();

    const closeButton = await TestbedHarnessEnvironment.documentRootLoader(fixture).getHarness(
      SkyButtonHarness.with({ dataSkyId: 'modal-close-button' }),
    );

    await closeButton.click();
    fixture.detectChanges();
    await fixture.whenStable();

    await expectAsync(getModals(fixture)).toBeResolvedTo([]);
  });

  it('should close any open modal when the example is destroyed', async () => {
    const { fixture, openButton } = await setupTest();

    await openButton.click();

    expect((await getModals(fixture)).length).toBe(1);

    fixture.destroy();
    await fixture.whenStable();

    // Harness loaders can't be used after their fixture is destroyed.
    expect(document.querySelector('sky-modal')).toBeNull();
  });
});
```

#### modal.component.ts

```typescript
import { Component, inject } from '@angular/core';
import { SkyButton } from '@skyux/forms';
import { SkyIconModule } from '@skyux/icon';
import { SkyModalInstance, SkyModalModule } from '@skyux/modals';

@Component({
  imports: [SkyButton, SkyIconModule, SkyModalModule],
  template: `
    <sky-modal
      data-sky-id="modal-with-banner-example"
      headingHidden
      headingText="New feature: Modal with banner support"
    >
      <sky-modal-banner
        imageSrc="data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNjAwIiBoZWlnaHQ9IjM4MCIgdmlld0JveD0iMCAwIDYwMCAzODAiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxyZWN0IHdpZHRoPSI2MDAiIGhlaWdodD0iMzgwIiBmaWxsPSIjRENGNkY1Ii8+CjxyZWN0IHg9IjQyIiB5PSI0NiIgd2lkdGg9IjE0MCIgaGVpZ2h0PSIxNDAiIGZpbGw9IiNERUJERkEiLz4KPHJlY3QgeD0iMjMwIiB5PSIxOTQiIHdpZHRoPSIxNDAiIGhlaWdodD0iMTQwIiByeD0iNzAiIGZpbGw9IiM2MEQ1RDIiLz4KPHBhdGggZD0iTTQ3OCA3OEw1NDcuMjgyIDE5OEg0MDguNzE4TDQ3OCA3OFoiIGZpbGw9IiM2NkUyRkYiLz4KPC9zdmc+Cg=="
      />
      <sky-modal-content>
        <h2 class="sky-theme-font-display-1 sky-theme-margin-bottom-s">Modal with banner support</h2>
        <div class="awareness-modal-body sky-theme-font-body-l">
          Modals can now display a banner that extends the full width of the modal without any padding or margin!
        </div>
      </sky-modal-content>
      <sky-modal-footer>
        <sky-button
          buttonStyle="primary"
          data-sky-id="modal-close-button"
          labelText="Close"
          (buttonClick)="closeForm()"
        />
      </sky-modal-footer>
    </sky-modal>
  `,
})
export class ModalComponent {
  readonly #instance = inject(SkyModalInstance);

  protected closeForm(): void {
    this.#instance.close();
  }
}
```
