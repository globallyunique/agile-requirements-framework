# A Language for Every Project

*Domain-Driven Design asks a team to share one language with the experts it builds for. Building that language for real used to cost too much. Fast code generation has removed most of that cost, and the payoff starts as soon as the tests are written in it.*

By Mike Vogel

Kent Beck has started a series asking whether AI coding agents, his "genies", serve us, or we serve them.[^beck] He describes being caught in "the predator/food dilemma of either not understanding my software (including egregious mistakes) or slowing my progress to a crawl," and proposes designing the genie around human needs instead.

This essay and its companion, [*Review the Design, Not the Code*](./review-the-design-not-the-code.md), answer from a direction he doesn't take: change what the genie writes into. This one makes the case; the companion covers the daily work.

The problem is older than the genies. Ask a programmer what their system does and they open the code, the running app or the tests. None of them shows the domain itself: the rules, in one place, in the business's terms. The code shows *how*, with each rule spread across services, queries and validators. The app shows one path at a time. The tests show the examples someone thought to write. The programmer rebuilds the domain in their head every time, and so does every reviewer, and every AI agent asked to change it.

## What DDD asked for, and where it stopped

Eric Evans' *Domain-Driven Design* gave this problem its best-known answer: programmers and domain experts share a *ubiquitous language*, used the same way in conversation, in the model and in the code.[^evans]

It works as far as it goes. But the language ends up encoded in a general-purpose programming language, which can say anything. It has no idea that an invoice must belong to a customer, so that rule needs more code, readable only by programmers. The language was meant to be shared with the experts, but the model written in it can be read only by the programmers.

## The logical endpoint: make the language real

Take DDD one step further and build the language: a small domain-specific language with a grammar, a checker that knows the domain's rules, and an interpreter that runs it. Three things change.

**The rules move into a specification.** The code's job becomes running it. Programmers build the language; domain experts read the rules, and often write them.

**Invalid states become unsayable.** An invoice with no customer isn't caught by a validator; the language has no way to write one.

**The system gets more than three views.** A language held as a model can be *projected*: shown as a table, a diagram, a timeline or text, each generated from the one model.[^projectional] The companion essay takes this up.

That is the full version, in which the language runs the app. Lighter versions, below, are worth having on their own.

## What we did in CRC-Hub

CRC-Hub, the software for clinical research sites that my colleagues and I build, does this for the part of its domain densest with rules: the schedule of a clinical trial, meaning which visits each patient has, when they fall, and what is done at each. A study's design is written in a domain-specific language built on Freon, a projectional language workbench that runs in the browser,[^freon] and an interpreter and simulator run it for each patient. Research coordinators, the site staff who run the trial day to day, edit it, and an AI assistant proposes changes to it rather than writing code. [*An AI Answer You Can Check*](https://www.crc-checklist.com/articles/an-ai-answer-you-can-check) covers that side.

For our programmers, a bug in when a patient's visit falls is reproduced by writing a short study design and that patient's history in the language and running them, not by assembling rows in a database. The rest of CRC-Hub is conventional code. We drew that line when building a language was expensive; today we would probably put more of the app in a language.

## Why every project doesn't already do this

The idea isn't new. Language-oriented programming, intentional programming, language workbenches such as JetBrains MPS, and model-driven engineering all pursued versions of it.[^lop] The *Subject Matter First* manifesto, from people who have built such languages for years, states the aim: give the experts tools made for their domain, in which they can capture what they know precisely and edit, validate, simulate and test it themselves, while developers build those tools and the platform that runs what the experts write.[^smf] What held it back was cost: a language, with its checker, interpreter and editor, was a large project before the real project could start.

## What's changed: the genies write the code

What has changed is the thing Beck is writing about: how fast a model can write code. A grammar, a checker, an interpreter and projections are well-understood, regular kinds of program, exactly what current models write well. Tooling that used to be a project before the project is now weeks of work alongside it.

What doesn't go away is deciding what the language should say: which concepts the domain has, and what must be impossible to write. That is design, and it should stay human work. It is also the work most worth a person's attention.

That is the supply side. The demand side is Beck's dilemma: a language gives the genie somewhere to write that the programmer can review as design rather than as code. The companion essay is about that.

