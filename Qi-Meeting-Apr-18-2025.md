# Thesis Defense

***Qi Meeting Apr 18 2025***

**Adjacent meetings:** [[Previous|Qi Meeting Apr 11 2025]] | [[Up|Meeting Notes]] | [[Next|Qi Meeting Apr 25 2025]]

# Summary

We discussed some initial challenges to the "two directions" in deforestation that we talked about last time, and compared the current architecture against the proposed changes in light of that feedback.

# Background

Last week, we talked about two proposed changes to the architecture of deforestation: introducing three core forms to represent abstract fusable stream components (`#%producer`, `#%transformer`, and `#%consumer`), and another (`#%stream`) to represent fused streams. Michael and Ben offered some initial challenges to vet the proposal against.

# Decomposing Deforestation

## Inflating the IR Should be Done with Caution

The first point was that inflating the IR without any functional difference isn't generally a good idea, as it adds complexity. We should exhibit specific examples (say, at least N=2) that would benefit from this, or we risk ending up on somewhere along the spectrum to [FizzBuzz Enterprise Edition](https://github.com/EnterpriseQualityCoding/FizzBuzzEnterpriseEdition) (to illustrate the point hyperbolically).

Qi Enterprise Edition™ does have a nice ring to it!

On the other hand, alongside asking whether more forms add complexity, we could also ask what the _natural_ number of forms is, here. Otherwise, it's possible that the same or greater complexity may manifest elsewhere (e.g., in complicated syntax classes) instead of in the core language. In that case, the latter would be preferable as it's a standard, rather than a special, kind of complexity.

We felt that, in order to be conservative, we could defer consideration of `#%producer`, `#%transformer` and `#%consumer` to a later stage, and focus on `#%stream`, for the moment.

### "N=2" Example?

We tried to come up with other examples that would benefit from the introduction of `#%stream`, and one we considered is if we ever explored alternative deforested runtimes (i.e., other than our current CPS-based fusion runtime), then it might help to have _abstract_ fusion decoupled from the actual runtime, so that the same fused stream specifications could compile to either CPS, or say, named lets or `for` loops — at the codegen stage. Yet, it's debatable whether implementing _codegen_ for the same form differently is any simpler than implementing an alternative deforestation pass. This might become clearer as we generalize deforestation to other datatypes than lists.

Still, we agreed that we didn't really have any compelling examples at this time.

But we also felt that, if the proposal eliminates special cases in the codebase in favor of standard patterns, it would make it more accessible and maintainable, and that would be a valuable outcome even if there is no functional difference or if there aren't other clients for this new core form (aside from `tap`, discussed last week).

## The Proposal Risks Complexity by Separating Deforestation Into Multiple Passes

We reviewed the operation of deforestation and noted that, currently, the output of the deforestation pass is (effectively, via `esc`) _Racket_ code. And indeed, it does its work in a single pass.

We compared that against the way in which typical Qi forms (i.e., other than deforestable forms) are compiled, and noted that the standard operation of the compiler is to deliver a _Racket_ macro called `qi0->racket`. This macro is expanded by the _Racket_ expander to produce the actual Racket code from what is still contained Qi core language code.

That is, for most forms, the Racket runtime is determined after the operation of the Qi compiler is concluded.

But for deforestation, the Racket code is already generated within the Qi compiler, at a much earlier stage, prior even to code generation.

A practical consequence could be observed in trying to debug a flow like the following:

```
(-< (~> (filter odd?) (map sqr) (foldl + 0))
    (filter even?))
```

