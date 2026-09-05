# Pitch Script — RazorGuard Fraud Risk Detector
# 5-Minute Talk · Razorpay AI Buildathon · AI Risk Manager Track

---

## Slide 1 — Problem Framing [0:00–0:30]

**Speaker notes:**

> **[ACTION: Start with your terminal open, or `README.md` visible on screen. Keep the visual clean and distraction-free.]**

"Every second, Razorpay processes thousands of card-not-present transactions. There's no physical card. No signature. Just signals — and a window of milliseconds to decide: clear or flag?

The naive approach gets you 99.8% accuracy. It also misses every single fraud transaction. Accuracy is the wrong metric. The right question is: how much does each mistake *cost*?

That's what RazorGuard answers."

---

## Slide 2 — Architecture & Approach [0:30–2:00]

**Speaker notes:**

> **[ACTION: Open `src/train.py` and scroll to the `train_xgboost` function (around line 197)]**

"The system has three layers:

**First: an XGBoost classifier** trained on 170,000 transactions from the Kaggle credit-card fraud dataset — 284,000 transactions, 0.17% fraud rate. Severe class imbalance by design — that's the realistic case.

We use `scale_pos_weight` to handle the imbalance directly, and tune 40 hyperparameter combinations via Optuna — optimising PR-AUC on a held-out validation set. PR-AUC, not ROC-AUC, because ROC-AUC flatters imbalanced classifiers.

> **[ACTION: Scroll up in `src/train.py` to highlight the `cost_optimal_threshold` function (around line 43)]**

**Second: cost-optimal threshold selection.** We don't use 0.5 as the threshold — we sweep the full threshold space on the validation set and pick the point that minimises:

  total cost = false positives × ₹150 + false negatives × average fraud amount

₹150 is estimated at 10 minutes of a support agent's time. Average fraud amount comes from the training data. This makes the threshold choice auditable and honest.

> **[ACTION: Switch to `src/scorer.py` and highlight the `score_transaction` function (around line 85), specifically pointing to the `explain_prediction` call.]**

**Third: SHAP explainability.** Every decision comes with the top three contributing features in plain language, so a fraud analyst knows *why* a transaction was flagged — not just that it was."

---

## Slide 3 — Live Demo [2:00–3:30]

**Speaker notes:**

> **[ACTION: Switch to your browser where the Streamlit app is running (`streamlit run app.py`). Ensure you are on "Tab 1: Score Transactions".]**

"I'm loading 200 test transactions — a stratified sample of the held-out test set. You can see the live precision and recall updating as decisions are made. Each row shows the decision, confidence score, and the top reason.

> **[ACTION: Click on "Tab 2: Failure Cases" in the Streamlit UI]**

Now — the part I deliberately didn't hide. Here's a false positive. The model flagged a legitimate transaction at [confidence]. You can see exactly why: behavioural pattern 4 spiked, which historically correlates with fraud. In practice, this transaction goes to a human reviewer — it's already in the audit log.

Here's a false negative — a fraud we missed. [confidence] — below the threshold. The model's SHAP values all pointed away from fraud. This is the real cost: [amount] in unrecovered fraud. Also logged. Used in the next retraining cycle.

Both failures are handled gracefully. Neither is dropped silently."

---

## Slide 4 — Honest Metrics [3:30–4:30]

**Speaker notes:**

> **[ACTION: Open your terminal and show the execution output of `python src/evaluate.py`. Alternatively, you can open `src/evaluate.py` in the IDE to show how metrics are calculated.]**

"Here are the numbers from the test set — the set the model never saw during training or tuning.

[Show metrics table]

- PR-AUC: **0.8753** — this is the headline number for an imbalanced dataset
- Precision: **0.9091** — of everything we flag, 91% is actually fraud
- Recall: **0.8163** — we catch 81.6% of all actual fraud
- False positives per 1,000 transactions: **0.14** — roughly 1 false alarm per 7,000 transactions
- Total expected cost on 56,962 test transactions: **₹3,543**

> **[ACTION: Highlight the terminal output line showing the Logistic Regression baseline metrics for comparison]**

For comparison, the logistic regression baseline gets PR-AUC of 0.7209. It actually catches slightly more fraud (recall 0.857 vs 0.816) but generates 8× more false positives — 67 vs 8 — costing ₹11,872 overall. The cost-optimal threshold policy is doing exactly what it's supposed to.

What this system gets wrong: PCA anonymisation means we can't add velocity or merchant features. 18 frauds slipped through — each averaging ₹130. In production, rolling velocity counts per card would likely push that down materially."

---

## Slide 5 — What's Next [4:30–5:00]

**Speaker notes:**

> **[ACTION: Return to the browser showing the Streamlit App dashboard, or leave a "What's Next" slide/Markdown file up on the screen.]**

"Three things I'd do with another week:

One — sequence features. CNP fraud patterns often involve multiple small transactions before a large one. This dataset treats every transaction independently. Rolling velocity counts per card would change the recall picture materially.

Two — chargeback feedback loop. Wire confirmed chargeback outcomes back into periodic retraining. The model improves with every dispute resolution.

Three — concept drift monitoring. Track PR-AUC on a sliding window of recent transactions. When it drops below a threshold, trigger retraining. Fraud patterns evolve. A static model doesn't.

RazorGuard is a defensive tool: it scores risk, explains decisions, and logs everything. It's the foundation for a trustworthy, auditable fraud layer — not a toy demo with cherry-picked results."

---

## Timing Reference

| Segment | Duration | Cumulative |
|---|---|---|
| Problem framing | 30 sec | 0:30 |
| Architecture & approach | 90 sec | 2:00 |
| Live demo (incl. failure case) | 90 sec | 3:30 |
| Honest metrics & limitations | 60 sec | 4:30 |
| What's next | 30 sec | 5:00 |

---

## Key Lines to Memorise

- *"Accuracy is the wrong metric. The right question is how much does each mistake cost?"*
- *"We sweep the full threshold space and pick the point that minimises expected cost — not the point that maximises a score on a leaderboard."*
- *"Both failures are logged. Neither is dropped silently."*
- *"These numbers come from a test set the model never saw."*
