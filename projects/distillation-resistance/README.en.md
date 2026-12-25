[7honey / Profile](../../README.en.md)　·　[中文](./README.md)　·　[View repository](https://github.com/7honey/distillation-resistance)

# Distillation resistance

## Do equally attributed channels affect the student equally?

I isolate channel attribution and editing in a binary task. The teacher combines two linear terms and an interaction. After removing one channel, I train a fresh student from zero on the same points using the resulting soft labels.

![A teacher with three additive channels produces a soft target. Masking a single channel changes the training signal for a linear student.](./cover.svg)

## Reading the synthetic example

Removing the second linear term and removing the interaction produce the same mean absolute logit change but different student accuracies. All probability errors use the original teacher as their reference.

![Removing y or the interaction changes logits equally on average but affects the student differently.](./results.svg)

**Fig. 1**　a–c compare attribution, accuracy and student probability error on 36 synthetic test points. The dashed line in c marks the unedited baseline.

**Scope**　The synthetic task demonstrates experimental controls and metric interpretation. Its results do not establish resistance in a language model.

---

← [Model inversion evaluation](../model-inversion-eval/README.en.md)　 · 　[All projects](../../README.en.md#research-and-engineering)
