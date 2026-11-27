---
title: "Do Agents Still Need Natural Language to Communicate with Other Agents?"
description: "When agents work together, I almost never read what they say to each other. So why are they still talking in words made for me?"
date: "2026-11-26"
---

More and more, the AI tools I use aren't one agent but several. One plans, one searches, one writes code, and they pass notes to each other the whole time. Those notes are in plain English.

The funny part is that I hardly ever read them. I only care about the final answer.

## Words are for people

Natural language is built for humans. It's full of little words that help us follow along. A model doesn't need most of them, but it still pays for every token.

Words also lose things. Inside a model, an idea is a long list of numbers. To pass it on, the model squeezes it into words, and the next model has to turn those words back into numbers. Something gets lost both ways.

So when no one is reading, language starts to look like a bottleneck.

## What else could they use?

I could think of three options. We could invent a new language just for models. We could keep text but pack it much tighter, like a new encoding. Or we could skip words completely and send the numbers inside the model, the middle layers, straight to the next agent.

Then I found two papers that try something close to this.

## BabelTele: text only models can read

The first one, from a team led by Shanghai Jiao Tong University, turns normal text into a very dense mix of words from many languages, math symbols, logic signs, and even emoji. They call it BabelTele.

It cuts the text to about 28% of its length and still keeps about 99.5% of the meaning. People struggle to read it. Gemini 3.1 Pro reads it fine.

Is it a new language or an encoding? I'd say neither. There are no fixed words or rules. It works more like a shorthand that models happen to share, and how well it works depends on which model writes it and which one reads it.

## Interlat: no words at all

The second paper goes all the way. Interlat takes the hidden states from a model's last layer, the step just before they'd become words, and hands them directly to the other agent. The authors also train a way to make these messages shorter.

If words lose meaning, don't use words. That's the whole idea, and I like how simple it is.

## So do they still need words?

Maybe not always. But I don't think words are going away soon. Any model can read text, and when something breaks, I can still open the messages and see what happened. I can't do that with a pile of hidden states.

My guess is we'll end up with both: plain words where people need to check, and model-only messages where speed matters more.

## References

1. J. Zhu, H. Peng, et al. [*Large Language Models Do Not Always Need Readable Language*](https://arxiv.org/abs/2606.19857). arXiv:2606.19857, 2026.
2. Z. Du, R. Wang, et al. [*Enabling Agents to Communicate Entirely in Latent Space*](https://arxiv.org/abs/2511.09149). ACL 2026. arXiv:2511.09149.
