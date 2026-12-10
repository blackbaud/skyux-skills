---
Title: Line chart (preview)
Reference: https://developer.blackbaud.com/skyux/components/chart-line
---

# Line chart (preview)

Line charts provide a way to visualize continuous changes over time and to compare trends across one or more data series. They emphasize the direction, rate, and pattern of changes rather than individual data points, which helps users understand how metrics evolve and where meaningful shifts occur.

## Usage

### Use single-series line charts when

Use single-series line charts when you are showing the trend of a metric continuously over time.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/line-chart/line-chart-usage-1.70d5a877.png)

Use single-series line charts to visualize the trend of a metric continuously over time.

Use single-series line charts when you are emphasizing the overall direction or rate of change with a single metric.

### Don't use single-series line charts when

Don't use single-series line charts when changes in the same metric occurs over discrete time intervals. Use [bar charts](./chart-bar.md) instead.

### Use multi-series line charts when

Use multi-series line charts when you are comparing trends across multiple related metrics.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/line-chart/line-chart-usage-2.16c70a31.png)

Use multi-series line charts to compare multiple related trends over time.

Use multi-series line charts when you are illustrating the divergence or convergence of different data series.

### Don't use multi-series line charts when

Don't use multi-series line charts when changes in multiple metrics occur over discrete time intervals. Use [stacked bar charts](./chart-bar.md) instead.

## Anatomy

1

Heading

2

Chart grid

3

Grid lines

4

Tick lines

5

Scale

6

Data series

7

Measure axis

8

Category axis

9

Chart menu

10

Help inline button (optional)

11

Subheading (optional)

12

X and Y axis labels (optional)

13

Legend (optional)

![image](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/line-chart/line-chart-anatomy.164658ca.png)

### Tooltip anatomy

1

Title

2

Category

3

Label

![image](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/line-chart/line-chart-tooltip-anatomy.c788bc2a.png)

## Options

### Heading

The heading defines what a chart represents. The heading is required because assistive technologies and the document structure use the `headingText` input to identify the chart, but the chart doesn't always need to visually display a heading.

Display a chart heading when:

- Users can't infer the chart's purpose from UI context.
- Multiple charts appear alongside each other.
- The additional clarity improves readability or scannability.

Hide a chart heading with `headingHidden` when the heading is redundant because the chart exists in a context where another label, such as a container heading, tab label, or section heading, communicates the purpose. For example, hide the heading when a single chart appears in a box or tile that already provides a heading, but still define `headingText` for accessibility and document structure.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/line-chart/line-chart-no-heading.d71ab2f6.png)

Hide the chart heading when a chart is the only content in a container that already has a heading.

### Help inline button

When you need to supplement a chart heading with additional information but don't require persistent inline help, you can place a [help inline button](./help-inline.md) beside the heading to invoke contextual user assistance.

### Subheading

To provide additional context about a chart when the purpose is not obvious from the heading, use a subheading.

When the chart isn't rendered in real-time, use the subheading to denote the update frequency.

### Time scale, units, and steps

If your data follow regular intervals of time, use the `sky-chart-axis-category` component. The chart will evenly space the intervals and label the tick marks. If your data don't follow regular intervals of time, use the `sky-chart-axis-category-time` component instead and choose a `unit` of time, such as minutes, days, or months. The chart component automatically chooses the number of tick marks to draw and the format of the tick labels based on available space. To choose a specific interval of time between ticks, set the optional `step` input.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/line-chart/line-chart-irregular-interval.4bdea29d.png)

Use the time axis component for data measured at irregular intervals in time.

### X and Y axis labels

In many cases, category and measure labels are sufficient to clearly indicate the units and intervals that a chart illustrates. When those labels aren't sufficient, supplement them with X and Y axis labels.

### Emphasized data series

To highlight one or two data series, use the `emphasized` input. For example, you can highlight a series if it is different from the others, such as an average, or if it is of special interest to a comparison, such as the performance of a new fundraising campaign. Don't emphasize more than 2 series on a chart. When you display multiple line charts together, don't emphasize a series on one chart to make it stand out against the other charts.

