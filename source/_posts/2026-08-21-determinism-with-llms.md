---
id: 43
title: Never do stochastically what can be done deterministically 
date: '2026-08-21 00:00:00 +0200'
excerpt: Everyone and their grandma now has 500 agents running everything in their life. But in this article I'll give contrarian opinion and argue there is a better way 
---

With the current cheap tokens and the highly intelligent models, it's enticing to throw prompts at problems. I do it as well. The art is in picking the right problem to throw it at. Wielding an LLM is like wielding a hammer. Everything starts looking like a nail. But as collective humanity learn many times already - not everything is a nail. 

Let me show you an example.

> Daily status report from GitHub 

You're probably thinking, _"Well that's the exactly right case because the LLM reads the information from GitHub and then it summarizes it based on some priorities. It can understand the language in pull requests, so it can understand that there is an argument inside one of them, etc."_ And I am not arguing with that! 

My argument aims at reliability and trust. 

For the status report to be useful it needs to be reliable. And that's a tall ask for a stochastic LLM.

You probably already noticed that if you ask an LLM the same question multiple times, you get different answers. For example:

> Who wrote Macbeth?

First response: 

> Macbeth was written by William Shakespeare. Most scholars believe Shakespeare wrote Macbeth around 1606, during the reign of James VI and I...

Second response:

> Macbeth was written by William Shakespeare, probably between 1606 and 1607...

Third response:

> William Shakespeare wrote Macbeth. It is one of his best-known tragedies and is believed to have been written around 1606 during the reign of King James I.


Well, all those answers are factually correct. Each of them shows different reasoning and surface different pieces of the corpus of all the truthful information, though. What's worse, the differences compound across responses with each LLM turn. If you're inside the agentic loop and there are multiple iterations, each loop between you and the LLM adds another layer of difference. 

You will encounter the same situation in our Github example. The LLM will have to run a reasoning loop to decide how exactly the status report should look. You may specify that in the prompt but still, it will have to reason about how to get the exact information it needs. In one of the cases it may forget that pull requests that are marked blocked are not yet merged. Sometimes it may forget that by default there is a limit of 100 entries in the response. There are a gazillion little things that influence the final result that the LLM might randomly pick incorrectly. How do we work around that? With determinism.

## Deterministic process should always be executed using a deterministic tool 

Extracting information about your PRs from GitHub is deterministic. *There should be a script for that.* You can use the LLM to create the script but once the script is created its output is deterministic and will never fail in unexpected way. Its output can then be fed into the non-deterministic LLM to do its non-deterministic work. You can even make executing the script part of a skill you use. But having it as script ensures that it will have the correct output. 

