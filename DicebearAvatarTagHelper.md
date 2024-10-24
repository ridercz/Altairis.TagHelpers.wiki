[DiceBear](https://www.dicebear.com/) is less know alternative to Gravatar. It does not allow uploading of custom images, but has multiple way to generate vector (SVG) images based on any seed (like hash of e-mail address, but anything can be used).

## Syntax

Use the `dicebear` element. There is single required parameter, `email`.

```html
<dicebear seed="HelloWorld" />
```

### Attributes

* **seed** _(required)_ - the data/seed to used to generate the image.
* **hash-seed** - if set to `true` (default), value of seed is hashed using SHA256 and Base16-encoded before being used. If set to `false`, the seed value is passed as is.
* **api-endpoint-base** - base URL for API endpoint, defaults to `https://api.dicebear.com/9.x/`.
* **sprites** _(required)_ - any of supported [icon styles](https://www.dicebear.com/styles/).
* **flip** - if set to `true`, the image is mirrored.
* **rotate** - rotate the image by given angle.
* **scale** - scale from 0 to 200%.
* **radius** - corner radius.
* **size** - default size (can be scaled).
* **background-color** - background color in `rrggbb` format or `transparent` (default).
* **translate-x** and **translate-y** - positioning of graphics within image in X or Y direction, from `-100` to `100`.
* **custom-params** - styles can have additional style-specific parameters, ie. clothing or accessories for the [pixel-art](https://www.dicebear.com/styles/pixel-art/) style. You can specify them here.

## Configuration

This tag helper can have defaults configured by injecting `IOptions<GravatarOptions>` using IoC/DI:

```cs
builder.Services.Configure<Altairis.TagHelpers.DicebearAvatarOptions>(options => {
    options.ApiEndpointBase = "https://my-custom-endpoint/api/";
    options.Size = 64;
});
```
