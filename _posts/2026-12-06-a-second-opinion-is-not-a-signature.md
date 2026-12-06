---
layout: post
title: "A Second Opinion Is Not a Signature: AI Code Review and Accountability"
excerpt: "AI agents can produce code faster than engineers can review it, and AI code review looks like the obvious answer. It helps, but finding defects was never the whole purpose of review. What should a person still sign, and could the tests be the place to start?"
summary: "AI can review code. It cannot answer for it."
author: ali
date: '2026-12-06 00:00:00'
category: ['systems','culture','scale']
thumbnail: /assets/img/blog/second-opinion/second-opinion-thumbnail.png
---
In [A Requirement Rather Than a Reality](/systems/culture/scale/2026/10/29/a-requirement-rather-than-a-reality/) I described engineering practices as nets: review, tests, traceability and change control, all hanging from a person who understands the code and answers for it. Vibe coding can leave the nets in place while removing the person they hang from.

I left one question out of that post. What happens when the review net is automated too?

It is no longer hypothetical. At Google I/O this year, Sundar Pichai described Antigravity as becoming "a platform to develop and manage cohorts of autonomous AI agents" [[1]](#ref-1). When one engineer directs several agents, the code one person can cause to exist grows much faster than the code one person can read. A study published this month by researchers at Microsoft makes the strain concrete. In a survey of developers at a large software company, 56% said keeping up with the volume and pace of review had become more difficult, against 22% who said it had become easier, and using AI for review did not correlate with less difficulty keeping up [[2]](#ref-2).

The obvious answer is to let AI review what AI wrote. I want to use the word review more widely than code review, though. Software engineering has long divided verification into static techniques, which examine documents and code without running them, and dynamic techniques, which execute the code, mostly testing [[3]](#ref-3). Code review is one static technique. Testing is the main dynamic one. Both are ways a change earns trust before it ships, and the question of which should come first, and where people should spend their attention, turns out to matter more than whether the reviewer is a person or a model.

This post is my attempt to think through what that answer buys and what it cannot, using what the last few posts have built: [validation topology](/systems/culture/scale/2026/11/05/who-can-say-yes/), [load-bearing decisions](/systems/culture/scale/2026/11/14/the-context-moves/), and [the value side of a decision](/systems/culture/scale/2026/11/22/the-other-side-of-the-ledger/). As before, it is an opinion, not advice.

---

## What review was actually for

Before asking whether AI can do code review, it is worth asking what code review was doing.

The common answer is finding bugs, and developers say so themselves. When Alberto Bacchelli and Christian Bird studied code review at Microsoft, finding defects was the main motivation developers gave. But when they looked at what reviews actually produced, they found fewer defects than expected, and a good deal of something else: knowledge transfer, team awareness and better alternative solutions. They also found that the hardest part of reviewing was simply understanding the change [[4]](#ref-4). Google's study of code review found a similar spread: review as education, as a way of maintaining norms, as gatekeeping, as accident prevention, and as a record of why things changed [[5]](#ref-5).

There is one more job that neither study needed to name, because it was implied. When a second engineer approves a change, they share responsibility for it. They become a second person who understands it and can answer for it later.

![Five jobs code review does and how well AI review covers each: finding defects and enforcing norms well, spreading knowledge indirectly, checking intent weakly, and taking responsibility not at all](/assets/img/blog/second-opinion/review-jobs.svg)

Seen this way, AI review does not replace code review. It replaces some of its jobs, very well, and others not at all. The jobs it does well are the ones developers expected review to do. The jobs it does poorly are the ones review quietly did anyway.

---

## What the evidence says

The research on AI code review is young, but it is no longer anecdotal, and it is more positive than sceptics might expect.

**In industry, the comments are often acted on.** Beko, the appliance manufacturer, deployed an AI review tool based on the open-source Qodo PR-Agent, and researchers from Bilkent University studied three projects covering 4,335 pull requests. Developers marked 73.8% of the tool's comments as resolved, which shows the comments were addressed, though not necessarily that every suggestion was accepted or improved the code. Most survey respondents reported a minor improvement in code quality [[6]](#ref-6). In the Microsoft survey, 78% reported better quality from AI review and 68% faster review [[2]](#ref-2).

**The same studies show the costs.** At Beko, the average time to close a pull request rose from 5 hours 52 minutes to 8 hours 20 minutes, and developers reported faulty reviews, unnecessary corrections and irrelevant comments [[6]](#ref-6). In the Microsoft survey, 46% worried that their own review was insufficient after relying on AI [[2]](#ref-2).

**In open source, reception is mixed.** A 2026 study of 31,073 CodeRabbit review comments that received a developer reply found 36.4% accepted and 56.3% rejected [[7]](#ref-7). A study presented at MSR 2026 compared pull requests whose comments came only from AI review agents with those reviewed only by humans: 45.2% of the first were merged, against 68.4% of the second. Twelve of the thirteen agents studied had an average signal ratio below 60% in the closed pull requests. The authors are careful to say this is a correlation, not proof that AI review caused the difference [[8]](#ref-8).

**And it is improving.** Over 25 months of CodeRabbit data, the share of invalid suggestions fell [[7]](#ref-7).

So far this reads like a familiar story: a useful tool, with noise that is gradually decreasing. The detail that interests me is inside the rejections.

---

## What a reviewer cannot see in the diff

The CodeRabbit study classified why developers rejected comments.

![Reasons developers rejected CodeRabbit comments: false positives 43.3 percent, out of scope 10 percent, redundant 4.7 percent, intended design trade-off 23.7 percent, developer preference 18.3 percent](/assets/img/blog/second-opinion/rejection-reasons.svg)

The larger share, 58% of rejections, were invalid suggestions: mostly false positives, plus comments that were out of scope or redundant. That is the noise, and it is the part that has been falling. The other 42% were not wrong in any general sense. They conflicted with how the project had chosen to work. The largest group, 23.7% of all rejections, challenged an intended design trade-off. And while invalid suggestions fell by about 7.5% over the 25 months, this second category rose by about the same amount [[7]](#ref-7).

I read that as the most important finding in the study, although the authors do not frame it this way and I may be reading too much into it. The part of AI review that is improving is the part better models can improve. The part that is not is the part that depends on knowing why the code is the way it is.

The timeout rule from [One Product, Many Banks](/systems/culture/scale/2026/11/28/one-product-many-banks/) is a good test case. A bank's operations team explained why an ambiguous switch timeout must stay pending rather than fail. An AI reviewer that has only the diff sees a transaction that can stay pending indefinitely, recognises a pattern that is usually a bug, and suggests failing it after thirty seconds. In most codebases that would be a good suggestion. In this one it would release funds that may already have left the account.

![An agreed rule that ambiguous switch timeouts stay pending lives only in a meeting; an AI reviewer sees an indefinitely pending transaction, suggests failing it after 30 seconds, and an agent applies it. If the rule is in the spec and a test, the change fails in CI and a person decides.](/assets/img/blog/second-opinion/intent-gap.svg)

With a human author, that suggestion gets rejected, because the author remembers the meeting. With agents in the loop, there may be no such author. One agent writes, another reviews, and the first applies the review's suggestions, and a deliberate decision can be undone with every step looking reasonable. The Microsoft study found a version of this already: 49% of reviewers said authors could not explain their changes more often than before, and one interviewee put the shift bluntly: "It's more responsibility on the people who are reviewing and zero responsibility on the authors" [[2]](#ref-2).

That is the gap, and a better reviewing model does not close it, because the information is not in the code.

## Start with the tests

Here is the idea I have been circling. In an agent workflow there are four things a person could review: the specification, which says what and why; the plan, which says how; the tests, which say how we will know; and the code, which carries everything those three could not express. The first three are far smaller than the last. A person can usually review a well-scoped specification that will produce two thousand lines far more effectively than they can review the two thousand lines.

Tests are the most useful of the three to approve, because they run. A test says what must happen, close to the language of the business: a timed-out debit stays pending; a retried request never moves money twice. Code says how, with all the incidental detail. If a person approves tests derived from the specification, those tests run on every change, and they are shown to be strong enough to catch a fault, then a good part of what people used to check by reading code has been checked before human code review begins. Not all of it. Passing tests do not show that the specification was right, that the change has no side effects nobody tested for, that it is secure, or that it fits the architecture.

None of this is new. Kent Beck's test-driven development asks for a failing automated test before any new code [[9]](#ref-9), though that is mostly a developer's design loop at the level of units. The closer match is acceptance test-driven development, in which people with customer, development and testing perspectives write acceptance tests together before implementation [[10]](#ref-10), and behaviour-driven development, which Dan North introduced to put those tests in the language of behaviour [[11]](#ref-11). What changes with agents is the role these tests play. They stop being only a way to guide the work and become the main place where a person reviews it.

That is also the order the Microsoft study points to. The adaptation reviewers found most helpful was requiring authors to self-review or run AI review before asking a person, followed by documenting implicit codebase knowledge for AI tools and giving reviewers context on intent and provenance [[2]](#ref-2). Put the cheap, tireless checks first, and spend human attention on what is left.

It only works under three conditions, and each has an established name.

**The tests must come from the specification, not from the code.** This is the old test oracle problem: given an input, how do we tell correct behaviour from incorrect behaviour? Earl Barr and colleagues' survey of it notes that when no automated oracle is adequate, the final source of oracle information remains the human [[12]](#ref-12). AI-generated tests make the problem sharper, because a test generated by reading the code tends to assert what the code does rather than what it should do. A recent study at the University of Luxembourg injected faults into pull requests and had an LLM generate regression tests for them. Between 8% and 17% of the generated tests were fault-enforcing, passing on the faulty code and failing on the correct one, against 2.4% to 4.8% that revealed the fault [[13]](#ref-13). An earlier study found that LLM-based test generators can validate bugs in the suite and reject the tests that would have revealed them [[14]](#ref-14). A test written from the code can lock a bug in. A test written from the specification, before the code or independently of it, is an independent source of evidence, and that is the test a person should approve. Independence reduces the risk rather than removing it: a specification and its tests can share the same misunderstanding, especially when an agent helped write both.

**The tests must be shown to be strong enough.** Coverage says which lines ran, not whether anything checked their effect. Mutation testing measures that directly: it makes small deliberate changes to the code and checks whether any test fails. Google runs it inside code review, on changed lines only, and reports that a covered line can still have no test checking its effect, which a mutant exposes and coverage does not [[15]](#ref-15). A surviving mutant is usually a concrete gap in the tests, shown to the person deciding whether to trust them. Not always: some mutants are equivalent to the original program and no test could catch them, and the same paper describes heuristics that filter such mutants out at the cost of sometimes suppressing useful ones [[15]](#ref-15). Mutants also only find the kinds of fault their operators simulate. So the goal is not zero survivors. It is to investigate the survivors and close the meaningful gaps they reveal, focusing on changed and higher-risk logic, as Google does. Even then, mutation testing is evidence of test strength, not proof that no gaps remain.

**Some things tests cannot see.** Security weaknesses nobody thought to test, maintainability, whether the design will survive the next feature, and whether the change should exist at all. So human code review does not disappear. It moves later, and narrows to what the tests could not express.

![Start with the tests. 1, before the code: a person approves the specification and the tests derived from it. 2, second opinion: agents write the code, and AI review comments on it. 3, automated validation: tests, static checks, architecture rules and invariants. 4, strength of the tests: mutation testing on changed logic: investigate the survivors. Then, for a regenerable change, the behaviour and tests are approved upstream and the release follows normal controls; for a load-bearing change, a person also reviews and approves the code. Tests from the specification, not from the code; a test written from the code can lock a bug in.](/assets/img/blog/second-opinion/review-pipeline.svg)

Put together, the sequence I would try looks like this. A person approves the specification and the tests derived from it. Agents write the code, and AI review gives a second opinion. The tests run, including integration tests, architecture rules and the invariants from [One Product, Many Banks](/systems/culture/scale/2026/11/28/one-product-many-banks/), and mutation testing probes their strength by making small changes to the implementation and checking whether the tests notice. For a change already established as contained and regenerable, a person has approved the intended behaviour and its acceptance criteria, and the automated checks provide the evidence for accepting the implementation. The release itself still goes through the team's normal approval controls. For a load-bearing change, a person also reads the code and approves it, looking for what the tests could not say.

For contained changes, that moves human review upstream, to the specification and the acceptance tests, with automated evidence standing in for a line-by-line reading of the implementation. It does not make approving the tests the same as approving the change, and it does not replace the authority to release it. For load-bearing changes, a person still approves the implementation itself.

---

## Knowing is not deciding

[Who Can Say Yes](/systems/culture/scale/2026/11/05/who-can-say-yes/) described validation topology through a few properties: who knows, who has the authority to decide, how close they are to the work, how available they are, and whether every kind of decision has someone who can confirm it. It made one distinction that matters here: knowing is not the same as deciding.

An AI reviewer is an unusual validator. It knows a great deal about code in general, it is always available, it is as close to the work as anything can be, and it covers every change. On general knowledge of code, availability, closeness and coverage, it is hard for a person to compete. But knowing code in general is not knowing this system: it does not know why the timeout rule exists unless someone wrote that down where it can see it. And on authority it has nothing. It cannot decide that a trade-off is acceptable, it cannot agree a rule with a bank, and it cannot answer for a change afterwards.

![Knowing is not deciding: four reviewers through validation topology. AI reviewer: knows code in general, not local intent; authority to decide, none; close to the work, in the pull request; available, always; covers every change. Peer engineer: knows the code and some history; authority, shares responsibility; close, on the team; available, limited by load; covers what they have time for. Decision owner: knows why the rule exists; authority, can say yes; close, varies; available, scarce; covers their own decisions. Deterministic check: knows only what was written as a rule; authority, enforces but cannot decide; close, in CI; available, always; covers the rules it encodes. AI review has general knowledge, availability and coverage; it lacks local context and authority.](/assets/img/blog/second-opinion/reviewer-topology.svg)

That is why adding AI review changes the topology rather than simply adding capacity. It fills general knowledge, availability and coverage so well that the gaps in local context and authority become easy to miss. A team can have more review than ever, and fewer people who can say yes.

---

## When the writer and the reviewer are alike

There is a second concern, which I hold more loosely, because the evidence is indirect and points in more than one direction.

Review works partly because the reviewer is different from the author. When one AI model reviews the work of another, or of itself, that difference is not guaranteed. Researchers have found that LLMs used as evaluators can recognise their own outputs and tend to rate them more favourably [[16]](#ref-16). That study was about evaluating text, not code.

The first large look at this in code is less alarming than that might suggest. A study of 2.8 million agent-authored pull requests found that about 9% received at least one AI review, and most of those were reviewed by the same product that wrote them; for Copilot, 95.7% [[17]](#ref-17). But same-product reviews did not comment less. For several tools they commented more, and the authors are explicit that the differences should not be read causally [[17]](#ref-17).

So I would not claim that same-model review waves code through. My concern is narrower: a reviewer drawn from the same model, prompted with the same context, may be more likely to share the author's premise. It will catch slips. It may be less likely to ask whether the change should exist at all. A different model is not automatically independent either: given the same incomplete requirements, it will miss the same context. Where independence matters, I would rather get it from different evidence, a different method or different authority: a person who knows the intent, or a deterministic check that does not reason.

---

## The net that looks stronger and gets weaker

The third concern is about people, and it is the best documented.

Raja Parasuraman and Dietrich Manzey reviewed decades of research on people working alongside automated aids. They describe two related failures. *Complacency* is monitoring an automated system less closely when other tasks compete for attention. *Automation bias* is over-reliance on an imperfect aid: missing problems it did not flag, and acting on its incorrect recommendations. Both occur in experts as well as novices, and neither is reliably prevented by training or instructions [[18]](#ref-18).

Code review is close to a textbook setting for both. A reviewer with ten pull requests waiting sees that the AI has commented, the comments have been addressed and the checks are green. The rational response is to look less carefully. Forty-six per cent of the Microsoft respondents named exactly this worry, and one interviewee described the pressure: people in a rush "want an approval, they don't want a review" [[2]](#ref-2).

Lisanne Bainbridge saw the longer-term version of this in 1983. In *Ironies of Automation* she noted that skills deteriorate when they are not used, so an operator who has spent years monitoring an automated process may be inexperienced when the moment comes to take over [[19]](#ref-19). A team that lets AI do the first and second reading for long enough may find that its people review less well on the day a load-bearing change needs them.

So the risk is not only that AI review misses things. It is that adding AI review can make the human review around it weaker, while every dashboard says review coverage has gone up.

---

## Adopting AI review is a load-bearing decision

This is the part I did not see when I first drafted this post. Turning on AI review looks like a tool choice, cheap to try and cheap to remove. Run it through the six questions from [The Context Moves](/systems/culture/scale/2026/11/14/the-context-moves/) and it looks different.

![Adopting AI review, through the six questions. How much rests on it. Spread: every pull request, on every team. Reach: audit evidence, release approvals and compliance claims. Outside dependents: assessors and bank clients who rely on the review record. Reversal path: the tool switches off in a day; habits, staffing and skills do not. How far the context has moved. Validator distance: the reviewer cannot see the intent the author used to hold. Accumulation: every change merged on its strength, at agent speed. My answers, not a score. The tool is regenerable; what builds up around it is load-bearing.](/assets/img/blog/second-opinion/adoption-weight.svg)

The tool itself is easy to switch off. What builds up around it is not: review habits, staffing assumptions, the skills that stop being practised, and every change merged on the strength of it. That is a reversal path that runs through people, which is the slowest kind to reverse.

The value side deserves the same discipline as any feature. What is AI review expected to deliver: fewer escaped defects, faster merges, less senior time spent on routine review? The evidence above shows each can go either way; at Beko, time to merge went up. So I would treat adoption the way [The Other Side of the Ledger](/systems/culture/scale/2026/11/22/the-other-side-of-the-ledger/) suggests treating any decision: write down the expected outcome and the conditions it depends on, set a review date and an owner, and compare what actually happened.

---

## In fintech, the standard draws the line

In card payments, this distinction is already written into the rules.

PCI DSS v4.0.1 requires bespoke and custom software to be reviewed before release, to find and correct coding vulnerabilities, and allows those reviews to be manual, automated, or both [[20]](#ref-20). On that point the standard is comfortable with tools.

Where review is manual, Requirement 6.2.3.1 adds conditions. The changes must be reviewed by individuals other than the author who are knowledgeable about code-review techniques and secure coding practices, and reviewed and approved by management before release. Its customised approach explains what counts as management: an individual formally granted accountability for release control who is neither the author nor the reviewer [[21]](#ref-21).

I do not want to stretch what the standard says. It does not say AI review is insufficient, and it does not address AI at all. What interests me is its shape. It accepts that a tool can do the checking. Its language about independence, knowledge and approval is written around people, and the approver is defined by accountability, not by expertise. Checking and answering for the result are treated as different things. It also means that in card payments, strong tests do not remove the requirement to review custom code for vulnerabilities; they change what that review needs to look for.

---

## A second opinion, or a signature

A second opinion is valuable. It catches things the author missed, it is consistent, and it never gets tired. AI review is becoming a good second opinion, and I would use it on every change.

A signature is something else. It means a named person has understood the change well enough to answer for it, including the parts that are not in the diff: why the rule exists, who agreed it, and what breaks if it changes. No reviewing model can give that, however good it becomes, because answering for a change is not a property of the review. It is a property of the person.

So the practical question is not "human or AI review?" It is which changes can be approved upstream, at the specification and the tests, and which need a person to approve the code as well. The split I find most useful is the one this series started with in [The Hollow Sprint](/systems/culture/scale/2026/10/09/the-hollow-sprint/): regenerable changes, whose reversal is contained, and load-bearing ones, whose reversal cascades.

The split depends on what a change touches and what depends on it, not on what kind of file it is. A report is usually regenerable, until it feeds a credit decision or a regulatory return. An internal tool is usually regenerable, until it can read customer data. A test helper looks harmless, but a change to it can quietly weaken every test that uses it. That is what the six questions are for: spread, reach, outside dependents and reversal path describe the change in its context, not its type.

![A second opinion, or a signature? An agent-written change, with the required automated checks passing and surviving mutants investigated. Does it touch a load-bearing decision? Judge by what it touches and what depends on it, using the six questions. No: approved upstream. Contained reach, cheap reversal. AI review as a second opinion; specification and tests approved by a person; release through normal controls. Contained changes. Yes: code approved too. Wide reach or cascading reversal. Everything on the left, plus a reviewer who reads and understands the code, and a named approver who can answer for it. Load-bearing changes. A report that feeds a credit decision, or a test helper every test uses, belongs on the right.](/assets/img/blog/second-opinion/review-routing.svg)

This turns reviewer capacity into a planning constraint. If a team's agents can produce twenty load-bearing changes a week and the team has the people to properly review five, the backlog of unconfirmed decisions grows by fifteen a week, however green the dashboards are. That is the same problem as the hollow sprint, one level down: the rate of production is no longer the limit; the rate of confirmation is.

---

## Objections worth taking seriously

**Human reviewers miss things too.** They do, and the Microsoft research from 2013 suggests reviews were never as good at finding defects as people believed [[4]](#ref-4). My point is not that AI review is worse at finding bugs. On some kinds it is probably better. It is that review did more than find bugs, and those other jobs do not transfer.

**The models will improve.** They are improving, and invalid suggestions are falling [[7]](#ref-7). But the category that grew over the same period was the one about intent. If that holds, better models make AI review a better second opinion without bringing it closer to a signature. I may be wrong; it is one study, of one tool, in open-source projects.

**A small team cannot afford human review of everything.** Agreed, which is why the routing matters. Spending human attention evenly across all changes is how teams end up skimming everything. Concentrating it on load-bearing changes is how a small team can review the few that matter properly.

**Tests can be wrong too.** They can, and AI-generated ones in particular can enshrine a bug. That is why the tests a person approves should come from the specification, and why mutation testing belongs in the pipeline. A test protects a rule; it does not establish that the rule was right.

**Spec review just moves the problem.** Partly. Someone still has to read the specification, and a specification can be wrong. Nor is a specification always easy to review: it can be long, ambiguous, or spread across several requirements, and in banking a short rule can have consequences across several systems. The narrower claim is that a well-scoped specification makes the intended behaviour more accessible to the people who can confirm it.

---

## What this does not show

The evidence here is early, and the sequence I describe for starting with tests is a proposal assembled from established practice, not something I have measured. The studies cover particular tools, particular companies and mostly open-source projects, and several are preprints. The Microsoft study is a single company and reports what people found helpful rather than what was measured to work. The concern about same-model review rests on indirect evidence. And the PCI discussion is about the shape of one standard, not a legal reading of how assessors treat AI review.

---

## Where I have landed, for now

I would use AI review as a first reader on every code change, provided its comments are validated like any other input and it does not become a substitute for human understanding. I would start with the specification and the tests rather than the code, and keep a person reading the code wherever a change is load-bearing. I would treat adopting AI review as a load-bearing decision in its own right. And I would watch the human review around the AI review more closely, not less, because the evidence on automation says that is where the net quietly thins.

AI can increasingly tell us what is wrong with a change. It cannot tell us what the change was supposed to preserve, and it cannot answer for the result. Those were always the parts of review that mattered most in systems where failure is expensive.

---

## Sources

<a id="ref-1"></a>[1] Sundar Pichai, "I/O 2026: Welcome to the agentic Gemini era," edited transcript of the Google I/O 2026 keynote, Google blog (19 May 2026). [blog.google](https://blog.google/innovation-and-ai/sundar-pichai-io-2026/)

<a id="ref-2"></a>[2] Kaia Newman, Christian Bird, Jenna Butler and Emerson Murphy-Hill, "Level Up! AI-Driven Challenges and Adaptations to Code Review Practices," arXiv:2611.18939 (November 2026). [arxiv.org](https://arxiv.org/abs/2611.18939)

<a id="ref-3"></a>[3] IEEE Computer Society, *Guide to the Software Engineering Body of Knowledge* (2004 version), chapter 11, "Software Quality," section 2.3, static and dynamic techniques. [uhcl.edu](https://sceweb.uhcl.edu/helm/SWEBOK_IEEE/data/swebok_chapter_11.pdf)

<a id="ref-4"></a>[4] Alberto Bacchelli and Christian Bird, "Expectations, Outcomes, and Challenges of Modern Code Review," *Proceedings of the International Conference on Software Engineering* (ICSE 2013). [microsoft.com](https://www.microsoft.com/en-us/research/publication/expectations-outcomes-and-challenges-of-modern-code-review/)

<a id="ref-5"></a>[5] Caitlin Sadowski, Emma Söderberg, Luke Church, Michal Sipko and Alberto Bacchelli, "Modern Code Review: A Case Study at Google," *ICSE Software Engineering in Practice* (2018). [research.google](https://research.google/pubs/modern-code-review-a-case-study-at-google/)

<a id="ref-6"></a>[6] Umut Cihan, Vahid Haratian, Arda İçöz, Mert Kaan Gül, Ömercan Devran, Emircan Furkan Bayendur, Baykal Mehmet Uçar and Eray Tüzün, "Automated Code Review In Practice," *ICSE Software Engineering in Practice* (2025); arXiv:2412.18531. [arxiv.org](https://arxiv.org/abs/2412.18531)

<a id="ref-7"></a>[7] Hong Yi Lin, Mingzhao Liang, Kla Tantithamthavorn and Patanamon Thongtanunam, "Is Agentic Code Review Helpful? Mining Developers' Feedback to CodeRabbit Reviews in the Wild," arXiv:2607.03316 (July 2026). [arxiv.org](https://arxiv.org/abs/2607.03316)

<a id="ref-8"></a>[8] Kowshik Chowdhury, Dipayan Banik, K M Ferdous and Shazibul Islam Shamim, "From Industry Claims to Empirical Reality: An Empirical Study of Code Review Agents in Pull Requests," *MSR 2026*. [arxiv.org](https://arxiv.org/abs/2604.03196)

<a id="ref-9"></a>[9] Kent Beck, *Test-Driven Development: By Example* (Addison-Wesley, 2002); see also Martin Fowler, "Test Driven Development," bliki. [martinfowler.com](https://martinfowler.com/bliki/TestDrivenDevelopment.html)

<a id="ref-10"></a>[10] Agile Alliance, "Acceptance Test Driven Development (ATDD)," Agile Glossary. [agilealliance.org](https://agilealliance.org/glossary/atdd/)

<a id="ref-11"></a>[11] Dan North, "Introducing BDD," *Better Software* (2006). [dannorth.net](https://dannorth.net/introducing-bdd/)

<a id="ref-12"></a>[12] Earl T. Barr, Mark Harman, Phil McMinn, Muzammil Shahbaz and Shin Yoo, "The Oracle Problem in Software Testing: A Survey," *IEEE Transactions on Software Engineering* 41, no. 5 (2015): 507–525. [doi.org](https://doi.org/10.1109/TSE.2014.2372785)

<a id="ref-13"></a>[13] Mohammadali Charoosaei, Cedric Richter and Mike Papadakis, "On the Risks of using LLM-Generated Tests for Regression Testing," arXiv:2610.11835 (October 2026). [arxiv.org](https://arxiv.org/abs/2610.11835)

<a id="ref-14"></a>[14] Noble Saji Mathews and Meiyappan Nagappan, "Design choices made by LLM-based test generators prevent them from finding bugs," arXiv:2412.14137 (December 2024). [arxiv.org](https://arxiv.org/abs/2412.14137)

<a id="ref-15"></a>[15] Goran Petrović, Marko Ivanković, Gordon Fraser and René Just, "Practical Mutation Testing at Scale: A View from Google," arXiv:2102.11378; see also Goran Petrović and Marko Ivanković, "State of Mutation Testing at Google," *ICSE Software Engineering in Practice* (2018). [arxiv.org](https://arxiv.org/abs/2102.11378)

<a id="ref-16"></a>[16] Arjun Panickssery, Samuel R. Bowman and Shi Feng, "LLM Evaluators Recognize and Favor Their Own Generations," *NeurIPS 2024*. [arxiv.org](https://arxiv.org/abs/2404.13076)

<a id="ref-17"></a>[17] Niruthiha Selvanayagam and Taher A. Ghaleb, "AI-to-AI Code Reviews of GitHub Pull Requests," *ESEM 2026*; arXiv:2608.21311. [arxiv.org](https://arxiv.org/abs/2608.21311)

<a id="ref-18"></a>[18] Raja Parasuraman and Dietrich H. Manzey, "Complacency and Bias in Human Use of Automation: An Attentional Integration," *Human Factors* 52, no. 3 (2010): 381–410. [doi.org](https://doi.org/10.1177/0018720810376055)

<a id="ref-19"></a>[19] Lisanne Bainbridge, "Ironies of Automation," *Automatica* 19, no. 6 (1983): 775–779. [doi.org](https://doi.org/10.1016/0005-1098%2883%2990046-8)

<a id="ref-20"></a>[20] PCI Security Standards Council, *PCI DSS v4.0.1*, Requirement 6.2.3 and its guidance (June 2024). [pcisecuritystandards.org](https://www.pcisecuritystandards.org/document_library/)

<a id="ref-21"></a>[21] PCI Security Standards Council, *PCI DSS v4.0.1*, Requirement 6.2.3.1, defined approach and customized approach objective (June 2024). [pcisecuritystandards.org](https://www.pcisecuritystandards.org/document_library/)
