---
title: "Reading Notes: Anthropic's \"How we contain Claude across products\""
description: "My notes after reading Anthropic's post on sandboxes, permissions, and why a trusted tool can still hand back an attack."
date: "2026-11-25"
---

*This is a reading note, not original research. I'm writing down what stuck with me after reading Anthropic's [How we contain Claude across products](https://www.anthropic.com/research/how-we-contain-claude) (25 May 2026).*

A lot of Anthropic's blog posts teach me more than papers do, and they're easier to read. I expected this one to be about clever classifiers. What I got was mostly about walls. The argument is that you can't count on humans approving every action. People clicked yes on about 93% of Claude Code's permission prompts. So the real work goes into limiting what the agent *can* do at all: sandboxes, VMs, network denied by default, credentials that never enter the box.

The line I keep thinking about is that tool output is an attack surface even when the tool is trusted. Their example is a poisoned GitHub README that passed malware checks. The tool did its job. What it brought back was the problem. And afterwards the log just shows a successful, authorized call.

That changed how I think about my own work. I've been treating "where did this come from?" as one question. It's really three:

1. **Who is the source?** Identity.
2. **Should I believe what it says?** Content.
3. **What is it allowed to make me do?** Permission.

A trusted source can still send untrusted content, and neither one should grant execution rights by itself. The post never uses this exact split. That part is my reading. But its stories fit it: an allowlisted domain abused with an attacker's key, a repo hook that ran before the trust dialog.

One more line I liked: the weakest layer is the one you built yourself. The hypervisors held. A custom proxy broke.

I'll lean on this post as the engineering background for what I write next on source authority.
