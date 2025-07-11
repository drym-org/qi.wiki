# Inaugural Meeting of the Qi Sports Club

***Qi Meeting July 3 2025***

**Adjacent meetings:** [[Previous|Qi Meeting June 27 2025]] | [[Up|Meeting Notes]] | [[Next|Qi Meeting July 10 2025]]

# Summary

We picked a new regular time for the Qi meeting for the summer, discussed sports, and then reviewed our game plans for various in-progress Qi activities including inlining, bindings, deforestation, `qi/base`, and alternative backends.

# Background

People's schedules have been changing in recent weeks due to various summer activities.

We've hit the doldrums with inlining and are searching the horizon for signs of favorable winds.

We recently reviewed Qi's binding scope rules and made some improvements.

# Picking a New Time

We set about marking a hand-drawn calendar with "X"'s to indicate conflicts. It proved to be an efficient way to find non-conflicting times, of which the most obvious was Wednesdays, an hour later than the usual time, so we went with that!

# Qi Sports Club

We all shared our very excellent records and accolades in sports of every kind (we were always first! In an order-isomorphic sense), and agreed that a weekly sports meet is a lovely idea. Stephen is leading the charge, dressed in the green of the Australian Cricket Team, raring to go out on the turf for hockey in his competitive (actually very casual) suburban league on a warm London evening. We wished him the best of luck.

# Inlines from the Sidelines

With Eutro and Michael both away, there wasn't much hope for progress on inlining, but we discussed what options we saw and some hints of possibilities.

