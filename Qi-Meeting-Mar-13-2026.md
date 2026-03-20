# Fending Off the Duploids

***Qi Meeting Mar 13 2026***

**Adjacent meetings:** [[Previous|Qi Meeting Mar 6 2026]] | [[Up|Meeting Notes]] | Next [None]

# Summary

We made progress on streamlining the interface for defining consumers. There was some progress on category theoretic formalization of Qi.

# Background

Last week, we identified a way to make progress with streamlining the interface for defining stream consumers like `car`, `cadr`, and so on. We also considered a category theoretic formalization of Qi, but had some concerns about whether associativity holds for flows.

# Making Progress on Consumers

We started to look at the APIs in `qi/list` that are stream *consumers*. This included:

```
car
cadr
caddr
list-ref
```

… and so on.

Instead of each of these being defined using `define-deforestable`, we made a change for only `list-ref` to be defined that way, and for the others to be defined as ordinary Qi macros that expand to `list-ref`.

Naively, however, this would result in error messages mentioning `list-ref` as the source of the problem, instead of the actual form written by the user.

In order to remedy this, we had to introduce a new `list-ref2` macro as the "core form" here that would accept an additional symbolic *name* as an argument, and then each of the actual forms such as `list-ref` and `car` and so on would expand to `list-ref2` and provide the symbolic name of the API.

This felt a bit hacky, but we rationalized it as being similar to `procedure-rename` which has similar and legitimate uses for error-reporting purposes.

We noticed that errors involving `range` do blame "`range`" correctly, though the actual macro is renamed to `range` at the module level from its original name of `range2`, which itself expands to the canonical deforestable form, `range`.

We followed a different pattern for `list-ref` and the other consumers (of calling the canonical form a different name), which, assuming that passing the name of the "surface" form is necessary, appeared to save us one layer of renaming.

## Testing

We tested the error reporting by using code resembling:

```
(~> ((list 1 2 3)) (filter odd?) (filter even?) car)
```

# Plans for the De-Expander

Our "de-expander" (aka `prettify-flow-syntax`) was the ultimate "temporary solution" that ended up being not-so-temporary. It was a simple hack to construct "good enough" error messages despite surface syntactic information being lost through the stages of expansion.

And now, we discussed that in order to preserve good error reporting for `qi/list` forms and user extensions, it would make sense to incorporate the de-expander into the stream-defining APIs (like `define-deforestable`, or the higher-level `define-producer`) directly, to avoid having to keep it up to date with otherwise-independent changes in the `qi/list` module.

In one respect, this promotes the de-expander into a more central role.

But in another respect, having all logic for defining streams, including error reporting information, in one place, could help us migrate the architecture more easily in the future. In particular, we anticipate streams eventually being part of the Qi core language, and at that point, we do anticipate such information to be co-located within the form definitions, so this change anticipates, and perhaps facilitates, that design.

The current refactoring is expected to significantly simplify the use of syntax classes (e.g., `fsc-syntax`, `fsc-new`, etc.) to parse stream consumers.

However, the `define-deforested` macro, if anything, will get even more complicated before we're done. We do expect, however, that when we get to the stage of incorporating streams into the core language, this would be significantly simplified, as well.

So, with all this, maybe what we're saying is, sometimes you need to go even deeper into the rabbit hole in order to emerge from it? Yeah, let's go with that! 😅

# Are Qi Flows Associative?

