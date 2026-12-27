**Evidence type:** Author-reported research covered in the November 25 arXiv listings. The manuscript records submission on October 21, 2026.

**Source date:** Author-reported research covered in the November 25 arXiv listings. The manuscript records submission on October 21, 2026.

## The development

A RAG assistant can produce a strong answer in one demonstration and behave differently when the same question is repeated. A single execution therefore gives a limited view of a stochastic workflow. The multi-run study makes that variation concrete and shows why reliability needs a separate evaluation discussion.

Researchers evaluated a deployed agentic RAG system using 739 questions, each repeated ten times. The correct documentation page appeared in at least one run for 69.4% of questions, but appeared in all ten runs for 50.9%. These are different aggregation criteria, rather than a model deteriorating between evaluations.

Retrieval planning accounted for the largest share of differences between runs. Finding the expected page did not guarantee a correct answer. The study examines one product-documentation system, so its exact rates should not be assumed for other deployments. Its answer-quality judge was not independently validated against human annotations.

## Why it matters

The any-run measure asks whether the expected page appeared at least once; the every-run measure asks whether it appeared in all repetitions. Neither measure alone is the probability that an answer is factually correct. I would keep retrieval success, answer support, and cross-run consistency separate.

## A practical example

**Hypothetical illustration, not a reported experiment.** Imagine a hypothetical assistant answering a question about a warranty exception. Across repeated runs, one search plan finds both the general warranty and the exception, while another stops after the general policy. The final answers can differ even though the documents and user question remain unchanged. I would compare the execution traces and identify the first decision that caused a meaningful difference. I would then investigate that decision before changing the final-answer prompt, because the missing evidence may be the immediate problem.

## My view

I would evaluate the distribution of outcomes rather than rely on a convincing example. I would also distinguish harmless changes in wording from changes in facts, evidence, or actions. Those differences deserve different responses.

I would make repeated execution part of evaluating an agentic system, especially after changes to planning or tools. I would also distinguish phrasing variation from factual contradiction. A different sentence structure is usually a different concern from a different eligibility decision. My evaluation would classify the consequences of variation, rather than treat every text difference as equally important.

## Questions I would discuss

### Would I run every live question ten times?

I would use repeated runs on representative evaluation cases before deployment and after changes. The number of repetitions should reflect the failure frequency I need to detect and the resources available. I would inspect execution traces to locate the first meaningful divergence.

### Would I expect exactly the same wording on every run?

I would define the consistency that matters to the task. I might permit different phrasing while requiring the same supported facts and action boundaries. I would test contradictions directly instead of relying solely on a similarity score.

### How would I respond if repeated runs reveal different answers?

I would first identify whether the difference comes from retrieval, a tool result, a planning decision, or generation. I would test a proposed change against the original cases and additional cases, looking for improved consistency without an unacceptable loss of useful coverage.

## Original sources

- [Agentic Systems Need Multi-Run Evaluation original paper](https://arxiv.org/abs/2611.31266)
- [Full text and limitations](https://arxiv.org/html/2611.31266v1)

## Related image

![Table of the first sources of divergence across repeated agentic RAG runs.](../images/2026-11-25_nov25_14.png)

The authors’ distribution of run-to-run divergence, reproduced from Table 1.

**Credit:** Karan Gupta, Sumit Bhatia, and Yunyao Li.

**Image source:** [https://arxiv.org/abs/2611.31266](https://arxiv.org/abs/2611.31266)

**Reuse status:** CC BY 4.0 — credit the authors, link the source and license, and state changes.

**Changes:** Table 1 cropped from page 3 of the downloaded source PDF and rendered as PNG; table content unchanged.
