---
title: Software factories for the grunt work, and then deterministic flows
date: 2026-12-04
tags:
  - agentic-engineering
  - advent-of-word-2026
---
_(note: I recorded this as a voice note and then drafted out the post)_

Over the last couple of years, as agenting engineering has developed, I've seen a pattern in various domains where AI is applied to solve a problem. 

_Initially the excitement is high and LLM inference (via agents) is applied directly to the problem. Over time it is realised that a better solution is **a mix of deterministic code with an AI-assisted fallback**._

A very good example I have closely witnessed is agentic testing. In this form of testing, an agent interacts with your product (web or mobile) and verifies a test case. In the beginning tools would just run agents using OCR, with model inference detecting elements on the screen and deciding the next steps to execute.

Over time the tool creators realised that this is extremely expensive and slow, because inference on each step takes a lot of time and a lot of tokens. When you run these tests repeatedly, you're doing the same work each time, so why not cache it?

You could do this at the model level, but there's a better cache level, which is the test case itself. If you can generate a deterministic spec for the test case (often code), you can run that code and only use LLM inference when it fails to identify an element on the screen. That's where the real value of the system is realised, and I've seen the same happen in a lot of other domains.

I've been looking into software factories, where agents work together to continuously implement solutions for problem specs. I don't completely believe in an always-running factory model, and I think the community is also converging to this conclusion. In a "general" sense, they don't make sense. They are better suited to do grunt work, the lower-level work where [uncertainty is low and the spec is very clear](https://adamtornhill.substack.com/p/dark-software-factories-before-you). These are things you would just be frustrated to fix, like upgrading a dependency or fixing a straightforward bug.

Think of all the problems you, as a human developer, would not be keen to take up. These are the ones a software factory can solve.

Even then, if you run them long-term and analyse how your agents work, some patterns might come up. At that point you might want to [distill](https://en.wikipedia.org/wiki/Knowledge_distillation) a smaller model for your particular kind of grunt work, instead of using a large language model for your agents. The smaller model can solve the same, more certain problems at a very low cost.

I think every field where applied AI works today will converge to the same state. Agentic AI is used to solve the problem at hand, and once the problem stabilises and patterns evolve, it moves towards something more deterministic. Large language models will then get replaced by workflows or smaller, specific models aligned with the nature of the work.

This is also true for System 1 models (so-called generic classifiers). They are great to get started with when the shape of your problem is unknown. But over time, when you use something like Jev, you might see that your classification problem has a finite number of states, and then you can just replace it with a more definite classifier.

AI helps people get started on problems which seemed hard to begin with. Once it's applied, it is always beneficial to identify the patterns that emerge and move the flows to more deterministic approaches.

So the eventual software factory would be something like this: 

_It is autonomous, with agents automatically taking work and creating solutions, but it **also frequently identifies the more deterministic parts of its own process and replaces them with deterministic flows**._ 

I think that would be a good software factory.