---
layout: post
title: "The Rules Have to Live Somewhere: Governing People and Agents Across Tools"
excerpt: "Who may see this customer, who may approve this change, whose approval does not count. In most teams those answers are scattered across the admin pages of different tools and a few people's memories, and nobody, person or agent, can be expected to reconstruct them from there."
summary: "Rules nobody can read cannot govern people or agents."
author: ali
date: '2026-12-19 00:00:00'
category: ['systems','culture','scale']
thumbnail: /assets/img/blog/matrixlab/rules-live-somewhere-thumbnail.png
---

In [A Second Opinion Is Not a Signature](/systems/culture/scale/2026/12/06/a-second-opinion-is-not-a-signature/) I argued that an AI reviewer can help, but that a person still has to sign. A fair reply to that post is: sign *where*? Which setting stops an agent's approval from counting? Who decided it, and how would anyone know if it quietly changed?

In most teams I have worked with, the honest answer is a setting on an admin page that somebody chose a few years ago, plus an understanding that everybody has absorbed. That arrangement works surprisingly well while everyone writing code is a person who has absorbed the understanding. It works much less well once some of the authors are agents, which have absorbed nothing and will do whatever the tools allow.

I have been building something to find out what it takes to put those rules somewhere explicit. It is called MatrixLab, and it is a public repository under the MIT licence, with one exception: a single file that follows Zammad's own Compose files is provided, as they are, under the GNU AGPL v3 [[1]](#ref-1). It is a working project rather than a finished one: it is in use, and it changes as it is used. So this post is about its design and the reasoning behind it, not its status at any particular moment; the repository's README is where the current state is kept.

## Where the rules live now

A small product company that builds software for several customers needs, at a minimum, somewhere to keep code, somewhere to keep documents, somewhere to talk, somewhere to plan and somewhere to take customer tickets. Each of those tools has its own model of users, groups and permissions, and each of them is configured, usually by hand, by whoever happened to be the administrator at the time.

The organisational decisions that matter most end up typed into each of them separately. Who may see a particular customer's code. Who may merge. Who answers that customer's tickets. Who is told when a release ships. None of these is a technical decision, but each of them is implemented as a technical setting, in a different admin page for each tool, by different people, at different times.

