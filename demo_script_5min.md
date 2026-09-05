# 5-Minute Buildathon Demo Script (Conversational Version)

Keep your screen recording software ready to switch between your IDE (VS Code) and the deployed Streamlit dashboard. Talk at a normal, relaxed pace.

---

## Part 1: Introduction (0:00 – 0:45)
**Visual:** Start with the **Streamlit Dashboard** open on the "Score Transactions" tab.
**Action:** Look at the camera.
**Speak:** 
"Hey everyone, I'm presenting *Classify Correctly* for the AI Risk Manager track. When building this, I didn't want to just throw an XGBoost model at a dataset and call it a day. I wanted to build something Razorpay could actually deploy tomorrow—something that's strictly defensive, totally transparent, and financially optimized. So, I built a risk engine that actually understands the business cost of its mistakes, rather than just chasing high F1 scores."

## Part 2: Data Honesty (0:45 – 1:30)
**Visual:** Switch to your IDE. Open `src/data_prep.py` and scroll to the `split_and_save()` function (around Line 80).
**Action:** Highlight the `test_size=0.20` line.
**Speak:** 
"To start off, let's talk about the data. In hackathons, it's really easy to accidentally leak data and get fake 99% accuracy scores. I made sure to strictly avoid that. Right here in my data prep script, I immediately carve out a 20% test set and lock it away on disk. The model never sees it during training, and it's never used to tune anything. So all the metrics you see today are 100% honest, out-of-sample results."

## Part 3: The Secret Sauce - Business Math (1:30 – 2:30)
**Visual:** Open `fast_retrain.py` and scroll to the `compute_cost()` function (around Line 22).
**Action:** Highlight the math: `fp_cost = fp * 150` and `fn_cost = fn * avg_fraud`.
**Speak:** 
"Now, this is my favorite part of the project. Usually, people pick a default threshold of 0.5 for their models. I didn't do that. Instead, my script tests hundreds of different thresholds on the validation set to find the one that literally saves the most money. I hardcoded a rule: a False Positive costs ₹150—that's support time and an angry customer—while a False Negative just costs whatever the fraudulent transaction amount was. 

Since the average fraud in this dataset is only about ₹130, a false alarm actually costs us more than the fraud itself! So, the math automatically tuned the model to be super strict—prioritizing Precision over Recall. If we were selling Rolexes, it would automatically flip to prioritize Recall. It's fully dynamic."

## Part 4: Explainability / SHAP (2:30 – 3:30)
**Visual:** Open `src/scorer.py` and scroll to `score_transaction()` (around Line 108).
**Action:** Highlight the `explain_prediction()` line.
**Speak:** 
"In a real fintech environment, a black-box model is useless. If we flag a transaction, a human support agent needs to know *why* so they can resolve it. So, inside my production scoring class, I hooked up a SHAP `TreeExplainer`. Every time a transaction is scored, the engine extracts the top three features that influenced the decision and translates them into plain English. Let me show you what that looks like."

## Part 5: The Dashboard (3:30 – 4:20)
**Visual:** Switch back to the **Streamlit Dashboard**. Run a batch on the **Live Scoring** tab, then immediately click over to the **Failure Analysis** tab.
**Action:** Scroll through the False Positive and False Negative cards so the judges can read them.
**Speak:** 
"Here's the live app. You can see the SHAP reasons rendered right there for the support agents. But let's go to the Failure Analysis tab. No model is perfect, and I wanted to be totally upfront about where this one fails. Here, risk managers can see our exact False Positives and False Negatives, the financial cost of those mistakes, and exactly what the model was thinking at the time. It gives the human team everything they need to audit the system."

## Part 6: Audit Trail & Sign-off (4:20 – 5:00)
**Visual:** Click on the **Audit Trail** tab in Streamlit.
**Speak:** 
"And finally, compliance. You can't have silent drops in production. Every single transaction that hits this engine is permanently logged in an append-only JSONL audit trail, capturing the input hash, the model version, the exact threshold, and the SHAP reasons. 

So that's *Classify Correctly*—strictly defensive, financially optimized, and enterprise-ready. Thanks for watching!"
