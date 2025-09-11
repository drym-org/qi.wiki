# Suspended Animation

***Qi Meeting June 20 2025***

**Adjacent meetings:** [[Previous|Qi Meeting June 13 2025]] | [[Up|Meeting Notes]] | [[Next|Qi Meeting June 27 2025]]

# Summary

We fixed a bug in the `==*` form where it wasn't binding downstream flows. We surveyed other forms and fixed the binding specs for a couple of them. We also discussed the `gensym` issue with inlining across module boundaries with Syntax Spec, approaches to inlining, and the linking issue with binding spaces in Qi documentation.

# Background

Recently, Jair has been conducting pioneering explorations of the One True model of programming --- [flow-oriented (immutable) object-oriented programming](https://github.com/drym-org/qi/wiki/Qi-Meeting-May-30-2025#object-oriented-qi) (FOOOP..? FLOOP??). While engaged in these swashbuckling adventures, he ran into a bug with bindings in the `==*` form that brought him out of the flow state and into a Qi meeting to help us fix it. 😊

We recently completed a provisional implementation of inlining in the compiler, but ran into an error while inlining flows defined in different modules.

# Bindings Bugs

We started by looking into the bindings bug. As it happened, Sid [had also encountered](https://github.com/drym-org/qi/issues/194) this some time back. To summarize:

```
(~> (1 2 3) (==* (as v) _) (gen v))

scratch.rkt:10:34: v: unbound identifier
  in: v
  context...:
   #(8214886 module) #(8214995 intdef-outside) #(8214996 intdef)
   #(8214999 intdef-outside) #(8215000 intdef) #(8215046 intdef)
   #(8215051 local) #(8215052 intdef) [common scopes]
```

Whereas:

```
(~> (1 2 3) (== (as v) _ _) (gen v)) ;=> 1
```

## Scoping Rules and Binding Specs

Scoping rules for bindings are defined in the Qi expander, which is written in the [Syntax Spec](https://github.com/michaelballantyne/syntax-spec) meta-DSL. To define such rules, we write a "binding spec" for each core form specifying how bindings in subforms bind references in other subforms and subsequently expanded code. If no binding spec is provided, a default one is used.

Naively, without intervention by Syntax Spec, any Qi binding defined using `as` would bind references in the _entire_ containing flow. This is because we are using the A-normal / Lifting-lets approach to compiling bindings wherein each binding within a flow results in a `let` wrapping the entire compiled flow, and the `as` itself is rewritten to a `set!` of this containing variable. This is a degenerate case where every binding is effectively a global variable.

That isn't the default binding spec used by Syntax Spec, however, which, instead, is the opposite --- to contain all bindings to the expression in which they are defined, so that they do not bind any other expression in the flow. This conservative approach allows us to intentionally define nontrivial scoping rules for specific forms as the design of our language may suggest.

## Envisioning a Fix

Binding specs are associated with _core language_ forms. But `==*` is a _macro_. In order to address the scoping bug, we needed to study the expansion of `==*` to see which core forms are used, and what scoping rules defined on _them_ would fix the bug.

We noted that `==*` expands to `group` and `==`. The latter already has scoping rules, as we saw above. So we narrowed our approach down to adding scoping rules to the former.

As we tried to make sense of the binding spec syntax, Jair mentioned that as a starting point, if the definitions in the first flow bound the "rest" clause, it would suffice for his immediate needs, but he didn't see any reason why they shouldn't also bind the tines of the tee junction prior to that, the way `==` does.

## Binding Specs in the Expander

We began by looking at the expander (written in Syntax Spec), and the scoping rules already defined there for certain forms. Sid shared what little he knew of [expansion continuations](https://github.com/drym-org/qi/wiki/Qi-Compiler-Sync-Nov-18-2022), in the hope that it would impress and inspire the others, but everyone was only baffled instead, including Sid. We could only guess-and-check the syntax of scoping rules, at first, until we managed to piece together enough from the Syntax Spec docs and other clues that we started to make some sense of things.

Once we had an idea of what we wanted to do, we wrote a unit test to first validate the bug:

```
(test-equal? "==* binds a variable"
             ((☯ (~> (==* (as v) _) (gen v)))
             1 2 3)
             1)
```

After verifying that the test failed, we added the following "binding spec" for `group`:

```
(group n:racket-expr e1:floe e2:floe)  ; the syntax of `group`
#:binding (nest-one e1 (nest-one e2 nested))  ; the binding spec for `group`
```

This denoted that definitions in `e1` bind `e2`, and those in `e2` bind the rest of the containing `floe` (the "expansion continuation"), transitively.

We ran the tests again and they passed!

# More Binding Specs

While we were at it, Eutro noticed other suspicious binding specs, or lacks thereof, and we proceeded to identify some other forms that needed attention as far as scoping rules.

We noted that `if` conditions bind consequent expressions, but not downstream floes. We had discussed this in the past and we'd noted then that definitions in consequent floes should not bind downstream flows since they may or may not be reached, and consequently may or may not have been defined when we get to the downstream flows. But as the condition is _always_ checked, there's no reason _it_ shouldn't bind downstream flows.

We discussed that there are precedents for this in some languages, where the condition sometimes binds a variable that's used in the consequent expression.

We also later [discussed with Ben](https://github.com/drym-org/qi/pull/201) that the notion of binding "downstream" flows seems to correspond to the formal concept of being downstream in Qi's (in-progress) theory of effects, and it's likely that the same concept could be taken to found appropriate handling of effects as well as indicate appropriate binding specs. For this, it seems that "downstream" with respect to an `as` form should be defined _as if_ this form actually produced output (even though it doesn't, as it is grounded).

We proceeded to add a test for this:

```
(test-equal? "binding in `if`"
             ((☯ (~> (if (~> (as v) (gen v))
                         #true
                         #false)
                     (gen v)))
              1)
             1)
```

And then modified the binding spec for `if`:

```
#:binding (nest-one condition
                    [consequent alternative nested])
```

And the test passed! It also caused some `switch` tests to fail. We inspected those tests and revised their expectations to have conditions bind downstream flows. Formerly, no `switch` expression was expected to bind downstream.

```diff
     (check-exn exn:fail?
                (thunk
                 (convert-compile-time-error
-                 ((☯ (~> (switch [(~> sqr (ε (as v) #t))
-                                  0])
+                 ((☯ (~> (switch [#true
+                                  (~> sqr (ε (as v) #t))])
                          (gen v)))
                   3)))
-               "switch does not bind downstream")
+               "switch consequent does not bind downstream")
+    (check-equal? ((☯ (~> (switch [(~> sqr (ε (as v) #t))
+                                   0])
+                          (gen v)))
+                   3)
+                  9
+                  "switch condition does bind downstream")
```

And these passed without further changes. 👍

# A Meeting of Michaels

At about this time, there were whispers in the room that some "Michael" had joined the room. What "Michael" could it be, we wondered, for the one called Michael who was kin to us left us many moons ago to pursue his dreams of graduation, and nothing had been heard from him since. It was rumored that he was hard at work on his dissertation and also on teaching a radical new DSLs course from the ground up, and was lost somewhere deep within these labyrinths. It couldn't be *that* Michael, could it?

Well, indeed it *was* Michael himself, in the flesh, returned, having followed the `thread` forms out from those labyrinths in academia, where Dominik recently [ventured after him](https://github.com/drym-org/qi/wiki/Qi-Meeting-June-13-2025#phd-comics) and who also hasn't been heard from since. Nah, actually, Dominik is safely at the opera this week, and not (yet) doing battle with any dissertations 😉

This meant that Eutro (the ["new Michael"](https://github.com/drym-org/qi/wiki/Qi-Meeting-May-23-2025#the-new-inlining-pass)) and "OG Michael" finally got a chance to meet, and, as expected, they got into some pretty deep and subtle discussions about expansion and scoping and what have you.

It was perfect timing, as OG Michael was just in time to sign off on our new scoping rules! And he observed something important that we hadn't considered before:

## Cassandra's Binding

[**Note** (Sept 11, 2025): I meant "Pandora's Binding!" But Cassandra also works, in a way --- please see [Cassandra's Confusion](https://github.com/drym-org/qi/wiki/Qi-Meeting-Sept-3-2025#cassandras-confusion)]

The introduction of a binding relationship across component flows in a `relay` implies an evaluation order on them that was previously not there, and that means that they can no longer be parallelized!

This could certainly be a problem, since it has implications for our plans for ["alternative backends"](https://github.com/drym-org/qi/wiki/Qi-Meeting-Feb-28-2025#swappable-semantics) for Qi, specifically the plans to compile flows to futures, threads, Big Data primitives like AWS Lambdas, [and more](https://github.com/drym-org/qi/issues/116).

Yet, if it is a problem, then it _already is one_, since the relay does already encode scoping rule across component flows. So, since the proposed addition of scoping rules doesn't really make the problem _worse_, we felt it made sense to go ahead with the fixes as they are already entailed in our current approach to bindings. We can cross the bigger bridge, of implications for evaluation order, at a later stage.

# Inlining Issue

We discussed our recent approach to inlining. Michael had originally proposed using Syntax Spec's persistent symbol table for this, but when we tried that, we discovered that it expected the symbol to be an identifier defined using Syntax Spec, i.e., a DSL binding. But the definitions we were trying to inline are defined using `define-flow` which is a Racket macro producing a _Racket_ binding. So it didn't appear that we could use the Syntax Spec symbol table for this.

Michael reviewed the approach we actually ended up taking, spearheaded by Eutro, and was satisfied that it was technically equivalent, and that using Syntax Spec facilities here would not afford any additional practical advantages.

Upon further discussion, we uncovered that we would be able to use Syntax Spec symbol tables if we defined `define-flow` formally as a host interface definition form using Syntax Spec. Then, the binding would be a DSL binding, and therefore usable with the symbol table. We also realized that the binding produced in this way would likely not be tagged as a `#%host-expression` as Syntax Spec would be aware that the binding refers to a DSL form. This would therefore allow us to avoid transgressing the `esc` / `#%host-expression` boundary to accomplish inlining, and that is indeed a longer-term goal we have for inlining.

For the moment, though, we wanted to unblock merging of the inlining work in its current form before tackling these refinements. The only blocker for that was the error when inlining across module boundaries, where we were running afoul of an apparent inconsistency with `gensym`-based identifiers in Syntax Spec.

Would it be straightforward to fix that `gensym` issue with suspended host expressions?

## Suspended Host Expressions

Michael pointed out that even getting rid of the `gensym` would not solve our issue with suspended host expressions, the problem is much more fundamental. He explained that the purpose of suspended host expressions in Syntax Spec is to delay the (host/Racket) expansion of the suspended expression until a later stage of (DSL) compilation, e.g. because the suspended expression may itself escape *back* to the DSL and reference DSL variables defined within the enclosing DSL form. Expansion in Racket, however, depends on the current [*internal definition context*](https://docs.racket-lang.org/reference/syntax-model.html#(tech._internal._definition._context)), reified as a first-class [`internal-definition-context?`](https://docs.racket-lang.org/reference/stxtrans.html#%28def._%28%28quote._~23~25kernel%29._internal-definition-context~3f%29%29)—which is what's stored under the `gensym`-ed property. These are fundamentally unserializable: they can include arbitrary Racket values using `define-syntax`. Therefore we fundamentally cannot persist the syntax of a partially-expanded Qi expression which contains `#%host-expression`s.

Michael pointed out another issue, where our current approach of expanding the Qi form immediately in `define-flow` breaks mutual recursion between macros and definitions (example [here](https://github.com/drym-org/qi/pull/200#issuecomment-2993724839)). Racket ordinarily expands internal definitions as described [here](https://docs.racket-lang.org/reference/syntax-model.html#(part._intdef-body)). In particular:

- Forms which expand to `(define-values (id ...) expr)` *defer* the expansion of `expr` (to a "second pass"), so they are not expanded immediately, but bindings are already created for the `id ...`.
- Forms which expand to `(define-syntaxes (id ...) expr)` expand and evaluate `expr` immediately, installing the results as transformer bindings in `id ...`.

Our current inlining approach of expanding `floe` immediately in `(define-flow id floe)` thus expands `floe` much earlier than before!

Michael and Eutro discussed possible solutions for this. One approach would be to have `(define-flow id floe)` expand to some `(define id effectfully-expanding-expr)`, where `effectfully-expanding-expr` expands `floe` and mutates the `flowdef` during the second-pass expansion to hold the expanded `floe`. This correctly expands `floe` late enough that all the transformer bindings have indeed been evaluated. However, this does not work at the module-level, because `require`-ing a compiled module does not re-expand it, so the `flowdef` would never be mutated. Another approach, which works at the module level, would be to insert the effectful expansion using [`syntax-local-lift-module-end-declaration`](https://docs.racket-lang.org/reference/stxtrans.html#%28def._%28%28quote._~23~25kernel%29._syntax-local-lift-module-end-declaration%29%29), which *would* be evaluated by `require`. However this approach does not, of course, work for internal definition contexts, because it only works with `module` forms. It may be possible to combine the two approaches, and choose depending on the current definition context, but Michael has not implemented this in Syntax Spec (yet?).

## (In) Lining Things Up

As handling "suspended host expressions" was actually going to be quite challenging and is at present unsolved, for the moment, we felt it would be best to just restrict our inlining to only operate within a module.

In practice, using flows defined across module boundaries is likely to be fairly common, so it would of course be valuable to aim to do that eventually, but for the moment, inlining within a single module captures a common case, so it's still valuable to merge that.

We felt that the steps that we could take next week would be:

1. Restrict inlining to a single module
2. Merge the PR
3. Translate the implementation to use Syntax Spec facilities to avoid transgressing `#%host-expression`

It would also be valuable to demonstrate the improvement using benchmarks, ideally in a rigorous way using `vlibench`. Dominik might have some ideas on this.

# Confusing Links in the Docs

Jair pointed out that the docs on bindings are fairly brief and don't cover all cases, and that it may be worth expanding now that we are improving this aspect of the language.

We also discussed the longstanding annoyance with Qi's docs, generally, where most of the bindings are either unlinked, or linked to unrelated Racket bindings of the same name, instead of the actual Qi bindings they are talking about!

The main problem here is that Qi's bindings are defined in a specific binding space (the `'qi` binding space) rather than the default one used by Racket, and this, last we checked, wasn't yet well-supported by Scribble. But Eutro suspects that there _is_ a way to indicate a different binding for an identifier for the purposes of linking, which supports specifying a binding space. She plans to look into it as she recently fixed a similar (indeed, more complicated) issue with the [r16 docs](https://docs.racket-lang.org/r16/index.html#%28def._%28%28lib._r16%2Fscribblings%2Ffake-trick-environment..rkt%29._string-args%29%29), which required creating a "fake" trick environment to hold bindings that aren't actually defined statically by r16 in a way that could be referenced in documentation.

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

Eutro, Jair, Michael, Sid
