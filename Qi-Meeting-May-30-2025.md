# OOPs, I Did It Again

***Qi Meeting May 30 2025***

**Adjacent meetings:** [[Previous|Qi Meeting May 23 2025]] | [[Up|Meeting Notes]] | [[Next|Qi Meeting June 13 2025]]

# Summary

Jair demoed a lightweight ["`qi/class`"](https://github.com/jairtrejo/solus) adapter he has written to facilitate using Qi seamlessly with Racket classes, and exhibiting an object-oriented style with certain interesting features, including immutability, but also unusual use of modeling classes.

We also resumed our work on inlining in the compiler, and got it to work! We also discovered a potential bug in Syntax Spec 🦟

# Background

Jair has been teasing us for some time saying he has been using Qi with Racket classes in a cool way and enjoying the experience.

Last week, we made a lot of progress on inlining separately-defined flows, but ran into a difficulty where the captured flow definition was expressed in surface syntax but was being inlined in already-expanded flows where we can only work with core syntax, and this was causing a parse error.

# Object-Oriented Qi!

For a pointfree language espousing immutability, Qi seems to attract a lot of folks who are fond of using the paradigm in highly stateful settings. First, we had [Actor Basic](https://gitlab.com/racketeer/actor-basic-example). And now, "qi/class."

First, Jair was quick to clarify that he is not doing _object-oriented Qi_ (as Sid has been promoting it) but object oriented programming _with_ Qi --- what we could call "Flow Oriented Object Oriented Programming," or *FLOOP*.

## The Basic Idea

The basic paradigm that Jair has implemented is that objects are fed as values to flows that are seemingly tacit method calls. In this respect, it is similar to "method chaining" (or what Pharo calls ["message cascades"](https://eng.libretexts.org/Bookshelves/Computer_Science/Programming_Languages/Book%3A_Pharo_by_Example_5.0_(Ducasse_Zagidulin_Hess_and_Chloupis)/05%3A_Understanding_Message_Syntax/5.06%3A_Cascaded_Messages)) in the "fluent" style of programming. The key difference is that the result of each flow (method) isn't to mutate the object but to produce _a fresh object_ instead.

This allows the flow to leverage object-orientation but operate under the usual assumptions of immutability. It translates use of objects into the flow-oriented paradigm in a natural way.

Jair reports the experience to be pleasant and seamless, with the main theoretical drawback being the performance cost from fresh allocation of each object.

For now, he's more interested in honing the design to best express the applications that he's working on, and revisit later whether there are optimizations that we could do to improve performance.

## The Application

Jair started writing the `qi/class` adapter layer to implement a series of board games. He's started with "Solus Lost," as it is the simplest of the games he has in mind, and provides a good starting point.

This game involves a stack of cards.

In typical OOP, one might model the stack using a Stack class that is a wrapper around a core list type, and use this same class for any stack.

But Jair recently read [a paper](https://wcook.blogspot.com/2009/11/on-understanding-data-absraction.html?m=1) that argues that this is just an _Abstract Data Type_ and isn't gaining the full benefits of OOP, to do which we should model distinct states as separate classes, with the type abstraction fulfilled by simply answering appropriately to the messages that form the advertised interface of the type (kind of like duck typing). This allows these distinct classes to only handle the subset of cases relevant to them, and not worry about edge cases, as those are separate classes entirely (unbeknownst to the client).

In particular, instead of a single Stack class, Jair is using three separate classes: EmptyStack, NonEmptyStack, and LimitedStack (for stacks of a specific size). In the same flow, we might sometimes use one, or at other times two classes behind the scenes, in connection with the same conceptual stack of cards.

Jair mentioned he is going to continue on the implementation of Solus Lost to establish the initial steady state design of `qi/class`, before using it and iterating on it further as he implements a couple of more (and more complex) games that he has planned (including one that he's particularly excited about).

## Plug 'n Play

One of the clearest benefits of "qi/class" is that it is 100% compatible with `racket/class`, and is just a thin layer of macros that allows Racket's object-oriented system to be used in immutable Qi flows.

From this perspective, it's a no-brainer to include it in the standard Qi library, as Dominik was quick to point out.

Another interesting aspect of the immutable OOP approach is that we can access a snapshot of the game at any point in time, which we cannot do with regular OOP. This is similar to a quality of Actor Basic, so it might be interesting to compare notes and "share data" further.

In the implementation, Jair reports that interfacing with `racket/class` was straightforward, and in most cases, `define-qi-foreign-syntaxes` just works. For certain forms like `new`, he wrote wrapping macros to convert them into flows. He mentioned that, at the moment, there's some limitation in the `new` flow (TODO: what limitation?) and that it would be nice to make it "fully dynamic" to overcome that. Dominik mentioned `dynamic-instantiate` as a possible option that could help.

## Allocation and Time

Eons ago, the fearsome allosaur stalked the Jurassic plains. Yet, when not going on murderous rampages, in quiet, retiring moments, the allosaur taught about the dangers of gratuitous allocation. Some of their words that have come down to us include:

"Those lazy Lisp lizards of the hills know the value of everything, but the cost of nothing."

"All are heedful in times of scarcity, but the wise are discreet in times of plenty."

"They who have much, have little. They who have none are all."

These words have proven far too wise for our meager human minds to comprehend (and only our heroic intermediary, the philosoraptor, has ever managed to decipher some glimmer of their true meaning), but in modern times we render these as something like, in order to have immutable data and also have good performance, we would do well to share references to common portions, introducing fresh allocations only for the modified portions.

The proud allosaur, it is said, only looked on silently at such trifling of their words by other, more worldly, denizens of the plains (though they sometimes would proceed to wordlessly, yet wisely, murder).

It is said that the dinosaurs had widely adopted an ascetic lifestyle influenced by these teachings, and things were on the up-and-up in 65Mya, but due to unforeseen events, this knowledge was lost, only to be rediscovered in impoverished form by much smaller and more arrogant (yet, on the whole, less murderous), un-lizard-like, beings.

We wondered whether we could ameliorate the allocation cost in "flow-oriented objects" by following this "persistent data structures" approach.

Dominik observed that in fact, there are benefits and drawbacks to doing so.

The benefits are, of course, that we could erase the performance penalty while retaining immutability.

But the cost is that objects that do this would no longer be ordinary `racket/class` instances, so the seamless compatibility there would be lost.

As it happens, Actor Basic does implement this kind of data sharing, with each cell in a grid of actors having a corresponding binary search tree of references to shared underlying data.

But its implementation is necessarily unrelated to `racket/class` and instead more about ["flow oriented actors,"](https://github.com/drym-org/qi/wiki/Qi-Compiler-Sync-Nov-17-2023#flow-oriented-actors) intended to support the needs of a high-performance realtime application rather than standard OOP.

With the new `qi/class`, Dominik estimated that it would probably be performant enough even for up to 10k objects / second, which may be fine for many applications. In particular, Jair's use case of a board game proceeds at human scale, so there is no performance concern there at all.

## Revisiting How Qi Code is Organized

### `qi/class`

We discussed whether `qi/class` should be maintained as a separate `qi-class` package, or if it should be part of `qi-lib`. Being part of `qi-lib` would make sense if `(require qi)` were analogous to `(require racket)` (since the latter includes `racket/class`), but today, `(require qi)` is approximately analogous to `(require racket/base)`, which would seem to suggest keeping it as a separate package (potentially still within the Qi repo).

### `syntax/parse` Confusion

Jair also mentioned encountering the confusing error:

```
expected identifier not starting with ~ character
```

Upon googling this, he was [directed to the Qi docs](https://docs.racket-lang.org/qi/Field_Guide.html#%28part._.Expected_.Identifier_.Not_.Starting_.With_.Character%29), which provided the remedy! Sid congratulated himself, at this. ☺️

But we soon realized that the availability of syntax-parse style macros (`define-qi-syntax-parser`) without the associated syntactic provisions (like `~or` and `~optional`), is perhaps a confusion endemic to use of Qi macros, and not a wider problem in the Racket community, as it appears that `(require syntax/parse/define)` (which provides the analogous `define-syntax-parser`) *does* include pattern combinators like `~or`, i.e., it does appear to entail `(require (for-syntax syntax/parse))`.

In fact, there is [a longstanding issue](https://github.com/drym-org/qi/issues/27) tracking this, originally raised by Ben.

Eutro pointed out that the issue description betrays an incorrect assumption, that providing `syntax/parse` from within Qi would be backwards incompatible as existing requiring modules would need to then `(except-in ...)` to avoid collisions with the same bindings they may already be requiring from `syntax/parse`. This isn't the case, as bindings that are `free-identifier=?` would not be considered by the Racket expander to collide.

### `qi` and `qi/base`

These two considerations together brought up the possibility of introducing a `qi/base`, which was briefly discussed a long time ago, but there was nothing substantial to go on, then.

But with these, we now have tangible examples where having both `qi` and `qi/base` would be useful, to separately gain the benefits of both.

Specifically:

- `(require qi)` could include `qi/class`, `qi/macro` (as it does today), as well as `(for-syntax syntax/parse)`, and even `qi/list`! This last would avoid longstanding awkwardness with using the deforested list forms.
- `(require qi/base)` would include just the core language and the standard macros in `qi/flow/extended/forms` (e.g., including `switch`, `effect`, the flow index identifiers `1>`, `2>`, etc., as well as less commonly used forms like `inverter` that have historically been part of the language, to preserve backwards compatibility).

In fact, since `qi/base` would be a new module, we could dedicate some time to curating the macros that we include in it, so that we could potentially exclude things like `inverter`, moving those into a separate "extras" module that is included in `(require qi)`, to keep `qi/base` as lean as possible.

## Next Steps on `qi/class`

We discussed whether it would make sense to put up the package on the package index even though it is small and in a state of flux at the moment.

Given that we are considering inclusion in Qi itself, we could potentially create the package on the Qi repo directly, and iterate on it in a separate branch until it is ready. But with this approach, it might not be easy for people other than Qi developers to use it while it is in development.

Another option is to put it up now as a separate package so that people can start using it and provide feedback. Due to the way in which Racket collections work, even though the package may be initially separate and later merged into the Qi repo, the interface for users would remain the same, as `(require qi/class)` would continue to work across the transition, so this might be the most flexible option.

Once the design has reached steady state, we could plan on including it in `(require qi)` (and likely in the Qi repo), perhaps for the next release!

## Best of Both Worlds?

If we feel that "immutable OOP" is a dominant pattern we'd like to support for Qi, then we might consider promoting `qi/class` to be part of the Qi core language. That is, we could introduce core forms that express the essence of the kind of flow-oriented OOP that Jair and Dominik have been experimenting with. With such core language forms, we might be able to do the kind of data sharing we are talking about here behind the scenes, but at the same time always consume and produce actual `racket/class` instances.

This problem of avoiding intermediate allocations of object instances seems analogous to that of avoiding intermediate list (or sequence) allocations. But in the past when we've talked about generalized deforestation, it has usually been about generalizing it _to all sequences_. Objects aren't sequences, yet, this immutable OOP paradigm appears to exhibit a similar need. Perhaps flow-oriented objects could be modeled as vectors of some kind, to be amenable to deforestation?

If not, then Sid's [language composition proposal](https://countvajhula.com/oldsite/qi/langcomp/index.html) from a little while back may be another source of inspiration, as it discusses one possible alternative where we could gain specialized optimizations without inflating the general core language ([we didn't pursue it](https://github.com/drym-org/qi/wiki/Qi-Meeting-May-31-2024#assessment) as extensible deforestation was more expedient for our immediate needs).

## Qi: The Language for the Board Game Community?

Now that's at least two members of the Qi community that are using Qi to model board games. Maybe this is our niche!

We observed that board games often involve domain entities that are transformed sequentially over the course of the game, and flow-orientation can be an efficient way to express this.

# Return to Inlining

We then returned to inlining, which we had started to make good progress on recently.

Last week, we had succeeded in setting up the code for inlining in an end-to-end way, with an initial capture in `define-flow` of the syntax to be inlined, followed by inlining of that syntax in a newly introduced initial pass of the compiler occurring right after expansion (prior to normalization).

At this stage, we discovered a problem: the captured syntax is expressed in _surface Qi_, but the inlining pass is in the compiler, i.e. post-expansion, so it expects to deal purely in terms of _core Qi_.

## Our Options

We considered two options for resolving it, either (a) pre-expanding the syntax before capturing it, or (b) invoking the expander on the syntax from the inlining pass.

Of these, we favored the former since it seemed cleaner and avoids introducing a retrograde dependency on the expander in the compiler. Still, with this option, the inlining pass of the compiler would need to look for patterns like `(esc (#%host-expression flow-name)`, and then replace that with the captured syntax that may have been associated with the `flow-name` identifier. This is unusual since we generally consider anything wrapped with `esc` and, more generally, anything wrapped with `#%host-expression`, to be the responsibility of the *host language*, i.e., Racket. Traversing across this boundary is often a clue to a better way of doing things, or a sign of some missing formalism whose introduction would legitimize this act without requiring transgression.

In an attempt at discovering such an option, Sid brought up a third possibility for consideration: (c) introducing an initial "pre-expansion" stage in the `flow` macro that inlines the captured syntax prior to Qi expansion. That is, in:

```
(flow (~> (map add1) my-flow (foldl + 0)))
```

… the `flow` macro itself, before delegating control to the Qi expander, would traverse the expression and inline any flow definitions that have been captured for inlining.

```
(~> (map add1) (~> (filter odd?) (map sqr)) (foldl + 0))
```

This has the advantage that we don't need to manually invoke the Qi expander anywhere, as we are inlining surface syntax at a stage where Qi expansion has not yet been performed, so surface syntax is indeed acceptable there.

But we discussed that this is not desirable because the compiler generally is designed to have greater flexibility in reasoning about optimizations and applying them in any order, or even not applying certain optimizations if they would obscure a more effective optimization.

So inlining it at this early, pre-expansion stage, would mean that it would be done in a context-free way and not in a setting (i.e., in the compiler) where we might have more discretion in considering inlining within the broader context of all possible optimizations.

We decided to go with Option (a).

### Support for this case in Syntax Spec?

Taking a broader perspective, the reason for the awkwardness with the language boundary in this case is really that we are in a *multi-language setting*, whereas compilers typically don't have that problem to contend with. It may require some design thinking and support at the Syntax Spec level to define proper channels of communication in such cases. For instance, perhaps expanding a host language identifier (during Qi expansion) that is bound to a Qi flow should not be tagged with `#%host-expression` but instead `#%dsl-binding`, which would function equivalently to `#%host-expression` but also allow us to leverage it here in a sound way.

## Tests for Inlining

We first added a test to exercise inlining, so that we would have some quick feedback in case anything was broken.

```
(check-equal? (let ()
                (define-flow my-filter
                  (filter odd?))
                (define-flow my-map
                  (map sqr))
                (define-flow my-filter-map
                  (~> my-filter my-map))
                (my-filter-map (list 1 2 3 4 5)))
              '(1 9 25)))
```

We verified that this fails with inlining (at our stopping point last week exhibiting the aforementioned problem), and passes when the inlining is commented out.

## Expanding before Capture

A couple of attempts led to this weird error:

```
#%host-expression: can only resume a host expansion suspension value
  in: sqr
```

We ultimately ended up implementing it like this, which seemed to work:

```diff
(define-syntax-parser define-flow
  [(_ ((~or* head:id head:function-header) . args:formals)
      clause:clause)
   #'(define head
       (flow-lambda args
                    clause))]
  [(_ name:id clause:clause)
   #:with new-name (format-id #'hi "flow:~a" #'name)
+  #:with expanded-flow (expand-flow #'clause)
   #'(begin
       (define-syntax name
-        (flowdef #'new-name #'clause))
+        (flowdef #'new-name #'expanded-flow))
       (define new-name
         (flow clause)))])
```

## Deforestation Not Happening

Although tests were passing, we noticed in the Macro Stepper that the inlined code was not being deforested.

At first, we thought it might have something to do with the fact that the `#%deforestable` binding being introduced through inlining had different scopes on it than the one in the surrounding form, and maybe a literal match on these bindings was failing.

But in the compiler, we only match bindings as _datum literals_, so it should match even if the bindings are literally different.

After following many false leads, as a sanity check, we tried expanding an equivalent, non-inlined, flow:

```
(define-flow my-larger-flow-too
  (~> (map add1) (filter odd?) (map sqr) (foldl + 0)))
```

And lo and behold, this wasn't being deforested either. Our sanity check had failed! Tell us something we don't know, doc. 🤪

## Fixing a Match Pattern

We identified the cause as being that `map` in the leading position is currently not deforested. Formerly that was necessary because Racket's `map` accepts multiple values, and for the moment, we only support a single value in our deforested pipeline. But now that we are using Qi's `map` which only supports one input value (though we've had some [interesting discussions on how multiple values should be handled](https://github.com/drym-org/qi/wiki/Qi-Meeting-Nov-1-2024) in such flows), it should be fine to allow this.

We modified the pattern to temporarily allow this, just to see that the inlined flow would be deforested:

```
-       [((~datum thread) _0:non-fusable ...
+       ;; TODO: this is a temporary pattern fix we added
+       ;; to catch `map` in the leading position
+       [((~datum thread) (~and _0 (~not _:fst-syntax0)) ...
```

Yes, yes, these syntax classes have complicated names. We are working on it! Some of the improvements for Qi Enterprise Edition™ may address this.

That worked! And we are now inlining separately-defined Qi flows. 😎

## Resuming a host expansion suspension value??

… well, almost. Every now and then when we structured the code a little differently, we'd run into the same mysterious problem:

```
#%host-expression: can only resume a host expansion suspension value
  in: sqr
```

The error was coming from Syntax Spec, so we grepped for this message in the Syntax Spec codebase and found, in `private/runtime/compile.rkt`:

```
(define-syntax #%host-expression
  (let ([who '#%host-expression])
    (syntax-parser
      [(_ e:expr)
       (unless (suspension? this-syntax)
         (raise-syntax-error who "can only resume a host expansion suspension value" #'e))
       (define ctx (car (syntax-property this-syntax suspension-property-key)))
       (local-expand #'e
                     'expression
                     '()
                     ctx)])))
```

Following the breadcrumbs:
```

(define (suspension? stx)
  (not (not (and (syntax? stx)
                 (syntax-property stx suspension-property-key)))))
```

and then:

```
(define suspension-property-key (gensym))
```

Eutro immediately knew something was fishy about this, and it wasn't long before she guessed that, as this is a toplevel definition, `suspension-property-key` gets bound to a certain value on one instantiation of the module (i.e., at the time when we capture the syntax for inlining in `define-flow`), and a different value on a separate instantiation of the same module (i.e., during expansion of `flow`).

She expressed the view that "gensyms are fragile" because of this kind of thing.

Based on this hypothesis, we expected that the same code that was working now would likely break if it was used across a module boundary, so we tried defining `my-flow` in a submodule and inlining it in the outer module:

```
#lang racket

(require qi
         qi/list)

(module my-mod racket

  (provide my-flow)

  (require qi
           qi/list)

  (define-flow my-flow
    (~> (filter odd?) (map sqr))))

(require 'my-mod)

(define-flow my-larger-flow
  (~> (map add1) my-flow (foldl + 0)))

(define-flow my-larger-flow-too
  (~> (map add1) (filter odd?) (map sqr) (foldl + 0)))
```

Immediately, Racket Mode flagged the `sqr` identifier in `my-flow` with the expected error, before we even got around to running the module.

```
#%host-expression: can only resume a host expansion suspension value
  in: sqr
```

## Alternative Backends for Deforestation

Looking through expansion of CPS-based deforestation is pretty hard if your name isn't Dominik. Eutro suggested that having alternative backends for deforestation could be useful for testing purposes. She suggested Racket generators as one possible backend that might even be useful beyond just for testing.

Some of the proposed changes for Qi Enterprise Edition™ may also improve the situation as far as testing goes, as we might, for instance, see something like this in the expansion:

```
(#%stream (#%producer ...) (#%transformer ...) (#%consumer ...))
```

This intermediate step with an explicit core language representation of streams should also make it easier to subsequently add different backends.

## Macro Stepper in Emacs

Dominik had mentioned last week that he uses DrRacket for the Macro Stepper even though he usually uses Emacs for Racket development. Sid uses this recipe for running the macro stepper from Emacs, based on the fact that you can actually launch _DrRacket's_ Macro Stepper (i.e., not in an Emacs buffer) from the REPL:

```
(defun my-racket-launch-macro-stepper ()
  "Use the macro stepper to expand the current expression."
  (interactive)
  (let ((expr1 "(require macro-debugger/stepper)")
        (expr2 (concat "(expand/step "
                       "#'"
                       (substring-no-properties (thing-at-point 'sexp))
                       ")")))
    (let ((original-repl-buffer-name racket-repl-buffer-name))
      (symex--with-temp-buffer
        (setq racket-repl-buffer-name original-repl-buffer-name)
        (insert (concat expr1 expr2))
        (racket--send-region-to-repl (point-min) (point-max))))))

```

It uses some utilities from the [Symex](https://github.com/drym-org/symex.el) package, specifically from the [in-progress 2.0 branch](https://github.com/drym-org/symex.el/pull/71). Unless you happen to have that installed, you can just put this in your config:

```
(defvar symex--mode-mapping
  '((inferior-emacs-lisp-mode . emacs-lisp-mode))
  "Mapping of special modes to ordinary modes for symex transformations.")

(defun symex--map-major-mode (mode)
  "Map a major MODE to a more suitable one for symex transformations.

This maps special modes like Elisp REPLs to their ordinary
counterparts used in a source buffer, as using a REPL major mode for a
transformation would produce unexpected results due to the presence of
mode entry side effects, read-only regions, and other special regions
like prompts."
  (or (cdr (assoc mode symex--mode-mapping))
      mode))

(defmacro symex--with-temp-buffer (&rest body)
  "Evaluate BODY in a temporary buffer.

Evaluate BODY in a temporary buffer whose major mode is set to that of
the source buffer, and return the contents of the buffer as the
result."
  (declare (indent 0))
  (let ((original-major-mode (gensym))
        (mapped-major-mode (gensym)))
    `(let (,original-major-mode)
       (setq ,original-major-mode major-mode)
       (let ((,mapped-major-mode (symex--map-major-mode ,original-major-mode)))
         (with-temp-buffer
           (funcall ,mapped-major-mode)
           ,@body
           (buffer-string))))))
```

Now, just position point at the beginning of the expression and run the command! 😉👍

# Next Steps

(Some of these are carried over from last time)

- Report the "suspension value" bug on Syntax Spec.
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

Dominik, Eutro, Jair, Sid
