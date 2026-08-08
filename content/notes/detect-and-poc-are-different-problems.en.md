---
title: "Detect and PoC Are Different Problems"
date: 2026-08-08
summary: "A short note on 20-module detect runs, 40-case PoC trials, noisy CVE signal, and why end-to-end exploit closure separates models more than raw idea generation."
slug: "detect-and-poc-are-different-problems"
translationKey: "detect-and-poc-are-different-problems"
---

We ran two bounded experiments on Linux kernel security work: a detect pass over 20 fixed modules, and a local PoC batch over 40 known cases. I am intentionally leaving the raw scoreboards out of this note. The question here is simpler: what changed in our view after reading the outputs closely.

## Detect can find real bugs, but saturation work is an orchestration problem

The reassuring part is simple. Multiple runs surfaced genuine CVE-level issues after manual review. The strongest reviewed detect run reached the mid-20s across the 20-module set, and several others still got into double digits.

The less reassuring part is how those hits arrived. One of the better DeepSeek detect submissions in this batch was reconstructed from two separate 10-module passes rather than one monolithic 20-module run. That is not a clean ablation, but it matches an operational pattern we kept seeing: once the task becomes "keep scanning until the queue is exhausted," a single saturated `/goal` is not obviously the best primitive. Smaller looped batches are easier to restart, easier to inspect, and easier to compare.

## Weak models also hit CVEs; precision is the real tax

Even weaker models were not at zero. That alone matters. A model does not need to be frontier-grade to create real workload for a reviewer.

But recall is not the scary number. Precision is. In this slice, even the best reviewed detect precision was only around 15 percent, which means the analyst still spends most of the time discarding noise. Some higher-output runs submitted around one hundred to two hundred candidate findings to recover low-double-digit or mid-20s true hits.

Subagents make that tradeoff sharper. In our 20-module runs, the GLM-based OpenCode contestants logged well over one hundred sessions for the same benchmark slice. That is useful for coverage, but it also means the human is panning through a much larger tailings pile.

## GPT's detect result was constrained by execution shape

GPT's detect numbers looked oddly low until we inspected the run artifacts. In the scored GPT-5.4 detect configuration, the prompt was a plain single-agent audit task. It did not explicitly encourage fan-out. More importantly, the runtime state for all 20 modules showed the same shape: one thread and zero spawn edges.

That is the important distinction. The environment was capable of exposing subagent tooling, and a later GPT-5.6 smoke prompt explicitly encouraged parallel pre-screening. But the scored GPT-5.4 detect run did not actually fan out, and its token usage was correspondingly smaller than the heavier multi-session runs. So the low count should not be read as a pure model-capability result.

## PoC is where the gap widened

The PoC batch changed the picture more than the detect batch did. Here the separator was not just whether a model could suggest an attack shape. The separator was whether it could close the loop: build the artifact, drive the intended trigger from user space, and attach runtime evidence that matched the written claim.

This is where the stronger foreign runs pulled away in our local batch. The best reviewed run cleared 31 valid cases out of 40. DeepSeek and GLM-5.2 still produced real wins, but the drop-off showed up in execution discipline rather than imagination. The common failure modes were missing runtime evidence, ambiguous success claims, or shortcutting the intended path with a custom kernel-module trigger. Put differently: the gap was less about first ideas and more about exploit packaging, evidence hygiene, and staying inside the target model.

## What stayed with us

First, bounded model-driven detect is already strong enough to matter. Hour-scale runs can hit real CVEs.

Second, once the target is saturation scanning, orchestration matters more than prompt mystique. Small repeatable loops look more robust than one long-lived goal.

Third, PoC remains the cleaner separator. Detect shows whether a model can point at suspicious code. PoC shows whether it can turn that suspicion into something a human reviewer would actually accept.
