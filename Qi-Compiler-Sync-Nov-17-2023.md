# Rogue's Gambit

***Qi Compiler Sync Nov 17 2023***

**Adjacent meetings:** [[Previous|Qi Compiler Sync Nov 10 2023]] | [[Up|Meeting Notes]] | Next [None]

# Summary

Dominik gave a demo of new developments in the Racket Roguelike Library (RRLL) in the opening act. Brad then gave an overview of a "delayed evaluation" alternative to deforestation that he used for arrays in SRFI 231. We then went over our current deforestation implementation and reviewed some recent changes, including refactorings, benchmarks, and tests, before taking stock of outstanding items for release.

# Background

Last time, we talked about modularizing compiler passes and extending deforestation to `car`.

# Flow-Oriented Actors

Dominik showed off some new developments in the [Racket Roguelike Library](https://joe.cz/rrll/index.html) where you can switch between 2D and 3D representations of a common underlying and dynamic maze representation. The maze is "filled with flow-oriented actors" including doors, keys, and the player themselves, and all of the evolution of play is accomplished with no mutable state by using Actor Basic, a flow oriented language similar to Qi with special support for continuations.

We discussed some aspects of Actor Basic's implementation of continuations to consider in the design of continuations that may be added in Qi.

We also observed that AB's implementation of "actors" as functions instead of objects was a simple and elegant approach (reminds a little bit of [this old koan](http://people.csail.mit.edu/gregs/ll1-discuss-archive-html/msg03277.html)).

Some of us were also privately wondering if RRLL could be combined with an earlier demo Dominik had shown that included "walkers" guided by various algorithms, to create a 3D version of Pacman, realizing the dream of [3-Demon](https://www.mobygames.com/game/832/3-demon/).

# Generalized Arrays

Brad gave an overview of SRFI 231 which is about a general "array mechanism for Scheme." The way that this mechanism only computes results on demand has some parallels to our current implementation of deforestation, and it's possible there are some ideas there that can be adopted.

The general idea of this SRFI seems to be about the generalized "array mechanism," designed such that we "don't compute subvolumes until they are needed."

Some ways in which this is accomplished include distinguishing "specification" of operations to be performed from the actual doing of them.

## Specification

There are three main such operations:

1. `map`
2. Inner product
3. Outer product

These aren't immediately undertaken but instead are taken to specify work to be done later.

## Transformation

These are things like ordering, permuting, slicing. These are accomplished not by actually changing the data, but instead by wrapping the data (with a `lambda`?) to yield a kind of "view" into the underlying array, a view that modifies how that data is accessed. For instance, `array-reverse` may simply change the indexing, or modify the getters and setters in the interface to the data, rather than actually mutate or copy the underlying array.

## Action

These are things like copying and folding over arrays, or converting them to a different type, which need to be performed immediately.

These check certain properties on the operations to be undertaken where each such property implies a way to perform the computation that is efficient.

## More

Read the [actual SRFI](https://srfi.schemers.org/srfi-231/srfi-231.html) for the full details.

## Hidden Arrays?

In the past, we've talked about how it might be worthwhile to invisibly use an array-like data structure internally in the compiler to optimize certain operations, especially those involving multiple values which do not naively perform well when there are large numbers of them involved, as "values" passed between functions in Racket (and Chez Scheme) are intended to model a _small_ number of arguments passed between functions, rather than _collections_.

Some people have also drawn parallels in the past between Qi and APL, which happens to use (publicly) a multidimensional array data structure as its core data type.

So, it's not impossible to imagine that Qi could someday leverage an array data structure to optimize certain patterns, maybe even the dominant "multiple values" pattern. And in that case, this SRFI seems very relevant.

Even aside from that, it's possible we can use some general ideas, such as "views" and separating specifications from actions, in other areas of the compiler.

# Business as Usual

We merged a PR that refactors compiler optimizations into modules (just deforestation, for now), and reviewed another that fixes some compiler tests and adds benchmarks.

## Inlining needs encouragement?

Some time ago, we defined all of the functions involved in the deforestation implementation using `define-inline`, and also had, at an earlier stage wrapped them in `begin-encourage-inline`. It had been our assumption that the latter was a safer and more gentle compiler hint, while the former would always cause inlining, which should be done with care as it [could make performance worse](https://github.com/drym-org/qi/wiki/Qi-Compiler-Sync-Nov-10-2023#define-inline-considered-harmful) in some cases.

This lingering redundancy in the implementation was pointed out on Discord recently and so we removed `begin-encourage-inline` at the time. But running benchmarks now showed that performance of Qi was on par with Racket, where formerly it had been much faster.

```
$ make profile-competitive

...

 (filter-map 1)
 (filter-map-foldl 1)
 (filter-map (large list) 1)
 (filter-map-foldr 0.7))
```

Indeed, it turned out that restoring `begin-encourage-inline` restored the performance to about 3x.

```
$ make profile-competitive

...

 (filter-map (large list) 0.36)
 (filter-map 0.29)
 (filter-map-foldl 0.25)
 (filter-map-foldr 0.24))
```

It's unclear why mere "encouragement" to inline, when we have already mandated inlining, should make a difference, but maybe everyone just needs a little encouragement sometimes, even the Chez Scheme compiler!

## Range deforestation

We recently added support for deforesting `range`. We added a `range-map` benchmark to validate it:

```
(define-flow range-map
  (~>> (range 0)
       (map sqr)))
```

We verified that, when called with large numbers like `1000`, the performance with range deforestation was on par with Racket.

```
$ ./report-competitive.rkt -s "range-map"

Running competitive benchmarks...

Running Racket benchmarks...
range-map:
1119 ms

Running Qi benchmarks...
range-map:
1137 ms

Performance relative to baseline:
((range-map 1))
```

Now, `range`, as a stream producer, will only ever be used once at the beginning of a functional pipeline, and as this benchmark shows, it doesn't necessarily improve performance over Racket. So why bother incorporating it into our implementation of deforestation?

The reason is, doing so causes _deforestation to begin at an earlier stage_ than if we used the built-in `range`. In an extreme case where we do something like:

```
(~> () (range 10000000) (filter odd?) (map sqr) car)
```

... with both `range` and `car` incorporated as a stream producer and consumer, respectively, this would involve only a handful of computations instead of millions!

## Avoid conflating testing and benchmarking

In the past we've talked about good ways to test the compiler, and there were many good suggestions from the community. This time, with the release being within sight, we discussed returning to this aspect and more clearly distinguishing the scope of benchmarking and testing. For instance, one of our benchmarks was written this way:

```
(define-flow filter-map
  (~>> values
       (~>> (filter odd?)
            (map sqr))))
```

... to simultaneously benchmark our implementation of deforestation and also verify that it happens even if the functional pipeline happens to be in a nested position. The former is a benchmarking concern while the latter is a testing concern, so we simplified the benchmark to do just its job:

```
(define-flow filter-map
  (~>> (filter odd?)
       (map sqr)))
```

And agreed that the simplification of `(~>> f (~>> g h))` to `(~>> f g h)` should be a concern of a unit test for the normalization pass of the compiler.

Additionally, we noted that while our unit tests for the deforestation compiler pass are fairly complicated and necessarily involve specifics of expansion and also of the deforestation implementation, that for the normalization pass, we could instead use the strategy suggested by community members in a Discourse thread some time ago, of independently compiling two input expressions and simply verifying that they compile to the same thing (without worrying about what that is).

This "check f(a) == f(b)" approach can't always be applied (e.g. we can't use it for deforestation), but it's a simple and useful technique where applicable (like in normalization).

## Taking Stock for Release

We reviewed what remains to be done [before we can merge the compiler work into main branch](https://github.com/drym-org/qi/wiki/Qi-Compiler-Sync-Oct-6-2023#on-the-road-to-main-branch), and agreed that these were the remaining items:

1. Provide good error messages.
2. Documentation.

# Next Steps

(Some of these are carried over from last time)

- Add additional nonlocal benchmarks to validate all cases optimized by stream fusion (e.g. for `range`).
- Add test cases for the backwards incompatibility on datum vs literal matching, and review whether there is a way to avoid errors here by favoring the Qi binding space in the expander.
- Prototype and then propose `map1` for addition to Racket.
- Add a "long functional pipeline" benchmark.
- Continue to integrate macroexpansion events into compiler rewrite rules to afford visibility in e.g. the Macro Stepper.
- Provide good error messages in optimized (e.g. deforested) expressions in terms of source expressions.
- Validate that optimization passes can prematurely terminate if they don't return false when they don't transform the input (and then fix it).
- Implement streams for the other list operations described in St-Amour's writeup (i.e. `unfoldr` `zip` `average` `upto`). Note: implementing `average` might benefit from having "multi-valued CPS" for deforestation.
- Write unit tests for more compiler rewrite rules, as well as end-to-end tests for pairs of input expressions, and sanity tests for the expander.
- Find a way to reliably detect list-like operations on values.
- Rewrite these list-like operations to list-based functional pipelines, e.g. `(~> (-< (>< f) (>< g)) ...)`
- Generalize the stream implementation to support multiple values at each step (in addition to zero or one) and recheck the performance.
- Review other core Qi combinators besides `~>` (e.g. `-<`, `==` and `><`, maybe `if` and `pass`) and see whether it would make sense to extend fusion to them.
- Should Qi provide a `map` utility (overriding the default one) that supports "0 or more" values (as was discussed in the RacketCon talk)?
- Design a core continuation form(s?) for Qi, and show how `try` can be implemented in terms of it.
- Describe the sequence of compilation for input expressions with the optimizing compiler against the reference compiler, showing cases in which these do not terminate.
- Come up with a methodology to formalize and theoretically validate compiler behavior.
- Review other bindings cases that we could support next (e.g. selective binding, packing values, and binding exceptions in `try`).

# Attendees

Brad, Dominik, Jair, Sam, Sid
