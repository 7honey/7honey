[7honey / Profile](../../README.en.md)　·　[中文](./README.md)　·　[View repository](https://github.com/7honey/model-inversion-eval)

# Model inversion evaluation

## Why can one set of predictions yield two Top-1 scores?

I check that the manifest and saved predictions declare the same preprocessing and evaluator. Joining by sample ID recovers each target rank even when the rows are shuffled. Complete rankings are validated before aggregation.

![Rankings appear in a different order in the predictions file. Joining by sample ID gives target ranks one, one, two and three.](./cover.svg)

## Reading the synthetic example

Both first-place hits come from one class in this four-row example. That class receives half the total weight in the micro average and one third in the macro average.

![The two Top-1 hits share one target, so averaging by class gives each of them less weight.](./results.svg)

**Fig. 1**　a compares class weights for four synthetic samples. b plots micro (circles) and macro (squares) accuracy. Both reach 100% at k = 3.

**Scope**　Protocol tags check declarations. Confirming the historical execution would require run records. This example evaluates synthetic rankings only.

---

← [Audio inference checks](../audio-inference-checks/README.en.md)　 · 　[All projects](../../README.en.md#research-and-engineering)　 · 　[Distillation resistance](../distillation-resistance/README.en.md) →
