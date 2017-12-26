Altairis Tag Helpers is a collection of Razor tag helpers for ASP.NET Core MVC or Razor Pages.

## Included Tag Helpers

* [GravatarTagHelper](GravatarTagHelper) - display [Gravatar](https://www.gravatar.com/) icon.
* [RolesTagHelper](RolesTagHelper) - conditionally display content based on user roles.
* [TimeTagHelper](TimeTagHelper) - smart time formatting.
* [TrimLengthTagHelper](TrimLengthTagHelper) - shorten long text.
* [VisibleTagHelper](VisibleTagHelper) - conditionally display content.

## Installation

The library is distributed as NuGet package `Altairis.TagHelpers`. You may install it using the following command from Package Manager Console:

    Install-Package Altairis.TagHelpers

Then register the tag helpers by adding the following line to `_ViewImports.cshtml` file:

    @addTagHelper *, Altairis.TagHelpers
