# Power BI SVG KPI visuals

Copy-and-paste DAX measures that draw small SVG graphics (progress bars, bullet charts, sparklines, status icons, gauges…) inside Power BI tables and matrices. No custom visuals, no add-ins, no external services.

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
