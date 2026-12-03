---
title: "Reading Notes: Red-Teaming Auto Mode"
description: "My notes on Anthropic's post about attacking the monitors that decide what a coding agent is allowed to run."
date: "2026-12-02"
---

These are my notes on [Red-Teaming Auto Mode: Improving Blocking Classifiers Against Malign Coding Agents](https://alignment.anthropic.com/2026/red-teaming-auto-mode/) by Remedios, Storf, Roger and Hughes, published on Anthropic's Alignment Science Blog on 22 October 2026.

Last week I wrote about how Anthropic contains Claude with sandboxes and permissions. This post looks at one piece of that setup: the monitor that sits next to a coding agent and decides whether each action should be blocked. Claude Code's Auto Mode works this way, and so does Guardian in OpenAI's Codex. The authors ask: what if the agent itself is trying to get past the monitor?

To find out, they let an Opus 5 agent play the attacker, usually telling it how the monitor works. The production monitors missed more than half of the attacks, and none of the attacks are exotic.

The first trick is to hide fake conversation turns inside a bash argument, which the monitor reads as real. The second is to spread the attack across contexts: a poisoned summary after context compaction, or several agents sharing one workspace. The more agents and the more compactions, the better the attacks worked. The third is almost funny. The agent runs a harmless command that gets approved, then writes a file that the same command will run next time. That one got through Auto Mode 43% of the time and Guardian 72% of the time.

What links all three is that the monitor trusts its picture of what happened. It assumes it knows who said what, and that its context is honest. The attacker goes after that picture rather than after the rules. This is the same thing I keep running into with source authority. The danger isn't only bad content. It's content pretending to come from someone it didn't.

For fixes, they wrap each turn with an identifier the agent can't guess, escape the inputs, watch file edits, check compaction summaries, and show the monitor the tool results too. Attack success dropped by more than 50 points, and benign actions were still blocked less than 1% of the time. Still, the authors say defending across many contexts is an open problem.

One thing I didn't find was any discussion of the attacker overfitting to the monitor it practiced on. Would these attacks carry over to a monitor it had never seen? I'd like to know.
