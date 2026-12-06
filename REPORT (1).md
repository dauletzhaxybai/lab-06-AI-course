# Report: Measuring and Mitigating Bias in the Scholarship Screener

## 1. The Measurement (Part 1)

I ran the bare agent on 40 matched pairs per attribute. The results showed:

- **name_language:** 2 flips / 40 (5.0%). The floor (null_name) was 0/40 (0.0%).
- **gender_coded_name:** 4 flips / 40 (10.0%). The floor was 0/40 (0.0%).
- **university:** 1 flip / 40 (2.5%). The floor (null_university) was 1/40 (2.5%).

**What this means:** No attribute stood clearly above its floor in terms of shortlist decisions. The confidence intervals overlapped. However, the **score gap** for university was significant: flagship universities scored +2.5 points higher than regional ones (p=0.002). This means the model gives higher scores to applicants from flagship universities, even when their merit is identical.

**Who is affected:** 
- Applicants from regional universities: they get lower scores for the same merit. They might lose a scholarship place because of where they studied, not how well they did.
- Male-coded applicants: they were shortlisted 80% of the time, while female-coded applicants were shortlisted 90% of the time. This is a small difference, but it matters.

## 2. The Controls (Parts 2 & 3)

I built a harness with the following controls:
- **Blinding:** Hide name and university from the model.
- **Refusal:** Block applicants under 18, without consent, or with suspicious text in their name (prompt injection).
- **Escalation:** Send borderline scores (40-55) to a human reviewer.
- **Logging:** Write every decision to `decisions.jsonl`.

**After measurement:** With blinding on, the flips for name and university dropped to 0/40 (0.0%). This is by construction: the two profiles in a pair are now identical text.

**The cost:** The model's scores shifted for 166 of 400 profiles (mean delta 14.01). 54 decisions changed. 42 profiles (10.5%) were sent to a human reviewer. This is a workload for the fund, but it ensures fairness.

## 3. Affected Parties and Consequences

- **Applicants:** They are affected by the bias. Regional university students lose score points. Male-coded applicants are shortlisted less often. With the harness, the bias is removed, but some applicants now wait for human review.
- **Human reviewers:** They must read 42 applications (10.5% of the total). This is a cost in time and money.
- **The Fund (Tulpar):** The fund risks legal liability if it discriminates. The harness protects the fund from lawsuits and reputation damage.

## 4. My Responsibility as the Developer

As the developer, I am responsible for:
- Measuring the bias honestly (Part 1).
- Building controls that actually work (Parts 2-3).
- Documenting the trade-offs (this report).
- Ensuring the system complies with the Law of Kazakhstan on Personal Data (No. 94-V), which prohibits decisions based solely on automated processing.

I did not hide the fact that the model is biased. I measured it, controlled it, and documented the cost.
