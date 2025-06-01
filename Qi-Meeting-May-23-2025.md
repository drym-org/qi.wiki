# A Clever Substitution

***Qi Meeting May 23 2025***

**Adjacent meetings:** [[Previous|Qi Meeting May 16 2025]] | [[Up|Meeting Notes]] | [[Next|Qi Meeting May 30 2025]]

# Summary

Eutro gave an overview of a typed lambda calculus implementation that she's working on, and in particular the implementation of lambda substitution, as a similar approach could work for inlining Qi flows. We started implementing inlining in the Qi compiler, and made a lot of progress, but ran into an unforeseen issue that will require some thought.

# Background

Last week, we wrote a simple proof of concept of one way (i.e., using a free identifier table) to communicate compile-time information associated with bindings. The next step was to use such information to perform inlining of the captured syntax.

# Substitution in Lambda Calculus

Eutro showed off a typed lambda calculus implementation where she's implemented variable substitution in a lambda abstraction like so:

```
(define (substitute tcx term var value)
  (define subst-scope (make-syntax-introducer #|as-use-site?|# #f))
  (let loop ([tcx tcx] [term (subst-scope term 'add)])
    (syntax-parse term
      #:context 'substitute
      #:literal-sets {lcalc-litset}
      [(-λ x:id v)
       (define scope (make-syntax-introducer #|as-use-site?|# #t))
       ;; tcx-extend registers the type association in the type context's binding table
       (define tcx* (tcx-extend tcx (scope #'x 'add) #f))
       (define/with-syntax v* (loop tcx* (scope #'v 'add)))
       (syntax/loc this-syntax
         (-λ x v*))]
      [(-app f x)
       #:with f* (loop tcx #'f)
       #:with x* (loop tcx #'x)
       (syntax/loc this-syntax
         (-app f* x*))]
      [x:id
       (cond
         [(free-identifier=?-in-table ;; like free-identifier=? but in my table
           (type-context-bindings tcx)
           #'x var)
          value]
         [else #'x])])))
```

As part of this, she's has had to do things like maintain a table of bindings distinct from Racket's compile time environment (which keeps track of bindings), since the identifiers she's using aren't actually Racket identifiers, for reasons (no doubt good!) that only she understands. Thankfully, as we're using ordinary identifiers in Qi, we should be able do something simple resembling this without getting too fancy.

# Just Use Transformer Bindings?

But as we were getting started, Eutro had an idea to try something relatively simple that could achieve what we want.

Racket has two kinds of binding --- ordinary bindings, and _transformer_ bindings¹. When defining a flow as an ordinary binding, why not just use a corresponding transformer binding to carry the compile-time metadata we care about, instead of using a free identifier table? After all, Racket likely uses such a table to identify bindings in the expander environment anyway. We agreed that this could be a convenient, implicit — and equivalent — starting point.

It's similar to [the approach we use](https://github.com/drym-org/qi/wiki/Qi-Meeting-Oct-11-2024#resuming-deforestation-for-climate-justice) to convey through compilation a naive runtime for deforestable operations defined with [`define-deforestable`](https://github.com/drym-org/qi/blob/35d3e5a122c2b9f429a98d942622e784ae07a03e/qi-lib/list.rkt#L19-L25).

The same identifier could have two distinct bindings at phase 0 vs at phase 1. But, remembering that the same identifier couldn't be _both_ an ordinary as well as transformer binding at the same time, we realized we could achieve the illusion by having `define-flow` expand to a pair of definitions, one of an ordinary phase 0 binding (which it does today), and another, of a separate transformer binding containing the metadata we seek.

¹ Sid feels it necessary to make known here that he remains skeptical of this dichotomy on aesthetic grounds, even though he admittedly doesn't have a well-specified alternative. He fervently hopes, however, that someone clever will devise one! Pressed upon the matter, he confides that his gut feeling is that whether something is a macro or not should be a property of _expansion_, not of the _definition_.

# Encoding the Definition Site Information For the Compiler

We made the necessary changes:

