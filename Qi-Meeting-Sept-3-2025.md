# Two Bugs for the Price of One

***Qi Meeting September 3 2025***

**Adjacent meetings:** [[Previous|Qi Meeting Aug 27 2025]] | [[Up|Meeting Notes]] | [[Next|Qi Meeting Sept 18 2025]] [missing notes: Sept 10]

# Summary

We investigated a bug reported by Sam related to the use of bindings with `qi/list`. We caught up with the latest updates on streamlining the deforestation API for stream consumers and discussed some new observations about handling lists vs improper lists.

# Background

Sam reported a bug when using bindings together with `qi/list`.

Dominik recently improved the deforestation API for transformers and producers, and has now moved on to consumers.

# Qi/List and Bindings

Sam has been working on [Uke and Machete](https://docs.racket-lang.org/uke/index.html), libraries for working with dataframes. Upon using a fairly ordinary functional pipeline processing a list, he ran into a "duplicate identifier" error. He provided the following minimum (not) working example:

```
#lang racket

(require qi qi/list)

(~> (0)
    (as x)
    (range 0 x)
    (map (+ 1)))
```

… and [shared his findings](https://github.com/drym-org/qi/issues/203).

## Looking at the Expansion

Walking through the expansion using the macro stepper showed that these duplicate bindings were being introduced at this step:

```
(qi0->racket
 (thread
  (as x:18)
  (esc
   ((lambda (proc) (lambda () (proc 0 x 1)))
    (contract
     (->* (real?) (real? real?) any)
     (range->cstream-prepare
      (lambda (state) (define cstate (inline-consing state ())) cstate)
      (cstream-next->list
       (inline-compose1
        [map-cstream-next
         ((let ()
            (qi0->racket (#%blanket-template ((#%host-expression +) __ (#%host-expression 1))))))
         '(~> (as x:18) (range:23 0 x 1) (map:24 (+ __ 1)))
         '#(#<path:/Users/siddhartha/work/qi/qi-lib/threading.rkt> 21 13 703 15)]
        range->cstream-next)
       '(~> (as x:18) (range:23 0 x 1) (map:24 (+ __ 1)))
       '#(#<path:/Users/siddhartha/work/qi/qi-lib/threading.rkt> 21 13 703 15)))
     '(#%deforestable
       range:23
       info:26
       (expr (#%host-expression 0))
       (expr (#%host-expression x))
       (expr (#%host-expression 1)))
     '(~> (as x:18) (range:23 0 x 1) (map:24 (+ __ 1)))
     #f
     '#(#<path:/Users/siddhartha/work/qi/qi-lib/threading.rkt> 21 13 703 15))))))

→  [Macro transformation]

(let ([x:18 undefined] [x:18 undefined] [x:18 undefined] [x:18 undefined])
  (qi0->racket
   (thread
    (thread (esc (λ (x4:19) (set! x:18 x4:19))) ground)
    (esc
     ((lambda (proc) (lambda () (proc 0 x 1)))
      (contract
       (->* (real?) (real? real?) any)
       (range->cstream-prepare
        (lambda (state) (define cstate (inline-consing state ())) cstate)
        (cstream-next->list
         (inline-compose1
          [map-cstream-next
           ((let ()
              (qi0->racket (#%blanket-template ((#%host-expression +) __ (#%host-expression 1))))))
           '(~>
             (thread (esc (λ (x5:22) (set! x:18 x5:22))) ground)
             (range:23 0 x 1)
             (map:24 (+ __ 1)))
           '#(#<path:/Users/siddhartha/work/qi/qi-lib/threading.rkt> 21 13 703 15)]
          range->cstream-next)
         '(~> (thread (esc (λ (x6:25) (set! x:18 x6:25))) ground) (range:23 0 x 1) (map:24 (+ __ 1)))
         '#(#<path:/Users/siddhartha/work/qi/qi-lib/threading.rkt> 21 13 703 15)))
       '(#%deforestable
         range:23
         info:26
         (expr (#%host-expression 0))
         (expr (#%host-expression x))
         (expr (#%host-expression 1)))
       '(~> (thread (esc (λ (x7:28) (set! x:18 x7:28))) ground) (range:23 0 x 1) (map:24 (+ __ 1)))
       #f
       '#(#<path:/Users/siddhartha/work/qi/qi-lib/threading.rkt> 21 13 703 15)))))))

while executing macro transformer in:
(#%app (flow:29 (~>:30 (as x) (range 0 x) (map (+ 1)))) 0)

```

We noted the repeated presence of syntax like this:

```
'(~> (as x:18) (range:23 0 x 1) (map:24 (+ __ 1)))
```

This appeared to be the ["de-expanded" syntax](https://github.com/drym-org/qi/wiki/Qi-Meeting-Mar-22-2024#youll-miss-me-when-im-gone) that was being attached to each deforested form in order to facilitate readable error messages.

It appeared that the `find-and-map/qi`-based traversal that identifies bindings in the source syntax was traversing into this syntax and repeatedly detecting bindings named `x`. This leads to the construction of a lifted `let` containing all of these duplicated `x`'s, leading to Racket's complaint about `duplicate identifier`.

## Solutions?

We had identified some possible solutions with Sam on Discord, and discussed them further:

### A. Deduplicate the collected identifiers

One option was to deduplicate the collected identifiers in `wrap-with-scopes` before adding the corresponding binding clauses in the lifted `let`.

We felt that this might work but would likely mask the real issue causing the duplication in the first place.

### B. Modify the `find-and-map/qi` traversal

Another option was to extend the `find-and-map/qi` traversal so that it avoids traversing certain forms — in this case, we would need it to avoid traversing `quote`.

This would end up fixing the issue for both `bound-identifiers` (which traverses and finds bindings) as well as `rewrite-binding` (which traverses and rewrites them to `set!`).

Yet, `find-and-map/qi` is designed with the expectation that it is traversing Qi core language syntax, and `quote` isn't a core form, so this option adds complexity.

Sam had also reported trying this approach but with `esc` instead — this seems better as `esc` is indeed a core form, and more in line with what `find-and-map/qi` expects to receive. Currently, it doesn't avoid traversing into this because it avoids the more general `#%host-expression`, which is included in the expansion of *any* Qi form that contains a Racket position, e.g., both `esc` as well as `gen`.

But the present `esc`aped syntax is being introduced in the compiler after expansion has already been done.

We seem to be running into a lot of these problems, lately!

Unfortunately, Sam reported that this led to a different error, "`identifier used out of context`" (which it turns out is also encountered if we simply deduplicate the identifiers, i.e., in solution A).

### C. Expand on-demand the generated `esc`

We could expand the `esc` in the compiler after generating it, so that `#%host-expression` is inserted into the syntax (which is done by Syntax Spec).

This would introduce a retrograde dependency of the compiler on the expander.

#### Cassandra's Confusion

At one point, Sid referred to introducing such a dependency as a "Cassandra's box," and upon being questioned by Beatrice, it emerged that he has been confusing Cassandra with *Pandora* this whole time! ["Cassandra's binding"](https://github.com/drym-org/qi/wiki/Qi-Meeting-June-20-2025#cassandras-binding) — intended to mean a can of worms, a small thing that leads to big problems later on. But "Cassandra" could still work, if we think of it as a prophesy of doom that we underestimate due to its seeming a small thing 😝

### D. Wrap the produced deforested syntax with `#%host-expression`

This was the simplest option. As it has a small footprint and doesn't introduce any new foundational patterns, we felt that introducing this change would be mostly harmless, and decided to try it.

We required the "private" `#%host-expression` from Syntax Spec (in `private/runtime/compile`) and wrapped the `esc`aped syntax produced in the deforestation pass with it.

Our assumption was that `#%host-expression` is just a Racket macro that trivially expands to its contained expression, but we soon discovered that it's evidently cleverer than that.

Running the example now produced the "out of context" error that Sam had encountered. After studying the expansion in the macro stepper, we noticed that the identifiers in `qi/list` forms did not have the right scopes attached to it.

In other, non-`qi/list`, cases that we looked at, resembling this:

```
(~> (as v) (esc (λ ... reference to v ...)))
```

… host expression references wrapped with `#%host-expression` didn't have the right scopes all through expansion, and then magically, at the last step, `#%host-expression` would expand and attach the correct scopes that it had evidently been secretly carrying along the entire time!

The difference between these two cases is that `qi` forms are typically expanded by Syntax Spec, but `qi/list` forms are expanded using the special machinery of `define-deforestable` and `op-transformer` before being handed off to Syntax Spec.

So really, in the end, this is two bugs. Fixing one (the duplicated identifier) just uncovers the other (improper scopes).

## What to do?

The reason things are broken is due to the special expansion machinery we are using for `qi/list` forms, which evidently doesn't account for something that Syntax Spec does in its normal expansion flow. The reason our fix didn't work is that we don't have the same set of scopes available when we are generating the fused expression in the Qi compiler as Syntax Spec has during expansion.

In the end, none of these options seemed viable.

The current best (yet ugly) workaround is to find a way to use *Racket* bindings when using `qi/list`. For example:

```
(let ([x (void)])
  ((☯ (~> (esc
           (λ (v)
             (set! x v)))
          ⏚
          (range 0 x)
          (map (+ 1))))
   5))
```

## How Does QiEE Solve This?

Including streams in the Qi core language would resolve this, as the `qi/list` forms would be ordinary Qi macros (e.g., defined using `define-qi-syntax-rule`) that expand to ordinary (new) core Qi forms. They would fit into the ordinary expansion and compilation pipeline that Syntax Spec was designed for, without requiring special cases, and the bindings would be handled correctly as a matter of course.

# Consumers Should Be Easy 😎

Recently, Dominik casually suggested that now that producers and transformers were on a good path, consumers should be pretty straightforward to tackle. This is the third and last step necessary to streamline the deforestation pipeline so that definitions are self-contained, which will support further interface improvements down the line (such as defining custom stream operations using `define-producer` and `define-transformer`).

After only looking at it for an hour, Dominik concluded that it was going to be a lot more work than anticipated. He said that, when all's said and done, things are going to be very simple, but getting there is going to be quite hard.

So these did turn out to be "famous last words," after all, as Ben had joked on Discord that they might be!

## Challenges

Although there is only one attribute to refactor (compared with several for producers), there are many more consumers than there are producers, and there is currently a lot of code duplication across the various `ca*d*r` forms, among others.

The `define-deforestable` macro-defining form has also gotten more complicated, but that is intentional, as it only needs to facilitate the refactor at this time, and its actual definition can be simplified at the end when the refactor is complete.

It appears that the core interface for consumers could be unified to just involve just specifying appropriate `next`, `ctx`, and `source` parameters (which define the operation, and include source syntax and location information for error reporting purposes, respectively) for each operation, but it's necessary to somehow separate this core interface from the actual arguments expected by each operation, which can vary widely.

## Cons pairs vs Lists

Regarding the duplication in the `ca*d*r` forms, last week we had discussed [potentially using ordinary Qi macros](https://github.com/drym-org/qi/wiki/Qi-Meeting-Aug-27-2025#macros-within-macros) for all the `ca*d*r` variants as a way to avoid that, rewriting them at the expansion stage to uses of `list-ref`, and potentially evaluating the need for mutual optimization between the two in the *Racket* compiler rather than the Qi compiler.

Upon further discussion, it emerged that, in fact, the relationship of Racket's `list-ref` to the `ca*d*r` forms is somewhat inverse of what it would be in Qi, as the latter operate on `cons` pairs but the former operates on pure lists, a more specialized data structure. Therefore, compiling one to the other may not be as straightforward as one might expect.

In Qi, we discussed whether it would make sense to *avoid* the distinction between these two data structures. Perhaps Qi should only deal in lists, and not worry about cons pairs (as Clojure does)? Or perhaps the reverse, and consider everything to be a cons pair (as Racket does)?

This didn't seem viable, as in the Racket ecosystem, there *are* cases where we need to take the `car` of a simple pair, or where we might process an improper list (with non-null tail), even though this may be an antipattern. Jacqueline, among others, has expressed strong views on the subject on Discord in the past, saying, "💕 improper lists were a mistake 💕," and even going so far as to suggest, "they should be banished to the shadow realm."

But if we want to support both data structures, it presents some problems to be reckoned with, because a cons pair isn't formally a stream, as it doesn't have a well-defined head and tail (since `cdr` isn't necessarily a pair). This could lead to special cases if it is handled as part of our core stream runtime, and is why, presumably, Clojure doesn't support them. Therefore, for our goal to support both kinds of operations, it would likely make sense to carefully distinguish them within the Qi compiler in some way so that they are handled differently, or even provide separate APIs for these separate data structures.

If we consider only lists to be streams, we could rely on users using Racket's `car` for pairs, providing a note to the effect in the documentation. For example:

```
(require qi qi/list)

(~> ((1 . 2)) (esc car)) ;=> 1
```

Otherwise, to have separate APIs, we could provide only `first` and `rest` in `qi/list`, and *not* provide `car` and `cdr`. This mirrors the pattern in `racket/list`, as Racket's `first` and `rest` already do not support improper lists. This leaves it to users to use Racket's (pair-oriented) `car` and `cdr` if they so desire, without requiring `esc`, and seems the more user friendly option, while also being formally correct. As a bonus, it would also resolve some of the code duplication issues encountered with consumers.

```
(require qi qi/list)

(~> ((1 . 2)) car) ;=> 1
```

```
(require qi qi/list)

(~> ((1 . 2)) first) ;=> error
```

This distinction between lists and simple pairs (including improper lists) was an Interesting thing we hadn't thought of before, and we will need to think carefully about this in our designs, going forward.

# Editor Wars

We realized that Ben and Sid are the only Vimmers in the Qi community that we know of. Beatrice and Dominik use Emacs, Michael and Sam use DrRacket, and we don't know about other folks. Sid usually uses Evil mode (Vim emulation) in Emacs, though. Despite the various editor "holy wars," the three of us realized our own perspective on editors was very inclusive. We agreed that you shouldn't make a big fuss about tools — use any editor you like, as long as it's Emacs 😉.

# Top Chef, Etc.

Beatrice made a honey lemon ginger tea infusion, a tried and true sore throat remedy. 🍵

Dominik is now officially a grad student! 🧑‍🎓

Sid finally merged and low-key [released Symex 2.0](https://github.com/drym-org/symex.el). 🐿

Ferdinand was sick earlier in the week, and just to prove he was feeling better, decided to climb a tree. It was probably the first one he's climbed in 14 years, back when he was a wild cat in his prime in the marshes of the [Sunnyvale Baylands](https://www.google.com/search?q=sunnyvale+baylands). Though the old bones were creaky, it was obvious he had climbed a tree or two in his day.

<div align="center">
  <img alt="ferdy-climbs-a-tree" src="https://github.com/user-attachments/assets/3acfd29b-8955-49d5-ab32-a733ae0fb98d" width=20%/>
</div>

# Next Steps

(Some of these are carried over from last time)

- Develop a backwards-incompatibility migration tool using Resyntax, to be used in the next Qi release.
- Follow up on whether `qi-macro` should be subtypable (e.g., for Uke/Machete).
- Write a proof-of-concept for implementing code generation from abstractions of "flow" and "connective tissue" that are set by a context parameter.
- Come up with a good way to validate the syntactic arguments to `range` using contracts.
- Define the implicit consumer using `define-deforestable`
- Incorporate effects and bindings into Qi's pen-and-paper semantic model.
- Implement the remaining producers in `racket/list` for `qi/list`.
- Implement the remaining transformers in `racket/list` for `qi/list`.
- Verify whether `qi/list`'s `range` works the same as `racket/list`'s `range` wrt. reals and rationals.
- Improve `qi/list` and deforestation testing by writing a macro to simultaneously test the expansion and the semantics.
- Attach a `deforested` syntax property in the deforestation pass, and use it in compiler rules tests (instead of string matching).
- Incorporate consumers into `define-deforestable`'s unified approach for naive/deforested semantics.
- Incorporate other transformers in the parametrization proof-of-concept to see if a runtime could be shared among all transformers.
- Review which `racket/list` forms are actually needed in `qi/list`
- Implement DAG-like binding rules for branching forms
- Implement `try` exception binding and start a PR for review.
- Return to developing Qi's theory of effects, including accounting for binding rules.
- Write phase 1 unit tests for inlining.
- Create an issue for the general bindings syntax to get feedback on it.
- Formalize Qi's semantics using Redex.
- Start organizing `qi-lib` into `qi` and `qi/base` collections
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

Beatrice, Dominik, Sid
