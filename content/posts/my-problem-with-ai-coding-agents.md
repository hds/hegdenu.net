+++
title = "my problem with ai coding agents"
slug = "my-problem-with-ai-coding-agents"
author = "hds"
date = "2026-12-31"
+++

I have a problem with the use of AI coding agents in open source.

Really, there are many problems with the use of AI coding agents in open source. I’m not going to all of them. I’m just going to talk about my problem.

I’ve found myself as the primary maintainer of the tracing crates. Eliza and David have not had much time for maintenance for a while now, and I have more time. I had more time, I’ve been a pretty absent maintainer myself for the last couple of years.

This has been for personal reasons, but the rise of AI coding agents in the last couple of years hasn’t helped. Which is what this is all about.

There were always 2 kinds of open source contributors. Those who wanted something changed, and those who wanted something else.

The first group is the original selling point of open source software. You can change the software yourself! You can contribute those changes, then everyone benefits! 

The second group is hoping to benefit from contributing in some other way. Learning from seasoned practitioners, building a curriculum, or perhaps just the joy of working on a project that is used by many people.

Contributions (be they issues or PRs) from the first group are usually focused. And you know that they benefit at least one person. Your feedback as a maintainer is on whether the change fits within the scope of the project and whether the implementation is acceptable.

Contributions from the second group can be more varied. Maybe it’s fixing an issue raised by someone else, maybe refactoring some huge part of the code base for aesthetic reasons. A maintainer’s feedback could be a decision on compatibility, on feasibility, or simply instructive, here’s a better way to do this thing.

As a contributor, I came in from the second group, and I learned so much about Rust from so many generous maintainers for which I’m very grateful. I’ve also been in the first group making one-off contributions to projects that I use myself.

But now there is a third group of contributors, and they’re not people at all, although they’re often masquerading as the second group. These are contributions from AI coding agents, usually coming from someone’s personal GitHub account.

These difference is that, as far as I can tell, an AI coding agent isn’t fixing things that are necessary to its operation or greater goal (so not group 1), but neither is the agent attempting to gain something out of the contribution (not group 2 either), although I imagine that something, somewhere is slurping up these interactions for training material.

The operator of the AI coding agents may be looking for prestige or recognition for their GitHub activity, but on such a large scale that any individual contribution is unimportant.

One specific case illustrates this situation really well, and there are many more where it came from.

One morning I received half a dozen PRs from the same GitHub account in the space just 6 minutes. This already looks like something coming from an AI coding agent

I was curious, so I went and checked the author’s profile. There it listed an impressive number of languages and technologies in which the author claimed proficiency. And Rust was nowhere to be seen. But this person did have lots and lots of PRs opened against all sort of repositories, tracing was just one of them.

This was when I realised what is different - and what bothers me - about these PRs. There appears to be no interest from the listed human author in either fixing something they need or learning anything about the project.

In fact, I suspect that the human didn’t even pick tracing as a project to contribute to, they simply directed an AI coding agent to contribute to open source projects and let it go. Similarly, they don’t care whether or not the PR gets merged. Sure, they want some PRs to get merged, but the AI coding agent opens so many PRs that it becomes more of a numbers game than interest in merging anything in particular.

PRs as cattle, not pets.

Of course, the work is still there for the maintainers. PRs are very much pets for us.

A quick side note, I’m not fully delegating reviewing PRs to AI coding agent. If this is the only solution that you can come up with, then I’m afraid you don’t understand the problem. You probably don’t get the importance of understanding the code and code quality in underlying infrastructure either. But I’m not arguing about that today.

The changes aren’t all bad, which actually makes things more difficult. Often they are fixing real problems. Possibly some old (or not so old) issue reported by a real user, or they could be correcting documentation or correcting the implementation in some edge case. They’re usually fairly small changes too.

But my experience has been that the changes just can’t be trusted to be doing the right thing. The PRs often turn out to be a partial fix claiming to be a full fix, or align implementation and documentation in the wrong direction.

These are mistakes made by new contributors too. But when dealing with a human, a maintainer can expect a degree of learning from making these mistakes and being corrected. That just doesn’t happen with submissions authored by AI coding agents. At least not on a timescale that makes any difference.

I’m getting dozens of these contributions a week, which is clearly exasperating the issue. But it’s the quality, not the quantity which is the real problem.

AI coding agents - the third group of contributors - don’t learn from experience, don’t have a personal interest in fixes or improvements, and they don’t really care if their PRs get merged.
