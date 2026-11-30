---
layout: default
title: Data Extraction Codebook
---

# Data Extraction Codebook

**AI Tools in Evidence Synthesis: Evaluation Tracker**  
**Version:** 0.1 (proposed draft)  
**Project:** MetaEvidenceAI

## Purpose

This codebook provides a brief, standardised approach to extracting information from evaluations of AI tools used in evidence synthesis. It is informed by RAISE guidance and is intended for human contributors and AI-assisted extraction. Reviewers should aim to complete a straightforward evaluation in 15 minutes or less. Complex studies may require additional time or referral to the project lead.

The registry is not intended to reproduce every detail of an evaluation or to determine whether a tool is suitable for every review.

## General rules

- Use the article and any supplied supplementary materials or protocol. Do not use outside knowledge to fill gaps. Bibliographic information may be taken from the supplied publication record.
- Extract reported facts accurately. Apply the categories defined below; do not invent missing facts. Methodological judgements belong in the quality assessment summary.
- Use **Not stated** when information is not reported in the materials examined; **Unclear** when there is insufficient information to classify; **Not applicable** when an item does not apply. Do not interpret silence as evidence of absence. Leave unassessed fields blank and mark extraction as pending.
- Prefer the results and methods to claims in the abstract or discussion. Do not overstate positive or negative findings. Report units, denominators and the task to which numerical findings relate when available.
- Record each publication separately if necessary, but link related protocols, preprints and final reports using a shared evaluation ID when available. Do not count these as separate evaluations unless they actually report distinct evaluations.
- If a report evaluates multiple tools or tasks, select all relevant tools and tasks. Identify which tool/task each result or comparator refers to. If findings cannot be fairly represented in one record, flag for review.
- For protocols without results, extract planned methods and disclosures, explicitly label these as planned, record results as Not applicable – protocol without results, and leave the confidence rating unrated (0 if the interface requires it).
- Where AI assists extraction, the human contributor checks classifications, factual details and all key figures against the source before submission. Flag difficult cases rather than guessing.

## A. Identify the report (about 2 minutes)

| Field | Instructions |
| --- | --- |
| Short Title | First author surname and year; use a suffix if needed to distinguish different reports. |
| Title | Full title as published. |
| Original Source Link | DOI link where available, otherwise a stable link to the report. |
| Publication Date | Date of the version being extracted; do not invent a day or month when only the year is known. |
| Source Type | Journal article; Preprint; Conference material; Protocol; Other; Unclear. Use Protocol for reports of planned methods without results, regardless of publication venue. |
| Publication Status | Published; Preprint; Submitted; Unpublished; Unclear. Do not infer peer review from publication status. |
| Linked AI Tools | Select all evaluated tools from the tools table. Use the name given in the source and flag missing tool records. |

Suggested administrative metadata, not additional research extraction: extraction status, extractor initials, date checked, and shared evaluation ID for related reports. Summary input is automatically generated, not manually extracted.

## B. Describe the evaluation (about 4 minutes)

### 1. Evidence synthesis stage evaluated

**Multiple select.** Select the tasks actually evaluated (or planned for a protocol), not all the functions a product claims to offer.

| Category | Includes |
| --- | --- |
| Protocol and question development | Formulating questions, PICO, drafting protocols |
| Searching and study identification | Search strategies, retrieval, translation, citation chasing, identifying study designs |
| Deduplication | Identifying duplicate records |
| Screening and study selection | Prioritisation, title/abstract screening, full-text screening |
| Data extraction | Study characteristics, numerical results, qualitative data |
| Critical appraisal and risk of bias | Reporting quality, study appraisal, risk-of-bias assessments |
| Evidence synthesis and analysis | Quantitative or qualitative synthesis, meta-analysis |
| Certainty of evidence | GRADE or other certainty assessments |
| Reporting and communication | Writing, editing, translation, plain-language summaries |
| Multiple stages / end-to-end workflow | Evaluation of a connected workflow; also select the individual assessed stages where identifiable |
| Other | E.g. review updating or a cross-cutting classification task not linked to a specific stage |
| Unclear | Task cannot be established |

