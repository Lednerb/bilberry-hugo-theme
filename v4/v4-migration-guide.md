## v4 Migration Guide

**IMPORTANT** The Hugo version was bumped to `v0.171.2 extended`, which requires
[Dart Sass](https://gohugo.io/functions/css/sass/#dart-sass) to compile the theme's Sass files.
Therefore, you should upgrade Hugo and install Dart Sass in your local development environment and,
if necessary, in the corresponding deployment configuration file.

### Site Configuration File
Rename the site's configuration file from `config.toml` to `hugo.toml`.

### Theme Installation Options

Depending on your chosen theme installation option, replace the `theme` property with
the `module.imports.path` property in the `hugo.toml` file as follows:

```toml
[module]
  [[module.imports]]
    # Option 1 (recommended): adding the theme as a Hugo module
    path = "github.com/Lednerb/bilberry-hugo-theme/v4"

    # Options 2 and 3: cloning/copying the theme files
    # path = "bilberry-hugo-theme/v4"
```

### Top Navigation Bar

1. Remove the `excludeFromTopNav` variable from all content files in the `content/page` folder
   altogether.
2. Update front matter variables in the pages that are used to display menu items in the top
   navigation bar as follows:
   * Add the `menu` front matter variable by setting it to the `"topnav"` value: `menu: "topnav"`.
   * If you want to order displayed menu items, add the `weight` variable by setting it to a
     non-zero value, for instance, `weight: 10`. A menu item with a lower `weight` will be displayed
     first.

### Syntax Highlighting

No modifications are needed for posts with any existing code blocks. Syntax highlighting will work
the same as with the `v3` version. Please see the [Syntax Highlighting](README.md#syntax-highlighting) 
section in the `v4` **README** guide for customization options.

### Color and Font Customizations

In `v3`, color and font customizations were handled directly in the `assets/sass/_variables.scss`
file. In `v4`, the `_variables.scss` file no longer exists and such customization is done in the
`config.toml` by defining corresponding parameters from the `v4/assets/sass/theme.scss` file, for
example, `baseColor`, `headlineFont` etc. Therefore, any changes you made in `_variables.scss` file
should be ported to your site's configuration file `hugo.toml`. Read
the [Layouts, Colors and Fonts](README.md#layout-colors-and-fonts) section in the `v4` **README** guide for more details.

### Sass Expressions in Color Parameters

The theme's Sass files use the [Sass module system](https://sass-lang.com/documentation/at-rules/use/),
because Sass `@import` rules and global built-in functions such as `darken()` are deprecated and will
be removed in Dart Sass 3.0.0.

Plain color values in color parameters, for example `highlightColor = "#d35400"` or
`footerBackgroundColor = "rgba(#ffffff, 80)"`, need no change.

If a color parameter contains a Sass expression with a global color function, it still compiles,
but Dart Sass prints a deprecation warning on every build, and the expression will stop working with
Dart Sass 3.0.0. Replace the function with its
[`sass:color`](https://sass-lang.com/documentation/modules/color/) module equivalent, which is
available as `color`:

| Before | After |
| --- | --- |
| `darken(#f1f1f1, 60)` | `color.adjust(#f1f1f1, $lightness: -60%)` |
| `lighten($page-background-color, 5)` | `color.adjust($page-background-color, $lightness: 5%)` |
| `saturate(#5c8b59, 20)` | `color.adjust(#5c8b59, $saturation: 20%)` |
| `transparentize(#1d1f38, 0.9)` | `color.adjust(#1d1f38, $alpha: -0.9)` |
| `invert(#222)` | `color.invert(#222)` |

For example:

```toml
[params]
  # before
  dkLogoColor = "darken(#f1f1f1, 60)"
  # after
  dkLogoColor = "color.adjust(#f1f1f1, $lightness: -60%)"
```

If your site overrides any of the theme's Sass partials in `assets/sass/`, update them as well: each
partial now loads the theme variables with `@use 'theme-variables' as *;` and wraps its rules in a
`styles` mixin.

### Image Modal Zoom

The Magnific Popup plugin that provided a lightbox for displaying larger images was replaced with
the [DimBox](https://dimboxjs.com/) plugin. Also, the built-in Hugo's rendering of images added using standard markdown
annotation was overridden to accommodate the DimBox plugin and images with a figure caption. The
`v4` no longer supports the modal zoom for the images added using the raw HTML. The modal zoom may
work for such images if you enrich corresponding raw HTML elements with DimBox's attributes.   

### Hyperlink Image

Hyperlink images are no longer supported using the standard markdown. Instead, you should use the
`hyperlink-image` shortcode for that. 
See the ["Hyperlink Image"](https://github.com/Lednerb/bilberry-hugo-theme#hyperlink-image) section in the `v4` 
**README** for more details. Here is an [example](https://github.com/igor-baiborodine/bilberry-hugo-theme-sandbox/commit/b6881726c2d5580f1ca4c32a646ac3bb252e62f0) 
of such migration from the standard markdown to the `hyperlink-image` migration.
