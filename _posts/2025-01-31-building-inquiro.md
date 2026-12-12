---
layout: post
title: "Building Inquiro: When Code Becomes Cheap"
date: 2025-01-31
---

Kailash Nadh recently wrote that large language models (LLMs) have reversed an old saying among programmers. The old saying was "Talk is cheap, show me the code", and Nadh's version is "Code is cheap, show me the talk."

I agree with him, and my own project is an example. I built [Inquiro](https://inquiro.dev), a statistical analysis platform for researchers, in weeks instead of months. I didn't cut corners to do it. Writing code now costs very little, and I already had what Nadh calls "the talk", which is a clear description of what to build.

## How the bottleneck moved from typing to thinking

For decades, typing was the slowest part of building software. A developer could imagine features faster than they could implement them. Ideas cost little, and execution cost a lot.

AI coding tools have removed the typing bottleneck. People used to say "Programming is 90% thinking and 10% typing", and the saying is now literally true. The scarce resource is the thinking, which means the ability to say what you want and to design a system that provides it. Once the thinking is done, the AI can write most of the code.

Inquiro required design sense, statistical knowledge, and judgment about architecture. It needed someone who understood what researchers need, e.g., why standard errors matter and how assumption checks should appear in a UI. AI handled most of the implementation.

## What I did and what the AI did

I didn't write the code for Inquiro myself. I described what I wanted, and the AI wrote it.

First, I described a clean interface that looks rigorous to a researcher. Second, I described a pipeline that generates reproducible Python code with proper diagnostics. Third, I asked for automatic checks for heteroskedasticity, influential observations, and pre-trends. Heteroskedasticity means that the size of the errors changes across the data. A pre-trend is a difference in how the groups were changing before the treatment started. I wanted results that researchers can trust and cite.

The AI worked as a collaborator that didn't get tired. For well-defined problems, e.g., parsing outputs and formatting tables, it generated working code faster than I could type. For ambiguous problems, I still had to do the thinking myself. For example, I had to decide how the interface should respond when a statistical assumption fails, and then the AI implemented my answer.

Marc Andreessen has a name for a person who works in the way I described, which is the superpowered individual. He says, "The really great people are becoming spectacularly great. If you're very good at it and you can really harness AI, you can become not just great, but spectacularly productive."

{% include sidenote.html sketch="three-bars" text="The gain shrinks as the task needs more thinking." %}

My experience matched his description. I estimate that I worked 3 to 5 times faster overall, but the gain depended on the task. Boilerplate code went about 10 times faster, and complex statistical logic went about 2 times faster. Novel UX decisions took the same time as before, although I had more options to consider.

## Why being competent in several fields helped

Andreessen also describes what he calls a "Mexican standoff" between product managers, engineers, and designers. Each group now believes it can do the jobs of the other two, and each group is correct.

He also says, "The additive effect of being good at two things is more than double. The additive effect of being good at three things is more than triple. You become a super relevant specialist in the combination of the domains."

Building Inquiro required product sense, engineering judgment, statistical knowledge, and design intuition. I used product sense to know what researchers need, and engineering judgment to design the system. I used statistical knowledge to keep the methods rigorous, and design intuition to make the product usable.

I'm not world-class at any one of the four skills, but I'm competent at all of them. AI made me faster at each one, so I could build a product that would previously have needed a team.

## Nadh's warning about foundational skills

Nadh is concerned that younger developers may never build foundational skills, and that they may depend on tools they don't understand. I agree that the risk exists, but I would describe it differently.

A person who builds with AI needs more understanding than before. For example, you can't evaluate AI output unless you know what good output looks like. You also can't direct the implementation or debug the generated code unless you understand the system you're building.

The builders who do well will be the ones who think most clearly, and typing speed will count for little. They can state a problem precisely, and they know enough about several fields to notice when the AI is wrong.

{% include sidenote.html text="The whole post in one sentence." %}

<span class="mark">Code is cheap, and judgment is not.</span>

## What I learned from building Inquiro

Inquiro includes methodological best practices from J-PAL, DIME, and other research institutions. For example, it applies cluster-robust standard errors, and it checks for pre-trends and influential observations. I didn't hardcode the practices as rules. I described what rigorous analysis looks like, and the AI implemented my description.

I supplied the vision, the requirements, and the quality bar, and the AI supplied the code.

AI didn't do all of the work. AI made the work cheap enough that one person who thinks clearly can build what used to need several people.

## Sources

- Kailash Nadh, [Code is Cheap](https://nadh.in/blog/code-is-cheap/)
- Marc Andreessen on Lenny's Podcast, [The AI Future](https://www.youtube.com/watch?v=87Pm0SGTtN8)
