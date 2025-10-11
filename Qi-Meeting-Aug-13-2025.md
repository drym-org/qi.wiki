# Streamlining Producers

***Qi Meeting August 13 2025***

**Adjacent meetings:** [[Previous|Qi Meeting Aug 6 2025]] | [[Up|Meeting Notes]] | [[Next|Qi Meeting Aug 20 2025]]

# Summary

We discussed progress on improving the interface for defining stream producers, and identified next steps. We also discussed testing infrastructure, and "pen and paper" semantics for Qi.

# Background

Last week, Dominik shared progress on specifying both naive and deforested semantics when defining stream transformers. We had yet to extend the approach to other stream types, including producers.

We recently have been making preparations to describe Qi's semantics formally using Redex. At Eutro's suggestion, Sid wrote out a first draft of the semantic model using pen and paper.

# Progress on Producers

Dominik shared progress on deforestation, including significant simplification of producers:

- removing the "vindaloo" supporting argument templates in `range` (no longer needed since `range` is now a Qi form rather than the Racket function).
- removing unused attributes of syntax classes
- simplifying contracts used in validating stream inputs
- merging the various syntax classes into a common one (similar to `fst-new` for transformers)
- adding a bunch of transformers, including `rest`, `cdr`, `cddr`, etc.

Next, he plans to define the "implicit" producer (`list->cstream`) using `define-deforestable`. This is for the sake of uniformity and to avoid relying on literal matching of an otherwise artificially constructed identifier in parsing for deforestable patterns. After this is done, the only special thing about these "implicit" producers and consumers (which translate between lists and streams) is that they will be inserted during compilation whenever an explicit producer or consumer haven't been specified.

## Runtime vs Expansion Contracts

As part of this simplication, we needed some way to validate the arguments to the `range` form. Formerly, all arguments were runtime arguments received as *flow inputs*. But now, the arguments are all provided *syntactically*, either literally or as references to bindings. Since making this transition, it turns out that we are no longer validating these arguments.

We discussed that, in lieu of the ordinary runtime contracts that were being used before on the input arguments, it would be necessary to introduce new "expansion" runtime contracts that validate these inputs by first binding them via syntax templates in the defining form.

# Separate vs Unified Tests for Deforestation

Last week, we considered writing a macro that would allow writing unified deforestation tests which validate both deforestation rule application as well as deforested semantics in the same test. But upon discovering that we do have unit tests of "combinations" of stream components, we wondered whether these unified tests were really necessary.

## Are Our Existing Tests Sufficient?

We do have *separate* tests for each of these things, that is, we have tests for:

1. Naive semantics of stream operations (e.g., `map` alone used on a list)
2. Deforestation of nontrivial (i.e., length > 1) sequences of stream operations
3. Semantics of sequences of stream operations (e.g., `map` used on a list in sequence with other stream operations like `filter`)

In the third category of test above, we presume that these sequences are deforested on the basis of the second category of test.

The disconnect between (2) and (3) is *expansion* --- on their own, these tests do not guarantee that the surface syntax tested in (3) actually expands to the syntax being deforested in (2).

We do, however, have expander tests that validate the expansion of every Qi core form, including `#%deforestable`. These tests are not exhaustive in every edge case, but that's fine because in writing these tests, we felt that testing that Syntax Spec is able to correctly generate an expander from a given grammar was the purview of Syntax Spec's tests, rather than Qi's tests. We felt we only needed basic expander tests for sanity purposes, to validate that our *use* of Syntax Spec is sound, and to give us confidence in triangulating bugs in the future.

All told, then, we have tests for expansion of Qi surface syntax to core syntax, deforestation (and other transformations) of core syntax, as well as end to end evaluation of Qi surface syntax.

We agreed that these tests together do validate the behavior we care about, viz., deforested semantics.

## But Are They Convenient?

At the same time, we felt that, subjectively, testing this functionality separately did not feel as satisfying and is perhaps harder to keep up to date, and objectively, it also meant that the same flows would be written twice --- first to validate user-level stream semantics and then to validate deforestation rule application in the compiler --- and it isn't ideal to have to repeat ourselves in this way.

If the patterns to be tested *are the same* in both the compiler deforestation tests as well as the end-to-end deforested semantics tests, then, we felt, it would be better to use a common macro that could effectively do both of these things.

We wondered whether such tests should be considered "integration" tests rather than unit tests. But after discussing, we felt that they effectively are just performing these same independent unit tests and aren't doing anything additional. So, we agreed, they should be considered unit tests, and if we introduce them, they should *replace* the existing category (2) and (3) tests, instead of existing in addition to them.

