# CONSISTENCY AUDIT RESULTS

## Purpose

This document defines the expected format and content of Project Consistency Audit reports.

Each completed Project Consistency Audit produces a report saved in this directory.

Reports provide a record of the project's consistency at the time of the audit, identify potential problems, and recommend improvements.

The reports are intended for human review and decision-making. They are not authorization for an AI agent to make changes.

## Report Naming

Each report should use the following naming convention:

`YYYY-MM-DD-PROJECT-CONSISTENCY-AUDIT.md`

The date identifies when the audit was performed.

Previous reports must be preserved. New audits create new reports rather than replacing existing ones.

## Report Structure

Each report should contain the following sections.

### 1. Executive Summary

Provide a concise overview of the audit.

Include:

- General assessment of project consistency.
- Significant findings.
- Areas that appear consistent and well maintained.
- Important concerns requiring human attention.

The summary should communicate the overall condition of the project without requiring the reader to review every finding.

### 2. Audit Scope

Describe what was examined during the audit.

Identify relevant areas, such as:

- Project documentation.
- Domain model and terminology.
- Source code.
- File and directory organization.
- Class, interface, method, and property naming.
- UI labels and navigation.
- API definitions and data structures.
- Database models and persistence.
- Configuration.
- Tests.
- Architectural and technical decisions.

Do not imply that an area was audited if it was not examined.

Identify limitations, incomplete areas, or unavailable information.

### 3. Findings

Document each inconsistency or potential issue.

Every finding should include:

- A unique finding identifier.
- A descriptive title.
- The affected files or project locations.
- Relevant terminology, code, or behavior.
- An explanation of the inconsistency.
- Why it matters.
- A recommended resolution, when appropriate.

Findings should be specific enough that a developer can locate and understand the issue without repeating the entire audit.

### 4. Significance

Indicate the significance of each finding.

Use these classifications:

- **Critical:** A serious inconsistency that threatens correctness, security, or a fundamental architectural decision.
- **High:** A significant inconsistency likely to cause defects, confusion, or substantial rework.
- **Medium:** An inconsistency that creates avoidable confusion or maintenance difficulty.
- **Low:** A minor inconsistency or naming improvement.
- **Informational:** An observation worth recording that does not necessarily require corrective action.

Significance should reflect the potential impact, not simply the number of files affected.

### 5. Recommendations

Summarize recommended actions.

Distinguish between:

- Corrections that should be considered.
- Decisions that require human input.
- Documentation that may need updating.
- Implementation that may need correction.
- Potential improvements that can be deferred.

Recommendations must not be presented as approved requirements or decisions.

### 6. Outstanding Issues

Identify questions that could not be resolved during the audit.

Examples include:

- Ambiguous terminology.
- Conflicting requirements.
- Unclear ownership of a concept.
- Missing technical decisions.
- Uncertain intended behavior.

Do not invent answers to unresolved questions.

### 7. Comparison with Previous Audits

When previous audit reports exist, compare the current findings with earlier reports.

Identify:

- Previously reported findings that remain unresolved.
- Findings that have been corrected.
- Findings that have reappeared.
- New inconsistencies.
- Changes in significance.
- Areas where consistency has improved or deteriorated.

Do not assume a previous finding was corrected simply because it no longer appears. Verify the relevant project areas.

## Finding Classification

Each finding should also indicate its status when comparison with previous audits is possible:

- **New:** First identified in this audit.
- **Unresolved:** Previously identified and still present.
- **Recurring:** Previously corrected or believed resolved, but now present again.
- **Resolved:** Previously identified and verified as corrected.
- **Reclassified:** The understanding or significance of a previous finding has changed.

For a first audit, findings will generally be classified as New.

## Evidence and Accuracy

Audit findings must be supported by evidence from the project.

Reference specific files, symbols, sections, or locations whenever possible.

Clearly distinguish between:

- Confirmed inconsistencies.
- Probable inconsistencies.
- Potential improvements.
- Questions requiring human clarification.

Do not report stylistic preferences as defects unless they conflict with an established project standard.

Do not assume that different names necessarily represent the same concept.

Do not assume that documentation is always correct or that implementation is always correct. Either may have become outdated as the project evolved.

## Report Quality

Reports should be factual, specific, and constructive.

Avoid vague statements such as "naming is inconsistent throughout the project" without identifying examples.

Avoid overwhelming the reader with trivial observations.

Group related findings when doing so makes the report easier to understand, but do not combine unrelated problems merely to reduce the number of findings.

Prioritize findings according to their significance and potential impact.

## Suggested Action Items

Every audit report should conclude with a consolidated list of suggested action items.

The purpose of this section is to translate audit findings and recommendations into actionable work that can be reviewed, prioritized, assigned, and completed.

Action items are suggestions, not approved development tasks. Human review and approval are required before work begins.

### Action Item Requirements

Each action item should include:

- **ID:** A unique identifier