This tag is modified version of standard [AnchorTagHelper](https://docs.microsoft.com/en-us/aspnet/core/mvc/views/tag-helpers/built-in/anchor-tag-helper), but it adds ambient route values.

## Syntax

Syntax is exactly the same as for standard `AnchorTagHelper`, only element name is `aa` instead of `a`. So instead of:

```html
<a asp-page="Edit">Edit</a>
```

use

```html
<aa asp-page="Edit">Edit</aa>
```

## How it works

Endpoint routing in newer versions of ASP.NET Core came with one big breaking change. In previous versions, ambient values were used for generating routes. So if your app was called using the `products/detail/{productId}` route template and you wanted to make link to edit page with template `products/edit/{productId}`, there was no need to specify the `productId` parameter. You could just use `<a asp-page="Edit">` or `return this.RedirectToPage("Edit")` within the details page and all parameters were taken care of automatically.

When you use endpoint routing - which is used by default in ASP.NET Core 3.0 - you always have to specify the route values. The change is explained in documentation article [Endpoint routing differences from earlier versions of routing](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/routing?view=aspnetcore-3.1#endpoint-routing-differences-from-earlier-versions-of-routing)

The Ambient Anchor Tag Helper will copy all incoming route parameters to outgoing collection, therefore mimicking the old behavior.

## The AmbientRedirectToPage extension method

The `aa` tag helper takes care just for generating links in views. If you use the `RedirectToPage` method to generate a redirect response from page viewmodel, it will use the new behavior.

The `Altairis.TagHelpers` library contains the `Altairis.TagHelpers.PageModelExtensions` static class with several overloads of new extension method `AmbientRedirectToPage`, which works exactly like the standard `RedirectToPage`, but copies the old route values to new collection.