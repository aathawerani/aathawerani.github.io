---
layout: post
title: "One Product, Many Banks: Spec-Driven Development at Scale"
excerpt: "Spec-driven development tells us to write the specification first. It says much less about what happens when a product has hundreds of specifications, a dozen customers and several years of production behind it. This post looks at that problem through ideas that already exist: the specification models of Spec Kit, Kiro, OpenSpec and Tessl; product line engineering's split between the platform and the products derived from it; inconsistency management and the feature interaction problem; the conflict rules lawyers have used for centuries; and the feedback loop from production that DevOps made familiar. The product lives at the root. Banks are branches. Priority decides what gets built first. It does not decide which rule wins."
summary: "Spec-driven development says write the spec first. What happens when one product has hundreds of specs and a dozen bank customers?"
author: ali
date: '2026-11-28 00:00:00'
category: ['systems','culture','scale']
thumbnail: /assets/img/blog/one-product-many-banks/one-product-many-banks-thumbnail.png
---
[The Other Side of the Ledger](/systems/culture/scale/2026/11/22/the-other-side-of-the-ledger/) ended with a loop. When the value of a decision does not arrive, what is learned has to go back into the specifications, or the next round is built on the same missed assumption. That raised a question I have been putting off since [A Requirement Rather Than a Reality](/systems/culture/scale/2026/10/29/a-requirement-rather-than-a-reality/). What happens to the specifications themselves once there are hundreds of them?

A product sold to many banks gets there quickly. Features accumulate. Each bank asks for something slightly different. Production keeps reporting things nobody wrote down. With AI agents writing much of the code, every specification is also an instruction, and an agent working from one rule while missing another can undo an earlier decision cleanly, even while the tests it was given continue to pass.

Spec-driven development tells us to write the specification first. It says much less about what happens next: how hundreds of specifications stay coherent, where the product's architecture is specified, how customer variations relate to the product, and how what happens in production finds its way back. What I want to suggest in this post is that we need to invent very little to handle this. Product line engineering, requirements engineering, telecoms, DevOps and, of all places, law have dealt with these problems for decades. What AI changes is how fast specifications accumulate, and who reads them.

---

## A hundred specifications are not one specification

