[7honey / Profile](../../README.en.md)　·　[中文](./README.md)　·　[View repository](https://github.com/7honey/multimodal-sentiment)

# Multimodal sentiment analysis

## Why can muting a word raise a sentiment score?

I align all three modalities to the word sequence and remove individual cues or continuous spans. Occlusion measures the effect of a particular gap. Averaging marginal contributions over all six orders of the modalities gives exact Shapley values for the fusion rule.

![The speech channel is masked between the second and third words, leaving the text and vision cues aligned.](./cover.svg)

## Reading the synthetic example

In the synthetic phrase “I really like this”, the speech cue for “really” exceeds the mean of the other two cues. The cue for “like” is negative. Masking the two words separately moves the score in opposite directions.

![Removing speech on one word reverses the effect of removing it on the other.](./results.svg)

**Fig. 1**　a shows scores relative to the unmasked baseline (dashed line). b shows speech Shapley values for the same rows. The square denotes a negative value. All cues are synthetic.

**Scope**　The example starts with aligned numeric cues. Real recordings also require checks on timing, quality and feature scales.

---

← [Agent tool safety](../agent-tool-audit/README.en.md)　 · 　[All projects](../../README.en.md#research-and-engineering)　 · 　[Visual redaction](../visual-redaction-eval/README.en.md) →
