**Topics:** RAG, AI agents

**Evidence type:** Research preprint with offline evaluation and a reported randomized deployment experiment

**Source date:** Initial manuscript submitted November 25, 2026 (UTC); reviewed full-text version v1.

## The development

The customer-support study treats human operator replies as material to verify before using them as training targets. A reply can sound helpful while containing claims absent from the agent’s knowledge base or tool records. The authors check claims individually, use unsupported material to identify gaps in evidence, and reward coverage of verified claims alongside factual precision.

The reported offline hallucination flag rate was 8.6% for the claim-reward-trained agent versus 13.6% for the supervised baseline. Separately, a deployment A/B comparison against an existing procedural bot increased conversations closed without an operator from 63.3% to 80.8%. Those comparisons use different baselines and measure different outcomes; the deployment’s customer-satisfaction result was slightly lower. They should not be combined into a single claim of universal improvement.

## Why it matters

This connects RAG to training quality. Retrieving evidence at answer time helps only if training also rewards appropriate use of that evidence. The interesting shift is from imitating an entire response to checking which individual statements deserve to be learned. A human-authored reference is a source of supervision, not an automatic guarantee of factual support.

## A practical example

**Hypothetical illustration, not a reported experiment.** Imagine a support agent learning from a reply that correctly explains a return window but invents a free-shipping exception. I would preserve the supported return rule, flag the exception for investigation, and check whether a missing tool result could justify it. Copying the whole reply would teach the useful information and the unsupported promise together.

## My view

I agree with making evidence quality part of the training architecture. I would be cautious about rewarding automation alone, because closing a conversation without a person can still leave a customer with an incomplete answer. My preferred evaluation would preserve separate measures for support, coverage, escalation, and user experience. That makes a tradeoff visible instead of allowing a favorable operational number to hide it.

## Questions I would discuss

### Would I stop using human-written reference answers?

No. I would use them as valuable examples while checking what supports their factual content. When a reference contains an unsupported statement, I would investigate the evidence gap rather than automatically treating either the operator or the model as correct.

### Does fewer escalations establish a better agent?

I would also examine whether the issue was resolved correctly, whether the customer understood the response, and whether difficult cases were escalated appropriately. A lower escalation rate can indicate useful automation or an agent that continues when it should ask for help.

### How would I adapt this idea to another domain?

I would define the claims that matter, preserve their evidence links, and use representative held-out cases to examine both unsupported additions and missing information. The reward should reflect the work the system is meant to perform, rather than just the style of a preferred response.

## Original sources

- [Learning from Unreliable Operator References: Claim-Level Rewards for Customer Support Agents](https://arxiv.org/abs/2611.34341)
- [Reviewed version v1](https://arxiv.org/html/2611.34341v1)

## Related image

![Reliable agent training starts with checking the answers we imitate — related original-source image.](../images/2026-11-26_grounded_training.png)

Original source figure accompanying this research or product discussion; see the linked source for its definitions and conditions.

**Credit:** Stoianov, Dmitrii, Tsymboi, Olga, Taranets, Danil, Strizhakov, Daniil, Buryak, Ilya, Dautov, Almaz and coauthors.

**Image source:** [https://arxiv.org/abs/2611.34341](https://arxiv.org/abs/2611.34341)

**Reuse status:** The source lists http://arxiv.org/licenses/nonexclusive-distrib/1.0/. Check its asset-specific conditions before publishing; attribution alone does not grant permission.

**Changes:** Original downloaded image bytes; no changes.