Give relevant detail in Aim and evaluation methods (e.g. full-text screening, early stopping, or extracting numerical results). Distinguish text summarisation from formal synthesis.

### 2. Type of research

**Single select.** Classify the methods, not the authors' choice of study label.

| Category | Decision rule |
| --- | --- |
| Within-review evaluation | Evaluation embedded in a real review workflow, including explicitly identified Studies Within A Review (SWARs). |
| Comparative / performance evaluation | Evaluation against a benchmark or alternative approach, including retrospective tests, validation studies and head-to-head comparisons outside a live review. |
| Development / pilot evaluation | Main purpose is developing, refining or exploring feasibility of a tool; performance testing is preliminary. |
| Descriptive / user experience evaluation | Mainly describes use, experiences or processes without a performance comparison. |
| Evidence review | Synthesises findings from multiple evaluations, rather than directly testing a tool. |
| Other / unclear | Does not fit the above, or insufficient information is provided. Explain briefly. |

For overlapping designs, use Within-review evaluation for an embedded study; otherwise use Development / pilot when the main purpose is refinement, and Comparative / performance for testing a defined tool against a comparator. Use Source Type to identify protocols; classify their planned design. Do not use the word SWAR, randomised, systematic or validated as a factual description unless supported by the source; use the broad classification separately.

### 3. Comparator

**Multiple select if possible.** Record what performance or another outcome is compared against.

| Category | Decision rule |
| --- | --- |
| Human judgement / reference dataset | Human reviewer, expert, consensus judgement, published review decisions or a labelled benchmark. |
| Manual workflow | Conventional search, screening, extraction or other workflow compared for performance, time or resource use. |
| Other tool / automated approach | Another AI, non-generative automation or software tool. |
| No comparator | Descriptive evaluation without a comparison or benchmark, as established from the methods. |
| Unclear | Comparator is not sufficiently described. |

If both human judgement and manual workflow are used for different outcomes, select both. Record specific comparator details in Aim and evaluation methods (e.g. two independent reviewers with adjudication; published review decisions; GPT-4 compared with Claude). If authors call a comparator a gold standard, report that wording without assuming it is error-free. A comparator is not necessary for every research question.

### 4. Aim and evaluation methods

**Short free text: normally 2–3 sentences.** Capture:
- What the evaluation aimed to assess.
- What data were used: size, source, topic or study types, where reported.
- How the tool was used and compared, including human involvement; note whether testing involved development data, separate data or a real review, where stated.

Suggested format: *Assessed [tool/task] using [data and scope]. Compared [tool/workflow] with [comparator]; [human involvement and evaluation context].*

Do not repeat the full methods section. If critical context is absent, state it briefly.

### 5. Tool/model version and testing date (new)

**Short free text.** Record the exact feature, software or model version and when it was tested, as reported. Distinguish the testing date from publication date. If different tools were used, identify each. Example: *Claude 2; testing date not stated.* Do not substitute a current model version for an older one.

## C. Record results and limitations (about 3 minutes)

### 6. Key findings

**Short free text: normally 2–4 sentences.** Record the main results relevant to performance, efficiency or user experience. Include the most informative reported numerical results and their context. Include confidence intervals if reported and readily available. Distinguish measured time or cost savings from estimates or claims. Record important failures, missed studies, incorrect extractions or variability when reported. Do not treat high agreement or accuracy as sufficient proof of reliability.

Prioritise recall for study identification or screening, accuracy and consequential errors for data extraction and appraisal, and measured human effort for efficiency claims. Do not calculate new metrics as part of rapid extraction.

### 7. Limitations

**Short free text: normally 1–3 sentences.** Summarise the principal limitations explicitly acknowledged by the authors, particularly those affecting confidence or relevance to other reviews. Examples include narrow datasets, weak comparators, possible overlap with model training or development data, variable outputs, and missing information about verification. If none are reported, write Not stated. Place additional reviewer-identified concerns in the Quality assessment summary instead.

## D. Record transparency and interests (about 2 minutes)

### 8. Evaluation independence (new)

**Single select.** Consider the relationship to the evaluated tool, not simply whether the study has funding.