Here, the `filter` in the former sequence would be deforested and be completely gone in the compiled output, replaced by Racket CPS code with no mention of "filter." But at the same stage of compilation, the latter `filter` would still be somewhat recognizable as the core Qi `(#%deforestable info [floe odd?])` (and arguably even more so as `(#%transformer (param ...) [floe odd?])`.

We felt that this inconsistency in stage of compilation represented a distinct source of complexity, despite the ostensible simplicity of keeping things contained within a single pass.

We concluded that while we don't know if inflating the IR is necessarily the best solution, this inconsistency in the order of compilation begs resolution.

## The Original Name of the Form Should be Preserved through Compilation

Ben also exhorted us, on Discord, to go further and perhaps preserve the original name of the form through compilation, for debugging purposes, so that the latter form here could show as `filter` when using the hypothetical `tap` debugger.

We couldn't immediately think of the right way to achieve this (and it reminded us of some other [problems we've faced before that seem simple but turn out to be hard](https://github.com/drym-org/qi/wiki/Qi-Meeting-Mar-22-2024#youll-miss-me-when-im-gone)), but we agreed it would be valuable.

## Using a Single Set of Parameters to Determine both Naive and Deforested Runtimes Might Degrade Performance

If all deforestable forms were compiled to streams, then that would, for instance, compile `map` to something like `(~> list->stream map-stream stream->list)`, which would incur the cost of conversion to and from a stream.

But what Sid had in mind here is actually being able to specify _both_ deforested and (separate) undeforested semantics using a common set of parameters.

The thinking is that _if_ there exists a set of parameters that uniquely defines "map" semantics (WLOG) for a stream runtime (which has been our working assumption), then there _also_ exists a corresponding ordinary runtime (e.g., just a loop doing structural recursion on the list) and a corresponding set of parameters that uniquely defines "map" on that runtime. Now, these two sets of parameters may not be the same. For instance, for the deforested runtime, the parameters may resemble "done" "skip" and "yield," whereas for the naive runtime, it may resemble a simple mapping function or, as a last resort, a reducing function and an initial value, as we could compile all sequence operations to a `fold` in principle (but it's likely that more natural parameters would suggest themselves given the categories of producer, transformer, and consumer). At the codegen stage, for example, `#%transformer` would generate the naive runtime, but `(#%stream (#%transformer ..))` (only hypothetically, as a singleton stream wouldn't ever actually be produced by the deforestation pass) would generate the stream runtime.

It would be entirely reasonable to accept both of these distinct sets of parameters as we iterate on the interface, but in principle, there is likely a mapping from either set of parameters to the other, so that only one needs to be specified. Just a target we can keep in mind for the (likely, distant) future!

## Using a Persistent Symbol Table Can Address the Problem of Independent Compilation

Last week, we considered two approaches  to addressing the problem of separately defined flows not being mutually compilable. Michael suggested that using a [persistent symbol table](https://mballantyne.net/macro-patterns/persistent-symbol-tabletop.html) (one implementation is [included in Syntax Spec v3](https://docs.racket-lang.org/syntax-spec-v3/stlc.html)) could allow flows defined using `define-flow` to "communicate" and facilitate mutual compilation.

One way this could be achieved is by having `define-flow` store the flow definition in a symbol table as unparsed syntax. Then, we could introduce an _inlining_ pass in the compiler that operates prior to normalization. This pass could inspect component flows for any associated symbol tables, and inline their definitions if present.

## Takeaways

We felt that we should first continue to investigate:

1. Introducing `#%stream` to represent fused streams in the core language
2. Persistent symbol tables to address independent compilation

And, assuming those go as hoped, we should next explore:

1. Decomposing `#%deforestable` into `#%producer`, `#%transformer` and `#%consumer`.
2. Compare encoding the runtimes in explicit IR parameters vs in a hidden compile-time struct.

# ARMed and x86'd

We briefly discussed the recent [performance puzzle](https://github.com/drym-org/qi/wiki/Qi-Meeting-Mar-21-2025), and the observed, and unexpected, discrepancy in performance between nested `call-with-values` and `compose`. Dominik gave us an overview of how the benchmarking library does its job in establishing this result, by running with alternating logarithmic and linear jumps in input size, for instance, 1,2,3,...,10,20,30,...,100,200,300,... ..., 1M, 2M, .... He said that with such-and-such upper bound, there are 130 distinct input sizes. Some of us wondered if he had just done a series summation in his head, Von Neumann-style, but no, it turned out he has just spent so much time with it that he knows these things by heart!

Anyway, as a wild guess, we wondered if the performance discrepancy might have anything to do with the specific architecture we are compiling to. Both Dominik and Sid have x86 Intel laptops, but Stephen has an ARM-based laptop, so he said he would run the benchmarks on his machine to see if the results were any different.

# A London Racket Meetup?

Stephen idly mused about organizing a Racket meetup in London this summer, and Eutro mentioned that they are coincidentally in the area and would be able to attend. So, it's settled! "Racket and Friends" London edition, brought to you by Stephen this summer 😜. Be there, or be square.

# Next Steps

(Some of these are carried over from last time)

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

Dominik, Eutro, Sid, Stephen
