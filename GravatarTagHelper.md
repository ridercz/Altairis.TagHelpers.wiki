This helper displays the [Gravatar](https://www.gravatar.com/) icon.

## Syntax

Use the `gravatar` element. There is single required parameter, `email`.

```html
<gravatar email="someone@example.com" />
```

### Attributes

* **email** _(required)_ - e-mail address of user whose gravatar is to be displayed.
* **size** - gravatar size in pixels. Default size is 80 px.
* **default-image** - allows to specify custom default image. See notes below.
* **rating** - maximum allowed rating. May be `G` (default), `PG`, `R` or `X`.
* **force-default** - when set to `true` default image is used even when user has own image specified.

## Notes

Unless the `alt` attribute is specified, tag helper adds `alt="Gravatar"` to generated image.

### Default image values

By specifying `default-image` value you can customize the result returned when there is no gravatar image specified for given e-mail address. 

If left blank, the default image (Gravatar logo) is returned. Custom URL can be specified instead. The following special values are defined as constants on `GravatarDefaultImage` class:

* `Blank` - transparent PNG image.
* `IdentIcon` - a geometric pattern based on an email hash.
* `MonsterId` - a generated 'monster' with different colors, faces, etc.
* `MysteryMan` - a simple, cartoon-style silhouetted outline of a person (does not vary by email hash).
* `NotFound` - do not load any image if none is associated with the email hash, instead return an HTTP 404 (File Not Found) response.
* `Retro` - awesome generated, 8-bit arcade-style pixelated faces.
* `RoboHash` - a generated robot with different colors, faces, etc.
* `Wavatar` - generated faces with differing features and backgrounds.

## Configuration

Since version 1.11 can this tag helper be configured by injecting `IOptions<GravatarOptions>` using IoC/DI:

```cs
builder.Services.Configure<Altairis.TagHelpers.GravatarOptions>(options => {
    options.Size = 64;
    options.DefaultImage = GravatarDefaultImage.IdentIcon;
    options.Rating = GravatarRating.X;
    options.ForceDefault = false;
});
```