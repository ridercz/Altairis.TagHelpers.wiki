This tag helper creates a `calendar` element which will render a calendar with events. The calendar respects the regional settings of application and use the proper names of days or months and the correct first day of week.

## Syntax

```html
<calendar class="calendar"
            date-begin="new DateTime(2020, 4, 1)"
            date-end="new DateTime(2020, 4, 30)"
            day-name-style="Full"
            events="this.Model.Events"
            general-date-format="d."
            new-month-date-format="d. MMMM"
            selected-days="this.Model.SelectedDays"></calendar>
```

## Attributes

* **date-begin** and **date-end** defines the range to be displayed. They can be arbitrary dates, however the calendar will display at least one full week.
* **day-name-style** may have following values:
    * `Full` (default) - full day name as defined in the current culture.
    * `Abbreviated` - abbreviated day name as defined in the current culture.
    * `Shortest` -  shortest day name as defined in the current culture.
    * `None` - the header with day names is not displayed.
* **events** - points to property containing events as `IEnumerable<CalendarEvent>` (see below).
* **general-date-format** - `DateTime` format string used to format the day number for general dates.
* **new-month-date-format** - `DateTime` format string used to format the day number for first day of month.
* **selected-days** - points to property containing selected days as `IEnumerable<DateTime>` (see below).

## Events

The calendar can display events that can be full day or not, can span multiple days etc. The event details are held in the `CalendarEvent` class, which has the following properties:

* `Id` (optional) - when present, will be propagated as `id` attribute of the event `li` element.
* `IsFullDay` - a `bool` value specifying of the event is a full day event. In such case the time part of dates is ignored.
* `DateBegin` - date (and optionally time) of beginning.
* `DateEnd` (optional) - date (and optionally time) of end. If not specified, full day event is supposed to last  one day and non-FDE does not have any end displayed.
* `Name` - event name displayed on calendar.
* `Description` - event description added as `title` attribute.
* `Href` - optional link.
* `CssClass` - CSS class
* `ForegroundColor` and `BackgroundColor` - although using inline styles is generally discouraged, here it may make sense, because one might want to specify totally arbitrary (and maybe user defined) colors of events.

## Appearance

The tag helper outputs appearance-neutral semantic HTML. CSS is used to control appearance.

![](CalendarTagHelper.png)

The calendar does NOT render a table and although table appearance can be achieved using flexbox and is in the [sample style](https://github.com/ridercz/Altairis.TagHelpers/tree/master/Altairis.TagHelpers.DemoApp/wwwroot/Styles), it's not the only way. For example, for small screens some kind of list display may make more sense.

## Calendar HTML 

The following is example of rendered Czech calendar HTML:

```html
<div class="calendar">
    <header>
        <div>pondělí</div>
        <div>úterý</div>
        <div>středa</div>
        <div>čtvrtek</div>
        <div>pátek</div>
        <div>sobota</div>
        <div>neděle</div>
    </header>
    <section class="week" data-week-number="14">
        <article class="extra">
            <header>30.</header>
        </article>
        <article class="extra">
            <header>31.</header>
        </article>
        <article>
            <header>1. dubna</header>
        </article>
        <article>
            <header>2.</header>
        </article>
        <article>
            <header>3.</header>
        </article>
        <article class="weekend">
            <header>4.</header>
        </article>
        <article class="weekend">
            <header>5.</header>
        </article>
    </section>
    <section class="week" data-week-number="15">
        <!-- Days as `article` elements -->
    </section>
    <!-- More weeks -->
</div>
```

The calendar itself is rendered as a `div`.

If not disabled using `day-name-style`, it contains `header` with weekday names.

Each week is represented with `section.week`.

Each day is `article` which may have the following classes assigned:

* `extra` - date outside of the specified range, displayed to make a full week.
* `weekend` - Saturday or Sunday.
* `selected` - marked in the `selected-days` property.
* `today` - current day.

Each day has a `header` containing the day name. Its format is specified by `general-date-format` and `new-month-date-format` attributes.

The day then can contain events.

## Events

Events are contained as items (`li`) of an unordered list (`ul`). The general HTML structure is as follows:

```html
<ul>
    <!-- Full day event -->
    <li class="full-day"><span>Full Day Event #2</span></li>
    <!-- Non-FDE widh beginning, end and a link -->
    <li>
        <time class="begin" datetime="2020-04-07T08:00:00">8:00</time>
        <time class="end" datetime="2020-04-07T10:00:00">10:00</time>
        <a href="https://www.altair.blog">Short event</a>
    </li>
</ul>
```

If the event is FDE, it has a `full-day` CSS class. Additional class can be specified using the `CalendarEvent.CssClass` property. The contents is either `a` or `span`, depending on if the `CalendarEvent.href` property contains value or not.

If the event is non-FDE, it may contain a combination of the following elements:

* `time.begin` if it begins on that day.
* `time.end` if it ends on that day.
* `span.middle` (with empty contents) if it does not begin nor end on that day.
* Either `a` or `span`, depending on if the `CalendarEvent.href` property contains value or not

## Using time provider

The tag helper is compatible with `TimeProvider` to provide current time. If not injected, `TimeProvider.System` is used.