In attempting to formalize Qi flows using category theory, Sid recently considered [modeling flows as functions between families of values](https://github.com/drym-org/qi/wiki/Qi-Meeting-Mar-6-2026#what-is-the-category-of-flows). But we had a concern that categories expect composition to be associative, and it was unclear whether Qi flows do in fact satisfy this requirement in the presence of effects.

Consider this flow:

```
(~> (map f) (map g) (map h))
```

Here, associativity holds if it doesn't matter which order we compose these flows in. That is:

```
(~> (~> (map f) (map g)) (map h))
```

should be equivalent to:

```
(~> (map f) (~> (map g) (map h)))
```

## Qi Identities

Now, theoretically, according to [advertised identities of the language](https://docs.racket-lang.org/qi/Principles_of_Qi.html#%28part._.Identities%29), `(~> f (~> g h))` is indeed equivalent to `(~> (~> f g) h))`, and this identity is implemented in the compiler.

## What About Effects?

But in this specific case, if the underlying functions `f`, `g` and `h` are effectful, then we know that Qi exhibits a different order of effects depending on whether the flows are deforested or not, that is, whether they are compiled as streams or as lists.

Could that impact associativity?

Consider this counterexample:

```
#lang raqit

(require (for-syntax racket/base))

(fun my-stateful-add ()
  (let ([state 0])
    (λ (num)
      (set! state (add1 state))
      (+ num state))))

(def my-inc (my-stateful-add))

;; It isn't possible to define
;; a Qi flow without a round-trip
;; to Racket
(fun my-map (vs f)
  (~> (vs) (map f)))

(~> ([1 2 3]) (map my-inc) (map my-inc)) ;=> [4 9 14]

;; my-map is *not* inlined as it crosses
;; the language boundary, involving
;; a roundtrip to Racket
(~> ([1 2 3]) (map my-inc) (my-map my-inc)) ;=> [6 9 12]
```

In fact, this appears to show something even more basic about flows — that they don't even compose in the presence of effects (since applying `(map my-inc)` independently, twice, produces the undeforested result)!

Indeed, Qi's theory of effects ([still in development](https://github.com/drym-org/qi/pull/165)) specifically treats *local* effects, and does not admit other kinds of effects. From the PR:

> *Qi guarantees that the output of execution of the compiled program is the same as that of the source program, assuming effects are local, and further, it guarantees that the effects will be well-ordered in relation to the source program.*

In particular the above effect isn't local, and so Qi considers behavior here *undefined*.

## Is Inlining Affected?

It's also worth noting that in the case of flows that are defined separately, today, they are *not inlined* at the use site. So deforestable sequences in such cases would be compiled as lists rather than as streams. Still, assuming the effects are local, we believe that composition would be well-defined, and this is a result that remains to be established in Qi's theory of effects.

So it looks like we don't need to jump to [duploids](https://blog.eutro.dev/masters-worklog/update9/) just yet!

## A Shortcut to Inlining?

While our efforts to add inlining to the compiler are still underway and had run into challenges when we last left off, one shortcut that we could advocate to ensure that flows would be inlined, is to define flows as *macros*.

Defining flows as *functions* currently (on the main branch) involves a round-trip to Racket, and technically, the handling of this boundary isn't specified in Qi's semantics beyond the basics (of passing values between the languages (e.g., `gen`), or using values defined in Racket (i.e., lambdas) as flows (e.g., `esc`)), and this remains to be specified.

But in the meantime, we could define such flows as macros, and they would always be "inlined" just in the course of ordinary Qi expansion.

```
;; defining a flow as a macro
(macro ☯(my-map f)
  (map f))

;; my-map is inlined (and deforested) as it's a macro
(~> ([1 2 3]) (map my-inc) (my-map my-inc))
```

What are the tradeoffs here? In what cases would this be unwise? Should flows always be defined as macros??

# A Design-by-contract Best Practice

Dominik pointed out a subtlety with contracts with respect to defining them at the module level vs at the definition site using `define/contract`. Conventional wisdom in the Racket community is to trust internal calls within a module and only guard the function with a contract at the module level. But usually (at least as far as Sid knew) the assumption is that this is for practical reasons of performance, rather than any deeper theoretical reason.

But Dominik mentioned that using `define/contract` has another shortcoming, in that when using such a function across a module boundary, the contract is unaware there there is a module boundary involved at all, and so the party that is blamed could end up being the providing module, since that is where the contract is defined, even if the error is actually in the use of the function by the client (i.e., the requiring module should be implicated).

So even aside from performance, it seems that a module-level contract defined with `(provide (contract-out ...))` provides the contract system with more information, enabling it to produce better error messages.

It's conceivable that the Racket compiler could detect uses of `define/contract` and attach module-level information to the contracts when they are used across module boundaries, but this doesn't seem easy to do, at least partially since contracts do not appear to be part of the [Racket core language](https://docs.racket-lang.org/reference/syntax-model.html#%28part._fully-expanded%29) that is optimized by the compiler.

# Thinking Fast and Slow

Dominik shared that in his experience projects tend to proceed in two "phases" — at times slow progress, and at other times, frantic progress. We felt that simply diving into the outstanding work might help move things along as it has been slow around here for some time. And indeed, it appears to have gotten things moving!

Many Qi contributors are currently focusing on other priorities, so contributor availability is another factor, and one which ebbs and flows over time, and may also contribute to fast and slow periods of progress.

# Next Steps

Please see [[Qi 6]].

- Incorporate the de-expander into `define-deforestable`.
- Document defining flows as macros if it's essential to take advantage of streams.
- Develop a category theoretic model for Qi (e.g., specify the objects and arrows)

# Attendees

Dominik, Sid
