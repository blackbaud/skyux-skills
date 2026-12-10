---
Title: Preview features
Reference: https://developer.blackbaud.com/skyux/learn/preview
---

# Preview features

Monitor this page for updates to the SKY UX API that are not yet fully documented. In the developer docs, a preview tag will highlight these updates and indicate that features aren't yet represented in the design docs, demo, and code examples. This helps facilitate far-reaching changes that span multiple iterations and affect multiple components. It can also highlight breaking changes in minor versions, but the SKY UX team strives to avoid those.

## December 2026

### New copy to clipboard component

The [copy to clipboard component](../components/copy-to-clipboard.md) displays a button that copies text, such as a link or a code, to the clipboard and shows whether the copy succeeded.

This component is in preview and will be officially supported in an upcoming minor version of SKY UX v15.

### New code block component

The [code block component](../components/code-block.md) displays multiple lines of code with syntax highlighting, an optional file name, and a button to copy the code.

This component is in preview and will be officially supported in an upcoming minor version of SKY UX v15.

## November 2026

### New blockquote component

The [blockquote component](../components/blockquote.md) sets a quotation, such as a customer testimonial, apart from the surrounding body text.

This component is in preview and will be officially supported in an upcoming minor version of SKY UX v15.

### New code component

The [code component](../components/code.md) formats text, such as a file name or property name, to display an inline code fragment within a larger body of text.

This component is in preview and will be officially supported in an upcoming minor version of SKY UX v15.

## October 2026

### New line chart component

To provide a way to visualize continuous changes over time and to compare trends across one or more data series, we added a [new line chart component](../components/chart-line.md). This new component renders one or more line series on a category axis and a value axis. It includes support for single- and multi-series charts and for stacked layouts.

This new component is currently in preview and not yet fully implemented and documented. We plan to officially release it in SKY UX v15, and we are also working on components for other types of charts.

### New button component

The [button component](../components/button-component.md) reduces the amount of code needed to display a button using SKY UX styles.

This component is in preview and will be officially supported in an upcoming minor version of SKY UX v15.

## September 2026

### New Vitest matchers

To help projects that run unit tests with Vitest, we added the [`@skyux-sdk/vitest` matchers](./develop/testing/vitest-matchers.md), which is the Vitest equivalent of our existing Jasmine matchers for accessibility, visibility, styling, text, and resource strings.

These new matchers are currently in preview and not yet fully implemented and documented. We plan to officially release them after the SKY UX v15 release.

## August 2026

### New bar chart component

To provide a simple, declarative way to visualize categorical data, we added a [new bar chart component](../components/chart-bar.md). This new component renders one or more bar series from a category axis and a value axis. It includes support for horizontal and vertical orientations and support for grouped and stacked layouts.

This new component is currently in preview and not yet fully implemented and documented. We plan to officially release it in SKY UX v15, and we are also working on components for other types of charts, including line charts.

## July 2026

### Simpler data grid option

To simplify the implementation of the data grid for common use cases, we added a [new option to the data grid component](../components/data-grid-component.md) that provides a simpler API for basic data grids. This new data grid uses template-driven configuration:

- Support for multiselect, sorting, and paging.
- Column configuration through templates instead of a configuration object, supporting flexible widths, pinned columns, inline help, custom cell templates, and more.
- Removes the `gridOptions` object and supports template-based translation of column headers and other text.

This new option is currently in preview and not yet fully implemented and documented. Additional features not yet available include:

- Support for data manager
- Support for row deletion confirmation.
