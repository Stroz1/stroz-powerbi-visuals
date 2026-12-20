# Power BI SVG KPI visuals

Copy-and-paste DAX measures that draw small SVG graphics (progress bars, bullet charts, sparklines, status icons, gauges, waterfalls…) inside Power BI tables and matrices. 20 graphics. No custom visuals, no add-ins, no external services.

Italiano: [README.it.md](README.it.md) · Guide: [Getting started](docs/getting-started.md) · [Guida rapida](docs/getting-started.it.md) · [Design principles](docs/design-principles.md)

> Status: v0.1. The graphics are designed and previewed; please test the measures in your Power BI Desktop and open an issue if something renders differently.

## The library

| # | Visual | Answers | Preview |
|---|---|---|---|
| 1 | [Progress bar](visuals/01-progress-bar) | How close am I to the target? | ![](visuals/01-progress-bar/preview.svg) |
| 2 | [Bullet](visuals/02-bullet) | Value vs target, with bands | ![](visuals/02-bullet/preview.svg) |
| 3 | [KPI + sparkline](visuals/03-kpi-sparkline) | Value, change and 12-month trend in one card | ![](visuals/03-kpi-sparkline/preview.svg) |
| 4 | [Mini columns](visuals/04-mini-columns) | Seasonality, last month highlighted | ![](visuals/04-mini-columns/preview.svg) |
| 5 | [Status](visuals/05-status) | On track / watch / critical (shape + text + colour) | ![](visuals/05-status/preview.svg) |
| 6 | [Variance badge](visuals/06-variance-badge) | % and absolute change vs previous period | ![](visuals/06-variance-badge/preview.svg) |
| 7 | [Gauge](visuals/07-gauge) | One number against one goal | ![](visuals/07-gauge/preview.svg) |
| 8 | [Dumbbell](visuals/08-dumbbell) | Previous vs current across rows | ![](visuals/08-dumbbell/preview.svg) |
| 9 | [Stacked bar](visuals/09-stacked-bar) | Composition of a total in one row | ![](visuals/09-stacked-bar/preview.svg) |
| 10 | [Ring](visuals/10-ring) | Compact progress, number in the centre | ![](visuals/10-ring/preview.svg) |
| 11 | [Win / loss](visuals/11-win-loss) | Better or worse than before, per month | ![](visuals/11-win-loss/preview.svg) |
| 12 | [Heat strip](visuals/12-heat-strip) | 12 months as 5 levels of intensity | ![](visuals/12-heat-strip/preview.svg) |
| 13 | [Lollipop](visuals/13-lollipop) | Ranking (top-N) in a table | ![](visuals/13-lollipop/preview.svg) |
| 14 | [Range bar](visuals/14-range-bar) | Value inside or outside a min-max band | ![](visuals/14-range-bar/preview.svg) |
| 15 | [Waterfall](visuals/15-waterfall) | From previous to current: rises and falls | ![](visuals/15-waterfall/preview.svg) |
| 16 | [Waffle](visuals/16-waffle) | 100 dots, as many lit as the percentage | ![](visuals/16-waffle/preview.svg) |
| 17 | [Pictogram](visuals/17-pictogram) | "x out of 10" with person icons | ![](visuals/17-pictogram/preview.svg) |
| 18 | [Histogram](visuals/18-histogram) | Where this row sits in the distribution (its bin highlighted) | ![](visuals/18-histogram/preview.svg) |
| 19 | [Box plot](visuals/19-box-plot) | Quartiles of all rows + a dot for this row | ![](visuals/19-box-plot/preview.svg) |
| 20 | [Segments](visuals/20-segments) | A bar cut in 10 steps (levels, stages) | ![](visuals/20-segments/preview.svg) |

## How it works in 30 seconds
1. Define three base measures: `[Value]`, `[Target]`, `[Previous]`.
2. Paste a `measure.dax` as a new measure.
3. Set *Data category* to **Image URL**.
4. Drop it in a table or matrix.

Full walkthrough with sample data: [docs/getting-started.md](docs/getting-started.md).

## Contributing
Ideas and fixes are welcome: open an issue or a pull request. Keep each visual self-contained (one `measure.dax`, one `preview.svg`) and follow the [design principles](docs/design-principles.md).

## License
[MIT](LICENSE) © Daniele Strozzieri. Use, change and share freely: just keep the copyright notice.