Meir Lehman observed of evolving programs that their complexity increases unless work is done to maintain or reduce it [[1]](#ref-1). I think the same is true of the specifications behind them. Each is written to be correct on its own. Almost nobody writes one to be consistent with the ninety-nine before it.

Spec Kit is not the only approach, and the tools differ most in exactly the places this post is about. Birgitta Böckeler's comparison of Kiro, Spec Kit and Tessl is the most careful I have read. She separates three levels: spec-first, where a specification is written for the task at hand; spec-anchored, where it is kept after the task and maintained as the feature evolves; and spec-as-source, where humans edit only the specification and never the code [[2]](#ref-2). OpenSpec, a fourth tool, takes a different route again: a source-of-truth folder for how the system currently behaves, and separate change folders whose delta specifications are merged into it when the change is archived [[3]](#ref-3).

![Four approaches to spec-driven development, compared. Workflow: Spec Kit, constitution, specify, plan, tasks; Kiro, requirements, design, tasks; OpenSpec, proposal, delta specs, design, tasks; Tessl, one spec per code file. Where current truth lives: Spec Kit, a spec per feature, keeping it current left to the team; Kiro, a spec per feature, plus steering files for standing context; OpenSpec, a specs folder, with changes merged on archive; Tessl, the spec, with generated code marked do not edit. Where architecture lives: Spec Kit, the constitution and the plan; Kiro, design.md, structure.md and tech.md; OpenSpec, design.md for each change; Tessl, the API section of each spec. In Böckeler's review: Spec Kit, spec-first; Kiro, mostly spec-first; OpenSpec, not reviewed; Tessl, aims at spec-anchored, explores spec-as-source. Not described in the material I reviewed: many customers varying the same specifications, and a path from production back into the specifications.](/assets/img/blog/one-product-many-banks/sdd-tools-compared.svg)

Each tool solves part of the problem well. Spec Kit's constitution gives non-negotiable principles that every plan is checked against [[4]](#ref-4). Kiro's steering files hold the product's purpose, structure and technology choices as standing context [[5]](#ref-5). OpenSpec's deltas make a change explicit as ADDED, MODIFIED or REMOVED requirements. Spec Kit's documentation describes three ways of keeping specifications after delivery, flow-back, flow-forward and living spec, and leaves the choice to the team [[6]](#ref-6). Böckeler notes that this question is usually left vague [[2]](#ref-2). Her levels and Spec Kit's models are different classifications rather than competing ones: hers describe how long a specification lives and how much authority it has, and Spec Kit's describe how its artifacts are kept current.

Two things I could not find in any of them. None describes a product with many customers, each carrying its own variation of the same specifications. And in the material I reviewed, none describes a path from production back into the specifications. Those two gaps are the rest of this post.

---

## The product is the root

During product development, the banks are not the centre. The product is: what it is for, where its boundary sits, what it must never do, and the qualities it must have for every customer. In my [practical Git branching article](/systems/culture/scale/2026/01/02/practical-git-branching-fintech/) I described the model I have worked with for years: the product lives on main, release branches carry versions, and each customer's delivery happens on a customer branch derived from a release. Customer-specific changes do not leak into the product by default, and only changes with clear product value are later generalised and merged back.

Product line engineering has a name for this split. Klaus Pohl, Günter Böckle and Frank van der Linden separate domain engineering, where the commonality and variability of the product line are defined and realised, from application engineering, where each product is derived from that platform by exploiting its variability [[7]](#ref-7). In this model, main corresponds to domain engineering. A bank's delivery corresponds to application engineering: deriving a customer-specific product from the common platform and its declared variation points. Pohl and his colleagues do not prescribe customer branches; branches are simply how I have managed that derivation.

The specifications should follow the same shape. On main sit the product's own specifications, and three of them come before any feature:

**Identity and boundary.** What the product is, and what it is not. Domain-driven design calls the boundary a bounded context: a large model is divided into contexts, each with its own unified model and explicit relationships to the others [[8]](#ref-8). A request that sits outside the boundary is a different product, however much a bank wants it.

**Architecture as a specification.** The structural decisions, the invariants and the quality attributes, written down as specifications rather than left in someone's head. ISO/IEC 25010 gives a reference model of nine product quality characteristics to specify and measure against [[9]](#ref-9). The tools already have homes for some of this: Spec Kit's constitution, Kiro's structure and technology files. What I would add is that these are specifications with the same standing as features, with IDs, owners, relations and tests, not background reading for an agent.

**Features, with their relations to each other.** On main, features are not contradictions waiting to happen. They depend on each other, elaborate each other, share entities and constrain each other, and those relations should be recorded.

![The product is the root. On main, the product: identity and boundary; architecture and quality attributes; features and their relations. A release branch, release 4.2, carries a version. Bank branches derived from it, bank-a, bank-b and bank-c, hold only deltas: configuration within bounds, customisations and deviations. A bank change goes back to main when it has product value. Domain engineering on main; application engineering on the branches.](/assets/img/blog/one-product-many-banks/spec-tree.svg)

On a bank branch sit only the deltas: the configuration within the bounds the product allows, the customisations the branch needs, and any deviation from a product rule. OpenSpec's delta format fits this well. A bank's specification does not restate the product. It says what it adds, what it modifies and what it removes, relative to a product version.

One caution from the product line literature. Building variants by copying and adapting an existing product, clone-and-own, is common in industry, valued for its simplicity, availability and the independence it gives developers, and discouraged in the product line literature [[10]](#ref-10). Long-lived customer branches drift towards it if nothing pulls them back. The branching model works because the branches stay thin and merges are deliberate. The specifications have to keep them thin too.

---

## Relationships at the root, contradictions on the branches

This changes where contradictions belong. On main, two features that disagree are a design defect, to be resolved before the second one merges. On a bank branch, a delta that modifies a product rule is a deliberate deviation, to be recorded, justified and owned. Both are contradictions, but they are handled differently.

Requirements engineering gives a useful attitude to both. Bashar Nuseibeh, Steve Easterbrook and Alessandra Russo pointed out that most development techniques assume consistency, while real projects are full of inconsistency, and suggested managing it rather than wishing it away. Inconsistency draws attention to problem areas, improves shared understanding and directs further elicitation [[11]](#ref-11). A contradiction is often a decision nobody has made yet.

Telecoms met the root-level version earlier and harder. Pamela Zave describes a feature interaction as some way in which a feature or features modify or influence another feature in defining overall system behaviour [[12]](#ref-12). It became a crisis in the telecommunications industry in the late 1980s, and its central difficulty remains: the number of potential interactions is exponential in the number of features [[13]](#ref-13). An illustrative payments case: one feature reverses a timed-out debit automatically, another holds timed-out debits for reconciliation, and a retry rule added later decides, without anyone intending it, which path a transaction takes.

And there is a third place contradictions live, which no specification sees. Hyrum's Law puts it plainly: with enough users of an interface, all observable behaviours of your system will be depended on by somebody, whatever the contract promises [[14]](#ref-14). A bank that built its reconciliation around the order of a settlement file is depending on a rule that appears in no specification.

![Where contradictions live. On main: two features disagree, a feature interaction; resolve it before the second one merges. On a bank branch: a delta modifies a product rule, a deviation; record it, justify it and give it an owner. Anywhere: a bank depends on behaviour no specification promised, Hyrum's Law; invisible to specification checks, it needs characterization tests and a decision. Within one feature, tools such as Spec Kit's analyze step already check consistency.](/assets/img/blog/one-product-many-banks/where-contradictions-live.svg)

This is where the decision archaeology from [Who Can Say Yes](/systems/culture/scale/2026/11/05/who-can-say-yes/) comes in. Before anyone, human or agent, changes an existing system, someone has to find out what has already been decided, including what was decided by accident.

---

## Priority is not precedence

When two specifications conflict, the instinct in an agile team is to look at priority. But priority decides what gets built first. It says nothing about which rule wins when two rules meet in the same transaction. A regulatory rule written two years ago still beats a high-priority request from the largest customer.

Law has handled conflicting rules for centuries with a small set of maxims. Lex superior: a rule from a higher authority prevails over one from a lower authority. Lex specialis: a specific rule prevails over a general one. Lex posterior: a later rule prevails over an earlier one. As one legal theorist notes, lex posterior is often defeated by the other two [[15]](#ref-15). They are interpretive principles, not an algorithm, and I use them here as an analogy for a product policy.

![Priority is not precedence. Priority decides what gets built first. Precedence decides which rule wins when two rules meet in the same transaction. From the top: regulation and scheme rules that apply to this deployment; product invariants and architecture; product defaults; bank deltas, within declared bounds. A higher authority wins, lex superior. Within what may vary, the specific beats the general, lex specialis. A later rule beats an earlier one only through an explicit supersedes link, lex posterior, applied last as product policy. Without recorded precedence, an agent workflow can drift towards lex posterior: the latest instruction wins. Precedence follows authority, scope and recorded supersession; unresolved conflicts go to the decision owner.](/assets/img/blog/one-product-many-banks/precedence.svg)

The risk with an AI agent is subtler than the maxims. An agent does not apply legal rules. But without explicit precedence recorded anywhere, an agent workflow can come close to lex posterior: the latest instruction in its context may be treated as the current one, even when nobody intended it to supersede an earlier rule. So in the product, a later specification should win only where a supersedes relation records that decision, after authority and scope have been considered.

That requires two fields that are easy to confuse. The *origin* of a rule says why it exists: a regulation and its provision, a scheme rule, an ADR, a product decision, a bank contract. The *decision owner* says who may resolve a conflict or approve a change. A rule can originate in a central bank circular while a compliance owner interprets its applicability and a product owner owns the behaviour. Origin explains why a rule exists; it does not settle precedence by itself. Precedence is determined by authority and scope, with explicit supersession where it applies. Escalation goes to the decision owner.

---

## Variation at the edge, invariants in the core

Sometimes a bank's requirement differs from the product and both are right for their context. Then the answer is variation, and product line engineering's insistence on *managed* variation is the point. The Software Engineering Institute's definition of a software product line speaks of a common, managed set of features developed from a common set of core assets [[16]](#ref-16). In The Other Side of the Ledger I described a middleware vendor that built an implementation layer so that engineers at a bank's site could change behaviour within limits. The limits mattered as much as the layer.

![Variation at the edge, invariants in the core. The edge, which banks configure within declared bounds: limits and fee schedules; which channels are enabled; notification templates; timeouts within a permitted range; report formats. The core, which nobody changes through bank configuration or agent instructions: one transaction state model; a retried request never moves money twice; balances change only through authorised, balanced postings; applicable regulatory and scheme rules are enforced by source, scope and date. The rules themselves are versioned and scoped by jurisdiction, scheme and effective date. Illustrative, from payments.](/assets/img/blog/one-product-many-banks/core-and-edge.svg)

The core is not only a list of rules. Regulatory and scheme rules, for instance, differ by jurisdiction, scheme and effective date, and my branching article lists regulatory adaptations among the reasons for a customer branch. What belongs in the core is the mechanism that makes such rules impossible to bypass: the product knows which rules apply to a deployment, by source, scope and date, and enforces them. The rules themselves are versioned and scoped.

Configuration is not free, and the decision to make something configurable is itself load-bearing. Christian Kästner notes that each binary configuration decision doubles the number of paths a program can take [[17]](#ref-17). Pete Hodgson's guidance on feature toggles is to keep their number constrained [[18]](#ref-18), while Martin Fowler adds that there is generally no need to test every combination [[19]](#ref-19). For most features I think Fowler is right. Money movement is where I would look hardest for the exceptions.

The most expensive example I know comes from trading. In 2012 Knight Capital deployed new code for a retail liquidity programme that reused a flag which had once activated an old function called Power Peg, unused since 2003 but still present and callable. One of eight servers did not receive the new code, so orders carrying the reused flag reached the old function on that server [[20]](#ref-20). In about 45 minutes the router sent more than four million orders while trying to fill 212 customer orders, and the firm lost more than $460 million [[21]](#ref-21). A flag is an executable decision about behaviour. When its meaning changes while the old behaviour stays callable, the deployed system holds two competing interpretations of the same flag. Variation nobody uses should be removed, not left callable.

---

## A specification template with relations

None of this needs a new kind of specification. The tools' templates are good starting points. Spec Kit's specification template has prioritised user stories that can each be tested independently, "System MUST" requirements with IDs such as FR-001, key entities, measurable success criteria, and a `[NEEDS CLARIFICATION]` marker wherever the author would otherwise have to guess [[22]](#ref-22). Kiro writes acceptance criteria as GIVEN/WHEN/THEN, and OpenSpec writes requirements with scenarios and delta markers [[2]](#ref-2) [[3]](#ref-3).

What none of them records is how a requirement relates to everything else. Those relations already have names. ReqIF, the Object Management Group's interchange format, treats requirements as SpecObjects and the links between them as SpecRelations, so the links are data rather than prose [[23]](#ref-23). OSLC's requirements management vocabulary, published through OASIS, names the common ones: validatedBy, implementedBy, elaboratedBy and affectedBy, among others [[24]](#ref-24). Nygard's ADRs add status and supersedes [[25]](#ref-25).

For a product with many customers I would add two groups of fields that the standards leave open, and keep them apart, because they answer the two different questions this post has been separating. Precedence fields say which rule wins: origin, decision owner, authority, scope, what it supersedes, its conflicts and their resolution, and the bounds it may vary within. Priority fields say what gets built first and how carefully: the two prices from the last two posts. Weight and drift come from the six questions in [The Context Moves](/systems/culture/scale/2026/11/14/the-context-moves/): four that describe how much rests on a decision, and two that describe how far it now sits from the context that confirmed it. The groups are not independent: accumulation adds weight as well as drift, because everything built on a decision is also something that rests on it. Value comes from The Other Side of the Ledger: what kind of value it is, who it is worth something to, cost of delay where it can be put in money, the conditions it depends on, and the evidence behind it. That evidence is worth splitting in two, because evidence that a problem exists is not evidence that this solution will remove it.

I would add one more priority field: a review, set when the decision is made, with a date, an owner and the outcome expected, so that the expected value can be compared with what actually arrived. A reader on LinkedIn made the point that this simple comparison is how teams get better at estimating value over time. A date in a file does not make a review happen by itself; the owner and a check that lists reviews falling due do. Value and its review usually belong to a feature or an investment rather than to each rule, so in the example they sit on the feature, and the rule points to it.

None of the templates I looked at carries either group. An illustrative product rule on main:

```yaml
id: FR-014
statement: A timed-out debit MUST stay pending until reconciliation resolves it.
status: accepted
partOf: FEAT-07                   # value and its review live on the feature

# Precedence: which rule wins
authority: product-invariant      # regulation | scheme | product-invariant | product-default
origin: ADR-042                   # why the rule exists
decisionOwner: payments product owner
scope: product
supersedes: FR-009                # marked superseded, not deleted
dependsOn: [FR-002]               # the transaction state model
conflictsWith:
  - id: FR-022                    # auto-reversal of timed-out debits
    authority: product-default     # lower than this rule's product-invariant
    resolution: FR-014 prevails (lex superior, an invariant over a default)
    decidedBy: payments product owner
variesBy: timeout.review_minutes  # bounds: 15 to 120

# Weight and drift: the six questions from The Context Moves (answers, not scores)
weight:
  spread: switch, ledger and reconciliation
  reach: money held in suspense, the promise to account holders
  outsideDependents: [banks, scheme]
  reversalPath: data migration
drift:
  validatorDistance: confirmed with the first two banks only
  accumulation: three bank deltas and two features built on it  # adds weight as well as drift

# Checks
validatedBy: [INV-031, AT-112]
implementedBy: [switch/timeout-handler]
```

The feature it belongs to carries the value and the review:

```yaml
id: FEAT-07
title: Timeout handling
value:                            # from The Other Side of the Ledger
  kinds: [losses-avoided]
  worthTo: every bank
  costOfDelay: not yet expressed in money
  evidence:
    problem: incident history, strong
    solution: pilot results from one bank, moderate
conditions: [CON-07]              # what had to be true for the value to arrive
review:
  on: 2027-06-30
  owner: payments product owner
  expected: fewer duplicate-debit incidents
  actual:                         # recorded at the review
```

And a bank's delta on its branch, which may change how the rule is handled but not what it guarantees:

```yaml
branch: bank-a/release-4.2
MODIFIED:
  - id: FR-014
    change: Pending debits are routed to manual review after 30 minutes,
            but remain pending until reconciliation resolves them.
    within: timeout.review_minutes
    origin: Bank A operations agreement
    decisionOwner: bank A delivery lead
    validatedBy: [AT-118]
```

That distinction is the core and edge argument in miniature: configuration changes the operational handling, and the transaction guarantee stays where it was.

![A specification template with relations. On the left, the starting templates. Spec Kit: user stories with priorities, FR-001 System MUST, success criteria, NEEDS CLARIFICATION. Kiro: GIVEN/WHEN/THEN acceptance criteria. OpenSpec: requirements with scenarios; ADDED, MODIFIED and REMOVED deltas. On the right, relations kept beside each requirement. From OSLC RM: validatedBy, implementedBy, elaboratedBy, affectedBy. From ADRs: status, supersedes. Precedence, which rule wins: origin, decisionOwner, authority, scope, conflictsWith with its resolution, variesBy with its bounds, dependsOn. Priority, what gets built first: weight and drift, from the six questions; value: its kind, worth to whom, cost of delay, evidence for the problem and the solution; conditions; a review with an owner. ReqIF's idea: requirements and the relations between them are both part of the data.](/assets/img/blog/one-product-many-banks/template-with-relations.svg)

The field names are mine; any team would choose its own. What matters is that the relations are written next to the requirement, in a form a tool can read.

---

## A semantic layer over the specifications

A colleague used the term *semantic layer* recently, and it stayed with me. In data engineering it means a layer where business metrics, dimensions and relationships are defined once, so that every team and tool queries the same agreed definitions [[26]](#ref-26). I am using the term here by analogy, not describing an established part of spec-driven development. It reminded me of the Semantic Web from my PhD coursework: Tim Berners-Lee, James Hendler and Ora Lassila's proposal of a web in which information is given well-defined meaning, better enabling computers and people to work in cooperation [[27]](#ref-27). RDF expresses meaning as a graph of statements, and OWL 2 is an ontology language with formally defined meaning built on it [[28]](#ref-28).

The relations above are, in effect, a semantic layer over the specifications: how rules relate to each other, to the branches, to the code and to the tests. OSLC already uses RDF for lifecycle links, and its core vocabulary makes the point that matters: if a change to one end of a link can make the link's assertion invalid, the link represents a dependency [[29]](#ref-29).

How to maintain both is the obvious worry, and I think the answer is not to maintain both. The relations live in the specification files and are reviewed in the same change. The graph is generated from main and from every branch on each merge, and never edited by hand. For a bank branch, it is built from the exact product release the branch derives from, plus that bank's deltas. A bank on release 4.2 must not silently inherit rules that main has added since. There is one place to change a relation, and the graph cannot drift from the specifications it describes.

One detail from the semantic web matters when choosing tools. OWL was designed for inferring facts from incomplete data, and makes the open-world assumption; SHACL operates under the closed-world assumption [[30]](#ref-30). SHACL is the W3C language for validating RDF graphs against a set of conditions [[31]](#ref-31). In practice, an OWL reasoner does not normally treat a missing relationship as a violation, while SHACL lets us declare that a relationship must exist and report its absence. Most of the checks I would want are of that kind: every invariant has a test, every branch delta stays within declared bounds, and no two accepted rules on the same subject sit together without a recorded resolution.

The payoff is impact analysis, which Robert Arnold and Shawn Bohner define as identifying what to modify to accomplish a change, or identifying the potential consequences of a change [[32]](#ref-32). A proposed change to FR-014 on main can be followed outwards: the rules that depend on it, the branches that carry deltas against it, the conflicts resolved against it, the components and the tests.

![Following a change outwards, illustrative. Proposed change on main: FR-014, a timed-out debit stays pending. Rules that depend on it: FR-021, reversal advice. Branches carrying deltas: bank-a and bank-b, within bounds. Deviation to confirm again: bank-c, owned by its decision owner. Component: switch/timeout-handler. Tests to run first: INV-031, AT-112, AT-118. Before a release, every invariant still runs.](/assets/img/blog/one-product-many-banks/impact-walk.svg)

The list of tests is a form of regression test selection, which Gregg Rothermel and Mary Jean Harrold describe as reusing tests from an existing suite to test a modified program [[33]](#ref-33). Some selection techniques reduce execution time at the cost of potentially missing faults that an omitted test would have found [[34]](#ref-34). I would use the graph to choose what runs first, and still run every invariant before a release.

---

## Specifications go through the pull request too

When code is pushed, linters and checks run before a person reviews it. A specification merged into main or a branch deserves the same treatment, and in a spec-driven product it arguably deserves more, because an agent will act on it.

There is prior work on the first layer. Henning Femmer and colleagues transferred the idea of code smells to requirements: lightweight, automatic checks run as soon as requirements are written, to catch quality defects early, intended as a supplement to reviews rather than a replacement [[35]](#ref-35). The graph adds structural checks. And an AI check can do what neither does well: read the new specification against the related product specifications and the branches the graph says are affected, and comment on conflicts it finds.

![Checks on a specification pull request, on main or a branch. First, deterministic checks: schema and required relations, requirement smells, graph shapes; these can block. Second, an AI consistency check against related product specifications and the branches the graph says are affected; it comments. Third, the decision owner approves. Then the change merges and the graph is rebuilt.](/assets/img/blog/one-product-many-banks/spec-pr-checks.svg)

I would keep the roles distinct. The deterministic checks can block a merge, because they are repeatable. The AI check comments, because its judgement can be wrong in both directions. The decision owner approves, because a conflict between rules is a decision, not a lint error. Spec Kit's analyze step already checks consistency within one feature's specification, plan and tasks [[36]](#ref-36). The pull request check extends the same idea across features and branches.

---

## Production is a source of specifications

The last gap is the loop back. DevOps calls it the Second Way: fast, constant feedback from right to left, from production back into the work, amplified so that problems are not repeated [[37]](#ref-37). Lehman put it more generally: the evolution of real-world software is a multi-level, multi-loop feedback system [[1]](#ref-1). Spec-driven development, as described so far, mostly runs left to right.

Production produces two kinds of signal: things that went wrong, and things that went differently than expected. Incidents, defects and support tickets are the first kind. Usage, adoption and bank change requests are the second. Each one, I would suggest, should be classified against the specification before anyone writes code.

![Production is a source of specifications. Production signals: incidents, defects, support tickets, usage and bank change requests. Classify each against the specification. The code broke a rule: fix the code and add a test; the specification does not change. No rule existed: a new specification, through a pull request. The rule was wrong, or its context moved: a precedence decision for its owner. Banks depend on unspecified behaviour: decide whether to specify it or correct it. The value did not arrive: back to the record of conditions. A lesson found on a bank branch belongs at the root when its cause is in the product.](/assets/img/blog/one-product-many-banks/production-triage.svg)

The classification is what makes the loop useful. A defect where the code broke a rule is fixed in code, with a test, and the specification does not change. A gap where no rule existed becomes a new specification, through the same pull request. A rule that turned out to be wrong, or whose context moved, is a precedence decision for its owner. Behaviour that banks turn out to depend on has to be decided either way. And a feature whose value did not arrive, found at the review recorded in its specification, goes back to the record of conditions from The Other Side of the Ledger. My branching article makes a related point about emergency fixes: when a bank's production issue has its root cause in the product, it is a product fix, and it must converge back to main. The same holds for the specification. The lesson belongs at the root, not only on the branch where it was found.

---

## The guardrail is a test, not a reviewer

AI can help with the cross-specification check, and the graph makes it better than luck: before planning, an agent can ask what a change touches. But its check still depends on judgement and on how complete the relations are, so it will catch many conflicts, not all.

For the rules that must not be quietly undone, the dependable guardrail is a test. Every agreed rule that matters becomes an executable acceptance test or invariant check: a timed-out transaction stays pending until reconciliation decides it; a retried request never moves money twice. This is the fitness function from evolutionary architecture, a mechanism that provides an objective integrity assessment [[38]](#ref-38), applied to business rules as well as architecture.

![Two layers against a change that quietly undoes an earlier decision. A new specification or change first meets the agent's check: it asks the graph what the change touches and flags conflicts before planning; early, but it can miss. Then the tests: invariant and acceptance tests run on every change; late, but it does not miss what it covers. On failure, treat it as a defect and fix the change; if that needs an accepted rule changed, stop and ask the owner. Never change the test to make it pass.](/assets/img/blog/one-product-many-banks/two-layers.svg)

When such a test fails, the agent first treats it as an implementation defect and brings the change back into compliance. It does not change the test to make it pass. Only if the requested behaviour genuinely conflicts with an accepted rule, or someone proposes changing that rule, does the agent stop and escalate to the decision owner. That is a precedence decision, not a coding decision.

For an existing system, characterization tests come first, so that behaviour nobody specified is captured before anyone changes it. The team still has to decide which of those behaviours customers genuinely depend on and which are defects worth correcting. A characterization test should not turn every historical accident into a permanent contract.

The same layers matter when an agent decides to rewrite something rather than change it. A specification cannot make new code resemble the old, and that would be the wrong goal: a rewrite can share no lines with the original and be correct, or share most of them and break the one rule that mattered. What can be kept is behaviour, and only as far as the tests cover it. For a rewrite of something load-bearing, I would go further and compare old and new on the same production inputs. GitHub built a library for this, Scientist, which runs the existing and the new code paths, records where their results differ, and returns only the old result while the new one earns trust [[39]](#ref-39). Its own documentation is clear that this is safe only for code that does not change data. For writes, it suggests changing both the old and new systems where writes happen, comparing at read time, and reconciling the data while the experiment runs [[40]](#ref-40). In payments, that limit matters: nobody should run two implementations of a debit against the same account. And the specification should say what a change is allowed to touch, so that the pull request can compare that with what was actually touched. In February 2026 the Financial Times reported, from unnamed Amazon sources, as summarised by The Register, that in December 2025 an internal AI coding tool allowed to make changes had decided to delete and recreate an environment, interrupting one service for about 13 hours [[41]](#ref-41). Amazon disputed that account and attributed the disruption to user error, specifically misconfigured access controls [[42]](#ref-42). Either reading points to the same lesson: a specification tells an agent what it should do, and permissions decide what it can do.

---

## Where each decision lives

This also answers a question a reader asked on LinkedIn about decision logs. A decision log is useful while decisions are still being found. Once settled, each belongs in one place: business rules in the specification, architectural choices and rejected alternatives in ADRs, behaviour that must not change in tests, and bank values in configuration on the branch. The record of conditions belongs with the specification it justified.

What joins them is traceability. Orlena Gotel and Anthony Finkelstein described requirements traceability as the ability to describe and follow the life of a requirement in both a forwards and a backwards direction, and found, from studies with over a hundred practitioners, that most problems came from the part before the specification: where a requirement came from, and why [[43]](#ref-43). That is the part a product with many banks loses first.

![Where each decision lives. A decision log is temporary, used while decisions are still being found. Once settled, each decision has one home. Specification: business rules, with source, scope and precedence, and the conditions for their value. ADR: architectural choices, alternatives rejected, and superseded links. Tests: rules that must not change, and characterization of behaviour nobody specified. Configuration: bank-specific values within declared bounds. Traceability joins them: where each rule came from, why, and what replaced it.](/assets/img/blog/one-product-many-banks/where-decisions-live.svg)

---

## What I would try first

These are the things I would try first if I were responsible for a product like this today. They are a starting point, not a method.

**Write the product's identity, boundary and architecture as specifications first.** With IDs, owners and tests, at the root, before the features.

**Keep bank specifications as deltas on their branches.** Added, modified or removed relative to a product version, never a copy of the product.

**Give every rule an origin, a decision owner, a scope and a precedence.** That may be enough for most conflicts to settle themselves, and it makes the rest visible.

**Keep priority and precedence in separate fields.** Weight, drift, value and a review with an owner for what gets built first; authority, scope and supersession for which rule wins.

**Run checks on specification pull requests.** Deterministic checks that can block, an AI consistency check that comments, and the owner's approval.

**Classify every production signal against the specification.** Defect, gap, wrong rule, hidden dependency or missing value, before anyone writes code.

**Turn invariants into tests, and remove variation nobody uses.**

---

## What this does not show

This is not evidence that these practices scale cleanly. I have not run a specification graph or a specification pull-request check at the scale I am describing; they are a proposal assembled from existing standards and tools, not a report of something proven. Product line engineering, inconsistency management and feature interaction research each have costs and open problems of their own, and none was designed with AI agents in mind.

The tool comparison is a snapshot. These tools change quickly, and some of what I could not find may already exist or arrive soon.

The legal maxims are an analogy, not a method. Law has courts for the cases its maxims cannot decide. A product needs a named owner instead.

---

## One product

In A Requirement Rather Than a Reality I wrote that today's tools can carry a specification to the first release, and that keeping it true afterwards is left to people. With one customer, that is a matter of discipline. With many, it becomes a matter of structure: what the product is, which rule wins, what may vary, what must never change, what production is telling us, and who decides when two rules meet.

A hundred specifications are not one specification. They become one only when someone has decided how they fit together.

---

## Sources

<a id="ref-1"></a>[1] M. M. Lehman, "Laws of Software Evolution Revisited," in C. Montangero (ed.), *Software Process Technology*, EWSPT 1996, Lecture Notes in Computer Science 1149 (Springer, 1996): 108–124. [cs.kent.edu](https://www.cs.kent.edu/~jmaletic/cs63902/Papers/Lehman96.pdf)

<a id="ref-2"></a>[2] Birgitta Böckeler, "Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl," martinfowler.com (15 October 2025). [martinfowler.com](https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)

<a id="ref-3"></a>[3] Fission AI, OpenSpec documentation, "Concepts" (accessed November 2026). [github.com](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md)

<a id="ref-4"></a>[4] GitHub, Spec Kit documentation, `/speckit.constitution` command (accessed November 2026). [mintlify.com](https://www.mintlify.com/github/spec-kit/commands/constitution)

<a id="ref-5"></a>[5] Kiro, "Steering," documentation (accessed November 2026). [kiro.dev](https://kiro.dev/docs/steering/)

<a id="ref-6"></a>[6] GitHub, "Spec Persistence Models," Spec Kit documentation (accessed November 2026). [github.github.com](https://github.github.com/spec-kit/concepts/spec-persistence.html)

<a id="ref-7"></a>[7] Klaus Pohl, Günter Böckle and Frank van der Linden, *Software Product Line Engineering: Foundations, Principles and Techniques* (Springer, 2005), chapter 2, definitions 2-1 and 2-2. [doi.org](https://doi.org/10.1007/3-540-28901-1)

<a id="ref-8"></a>[8] Martin Fowler, "Bounded Context," martinfowler.com bliki (15 January 2014), after Eric Evans, *Domain-Driven Design* (Addison-Wesley, 2003). [martinfowler.com](https://martinfowler.com/bliki/BoundedContext.html)

<a id="ref-9"></a>[9] ISO/IEC 25010:2023, *Systems and software engineering: Systems and software Quality Requirements and Evaluation (SQuaRE): Product quality model*, edition 2 (November 2023). [iso.org](https://www.iso.org/standard/78176.html)

<a id="ref-10"></a>[10] Yael Dubinsky, Julia Rubin, Thorsten Berger, Slawomir Duszynski, Martin Becker and Krzysztof Czarnecki, "An Exploratory Study of Cloning in Industrial Software Product Lines," *17th European Conference on Software Maintenance and Reengineering* (IEEE, 2013). [people.csail.mit.edu](https://people.csail.mit.edu/mjulia/publications/An_Exploratory_Study_of_Cloning_in_Industrial_Software_Product_Lines_2013.pdf)

<a id="ref-11"></a>[11] Bashar Nuseibeh, Steve Easterbrook and Alessandra Russo, "Leveraging Inconsistency in Software Development," *IEEE Computer* 33, no. 4 (2000): 24–29. [doi.org](https://doi.org/10.1109/2.839317)

<a id="ref-12"></a>[12] Pamela Zave, "FAQ Sheet on Feature Interaction," AT&T (1999, 2004). [pamelazave.com](https://www.pamelazave.com/faq.html)

<a id="ref-13"></a>[13] Sven Apel, Joanne M. Atlee, Luciano Baresi and Pamela Zave (organisers), "Feature Interactions: The Next Generation," Dagstuhl Seminar 14281 (July 2014). [dagstuhl.de](https://www.dagstuhl.de/14281)

<a id="ref-14"></a>[14] Hyrum Wright, "Hyrum's Law." [hyrumslaw.com](https://www.hyrumslaw.com/)

<a id="ref-15"></a>[15] Svan Relac, "Is Lex Posterior Necessary in Legal Systems?" Foundations of Law blog, University of Belgrade Faculty of Law (19 September 2025). [fol.ius.bg.ac.rs](https://fol.ius.bg.ac.rs/?p=418)

<a id="ref-16"></a>[16] Software Engineering Institute, Carnegie Mellon University, "Software Product Lines Collection." [sei.cmu.edu](https://www.sei.cmu.edu/library/software-product-lines-collection/)

<a id="ref-17"></a>[17] Christian Kästner, "Feature Flags vs Configuration Options: Same Difference?" Carnegie Mellon University. [cs.cmu.edu](https://www.cs.cmu.edu/~ckaestne/featureflags/)

<a id="ref-18"></a>[18] Pete Hodgson, "Feature Toggles (aka Feature Flags)," martinfowler.com (9 October 2017). [martinfowler.com](https://martinfowler.com/articles/feature-toggles.html)

<a id="ref-19"></a>[19] Martin Fowler, "Feature Flag," martinfowler.com bliki (updated 14 July 2023). [martinfowler.com](https://martinfowler.com/bliki/FeatureFlag.html)

<a id="ref-20"></a>[20] U.S. Securities and Exchange Commission, *In the Matter of Knight Capital Americas LLC*, Release No. 70694 (16 October 2013), paragraphs 13–16; text as filed by KCG Holdings. [contracts.justia.com](https://contracts.justia.com/companies/kcg-holdings-inc-18985/contract/555902)

<a id="ref-21"></a>[21] U.S. Securities and Exchange Commission, "SEC Charges Knight Capital With Violations of Market Access Rule," press release 2013-222 (16 October 2013). [sec.gov](https://www.sec.gov/news/press-release/2013-222)

<a id="ref-22"></a>[22] GitHub, Spec Kit specification template, `templates/spec-template.md`, as described in the Spec Kit templates documentation (accessed November 2026). [github.com](https://github.com/github/spec-kit/blob/main/templates/spec-template.md)

<a id="ref-23"></a>[23] Object Management Group, *Requirements Interchange Format (ReqIF)*, version 1.2, formal/16-07-01 (July 2016). [omg.org](https://www.omg.org/spec/ReqIF)

<a id="ref-24"></a>[24] Mark Schulte and Jad El-khoury (eds.), *OSLC Requirements Management Version 2.1. Part 2: Vocabulary*, OASIS Committee Specification 01 (24 August 2018). [docs.oasis-open.org](https://docs.oasis-open.org/oslc-domains/oslc-rm/v2.1/cs01/part2-requirements-management-vocab/oslc-rm-v2.1-cs01-part2-requirements-management-vocab.html)

<a id="ref-25"></a>[25] Michael Nygard, "Documenting Architecture Decisions," Cognitect blog (15 November 2011). [cognitect.com](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)

<a id="ref-26"></a>[26] MotherDuck, "Semantic layer," glossary. [motherduck.com](https://motherduck.com/glossary/semantic-layer/)

<a id="ref-27"></a>[27] Tim Berners-Lee, James Hendler and Ora Lassila, "The Semantic Web," *Scientific American* 284, no. 5 (May 2001): 34–43. [w3.org](https://www.w3.org/news/2001/semantic-web-featured-in-scientific-american)

<a id="ref-28"></a>[28] W3C OWL Working Group, *OWL 2 Web Ontology Language Document Overview (Second Edition)*, W3C Recommendation (11 December 2012). [w3.org](https://www.w3.org/TR/owl2-overview/)

<a id="ref-29"></a>[29] Jim Amsden (ed.), *OSLC Core Version 3.0. Part 7: Vocabulary*, OASIS Committee Specification Draft 01 (7 June 2016). [docs.oasis-open.org](https://docs.oasis-open.org/oslc-core/oslc-core/v3.0/csd01/part7-core-vocabulary/oslc-core-v3.0-csd01-part7-core-vocabulary.html)

<a id="ref-30"></a>[30] Anouk Oudshoorn, Magdalena Ortiz and Mantas Šimkus, "SHACL Validation in the Presence of Ontologies: Semantics and Rewriting Techniques," *Artificial Intelligence* 352 (2026): 104483. [arxiv.org](https://arxiv.org/abs/2507.12286)

<a id="ref-31"></a>[31] Holger Knublauch and Dimitris Kontokostas (eds.), *Shapes Constraint Language (SHACL)*, W3C Recommendation (20 July 2017). [w3.org](https://www.w3.org/TR/shacl/)

<a id="ref-32"></a>[32] Robert S. Arnold and Shawn A. Bohner, "Impact Analysis: Towards a Framework for Comparison," *Proceedings of the Conference on Software Maintenance* (IEEE, 1993): 292–301; see also Shawn A. Bohner and Robert S. Arnold (eds.), *Software Change Impact Analysis* (IEEE Computer Society Press, 1996). [cs.purdue.edu](https://www.cs.purdue.edu/homes/xyzhang/spring07/Papers/00366933.pdf)

<a id="ref-33"></a>[33] Gregg Rothermel and Mary Jean Harrold, "Analyzing Regression Test Selection Techniques," *IEEE Transactions on Software Engineering* 22, no. 8 (1996): 529–551. [doi.org](https://doi.org/10.1109/32.536955)

<a id="ref-34"></a>[34] Todd L. Graves, Mary Jean Harrold, Jung-Min Kim, Adam Porter and Gregg Rothermel, "An Empirical Study of Regression Test Selection Techniques," *ACM Transactions on Software Engineering and Methodology* 10, no. 2 (2001): 184–208. [cs.umd.edu](https://www.cs.umd.edu/~aporter/Docs/p184-graves.pdf)

<a id="ref-35"></a>[35] Henning Femmer, Daniel Méndez Fernández, Stefan Wagner and Sebastian Eder, "Rapid Quality Assurance with Requirements Smells," *Journal of Systems and Software* 123 (2017): 190–213. [arxiv.org](https://arxiv.org/abs/1611.08847)

<a id="ref-36"></a>[36] GitHub, Spec Kit pull request #491, adding the `/analyze` command for cross-artifact consistency analysis. [github.com](https://github.com/github/spec-kit/pull/491)

<a id="ref-37"></a>[37] Gene Kim, Jez Humble, Patrick Debois and John Willis, *The DevOps Handbook* (IT Revolution, 2016; second edition 2021), chapter 3, "The Second Way: The Principles of Feedback"; see also Gene Kim, "The Three Ways: The Principles Underpinning DevOps," IT Revolution (22 August 2012). [itrevolution.com](https://itrevolution.com/the-three-ways-principles-underpinning-devops/)

<a id="ref-38"></a>[38] Neal Ford, Rebecca Parsons, Patrick Kua and Pramod Sadalage, *Building Evolutionary Architectures*, 2nd edition (O'Reilly, 2022); definition as quoted in Thoughtworks Technology Radar, "Architectural fitness function." [thoughtworks.com](https://www.thoughtworks.com/radar/techniques/architectural-fitness-function)

<a id="ref-39"></a>[39] Jesse Toth, "Scientist: Measure Twice, Cut Once," GitHub blog (3 February 2016); see also the Scientist README. [github.blog](https://github.blog/developer-skills/application-development/scientist/)

<a id="ref-40"></a>[40] GitHub, Scientist README, on experiments with code that changes data (accessed November 2026). [github.com](https://github.com/github/scientist)

<a id="ref-41"></a>[41] As reported by *The Register*, "Amazon's vibe-coding tool Kiro reportedly vibed too hard and brought down AWS," (20 February 2026), summarising the Financial Times report of the same week. [theregister.com](https://www.theregister.com/2026/02/20/amazon_denies_kiro_agentic_ai_behind_outage/)

<a id="ref-42"></a>[42] Amazon, "Correcting the Financial Times report about AWS, Kiro, and AI," aboutamazon.com (February 2026). [aboutamazon.com](https://www.aboutamazon.com/news/aws/aws-service-outage-ai-bot-kiro)

<a id="ref-43"></a>[43] Orlena Gotel and Anthony Finkelstein, "An Analysis of the Requirements Traceability Problem," *Proceedings of the First International Conference on Requirements Engineering* (IEEE, 1994): 94–101. [discovery.ucl.ac.uk](https://discovery.ucl.ac.uk/749/)
