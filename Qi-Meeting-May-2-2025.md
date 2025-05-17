# Test Drive

***Qi Meeting May 2 2025***

**Adjacent meetings:** [[Previous|Qi Meeting Apr 25 2025]] | [[Up|Meeting Notes]] | [[Next|Qi Meeting May 16 2025]]

# Summary

We discussed some considerations regarding inlining flows following from last week's discussion, and plans for deforestation and for Qi Enterprise Edition™.

# Background

Last week, we discussed some considerations around inlining flows. We've also been discussing the recent proposal to extend the core language by adding new forms for deforestation. Dominik has invested in a camper van to prepare for the end of the world. He's taking it on a test drive through central and southern Europe starting this week, and we were eager to see whether his WiFi would support streaming video in remote parts of the continent.

# Double Take: Bindings are Processed After Code Generation?

While reviewing the Qi compiler's handling of bindings towards understanding what needs to be done for inlining, Sid noticed that the bindings pass actually happens after code generation to Racket. Yet, the "bindings transformation" we perform within that pass rewrites to Qi code!

```
(~> flo ... (... (as name) ...))
...
 ↓
...
(esc (let ([name (void)])
       (☯ (~> flo ... (... (~> (esc (λ (x) (set! name x))) ⏚) ...)))))
```

This is a simplified description of the bindings transformation. In reality, it only introduces a single `let` containing _all_ discovered bindings, so it's a bit more clever.

At first glance, that seemed suspicious. How can the produced Qi code in the bindings step get compiled to Racket if we have already done that prior to this point?

We discussed this and recalled that, in fact, the output of code generation _isn't_ Racket code, but a Racket macro that produces Racket code from Qi code! So, even though the bindings transformation happens after code generation, as long as we only use the Qi core language in the bindings transformation, it will be correctly handled when Racket  ultimately expands the code generation macro.

# Business Plan

The first thing on the agenda was to consider a business plan for Qi Enterprise Edition™. We realized that the results of market surveys haven't yet been finalized so that putting together a business plan is premature, and we have yet to establish product/market fit for QiEE™.

# Avoiding Gensyms

