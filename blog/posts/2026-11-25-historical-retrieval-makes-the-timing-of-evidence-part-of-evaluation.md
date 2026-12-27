**Topics:** RAG

**Evidence type:** Product announcement and internal evaluation published November 25, 2026.

**Source date:** Product announcement and internal evaluation published November 25, 2026.

## The development

An evaluation of past decisions can become misleading when it uses information that appeared afterward. Historical web retrieval addresses one part of this problem by making the evidence cutoff explicit. Perplexity Time Machine brings that capability into search and full-page retrieval workflows.

Perplexity introduced Time Machine for its Search and Context APIs. A timestamp cutoff restricts retrieval to stored page versions captured at or before the selected time, currently extending up to 365 days into the past. Search results and full-page reading use the same cutoff.

This extends RAG by controlling when evidence was available. It is relevant when evaluating historical questions, replaying research workflows, or comparing a forecast with what happened later. The product announcement includes internal evaluation, which should be distinguished from independent verification of historical completeness or leakage prevention.

## Why it matters

The relevant distinction is between a page’s historical version and the version available today. A publication date alone may not reveal later edits. I would want the selected cutoff applied consistently to both discovering pages and reading their contents.

## A practical example

**Hypothetical illustration, not a reported experiment.** Suppose I wanted to evaluate a hypothetical assistant that summarized what was known about a product launch before its announcement. Today’s web pages might include the final specifications, even when their original publication dates precede the launch. I would set an evaluation cutoff, inspect the stored page versions, and identify missing snapshots. I would also check whether later information entered through other tools or the model’s existing knowledge. The goal would be to assess the task using the information conditions that the evaluation intends to represent.

## My view

I think the timing of evidence deserves explicit attention. A research assistant can look impressive when today’s search results already reveal the outcome of yesterday’s question. I would want the evaluation to reflect the information available when the decision had to be made.

I would like timing to become a visible part of evidence handling. For a living blog, that also matters when an explanation changes after new research or a product update. I would preserve the date of the claim and the date of the supporting evidence, so readers can distinguish what was known then from what is known now.

## Questions I would discuss

### Would historical retrieval guarantee an evaluation free of hindsight?

I would still audit the returned pages, missing snapshots, and the model’s possible prior exposure to the outcome. Fixing external evidence addresses one source of leakage; it does not erase information already present in a model.

### Would a timestamp make an evaluation fully reproducible?

I would also preserve the queries, returned pages, model version, settings, and relevant tool behavior. A fixed cutoff would help control the evidence environment, but I would check whether the same historical material remains available and whether other inputs changed.

### What would I do when a useful historical page has no snapshot?

I would document the missing evidence and its possible effect on the result. I would avoid silently substituting today’s page. Depending on the evaluation goal, I would either use an authorized archival source or mark that case as having incomplete historical coverage.

## Original sources

- [Perplexity Time Machine original announcement](https://www.perplexity.ai/en-GB/hub/blog/freeze-the-web-with-perplexity-time-machine)

## Related image

![Official artwork accompanying the Perplexity Time Machine announcement.](../images/2026-11-25_nov25_15.png)

Official artwork accompanying the Perplexity Time Machine announcement.

**Credit:** Perplexity.

**Image source:** [https://www.perplexity.ai/en-GB/hub/blog/freeze-the-web-with-perplexity-time-machine](https://www.perplexity.ai/en-GB/hub/blog/freeze-the-web-with-perplexity-time-machine)

**Reuse status:** Reuse license not stated on the inspected source page. Copyright remains with the source owner; check permission before publication.

**Changes:** Original downloaded image bytes; no changes.
