---
title: "Reading Notes: Where Should the Supervisor of an LLM Agent Sit?"
description: "A supervisor can stop most prompt injection attacks, but it also stops the agent from getting anything done. My notes on a paper that measures both."
date: "2026-12-10"
---

These are my notes on [*Where Should the Supervisor of an LLM Agent Sit?*](https://arxiv.org/abs/2612.00080) by Alevcan, Calciati, Mateus-Coelho and Campos, posted on arXiv on 30 November 2026.

As LLM agents get better at using external tools, indirect prompt injection keeps getting more serious. A common defense is to add a supervisor that checks the agent's actions before they run. That raises a question I find interesting: where should the supervisor sit, and can it protect the agent without stopping it from doing legitimate work?

The paper compares several defenses: rule-based permission checks, prompt injection classifiers, self-review, an independent LLM supervisor, and hybrids of these. The figure below, from the paper, shows where each one acts.

![Where each defense acts: the classifier scores what the agent reads; self-review, permission rules with a taint check, and the independent supervisor check egress actions before they run](assets/supervisor-placement.png)

*Fig. 1 from Alevcan et al. Dashed arrows are checks. The hybrid supervisor runs the rules and taint check first, and only asks the independent supervisor if they allow the action.*

The experiments are controlled and fairly small: Qwen3-1.7B and Qwen3-4B, with 180 attack cases and 42 benign cases per main configuration.

The results show a clear trade-off between security and utility. For Qwen3-4B, an independent supervisor cuts the attack success rate from 86.1% to 21.7%. But only 8.3% of the attacked tasks end up completed safely. The supervisor itself gets overly suspicious after reading malicious content, and starts blocking legitimate actions even when the agent is doing the right thing.

The authors' fix is simple and works well. Whenever the supervisor wants to block an action, it has to quote evidence directly from that action. A deterministic program then checks that the quote really exists. Blocks without support get cancelled. This raises safe task completion from 8.3% to 77.2%, and lowers the attack success rate to 15.6%.

It isn't a complete solution, though. Some harmful actions don't contain any obviously malicious text, so cancelling unsupported blocks could let those through. And on AgentDojo the mechanism doesn't improve safe task completion at all, which makes me wonder how well it generalizes.

What I value most in this paper is how it evaluates defenses. In agent security, it's fairly easy to get a low attack success rate by making a defense more and more restrictive. The extreme case is an agent that refuses to run any action. It would be safe against a lot of attacks and completely useless.

So judging an agent defense takes more than counting the attacks it stops. We should also ask whether the agent can recover from an attack and still finish what the user actually asked for. **A good defense should keep the useful behavior, not just remove the dangerous behavior.**

I'm grateful to the authors for this paper. Lately I've been thinking a lot about over-refusal, and about monitors that sit next to an agent and decide what it's allowed to do. This paper put numbers on something I'd only had a vague feeling about: a defense that blocks everything isn't really a defense. It also gave me a concrete idea, making blocks carry checkable evidence, that I want to keep in mind going forward.
