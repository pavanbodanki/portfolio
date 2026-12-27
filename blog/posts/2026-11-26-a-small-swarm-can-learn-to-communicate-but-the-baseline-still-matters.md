**Topics:** Multi-agent systems

**Evidence type:** First-party reproducible training walkthrough; controlled synthetic task

**Source date:** November 26, 2026 publication or release, as recorded in the source and recovered daily coverage.

## The development

Hugging Face’s walkthrough trains four logical agents that share one small language-model policy but have separate contexts and private inputs. Their task requires exchanging information, and the reward combines correct team performance with a penalty for generated tokens.

Across the reported training windows, success increased from about 6.6% to 82.3%, while generated tokens per attempt fell by 37.4%. A held-out check at checkpoint 75 solved 26 of 32 problems. The token-efficiency figures came from training attempts, not retained held-out efficiency measurements. Importantly, no isolated agent could solve this task with its private information alone. The experiment therefore demonstrates learning to cooperate in this setup; it does not establish that a communicating team beats a fully informed single agent at an equal budget.

## Why it matters

Communication is a behavior that can be trained and evaluated. More messages need not mean more total tokens, and higher success need not mean that adding agents was the decisive improvement. The task, information distribution, training process, and total budget all contribute to the result.

## A practical example

**Hypothetical illustration, not a reported experiment.** Imagine four agents each receiving a different part of a scheduling puzzle. The answer depends on combining all four parts. I would test whether the agents exchange the necessary constraints and stop once they have enough information, then compare the team with an appropriate baseline that receives the same total evidence.

## My view

I like that the walkthrough makes the experiment reproducible and discusses what its comparison can establish. My interest is whether communication earns its cost on tasks that do not require a team by construction. I would report training success, held-out success, tokens, and coordination failures separately. Otherwise, an appealing swarm demonstration can become an unsupported claim about the best architecture for ordinary work.

## Questions I would discuss

### Would I use four agents for every problem after this result?

I would first ask whether the task has information or work that benefits from being divided. If one agent can access the same evidence and solve it reliably, I would compare that simpler design before introducing extra contexts and communication.

### Why do the held-out and training numbers differ?

They describe different measurements. The training curve averages recent batches, while the checkpoint result uses a small separate problem set. I would retain both, state the sample sizes, and avoid presenting either as a precise estimate for unrelated tasks.

### How would I test whether communication itself helps?

I would compare communicating and independent teams with matched evidence, models, and budgets, alongside a single-agent baseline where meaningful. I would also inspect message content to determine whether agents actually share useful constraints or merely repeat work.

## Original sources

- [Swarms, Flocks, Gangs: How to build, train, and evaluate multi-agent systems](https://huggingface.co/blog/training-swarms)

## Related image

![A small swarm can learn to communicate, but the baseline still matters — related original-source image.](../images/2026-11-26_hf_swarms.png)

The authors’ conceptual matched-budget comparison. This sketch is an evaluation expectation, not measured experimental data.

**Credit:** Ben Burtenshaw and Kashif Rasul / Hugging Face.

**Image source:** [https://huggingface.co/blog/training-swarms](https://huggingface.co/blog/training-swarms)

**Reuse status:** A separate image reuse license was not verified. Source ownership and any trademark rights remain with their owners; review the original terms before publishing.

**Changes:** Original downloaded image bytes; no changes.
