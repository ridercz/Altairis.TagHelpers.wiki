This tag helper extends the `<time>` element to display date/time values in format depending on difference of the value and given time.

## Syntax

    <time value="@Model.SomeDateTimeProperty" null-text="Never"></time>

## Attributes

* **value** - the `DateTime` value to be displayed.
* Formatting attributes that take precedence over the configuration or default values:
  * **tooltip-format** - format string for the `title` (tooltip)
  * **general-format** - general format string
  * **today-format**, **yesterday-format**, **tomorrow-format** - format strings for special cases
  * **null-text** - text show when `value` is `null`.

## Notes

* Unless present, the HTML5 `datetime` attribute is generated automatically.
* Unless present, `title` attribute is added with `{0:D}, {0:T}` formatted value.
* If tag contents is empty, formatted value is added:
    * `n/a` if the date is not specified.
    * `today, {0:t}` if the date is _today_.
    * `yesterday, {0:t}` if the date is _yesterday_.
    * `tomorrow, {0:t}` if the date is _tomorrow_.
    * `{0:d}, {0:t}` for other dates.

## Configuration and Localization

This tag helper can be localized and configured by injecting `IOptions<TimeTagHelperOptions>` using IoC/DI:

    // Czech formatting
    services.Configure<Altairis.TagHelpers.TimeTagHelperOptions>(options => {
        options.NullDateFormatter = () => "nikdy";
        options.TodayDateFormatter = value => $"dnes, {value:t}";
        options.YesterdayDateFormatter = value => $"včera, {value:t}";
        options.TomorrowDateFormatter = value => $"zítra, {value:t}";
        options.GeneralDateFormatter = value => $"{value:d}, {value:t}";
        options.TooltipDateFormatter = value => $"{value:D}, {value:T}";
    });

## Using date provider

Since version 1.7, the tag helper is compatible with `IDateProvider` from [Altairis.Services.DateProvider](https://github.com/ridercz/Altairis.Services.DateProvider) library. If the `IDateProvider` is injected to IoC/DI, this tag helper will use it.