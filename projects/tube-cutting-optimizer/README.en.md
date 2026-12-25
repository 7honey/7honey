[7honey / Profile](../../README.en.md)　·　[中文](./README.md)　·　[View repository](https://github.com/7honey/tube-cutting-optimizer)

# Tube cutting optimization

## Which offcut determines whether a fourth bar is needed?

I enumerate feasible single-bar orders and select a combination that covers each piece exactly once. A bitmask tracks remaining demand in the dynamic program. CP-SAT selects patterns with Boolean variables and fixes each optimum before optimizing the next objective.

![Three 100-unit bars. Hatched sections are shared cuts. The middle bar carries a 40-unit tail across two batches.](./cover.svg)

## Reading the synthetic example

The second bar has 40 units left at the end of the first batch. A threshold of 40 permits reuse. Raising it to 41 requires another bar. Eligibility is determined at the batch boundary, before the next cut.

![Stock requirements across the reuse threshold sweep. A 40-unit tail qualifies at 40 but falls short at 41.](./results.svg)

**Fig. 1**　a sweeps all integer thresholds from 0 to 100 for the same six synthetic pieces. b shows why a 40-unit tail qualifies at 40 and falls short at 41.

**Scope**　Both solvers share a pattern generator. The synthetic order assumes a fixed overlap. End geometry, kerf and machining tolerances would need additional constraints.

---

← [Privacy defense evaluation](../privacy-defense-eval/README.en.md)　 · 　[All projects](../../README.en.md#research-and-engineering)　 · 　[Audio inference checks](../audio-inference-checks/README.en.md) →
