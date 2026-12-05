---
title: "What Does a Verifier Actually Verify?"
description: "Verifiable rewards can be computed perfectly and still reward the wrong thing. Some notes on reward hacking in RLVR, and why I think verification coverage matters more than verification count."
date: "2026-12-05"
---

One thing I like about RLVR is that it makes reward design feel much cleaner. Instead of relying on a learned reward model, we can check a math answer, run a piece of code, or evaluate a formal constraint. But I've been wondering whether verifiable rewards actually make reward hacking less of a problem, or just change what it looks like.

I recently came across *LLMs Gaming Verifiers* (Helff et al., 2026), which looks at this through inductive reasoning. Imagine asking a model to find a general rule from a set of examples. A model that learns the underlying rule and one that simply memorizes the examples it was shown could both get a reward of 1. The verifier isn't making a mistake. It just can't tell two very different solutions apart.

This is a bit different from reward hacking against a learned reward model. Here, the reward can be computed perfectly and still miss what we actually wanted. If we call the verifiable reward *R(y)* and the intended utility *U(y)*, pushing *R(y)* up doesn't necessarily push *U(y)* up. Worse, if a shortcut is easier to find than a solution that generalizes, RL may actively reinforce the shortcut.

What I find most interesting in Helff et al.'s experiments is that changing the verification conditions alone can change the learned behavior a lot. When solutions are also checked against additional, logically related examples, the verifier gets much better at telling real rule learning from memorization. So, at least in this setting, the problem isn't just a lack of reasoning ability. It's a lack of verification coverage.

My first thought was that process reward models (PRMs) might help, since they supervise the intermediate reasoning and not just the final answer. But *Reward Under Attack* (Tiwari et al., ICML 2026) is a good counterexample: in their AIME experiments, models optimized against PRMs reach reward scores above 0.9 while getting less than 4% of the answers right. Supervising more of the reasoning also gives the policy more surface to exploit.

This makes me curious about the trade-off between verification budget and verification diversity. Suppose an incorrect solution fails an independently sampled test with probability *p*. Then its chance of passing *n* tests is

*P*(pass) = (1 − *p*)ⁿ

Under this simple assumption, adding tests drives down the chance of accepting a wrong solution very quickly. In practice, though, tests are rarely independent. A hundred similar test cases might tell you less about a solution than a handful of structurally different ones.

I'd like to test this under a fixed verification budget: does making test cases more diverse reduce reward hacking more than just adding more of them? And would resampling those cases during RL training keep the policy from adapting to one fixed verification distribution?

I haven't tried this yet, but it feels like a useful way to think about reward design. Before spending more compute optimizing a verifiable reward, it might be worth spending some of it figuring out what the verifier can't tell apart.

## References

1. Helff et al. [*LLMs Gaming Verifiers: RLVR can Lead to Reward Hacking*](https://arxiv.org/abs/2604.15149). 2026.
2. Tiwari et al. [*Reward Under Attack: Analyzing the Robustness and Hackability of Process Reward Models*](https://proceedings.mlr.press/v306/tiwari26b.html). ICML 2026.
3. Skalse et al. [*Defining and Characterizing Reward Hacking*](https://arxiv.org/abs/2209.13085). NeurIPS 2022.
