### Modes
<img src="./assets/images/modes.gif" width=450>

<table>
<tr>
    <td>Light</td>
    <td>Dark</td>
    <td>Amoled</sup></td>
  </tr>
    <tr>
    <td><img src="https://media.discordapp.net/attachments/1134177615964545024/1140270597381832774/image.png"></td>
    <td><img src="https://media.discordapp.net/attachments/1134177615964545024/1140270155205713920/image.png"></td>
    <td><img src="https://media.discordapp.net/attachments/1134177615964545024/1140270375956119623/image.png"></td>
  </tr>
</table>

### Palettes
<img src="./assets/images/palette.gif" width=450>

<table>
<tr>
    <td>Default</td>
    <td>Triadic</td>
    <td>Adjacent</sup></td>
  </tr>
    <tr>
    <td><img src="https://cdn.discordapp.com/attachments/1134177615964545024/1140342805013725244/image.png"></td>
    <td><img src="https://cdn.discordapp.com/attachments/1134177615964545024/1140342896525049866/image.png"></td>
    <td><img src="https://cdn.discordapp.com/attachments/1134177615964545024/1140342950262472776/image.png"></td>
  </tr>
</table>

### Json flag
Allows for dumping the schemes similarly to `--show-colors`, but in a
machine-readable format. Can dump hex, rgba, hsl, etc.

<details><summary>Result</summary>
<p>

```sh
matugen image <image> --json hex
```