When play was suspended, we had identified [three possible paths forward](https://github.com/drym-org/qi/wiki/Qi-Meeting-June-27-2025#inlining-doldrums) on inlining, and each of them seemed to entail significant tradeoffs.

We felt it would really be ideal if we could continue with our initial approach of pre-expanding surface syntax at the definition site, if we could only somehow leverage Racket's two-pass expansion, instead of sidestepping it (and thereby breaking in the presence of forward references, including especially with mutually recursive definitions). Perhaps there is a way to operate *after* two pass expansion of the containing module has concluded? Or might there be a way to cooperate with it?

Dominik had a thought, to illustrate which, he shared some code he'd worked on some time ago for a CPU emulator which models registers, register arrays and other components of a CPU of a particular architecture. This code employed `require` and `provide` transformers to require and provide "registers" as bindings, while also at the same time exporting Scribble source documentation for them via `scribble/srcdoc`.

`provide` forms must resolve forward references, as they usually occur at the top of modules. In addition, they must also cooperate with `require` forms to enable the expander to resolve bindings at a stage when those bindings may not yet be available, causing control to oscillate back and forth between unresolved references and expansion of `require`d modules. Perhaps we could borrow something from this kind of "trampoline" approach, and suspend expansion in a similar way, noting the unresolved reference when it is encountered and then resuming expansion when the reference is resolved?

Dominik guessed that something like a `make-define-flow-transformer` or `make-define-flow-pre-transformer` form could potentially do for our `define-flow` form what provide transformers and pre-transformers do for `provide`.

One way of looking at it is that the "expander," such as it is, doesn't itself do any expansion. Rather, it just does the bookkeeping to determine the correct order of invocation of single step expanders, delegating control to them at the appropriate times. As an aside, Dominik confessed that he has always harbored a slight unease with respect to our use of `find-and-map/qi` in the compiler, since it deviates from this pattern by retaining control of expansion in traversing an entire syntax object, without yielding control at any point, unlike the expander which does it more cooperatively, in a sense.

This reminded Sid of a [recent discussion between Jacqueline and Ryan](https://racket.discourse.group/t/high-level-explanation-of-how-the-expanders-event-stream-is-structured/3821) shared on Discourse by Stephen, where a distinction was drawn between ordinary macros --- which simply produce a new term when invoked (which in turn is invoked by the expander) --- and "reentrant" macros which themselves invoke the expander using something like `local-expand`. The difference seems to be one of "who is calling whom," where in the former case the expander calls the macro, and in the latter, it's (in addition) the reverse --- yet another instance of inversion of control, a pattern that we have been discussing lately.

Our capture of the syntax-to-be-inlined by first expanding it on demand (via `expand-flow`) seems to make this fall into the latter category. We wondered which category `provide` transformers fall into, and whether that would have any bearing on the applicability of the approach used there for our purposes.

## Do we need benchmarks for inlining?

If inlining is intended to improve performance, should we write benchmarks for it, for instance, using the approach in `vlibench` to enable or disable the inlining pass with a test module with separate flow definitions that could be deforested when inlined, and not, otherwise?

We felt that, at least currently, the performance gains from inlining would not be not *due* to inlining but rather due to other existing performance optimizations (e.g., deforestation) for which we *do* already have benchmarks. So we wouldn't learn anything useful from inlining-specific benchmarks, and it would be better to have unit tests instead which simply validate that inlining is in fact being done, similar to our tests for deforestation.

As it happens, our tests for deforestation are somewhat hacky in that they invoke the compiler and then simply check a string representation of the resulting syntax for the presence of ingredients of CPS soup, like the word "cstream" 😂. But at least [this is hidden](https://github.com/drym-org/qi/blob/1eb98b507d8a815f6cd5e7d3ee0e93a06c4ff9f7/qi-test/tests/compiler/rules/deforest.rkt#L23-L28) behind a `deforested?` predicate that accepts a syntax object, so the abstraction is there for us to do something more clever with it. As for what that is, we don't know. But we agreed that this is more of a general problem, and we do need better testing for phase 1 aspects. But for now, we can follow a similar pattern for inlining tests.

# `try` Bindings

We recently reviewed and adjusted the scoping rules on several Qi core forms. While we're currently on the subject, as it were, we discussed yet another case where a binding would be useful: the `try` form for exception handling.

## Binding the Exception

`try` works like this:

```
(~> (3)
    (try (/ 0)
      [exn:fail? (~a "error encountered! argument: " _)]))
```

This flow encounters a division-by-zero error and then handles it, producing a string describing the error.

But what if we wanted to also indicate what the error was, in the message? We can't do that, as only the predicate receives the exception as input, while the handling flows receive the input arguments.

It would be nice if we could optionally *bind* the exception to a variable, similar to the `except Exception as e` syntax in python. We considered:

```
(~> (3)
    (try [(/ 0) (as e)]
      [exn:fail? (~a e " error encountered! argument: " _)]))
```

But we felt this syntax was confusing as it's not obvious that `as` is a `try` subform here.

Instead, we felt that supporting an optional binding clause after the exceptionable flow would be better, `(try floe maybe-binding handlers ...)`. For example:

```
(~> (3)
    (try (/ 0) (as e)
      [exn:fail? (~a e " error encountered! argument: " _)]))
```

Since the binding clause would specifically receive the exception object itself, and not the inputs, we also felt that syntax like this would be viable:

```
(~> (3)
    (try (/ 0) #:as e
      [exn:fail? (~a e " error encountered! argument: " _)]))
```

… which would distinguish it from uses of the usual `as` flow, as this would only be a syntactic subform of `try` rather than an actual flow. We felt that user feedback would help us choose the right syntax here.

## Implementing the Binding in the Compiler

Unlike `group` and `relay`, `try` doesn't currently even have a binding position in its syntax. So we first would need to implement it in the compiler.

Our current bindings pass in the compiler traverses the input syntax *by nonterminal* and rewrites any positions that match the rewrite rule. But in the case of `try`, the `(as v)` would be a *subform* of `try`, not the usual `as` form, so that our existing traversal would not traverse into it and would not rewrite it.

We considered that we could add a pattern for `try` to the syntax traversal, to handle this new binding case:

```diff
   (define (bound-identifiers stx)
     (let ([ids null])
       (find-and-map/qi (syntax-parser
+                         ;; the template is the same
+                         ;; so would be better to combine
+                         ;; as a single pattern using something like
+                         ;; ~or or ~alt
                          [((~datum as) x ...)
                           (begin
                             (set! ids
                                   (append (attribute x) ids))
                             ;; we don't need to traverse further
                             #f)]
+                         [((~datum try) flo ((~datum as) x) expr ...)
+                          (begin
+                            (set! ids
+                                  (append (attribute x) ids))
+                            ;; we don't need to traverse further
+                            #f)]
                          [_ this-syntax])
                        stx)
       ids))
```

## A Simpler Option?

Another option is, we could potentially just make the binding position in `try` a *floe* that receives the exception as (the only) input. As its result would not be used downstream (i.e., in code generation for `try`, its result would simply be ignored), its most common purpose would be to bind the exception using the *usual* `as` flow. This might be the simplest option and would avoid having to introduce a new binding case in the compiler.

## Not Binding Downstream

The binding flow for the exception *should* bind all of the handlers.

But as exceptions may or may not be triggered, analogously to `if`, we felt that neither the exception binding (as it may or may not occur) nor any of the handler clauses (which may or may not be evaluated, depending on the exception) should bind downstream.

If for some reason we would like to have the exception downstream, we can always produce it as a value in the corresponding handler flow.

# Convenient Syntax for Bindings

Currently, the `as` form only supports an explicit number of bindings, like:

```
(as v)
(as x y z)
```

We considered a few conveniences we could add on top of this basic syntax:

```
(~> (3 4 5) (as x y z))
(~> (3 4 5) (as _ _ z))
(~> (3 4 5) (as x __))
(~> (3 4 5) (as __ z))
(~> (3 4 5) (as x . vs))
```

Some of these (the last two?) may prove trickier than others to implement.

In all cases, the `as` form would *ground* the inputs, whether bound or not.

# Unblocked things we could do?

We discussed what other work is unblocked at the moment.

## `qi/base`

A `qi/base` package would reduce compilation and load times and at the same time also make use of "standard Qi" more convenient by bundling `qi/list` with `(require qi)`, and it doesn't appear to have any dependencies with other work we're doing.

We could aim to undertake this in the near future. As most of it is boilerplate copypasta, Sid volunteered to start on the initial layout offline at some point, and then bring it up for review in meetings to discuss the more interesting aspects, including what goes in `qi/base` vs what goes in separate collections.

## Deforestation

Dominik may find time to resume work on this after his battles with the bureaucracy.

## Multiple backends

This is the other big one. The main immediate obstacle here is our recent discovery of [Cassandra's binding](https://github.com/drym-org/qi/wiki/Qi-Meeting-June-20-2025#cassandras-binding).

Dominik mentioned that this could be resolved in a futures backend by changing a binding to a promise and a few other clever tricks.

But as the binding of peers in a tee junction is really just a quirk of the implementation rather than the intended design, it seems preferable if we could avoid the problem entirely, as without such peer dependencies implied by scoping rules, we felt that it would be trivial to parallelize across all backends, including futures, CUDA, or most anything else.

## Reference Semantics?

As we've run into a few practical issues stemming from a deviation of the language *in practice* from the language *in theory*, should we perhaps encode the formal semantics of Qi in something like Redex?

In the past we've talked about how having such a reference semantics would allow us to prove results like soundness, effect dependencies, define a "normal form" rigorously, and so on. This was mostly of mathematical interest and not as much of practical interest.

But Cassandra's binding is perhaps the first of many things that will become ambiguous as we explore alternative backends, and where having a reference semantics would help us see the way forward. By forcing us to be explicit about the design, writing the formal semantics could help us specify the intended behavior in all of these cases in a useful and usable way, and enable us to decide on and encode design decisions formally for future reference. All together, maybe these benefits make such an investment more compelling. It could especially help us avoid investing effort into supporting incidental --- rather than intentional --- aspects of the implementation, allowing us to invest our creativity in the most impactful endeavors.

In this connection, it will be especially helpful to keep Noah and Nia's ideas regarding category theoretic foundations for Qi in mind, as it's possible that the formal semantics would be informed by these models.

## FLOOP and Dataframes?

At the recent Racket & Friends meetup in California this past weekend, Sam P mentioned that he's made some improvements to his [dataframe library](https://github.com/samdphillips/uke?tab=readme-ov-file) to enable sharing of data across transformations of the underlying immutable dataframe representation. Jair recently mentioned that some form of data sharing could be valuable for FLOOP, so perhaps it will be useful to compare notes here. Maybe Sam could be convinced to stop by and tell us about his approach.

# Colorblind-friendly infographics

Dominik has been working on colorblind-friendly approaches to presenting information in his company, after learning some time ago of Sid's (red/green?) colorblindness. He showed some samples and Sid was very excited, as he had never seen so many colors on a page while still being able to tell them all apart.

Hopefully, Dominik will share more about these approaches in a [Trustica blog](https://trustica.cz/en/blog/) post soon.

One interesting and telling observation was that for one pair of colors, Dominik felt they were "too similar" to be easily distinguished, but Sid felt it was "pretty good." It's not that it was easy to distinguish for Sid, but that other commonly used colors are so much harder. So it seems that a shared, "same" experience of color that's "above average" (in everyday encounters with color choices in media) for a colorblind person is relatively poor for a normal-vision person!

# Qi: Top Chef Edition

Next week, we will be meeting on Wednesday (the new regular time, at least for the summer). As it's the night of the week when Stephen cooks dinner, it looks like it will be a Top Chef edition of the Qi meeting. Bring your appetites (food not included)!

# Next Steps

(Some of these are carried over from last time)

- Write phase 1 unit tests for inlining.
- Get feedback on `try` binding syntax.
- Create an issue for the general bindings syntax to get feedback on it.
- Consider defining a formal semantics for Qi using Redex.
- Start organizing `qi-lib` into `qi` and `qi/base` collections
- Invite Sam to tell us about data sharing approaches used in the `uke` library
- Fix linking of bindings issue in Qi docs.
- Ready the inlining PR to be merged and tag for code review.
- Publish `qi/class` in some form.
- Verify whether the `call-with-values` performance discrepancy exists on ARM machines, too.
- Take the next small steps on deforestation architecture.
- Define the `define-producer`, `define-transformer`, and `define-consumer` interface for extending deforestation, and re-implement existing operations using it.
- Write more reliable nonlocal benchmarks (in `vlibench`)
- Undertake a "fantastic voyage" to get to the bottom of the performance puzzle in using `compose-with-values`. [see also: [PR #191](https://github.com/drym-org/qi/pull/191)]
- Implement more fusable stream components _like_ `drop`, `append`, and `member`. [issue #118]
- Why is `range-map-car` slower against Racket following the Qi 5 release?
- Ensure (eventually) that both codegen and deforested runtimes are included in the info struct and not in the IR.
- Resolve the issue with bindings being prematurely evaluated. [issue syntax-spec#61]
- Fix the bug in using bindings in deforestable forms like `range` [issue #195]
- Write a proof-of-concept compiling Qi to another backend (such as threads or futures), and document the recipe for doing this.
- Review Cover's methodology for checking coverage (e.g. wrt. phases) [related issue: #189]
- Improve unit testing infrastructure for deforestation.
- Decide on appropriate reference implementations to use for comparison in the [new benchmarks report](https://drym-org.github.io/qi/competitive-benchmarks/) and add them.
- Decide on whether there will be any deforestation in the Qi core, upon `(require qi)` (without `(require qi/list)`)

# Attendees

Dominik, Sid, Stephen
