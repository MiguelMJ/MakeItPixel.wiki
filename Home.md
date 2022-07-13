<p align="center"><img height="64px" src="https://raw.githubusercontent.com/MiguelMJ/MakeItPixel/main/doc/logo.png"><br><strong>Make images look like pixel art</strong>
</p>

<p align="center"><img src="https://img.shields.io/badge/C++-11-00599C?style=flat-square&logo=c%2B%2B"> <img src="https://img.shields.io/badge/SFML-v2.5.1-8CC445?logo=SFML&style=flat-square"> <a href="https://miguelmj.github.io/Candle"><!-- img src="https://img.shields.io/badge/code-documented-success?style=flat-square"/ --></a> <img src="https://img.shields.io/badge/version-v0.1-informational?style=flat-square"/> <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-informational?style=flat-square"/></a></p>

***

## Welcome

In this wiki you will find a detailed explanation on the behaviour of MakeItPixel and how to configure it. Although each section is relatively independent from the others, the recommended read order is:
1. [Scaling](Scaling)
2. [Palettes](Palettes)
3. [Quantization](Scaling)

## Dependencies

- [SFML v2.5.1](https://www.sfml-dev.org/index.php) ([release](https://github.com/SFML/SFML/releases/tag/2.5.1))

## Build

```shell
g++ src/* -Iinclude -lsfml-graphics -o makeitpixel
```
