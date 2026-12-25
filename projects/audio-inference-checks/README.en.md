[7honey / Profile](../../README.en.md)　·　[中文](./README.md)　·　[View repository](https://github.com/7honey/audio-inference-checks)

# Audio inference checks

## Which audio checks can run before loading a model?

I check I/O, tensor conversion and device arithmetic separately. An in-memory mono WAV provides a known sample rate, frame count and signed values. A fixed three-tap filter provides a common reference for each backend.

![A three-tap convolution reads the first three normalized samples. Adjacent windows shift by one sample and produce six outputs.](./cover.svg)

## Reading the synthetic example

Eight input samples produce six outputs without padding. Moving the result by one sample preserves its length but produces a measurable discrepancy.

![Eight input samples yield six outputs, preserving the signs of the two pulses.](./results.svg)

**Fig. 1**　a shows synthetic PCM after normalization. b shows the valid convolution on the same amplitude scale. Output 0 uses input samples 0–2.

**Scope**　The probe covers basic I/O and device arithmetic. Memory use, throughput and codec compatibility require full-pipeline tests.

---

← [Tube cutting optimization](../tube-cutting-optimizer/README.en.md)　 · 　[All projects](../../README.en.md#research-and-engineering)　 · 　[Model inversion evaluation](../model-inversion-eval/README.en.md) →
