This tag helper will conditionally add an attribute to element, if a condition is met.

## Syntax

```html
<details conditional-attribute-name="open" conditional-attribute-state="@Model.OpenDetails">
    ...
</details>
```

## Attributes

* **conditional-attribute-name** - Attribute name.
* **conditional-attribute-value** - Attribute value; if omitted, attribute name is used as value (ie. `open="open"` above).
* **conditional-attribute-state** - Boolean value, determining if the attribute is to be added or not.

## Notes

Razor does not have easy support for attributes, whose mere presence (without value) means something. It's not possible to easily add them or not, based on model. Examples of those attributes include:

* `<input disabled />`
* `<input readonly />`
* `<details open>...</details>`

The only Razor native solution is to add condition outside the element, which is very impractical:

    @if(Model.OpenDetails) {
        <details open>
            ...
        </details>
    } else {
        <details>
            ...
        </details>
    }

This tag helper can conditionally add these attributes, with a given value. If value is not specified, it equals to attribute name, which is according to XHTML specification (where ie. `<details open="open">` is allowed).