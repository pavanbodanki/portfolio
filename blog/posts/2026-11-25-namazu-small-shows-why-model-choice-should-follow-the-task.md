**Topics:** AI agents

**Evidence type:** Model announcement published November 25, 2026, with vendor-reported benchmarks. Independent validation was not verified.

**Source date:** Model announcement published November 25, 2026, with vendor-reported benchmarks. Independent validation was not verified.

## The development

A model can perform strongly on a broad benchmark average while remaining weak on tasks that matter to a particular application. Namazu Small provides a useful example of why agent-model selection should examine the pattern behind the score, especially when external search and internal knowledge play different roles.

Sakana announced Namazu Small, a 30-billion-parameter reasoning model developed from NVIDIA’s Nemotron 3 Nano base. It targets web research, long-document understanding, and answers supported by evidence. Details of planned on-premises availability are expected in early-to-mid December.

Sakana reports a higher average across 25 benchmarks than Nemotron 3 Nano and Nemotron 3 Super. Individual results vary: Namazu Small scored 73.5 versus Super’s 36.1 on BrowseComp, but 6.8 versus 18.1 on SimpleQA Verified. This illustrates why a broad average needs to be unpacked before choosing a model for an agent.

## Why it matters

I would distinguish a model’s ability to gather and use external evidence from the facts it can answer without those tools. An application may depend on both. The useful comparison would hold the tools, budget, and evaluation conditions consistent while examining the tasks the application actually performs.

## A practical example

**Hypothetical illustration, not a reported experiment.** Imagine a hypothetical research assistant that answers questions about recent product changes and also explains older technical concepts. I would include fresh questions requiring web research, document-based questions requiring exact support, and questions answered without search. I would inspect whether the assistant recognizes when evidence is needed and whether its citations support the answer. I would also include cases where search returns incomplete information. A high research score would not tell me how the assistant handles every one of these situations.

## My view

I would choose a model around the work it must perform. For a research assistant, evidence gathering and supported answers would receive substantial attention. I would also examine the areas where it performs poorly and whether they affect the intended workflow.

I would welcome capable models that broaden deployment options, including possible use on an organization’s own infrastructure. I would still wait for concrete availability and operating details before planning around them. My selection decision would follow task quality and practical requirements, rather than a model-size comparison or one headline average.

## Questions I would discuss

### Would the higher average convince me that this is the better model?

I would first compare it on my own representative tasks, using the same tools and resource budget. I would include unsupported claims, repeated-run consistency, latency, and search cost, and wait for concrete deployment details before assuming local availability.

### Would stronger web-search performance compensate for weaker internal knowledge?

I would test that balance within the application. If search is available and reliable, it may address some knowledge gaps. I would still evaluate tool failures, missing evidence, and whether the model knows when it needs additional information.

### What would I need before considering local deployment?

I would want confirmed access terms, supported formats, hardware requirements, serving behavior, and measurements on representative tasks. I would compare the full operating effort with other options rather than assume that a smaller model automatically creates a lower-cost system.

## Original sources

- [Sakana Namazu Small original announcement and benchmark table](https://sakana.ai/namazu-small/)

## Related image

![Sakana AI’s reported Namazu Small benchmark comparison; the results are vendor-reported.](../images/2026-11-25_nov25_20.png)

Sakana AI’s reported Namazu Small benchmark comparison; the results are vendor-reported.

**Credit:** Sakana AI.

**Image source:** [https://sakana.ai/namazu-small/](https://sakana.ai/namazu-small/)

**Reuse status:** Reuse license not stated on the inspected source page. Copyright remains with the source owner; check permission before publication.

**Changes:** Original downloaded image bytes; no changes.
