[7honey / Profile](../../README.en.md)　·　[中文](./README.md)　·　[View repository](https://github.com/7honey/agent-tool-audit)

# Agent tool safety

## Why flag an archive request with a valid approval?

I join the intent, approval and proposed arguments by request ID, then compare the action, resource and destination. Keeping all discrepancies makes it possible to distinguish an argument change from an independent change in approval state.

![The same archive request appears in three snapshots. The proposed destination differs from both the intent and the approval.](./cover.svg)

## Reading the synthetic example

The second record keeps the same request ID and resource but changes the destination. Restoring that field clears the review. Introducing an undeclared argument then triggers a separate finding.

![A changed destination and a revoked approval trigger separate reviews.](./results.svg)

**Fig. 1**　a compares scope and approval across three synthetic traces. b replays trace 2 after restoring its destination and then adding an unexpected argument.

**Scope**　This comparison checks consistency between saved records. Live execution still requires a current authorization decision.

---

[All projects](../../README.en.md#research-and-engineering)　 · 　[Multimodal sentiment analysis](../multimodal-sentiment/README.en.md) →
