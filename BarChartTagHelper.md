This collection of tag helpers will display bar charts using semantic HTML and CSS.

## Syntax

Basic syntax example:

```html
<bar-chart>
    <bar label="Excellent" value="50" />
    <bar label="Very good" value="40" />
    <bar label="Good" value="30" />
    <bar label="Satisfactory" value="20" />
    <bar label="Fail" value="10" />
</bar-chart>
```

Custom bar colors, stacked chart, title and customized data table:

```html
<bar-chart stacked="true">
    <title>My chart</title>
    <data-table values-format-string="0.0" 
                percent-format-string="0.0 %" 
                total-text="Total" />
    <bar label="Red" value="30.123" color="#f00" />
    <bar label="Green" value="20.456" color="#0f0" />
    <bar label="Blue" value="10.789" color="#00f" />
</bar-chart>
```

## Elements

### `<bar-chart>`

This is container element which will be rendered as `<figure>` in HTML. It has the following attributes, all optional:

* `aria-label` - the aria-label used for the chart container when no title is present.
* `show-labels` - when `true`, labels are shown in the chart output.
* `stacked` - when `true`, bar segments are rendered stacked horizontally inside the same container (each bar's width represents its portion of the total). When `false`, each bar's width is relative to the maximum series value.
* `value-table-aria-label` - the `aria-label` used for the data table when no title is present.

### `<bar>`

Each chart has to have at least one bar element, representing single data point. Attributes:

* `class` - optional CSS class for the bar.
* `color` - optional HTML color (`#rgb` or `#rrggbb` or named color).
* `label` - required label (data point name).
* `value` - required value (data point value). Non-negative decimal number.

### `<title>`

Title of the chart, to be rendered as `<figcaption>`. It has optional attribute `position`, which can be either `top` (default) or `bottom` and specifies if the `<figcaption>` would be in code placed before or after the bars.

## `<data-table>`

* `percent-format-string` - optional, standard or custom numeric format string. If present, percentage column will be added to the table.
* `position` - optional, `top` or `bottom` (default). Specifies if the data table would be in code placed before or after the bars.
* `total-format-string` - optional, standard or custom numeric format string.
* `total-text` - optional, text to be added as label for total column.

## CSS styles

For chart to work properly, certain CSS styles are required. This is the recommended SCSS code from sample application.

SCSS variable      | Meaning
------------------ | -------
`$BarColors`       | List of default colors of bars, top to bottom. Can contain as many colors as needed.
`$BarHeight`       | Height of single bar.
`$LabelFg`         | Value label foreground color.
`$LabelBg`         | Value label background color.
`$ChartBackground` | Chart area background color.
`$BorderColor`     | Border color for chart area and table total.

```scss
$BarColors: (#009900, #66cc00, #ddcc00, #cc6600, #cc0000);
$BarHeight: 30px;
$LabelFg: #000000;
$LabelBg: rgba(255,255,255,0.25);
$ChartBackground: #f5f5f5;
$BorderColor: #ccc;

figure.bar-chart {
    background-color: $ChartBackground;
    border: 1px solid $BorderColor;
    box-sizing: border-box;
    padding: 5px 10px;

    figcaption {
        text-align: center;
        line-height: $BarHeight;
    }

    > div {
        box-sizing: border-box;
        height: $BarHeight;
        line-height: $BarHeight;
        margin: 5px 0;

        label {
            font-size: 80%;
            padding: 3px;
            border-radius: 3px;
            margin-left: 10px;
            background-color: $LabelBg;
            color: $LabelFg;
            line-height: $BarHeight;
            overflow-x: visible;
            white-space: nowrap;
        }

        /* Default colors on the parent bars; inline background-color on the div will override */
        @for $i from 1 through length($BarColors) {
            &:nth-of-type(#{$i}) {
                background-color: nth($BarColors, $i);
            }
        }
    }

    aside {
        label {
            margin-right: 2ex;
            line-height: $BarHeight;

            span {
                margin-right: 1ex;
            }

            @for $i from 1 through length($BarColors) {
                &:nth-of-type(#{$i}) span {
                    color: nth($BarColors, $i);
                }
            }
        }
    }

    table {
        margin: 0 auto;
        font-size: 80%;

        th {
            text-align: left;

            span {
                margin-right: 1ex;
            }
        }

        @for $i from 1 through length($BarColors) {
            tr:nth-child(#{$i}) th span {
                color: nth($BarColors, $i);
            }
        }

        td {
            text-align: right;
            padding-left: 2ex;
        }

        tfoot {
            td, th {
                border-top: 1px solid $BorderColor;
            }
        }
    }
}
```