[7honey / Profile](../../README.en.md)　·　[中文](./README.md)　·　[View repository](https://github.com/7honey/visual-redaction-eval)

# Visual redaction

## What happens to a redaction score when the margin grows?

I separate typography, context and the treated region when studying redaction. This example uses a non-text grayscale pattern. The crop and its source pixels are fixed while the canvas changes around a solid mask or a block average.

![A two-by-two region of the original crop is averaged to 120. The result is written to all four pixels in that block.](./cover.svg)

## Reading the synthetic example

Quadrupling the canvas width and height spreads the same squared error over sixteen times as many pixels. Whole-image PSNR increases by about 12 dB even though the treated pixels are identical.

![The masked region is identical at both sizes. Whole-image PSNR rises by 12.04 dB.](./results.svg)

**Fig. 1**　a shows PSNR for pixelation (solid) and masking (dashed) as a synthetic canvas grows. b compares intensity ranges within the same 8 × 6 crop.

**Scope**　The local intensity range measures contrast. Readability needs a separate task-specific evaluation.

---

← [Multimodal sentiment analysis](../multimodal-sentiment/README.en.md)　 · 　[All projects](../../README.en.md#research-and-engineering)　 · 　[Latent flow matching](../latent-flow-matching/README.en.md) →