In [last week's notes](https://github.com/drym-org/qi/wiki/Qi-Meeting-Apr-25-2025), we touched upon the likely need to implement some form of hygiene while inlining flow definitions, and had considered the traditional (esp. in Common Lisp) `gensyms` as a way to do that. But this time we discussed that gensyms lead to problems that can be easily avoided with the more robust modeling of scopes in the form of Racket's `make-syntax-introducer`. Eutro pointed out that this is essentially the primitive mechanism used by Racket's expander to attach formal scopes to identifiers (Matthew Flatt's [expander](https://github.com/mflatt/expander) repo provides some background here). It would allow us to preserve the names of the identifiers while at the same time gaining distinct scopes, and it would also maintain scope distinctness across module boundaries, which gensyms would not.

# Common Parametrization of Naive and Optimized Runtimes

## The Problem

Deforested semantics are one of the main benefits that Qi could provide, from a performance perspective, over Racket, due to Qi's distinct theory of optimization (still [in development](https://github.com/drym-org/qi/pull/165)) in terms of local and well-ordered effects.

Yet, despite that central status, deforestation is currently tacked on and applied specifically to lists, rather than to sequences more generally, or even to raw values treated as collections in combinators like `><` (aka "amp," which is `map` but for pure values not contained in a collection).

We provide ways to define deforestable operations, and intend for this to be extensible to user-defined operations, but the interface currently requires the specification of two distinct semantics for each deforestable operation:

1. Naive semantics, e.g., a simple iteration over the input list
2. Deforested semantics, i.e., a stream runtime specified in some way

For the former, we currently expect an actual Racket implementation to be provided in the defining form, and this implementation is carried through compilation to the code generation step by a compile-time datatype. For the latter, we currently rely on the _name_ of the operation to be mentioned in the syntax, and a hardcoded association of these names to deforested runtimes (e.g., a deforested `map`) in the compiler. We've discussed before that we want to streamline both of these to happen through just one mechanism --- either in metadata (i.e., carried by the compile-time datatype), or in "the IR," i.e., encoded literally in the syntax. Even with the IR approach used for the deforested semantics, it is currently a degenerate form as it is just a name, rather than an actual encoding of the deforested semantics in terms of some abstract stream runtime within the compiler.

Finally, these two distinct semantics are intended to be just different ways of computing the "same" operation (with effects disregarded), yet, there is no coupling between these two specifications, and a user could in principle accidentally specify naive `map` semantics and deforested `filter` semantics for the same operation, and tests may sometimes pass and sometimes fail depending on which version of the semantics happens to be used.

It would be preferable to be able to specify the semantics of the operation in common, _abstract_, terms, a specification which the compiler could then deterministically turn into naive and deforested implementations.

## On the Face of It...

This sounds like a problem to be addressed in someone's PhD dissertation, and there could be whole series of papers that could be written on the subject, whose trajectory of rabbit holes appears to exhibit a positive Lyapunov exponent. But could we conceivably chart a tenuous yet straight path through, to achieve our goals without engaging in a thorough exposition of the subject?

## Proposed Solution

One approach we have considered is to use a set of parameters that we are already using for either the naive or deforested runtime, and use that to infer an equivalent runtime of the other kind in a straightforward way.

### Parametrized Stream Runtime

For instance, as we saw some time ago in [Vincent St-Amour's writeup on stream fusion](https://www.ccs.neu.edu/home/amal/course/7480-s12/deforestation-notes.pdf), the `map` operation can be characterized using `done`, `skip` and `yield` parameters on some underlying stream (we needn't go into the details, for the moment):

```
done -> done
skip s -> skip s
yield x s -> yield (f x) s
```

And likewise, `filter` can be characterized using these parameters on the same underlying stream:

```
done -> done
skip s -> skip s
yield x s -> if f x
               yield x s
             else skip s
```

The only difference is in the `yield` parameter.

### Parametrized Naive Runtime

Let's look at naive implementations of `map` and `filter` for some inspiration:

```
(define map
  (λ (f lst)
    (let loop ([f f]
               [lst lst])
      (if (null? lst)
          null
          (let ([x (car lst)]
                [xs (cdr lst)])
            (cons (f x) (loop f xs))))))

(define filter
  (λ (f lst)
    (let loop ([f f]
               [lst lst])
      (if (null? lst)
          null
          (let ([x (car lst)]
                [xs (cdr lst)])
            (if (f x)
                (cons x (loop f xs))
                (loop f xs))))))
```

Here, the only part that's different in the two implementations is the expression that's in tail position, i.e.:

```
(cons (f x) (loop f xs))
```
vs
```
(if (f x)
    (cons x (loop f xs))
    (loop f xs))
```

Here, `f` is bound at the very beginning and does not change, but `x` and `xs` change on each iteration. If we squint a bit, these look a lot like the parameters for the stream runtime:

```
yield x xs -> yield (f x) xs
```
vs
```
yield x xs -> if f x
                yield x xs
              else skip xs
```

### An Abstract Transformer

So we could consider, for the naive case, the entire wrapping lambda except the tail-position expression to be a (naive) _abstract transformer_. Specifying the `yield` parameter, in this case, is sufficient to expand this transformer template into either a `map` or `filter` operation (it could be useful to write a proof-of-concept of this for the naive case, and then for the deforested case).

If the corresponding stream runtime for an abstract transformer also exists, as we assumed earlier, then we should be able to use the common `done`, `skip` and `yield` parameters to expand to both naive and deforested runtimes, and could intuitively convince ourselves that they compute the same sequences.

## Specify the Formal Semantics??

Although we didn't discuss this proposal (which is still just a sketch) in detail, we were wary of the need to prove that the naive and deforested semantics derived from the specification of parameters are truly equivalent.

We felt that we could do it using something like [Redex](https://docs.racket-lang.org/redex/), where once we've specified the formal semantics of an idealized Qi using Redex, we would be able to then use it to prove the equivalence of naive and deforested semantics derived from a common parameterization.

## Prove the Language Matches the Specification?

But even if we did that, we discussed that a further, separate, challenge, would be to prove that the _actual_ Qi matches the Redex specification! We would need to do this before we could form any conclusions about the true equivalence of naive and deforested semantics.

## Do We Need to Prove Anything, Though?

Although the equivalence of the two alternative semantics for each sequence operation is a mathematically interesting problem and one that is important for soundness, at the same time, by allowing users to manually enter two distinct sets of semantics for every operation, we already don't have anything resembling formal guarantees of equivalence.

So, one position could be, we need not hold the "inference of semantics from parameters" approach to a higher standard. Even without proofs, if we can reasonably convince ourselves that the two implementations are apparently equivalent (as we did earlier with `map` and `filter`), then that may suffice for our practical needs.

Of course, it's conceivable that members of the Qi community would be interested in pursuing proofs _anyway_ as a matter of intellectual curiosity (as, at times, Ben has), but it need not be a pre-requisite to implementing it (as it wasn't, in the past).

But another position could be that by allowing _users_ to explicitly write out the semantics, we avoid solving what could be a hard problem, of correctly inferring semantics from a set of parameters.

So the tradeoff is not about correctness, but about who has the _responsibility for correctness_.

It would seem to hinge on whether this is truly a difficult problem or not. It might help to come up with simple equivalences between naive and deforested runtimes like we did above, purely in terms of abstract producer, transformer, and consumer types together with a set of parameters. That might suffice to convince us intuitively that the computed streams are equivalent.

## Formally Verified Semantics as a Business Opportunity for QiEE™

But all this talk of formal verification reminded us that, nowadays, there's Big Money in formal verification, as there are certain market sectors --- in particular, finance and defense --- where formal guarantees of correctness are highly prized.

With our recent push on incubating QiEE™, we felt that, whether we feel proofs are needed or not from an engineering standpoint, we should jolly well prove All the Things, as it would put us in a good position to establish product/market fit in these promising markets. Establishing a servicable addressable market (SAM) in these sectors could form the basis of a viable business plan.

Yet, our primary problem right now, perhaps, is one of human resources, as we are a very small group working on these many compelling business opportunities. Perhaps hiring should be our first goal.

# On the Road

Dominik is currently 128 km behind his original (Emacs Org-based) itinerary. But he is camped by the shore of a lake in the Alps, so, it didn't seem as though he is too cut up about it. WiFi works great and video was not a problem, so he is entertaining the idea of extending the road trip through summer 🛣 🚐 🌄.

# Next Steps

(Some of these are carried over from last time)

- Write a proof-of-concept for using a persistent symbol table.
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

Dominik, Eutro, Sid
