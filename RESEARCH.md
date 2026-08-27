# Research

DecisionTrace was built to test one claim: that structured, evidence-backed
decision records answer questions about a repository's history better than
retrieval over the raw text. The benchmark was built to demonstrate that
advantage.

**It does not demonstrate it.**

Most of the research lives on branches rather than on `main`, so every link
below is pinned to a commit SHA and resolves regardless of what any branch tip
later becomes.

## The result

`v0` appeared to show a large gap. `v2`, which asks one targeted question per
named alternative instead of one broad question per document, found that gap was
"two artifacts pointing in opposite directions": the structured arm was held
down by ground truth it could not have matched, and RAG was held down by a
labelling asymmetry.

With the structured store built without ever seeing the question list, and RAG
told the identity of what it retrieved, at n = 83 across 33 decisions and 4
repositories:

| Condition | Combined | 95% CI | Hallucination |
|---|---|---|---|
| `code_only` | 10% (8/83) | 5%–18% | 2% |
| `rag` | 55% (46/83) | 45%–66% | 7% |
| `structured` | 99% (82/83) | 93%–100% | 0% |
| `structured_ingested` | **87% (72/83)** | 78%–92% | 0% |
| `rag_labelled` | **89% (74/83)** | 81%–94% | 0% |

The two arms that matter are the bottom two. RAG is ahead by two cases, far
inside both Wilson intervals. The verdict under unchanged thresholds is CAUTION,
one point below the KILL line, and the source records the comparison as
inconclusive at this sample size rather than as a win for either arm.

The `structured` row at 99% is not the result. That store was built with sight
of the question list. The v0 source names the related threat to validity
directly: citation-correctness is satisfied by construction for the structured
arm, because every retrieved card carries its own citation inline.

`v0` and `v2` are different tasks. Their headline numbers must not be
differenced.

- [RESULTS_V2.md](https://github.com/Yatsuiii/decisiontrace/blob/d17e014f5eb3ad08290f6cca725f1f41eb4b4070/RESULTS_V2.md)
- [RESULTS.md, v0](https://github.com/Yatsuiii/decisiontrace/blob/d17e014f5eb3ad08290f6cca725f1f41eb4b4070/RESULTS.md)
- [RESULTS_AUTHORITY_PROSPECTIVE.md](https://github.com/Yatsuiii/decisiontrace/blob/495c235d4f657304996dc88feb778b44f2f67b8c/RESULTS_AUTHORITY_PROSPECTIVE.md)

## Action-compliance pilot

Ten hand-built tasks drawn from real upstream changes in Kubernetes, Django,
pip, CPython, packaging, OpenTofu, axum and Go, each with its own per-task
sanity results. This is the most externally grounded artifact here: the tasks
come from other people's repositories rather than from fixtures this project
controls.

- [pilot/](https://github.com/Yatsuiii/decisiontrace/blob/699ddb5cc90694291fc1945ccd7543bbab65dbf5/pilot/task-02-django-index-together-superseded/SANITY_RESULTS.md),
  linked at one task; browse the sibling directories for the rest.

## Why this is worth reading anyway

The benchmark was built by the person who wanted it to succeed, and it reports
that it did not. Thresholds were fixed in `grade.py` before results were seen
and were not relaxed afterwards. A confound that made the structured arm look
worse was found and fixed, which moved the number against the thesis rather than
for it. Stale claims were corrected in the source rather than left standing.

DecisionTrace was extracted from
[Yatsuiii/custody](https://github.com/Yatsuiii/custody), where it previously
shared a repository with an unrelated project.