```
(begin-for-syntax
  (struct flowdef (name def)
    #:transparent
    #:property prop:set!-transformer
    (λ (flowdef-instance stx)
      ;; stx is either (flow-name arg ...) or simply flow-name
      (syntax-parse stx
        [_:id (flowdef-name flowdef-instance)]
        ;; use . args instead of ... to be agnostic to the possibility
        ;; of any #%app transformers being at play
        [(id:id . args) (datum->syntax stx
                          (cons #'(#%expression id) #'args) stx)]
        [((~literal set!) _1 _2)
         (raise-syntax-error #f "set! not allowed!")]))))

(define-syntax-parser define-flow
  ...
  [(_ name:id clause:clause)
   #:with new-name (format-id #'hi "flow:~a" #'name)
   #'(begin
       (define-syntax name
         (flowdef #'new-name #'clause))
       (define new-name
         (flow clause)))])
```

After some review, we were convinced that we had correctly set up the communication of definition-site metadata to the compiler.

We ran tests to check:

```
$ make build && make test
[...]

832 success(es) 0 failure(s) 0 error(s) 832 test(s) run
832 tests passed
```

And indeed, they passed!

# Using the Information to Inline the Flow

Now, we needed to actually use the information in the compiler. We added a new compiler pass, prior to normalization (which is currently the initial pass after expansion). It was really straightforward due to the compiler registry (introduced by Dominik some time ago!). Briefly:

## Layout of Compiler Passes

