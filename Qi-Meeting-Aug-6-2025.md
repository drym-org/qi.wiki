# How Deforestation Made Us Smile

***Qi Meeting August 6 2025***

**Adjacent meetings:** [[Previous|Qi Meeting July 30 2025]] | [[Up|Meeting Notes]] | [[Next|Qi Meeting Aug 13 2025]]

# Summary

We discussed progress on deforestation and some next steps on formal semantics.

# Background

We felt last week that it's a good time to return to deforestation as there are no blockers there.

With the planned exploration of alternative backends for Qi that may each entail idiosyncracies in their operation, we recently identified an increasing need to have a reference semantics for the language.

# Progress on Deforestation

A long, long time ago, we could still remember, how deforestation used to make us smile. But we knew now that we had our chance, that it was time to make those values dance, and maybe we'd be happy for a while.

But August made us affirm, that with every value Dominik transformed, there was good news on the doorstep, and we could finally take one more step.

## Full Stream Definitions

Formerly, `define-deforestable` specified only the naive semantics of the list operation, while the stream semantics was magically inferred in the compiler based on the name of the form, after complex parsing stages.

### Naive as well as Stream Semantics

Now, in Dominik's [in-progress branch](https://github.com/dzoep/qi/tree/define-deforestable-runtime), `define-deforestable` specifies *both* naive as well as stream semantics (which Michael had [identified as essential](https://github.com/drym-org/qi/wiki/Qi-Meeting-Nov-29-2024#incompatible-designs)), but so far, only for transformers.

For example, this is how `map` is now defined:

```
(define-deforestable #:transformer (map [floe f])
  #'(lambda (vs)  ; single list arg
      (r:map f vs))
  (lambda (f next ctx src)
    (λ (done skip yield)
      (next done
            skip
            (λ (value state)
              (yield (f value) state))))))
```

