---
title: "Learning Notes: Recursive Synthetic Data Training in RSI"
description: "If a model keeps training on its own output, does it get better or slowly fall apart? My notes from two papers that point in different directions."
date: "2026-12-01"
---

*These are my learning notes, not original research.*

I've been thinking a lot about RSI, recursive self-improvement, lately: a model helps build a better model, which builds a better one still. The part I keep tripping over is the data. If a model is going to improve itself, sooner or later it has to learn from data it made. I wanted to know how that's supposed to work, and where it breaks.

I started with the bad news.

Shumailov et al. have a Nature paper with a blunt title: *AI models collapse when trained on recursively generated data*. The setup is the simplest version of RSI: train a model, have it generate text, train the next model on that text, repeat. They tried it on a small language model, OPT-125m, and on simpler models like Gaussian mixtures. Same story each time.

The model doesn't fall apart all at once. It loses the rare stuff first, the tails of the distribution. Unusual examples get sampled a bit less each generation, so the next model sees even fewer. Eventually the output settles into a narrow, repetitive middle that looks little like the original data. That's model collapse.

What stuck with me is that nothing has to go "wrong" for this to happen. Each model is a slightly imperfect copy, and a copy of a copy loses a bit more every time, like photocopying a photocopy. Mixing a random 10% of the original data back in each round left only minor degradation. But the basic lesson holds: feed a model nothing but its own output and don't expect it to get better.

So how could RSI work at all? STaR, the Self-Taught Reasoner from Zelikman et al., also trains a model on its own output, with one big difference: it doesn't keep everything. The model writes a step-by-step rationale for each question, and STaR keeps only the ones that reach the right answer. It fine-tunes on those and goes around again.

For questions the model gets wrong, there's a neat trick. They hand it the correct answer as a hint and ask it to explain why that answer is right. This rationalization step lets it learn from problems it couldn't solve alone. Each round also starts fine-tuning from the original model instead of the last one, which I read as a guard against drift piling up. With GPT-J (6B), STaR got 72.5% on CommonsenseQA, close to the 73.0% of a fine-tuned GPT-3 about 30 times its size.

So the difference isn't whether synthetic data is good or bad. In the collapse paper, nothing outside the loop checks the output, so errors compound. In STaR, every example has to pass a check against something real, the correct answer. That check keeps the loop tied to the truth.

My takeaway for now: the data isn't what makes RSI work, the filter is. A model can learn from its own work as long as something it can't fool decides what's worth keeping.

Which leaves the question I want to dig into next. STaR has answers to check against. Most tasks we'd care about for RSI don't. If the filter is just another model, it can be wrong too, and then we're back to copying copies, only slower.

## References

1. I. Shumailov, Z. Shumaylov, Y. Zhao, N. Papernot, R. Anderson, Y. Gal. [*AI models collapse when trained on recursively generated data*](https://www.nature.com/articles/s41586-024-07566-y). Nature 631, 755–759, 2024.
2. E. Zelikman, Y. Wu, J. Mu, N. D. Goodman. [*STaR: Bootstrapping Reasoning With Reasoning*](https://arxiv.org/abs/2203.14465). NeurIPS 2022. arXiv:2203.14465.