## A language doesn't have to run the app

Configuring the app is the most valuable use, and the one CRC-Hub makes for study designs. But lighter uses are now cheap enough to justify on their own.

**Configuring the app.** Users or the team change the app's behaviour by editing the specification, without a release.

**Defining a family of apps.** David Parnas argued for designing program families in 1976,[^parnas] and Weiss and Lai's FAST process specified each member of a family in a purpose-built language.[^fast] The cost of that language usually stopped it, and that cost has gone.

**A design medium.** The language need not run at all. It can be where the developer and the genie agree what the system should do before the genie writes code, and what the code is checked against.

**Just the tests.** This may justify the approach by itself. Behaviour-driven development's Gherkin is one generic test language for every project: Given/When/Then sentences in English, matched to code by text patterns, with nothing checking that a step names something real.[^bdd] A test language built for one app's domain can only name things that exist in that domain. So a scenario is checked as it is written, a failure is reported in the domain's terms ("the order shipped before payment cleared", not "expected true, got false"), and results can be shown in whatever view suits the domain, such as a table or a timeline. Nothing in production depends on it, so it is also the safest place to start.

## Where it doesn't pay

Where the hard problem is scale, latency or a clever algorithm, the code is the design, and a language adds little. A language that configures the app is also a product inside your product, with versions and migrations, and a bad one becomes a worse general-purpose language. The lighter uses carry far less of that risk.

So ask at the start of a project or feature, before its design dissolves into the code: what is the language of this domain, and why aren't we writing in it, even if at first only the tests are?

That is DDD's own question, asked once more. Evans told us to find the language, and the tools to build it now exist. What it then does for a programmer and their genie, day to day, is the subject of [*Review the Design, Not the Code*](./review-the-design-not-the-code.md).

---

[^beck]: Kent Beck, ["Human Needs >> Genie Needs"](https://newsletter.kentbeck.com/p/human-needs-genie-needs), *Software Design: Tidy First?*, 4 December 2026. The first post in a series that takes human needs one at a time and asks what a genie that meets each would look like. Beck does not propose domain languages; this essay is my answer to the question he poses.

[^evans]: Eric Evans, *Domain-Driven Design: Tackling Complexity in the Heart of Software* (Addison-Wesley, 2003).

[^projectional]: Markus Voelter sets out projectional editing, and why it suits domain experts who are not programmers, in [*Generic Tools, Specific Languages*](https://voelter.de/data/pub/VoelterDissertation.pdf) (PhD thesis, TU Delft, 2014).

[^freon]: [Freon](https://www.freon4dsl.dev), created by Jos Warmer and Anneke Kleppe. CRC-Hub uses a fork.

[^lop]: Martin Ward, "Language Oriented Programming", *Software — Concepts and Tools* (1994); Charles Simonyi's Intentional Software; [JetBrains MPS](https://www.jetbrains.com/mps/); Martin Fowler, ["Language Workbenches: The Killer-App for Domain Specific Languages?"](https://martinfowler.com/articles/languageWorkbench.html) (2005) and [*Domain-Specific Languages*](https://martinfowler.com/books/dsl.html) (2010).

[^smf]: Markus Voelter, Federico Tomassetti and Sergej Koščejev, [*Subject Matter First*](https://subjectmatterfirst.org/), a manifesto with a public list of signatories, among them Jos Warmer, a co-creator of Freon. It argues for "toolifying the core of a domain with tailored tools", and names large, long-lived domains with regular change, such as insurance, healthcare, tax and law, as where this fits best.

[^parnas]: David L. Parnas, "On the Design and Development of Program Families", *IEEE Transactions on Software Engineering* SE-2(1), 1976.

[^fast]: David M. Weiss and Chi Tau Robert Lai, *Software Product-Line Engineering: A Family-Based Software Development Process* (Addison-Wesley, 1999). FAST stands for Family-oriented Abstraction, Specification and Translation. For product lines more broadly, Paul Clements and Linda Northrop, *Software Product Lines: Practices and Patterns* (Addison-Wesley, 2001).

[^bdd]: Dan North, ["Introducing BDD"](https://dannorth.net/introducing-bdd/), *Better Software*, 2006. Gherkin is the Given/When/Then format used by Cucumber and similar tools.