The first form specifies the ordinary list-based implementation of `map`, for which we simply use Racket's `map`, while the second is the stream-based implementation that's used if the code ends up being deforested (which is done when more than one such operation occurs in sequence, to avoid constructing intermediate lists). If you've been following along, you'll note that this second uses the continuation-passing style of [Qi's implementation of stream fusion](https://github.com/drym-org/qi/wiki/Qi-Compiler-Sync-Aug-11-2023#continuation-passing-style), which formerly was magically inferred in the compiler by matching the name `map`, as opposed to being explicitly defined as the stream semantics of the `map` operation, as we do here.

We felt that we could streamline the use of syntax quote (or not) later.

### Cstream Next??

As part of this work, in order to get the tests to pass, Dominik had to rename the generated stream runtime this way:

```
#:with runtime-cstream-next (format-id this-syntax "~a-cstream-next" #'name)
```

… even though it works fine without the renaming. This is because the current tests that validate deforestation in the compiler do that by [checking for the presence of the actual names](https://github.com/drym-org/qi/blob/bec8e4f2719d50401139ce6f2da52db713eb0404/qi-test/tests/compiler/rules/private/deforest-util.rkt#L24-L25) of the stream runtime functions in the generated code treated as a string!

It was the best option we could come up with at the time and suited our needs, even though we knew it wasn't a great approach. At least, the actual string-based checks were abstracted behind generic predicates, so that we could swap it out for a more sophisticated implementation down the line.

Eutro suggested that we could attach a syntax property, say `deforested`, in the deforestation pass, that we could then simply assert the presence of in these tests. We agreed this was a better approach. For now, as Dominik is undertaking significant changes to the deforestation code, we felt it would be better to add this improvement after those changes are completed, in order to avoid having a moving target.

### Unified Syntax Class for Transformers

Formerly, there were many complicated syntax classes that were necessary to parse deforestable operations in the compiler, as these operations were *Racket* syntax. But as we are now explicitly defining those deforestable operations as *Qi* forms, Dominik introduced a single, simplified syntax class to capture all the matching we'd need for transformers.

```
(define-syntax-class fst-new
  #:attributes (next f state)
  #:literal-sets (fs-literals)
  (pattern (#%deforestable name _info ((~datum floe) f-uncompiled))
           #:do ((define is (syntax-local-value #'_info)))
           #:when (and (deforestable-info? is)
                       (eq? (deforestable-info-kind is) 'T))
           #:attr next (deforestable-info-runtime is)
           #:attr state #'()
           #:attr f #`(#,(run-passes #'f-uncompiled)))
  (pattern (#%deforestable name _info ((~datum expr) n))
           #:do ((define is (syntax-local-value #'_info)))
           #:when (and (deforestable-info? is)
                       (eq? (deforestable-info-kind is) 'T))
           #:attr next (deforestable-info-runtime is)
           #:attr state #'(n)
           #:attr f #'()))
```

He felt that it would be ideal if we could avoid the duplication of metadata across these two patterns, but that it was otherwise as simple as it could be.

The name `fst-new` is just a placeholder, and we could come up with a representative name later on.

### `drop` aka `list-tail`

This "stateful" transformer [now has a stream implementation](https://github.com/dzoep/qi/blob/dde6e41a99acfa73c6401a0af5adc9a101e98b19/qi-lib/list.rkt#L95-L122). Dominik said that after the above refactorings, the actual implementation here took him only ten minutes!

### `filter-not` (Curating `qi/list`)

This too has now been deforested. Is it a form we need in `qi/list`, though?

In `racket/list`, expressing `filter-not` with `filter` would require something like:

```
(filter (lambda (v) (not (pred v))) ...)
```

or

```
(require racket/function)
(filter (negate pred) ...)
```

But in Qi, it is easily expressed in the standard language as `(filter (not pred) ...)`. So when all is said and done, it will make sense to review which `racket/list` operations would be redundant in `qi/list`, as a curated module would be more useful to users. But for now, for the purposes of deforestation architecture, implementing them all may still be useful if it helps prove the generality of our approach.

## Producers and Consumers?

Producers and consumers will gradually also be incorporated into `define-deforestable` in this way, but there are some other things there to be done first.

## Unused Code for Producers

Currently, there is still parsing code left over in the compiler for cases where `range` receives one, two, or three arguments, and in order to support fine and blanket "currying" templates (aka "vindaloo").

These were formerly necessary when `range` was a *function* (that is, it was formerly just assumed to be Racket's `range`, which we were matching literally and then deforesting) that could be partially applied to arguments. But now, `range` is a `qi/list` *macro* for which such partial application isn't defined. Additionally, now the macro itself rewrites partial specifications of range with one or two arguments into an explicit use of `range` with all 3 arguments, so that this parsing of argument specifications, too, is no longer needed in the compiler. Another change we noted in this connection is that Racket's `range` handles rationals and reals in a useful way, and we don't know if Qi's does.

Dominik pointed out all of these and said that removing the unused code here would be necessary before attempting to incorporate producer definitions in `define-deforestable`. This is his next target.

## Inadequate Testing Infrastructure

In addition to the crude "string matching" predicates in compiler deforestation tests (discussed earlier), we identified a few other avenues of improvement.

### `qi/list` Unit Tests Don't Validate Deforested Semantics

As `qi/list` bindings are Qi macros, they need unit tests like any other such forms. Yet, these unit tests test these forms in isolation like so:

```
(test-equal? "simple list"
             ((☯ (map sqr))
             (list 1 2 3))
             (list 1 4 9))
```

The compiler only deforests nontrivial (i.e., length > 1) *sequences* of such forms, so that none of these instances are deforested, and we are currently therefore only validating naive (undeforested) semantics.

### A Missing Category of Test?

In addition to the `qi/list` unit tests validating the public interface, we also have unit tests for the compiler that validate appropriate application of deforestation rules (i.e., the "cstream" tests mentioned earlier).

But what we do not have is unit tests validating that, once these deforesting rules are applied, the resulting code produces the expected result. That is to say, we do not have unit tests for the deforested/stream semantics [as far as we could tell].

### An "Integration Test" Macro for Deforestation?

Eutro floated the possibility of a new kind of test that would first expand a deforestable sequence and validate that it was, in fact, deforested. Then, it would evaluate the original, unexpanded, syntax, and assert that the result was as expected.

We sketched it as something like this:

```
(define-syntax test-it
  (syntax-rules ()
    ((_ any ...) (void))))

(test-it "name"
         (~> (filter odd?) (list-tail 2))
         (list 0 1 2 3 4 5 6 7 8 9)
         (list 5 7 9))

;; =>

(let* ((res (list #t ;; (test-deforested-something? (flow (~> (filter odd?) (list-tail 2))))
                  (lambda _ (void)) ;; (flow (~> (filter odd?) (list-tail 2)))
                  ))
       (was-deforested? (car res))
       (result (cadr res)))
  (and was-deforested?
       (equal? result (list 5 7 9))))
```

### Or Just Unit Tests for Deforested Sequences?

On the other hand, as we already have tests validating rule application in the compiler, the only thing that's really missing is the test of semantics, which we could write as unit tests of nontrivial sequences in the user-level `qi/list` tests. Something like:

```
(test-equal? "simple list"
             ((☯ (~> (filter odd?) (map sqr))))
             (list 1 2 3))
             (list 1 9))
```

In fact, looking at the test suite now for `qi/list`, we *already* have such tests, under ["combinations"](https://github.com/drym-org/qi/blob/bec8e4f2719d50401139ce6f2da52db713eb0404/qi-test/tests/list.rkt#L239-L240) in the same module! 💀

Maybe the real thing we need to do is just document these tests more prominently (e.g., at the top of the module) to indicate their purpose and especially their necessity --- every deforestable operation should be represented in combination in such a test, so that we can be sure that its deforested semantics are validated.

## Can Stream Operations Share Parametrized Runtimes?

Currently, we need to specify the naive semantics independently of the stream semantics, and, additionally, these implementations (both naive and stream) are independently specified for each operation.

Sid mentioned that it would be preferable to streamline this by either or both of:

1. Using such a parametrization to reuse stream runtimes in the compiler for each stream type (e.g., all transformers would define a parametrization of a common transformer runtime).
2. Using a common parametrization (e.g., `done`, `skip`, `yield`) to derive *both* naive and stream runtimes in the compiler.

This latter would be ideal as such a parametrization would essentially assign an *abstract* semantics for each conceptual operation, from which naive and stream implementations are derived in the compiler.

We looked at an example including just a handful of transformer implementations. Just for fun, Sid used one of the [experimental `raqit` languages](https://github.com/countvajhula/raqit) (`lang/9`) for this, which is very similar to Racket but with [tighter integration with Qi](https://github.com/drym-org/qi/wiki/Qi-Meeting-May-3-2024), and uses pattern matching by default in many defining forms.

```
#lang raqit

;; :: is `cons` (actually `list*`), and ::* is just
;; a modification to handle the "absence" of a value
;; in a common way resembling the stream implementation
(fun ::* (v vs)
  (if (void? v)
      vs
      (:: v vs)))

(fun map (f vs)
  (if (null? vs)
      null
      (let ([[: v vs] vs])
        (::* (f v) (map f vs)))))

(fun filter (f vs)
  (if (null? vs)
      null
      (let ([[: v vs] vs])
        (::* (if (f v)
                 v
                 (void))
             (filter f vs)))))

(fun filter-map (f vs)
  (if (null? vs)
      null
      (let ([[: v vs] vs])
        (::* (let ([v (f v)])
               (if v
                   v
                   (void)))
             (filter-map f vs)))))

(map add1 [1 2 3 4 5]) ;=> '(2 3 4 5 6)

(filter odd? [1 2 3 4 5]) ;=> '(1 3 5)

(filter-map {(and negative? abs)}  ; curlique flow syntax!
            [1 2 -3 -4 8]) ;=> '(3 4)

;;; Now implement the same operations using a "common runtime"
;;; and a single parameter, "yield"

(fun transformer (yield)
  (λ (f vs)
    (loop go ([f f] [vs vs])
      (if (null? vs)
          null
          (let ([[: v vs] vs])
            (::* (yield f v)
                 (go f vs)))))))

(def map2
  (transformer (λ (f v)
                 (f v))))

(def filter2
  (transformer (λ (f v)
                 (if (f v)
                     v
                     (void)))))

(def filter-map2
  (transformer (λ (f v)
                 (let ([v* (f v)])
                   (if v* v* (void))))))

(map2 add1 [1 2 3 4 5]) ;=> '(2 3 4 5 6)

(filter2 odd? [1 2 3 4 5]) ;=> '(1 3 5)

(filter-map2 {(and negative? abs)}
             [1 2 -3 -4 8]) ;=> '(3 4)
```

We felt that this was interesting but inconclusive at this stage, as the implemented transformers happen to be among the simpler ones that fit this pattern. We felt that if it could be broadened to include more transformers, especially stateful transformers like `take`, that that would give us more to go on regarding whether this is feasible.

### Reader Syntax for Flows?

Incidentally, as a next step in the Raqit experiments, Sid mentioned he would like to support reader syntax for flows, sets, dictionaries, vectors, and lists. Something like:

```
[a b c] ; unquoted list
#[a b c] ; unquoted vector
{a b c d} ; unquoted dictionary
#{a b c} ; unquoted set
☯{f g h} ; Qi flow
```

We also noted the binding collision of the `:` list* operator with the `:` match expander used in pattern matching (necessitating the use of `::` for the former). This is likely because match expanders predated the introduction of binding spaces in Racket, which enable one way to avoid this issue. Could a creative use of binding spaces allow us to wrap the existing bindings and allow them to coexist with the same name?

## Outlook on Deforestation

Dominik opined that with the new uniform layout of all of the code being in one place in `qi/list.rkt`, we could now finish all of the remaining transformers, if we want, but he may tackle some other unknowns in producers and consumers first. He suspects that consumers present the greatest unknowns at the present time, but felt that if we are as successful with consumers as we have been with transformers, the only thing that would remain in `cps.rkt` (containing the stream runtimes for every operation) in the end would be the "implicit" producer and consumer.

Currently, these implicit streams specifically translate to and from a list, but we felt that the exact form of these implicit translations would become clearer as we explore generic deforestation for sequences other than lists. The ultimate purpose of this module may very well resemble facilitating generic translation between data structures and streams (and nothing else).

In fact, as Dominik pointed out, the transformers now are already generic, as they only deal with individual values in an abstract stream, and do not encode any data structure awareness. So, in a way, "`qi/list`" is already a bit inaccurate!

# Pen and Paper Semantics

As a useful next step towards formalizing Qi's semantics, Eutro suggested that Sid write down using pen and paper his mental model of evaluation of Qi flows, as a series of small steps, each of which represents a complete and valid Qi expression. She felt that that would provide a useful reference, as the formal semantics would need to be intuitive with respect to such a mental model. She suggested looking at Racket's docs for a similar example, where Racket's execution model is elaborated by showing an expression that is evaluated inside out, with functions being applied to arguments, and expressions progressively being reduced until irreducible values are encountered (perhaps she was referring to [this section of the Racket docs](https://docs.racket-lang.org/reference/eval-model.html)). We need something analogous to this for Qi, for a flow with given input values, like this one:

```
((~> sqr (-< add1 sub1) add1) 3)
```

Eutro also advised specifically elaborating nested and conditional flows, and anything else that would be necessary to form a representative picture of flow evaluation.

Sid said that we don't have anything spelled out in this way, at present, the closest thing being the "Principles" section of the docs, specifically the bit about "there is nothing that flows." He felt that the execution model would likely resemble replacing each flow with its set of output values, at each step (i.e., "referential transparency"). He said he would take a crack at it for next time. This would likely make a worthwhile addition to the docs once we have something.

# Next Steps

(Some of these are carried over from last time)

- Implement the remaining transformers in `racket/list` for `qi/list`.
- Remove unused parsing code for deforestable forms (esp. for producers).
- Verify whether `qi/list`'s `range` works the same as `racket/list`'s `range` wrt. reals and rationals.
- Make the `qi/list` and deforestation testing approach more discoverable (e.g., by documenting the approach in the main testing module)
- Attach a `deforested` syntax property in the deforestation pass, and use it in compiler rules tests (instead of string matching).
- Incorporate producers and consumers into `define-deforestable`'s unified approach for naive/deforested semantics.
- Incorporate other transformers in the parametrization proof-of-concept to see if a runtime could be shared among all transformers.
- Review which `racket/list` forms are actually needed in `qi/list`
- Write out Qi's execution model using pen and paper.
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
