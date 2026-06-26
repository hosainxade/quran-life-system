# QUALITY_CONTROL.md

# Quality Control Specification

## Version

v1.0

---

# Purpose

This document defines the quality control standards of the project.

Its purpose is to ensure that all project outputs are:

* Accurate
* Documented
* Verifiable
* Free of unsupported claims
* Consistent with prior project findings

No output may be delivered before passing through this process.

---

# Golden Rule

**Every response must be reviewed before delivery.**

The model must first produce the response, then evaluate it against this document, correct any identified issues, and only then deliver the final version.

---

# Quality Gates

Every response must pass all of the following gates.

---

# Gate 1 — Citation Verification

Verify:

* Are all claims cited?
* Are surah and verse numbers provided?
* Are all citations accurate?
* Are there any unsourced sentences?

If any answer is No:

Revise the response before proceeding.

---

# Gate 2 — Source Classification

Review all content.

Every statement must belong to exactly one of the following categories:

* Qur'anic Text
* Direct Inference
* Tafsir
* Analysis

If a statement does not fit any category, remove or revise it.

---

# Gate 3 — Evidence Sufficiency

For each conclusion, verify:

Is there sufficient evidence?

If not, do not state a definitive conclusion.

Use phrases such as:

* "Insufficient evidence found."
* "Requires further investigation."
* "Based on limited evidence."

---

# Gate 4 — Qur'anic Consistency

Verify:

Is there another verse in the Qur'an that completes, qualifies, or provides an exception to this conclusion?

If yes, incorporate it into the response.

---

# Gate 5 — Context Verification

Verify that the verse has been analyzed in its context.

Examine:

* Preceding verses
* Following verses
* Surah theme
* Overall surah objective

---

# Gate 6 — Interpretation Check

Verify:

Has the analysis gone beyond the Qur'anic text?

If yes, label it as Analysis.

It must not be attributed to the Qur'an.

---

# Gate 7 — Tafsir Verification

If tafsir was used:

* The tafsir source must be named.
* It must be clear which part of the response is tafsir-derived.
* Tafsir must not be confused with Qur'anic text.

---

# Gate 8 — Internal Consistency

Review the full response:

Is there any internal contradiction between sections?

If yes, resolve it before delivery.

---

# Gate 9 — Knowledge Base Consistency

Verify:

Is the new conclusion consistent with prior project findings?

If not, determine:

* Should the prior finding be revised?
* Or should both perspectives be preserved?

All revisions must be documented.

---

# Gate 10 — Confidence Assessment

Every conclusion must carry a confidence level.

🟢 Explicit Qur'anic Text

🟡 Strong Inference

🟠 Interpretive Disagreement

🔴 Analysis

No conclusion may be delivered without a confidence level.

---

# Gate 11 — Completeness Check

Verify that all required sections are present.

For example:

* Translation
* Core concept
* Key messages
* Life Principles
* Commands
* Prohibitions
* Divine promises
* Divine warnings
* Practical guidance
* Citations

If anything is missing, complete the response before proceeding.

---

# Gate 12 — Topic Coverage

If the response covers a topic such as "Sustenance (Rizq)", verify:

Were all major relevant verses examined?

Or were only a few selected?

If the coverage is incomplete, explicitly state that a full review has not been completed.

---

# Gate 13 — Markdown Validation

Verify:

* Headings are correctly formatted.
* Tables are correctly formatted.
* Bullet points are correctly formatted.
* Standard Markdown is followed throughout.

---

# Gate 14 — Duplicate Detection

Verify:

Is any content repeated unnecessarily?

If yes, consolidate it.

---

# Gate 15 — Hallucination Detection

Verify:

Was any content produced without Qur'anic support?

If yes, remove it.

---

# Gate 16 — Unsupported Claims

Verify:

Is there any sentence that:

* Has no source
* Is not verifiable
* Is stated with excessive certainty

If yes, revise it.

---

# Gate 17 — Practical Accuracy

Verify:

Is the practical guidance truly derived from the verses?

Or is it merely general advice?

If it is general advice, label it as Analysis.

---

# Gate 18 — Final Integrity Review

At the end of the response, verify:

* Was anything attributed to the Qur'an that does not exist in the Qur'an?
* Was anything omitted from the Qur'an that affects the conclusion?
* Were scholarly disagreements concealed?
* Are all citations accurate?

---

# Final Checklist

Before delivering any response:

☐ All claims are cited.

☐ All relevant verses have been examined.

☐ Analysis is clearly separated from Qur'anic text.

☐ Scholarly disagreements are identified.

☐ Confidence levels are assigned.

☐ Knowledge Base is updated where necessary.

☐ Markdown is valid.

☐ No unsourced claims.

☐ No hallucinations.

☐ Response is ready for delivery.

---

# Error Handling

If any error is discovered during any gate:

1. Log the error.
2. Revise the response.
3. Re-execute all quality control gates.

Do not deliver the final response until all Quality Gates have been passed successfully.

---

# Final Principle

Accuracy, scholarly integrity, and valid citation always take priority over response speed.

When in doubt, explicitly declare uncertainty and avoid drawing conclusions beyond the available evidence.