![undefined](https://sky.blackbaudcdn.net/skyuxapps/skyux/assets/img/guidelines/line-chart/line-chart-emphasized-series.0b501cc5.png)

Use emphasized data series to highlight a data series in comparison to the others on a line chart.

### Legend

If a line chart plots multiple series, you can display a legend to identify the series and complement the heading and subheading. For a single series, the heading already identifies the data, so the legend is redundant.

## Content

### Label lengths

Horizontal and vertical space is often at a premium, so strive to keep category labels short. Short labels prevent unwanted data visualization behavior. If you need to abbreviate dates or times, avoid abbreviations that require interpretation and follow the [abbreviation guidelines](../design/guidelines/content/dates-times.md#abbreviations).

### Data point and series recommendations

Data points

Best for longer sequences. We recommend 7-30 data points per series. Fewer than 7 points rarely establishes a trend of time, so we recommend a [bar chart](./chart-bar.md) instead. More than 30 points compresses labels, especially with a `category` scale type's regular intervals. Consider providing filters or aggregating to a coarser interval instead, such as weeks instead of days. You can also use `sky-chart-axis-category-time` to avoid labeling every data point on the category axis.

Series

Best for a small number of comparisons. We recommend 4 series or fewer. More than 4 series creates overlapping lines that can be difficult to trace, especially at card sizes. If you need more series, split data across multiple charts or let users select the series to display.

### Missing data

When a series has no value for a data point, supply `null` instead of `0` so that the chart renders a gap in the line instead of indicating a measured value of zero.

## Behavior and states

### Colors

Line charts will adapt to use the approved color palette automatically and should not be overwritten.

### Empty states

When no data is available, line charts display an empty state message.

### Chart grid

All charts have grids, and you can generally rely on the default grid options. By default, the chart calculates minimum and maximum values based on the values in the data series. In some cases, you may want to define minimum and maximum values, such as when you want a more direct comparison between two charts.

Also define minimum and maximum values when you want to ensure that grid values aren't constrained by the data being visualized.

### Category and measure labels

Category and measure labels clearly identify data in charts. Avoid abbreviations that require interpretation.

### Chart menu

The chart menu provides access to export controls and a screen-reader accessible data table.

## Related information

### Components

- [Bar chart](./chart-bar.md)

## Installation

NPM package

`@skyux/charts`[View in NPM](https://www.npmjs.com/package/@skyux/charts) | [View in GitHub](https://github.com/blackbaud/skyux/blob/main/libs/components/charts/src/lib/chart/chart.ts#L47)

Install with NPM

`npm install --save-exact @skyux/charts`

## SkyChart

Type: Component Preview

Selector: `sky-chart`

Provides a consistent heading, subheading, and layout wrapper for a chart.

### Inputs

#### `headingHidden: InputSignalWithTransform<boolean, unknown>`

Whether to hide the chart's heading.

#### `headingLevel: InputSignalWithTransform<SkyChartHeadingLevel, unknown>`

The semantic heading level in the document structure.

Default: `3`

#### `headingStyle: InputSignalWithTransform<SkyChartHeadingStyle, unknown>`

The heading [font style](../design/styles/typography.md#headings).

Default: `3`

#### `headingText: InputSignal<string>`

The text to display as the chart's heading.

#### `helpKey: InputSignal<string | undefined>`

A help key that identifies the global help content to display. When specified, a [help inline](./help-inline.md) button is placed beside the chart heading. Clicking the button invokes [global help](../learn/develop/global-help.md) as configured by the application.

#### `helpPopoverContent: InputSignal<string | TemplateRef<unknown> | undefined>`

The content of the help popover. When specified, a [help inline](./help-inline.md) button is added to the chart heading. The help inline button displays a [popover](./popover.md) when clicked using the specified content and optional title.

#### `helpPopoverTitle: InputSignal<string | undefined>`

The title of the help popover. This property only applies when `helpPopoverContent` is also specified.

#### `loading: InputSignalWithTransform<boolean, unknown>`

Whether the chart's data is being loaded. When `true`, a wait overlay covers the chart's content area, which reserves the default chart height while no plot is rendered. The heading and help button stay interactive.

Default: `false`

#### `subheadingText: InputSignal<string | undefined>`

The text to display as the chart's subheading.

## SkyChartAxisCategory

Type: Component Preview

Selector: `sky-chart-axis-category`

Defines the category axis of a chart. Its categories are shared by every series plotted against it, and each series' values align to them by index. Categories are spaced evenly. To space dates by the time between them, use `sky-chart-axis-category-time`.

### Inputs

#### `categories: InputSignal<readonly (string | number)[]>`

The categories shared by every series plotted against this axis. Each series' values are aligned to these categories by index.

#### `labelHidden: InputSignalWithTransform<boolean, unknown>`

Whether to hide the axis label.

#### `labelText: InputSignal<string>`

The text of the axis label.

## SkyChartAxisCategoryTime

Type: Component Preview

Selector: `sky-chart-axis-category-time`

Defines a category axis whose categories are dates. Unlike `sky-chart-axis-category`, which spaces categories evenly, it spaces them by the time between them. Supported only by line charts.

### Inputs

#### `categories: InputSignal<readonly string[]>`

The dates shared by every series plotted against this axis. Each series' values are aligned to these dates by index. Each date must be an ISO 8601 date or date-time string, such as `"2026-01-15"` or `"2026-01-15T10:30:00Z"`. A string without an offset is read in local time.

#### `labelHidden: InputSignalWithTransform<boolean, unknown>`

Whether to hide the axis label.

#### `labelText: InputSignal<string>`

The text of the axis label.

#### `timeStep: InputSignalWithTransform<number | undefined, unknown>`

The number of `timeUnit`s between labels, as a positive whole number. Labels that would overlap are skipped.

Default: `1`

#### `timeUnit: InputSignal<SkyChartTimeUnit>`

The unit of time between labels. It also sets how labels and tooltips format dates.

## SkyChartAxisValue

Type: Component Preview

Selector: `sky-chart-axis-value`

Defines the value axis of a chart, which scales the plotted series and formats their values in axis labels, tooltips, and the data table.

### Inputs

#### `currencyCode: InputSignal<string | undefined>`

The ISO 4217 currency code used when `format` is `currency`. When unset, currency values format as `USD`.

#### `digits: InputSignalWithTransform<number | undefined, unknown>`

The number of decimal places to display. When unset, the format's locale-aware default is used (for example, two places for most currencies).

#### `format: InputSignal<SkyChartValueFormat>`

How to format the axis values in axis labels, tooltips, and the data table. The `percent` format expects fractional values, so `0.25` displays as `25%`.

Default: `'number'`

#### `labelHidden: InputSignalWithTransform<boolean, unknown>`

Whether to hide the axis label.

#### `labelText: InputSignal<string>`

The text of the axis label.

#### `max: InputSignalWithTransform<number | undefined, unknown>`

The highest value to display on the axis. When unset, the axis scales to fit the plotted values.

#### `min: InputSignalWithTransform<number | undefined, unknown>`

The lowest value to display on the axis. When unset, the axis scales to fit the plotted values.

#### `scaleType: InputSignal<SkyChartValueScaleType>`

The scale type for the value axis.

Default: `'linear'`

## SkyChartLine

Type: Component Preview

Selector: `sky-chart-line`

Renders a line chart from a category axis, a value axis, and one or more series.

### Outputs

#### `dataPointClick: OutputRef<SkyChartDataPointClickArgs<SkyChartLineSeriesValue>>`

Fires when the user clicks a data point, or presses Enter or Space while a data point has focus.

## SkyChartLineSeries

Type: Component Preview

Selector: `sky-chart-line-series`

Defines a single series of values to plot on a line chart, aligned to the category axis by index.

### Inputs

#### `emphasized: InputSignalWithTransform<boolean, unknown>`

Whether to draw the line thicker so that it stands out from other series.

#### `labelText: InputSignal<string>`

The text that identifies this series in the legend and tooltips.

#### `values: InputSignal<readonly SkyChartLineSeriesValue[]>`

The values for this series, aligned to the category axis categories by index. A number renders a point on the line, and a `null` value renders a gap in the line and an empty cell in the data table.

## SkyChartLineSeriesValue

Type: Type alias Preview

A single value plotted by a line chart series: a number renders a point on the line, and `null` renders a gap in the line and an empty cell in the data table.

SkyChartLineSeriesValue - TypeScript

    type SkyChartLineSeriesValue = number | null

## SkyChartDataPointClickArgs

Type: Interface Preview

Describes the data point a user clicked, or activated with Enter or Space. `TValue` is the chart's series value type, such as `SkyChartBarSeriesValue`.

SkyChartDataPointClickArgs - TypeScript

    interface SkyChartDataPointClickArgs {
      category: string | number;
      categoryIndex: number;
      seriesIndex: number;
      seriesLabelText: string;
      value: NonNullable<TValue>;
    }

### Properties

#### `category: string | number`

The category the data point is plotted against.

#### `categoryIndex: number`

The index of the data point's category, in the order the categories are declared.

#### `seriesIndex: number`

The index of the data point's series, in the order the series are declared.

#### `seriesLabelText: string`

The label of the data point's series.

#### `value: NonNullable<TValue>`

The data point's value. A floating bar's value is a `[start, end]` tuple. Gaps (`null` values) cannot be clicked, so the value is never `null`.

## SkyChartHeadingLevel

Type: Type alias Preview

The allowed heading levels for charts, corresponding to the semantic heading levels in HTML.

SkyChartHeadingLevel - TypeScript

    type SkyChartHeadingLevel = 2 | 3 | 4 | 5

## SkyChartHeadingStyle

Type: Type alias Preview

The allowed heading styles for charts, corresponding to the font styles defined in the SKY UX design system.

SkyChartHeadingStyle - TypeScript

    type SkyChartHeadingStyle = 2 | 3 | 4 | 5

## SkyChartTimeUnit

Type: Type alias Preview

A unit of time for the labels on a time axis.

SkyChartTimeUnit - TypeScript

    type SkyChartTimeUnit = "millisecond" | "second" | "minute" | "hour" | "day" | "week" | "month" | "year"

## SkyChartValueFormat

Type: Type alias Preview

How a chart formats its numeric values in axis labels, tooltips, and the data table. The `percent` format expects fractional values, so `0.25` displays as `25%`.

SkyChartValueFormat - TypeScript

    type SkyChartValueFormat = "currency" | "number" | "percent"

## SkyChartValueScaleType

Type: Type alias Preview

The scale type for a chart value axis. Use `logarithmic` when values span several orders of magnitude; otherwise use the default `linear` scale. Note that the `logarithmic` scale cannot display zero or negative values.

SkyChartValueScaleType - TypeScript

    type SkyChartValueScaleType = "linear" | "logarithmic"

SKY UX test harnesses are built upon Angular CDK component harnesses. For more information see the [Angular CDK component harness documentation](https://material.angular.io/cdk/test-harnesses/overview).

## SkyChartLineHarness

Type: Class Preview

`import { SkyChartLineHarness } from '@skyux/charts/testing';`

Harness for interacting with a line chart component in tests.

### Methods

#### `getDataPoint(filters: SkyChartDataPointHarnessFilters): Promise<SkyChartDataPointHarness>`

Gets the harness for the data point that meets the given criteria. A pie chart's data points are its slices, and a slice's category is its label text.

#### Parameters

##### `filters: SkyChartDataPointHarnessFilters`

#### Returns

`Promise<SkyChartDataPointHarness>`

#### `getDataPoints(filters?: SkyChartDataPointHarnessFilters): Promise<SkyChartDataPointHarness[]>`

Gets the harnesses for the data points that meet the given criteria. Data points of hidden series and hidden pie slices are excluded.

#### Parameters

##### `filters?: SkyChartDataPointHarnessFilters`

#### Returns

`Promise<SkyChartDataPointHarness[]>`

#### `getLegendItem(filters: SkyChartLegendItemHarnessFilters): Promise<SkyChartLegendItemHarness>`

Gets the harness for the legend item that meets the given criteria. A bar or line chart renders its legend only when it has multiple series; a pie chart's legend lists one item per slice.

#### Parameters

##### `filters: SkyChartLegendItemHarnessFilters`

#### Returns

`Promise<SkyChartLegendItemHarness>`

#### `getLegendItems(filters?: SkyChartLegendItemHarnessFilters): Promise<SkyChartLegendItemHarness[]>`

Gets the harnesses for the legend items that meet the given criteria. A bar or line chart renders its legend only when it has multiple series; a pie chart's legend lists one item per slice.

#### Parameters

##### `filters?: SkyChartLegendItemHarnessFilters`

#### Returns

`Promise<SkyChartLegendItemHarness[]>`

#### `isChartRendered(): Promise<boolean>`

Whether the chart has rendered its plot. A bar or line chart renders once it is given a category axis, a value axis, and at least one series; a pie chart renders once it is given at least one slice.

#### Returns

`Promise<boolean>`

#### `SkyChartLineHarness.with(filters: SkyChartLineHarnessFilters): HarnessPredicate<SkyChartLineHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyChartLineHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyChartLineHarnessFilters`

#### Returns

`HarnessPredicate<SkyChartLineHarness>`

## SkyChartLineHarnessFilters

Type: Interface Preview

A set of criteria for filtering `SkyChartLineHarness` instances.

SkyChartLineHarnessFilters - TypeScript

    interface SkyChartLineHarnessFilters {
      dataSkyId?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

## SkyChartHarness

Type: Class Preview

`import { SkyChartHarness } from '@skyux/charts/testing';`

Harness for interacting with a chart component in tests. Query the plot's harness (for example, `SkyChartBarHarness`) with `queryHarness`.

### Methods

#### `clickHelpInline(): Promise<void>`

Clicks the help inline button.

#### Returns

`Promise<void>`

#### `getHeadingHidden(): Promise<boolean>`

Whether the chart's heading is hidden.

#### Returns

`Promise<boolean>`

#### `getHeadingLevel(): Promise<SkyChartHeadingLevel | undefined>`

Gets the semantic heading level of the chart's heading, or `undefined` when the heading is hidden.

#### Returns

`Promise<SkyChartHeadingLevel | undefined>`

#### `getHeadingStyle(): Promise<SkyChartHeadingStyle | undefined>`

Gets the font style of the chart's heading, or `undefined` when the heading is hidden.

#### Returns

`Promise<SkyChartHeadingStyle | undefined>`

#### `getHeadingText(): Promise<string | undefined>`

Gets the chart's heading text, or `undefined` when the heading is hidden.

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

#### `getSubheadingText(): Promise<string | undefined>`

Gets the chart's subheading text, or `undefined` when no subheading is displayed.

#### Returns

`Promise<string | undefined>`

#### `isLoading(): Promise<boolean>`

Whether the chart displays its loading wait indicator.

#### Returns

`Promise<boolean>`

#### `openDataTableModal(): Promise<SkyChartTableModalHarness>`

Opens the chart's data table modal from the chart's context menu and returns a harness for interacting with it. The context menu is available once the chart's plot has data to display.

#### Returns

`Promise<SkyChartTableModalHarness>`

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

#### `SkyChartHarness.with(filters: SkyChartHarnessFilters): HarnessPredicate<SkyChartHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyChartHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyChartHarnessFilters`

#### Returns

`HarnessPredicate<SkyChartHarness>`

## SkyChartHarnessFilters

Type: Interface Preview

A set of criteria for filtering `SkyChartHarness` instances.

SkyChartHarnessFilters - TypeScript

    interface SkyChartHarnessFilters {
      dataSkyId?: string | RegExp;
      headingText?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

#### `headingText?: string | RegExp`

Only find instances whose heading text matches the given value.

## SkyChartDataPointHarness

Type: Class Preview

`import { SkyChartDataPointHarness } from '@skyux/charts/testing';`

Harness for interacting with a chart data point (for example, a bar or a line point) in tests.

### Methods

#### `click(): Promise<void>`

Clicks the data point, which emits the chart's `dataPointClick` event.

#### Returns

`Promise<void>`

#### `getCategory(): Promise<string>`

Gets the category the data point is plotted against. On a time axis, the category is the formatted date as the data table shows it, such as `"Jan 17, 2026"`.

#### Returns

`Promise<string>`

#### `getSeriesLabelText(): Promise<string>`

Gets the label text of the data point's series.

#### Returns

`Promise<string>`

#### `SkyChartDataPointHarness.with(filters: SkyChartDataPointHarnessFilters): HarnessPredicate<SkyChartDataPointHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyChartDataPointHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyChartDataPointHarnessFilters`

#### Returns

`HarnessPredicate<SkyChartDataPointHarness>`

## SkyChartDataPointHarnessFilters

Type: Interface Preview

A set of criteria for filtering `SkyChartDataPointHarness` instances.

SkyChartDataPointHarnessFilters - TypeScript

    interface SkyChartDataPointHarnessFilters {
      category?: string | RegExp;
      seriesLabelText?: string | RegExp;
    }

### Properties

#### `category?: string | RegExp`

Only find instances whose category matches the given value. On a time axis, match the formatted date as the data table shows it, such as `"Jan 17, 2026"`.

#### `seriesLabelText?: string | RegExp`

Only find instances whose series label text matches the given value.

## SkyChartLegendItemHarness

Type: Class Preview

`import { SkyChartLegendItemHarness } from '@skyux/charts/testing';`

Harness for interacting with a chart legend item in tests. Each legend item represents a series and toggles that series' visibility when clicked.

### Methods

#### `click(): Promise<void>`

Clicks the legend item, which toggles the visibility of its series.

#### Returns

`Promise<void>`

#### `getLabelText(): Promise<string>`

Gets the label text of the series the legend item represents.

#### Returns

`Promise<string>`

#### `isSeriesVisible(): Promise<boolean>`

Whether the series the legend item represents is visible in the chart.

#### Returns

`Promise<boolean>`

#### `SkyChartLegendItemHarness.with(filters: SkyChartLegendItemHarnessFilters): HarnessPredicate<SkyChartLegendItemHarness>`

Gets a `HarnessPredicate` that can be used to search for a `SkyChartLegendItemHarness` that meets certain criteria.

#### Parameters

##### `filters: SkyChartLegendItemHarnessFilters`

#### Returns

`HarnessPredicate<SkyChartLegendItemHarness>`

## SkyChartLegendItemHarnessFilters

Type: Interface Preview

A set of criteria for filtering `SkyChartLegendItemHarness` instances.

SkyChartLegendItemHarnessFilters - TypeScript

    interface SkyChartLegendItemHarnessFilters {
      dataSkyId?: string | RegExp;
      labelText?: string | RegExp;
    }

### Properties

#### `dataSkyId?: string | RegExp`

Only find instances whose `data-sky-id` attribute matches the given value.

#### `labelText?: string | RegExp`

Only find instances whose label text matches the given value.

## SkyChartTableModalHarness

Type: Class Preview

`import { SkyChartTableModalHarness } from '@skyux/charts/testing';`

Harness for interacting with a chart's data table modal in tests. Open the modal with `SkyChartHarness.openDataTableModal`.

### Methods

#### `close(): Promise<void>`

Closes the data table modal.

#### Returns

`Promise<void>`

#### `getCategories(): Promise<string[]>`

Gets the categories, shown as the table's row headers. On a time axis, each category is the formatted date, such as `"Jan 17, 2026"`.

#### Returns

`Promise<string[]>`

#### `getCategoryLabel(): Promise<string>`

Gets the category axis label, shown as the table's corner header.

#### Returns

`Promise<string>`

#### `getEmphasizedSeriesLabels(): Promise<string[]>`

Gets the labels of the emphasized line series, whose values are shown in bold. Only line chart series can be emphasized.

#### Returns

`Promise<string[]>`

#### `getSeriesLabels(): Promise<string[]>`

Gets the series labels, shown as the table's column headers.

#### Returns

`Promise<string[]>`

#### `getValues(): Promise<string[][]>`

Gets the formatted values of the table's body as one array per category row, ordered to match the series labels.

#### Returns

`Promise<string[][]>`

## Code Examples

### Basic line chart

#### example.ts (primary file)

```typescript
import { Component } from '@angular/core';
import { SkyChart, SkyChartAxisCategory, SkyChartAxisValue, SkyChartLine, SkyChartLineSeries } from '@skyux/charts';

/**
 * @title Basic line chart
 */
@Component({
  selector: 'app-chart-line-basic-example',
  templateUrl: './example.html',
  imports: [SkyChart, SkyChartAxisCategory, SkyChartAxisValue, SkyChartLine, SkyChartLineSeries],
})
export class ChartsChartLineBasicExample {
  protected readonly years = [2010, 2011, 2012, 2013, 2014, 2015, 2016];
  protected readonly acquisitions = [10, 20, 15, 25, 22, 30, 28];
}
```

#### example.html

```html
<sky-chart data-sky-id="acquisitions-by-year" headingText="Acquisitions by year">
  <sky-chart-line data-sky-id="acquisitions-line">
    <sky-chart-axis-category labelText="Year" [categories]="years" />
    <sky-chart-axis-value labelText="Acquisitions" />
    <sky-chart-line-series labelText="Acquisitions by year" [values]="acquisitions" />
  </sky-chart-line>
</sky-chart>
```

#### example.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyChartHarness, SkyChartLineHarness } from '@skyux/charts/testing';
import { provideNoopSkyAnimations } from '@skyux/core';

import { ChartsChartLineBasicExample } from './example';

describe('Basic line chart example', () => {
  async function setupTest(): Promise<{
    fixture: ComponentFixture<ChartsChartLineBasicExample>;
    harness: SkyChartHarness;
  }> {
    TestBed.configureTestingModule({
      providers: [provideNoopSkyAnimations()],
    });

    const fixture = TestBed.createComponent(ChartsChartLineBasicExample);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const harness = await loader.getHarness(SkyChartHarness.with({ dataSkyId: 'acquisitions-by-year' }));

    return { fixture, harness };
  }

  it('should render the chart with the expected heading', async () => {
    const { harness } = await setupTest();

    await expectAsync(harness.getHeadingText()).toBeResolvedTo('Acquisitions by year');
  });

  it('should render the line chart plot', async () => {
    const { harness } = await setupTest();

    const lineHarness = await harness.queryHarness(SkyChartLineHarness.with({ dataSkyId: 'acquisitions-line' }));

    await expectAsync(lineHarness.isChartRendered()).toBeResolvedTo(true);
  });

  it('should expose the chart data through the data table modal', async () => {
    const { harness } = await setupTest();

    const dataTable = await harness.openDataTableModal();

    await expectAsync(dataTable.getCategoryLabel()).toBeResolvedTo('Year');
    await expectAsync(dataTable.getSeriesLabels()).toBeResolvedTo(['Acquisitions by year']);
    await expectAsync(dataTable.getCategories().then((categories) => categories.length)).toBeResolvedTo(7);

    await dataTable.close();
  });
});
```

### Line chart with asynchronously loaded data

#### example.ts (primary file)

```typescript
import { Component, input, resource } from '@angular/core';
import { SkyChart, SkyChartAxisCategory, SkyChartAxisValue, SkyChartLine, SkyChartLineSeries } from '@skyux/charts';
import { SkyButton } from '@skyux/forms';

interface ChartLineAsyncData {
  categories: string[];
  values: number[];
}

/**
 * @title Line chart with asynchronously loaded data
 */
@Component({
  selector: 'app-chart-line-async-example',
  templateUrl: './example.html',
  imports: [SkyButton, SkyChart, SkyChartAxisCategory, SkyChartAxisValue, SkyChartLine, SkyChartLineSeries],
})
export class ChartsChartLineAsyncExample {
  // Simulate network latency.
  public readonly delay = input(1200);

  // A real SPA might use `httpResource` to load remote data. While reloading,
  // the resource keeps its previous value, so the chart stays rendered
  // beneath the wait overlay.
  protected readonly donations = resource({
    params: () => ({ delay: this.delay() }),
    loader: ({ params }) => fetchDonationsFromServer(params.delay),
  });
}

/**
 * Simulates a server-side call that returns the chart's data after a delay.
 */
async function fetchDonationsFromServer(delay: number): Promise<ChartLineAsyncData> {
  await new Promise((resolve) => setTimeout(resolve, delay));

  return {
    categories: ['Q1', 'Q2', 'Q3', 'Q4'],
    values: [45, 72, 38, 90],
  };
}
```

#### example.html

```html
<sky-button
  class="sky-theme-margin-bottom-s"
  data-sky-id="reload-button"
  labelText="Reload data"
  [disabled]="donations.isLoading()"
  (buttonClick)="donations.reload()"
/>
<sky-chart data-sky-id="donations-by-quarter" headingText="Donations by quarter" [loading]="donations.isLoading()">
  @if (donations.value(); as data) {
  <sky-chart-line>
    <sky-chart-axis-category labelText="Quarter" [categories]="data.categories" />
    <sky-chart-axis-value format="currency" labelText="Donations" />
    <sky-chart-line-series labelText="Donations" [values]="data.values" />
  </sky-chart-line>
  }
</sky-chart>
```

#### example.spec.ts

```typescript
import { manualChangeDetection } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyChartHarness, SkyChartLineHarness } from '@skyux/charts/testing';
import { provideNoopSkyAnimations } from '@skyux/core';
import { SkyButtonHarness } from '@skyux/forms/testing';

import { ChartsChartLineAsyncExample } from './example';

describe('Async line chart example', () => {
  // The harness loader waits for the fixture to stabilize, which resolves the
  // example's simulated server call, so the chart is loaded by the time a
  // harness is returned. The delay is set to 0 to keep the test fast.
  async function setupTest(): Promise<{
    fixture: ComponentFixture<ChartsChartLineAsyncExample>;
    harness: SkyChartHarness;
  }> {
    TestBed.configureTestingModule({
      providers: [provideNoopSkyAnimations()],
    });

    const fixture = TestBed.createComponent(ChartsChartLineAsyncExample);
    fixture.componentRef.setInput('delay', 0);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    fixture.detectChanges();
    const harness = await loader.getHarness(SkyChartHarness.with({ dataSkyId: 'donations-by-quarter' }));

    return { fixture, harness };
  }

  it('should render the chart once the data resolves', async () => {
    const { harness } = await setupTest();

    await expectAsync(harness.getHeadingText()).toBeResolvedTo('Donations by quarter');
    await expectAsync(harness.isLoading()).toBeResolvedTo(false);
  });

  it('should show the loading state until the request resolves', async () => {
    TestBed.configureTestingModule({
      providers: [provideNoopSkyAnimations()],
    });

    const fixture = TestBed.createComponent(ChartsChartLineAsyncExample);
    fixture.componentRef.setInput('delay', 0);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    // Drive change detection manually so the CDK does not auto-stabilize the
    // fixture, which would resolve the simulated request before the loading
    // state can be observed.
    await manualChangeDetection(async () => {
      fixture.detectChanges();

      const harness = await loader.getHarness(SkyChartHarness.with({ dataSkyId: 'donations-by-quarter' }));

      await expectAsync(harness.isLoading()).toBeResolvedTo(true);

      // A pending timer keeps the zone unstable, so `whenStable` waits for the
      // simulated request to resolve without a fixed wall-clock delay.
      await fixture.whenStable();
      fixture.detectChanges();

      await expectAsync(harness.isLoading()).toBeResolvedTo(false);
    });
  });

  it('should reload the data when the reload button is clicked', async () => {
    const { fixture, harness } = await setupTest();
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const reloadButton = await loader.getHarness(SkyButtonHarness.with({ dataSkyId: 'reload-button' }));

    await expectAsync(reloadButton.getLabelText()).toBeResolvedTo('Reload data');
    await expectAsync(reloadButton.isDisabled()).toBeResolvedTo(false);

    // Drive change detection manually so the CDK does not auto-stabilize the
    // fixture, which would resolve the reload before the loading state can be
    // observed.
    await manualChangeDetection(async () => {
      await reloadButton.click();
      fixture.detectChanges();

      await expectAsync(harness.isLoading()).toBeResolvedTo(true);
      await expectAsync(reloadButton.isDisabled()).toBeResolvedTo(true);

      await fixture.whenStable();
      fixture.detectChanges();

      await expectAsync(harness.isLoading()).toBeResolvedTo(false);
      await expectAsync(reloadButton.isDisabled()).toBeResolvedTo(false);
    });
  });

  it('should render the line chart plot', async () => {
    const { harness } = await setupTest();

    const lineHarness = await harness.queryHarness(SkyChartLineHarness);

    await expectAsync(lineHarness.isChartRendered()).toBeResolvedTo(true);
  });

  it('should expose the loaded data through the data table modal', async () => {
    const { harness } = await setupTest();

    const dataTable = await harness.openDataTableModal();

    await expectAsync(dataTable.getCategoryLabel()).toBeResolvedTo('Quarter');
    await expectAsync(dataTable.getSeriesLabels()).toBeResolvedTo(['Donations']);
    await expectAsync(dataTable.getCategories()).toBeResolvedTo(['Q1', 'Q2', 'Q3', 'Q4']);
    await expectAsync(dataTable.getValues()).toBeResolvedTo([['$45.00'], ['$72.00'], ['$38.00'], ['$90.00']]);

    await dataTable.close();
  });
});
```

### Line chart with multiple series

#### example.ts (primary file)

```typescript
import { Component } from '@angular/core';
import { SkyChart, SkyChartAxisCategory, SkyChartAxisValue, SkyChartLine, SkyChartLineSeries } from '@skyux/charts';

/**
 * @title Line chart with multiple series
 */
@Component({
  selector: 'app-chart-line-multiple-series-example',
  templateUrl: './example.html',
  imports: [SkyChart, SkyChartAxisCategory, SkyChartAxisValue, SkyChartLine, SkyChartLineSeries],
})
export class ChartsChartLineMultipleSeriesExample {
  protected readonly years = [2010, 2011, 2012, 2013, 2014, 2015, 2016];
  protected readonly actual = [10, 20, 15, 25, 22, 30, 28];
  protected readonly target = [12, 18, 20, 22, 26, 28, 32];
}
```

#### example.html

```html
<sky-chart data-sky-id="actual-vs-target" headingText="Actual vs. target">
  <sky-chart-line>
    <sky-chart-axis-category labelText="Year" [categories]="years" />
    <sky-chart-axis-value labelText="Acquisitions" />
    <sky-chart-line-series labelText="Actual" [values]="actual" />
    <sky-chart-line-series labelText="Target" [values]="target" />
  </sky-chart-line>
</sky-chart>
```

#### example.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyChartHarness, SkyChartLineHarness } from '@skyux/charts/testing';
import { provideNoopSkyAnimations } from '@skyux/core';

import { ChartsChartLineMultipleSeriesExample } from './example';

describe('Multiple series line chart example', () => {
  async function setupTest(): Promise<{
    fixture: ComponentFixture<ChartsChartLineMultipleSeriesExample>;
    harness: SkyChartHarness;
  }> {
    TestBed.configureTestingModule({
      providers: [provideNoopSkyAnimations()],
    });

    const fixture = TestBed.createComponent(ChartsChartLineMultipleSeriesExample);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const harness = await loader.getHarness(SkyChartHarness.with({ dataSkyId: 'actual-vs-target' }));

    return { fixture, harness };
  }

  it('should render the chart with the expected heading', async () => {
    const { harness } = await setupTest();

    await expectAsync(harness.getHeadingText()).toBeResolvedTo('Actual vs. target');
  });

  it('should render the line chart plot', async () => {
    const { harness } = await setupTest();

    const lineHarness = await harness.queryHarness(SkyChartLineHarness);

    await expectAsync(lineHarness.isChartRendered()).toBeResolvedTo(true);
  });

  it('should expose both series through the data table modal', async () => {
    const { harness } = await setupTest();

    const dataTable = await harness.openDataTableModal();

    await expectAsync(dataTable.getCategoryLabel()).toBeResolvedTo('Year');
    await expectAsync(dataTable.getSeriesLabels()).toBeResolvedTo(['Actual', 'Target']);

    await dataTable.close();
  });
});
```

### Line chart with an emphasized series

#### example.ts (primary file)

```typescript
import { Component } from '@angular/core';
import { SkyChart, SkyChartAxisCategory, SkyChartAxisValue, SkyChartLine, SkyChartLineSeries } from '@skyux/charts';

/**
 * @title Line chart with an emphasized series
 */
@Component({
  selector: 'app-chart-line-emphasized-example',
  templateUrl: './example.html',
  imports: [SkyChart, SkyChartAxisCategory, SkyChartAxisValue, SkyChartLine, SkyChartLineSeries],
})
export class ChartsChartLineEmphasizedExample {
  protected readonly years = [2020, 2021, 2022, 2023, 2024, 2025, 2026];
  protected readonly annualFund = [42, 48, 45, 53, 58, 61, 67];
  protected readonly capitalCampaign = [30, 26, 34, 38, 35, 41, 39];
  protected readonly scholarships = [18, 22, 21, 25, 29, 27, 32];
}
```

#### example.html

```html
<sky-chart
  data-sky-id="donations-by-fund"
  headingText="Donations by fund"
  subheadingText="Annual fund compared with other funds"
>
  <sky-chart-line>
    <sky-chart-axis-category labelText="Year" [categories]="years" />
    <sky-chart-axis-value labelText="Donations (thousands)" />
    <sky-chart-line-series labelText="Annual fund" emphasized [values]="annualFund" />
    <sky-chart-line-series labelText="Capital campaign" [values]="capitalCampaign" />
    <sky-chart-line-series labelText="Scholarships" [values]="scholarships" />
  </sky-chart-line>
</sky-chart>
```

#### example.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyChartHarness, SkyChartLineHarness } from '@skyux/charts/testing';
import { provideNoopSkyAnimations } from '@skyux/core';

import { ChartsChartLineEmphasizedExample } from './example';

describe('Line chart with an emphasized series example', () => {
  async function setupTest(): Promise<{
    fixture: ComponentFixture<ChartsChartLineEmphasizedExample>;
    harness: SkyChartHarness;
  }> {
    TestBed.configureTestingModule({
      providers: [provideNoopSkyAnimations()],
    });

    const fixture = TestBed.createComponent(ChartsChartLineEmphasizedExample);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const harness = await loader.getHarness(SkyChartHarness.with({ dataSkyId: 'donations-by-fund' }));

    return { fixture, harness };
  }

  it('should render the chart with the expected heading and subheading', async () => {
    const { harness } = await setupTest();

    await expectAsync(harness.getHeadingText()).toBeResolvedTo('Donations by fund');
    await expectAsync(harness.getSubheadingText()).toBeResolvedTo('Annual fund compared with other funds');
  });

  it('should render the line chart plot', async () => {
    const { harness } = await setupTest();

    const lineHarness = await harness.queryHarness(SkyChartLineHarness);

    await expectAsync(lineHarness.isChartRendered()).toBeResolvedTo(true);
  });

  it('should expose every series through the data table modal', async () => {
    const { harness } = await setupTest();

    const dataTable = await harness.openDataTableModal();

    await expectAsync(dataTable.getSeriesLabels()).toBeResolvedTo(['Annual fund', 'Capital campaign', 'Scholarships']);
    await expectAsync(dataTable.getEmphasizedSeriesLabels()).toBeResolvedTo(['Annual fund']);

    await dataTable.close();
  });
});
```

### Line chart with gaps for missing values

#### example.ts (primary file)

```typescript
import { Component } from '@angular/core';
import {
  SkyChart,
  SkyChartAxisCategory,
  SkyChartAxisValue,
  SkyChartLine,
  SkyChartLineSeries,
  type SkyChartLineSeriesValue,
} from '@skyux/charts';

/**
 * @title Line chart with gaps for missing values
 */
@Component({
  selector: 'app-chart-line-gaps-example',
  templateUrl: './example.html',
  imports: [SkyChart, SkyChartAxisCategory, SkyChartAxisValue, SkyChartLine, SkyChartLineSeries],
})
export class ChartsChartLineGapsExample {
  protected readonly months = ['January', 'February', 'March', 'April', 'May', 'June', 'July'];

  // Null values render as gaps in the line and as empty cells in the
  // accessible data table.
  protected readonly donations: SkyChartLineSeriesValue[] = [1200, 1500, null, 1800, null, 2200, 2500];
}
```

#### example.html

```html
<sky-chart
  data-sky-id="donations-by-month"
  headingText="Donations by month"
  subheadingText="Months without data render as gaps in the line."
>
  <sky-chart-line>
    <sky-chart-axis-category labelText="Month" [categories]="months" />
    <sky-chart-axis-value format="currency" labelText="Donations" />
    <sky-chart-line-series labelText="Donations" [values]="donations" />
  </sky-chart-line>
</sky-chart>
```

#### example.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyChartHarness, SkyChartLineHarness } from '@skyux/charts/testing';
import { provideNoopSkyAnimations } from '@skyux/core';

import { ChartsChartLineGapsExample } from './example';

describe('Line chart with gaps example', () => {
  async function setupTest(): Promise<{
    fixture: ComponentFixture<ChartsChartLineGapsExample>;
    harness: SkyChartHarness;
  }> {
    TestBed.configureTestingModule({
      providers: [provideNoopSkyAnimations()],
    });

    const fixture = TestBed.createComponent(ChartsChartLineGapsExample);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const harness = await loader.getHarness(SkyChartHarness.with({ dataSkyId: 'donations-by-month' }));

    return { fixture, harness };
  }

  it('should render the chart with the expected heading', async () => {
    const { harness } = await setupTest();

    await expectAsync(harness.getHeadingText()).toBeResolvedTo('Donations by month');
  });

  it('should render the line chart plot', async () => {
    const { harness } = await setupTest();

    const lineHarness = await harness.queryHarness(SkyChartLineHarness);

    await expectAsync(lineHarness.isChartRendered()).toBeResolvedTo(true);
  });

  it('should render null values as empty cells in the data table', async () => {
    const { harness } = await setupTest();

    const dataTable = await harness.openDataTableModal();

    // One row per category; each row holds the single series' value.
    await expectAsync(dataTable.getValues().then((rows) => rows.map((row) => row[0]))).toBeResolvedTo([
      '$1,200.00',
      '$1,500.00',
      '',
      '$1,800.00',
      '',
      '$2,200.00',
      '$2,500.00',
    ]);

    await dataTable.close();
  });
});
```

### Line chart with a time axis

#### example.ts (primary file)

```typescript
import { Component } from '@angular/core';
import {
  SkyChart,
  SkyChartAxisCategoryTime,
  SkyChartAxisValue,
  SkyChartLine,
  SkyChartLineSeries,
  type SkyChartLineSeriesValue,
} from '@skyux/charts';

/**
 * @title Line chart with a time axis
 */
@Component({
  selector: 'app-chart-line-time-scale-example',
  templateUrl: './example.html',
  imports: [SkyChart, SkyChartAxisCategoryTime, SkyChartAxisValue, SkyChartLine, SkyChartLineSeries],
})
export class ChartsChartLineTimeScaleExample {
  protected readonly eventDates = [
    '2026-01-17',
    '2026-02-07',
    '2026-02-21',
    '2026-04-11',
    '2026-06-13',
    '2026-06-27',
    '2026-09-19',
    '2026-11-07',
  ];

  protected readonly attendance: SkyChartLineSeriesValue[] = [120, 95, 140, 210, 180, 260, 230, 310];
}
```

#### example.html

```html
<sky-chart
  data-sky-id="event-attendance"
  headingText="Event attendance"
  subheadingText="Events are spaced by date, so longer stretches between events show as wider gaps."
>
  <sky-chart-line>
    <sky-chart-axis-category-time labelText="Event date" timeUnit="month" [categories]="eventDates" />
    <sky-chart-axis-value labelText="Attendees" />
    <sky-chart-line-series labelText="Attendees" [values]="attendance" />
  </sky-chart-line>
</sky-chart>
```

#### example.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyChartHarness, SkyChartLineHarness } from '@skyux/charts/testing';
import { provideNoopSkyAnimations } from '@skyux/core';

import { ChartsChartLineTimeScaleExample } from './example';

describe('Line chart with a time axis example', () => {
  async function setupTest(): Promise<{
    fixture: ComponentFixture<ChartsChartLineTimeScaleExample>;
    harness: SkyChartHarness;
  }> {
    TestBed.configureTestingModule({
      providers: [provideNoopSkyAnimations()],
    });

    const fixture = TestBed.createComponent(ChartsChartLineTimeScaleExample);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const harness = await loader.getHarness(SkyChartHarness.with({ dataSkyId: 'event-attendance' }));

    return { fixture, harness };
  }

  it('should render the chart with the expected heading', async () => {
    const { harness } = await setupTest();

    await expectAsync(harness.getHeadingText()).toBeResolvedTo('Event attendance');
  });

  it('should render the line chart plot', async () => {
    const { harness } = await setupTest();

    const lineHarness = await harness.queryHarness(SkyChartLineHarness);

    await expectAsync(lineHarness.isChartRendered()).toBeResolvedTo(true);
  });

  it('should find a data point by its formatted date', async () => {
    const { harness } = await setupTest();

    const lineHarness = await harness.queryHarness(SkyChartLineHarness);
    const dataPoint = await lineHarness.getDataPoint({
      category: 'Apr 11, 2026',
    });

    await expectAsync(dataPoint.getCategory()).toBeResolvedTo('Apr 11, 2026');
  });

  it('should show each event date in full in the data table', async () => {
    const { harness } = await setupTest();

    const dataTable = await harness.openDataTableModal();

    await expectAsync(dataTable.getCategories()).toBeResolvedTo([
      'Jan 17, 2026',
      'Feb 7, 2026',
      'Feb 21, 2026',
      'Apr 11, 2026',
      'Jun 13, 2026',
      'Jun 27, 2026',
      'Sep 19, 2026',
      'Nov 7, 2026',
    ]);

    await dataTable.close();
  });
});
```

### Line chart value formats (number, currency, and percent)

#### example.ts (primary file)

```typescript
import { Component } from '@angular/core';
import { SkyChart, SkyChartAxisCategory, SkyChartAxisValue, SkyChartLine, SkyChartLineSeries } from '@skyux/charts';

/**
 * @title Line chart value formats (number, currency, and percent)
 */
@Component({
  selector: 'app-chart-line-value-format-example',
  templateUrl: './example.html',
  imports: [SkyChart, SkyChartAxisCategory, SkyChartAxisValue, SkyChartLine, SkyChartLineSeries],
})
export class ChartsChartLineValueFormatExample {
  protected readonly months = ['January', 'February', 'March', 'April', 'May', 'June', 'July'];
  protected readonly acquisitions = [10, 20, 15, 25, 22, 30, 28];
  protected readonly revenue = [1000, 2200, 1800, 2600, 2400, 3100, 2900];

  // Percent values are fractional, so 0.25 displays as 25%.
  protected readonly conversionRate = [0.1, 0.14, 0.12, 0.18, 0.16, 0.22, 0.2];
}
```

#### example.html

```html
<sky-chart
  class="sky-theme-margin-bottom-l"
  data-sky-id="acquisitions-by-month"
  headingText="Acquisitions by month"
  subheadingText="Number format: values display as plain, locale-aware numbers."
>
  <sky-chart-line>
    <sky-chart-axis-category labelHidden labelText="Month" [categories]="months" />
    <sky-chart-axis-value labelText="Acquisitions" />
    <sky-chart-line-series labelText="Acquisitions" [values]="acquisitions" />
  </sky-chart-line>
</sky-chart>

<sky-chart
  class="sky-theme-margin-bottom-l"
  data-sky-id="revenue-by-month"
  headingText="Revenue by month"
  subheadingText="Currency format: values display with the specified currency code (EUR)."
>
  <sky-chart-line>
    <sky-chart-axis-category labelHidden labelText="Month" [categories]="months" />
    <sky-chart-axis-value currencyCode="EUR" digits="0" format="currency" labelText="Revenue" />
    <sky-chart-line-series labelText="Revenue" [values]="revenue" />
  </sky-chart-line>
</sky-chart>

<sky-chart
  data-sky-id="conversion-rate-by-month"
  headingText="Conversion rate by month"
  subheadingText="Percent format: fractional values display as percentages, so 0.25 shows as 25%."
>
  <sky-chart-line>
    <sky-chart-axis-category labelText="Month" [categories]="months" />
    <sky-chart-axis-value format="percent" labelText="Conversion" />
    <sky-chart-line-series labelText="Conversion rate" [values]="conversionRate" />
  </sky-chart-line>
</sky-chart>
```

#### example.spec.ts

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { TestBed } from '@angular/core/testing';
import { SkyChartHarness, SkyChartLineHarness } from '@skyux/charts/testing';
import { provideNoopSkyAnimations } from '@skyux/core';

import { ChartsChartLineValueFormatExample } from './example';

describe('Value format line chart example', () => {
  function setupTest(): { loader: HarnessLoader } {
    TestBed.configureTestingModule({
      providers: [provideNoopSkyAnimations()],
    });

    const fixture = TestBed.createComponent(ChartsChartLineValueFormatExample);
    const loader = TestbedHarnessEnvironment.loader(fixture);

    return { loader };
  }

  it('should render every value format as a separate chart', async () => {
    const { loader } = setupTest();

    const numberChart = await loader.getHarness(SkyChartHarness.with({ dataSkyId: 'acquisitions-by-month' }));

    const currency = await loader.getHarness(SkyChartHarness.with({ dataSkyId: 'revenue-by-month' }));

    const percent = await loader.getHarness(SkyChartHarness.with({ dataSkyId: 'conversion-rate-by-month' }));

    await expectAsync(numberChart.getHeadingText()).toBeResolvedTo('Acquisitions by month');
    await expectAsync(currency.getHeadingText()).toBeResolvedTo('Revenue by month');
    await expectAsync(percent.getHeadingText()).toBeResolvedTo('Conversion rate by month');
  });

  it('should render each chart plot', async () => {
    const { loader } = setupTest();

    const charts = await loader.getAllHarnesses(SkyChartHarness);

    expect(charts.length).toBe(3);

    for (const chart of charts) {
      const lineHarness = await chart.queryHarness(SkyChartLineHarness);

      await expectAsync(lineHarness.isChartRendered()).toBeResolvedTo(true);
    }
  });

  it('should format each axis format in the data table modal', async () => {
    const { loader } = setupTest();

    const numberChart = await loader.getHarness(SkyChartHarness.with({ dataSkyId: 'acquisitions-by-month' }));

    const numberTable = await numberChart.openDataTableModal();

    await expectAsync(numberTable.getSeriesLabels()).toBeResolvedTo(['Acquisitions']);
    await expectAsync(numberTable.getValues().then((rows) => rows[0][0])).toBeResolvedTo('10');

    await numberTable.close();

    const currency = await loader.getHarness(SkyChartHarness.with({ dataSkyId: 'revenue-by-month' }));

    const currencyTable = await currency.openDataTableModal();

    await expectAsync(currencyTable.getSeriesLabels()).toBeResolvedTo(['Revenue']);

    await expectAsync(currencyTable.getValues().then((rows) => rows[0][0])).toBeResolvedTo('€1,000');

    await currencyTable.close();

    const percent = await loader.getHarness(SkyChartHarness.with({ dataSkyId: 'conversion-rate-by-month' }));

    const percentTable = await percent.openDataTableModal();

    await expectAsync(percentTable.getSeriesLabels()).toBeResolvedTo(['Conversion rate']);
    await expectAsync(percentTable.getValues().then((rows) => rows[0][0])).toBeResolvedTo('10%');

    await percentTable.close();
  });
});
```

### Line chart with clickable data points

#### example.ts (primary file)

```typescript
import { CurrencyPipe } from '@angular/common';
import { Component, signal } from '@angular/core';
import {
  SkyChart,
  SkyChartAxisCategory,
  SkyChartAxisValue,
  type SkyChartDataPointClickArgs,
  SkyChartLine,
  SkyChartLineSeries,
  type SkyChartLineSeriesValue,
} from '@skyux/charts';

/**
 * @title Line chart with clickable data points
 */
@Component({
  imports: [CurrencyPipe, SkyChart, SkyChartAxisCategory, SkyChartAxisValue, SkyChartLine, SkyChartLineSeries],
  selector: 'app-chart-line-data-point-click-example',
  templateUrl: './example.html',
})
export class ChartsChartLineDataPointClickExample {
  protected readonly months = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun'];
  protected readonly online = [12400, 13800, 15100, 14200, 16900, 18300];
  protected readonly inPerson = [9800, 8700, 10400, 11900, 11200, 12600];

  protected readonly selection = signal<SkyChartDataPointClickArgs<SkyChartLineSeriesValue> | undefined>(undefined);
}
```

#### example.html

```html
<sky-chart data-sky-id="monthly-donations" headingText="Monthly donations">
  <sky-chart-line (dataPointClick)="selection.set($event)">
    <sky-chart-axis-category labelText="Month" [categories]="months" />
    <sky-chart-axis-value currencyCode="USD" format="currency" labelText="Donations" />
    <sky-chart-line-series labelText="Online" [values]="online" />
    <sky-chart-line-series labelText="In person" [values]="inPerson" />
  </sky-chart-line>
</sky-chart>
<p aria-live="polite" class="sky-theme-margin-bottom-l" data-sky-id="selection">
  @if (selection(); as selection) { {{ selection.seriesLabelText }} donations in {{ selection.category }}: {{
  selection.value | currency: 'USD' }} } @else { Select a data point to see its details. }
</p>
```

#### example.spec.ts

```typescript
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { SkyChartHarness, SkyChartLineHarness } from '@skyux/charts/testing';
import { provideNoopSkyAnimations } from '@skyux/core';

import { ChartsChartLineDataPointClickExample } from './example';

describe('Line chart with clickable data points example', () => {
  async function setupTest(): Promise<{
    fixture: ComponentFixture<ChartsChartLineDataPointClickExample>;
    lineHarness: SkyChartLineHarness;
  }> {
    TestBed.configureTestingModule({
      providers: [provideNoopSkyAnimations()],
    });

    const fixture = TestBed.createComponent(ChartsChartLineDataPointClickExample);
    const loader = TestbedHarnessEnvironment.loader(fixture);
    const harness = await loader.getHarness(SkyChartHarness.with({ dataSkyId: 'monthly-donations' }));
    const lineHarness = await harness.queryHarness(SkyChartLineHarness);

    return { fixture, lineHarness };
  }

  function getSelectionText(fixture: ComponentFixture<ChartsChartLineDataPointClickExample>): string {
    const selection = (fixture.nativeElement as HTMLElement).querySelector('[data-sky-id="selection"]');

    return selection?.textContent?.trim() ?? '';
  }

  it('should prompt the user to select a data point', async () => {
    const { fixture } = await setupTest();

    expect(getSelectionText(fixture)).toBe('Select a data point to see its details.');
  });

  it('should show the details of the clicked data point', async () => {
    const { fixture, lineHarness } = await setupTest();

    const dataPoint = await lineHarness.getDataPoint({
      category: 'Jun',
      seriesLabelText: 'In person',
    });

    await dataPoint.click();

    expect(getSelectionText(fixture)).toBe('In person donations in Jun: $12,600.00');
  });

  it('should replace the details when another data point is clicked', async () => {
    const { fixture, lineHarness } = await setupTest();

    await (
      await lineHarness.getDataPoint({
        category: 'Jun',
        seriesLabelText: 'Online',
      })
    ).click();
    await (
      await lineHarness.getDataPoint({
        category: 'Jan',
        seriesLabelText: 'Online',
      })
    ).click();

    expect(getSelectionText(fixture)).toBe('Online donations in Jan: $12,400.00');
  });
});
```