```json
{
  "colors": {
    "amoled": {
      "background": "#000000",
      "error": "#ffb4ab",
      "error_container": "#93000a",
      "inverse_on_surface": "#303033",
      "inverse_primary": "#005ac1",
      "inverse_surface": "#e3e2e6",
      "on_background": "#e3e2e6",
      "on_error": "#690005",
      "on_error_container": "#ffb4ab",
      "on_primary": "#002e69",
      "on_primary_container": "#d8e2ff",
      "on_secondary": "#253048",
      "on_secondary_container": "#d8e2ff",
      "on_surface": "#e3e2e6",
      "on_surface_variant": "#c4c6d0",
      "on_tertiary": "#44244a",
      "on_tertiary_container": "#fed6ff",
      "outline": "#8e9099",
      "outline_variant": "#44474f",
      "primary": "#adc6ff",
      "primary_container": "#004494",
      "scrim": "#000000",
      "secondary": "#bbc6e4",
      "secondary_container": "#3b475f",
      "shadow": "#000000",
      "source_color": "#4285f4",
      "surface": "#000000",
      "surface_variant": "#0e1118",
      "tertiary": "#e5b8e8",
      "tertiary_container": "#5d3a62"
    },
    "dark": {
      "background": "#1b1b1f",
      "error": "#ffb4ab",
      "error_container": "#93000a",
      "inverse_on_surface": "#303033",
      "inverse_primary": "#005ac1",
      "inverse_surface": "#e3e2e6",
      "on_background": "#e3e2e6",
      "on_error": "#690005",
      "on_error_container": "#ffb4ab",
      "on_primary": "#002e69",
      "on_primary_container": "#d8e2ff",
      "on_secondary": "#253048",
      "on_secondary_container": "#d8e2ff",
      "on_surface": "#e3e2e6",
      "on_surface_variant": "#c4c6d0",
      "on_tertiary": "#44244a",
      "on_tertiary_container": "#fed6ff",
      "outline": "#8e9099",
      "outline_variant": "#44474f",
      "primary": "#adc6ff",
      "primary_container": "#004494",
      "scrim": "#000000",
      "secondary": "#bbc6e4",
      "secondary_container": "#3b475f",
      "shadow": "#000000",
      "source_color": "#4285f4",
      "surface": "#1b1b1f",
      "surface_variant": "#44474f",
      "tertiary": "#e5b8e8",
      "tertiary_container": "#5d3a62"
    },
    "light": {
      "background": "#fefbff",
      "error": "#ba1a1a",
      "error_container": "#ffdad6",
      "inverse_on_surface": "#f2f0f4",
      "inverse_primary": "#adc6ff",
      "inverse_surface": "#303033",
      "on_background": "#1b1b1f",
      "on_error": "#ffffff",
      "on_error_container": "#410002",
      "on_primary": "#ffffff",
      "on_primary_container": "#001a41",
      "on_secondary": "#ffffff",
      "on_secondary_container": "#0f1b32",
      "on_surface": "#1b1b1f",
      "on_surface_variant": "#44474f",
      "on_tertiary": "#ffffff",
      "on_tertiary_container": "#2d0e34",
      "outline": "#74777f",
      "outline_variant": "#c4c6d0",
      "primary": "#005ac1",
      "primary_container": "#d8e2ff",
      "scrim": "#000000",
      "secondary": "#535e78",
      "secondary_container": "#d8e2ff",
      "shadow": "#000000",
      "source_color": "#4285f4",
      "surface": "#fefbff",
      "surface_variant": "#e1e2ec",
      "tertiary": "#76517b",
      "tertiary_container": "#fed6ff"
    }
  },
  "colors_android": {
    "amoled": {
      "accent_surface": "#edf0ff",
      "color_accent_primary": "#d8e2ff",
      "color_accent_primary_variant": "#80aaff",
      "color_accent_secondary": "#d8e2ff",
      "color_accent_secondary_variant": "#a0abc8",
      "color_accent_tertiary": "#fed6ff",
      "color_accent_tertiary_variant": "#c89dcb",
      "color_background": "#000000",
      "color_background_floating": "#000000",
      "color_surface": "#101114",
      "color_surface_highlight": "#1b1b1f",
      "color_surface_variant": "#252629",
      "off_state": "#303033",
      "scrim_android": "#c7c6ca",
      "source_color": "#4285f4",
      "surface_header": "#1b1b1f",
      "text_color_primary": "#f2f0f4",
      "text_color_primary_inverse": "#1b1b1f",
      "text_color_secondary": "#c4c6d0",
      "text_color_secondary_inverse": "#46464a",
      "text_color_tertiary": "#8e9099",
      "text_color_tertiary_inverse": "#77777a",
      "text_primary_on_accent": "#1b1b1f",
      "text_secondary_on_accent": "#44474f",
      "under_surface": "#000000",
      "volume_background": "#000000"
    },
    "dark": {
      "accent_surface": "#edf0ff",
      "color_accent_primary": "#d8e2ff",
      "color_accent_primary_variant": "#80aaff",
      "color_accent_secondary": "#d8e2ff",
      "color_accent_secondary_variant": "#a0abc8",
      "color_accent_tertiary": "#fed6ff",
      "color_accent_tertiary_variant": "#c89dcb",
      "color_background": "#1b1b1f",
      "color_background_floating": "#1b1b1f",
      "color_surface": "#303033",
      "color_surface_highlight": "#525256",
      "color_surface_variant": "#46464a",
      "off_state": "#303033",
      "scrim_android": "#c7c6ca",
      "source_color": "#4285f4",
      "surface_header": "#46464a",
      "text_color_primary": "#f2f0f4",
      "text_color_primary_inverse": "#1b1b1f",
      "text_color_secondary": "#c4c6d0",
      "text_color_secondary_inverse": "#46464a",
      "text_color_tertiary": "#8e9099",
      "text_color_tertiary_inverse": "#77777a",
      "text_primary_on_accent": "#1b1b1f",
      "text_secondary_on_accent": "#44474f",
      "under_surface": "#000000",
      "volume_background": "#3b3b3f"
    },
    "light": {
      "accent_surface": "#edf0ff",
      "color_accent_primary": "#d8e2ff",
      "color_accent_primary_variant": "#005ac1",
      "color_accent_secondary": "#d8e2ff",
      "color_accent_secondary_variant": "#535e78",
      "color_accent_tertiary": "#fed6ff",
      "color_accent_tertiary_variant": "#76517b",
      "color_background": "#f2f0f4",
      "color_background_floating": "#faf9fd",
      "color_surface": "#faf9fd",
      "color_surface_highlight": "#ffffff",
      "color_surface_variant": "#e3e2e6",
      "off_state": "#303033",
      "scrim_android": "#c7c6ca",
      "source_color": "#4285f4",
      "surface_header": "#e3e2e6",
      "text_color_primary": "#1b1b1f",
      "text_color_primary_inverse": "#f2f0f4",
      "text_color_secondary": "#44474f",
      "text_color_secondary_inverse": "#c7c6ca",
      "text_color_tertiary": "#74777f",
      "text_color_tertiary_inverse": "#919094",
      "text_primary_on_accent": "#1b1b1f",
      "text_secondary_on_accent": "#44474f",
      "under_surface": "#000000",
      "volume_background": "#3b3b3f"
    }
  }
}
```
     
</p>
</details>

```sh
matugen --json <JSON> <other-arguments>
```

### Help
<img src="https://github.com/InioX/matugen/blob/main/assets/images/help.gif" width=450>

```sh
matugen -h
matugen --help
```

### Show colors
<img src="https://media.discordapp.net/attachments/1134177615964545024/1140373989294874764/image.png?width=837&height=684" width=300>

```sh
matugen --show-colors <other-arguments>
```

### Verbose mode
<img src="https://github.com/InioX/matugen/blob/main/assets/images/verbose.gif" width=450>

