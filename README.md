# Lesson 9 – Filter (less comfortable)

CS50x 2026 problem set solved in C for IT 145-5. `helpers.c` implements four image filters on 24-bit BMP files: **grayscale**, **sepia**, **reflect** and **blur**.

All check50 tests pass (`check50 cs50/problems/2026/x/filter/less`).

## Before and after

| Original | Grayscale |
|---|---|
| ![original](original.png) | ![grayscale](grayscale.png) |

| Sepia | Reflect |
|---|---|
| ![sepia](sepia.png) | ![reflect](reflect.png) |

| Blur |
|---|
| ![blur](blur.png) |

## How each filter works

- **Grayscale:** averages the red, green and blue values of each pixel (dividing by 3.0 and rounding), then sets all three channels to that average.
- **Sepia:** applies the sepia formulas from the spec to each pixel, rounds the result and caps it at 255.
- **Reflect:** for each row, swaps each pixel with its mirror pixel on the other side, going only halfway across.
- **Blur:** makes a copy of the image first, then sets each pixel to the average of the 3x3 box around it, using only the neighbours that are inside the image (so edges and corners average fewer pixels).

## Run it

```
make filter
./filter -g images/yard.bmp grayscale.bmp
./filter -s images/yard.bmp sepia.bmp
./filter -r images/yard.bmp reflect.bmp
./filter -b images/yard.bmp blur.bmp
```
