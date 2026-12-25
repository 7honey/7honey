[7honey / Profile](../../README.en.md)　·　[中文](./README.md)　·　[View repository](https://github.com/7honey/privacy-defense-eval)

# Privacy defense evaluation

## Do equal match rates describe the same cases?

I count task correctness once per case and matching outcomes separately per evaluator. Requiring every method to cover the same cases keeps the denominators comparable.

![Of four cases, A loses two matches. B loses one and gains one. Each band is one case.](./cover.svg)

## Reading the synthetic example

Method B loses one match and gains another, so its rate stays constant. Method A loses two matches. The number of cases switching state is identical, but the net change differs.

![Method B holds at 50% because one gain offsets one loss.](./results.svg)

**Fig. 1**　a shows rates before (open) and after (filled). b counts losses to the left of zero and gains to the right. All rows use the same four synthetic cases.

**Scope**　The example summarizes saved binary outcomes. Match rates describe specific evaluators and provide no formal privacy guarantee.

---

← [Latent flow matching](../latent-flow-matching/README.en.md)　 · 　[All projects](../../README.en.md#research-and-engineering)　 · 　[Tube cutting optimization](../tube-cutting-optimizer/README.en.md) →