| Category | Decision rule |
| --- | --- |
| Independent | Available information explicitly supports independence from the tool developer, with no identified developer role or support. |
| Developer involvement | Tool developer, owner, employee or other directly involved contributor conducted or participated in the evaluation. |
| Developer funding / support | Developer funded or supplied support, such as free access, without reported involvement in conducting the evaluation. |
| Unclear | Available disclosures do not establish the relationship. |

Where developer involvement and support both apply, select Developer involvement and record the support in the disclosure field. For multiple tools, explain differences and flag the record if a single label would mislead. A statement of no competing interests alone does not establish independence. Do not automatically rate developer-led research as poor quality.

### 9. Funding and competing interests

**Short free text.** Combine the existing Commercial Influences, Funding Sources and Conflicts of Interest fields into one structured note:

- Funding: [source; none declared; or Not stated].
- Interests: [relevant financial or non-financial interests; none declared; or Not stated].
- Developer role/support: [reported relationship, free access, involvement, or Not stated].

Include relevant funder roles if described. Preserve distinctions between none declared and not reported. Do not infer commercial involvement from the use of a commercial product alone.

### 10. Transparency measures

**Multiple select.** Select only features explicitly reported. Do not equate an availability statement with public sharing.

| Category | Select when |
| --- | --- |
| Protocol / registration | Protocol or registration identified; note whether prospective when stated. |
| Data publicly available | Evaluation data are explicitly available openly. |
| Data available on request / restricted | Data access is offered subject to request or restrictions. |
| Code / materials publicly available | Evaluation code, prompts or other necessary materials are explicitly shared openly. |
| Methods clearly described | Sufficient detail is provided to understand the main evaluation procedure. This is a reviewer classification, not proof of reproducibility. |
| Funding / interests disclosed | A funding or competing interests statement is provided; note omissions in the disclosure field. |
| None identified | None of these measures can be identified in the materials examined. Select alone. |

An explicit statement that data are unavailable is not a positive availability measure. Record such restrictions in the appraisal summary if important. A protocol is not necessarily prospectively registered. Do not label an evaluation reproducible solely because code or data are shared.

## E. Appraise and check (about 4 minutes)

### 11. Rating

Apply the [Evaluation Confidence Assessment](critical-appraisal.html). Use the six guiding domains to make a brief overall judgement; do not average numerical domain scores.

| Stars | Confidence |
| --- | --- |
| 5 | Very high |
| 4 | High |
| 3 | Moderate |
| 2 | Low |
| 1 | Very low |
| 0 or blank | Not rated; no assessment completed or no results available |

A rating concerns confidence in the evaluation findings, not tool performance or fitness for use. Zero is not a level of confidence. Follow the appraisal framework for major weaknesses and insufficient information.

### 12. Quality assessment summary

**Short free text: normally 2–3 sentences.** Explain the main methodological strength and the one or two most important reasons for the rating. Consider design, comparator, dataset, performance measures, transparency and independence. Include reviewer-identified concerns when supported by the report. Do not repeat all limitations or the complete funding statement.

Suggested format: *The evaluation used [key strength]. Confidence is limited by [main concern and why it matters]. Overall confidence: [level].*

### Final check

Verify key numerical results, correct tool links, task and comparator categories, the independence label, and consistency between the rating and its explanation. Flag uncertain classifications for the project lead. If the time limit is reached, mark the record as requiring further review rather than filling missing details by assumption.

## Relationship to RAISE

This draft is informed by the 2026 versions of RAISE 1 (recommendations 2.1–2.8, especially 2.6–2.8), RAISE 2 (Sections 1–3, building, testing, evaluation and performance measures), and RAISE 3 (Tables 1–2 and Section 3, assessing tool suitability).

- [RAISE project website](https://www.raise-evidencesynthesis-ai.org/)
- [RAISE 1 project repository](https://doi.org/10.17605/OSF.IO/FWAUD)

The categories and extraction rules are proposed MetaEvidenceAI operational choices, not official RAISE categories. This is a pragmatic extraction guide, not a validated instrument or a claim of RAISE compliance. The project lead will pilot the rules with other contributors and document changes before formal adoption.

[Return to documentation homepage](index.html)
