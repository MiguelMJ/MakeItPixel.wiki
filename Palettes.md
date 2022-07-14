Palettes are discrete sets of colors used for color quantization.

<strong>Table of contents</strong>

<!-- TOC -->

- [Palette literals](#palette-literals)
- [Auto-generated palettes](#auto-generated-palettes)
  - [Color schemes](#color-schemes)
    - [Mono](#mono)
    - [Complementary](#complementary)
    - [Analogous](#analogous)
    - [Triadic](#triadic)
    - [Split complementary](#split-complementary)
    - [Rectangle](#rectangle)
    - [Square](#square)
  - [Add darker and brighter tones](#add-darker-and-brighter-tones)
    - [Single spectre](#single-spectre)
    - [Separate spectres](#separate-spectres)
    - [Spectre tuning](#spectre-tuning)
  - [Visualizing generated palettes](#visualizing-generated-palettes)

<!-- /TOC -->

## Palette literals

You can set a palette literally as an array of color hex codes:
```json
{
    "palette": [
        "#264653",
        "#2a9d8f",
        "#e9c46a",
        "#e9c46a",
        "#f4a261",
        "#e76f51",
    ]
}
```
_Note: The `#` character is optional before the hex code._

Here's an image with the colors of this palette:

<p align="center">

<img height="120px" alt="palette" src="img/example_palette_01.png">

</p>

## Auto-generated palettes

MakeItPixel can also generate a palette given a reference color and a set of parameters. 

```json
{
    "palette": {
        "main": "#0000ff",
        "scheme": "analogous",
        "spectre": "complete",
        "inter": 3,
        "disparity": 0.85
    }
}
```

The generation takes two steps:

1. Choosing the base colors for the palette.
2. Creating a spectre with darker and brighter tones.

### Color schemes

Given the reference color in the **`palette.main`** parameter, the rest of base colors are generated according to the selected [color scheme](https://en.wikipedia.org/wiki/Color_scheme) in **`palette.scheme`**.

#### Mono
`"mono"`

Use a single color for the palette.

![](img/scheme_examples/mono.png)

#### Complementary
`"complementary"`

The complementary color is the one that's on the opposite side of the chromatic wheel.

![](img/scheme_examples/complementary.png)


#### Analogous
`"analogous"`

Analogous colors have a similar hue.

![](img/scheme_examples/analogous.png)


#### Triadic
`"triadic"`

Triadic colors are equidistant in the chromatic wheel.

![](img/scheme_examples/triadic.png)


#### Split complementary
`"split_complementary"`

Take two analogous colors to the complementary one.

![](img/scheme_examples/split_complementary.png)


#### Rectangle
`"rectangle"`

Colors that make a rectangle in the chromatic wheel.

![](img/scheme_examples/rectangle.png)

#### Square
`"square"`

Colors that make a square in the chromatic wheel.

![](img/scheme_examples/square.png)

### Add darker and brighter tones

Having base colors, there are two options to get darker and brighter values, using the **`palette.spectre`**.

#### Single spectre
`"linear"`

Adds darker tones for the darker base color and brighter tones for the brighter one.

![](img/scheme_examples/linear.png)

#### Separate spectres
`"complete"`

Adds darker and brighter tones for each base color.

![](img/scheme_examples/complete.png)

#### Spectre tuning

With the **`palette.disparity`** and **`palette.inter`** parameters you can customize the maximum distance to the brightest and darkest tones, and the aproximate amount of intermediate values.

A disparity value of 0 leaves the base colors alone and a value of 1 includes pure black and white in the palette.

| inter \ disparity |  0 | 0.5 | 1 |
|---:|:---:|:---:|:---:|
| 0 | ![](img/scheme_examples/mono.png) | ![](img/scheme_examples/mono_0.5_0.png) | ![](img/scheme_examples/mono_1_0.png) |
| 1 | ![](img/scheme_examples/mono.png) | ![](img/scheme_examples/mono_0.5_1.png) | ![](img/scheme_examples/mono_1_1.png) |
| 2 | ![](img/scheme_examples/mono.png) | ![](img/scheme_examples/mono_0.5_2.png) | ![](img/scheme_examples/mono_1_2.png) |

### Visualizing generated palettes

You can use the `-p, --palette PATH` option to create an image with the palette. In fact, the images used in this page to illustrate each concept have been generated using this option.

Example:
```bash
./makeitpixel --palette my_palette.png -x '
{
    "palette": {
        "main": "#0000ff",
        "scheme": "mono",
        "inter": 2,
        "disparity": 1
    }
}
' 
```