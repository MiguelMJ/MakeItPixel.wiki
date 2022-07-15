<strong>Table of contents</strong>

<!-- TOC -->

- [Step 1. Scaling](#step-1-scaling)
- [Step 2. Color quantization](#step-2-color-quantization)
  - [What is color quantization?](#what-is-color-quantization)
    - [Limiting the amount of bits](#limiting-the-amount-of-bits)
    - [Providing a palette](#providing-a-palette)
  - [Dithering](#dithering)
    - [Error propagation](#error-propagation)
    - [Ordered dithering](#ordered-dithering)
- [Examples](#examples)

<!-- /TOC -->

# Step 1. Scaling

The first step to make an image look like pixel art is, well, to pixelize an image, to lower its resolution. You can use the **`width`** and **`height`** parameters to adjust the maximum size of an image. MakeItPixel always keeps the ratio of the image. 

||||
|:-:|:-:|:-:|
|![](img/scaling_examples/128.png) <br> 128x128 | ![](img/scaling_examples/64.png) <br> 64x64 |![](img/scaling_examples/32.png) <br> 32x32

Obviously, downscaling an image results in a loss of visual information, so MakeItPixel offers the **`select_pixel`** parameter to set the criterion for choosing each pixel from the original image. 

|||
|:-:|:-:|
| ![](img/scaling_examples/min.png) <br> minimum | ![](img/scaling_examples/max.png) <br> maximum |
| ![](img/scaling_examples/med.png) <br> median | ![](img/scaling_examples/avg.png) <br> average |

While  the median and the average are very similar, you will notice the difference in the edges, which are more defined using the median.

# Step 2. Color quantization
## What is color quantization?

The usual color space consists on three channels: red, green and blue (RGB) with 256 possible values for each one. The huge amount of combination of the values of these channels make the possible colors for a pixel. However, **pixel art usually uses a limited set of colors**, so after downscaling an image, MakeItPixel applies color quantization to reduce the color space of an image.

You can specify a method for color quantization with the **`quantization`** parameter.

### Limiting the amount of bits
**`"bit1"`**, **`"bit2"`**, **`"bit3"`**, etc.

Each channel of RGB is represented with 8 bits (that's the reason for 256 possible values per channel), so a way of reducing the color space is removing bits for representation.


| | |
|:---:|:---:|
| ![](img/quant_examples/bit8.png) <br>8 bits per channel (256^3 colors)| ![](img/quant_examples/bit3.png) <br> 3 bits per channel (512 colors) |
| ![](img/quant_examples/bit2.png) <br> 2 bits per channel (56 colors) | ![](img/quant_examples/bit1.png) <br> 1 bit per channel (8 colors) |

### Providing a palette
**`"closest_rgb"`**, **`"closest_gray"`**.

One could just provide directly a palette (see [Palettes](Palettes)), and then replace each pixel with the most similar color in it. Sometimes, the colors of a palette will be very different from the original ones. In this case, is better to use replace each pixel with the color with the closest gray value, instead.

Here you have a comparison of how different palettes work better with different methods.

|Palette \ Strategy| Closest RGB | Closest gray |
|-|-|-|
| ![](img/quant_examples/pq_example1.png) | ![](img/quant_examples/closest_rgb1.png) | ![](img/quant_examples/closest_gray1.png) |
| ![](img/quant_examples/pq_example2.png) | ![](img/quant_examples/closest_rgb2.png) | ![](img/quant_examples/closest_gray2.png) |

## Dithering

But, once more, the process of color quantization implies a loss of visual information that we can try to compensate. Dithering is a technique that applies noise in a small scale to prevent the loss of large scale patterns. MakeItPixel offers different options for parametrization with an object **`dithering`** in the configuration.

Use **`dithering.method`** to set the dithering method to use.

### Error propagation 

`"floydsteinberg"`

The Floyd-Steinberg algorithm propagates the error produced by the quantization, resulting in faithful, somewhat chaotic, result.

| No dithering | Floyd-Steinberg algorithm |
|-|-|
| ![](img/quant_examples/bit2.png) | ![](img/quant_examples/floydsteinberg2.png) |
| ![](img/quant_examples/closest_rgb1.png) | ![](img/quant_examples/floydsteinberg1.png) |

### Ordered dithering
`"ordered"`

A more aesthetic option is to use matrices with patterns to offset the pixels before quantization, resulting in fact in a more artificial looking dithering.

There are several matrices to use in the **`dithering.matrix`** parameter:`"Horizontal2"`, `"Horizontal4"`, `"Vertical2"`, `"Vertical4"`, `"Bayes2"`, `"Bayes4"` and `"Bayes8"`.

|`"Horizontal2"`|`"Vertical2"`|`"Bayes2"`|
|:-:|:-:|:-:|
| ![](img/quant_examples/Horizontal22.png) | ![](img/quant_examples/Vertical22.png) | ![](img/quant_examples/Bayes22.png) |
| ![](img/quant_examples/Horizontal21.png) | ![](img/quant_examples/Vertical21.png) | ![](img/quant_examples/Bayes21.png) |

# Examples

You will find example configuration files to showcase the usage of different parameters in the [examples](https://github.com/MiguelMJ/MakeItPixel/tree/main/examples) folder.