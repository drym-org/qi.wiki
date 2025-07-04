# La Maison qui rend fou

***Qi Meeting June 27 2025***

**Adjacent meetings:** [[Previous|Qi Meeting June 20 2025]] | [[Up|Meeting Notes]] | [[Next|Qi Meeting July 3 2025]]

# Summary

It was a short one. We caught up with the latest goings-on in the Qiverse and discussed some matters of design wrt multiple backends, and the One True model of programming, FLOOP. We also reflected on some challenges for making progress on inlining.

# Background

We recently realized that ["Cassandra's Binding"](https://github.com/drym-org/qi/wiki/Qi-Meeting-June-20-2025#cassandras-binding) introduces dependencies that may prevent parallelization of flows.

We recently have been exploring [FLOOP](https://github.com/drym-org/qi/wiki/Qi-Meeting-May-30-2025#object-oriented-qi), the One True model of programming.

We have been making a lot of progress with inlining lately, but have encountered [some tricky issues](https://github.com/drym-org/qi/pull/200).

# Thou Shalt Not Covet Thy Neighbor's Binding

We reviewed the recent discussion of "Cassandra's binding" and felt that it would be ideal to _not_ bind peers in relays and tee junctions, to preserve parallelizability with Qi backends other than functions (e.g., futures). Instead, we'd like to only bind downstream flows.

Unfortunately, it looks like we [did discuss this some time ago](https://github.com/drym-org/qi/wiki/Qi-Compiler-Sync-Sept-30-2022#binding-spec), and it is likely not possible to do with binding specs in Syntax Spec as it may entail a DAG instead of tree-structured scoping model.

If we cannot accomplish this via static checking of bindings, then perhaps we could implement runtime checks to disbar binding of peers. We did talk about this possibility of ["hybrid" static/runtime checks](https://github.com/drym-org/qi/wiki/Qi-Compiler-Sync-Nov-18-2022#declaring-scoping-rules) to ensure binding rules some time ago.

Otherwise, if that, too, proves to be out of reach, we could still be creative with the use of futures to minimize the dependency specifically to the bindings, so that in the absence of bindings they would run independently, i.e., in a fully parallel way, and if there is a reference to a binding, everything else would run in parallel up to the point when the binding is needed. There might be analogous approaches for other backends, but it would need to be done on a case-by-case basis.

A final option would be to just include stern warnings in documentation that peer binding isn't officially supported and may be disregarded with alternative backends.

# News from FLOOPland

Jair is continuing to work on board games using Flow-oriented Object Oriented Programming (FLOOP --- the One True model of programming, in case you didn't know), and is writing macros and other supporting utilities to make it seamless.

He has encountered some cases where Racket doesn't provide certain utilities as they aren't well-defined for objects in general, but they *are* well-defined in the FLOOP model. One instance of this is the need to clone objects, similar to `struct-copy`. Racket doesn't provide such a utility because not all attributes of an object may be considered clonable, and providing a generic utility would break encapsulation. But with FLOOP, it's always the case that the attributes are clonable, and this is a basic feature that's necessary to immutable operation. It could still be designed to be done in an encapsulated way, honoring traditional OOP guidelines, so that only instances themselves would be able to create clones of themselves, and it could not be done externally.

There are other minor annoyances like not always being able to use instance methods as flows (TODO: why?), which could be papered over with well-crafted macros, and Jair is currently thinking about such designs.

# Inlining Doldrums

With Eutro away this week, and no appearance of Michael, either, there was no further progress on inlining, except that we reflected on [the three options](https://github.com/drym-org/qi/wiki/Qi-Meeting-May-30-2025#our-options) that we see available to us, and how, at present, all of them have potential issues to contend with.

The discussion on the in-progress [inlining PR](https://github.com/drym-org/qi/pull/200) explains more, but in a nutshell: with expanding at definition time, we can't support mutually-recursive flows. With expansion in the compiler, we introduce complexity. With inlining pre-expansion in a context-free way, we miss the opportunity to include and reason about inlining in the rich context of the compiler.

The first option really seems the most desirable, if we could only somehow trigger on-demand expansion in the *second* pass of module expansion, so that forward references are resolvable.

In the second (and possibly third) option, we may also have some module context issues to deal with (as the PR discussion covers). Dominik pointed out that we haven't been afraid to get our hands dirty with the [low-level contract API](https://github.com/drym-org/qi/wiki/Qi-Compiler-Sync-Dec-1-2023#taking-error-messages-seriously) before, so if it came to it, we could potentially finagle a fix here that way.

"Context-free inlining" (assuming it is feasible) is the most conservative option here, but not one we are particularly excited about.

What to do?

# The Twelve Tasks of Dominix

With Stephen's help, Dominik has been navigating the pan-European bureaucracy trying to get his pre-Brexit UK diploma notarized and legalized in a post-Brexit world in accordance with various Hague conventions 😵‍💫

<div align="center">
  <a href="https://youtu.be/qRepV3mTMFA?si=L_MhmdHIhqesioQU&t=2455"> <img src="https://img.youtube.com/vi/qRepV3mTMFA/0.jpg" width=40%></a>
</div>

(see 40:55 - 50:57)

# Next Steps

(Some of these are carried over from last time)

- Expand docs on bindings.
- Write benchmarks for inlining.
- Fix linking of bindings issue in Qi docs.
- Ready the inlining PR to be merged and tag for code review.
- Publish `qi/class` in some form.
- Fix the deforestation pattern to support a leading `map`.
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

Dominik, Jair, Sid
