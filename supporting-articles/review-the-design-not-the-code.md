# Review the Design, Not the Code

*An AI coding agent hands back more code than anyone can read, which leaves a choice between not understanding your software and slowing to a crawl. A domain language, shown through projections made for each kind of question, lets the programmer review the design instead, and own it.*

By Mike Vogel

Kent Beck names a trap that every programmer working with an AI agent now knows: "the predator/food dilemma of either not understanding my software (including egregious mistakes) or slowing my progress to a crawl."[^beck]

A companion essay, [*A Language for Every Project*](./a-language-for-every-project.md), argues that Domain-Driven Design, taken to its end, leads to a real language for each project's domain, and that fast code generation has made such languages cheap to build. This essay is about what that language does for the daily work between a programmer and their genie.

## The programmer's version of the problem

An agent that writes a feature hands back a few hundred lines across a dozen files. Read them all and progress slows to a crawl; skip them and you stop understanding your own software. Plausible mistakes hide in fluent code, and corrections given in chat can quietly come undone.

Point the agent at a domain language instead, and the review changes shape. Its change lands in the specification, the app's design written in the language, so it can only say things that exist in the domain. A semantic diff shows what it changed in domain terms, kept scenarios show what that did to real cases, and the next request starts from the corrected specification, not from the chat. The model writes in the medium it is strongest at, which is code, and the human reviews in the medium they are strongest at, which is the domain.

## Projections for programmers

A language held as a model can be *projected*: shown as a table, a diagram, a timeline or text, each generated from the one model.[^projectional] Programmers can have projections of their own:

| The question | Today | With a domain language |
|---|---|---|
| What are the rules? | Read the code, across many files | Read the specification, in domain terms |
| What does this change actually change? | A diff of fourteen files | A semantic diff: "Late fee now starts after 30 days, not 14" |
| What happens in a real case? | Run the app and click through | Run the specification on that case |
| Did the change break anything? | Assertions someone thought to write | Kept scenarios re-run, showing which results changed |
| Where can this thing's lifecycle go? | Search the code for every status check | A state diagram drawn from the language |

None of these is exotic. What makes them cheap is having one model to project from; without it, each view is tooling someone keeps in step with the code by hand. This is close to what the moldable development community has long argued: a system should come with views built for the questions asked of it.[^moldable]

## Not just the hard rules

Domain languages are usually pitched at rules, and that is where we put one in CRC-Hub, the software for clinical research sites that my colleagues and I build. But once a language is cheap, there is no reason to stop there. The DDD model of an app covers its data, screens, workflows and permissions too, and each can be written in a language and projected.

Even a CRUD app has a data model, forms with logic, states a record moves through, and rules about who can do what. Forms show what happens without a language. Visual form builders handle the layout, and then the logic, such as display conditions and branching to other forms, ends up in code snippets the canvas doesn't show. Form tools such as REDCap and XLSForm both grew small expression languages for exactly this reason.[^forms] A form language holds layout and logic together, with a preview, a branching diagram and runnable scenarios as its projections.

So the language can be the DDD view of the whole app or feature, not just its hardest rules.

## One language or many

Several, I think: a sub-language for each kind of thing an app does, such as data, forms, workflows, permissions and rules, each with projections that suit it. One language covering everything grows too big to hold in your head. These are general patterns that a specific app turns into its own vocabulary, and language workbenches showed long ago that such languages can be composed.[^composition]

The risk is that sub-languages drift apart, the way Gherkin's step text drifts from the code it is matched to by name. So they have to be aligned by construction:

- **One core.** One language declares the domain's things; the others can only refer to them.
- **References by identity, not name.** Rename a field and every reference follows; delete it and every leftover reference is an error.
- **One expression language,** so a condition means the same thing in a form, a workflow and a permission.
- **One checker and one history** across all of them, so a change that touches four languages is checked and reviewed as one.

The genie can propose the app's language and extend it, and an extension to the language is often the most important change in a feature to review.

One caution. Trust comes from the language being where the design is defined: run, used to generate the code, or turned into tests the code must pass. A language-shaped summary that the genie writes after reading the code is just another description, and descriptions are where genies hallucinate. What the human reviews has to be what runs, as [*An AI Answer You Can Check*](https://www.crc-checklist.com/articles/an-ai-answer-you-can-check) argues for clinical sites.

## The implementation dialog

Today the dialog over a new feature runs: describe it, receive code, read the code or don't. With a language, the first iteration isn't code. The genie presents the part of the design the feature touches, each part in the projection that suits it, with its proposed changes marked: new fields in the data model, a new section in a form preview, a new state in a workflow diagram, the scenarios the feature should pass.

The genie chooses what to show first, the way a colleague chooses what to put on the whiteboard, but the complete change is always available. The human reviews and corrects the design, and only then does the genie write code, which is checked against the design they agreed.

That is a way out of Beck's dilemma rather than a compromise inside it. The human understands the software because they reviewed, and own, its design. And progress doesn't slow to a crawl, because what they review is a page of design, not a thousand lines of code. The genie can still get the plumbing wrong, but the plumbing changes rarely, while the rules change every week, inside a language that makes most mistakes impossible to write.

## Working for the human

Beck asks what a genie that serves its human would look like. Part of my answer is in what it writes into and what it shows: a language the human can read, check and run; each part of the design in a projection made for it; and the design agreed before the code. That is a genie working for the human, not the other way round.

---

[^beck]: Kent Beck, ["Human Needs >> Genie Needs"](https://newsletter.kentbeck.com/p/human-needs-genie-needs), *Software Design: Tidy First?*, 4 December 2026. The first post in a series that takes human needs one at a time and asks what a genie that meets each would look like. Beck does not propose domain languages; this essay is my answer to the question he poses.

[^projectional]: Markus Voelter sets out projectional editing, and why it suits domain experts who are not programmers, in [*Generic Tools, Specific Languages*](https://voelter.de/data/pub/VoelterDissertation.pdf) (PhD thesis, TU Delft, 2014).

[^moldable]: Tudor Gîrba and feenk, *Moldable Development*, and the [Glamorous Toolkit](https://gtoolkit.com) built around it.

[^forms]: [REDCap](https://projectredcap.org) attaches branching logic to a field as an expression over other fields' values; [XLSForm](https://xlsform.org), used by ODK, puts the same kind of expression in a form's *relevant* column. Both are small languages that grew inside form tools because layout alone could not carry the logic.

[^composition]: The best-known demonstration is Markus Voelter's [mbeddr](http://mbeddr.com), which extends C with composable domain languages for state machines, units, requirements and more, built in JetBrains MPS.
