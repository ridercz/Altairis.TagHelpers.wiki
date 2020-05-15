Altairis Tag Helpers is a collection of Razor tag helpers for ASP.NET Core MVC or Razor Pages.

## Included Tag Helpers

* [GravatarTagHelper](GravatarTagHelper) - display [Gravatar](https://www.gravatar.com/) icon.
* [RolesTagHelper](RolesTagHelper) - conditionally display content based on user roles.
* [TimeTagHelper](TimeTagHelper) - smart time formatting.
* [TrimLengthTagHelper](TrimLengthTagHelper) - shorten long text.
* [VisibleTagHelper](VisibleTagHelper) - conditionally display content.
* <sup>v1.2</sup> [ConfirmTagHelper](ConfirmTagHelper) - confirm click on link or button.
* <sup>v1.3</sup> [CheckboxListTagHelper](CheckboxListTagHelper) - select values using list of checkboxes or radio buttons.
* <sup>v1.4</sup> [AssemblyVersionTagHelper](AssemblyVersionTagHelper) - display entry assembly version.
* <sup>v1.5</sup> [AmbientAnchorTagHelper](AmbientAnchorTagHelper) - anchor tag helper with support for ambient route values.
* <sup>v1.7</sup> [CalendarTagHelper](CalendarTagHelper) - render a calendar with events.
* <sup>v1.8</sup> [DatalistTagHelper](DatalistTagHelper) - adds a `datalist` element with autocomplete items to `input`.

You may see these helpers in action in the [sample application](https://github.com/ridercz/Altairis.TagHelpers/blob/master/Altairis.TagHelpers.DemoApp/Pages/Index.cshtml).

## Installation

The library is distributed as NuGet package `Altairis.TagHelpers`. You may install it using the following command from Package Manager Console:

    Install-Package Altairis.TagHelpers

Then register the tag helpers by adding the following line to `_ViewImports.cshtml` file:

    @addTagHelper *, Altairis.TagHelpers
