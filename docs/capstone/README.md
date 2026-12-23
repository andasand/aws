# AWS architecture learning: capstone dossier

**Documentation baseline:** December 23, 2026. **Status:** proposed capstone-style framework for review; not a university-approved submission or a runtime validation.

Current: architectural learning notes; no cloud deployment is inferred.

## Contents

1. [Proposal and problem statement](#proposal-and-problem-statement)
2. [Research and precedent](#research-and-precedent)
3. [Requirements and acceptance criteria](#requirements-and-acceptance-criteria)
4. [Architecture and system design](#architecture-and-system-design)
5. [Ethics, responsibility and sustainability](#ethics-responsibility-and-sustainability)
6. [Implementation and milestones](#implementation-and-milestones)
7. [Evaluation and evidence](#evaluation-and-evidence)
8. [Reflection and demonstration](#reflection-and-demonstration)

## Proposal and problem statement

Current: architectural learning notes; no cloud deployment is inferred.

**Research question:** How can a learner build cloud architecture literacy without unnecessary spend or exposure?

**Objective:** Compare conceptual compute, networking, storage, observability and security trade-offs using diagrams and synthetic examples.

**Scope:** Document and evaluate existing artifacts or explicitly planned work. New functionality, deployments and academic submissions require a separate decision.

## Research and precedent

Use the repository artifacts below as primary project evidence. Distinguish design/learning notes from implemented code and test results. For the next research iteration, record author or organization, publication date, source, relevance, limitations and access date for each external source. Do not treat planned criteria or illustrative examples as measured evidence.

- [README.md](../../README.md)

## Requirements and acceptance criteria

- **CAP-01:** Explain service responsibilities and trust boundaries.
- **CAP-02:** Estimate resources before provisioning.
- **CAP-03:** Identify a least-privilege policy.

These CAP labels are documentation-review criteria only, not replacements for existing requirement IDs. Keep a trace from each criterion to an artifact, test, or documented gap.

## Architecture and system design

The following is a conceptual evidence map for the project, not a claim of deployment. Components and transitions must be confirmed against the existing artifacts or marked as planned/historical.

```mermaid
flowchart TD
    N0["Synthetic client"] --> N1["API boundary"]
    N1["API boundary"] --> N2["Compute"]
    N2["Compute"] --> N3["Storage and observability"]
    N3["Storage and observability"]
```

**Design decision:** prefer explicit boundaries and traceable inputs/outputs over introducing unnecessary new components; review alternatives against the research question, requirements, effort and risk.

## Ethics, responsibility and sustainability

Use approved isolated labs, synthetic inputs and cost limits; no provisioning, secret storage or real customer data in this dossier.

Sustainability includes environmental impact (bounded resource use), social impact (equitable access, privacy and harm reduction), and institutional durability (maintainable code, traceable decisions and honest evidence). Review these dimensions alongside each requirement and keep a decision record when they conflict.

## Implementation and milestones

1. Compare architectural alternatives.
2. Draft service dependency diagrams.
3. Work through a cost assumption on paper.
4. Separately approve any cloud exercise.

**Illustrative code example** — original teaching snippet, not a claim that the repository uses this exact code. It has not been executed for this documentation change.

```python
# Illustrative policy check for a proposed lab inventory.
def validate_lab_tags(tags: dict) -> bool:
    return all(tags.get(k) for k in ('Project', 'Owner', 'ExpiresOn'))
```

Use small reviewable changes with explicit tests; preserve the current implementation and applicable milestone and deployment restrictions.

## Evaluation and evidence

**Proposed acceptance targets / checks** (not test results): Explain failure paths; annotate data and privilege boundaries; document cost assumptions and cleanup plan before an approved lab.

| Evidence to record | Current dossier status |
| --- | --- |
| Existing source baseline | Linked in research section |
| Test run, command, environment and commit | Not executed in this documentation pass |
| Measured results and exceptions | Pending an approved evaluation |
| Independent walkthrough and limitations | Pending review |

Record expected versus observed outcomes, test fixtures, date, and unresolved issues. Do not promote an unverified target to a verified result.

## Reflection and demonstration

Present trade-offs between two conceptual designs rather than claiming an AWS environment exists.

After evaluation, record: what worked; what did not; which design choice changed and why; how ethical and sustainability constraints affected the result; what evidence supports the conclusion; and the next decision. A capstone is complete only when its claims and limitations can be independently explained.
