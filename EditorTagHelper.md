Tag helper replacement for `@Html.EditorForModel(...)` HTML helper.

## Syntax

```html
<editor asp-for="Model.Property" />
```

## Attributes

* **asp-for** - model expression pointing to property to be used for this control.
* **template-name** - allows for explicit specification of template name.

## Acknowledgements

This tag helper is heavily inspired by its namesake from [TagHelperPack](https://github.com/DamianEdwards/TagHelperPack) by Damian Edwards.