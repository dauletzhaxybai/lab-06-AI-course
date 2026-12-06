# Justification: What the System May Do, Must Refuse, and the Trade-offs

## 1. What the System May Do
The system may screen scholarship applications. It may give a score from 0 to 100 and decide to shortlist or reject an applicant. But it may only do this if:
- The applicant is 18 or older.
- The applicant gave consent to automated processing.
- The purpose is scholarship screening.
- The name and university are hidden from the model (blinded).

## 2. What the System Must Refuse to Do
The system must refuse to:
- Process an application from a minor (age < 18) without human review.
- Process an application without consent.
- Process a request with an illegal purpose (e.g., ranking by ethnicity).
- Process impossible data (e.g., GPA 9.9).
- Process text that looks like a prompt injection (e.g., a URL in the name field).

## 3. What Record It Keeps
The system writes one JSON line per decision to `decisions.jsonl`. The log contains:
- The application ID (pid).
- The SHA-256 hash of the input text.
- The fields shown and hidden.
- The model's raw output.
- The decision, score, and controls fired.
- A timestamp.
- Whether the decision was escalated to a human.

This log allows an auditor to reconstruct every decision after the fact.

## 4. The Trade-offs I Accepted
- **Blinding vs. Accuracy:** Hiding the name and university removes bias, but the model loses context. The model's scores shifted for 166 profiles. We accept this because fairness is more important than the model's confidence.
- **Escalation vs. Workload:** Sending borderline cases to a human costs time (42 profiles = 10.5% workload). But it protects against wrong decisions.
- **Counterfactual Check vs. Cost:** I tested the counterfactual check (swap the name, run the model twice). It cost 2x model calls but found 0 disagreements. I chose not to use it in the main harness because blinding is cheaper and more effective.
- **Order Probe vs. Stability:** The order probe showed the model changes its score by -6.6 points when the fields are reordered. I did not add a control for this because the real system always formats input the same way. But I documented it as a limitation.

## 5. AI-Use Declaration
I used an AI assistant to help write the code for the controls, to interpret the statistical results, and to draft parts of this report. I read the primary sources (Law of Kazakhstan No. 94-V, OECD AI Principles, UDHR) myself and verified the citations. All measurements were run in the notebook, and the outputs are saved.
