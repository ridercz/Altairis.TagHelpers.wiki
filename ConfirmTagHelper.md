This tag helper will ask user to commit their action using the JavaScript `window.confirm` message box.

## Syntax

```html
<a href="/logout" confirm-message="Do you really want to logout?">Logout</a>
```

## Attributes

* **confirm-message** - The confirmation message to be displayed.

## Notes

Applies to the following HTML elements: `a`, `button`, `input[type=submit]`, `input[type=button]` and `input[type=reset]`.
