**Altairis Tag Helpers** is a collection of Razor tag helpers for ASP.NET Core MVC or Razor Pages.

## Included Tag Helpers

Name | Since version | Description
---- | ------------: | -----------
[AmbientAnchorTagHelper](AmbientAnchorTagHelper) | 1.5 | Anchor tag helper with support for ambient route values.
[AssemblyVersionTagHelper](AssemblyVersionTagHelper) | 1.4 | Display entry assembly version.
[BarChartTagHelper](BarChartTagHelper) | 2.1 | Semantic HTML bar chart
[CalendarTagHelper](CalendarTagHelper) | 1.7 | Render a calendar with events.
[CheckboxListTagHelper](CheckboxListTagHelper) | 1.3 | Select values using list of checkboxes or radio buttons.
[ConditionalAttributeTagHelper](ConditionalAttributeTagHelper) | 1.15 | Conditionally adds an attribute.
[ConfirmTagHelper](ConfirmTagHelper) | 1.2 | Confirm click on link or button.
[DatalistTagHelper](DatalistTagHelper) | 1.8 | Add a `datalist` element with autocomplete items to `input`.
[DicebearAvatarTagHelper](DicebearAvatarTagHelper) | 1.12 | Display [DiceBear](https://www.dicebear.com/) avatar.
[EditorTagHelper](EditorTagHelper) | 1.12 | Tag helper version of `@Html.EditorFor`.
[GravatarTagHelper](GravatarTagHelper) | 1.0 | Display [Gravatar](https://www.gravatar.com/) icon.
[RolesTagHelper](RolesTagHelper) | 1.0 | Conditionally display content based on user roles.
[TimeTagHelper](TimeTagHelper) | 1.0 | Smart time formatting.
[TrimLengthTagHelper](TrimLengthTagHelper) | 1.0 | Shorten long text.
[VisibleTagHelper](VisibleTagHelper) | 1.0 | Conditionally display content.

You may see these helpers in action in the [sample application](https://github.com/ridercz/Altairis.TagHelpers/blob/master/Altairis.TagHelpers.DemoApp/).

## Installation

The library is distributed as NuGet package `Altairis.TagHelpers`. You may install it using the following command from Package Manager Console:

    Install-Package Altairis.TagHelpers

Then register the tag helpers by adding the following line to `_ViewImports.cshtml` file:

    @addTagHelper *, Altairis.TagHelpers
