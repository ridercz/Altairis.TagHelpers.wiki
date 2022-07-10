This tag helper will limit the length of content of any element to given number of characters and will add ellipsis to the end.

## Syntax

```html
<div trim-length="10">This tewt will be shortened to 10 characters with ellipsis (&hellip;) at the end.</div>
```

## Attributes

* **trim-length** - maximum length of content in characters.
* **ellipsis-text** - text of the ellipsis added to the end, default `&hellip;` (&hellip;).

## Notes

The shortening is done with some small intelligence regarding end characters. Ie. if the shortened part will end with space, the space will be removed.

Do not use any HTML markup in the contents of element when using this tag helper, the results may be unpredicatble.