# Reward receipt audit · PAR Retail

**Catch two loyalty errors hiding in a balanced total.** An operator can match rewards to receipts before rolling a campaign into more stores. A second award and a missing award can cancel out.

[Open the interactive concept](https://shalaka003.github.io/par-reward-audit/) · [One-page proposal](brief.pdf) · [Product reference](https://partech.com/solutions/retail/)

![Interactive preview of Reward receipt audit](preview.png)

## Try both paths

Start in **Store 04 · Double points**. These examples use simulated records.

| Choose | Expected behavior |
| --- | --- |
| Check aggregate | 40 expected points and 40 awarded points balance. Receipt-level verification is still due. |
| Match receipts | Receipt 102 got 40 points. Receipt 103 got none. Pause expansion and review both before any adjustment. |

Open **Explore the model** to inspect the underlying scenarios. You can change inputs and replay the decision without affecting a real account.

## Design rationale

A balanced ledger can hide an extra award and a missed one. I’d join store, receipt and promotion IDs, keep the original retry evidence and verify reversals separately. The program owner gets the affected receipt count before discussing adjustments with the retailer.

## Pilot and rollback

**Primary measure** · Receipts with exactly one correct award

Run a two-store pilot for seven days. Compare correct awards per eligible receipt after the posting window. Test replayed receipts and returns. Stop on a duplicate award, disable the new rule, reconcile with the retailer and confirm corrected balances before restart.

## Run locally

Download the repository and open `index.html` in a browser. The preview and `sandbox.html` work without dependencies, accounts, API keys or a build step. Open the proposal from the preview to inspect the experiment design. Reload to reset local state.

## Scope

Independent product exploration by [Shalaka Deshpande](https://github.com/Shalaka003). The examples illustrate a hypothesis. They do not report company performance or imply an affiliation with PAR Retail. No production connections, transactions or live writes.