![Two panels. Left, "Where the rules usually live": the settings of each tool in use, each set by a different person at a different time, plus a wiki page and someone's memory; answering "who can see customer bank-b?" means signing in to every tool and asking two people. Right, "Where MatrixLab puts them": one platform file, read by one structure tool per application, each configuring its own application, followed by a simulation that signs in as each invented person.](/assets/img/blog/matrixlab/where-the-rules-live.svg)

Melvin Conway's observation from 1968 was that a system's structure ends up mirroring the communication structure of the organisation that designs it [[2]](#ref-2). Tool configurations follow the same pattern, but by accumulation rather than design. A channel gets a member added because someone asked. A folder gets shared because it was quicker than asking who should own it. After two years nobody can answer "who can see this customer?" without signing in to every tool, and the answer they assemble is already slightly out of date. An agent given access to all of them could read each setting, but it could not be expected to reconstruct the intent behind them, any more than a new employee could.

None of this is a new observation about infrastructure. The case for infrastructure as code, which Kief Morris has made over three editions of his book, is that environments should be defined in code, versioned and reproducible, rather than assembled by hand and remembered [[3]](#ref-3). What I found less common is the same discipline applied one level up: not to the servers, but to the organisation that lives inside the tools running on them.

## Why agents change the question

The OWASP list of risks for applications built on large language models calls one of them *excessive agency*, and traces it to three root causes: excessive functionality, excessive permissions and excessive autonomy [[4]](#ref-4). Among its recommendations is one that I think is easy to read past: enforce authorisation in the downstream systems, rather than relying on the model to decide whether an action is allowed [[4]](#ref-4).

Taken seriously, that recommendation moves the question away from the agent and onto the tools it touches. The guardrail for an AI coding agent is not mainly in its prompt. It is in whether, for example, GitLab lets its account merge, whether its approval counts, which repositories it can see and which customer's documents it can open. Those are the same settings you already need for people. NIST SP 800-53 includes separation of duties as control AC-5 [[5]](#ref-5), and one familiar application of it, that the person who makes a change cannot approve it, long predates any AI.

So the claim I want to make is a slightly unfashionable one. To begin with, you may not need a separate governance layer for AI at all. You need the governance you already claim to have to be *enforceable* and *checkable*, which means declared somewhere other than a scattering of admin pages. Once it is, an agent becomes one more kind of account with one difference that can be stated in a single line: its approval does not count.

I should be careful about how far this goes. Agents fail in ways people mostly do not: they can be steered by text they read, and they act faster than anyone can watch. Access rules are necessary for that, not sufficient. But in my experience the access rules are where most teams are weakest, and they are the part an organisation can fix with tools it already has.

There is a second motivation, and for me it matters as much as the first. In most organisations I have seen, departments work in their own tools and the mistakes happen at the hand-overs: a ticket that never reaches the developers, a release that support hears about from the customer, a decision recorded in a chat nobody else can search. If the same file that decides who may see what also decides how work moves between the tools, the boundaries and the hand-overs can be designed together, rather than one being designed and the other left to habit. What I am after, in the end, is knowledge kept at the level of the organisation that people and agents can both use, so that both can spend their attention on real problems rather than on petty ones.

## The other half: code with a reason to exist

Governance is half of what MatrixLab is for. The other half, and the larger part of day-to-day engineering work, is the software itself: why it is built, how it is built, and how it stays understandable. The intent is that no piece of implementation exists without a reason that can be followed back: a specification, a bug, a customer ticket. Part of that is enforced by the pipeline: a merge request has to name the work item it serves, and a change to an architecture decision record needs an architect's approval.

The direction beyond that is a cycle. Specifications written for AI rather than for people, together with architecture as code, decision records and the rules the system must not break, are the source of truth. People with the authority to do so, such as architects and product owners, add new specifications, have them reconciled against the existing ones, and decide the conflicts. AI implements from that source, and the pipeline verifies the result. AI then writes a human-readable explanation of what was actually built, published to the documentation tool, currently Nextcloud, for developers, architects and support staff to read. That explanation is not authoritative. The next cycle starts from the specifications, never from the explanation.

There is an intellectual debt here that I want to acknowledge. In 1984 Donald Knuth argued that programs should be written to explain to people what we want the computer to do, not only to instruct the machine [[6]](#ref-6). MatrixLab does not implement his literate programming: there is no single source from which both the program and its explanation are extracted. But his insistence that explaining software to people is an integral part of programming, not an afterthought, runs through this design. Keeping the specification, the implementation and the explanation of the implementation as separate things also has a consequence of its own: when they disagree, the disagreement is visible. It is the same separation between what was declared, what was applied and what is observed that MatrixLab applies to the organisation's rules, described below, applied this time to the code.

## What MatrixLab is

MatrixLab has two layers. They complement each other, but neither depends on the other.

![The MatrixLab map. Layer 2, the engineering platform: a platform file of teams, products and customers is read by one structure tool per application, configuring GitLab (code, policy, releases), Nextcloud (documents), Mattermost (chat), OpenProject (planning) and Zammad (support desk); purple arrows show links that carry events from GitLab to Nextcloud, Mattermost and OpenProject, and from Zammad to Mattermost and OpenProject. Layer 1, the environment: a topology and catalogue feed a renderer that validates them and generates input for the Ansible roles, which install the tools on a lab machine or on cloud machines provisioned by OpenTofu stacks. Layer 1 can host layer 2, but layer 2 also works on any existing installation, however it was built. The set of applications is not fixed.](/assets/img/blog/matrixlab/map-overview.svg)

The lower layer is the environment: where the tools run. A *topology* file says which application runs on which virtual machine and how large each machine is. An application *catalogue* pins versions, images, ports and dependencies. A renderer reads both, refuses configurations that cannot work (two applications on one machine wanting the same port, for example) and generates what the Ansible roles need to install everything. The intent is that moving an application to another machine, or changing how many machines there are, is a change to configuration rather than a redesign. OpenTofu stacks describe the cloud machines themselves.

The upper layer is the engineering platform: how people, and agents, work. At the moment it is built from five free, open-source editions of well-known tools:

| Tool | What it is for in MatrixLab |
|---|---|
| GitLab CE | Code, merge request policy, pipelines, releases |
| Nextcloud | Handbook, policies, release documents per product and customer |
| Mattermost Team Edition | Official chat, per product and per customer |
| OpenProject Community | Product roadmaps and customer engagement projects |
| Zammad | Customer tickets, queues and SLAs |

Above them sits the piece this post is really about: one file that describes the organisation. Each application has a small program of its own, which I call its *structure tool*. It reads that common file and translates the organisational rules into the configuration that its application understands: groups and roles in one, folder permissions in another, queues and agents in a third.

The set of applications is not the point, and it is not fixed. Any of them could be replaced, an identity layer could be put in front of them, or something could be built in-house where nothing suitable exists. What stays is the arrangement: one declaration, and one translator per application that reads it. Adding or replacing an application should mostly mean writing a new translator, not redesigning the organisation's rules. It is not free: the translator still has to deal with what its application can and cannot represent, and an application with a thin permission model or no usable interface may not be able to carry some rules at all.

The declaration is not frozen either. If an identity layer arrives, the file may need to say things it does not say today, about how people sign in or who decides access centrally. That is the direction I want the dependency to run: the applications adapt to the organisation's model, and the model changes when the organisation's needs change, not when a particular product happens to be limited.

The independence of the two layers matters more than it might seem. Each structure tool talks to its application through that application's own interface, so it will configure an installation however it was built: by MatrixLab's own environment layer, by hand, or by something else entirely. The environment layer is one way of building and rebuilding the machines the tools run on, not a precondition for the rest. MatrixLab is tested on a local lab and on GCP.

For now there is no identity provider in front of the applications. Each person has a separate account in each one they use, and the file keeps those accounts in step. For a small team I think that is a reasonable trade, and I may be wrong about it; it is one of the parts most likely to change.

## One file, the same names everywhere

The *platform file* is a YAML file in the repository. The example in the repository describes a fictional company, `acme`, with two products, `payments` and `wallet`, and two bank customers, `bank-a` and `bank-b`. The people are invented too: `dana` and `devi` are developers, `lee` is a lead, `pam` and `pete` manage projects, `sue` and `sid` answer support tickets, and `agent-coder` is an AI coding agent. Every example here uses them; nothing in it describes a real organisation.

The file lists teams (developers, leads, architects, security, release managers, agents, project managers, support), products and customers, and then, per tool, which teams take part and with what role. The structure tools read it and produce the same names everywhere. A team becomes a group in GitLab, a group in Nextcloud, a set of channel members in Mattermost, a group in OpenProject and a set of agents in Zammad. A customer becomes a group of repositories, a folder, a private channel called `cust-bank-a`, a planning project and a ticket queue.

Not everybody is in every tool, and the file says so. Project managers and support staff have no GitLab account at all. Developers have no support-desk account. A team boundary, it turns out, is partly a question of which tools a team exists in.

The rule that does the most work is the one about customers:

```yaml
access:
  customers:
    leads: maintainer
    architects: developer
    security: developer
    release-managers: maintainer
customer_default_team: developers
customers:
  bank-b:
    isolated: true
    members: [devi, pam, sue]
```

A team listed under `access.customers` sees every customer. The default team sees every customer that is not isolated. An isolated customer is visible, beyond those cross-cutting teams, only to the people listed under it. In the example, `devi` develops for `bank-b`, `pam` manages its projects and `sue` answers its tickets. `dana`, `pete` and `sid` do the same jobs and, on every path the simulations test, see nothing of `bank-b` at all.

![One rule, stated once in the file. If a customer is not isolated (bank-a), it is visible to the teams that see every customer (leads, architects, security, release managers) and to the default team (developers). If it is isolated (bank-b), it is visible to the teams that see every customer and only the people listed: devi, pam and sue; dana, pete and sid see nothing on the tested paths. Below, the same rule applied by a different mechanism in each application: a private GitLab group shared with the customer's own team; a Nextcloud team folder with every permission denied, so it shows as not found; a private Mattermost channel, cust-bank-b, with managed membership; a private OpenProject project with members by group and by person; and a Zammad queue per customer with agent access per queue and routing by trigger.](/assets/img/blog/matrixlab/isolation-rule.svg)

The rule is stated once. It is applied once per application, by mechanisms that have almost nothing in common, and that is precisely why each one has to be tested separately. A GitLab group and a Nextcloud folder permission are different things that happen to carry the same name.

The same file also drives the links between the tools, and that is where the hand-overs come in. A version tag in GitLab publishes release documents to Nextcloud and announces the release in Mattermost. A merge request titled `OP#42` shows up on work package 42 in OpenProject. A new support ticket is named in its customer's chat channel, and "Send to developers" on a ticket creates a work package in that customer's planning project. Because every notice is routed by customer, the boundary survives the links: a `bank-b` ticket is announced only in `cust-bank-b`.

## Declared, applied, observed

Each application was brought in the same way, and I think the pattern matters more than any individual tool. It is also what would be repeated for any application added later.

![The same pattern, once per tool: 1, look, with a read-only query for version, roles and API shape; 2, plan, a preview of every change that changes nothing; 3, a person reads it, on the real environment after a database backup; 4, apply, which creates and updates only and never deletes; 5, plan again, which must report 0 to change; 6, simulate, on the lab only, signing in as the invented people and recording pass or fail for what works and what is refused. A side note: something added by hand outside the file is not removed; the next plan reports it as a warning and a person decides whether to add it to the file or undo it. Secrets are generated on the machine and kept in root-only files, the tools keep access tokens rather than passwords and print nothing secret, and accounts are created only for people listed in the file.](/assets/img/blog/matrixlab/the-pattern.svg)

It starts with a read-only look at the running tool, because the design depends on facts about it that documentation does not always get right: the exact version, the roles it actually has, the exact shape of an API object. Then each structure tool has two commands. `plan` shows every change it would make and makes none; `apply` makes them; running `apply` a second time must change nothing. On a real environment, nothing is applied without a preview that a person has read.

The structure tools never delete anything and never take access away. That choice is the reason I want to be precise about what the file is. It is the *declared* state: the authoritative statement of what the organisation intends. It is not, at every moment, the *observed* state of the tools. The idea is much older than any of these tools. Mark Burgess built CFEngine in the 1990s around describing the state a system should be in and repeatedly bringing it back there, rather than scripting the steps to get there, and he describes compliance as the correctness of a system's state with respect to a model [[7]](#ref-7). If someone adds a person to a private queue by hand, the person stays there; what changes is that the next preview says so:

```
Agents and their queues
  WARNING   agent sid works in queue cust-bank-b but the file gives them no place there

0 to change, 1 warning(s).
```

Reporting rather than removing is partly caution and partly necessity. Some things the free editions cannot forbid at all. Any member of a private Mattermost channel can add others to it, and an OpenProject project administrator can add anybody. Mattermost's own documentation lists enforced multi-factor authentication as available only on its paid plans [[8]](#ref-8), so in Team Edition the structure tool can only list who has not switched it on. GitLab's own mechanism for forcing jobs into every project's pipeline, pipeline execution policies, belongs to the Ultimate tier [[9]](#ref-9), so on the free edition the merge request policy has to be held in place by other settings, which a sufficiently trusted person can change.

I think this is the honest version of the argument. Writing rules down does not make them true. What it does is give you something to compare reality against, and a way to notice, within one run, when the two have drifted apart.

## Proof by pretending to be your employees

The last step for each tool is a simulation. It runs only on a lab, signs in as the invented people and checks two things: that what must work does, and that what must be refused is. A developer cannot write into the Policies folder. A support agent who is not assigned to `bank-b` cannot open its tickets.

Most of the value is in the refusals. A setup in which everyone can do everything passes every "this works" test. I also learned, the hard way, that a check which cannot fail is worse than none. One early scenario, "self-registration is refused", sent its request with an invalid token. The server refused the invalid token before it ever looked at whether self-registration was allowed, so the scenario would have passed even with self-registration switched on. It was removed.

The lab can be rebuilt from a clean virtual machine in one unattended run: every tool installed, structured, linked and simulated, every scenario passing, and every structure tool afterwards reporting nothing to change. That is the best evidence I have that the environment is described by the repository rather than remembered by me. Creating the virtual machine and installing the operating system are still done by hand.

On a real environment the order is stricter, and no invented people or products go anywhere near it: read-only facts first, then a database backup, a preview, a person's approval, the apply, and a second preview that must find nothing.

## How the work was done

I did this with an AI assistant, Claude. The assistant never had access to any server. It wrote commands, labelled with the machine and shell each one belonged to; I ran them and pasted back the output. Passwords were typed at hidden prompts that it never saw.

I should be honest about one thing in particular. My requirement was simple: the whole environment should be reproducible by changing a few easy settings. OpenTofu, Ansible, the renderer and the shape of the structure tools were proposed by the assistant to meet that requirement. I did not compare them against alternatives myself, and no such comparison was recorded, so I will not claim one. What I did decide were the questions that were mine to decide: who answers tickets, who creates projects, what project managers may see, and which things I wanted to see working before I believed them.

## What writing it down does not do

A declaration is not a guarantee. Between one run and the next, the tools can drift from the file, and some of that drift the free editions cannot prevent, only reveal. A person still has to read the warning and decide.

A simulation proves what it tests and nothing more. Some paths, such as searching for users or previewing links in chat, are not in the scenarios, and a boundary that holds on every tested path can still leak on an untested one.

Passing validation is not the same as having run. The environment layer is designed for more than one cloud, and some of its properties, such as moving an application to another machine, can be checked by rendering the configuration long before anyone moves a real machine. A configuration that renders cleanly has not necessarily been exercised against a real environment, and the same distinction applies to every other part. The repository documents which is which, and I would rather point there than freeze a status in a post that will outlive it.

And none of this says how real teams behave inside these boundaries. It shows that the boundaries can be declared once, applied identically in several applications, and tested by signing in as each person. Whether that makes people and agents work better together is a separate question, and one I expect to keep learning about.

## What I am testing

The most interesting part of MatrixLab, to me, is not the YAML file. It is the idea that an organisation's operating rules can be expressed once, translated into several systems that know nothing about each other, and then tested against how those systems actually behave. If that holds, then the question I started with, *sign where?*, has an answer that a person can read, a reviewer can disagree with in a merge request, and an agent cannot quietly route around.

## Sources

1. <span id="ref-1"></span>MatrixLab repository: LICENSE file (MIT) and README, section "Licence". [github.com](https://github.com/aathawerani/MatrixLab)
2. <span id="ref-2"></span>Melvin E. Conway, "How Do Committees Invent?", *Datamation*, 14(4), pp. 28–31, April 1968. [melconway.com](https://www.melconway.com/Home/Committees_Paper.html)
3. <span id="ref-3"></span>Kief Morris, *Infrastructure as Code*, 3rd edition, O'Reilly Media, 2025. [oreilly.com](https://www.oreilly.com/library/view/infrastructure-as-code/9781098150341/)
4. <span id="ref-4"></span>OWASP, "LLM06:2025 Excessive Agency", OWASP Top 10 for LLM Applications 2025. [genai.owasp.org](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)
5. <span id="ref-5"></span>NIST, SP 800-53 Revision 5, *Security and Privacy Controls for Information Systems and Organizations*, control AC-5 "Separation of Duties". [nvlpubs.nist.gov](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf)
6. <span id="ref-6"></span>Donald E. Knuth, "Literate Programming", *The Computer Journal*, 27(2), pp. 97–111, 1984. [doi.org](https://doi.org/10.1093/comjnl/27.2.97)
7. <span id="ref-7"></span>Mark Burgess, "Testable System Administration", *ACM Queue*, 9(1), 2011. [queue.acm.org](https://queue.acm.org/detail.cfm?id=1937179)
8. <span id="ref-8"></span>Mattermost Docs, "Multi-factor authentication": enforcing MFA. [docs.mattermost.com](https://docs.mattermost.com/onboard/multi-factor-authentication.html)
9. <span id="ref-9"></span>GitLab Docs, "Pipeline execution policies" (Tier: Ultimate). [docs.gitlab.com](https://docs.gitlab.com/user/application_security/policies/pipeline_execution_policies/)
