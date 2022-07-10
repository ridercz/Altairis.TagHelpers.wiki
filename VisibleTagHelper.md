## Syntax

```html
<div visible="false">...</div>
```

## Attributes

This tag helper can be used on any element (ie. `div`, as seen above).

* `visible` - boolean value indicating if the element and its contents should be visible.

## Notes

When set to `false`, this tag helper will hide its element. Instead of:

    @if(Model.SomeBooleanProperty) {
        <div>This is displayed only when SomeBooleanProperty is true.</div>
    }

use:

```html
<div visible="Model.SomeBooleanProperty">This is displayed only when SomeBooleanProperty is true.</div>
```