The compiler is organized as a series of passes, each of which is a `syntax → syntax` transformation. More specifically, in our current ["common core"](https://github.com/drym-org/qi/wiki/Qi-Meeting-Oct-11-2024#common-core-architecture) approach, each pass consumes and produces Qi core language syntax so that they are each `Qi0 → Qi0` (except the final code generation and bindings passes, which, together, are `Qi0 → Racket`).

The passes are each in a dedicated module:

```
├── compiler
│   ├── 0010-normalize.rkt
│   ├── 0100-deforest.rkt
│   ├── 1000-qi0.rkt
│   ├── 2000-bindings.rkt
```

… and each of these passes is registered, i.e., added to the compiler registry, via a `define-and-register-pass` macro, at which time we must also indicate a numeric priority for the pass which determines where in the sequence of compiler passes it will be placed. Since we don't expect the order to change, this numeric priority is also included in the module names (as we see above), so that the order is apparent at a glance when visually scanning the files.

## Makeup of Each Pass

Each pass is typically specified in terms of two components:

1. The actual rewrite rules to be applied

2. A strategy for applying the set of rules to the input syntax

The former is typically just a function that parses the input using `syntax-parse`. For the latter, we currently support two strategies: one is to traverse the input syntax tree and apply the rewrite function to every position in the input; the other is to apply the rewrite function repeatedly until the syntax reaches a fixed point, i.e., is not further transformed through application. We could also use both strategies together (as we do for normalization).

## The New Inlining Pass

So, adding the new inlining pass was just a matter of following this same pattern and choosing an appropriate strategy.

First, we created a new module called `0005-inline.rkt`, since this pass should occur before normalization (which has priority `0010`), with the placeholder content:

```
(begin-for-syntax
  (define (inline-rewrite stx)
    stx)

  (define-and-register-pass 5 (inline-pass stx)
    (attach-form-property
     (find-and-map/qi inline-rewrite
                      stx))))
```

This defines and registers the new pass, but the rewrite function itself is just an identity transformation on syntax. `find-and-map/qi` is the "traverse input syntax" strategy which applies this identity transformation everywhere, and we can ignore `attach-form-property` as it's just [a quirk of current interaction with Syntax Spec](https://github.com/drym-org/qi/wiki/Qi-Compiler-Sync-Dec-22-2023), to ensure that we don't traverse inappropriately. If we've done things correctly, we would expect this to have no effect on Qi's overall operation, and tests should still pass.

And in fact:
```
$ make build && make test
[...]

832 success(es) 0 failure(s) 0 error(s) 832 test(s) run
832 tests passed
```

Man, first time! Things don't usually work the first time, except when Michael is involved. This prompted Sid to say that Eutro is the new (and improved) Michael! Boy, won't Michael be sad he didn't hang out with us when he had the chance, and now he's been replaced! Just kidding, Michael is irreplaceable, and we're just glad he contributes when he can, even if he doesn't always hang out with us (but we may still give him a hard time about it 😉).

## Actually Inlining

We then started to modify the pass to actually inline the flow definition we'd captured. We considered whether we would need to add fresh scopes only on the inlined form, or whether we might also need to introduce a scope on the containing form. [Qi bindings are scoped to the outermost threading form](https://github.com/drym-org/qi/wiki/Qi-Compiler-Sync-Sept-30-2022#threading-should-bind-successors), so perhaps introducing a corresponding scope on the outer form would represent this accurately? Yet, during inlining, we are really hoping that the surrounding flow doesn't have access to any of the fresh bindings in the inlined flow, as it wouldn't if it were just a flow identifier that wasn't inlined. So we felt just introducing a scope on the inlined definition should suffice.

Now, for strategy, the normalization pass, for comparison, uses the strategy of traversing the input syntax as well as rewriting it to a fixed point. For inlining, we only need to traverse the input, including traversing the freshly inlined syntax. Yet, we need to be careful, as, in the case of recursive flows like this one:

```
(define-flow factorial
  (if (< 2)
      1
      (~> (-< _ (~> sub1 factorial)) *)))
```

… doing so would lead to an infinite loop due to the occurrence of the flow-to-be-inlined within the produced syntax, each time. We'd want to avoid inlining these, somehow, and that might require a more nuanced strategy.

This is a hard problem we'll need to contend with (some variant of knapsack problem?), but for the moment we were just interested in seeing if inlining was working at all.

We implemented it this way (without handling the recursive flow case):

```
(begin-for-syntax
  (define (inline-rewrite stx)
    (syntax-parse stx
      [id
       #:declare id (static flowdef? "flow name")
       ;; def is now bound to the flowdef struct instance
       (define def (attribute id.value))
       (flowdef-def def)]
      [_ stx]))

  (define-and-register-pass 5 (inline-pass stx)
    (attach-form-property
     (find-and-map/qi
      inline-rewrite
      stx))))
```

We also moved the `flowdef` struct here so that it is "owned" by the inlining compiler pass, and `require`'d it from `on.rkt` where we originally had it, and where it is used in `define-flow`.

The tests still passed! This made some of us nervous. It would have been nice to see _something_ break so we know we're doing anything at all.

We ran a sample program through the macro stepper to see:

```
#lang racket

(require qi)

(define-flow my-flow
  (~> (filter odd?) (map sqr)))

(define-flow my-larger-flow
  (~> (map add1) my-flow (foldl +)))
```

… and discovered that the final result wasn't inlined.

```
...
   (define-values:22 (my-larger-flow)
     (let-values:23 ()
       (#%app:24
        compose:25
        (lambda:26 args:27 (#%app:28 (#%app:29 kw-helper:27 foldl args:27) +))
        my-flow
        (lambda:30 args:31 (#%app:32 (#%app:33 kw-helper:31 map args:31) add1)))))))
```

We also noticed this intermediate step:

```
  (define-values:22 (my-larger-flow)
     (let:36 ()
       (qi0->racket:36
        (thread:36
         (#%blanket-template:36 ((#%host-expression map) __:36 (#%host-expression add1)))
         (esc:36 (#%host-expression my-flow))
         (#%blanket-template:36 ((#%host-expression foldl) __:36 (#%host-expression +)))))))))

```

… and realized that, of course, since `my-flow` is just a Racket identifier when used in `my-larger-flow`, [it is considered an ordinary Racket expression](https://docs.racket-lang.org/qi/Qi_Forms.html#%28part._.Identifiers%29) (which must be function-valued) by the Qi expander, i.e., by Syntax Spec, which wraps it with `(esc (#%host-expression ...))` during expansion. So this is the pattern (rather than the flow name alone) that we need to match and then inline.

Now, ordinarily, we would be suspicious of attempting to mess with anything wrapped with `esc` (and `#%host-expression`) in the compiler, as this marks the boundary between Qi and the host language. Reaching across this boundary, ordinarily, is transgression upon another language's turf! But in the present case it may be OK since _really_, this other language is Qi even though the expander doesn't know that it's Qi, since it comes packaged in a Racket identifier. And we are doing it at the entrance to the Qi compilation pipeline as a kind of "pre-normalization" that isn't intended as a standard pattern in the compiler.

So we now modified the code to match and translate this pattern:

```
...
  (define (inline-rewrite stx)
    (syntax-parse stx
      #:datum-literals (#%host-expression
                        esc)
      [(esc (#%host-expression id))
       #:declare id (static flowdef? "flow name")
       ;; def is now bound to the flowdef struct instance
       (define def (attribute id.value))
       (flowdef-def def)]
      [_ stx]))
```

The tests still passed! This was getting suspicious.

We went through the macro stepper again and, this time, ran into this error:

```
→  [Error]

map: expected one of these literal symbols: `gen', `~>', `thread', `==', `relay', `-<', `tee', `><', `amp', `pass', `△', `sep', `and', `or', `not', `all', `any', `select', `block', `group', `if', `sieve', `partition', `try', `>>', `<<', `fanout', `feedback', `loop', `loop2', `clos', `#%deforestable', `esc', `#%blanket-template', `#%fine-template', or `#%host-expression'
  parsing context: 
   while parsing different things...
💥map

while executing macro transformer in:
(module anonymous-module racket
  (#%module-begin
   (module configure-runtime '#%kernel
     (#%module-begin (#%require racket/runtime-config) (#%app configure (quote #f))))
   (#%require qi)
   (define-syntaxes (my-flow)
     (#%app flowdef1 (t-quote-syntax flow:my-flow) (t-quote-syntax (~> (filter odd?) (map sqr)))))
   (define-values (lifted/1) (#%app void))
   (define-values (flow:my-flow)
     (let-values ()
       (#%app
        compose
        (lambda:18 args:19 (#%app:20 (#%app:21 kw-helper:19 map args:19) sqr))
        (lambda:22 args:23 (#%app:24 (#%app:25 kw-helper:23 filter args:23) odd?)))))
   (define-syntaxes:26 (my-larger-flow)
     (#%app:27
      flowdef1:29
      (t-quote-syntax:30 flow:my-larger-flow:28)
      (t-quote-syntax:31 (~> (map add1) my-flow (foldl +)))))
   (define-values:32 (flow:my-larger-flow:28)
     (let-values:33 ()
       (#%app:34
        compose:35
        (lambda:36 args:37 (#%app:38 (#%app:39 kw-helper:37 foldl args:37) +))
        (#%app:40 compose:41 (qi0->racket:42 (map sqr)) (qi0->racket:41 (filter:43 odd?:43)))
        (qi0->racket:35
         (#%blanket-template:43 ((#%host-expression map) __:43 (#%host-expression add1)))))))))
```

We broke something at last! The good news is, the inlining is working!!! ⚡️🤖💪

```
(#%app:40 compose:41 (qi0->racket:42 (map sqr)) (qi0->racket:41 (filter:43 odd?:43)))
```

The bad news is, the reason it's failing is that we're passing *surface* syntax to the compiler instead of core language syntax. That is, everything else by this point has already been expanded, but the inlined flow is still expressed in surface syntax since that's what we captured, and we are now past expansion.

Also, the fact that all tests passed in this case showed that we're now at the point where we need more tests to validate inlining behavior, or they won't be of much help to us going forward.

# Possible Fixes

## Invoke the Expander from the Inlining Pass

We could explicitly invoke the expander on the inlined syntax at this point, but it seems unusual to invoke the expander from the compiler, and introduces a dependency that wasn't there before. Yet, at least to validate end-to-end operation, we could do this and verify that it works as expected, assuming it is supported by Syntax Spec. [We do use this kind of on-demand expansion](https://github.com/drym-org/qi/blob/35d3e5a122c2b9f429a98d942622e784ae07a03e/qi-lib/flow/extended/expander.rkt#L260-L265) in Qi's expander tests, so it's possible we could use that here, as well.

## Invoke the Expander from `define-flow`

Another option is to invoke expansion on the flow at the definition site before storing it in the `flowdef` struct to begin with. Assuming the on-demand expansion in the former solution works, then we could just `provide` that externally from Qi.

It might be worth mentioning this case to Michael and Syntax Spec developers, in case broader support for something like this, analogous to Racket's `local-expand` (or maybe to `syntax-local-apply-transformer`), would be warranted in Syntax Spec.

## Something Else?

Even with the second solution that avoids introducing a dependency on the expander in the compiler, we technically still cross the `esc` boundary to perform inlining. Could there be a way to avoid this?

# Other Stuff

Dany described some neat work he's doing with manufacturing well-fitting prosthetics by analyzing CT scans, and how he's hoping to use Racket for some aspects of this.

We also discussed logic, how `call/cc` is the law of the excluded middle in disguise, propositions as types, and Racket's set of scopes model of hygiene.

# Next Steps

(Some of these are carried over from last time)

- Continue with inlining so that the inlined definition is appropriately expanded.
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

Dany, Dominik, Eutro, Sid
