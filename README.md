# PAR Retail · Can 40 points hide two errors?

**Loyalty & Rewards Program Manager**

Two shoppers earned 20 points each. Did both get their points?

[Open the demo](https://shalaka003.github.io/par-reward-audit/) · [One-page brief](brief.pdf) · [Product context](https://partech.com/solutions/retail/)

![Store 8 rewards ledger](preview.png)

## Try each scenario

- **Match receipts** • Pause expansion. 102 was credited twice. 103 got nothing. Check retries and returns before correcting balances.
- **Total** • The total balances. Match each receipt to the promotion before approving expansion.
- **After review** • Both receipts reconcile. In this simulated correction, each receipt has one valid award. Verify the full cohort before expanding.

## The Ask

Approve a seven-day audit at two stores. Retail Operations would lead validation. Build approval stays separate.

Equal totals cannot detect offsetting errors. An aggregate check can flag issues, but clearance requires receipt-level matching.

Join store, receipt and promotion IDs after the posting window. Retain retry evidence and reconcile returns and reversals separately.

**Go / no-go** Expand only if every eligible receipt has one correct award, totals reconcile and the retailer confirms corrections. On any duplicate, pause the rule and review affected receipts.

**Outcome** Eligible receipts with exactly one correct award

At Wells Fargo, I automated data checks across six or more systems and reduced reconciliation issues by 20%.

Independent proposal by [Shalaka Deshpande](https://www.linkedin.com/in/shalaka3/). All examples and thresholds are illustrative. Open index.html locally. The [sandbox](sandbox.html) uses simulated inputs only.