```sh
matugen -v <other-arguments>
```
     
### Generate from an image
<img src="https://github.com/InioX/matugen/blob/main/assets/images/image.gif" width=450>

```sh
# Dark mode
matugen image /path/to/wallpaper/ -m "dark"
# Light mode
matugen image /path/to/wallpaper/ -m "light"
# AMOLED/"pure dark" mode
matugen image /path/to/wallpaper/ -m "amoled"

```
Example:
```sh
matugen image ~/wall/snow.png -l
```
     
### Generate from a color
<img src="https://github.com/InioX/matugen/blob/main/assets/images/color.gif" width=450>

```sh
# Dark mode
matugen color hsl <hsl color> -m "dark"
# Light mode
matugen color hex <hex color> -m "light"
# AMOLED/"pure dark" mode
matugen color rgb <rgb color> -m "amoled"
```
Example:
```sh
matugen color hex "#ffbf9b"
matugen color rgb "rgb(63, 106, 171)" -m "light"
matugen color hsl "hsl(216.34, 45.75%, 45.88%)" -m "amoled"
```

### Creating templates
The template can be any file type, basic syntax for using colors is `prefix + {color}` (The default prefix is `@`, so the usage would be `@{color}`.

#### Keywords
If you want a specific scheme, you can use `@{primary.light.hex}`. All available modes/schemes can be found <a href="#usage">here</a>.

```css
@define-color primary @{primary}; /* Result: #ffb783 */
@define-color primary @{primary.hex}; /* Result: #ffb783 */
@define-color primary @{primary.rgb}; /* Result: rgb(255, 183, 131) */
@define-color primary @{primary.rgba}; /* Result: rgba(255, 183, 131, 255) */
@define-color primary @{primary.strip}; /* Result: ffb783 */
@define-color primary @{primary.hsl}; /* Result: hsl(25, 100%, 76%) */
@define-color primary @{primary.hsla}; /* Result: hsla(242.2, 49.4%, 67.45%, 1) */

@define-color primary @{background.light.hex}; /* Result: #fffbff */
@define-color primary @{background.dark.hex}; /* Result: #1e1b19 */
@define-color primary @{background.amoled.hex}; /* Result: #000000 */
```

You can get the source color (color used for generating colorscheme) by using:
```css
@import url("@{source_color}"); /* Result: #ffb783*/
```

You can also get the image (if it was provided) by using:
```css
@import url("@{image}"); /* Result: /home/ini/Downloads/wallpaper.jpg */
```
> **Note**
> If no image was provided, Matugen will just skip over the image keyword

#### Example of all the color keywords:
```rust
pub const COLORS: [&str; 46] = [
    "source_color",
    "primary",
    "primary_fixed",
    "primary_fixed_dim",
    "on_primary",
    "on_primary_fixed",
    "on_primary_fixed_variant",
    "primary_container",
    "on_primary_container",
    "secondary",
    "secondary_fixed",
    "secondary_fixed_dim",
    "on_secondary",
    "on_secondary_fixed",
    "on_secondary_fixed_variant",
    "secondary_container",
    "on_secondary_container",
    "tertiary",
    "tertiary_fixed",
    "tertiary_fixed_dim",
    "on_tertiary",
    "on_tertiary_fixed",
    "on_tertiary_fixed_variant",
    "tertiary_container",
    "on_tertiary_container",
    "error",
    "on_error",
    "error_container",
    "on_error_container",
    "surface",
    "on_surface",
    "on_surface_variant",
    "outline",
    "outline_variant",
    "shadow",
    "scrim",
    "inverse_surface",
    "inverse_on_surface",
    "inverse_primary",
    "surface_dim",
    "surface_bright",
    "surface_container_lowest",
    "surface_container_low",
    "surface_container",
    "surface_container_high",
    "surface_container_highest",
];

pub const COLORS_ANDROID: [&str; 26] = [
    "source_color",
    "color_accent_primary",
    "color_accent_primary_variant",
    "color_accent_secondary",
    "color_accent_secondary_variant",
    "color_accent_tertiary",
    "color_accent_tertiary_variant",
    "text_color_primary",
    "text_color_secondary",
    "text_color_tertiary",
    "text_color_primary_inverse",
    "text_color_secondary_inverse",
    "text_color_tertiary_inverse",
    "color_background",
    "color_background_floating",
    "color_surface",
    "color_surface_variant",
    "color_surface_highlight",
    "surface_header",
    "under_surface",
    "off_state",
    "accent_surface",
    "text_primary_on_accent",
    "text_secondary_on_accent",
    "volume_background",
    "scrim_android", // Should just be `scrim`, renamed so its not the same as `scrim` in `COLORS`
];
```