One concern we discussed is that such tests would straddle multiple levels in the dependency hierarchy, as they would use both user-facing (for end-to-end testing) as well as internal (for testing expansion on its own) modules. Where should we put such tests?

Sid agreed to look into it.

# Do We Need to Curate `qi/list`?

Last week we briefly considered curation of `qi/list`. We discussed it this week and considered whether it was necessary.

On the one hand, we felt that some users of Qi may be interested in translating Racket code they've already written. For such users, having a one-to-one mapping of APIs from `racket/list` to `qi/list` would be convenient. On the other hand, there may be other users who are simply interested in processing lists with Qi, and presenting them with redundant information could confuse them, or lead to proliferation of superficially different APIs where simple and idiomatic Qi alternatives exist.

After discussion we felt that for Racket, there are considerations like backwards compatibility influencing API choices, and also compatibility with Scheme standards, and presumably other factors. These criteria seem to have led to the observed proliferation of list APIs, including even functional duplicates like `filter-not` and `remf*`. Eutro investigated and discovered that these two functions don't even share the same implementation in Racket, suggesting a different provenance.

As Qi is a different language with [different design parameters](https://docs.racket-lang.org/qi/Introduction_and_Usage.html#(part._.Relationship_to_the_.Threading_.Macro)), the considerations may be different. For instance, neither `filter-not` nor `remf*` is really needed in Qi, as we can easily do `filter (not ...)`, which is not easy to do in Racket. This makes these APIs a good design choice for Racket, but not for Qi. There are also plausible arguments that Qi's list APIs should not behave exactly the same as the Racket versions, as we considered when we discussed ["rank polymorphic Qi."](https://github.com/drym-org/qi/wiki/Qi-Meeting-Nov-1-2024#designing-for-multiple-values). Finally, these list operations are not even considered idiomatic in Racket (favoring the `for` comprehensions), but they *are* idiomatic in Qi. So Qi has to meet a higher standard in providing a good user experience here.

On this basis we felt that curating the APIs to eliminate redundancy would be beneficial as it would encourage efficient and elegant idiomiatic ways of expressing operations.

Still, it could be valuable to provide a migration guide for all `racket/list` APIs, without needing to constrain `qi/list` to match it exactly. Migrating `racket/list` code might be a common case to consider in practice, even if idiomatic Racket uses `for` comprehensions more than `racket/list`. For that matter, including guidance on migrating `for` comprehensions might also be helpful, in such a guide.

# Pen and Paper Semantics

Following Eutro's suggestion last week, Sid took a stab at formalizing Qi's execution model using pen and paper.

In his first attempt, he actually used pen and paper, and after elaborating the evaluation of a sufficiently complex and representative flow, he finally ended up at an answer that he felt quite confident of, having just gone through the execution steps in exacting detail. But when he actually evaluated the flow on a computer using Qi, it turned up a different answer! Having gone through the whole exercise on paper, and after decisively drawing a box around the answer, and getting it wrong, Sid had the uncomfortable feeling that he had failed a Qi exam!

After recovering his composure, he went through similar exercises in Emacs, elaborating representative examples for each distinctive core Qi form, which, together, should provide the kind of semantic model that Eutro had advised developing as a reference.

We discussed these and made a few modifications, ultimately ending up with this:

```
#lang racket

(require qi)

;;;; basic function identifier

;;; single value

((☯ sqr) 3)
;; --- λ ---
(sqr 3)
9

;;; multiple values

((☯ +) 1 2)
;; --- λ ---
(+ 1 2)
3

;;;; literal or produced values

((☯ (gen 3)))
;; --- λ ---
((λ _ 3))
3

;;;; threading pipeline

((☯ (~> sqr add1)) 3)
((☯ (~> (gen 3) sqr add1)))
((☯ (~> (gen (sqr 3)) add1)))
;; option A
((☯ (~> (gen (add1 (sqr 3))))))
;; option B
((☯ (~> (gen 9) add1)))
((☯ (~> (gen (add1 9)))))
((☯ (~> (gen 10))))
((☯ (gen 10)))
((☯ (gen 10)))
;; --- λ ---
((λ _ 10))
10

;;;; tee junction

((☯ (-< add1 sub1)) 3)
((☯ (~> (gen 3) (-< add1 sub1))))
((☯ (-< (~> (gen 3) add1)
        (~> (gen 3) sub1))))  ; tines may reduce in a different number of steps
((☯ (-< (~> (gen (add1 3)))
        (~> (gen (sub1 3))))))
((☯ (-< (~> (gen 4))
        (~> (gen 2)))))
((☯ (-< (gen 4)
        (gen 2))))
((☯ (gen 4 2)))
;; --- λ ---
((λ _ (values 4 2)))
(values 4 2)

;; should order of reduction be outside-in or inside-out
;; and does it matter?

;;;; amp
((☯ (>< sqr)) 2 3)
((☯ (~> (gen 2 3) (>< sqr))))
((☯ (~> (-< (~> (gen 2) sqr) (~> (gen 3) sqr)))))
((☯ (~> (-< (~> (gen (sqr 2))) (~> (gen (sqr 3)))))))
((☯ (~> (-< (~> (gen 4)) (~> (gen 9))))))
((☯ (~> (-< (gen 4) (gen 9)))))
((☯ (~> (gen 4 9))))
((☯ (gen 4 9)))
;; --- λ ---
((λ _ (values 4 9)))
(values 4 9)

;;;; relay
((☯ (== add1 sub1)) 1 1)
((☯ (~> (gen 1 1) (== add1 sub1))))
((☯ (~> (-< (~> (gen 1) add1) (~> (gen 1) sub1)))))
((☯ (~> (-< (~> (gen (add1 1))) (~> (gen (sub1 1)))))))
((☯ (~> (-< (~> (gen 2)) (~> (gen 0))))))
((☯ (~> (-< (gen 2) (gen 0)))))
((☯ (~> (gen 2 0))))
((☯ (gen 2 0)))
;; --- λ ---
((λ _ (values 2 0)))
(values 2 0)

;;;; _ identity flow
((☯ _) 1 2)
((☯ (~> (gen 1 2) _)))
((☯ (~> (gen 1 2))))
((☯ (gen 1 2)))
;; --- λ ---
((λ _ (values 1 2)))
(values 1 2)

;;;; if
;; true
((☯ (if positive? add1 sub1)) 1)
((☯ (~> (gen 1) (if positive? add1 sub1))))
((☯ (if (~> (gen 1) positive?) ; use "if*" to differentiate from `if` in Redex?
        (~> (gen 1) add1)
        (~> (gen 1) sub1))))
((☯ (if (~> (gen (positive? 1)))
        (~> (gen 1) add1)
        (~> (gen 1) sub1))))
((☯ (if (~> (gen #true))
        (~> (gen 1) add1)
        (~> (gen 1) sub1))))
((☯ (if (gen #true)
        (~> (gen 1) add1)
        (~> (gen 1) sub1))))
((☯ (~> (gen 1) add1)))
((☯ (~> (gen (add1 1)))))
((☯ (~> (gen 2))))
((☯ (gen 2)))
;; --- λ ---
((λ _ (values 2)))
(values 2)

;; false
((☯ (if positive? add1 sub1)) -1)
((☯ (~> (gen -1) (if positive? add1 sub1))))
((☯ (if (~> (gen -1) positive?) ; use "if*" to differentiate from `if` in Redex?
        (~> (gen -1) add1)
        (~> (gen -1) sub1))))
((☯ (if (~> (gen (positive? -1)))
        (~> (gen -1) add1)
        (~> (gen -1) sub1))))
((☯ (if (~> (gen #false))
        (~> (gen -1) add1)
        (~> (gen -1) sub1))))
((☯ (if (gen #false)
        (~> (gen -1) add1)
        (~> (gen -1) sub1))))
((☯ (~> (gen -1) sub1)))
((☯ (~> (gen (sub1 -1)))))
((☯ (~> (gen -2))))
((☯ (gen -2)))
;; --- λ ---
((λ _ (values -2)))
(values -2)


;;; A sufficiently rich example to try it on:

((☯ (~> sqr (-< (~> (* 3) add1)
                (~> add1 (* 2))) (if <
                                     +
                                     -) sub1)) 3)
```

This still leaves out some things like the handling of effects (and of course bindings), but we were satisfied that this was sufficient as a starting point for implementing the semantics in Redex. Eutro volunteered to take a crack at it, but said she'd most likely get to it after she finishes the "init system" for Emacs that she's working on this summer.

# Side Projects

The Qi community is a hotbed of labyrinthine rabbit holes and side projects that are "Interesting with a capital I," as we are now fond of saying. We caught up on the latest here.

## Web Development in Racket

Dominik has been exploring web development in Python lately, and he lamented that it's nowhere near as good as Racket! We were surprised to hear this, since Python has a mature web development ecosystem. But no, indeed, Dominik professed, Racket has many advantages.

For instance, in Python, you can write something basic using built-in facilities, but to extend it you are better off switching to a framework, throwing out your old implementation. And then you have to spend a lot of time trying to pick the right tools to invest in, each of dubious interoperability. But with Racket, small applications are easy to extend over time, and Racket's standard features, such as pattern matching, are helpful for parsing URLs and even for validation, without requiring special add-ons. Dominik believes that this kind of bottom-up design is the right kind of "batteries included."

## Init System for Emacs

Eutro has been working on an "init system" for Emacs, drawing inspiration from certain parts of [systemd](https://en.wikipedia.org/wiki/Systemd). She intends to implement a usable abstraction of a "unit" of configuration, which can be enabled and even disabled at will (reverting the attendant "unit-local" config changes!), or lazy-loaded only when needed. These units also entail checks of integrity that could, for instance, flag circular dependencies.

Sid asked Eutro whether she intends to take a bootstrapping approach with this framework (the way that [Git was self-hosting a few days into the project](https://en.wikipedia.org/wiki/Git)), but she said she plans to fully build out the various components and then turn on the lights at the end, as it were, like a badass. Sid expressed enthusiasm to try migrating his config over to it, whenever it's ready.

One concern Eutro expressed was that, unlike systemd, it would be difficult to parallelize this system due to Emacs being single threaded, as far as we knew. To validate this assumption, we looked up docs like normal people would do... As if! Instead, of course, Dominik and Eutro hooked up `gnudb` to running Emacs processes to introspect the threads, and on comparing notes, concurred that, in fact, although there were 6-7 threads, only one was active.

That's how you do it!

## Symex Release Imminent! Surely.

Sid has been trying to release a 2.0 version of his Emacs package, Symex, for almost two months now, but discussions with MELPA have taken longer than anticipated. Now, it's finally looking like the release will happen next week, one way or another. Sid is very much looking forward to getting the release out the door, which has been years in the making, so that he can focus on the many other very exciting rabbit holes looming on the horizon!

# Next Steps

(Some of these are carried over from last time)

- Check the syntactic arguments to `range` using contracts.
- Define the implicit producer and consumer using `define-deforestable`
- Incorporate effects and bindings into Qi's pen-and-paper semantic model.
- Implement the remaining transformers in `racket/list` for `qi/list`.
- Remove unused parsing code for deforestable forms (esp. for producers).
- Verify whether `qi/list`'s `range` works the same as `racket/list`'s `range` wrt. reals and rationals.
- Improve `qi/list` and deforestation testing by writing a macro to simultaneously test the expansion and the semantics.
- Attach a `deforested` syntax property in the deforestation pass, and use it in compiler rules tests (instead of string matching).
- Incorporate producers and consumers into `define-deforestable`'s unified approach for naive/deforested semantics.
- Incorporate other transformers in the parametrization proof-of-concept to see if a runtime could be shared among all transformers.
- Review which `racket/list` forms are actually needed in `qi/list`
- Implement DAG-like binding rules for branching forms
- Implement `try` exception binding and start a PR for review.
- Return to developing Qi's theory of effects, including accounting for binding rules.
- Write phase 1 unit tests for inlining.
- Create an issue for the general bindings syntax to get feedback on it.
- Formalize Qi's semantics using Redex.
- Start organizing `qi-lib` into `qi` and `qi/base` collections
- Invite Sam to tell us about data sharing approaches used in the `uke` library
- Fix linking of bindings issue in Qi docs.
- Ready the inlining PR to be merged and tag for code review.
- Publish `qi/class` in some form.
- Verify whether the `call-with-values` performance discrepancy exists on ARM machines, too.
- Define the `define-producer`, `define-transformer`, and `define-consumer` interface for extending deforestation, and re-implement existing operations using it.
- Review whether the deforested operations could be expressed using a small number of core forms like `#%producer`, `#%transformer`, `#%consumer`, and `#%stream`.
- Write more reliable nonlocal benchmarks (in `vlibench`)
- Undertake a "fantastic voyage" to get to the bottom of the performance puzzle in using `compose-with-values`. [see also: [PR #191](https://github.com/drym-org/qi/pull/191)]
- Implement more fusable stream components _like_ `drop`, `append`, and `member`. [issue #118]
- Why is `range-map-car` slower against Racket following the Qi 5 release?
- Resolve the issue with bindings being prematurely evaluated. [issue syntax-spec#61]
- Fix the bug in using bindings in deforestable forms like `range` [issue #195]
- Write a proof-of-concept compiling Qi to another backend (such as threads or futures), and document the recipe for doing this.
- Review Cover's methodology for checking coverage (e.g. wrt. phases) [related issue: #189]
- Improve unit testing infrastructure for deforestation.
- Decide on appropriate reference implementations to use for comparison in the [new benchmarks report](https://drym-org.github.io/qi/competitive-benchmarks/) and add them.
- Decide on whether there will be any deforestation in the Qi core, upon `(require qi)` (without `(require qi/list)`)

# Attendees

Dominik, Eutro, Sid
