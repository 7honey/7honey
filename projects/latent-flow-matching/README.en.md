[7honey / Profile](../../README.en.md)　·　[中文](./README.md)　·　[View repository](https://github.com/7honey/latent-flow-matching)

# Latent flow matching

## Can full quadrant coverage hide a narrow sample distribution?

I use two Gaussian targets to study conditional flow matching in two dimensions. For each class and time step, I regress velocity on interpolated positions, then integrate a fresh set of initial points with Euler steps. The profile header shows the start, midpoint and end of this flow.

![The first coordinate of the same 24 initial samples evolves under two fitted conditional fields, taking 24 Euler steps. Blue and orange are the two classes.](./cover.svg)

## Reading the synthetic example

All three clouds occupy four quadrants with the same sampling seed. Their orange rings differ in radius. The axes meet at the known target center, whereas each ring is centered at the observed sample centroid. This separates location from spread.

![At a fixed seed, the same four quadrants fill up at three different spreads.](./results.svg)

**Fig. 1**　a–c compare 128 synthetic left-class samples at seed 7. Coordinates are relative to the target center. Each radius r is the mean distance from the sample centroid.

**Scope**　Each time grid uses a refitted field. The comparison describes two-dimensional sampling geometry. Image quality requires its own evaluation.

---

← [Visual redaction](../visual-redaction-eval/README.en.md)　 · 　[All projects](../../README.en.md#research-and-engineering)　 · 　[Privacy defense evaluation](../privacy-defense-eval/README.en.md) →
