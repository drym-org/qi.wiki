# An Unexpected Party

***Qi Meeting Jan 17 2025***

**Adjacent meetings:** [[Previous|Qi Meeting Dec 6 2024]] | [[Up|Meeting Notes]] | [[Next|Qi Meeting Feb 21 2025]]

# Summary

We started the release process for Qi 5! We discussed the release protocol and merged the release branch. We also discussed planned future projects.

# Background

We've been working on deforestation architecture for about a year, seeking to generalize it and make it extensible. Even though much work remains to be done, with the groundwork recently reaching completion, we realized that we were unexpectedly in a position to do a new major release.

<div align="center">
  <img src="https://i.pinimg.com/736x/ee/21/1d/ee211d08784c1cc2f7aae9202bdf1a38.jpg" width=40%>
</div>

# Agreeing on a Release Protocol

## Last-Minute Changes Take Flight

Did you ever notice how the terms used in development for work in progress being "in flight" and their planned integration being when these changes "land," are the same metaphor? 🤔💭

In any case, in recent days there was a sudden flurry of activity and there were many changes in flight that we felt we ought to land as part of this release, though they weren't exactly planned.

One of these changes was regarding improving [Qi's compatibility with Typed Racket](https://github.com/drym-org/qi/pull/191), and another was introducing ["`zip`"-like behavior](https://github.com/drym-org/qi/pull/190) as part of a generalization of `sep`. The latter was especially concerning as it entailed a backwards incompatibility.

## Release Protocol

On the one hand, we wanted to continue with the release as planned, as we had already done all the necessary testing and had announced the release party. But on the other, we didn't want to cut a new release while a known backwards-incompatible change was in the offing, and without leaving enough time to properly review and test these changes.

So we agreed that we would stagger the release steps as follows:

1. Today, cut a stable maintenance branch for the previous version from the `main` branch, and then _merge_ the release branch.
2. _Land_ the in-flight changes on the main branch in the coming days.
3. _Tag_ the release version after all the changes are in, and then announce the release.

# Qi 5: An Open and Extensible Compiler

This release is the ["Snow Leopard"](https://morrick.me/archives/9220) of Qi releases. It does contain a few new features, but the bulk of the changes are in the core architecture of the compiler, towards making it sound and extensible.

## Upgrade to Syntax Spec v2

Formerly, we were defining some DSL support utilities in the Qi codebase in a way that was specific to Qi. [Syntax Spec](https://github.com/michaelballantyne/syntax-spec) now includes general versions of these utilities, like `define-dsl-syntax`, and we rely on these to avoid reinventing the wheel and maintaining any unnecessary special solutions within Qi. The new version also includes some syntax improvements.

## Layout of Compiler Passes

The compiler was reorganized to explicitly account for compiler passes, keeping the concerns of each pass distinct in subfolders, as needed.

```
│   │   ├── compiler
│   │   │   ├── 0010-normalize.rkt
│   │   │   ├── 0100-deforest.rkt
│   │   │   ├── 1000-qi0.rkt
│   │   │   ├── 2000-bindings.rkt
│   │   │   └── deforest
│   │   │       ├── cps.rkt
│   │   │       ├── fusion.rkt
│   │   │       ├── syntax.rkt
│   │   │       └── templates.rkt
│   │   ├── compiler.rkt
│   │   ├── passes.rkt
│   │   ├── runtime.rkt
│   │   ├── strategy.rkt
│   │   └── syntax.rkt
```

## Parametrized Deforested Runtime

Formerly, operations like `map`, `filter`, and `foldl` were compiled directly to corresponding deforested implementations, and these were in a one-to-one correspondence.

With this release, we start to define a core set of primitive stream components:

- _producers_
- _transformers_
- _consumers_

These represent the abstracted deforested runtime, in terms of which any functional list operation can be expressed, and to which they will thus be compiled. The current implementations of the operations in `qi/list` start to employ this approach, which we will make more explicit over time, so that each of these operations would simply be a unique parametrization of the underlying, common, deforested runtime.

## More Deforested Operations and `qi/list`

This release includes the following operations modeled after `racket/list`. They all leverage the deforested runtime, and are available via the newly introduced module, `(require qi/list)`.

- `map`
- `filter`
- `filter-map`
- `foldl`
- `foldr`
- `range`
- `range`
- `range`
- `take`
- `car`
- `cadr`
- `caddr`
- `cadddr`
- `list-ref`
- `length`
- `empty?`
- `null?`

A big difference from Racket's equivalents is that these forms all use _Qi_ to specify function positions. Like this:

```
(map (~> sqr add1))
(filter (and positive? odd?))
```

For comparison, the Racket alternatives:

```
(map (λ (v) (add1 (sqr v))))
(filter (λ (v) (and (positive? v) (odd? v))))
```

This is why we make DSLs — because there is value in having the right language for the job. Qi is purpose-built to describe functions, and the `qi/list` module allows you, in these very common list operations, to use it to do just that!

## Extensible Deforestation

This release includes a "deep macro" extension mechanism that allows users to specify the expansion of a newly defined form (like typical macros) but at the same time also specify its compilation parameters, in order to support deforestation of any custom list operation (although currently it only supports specifying _code generation_).

In fact, the operations in `qi/list` are already implemented using these deep macros, analogous to how many built-in Racket forms are implemented using the same macro-defining forms exposed to users.

This extensible compilation perhaps makes Qi's architecture unique among DSLs. Yet, the extension API is fairly low-level at this stage and it doesn't support optimizations yet. There are plans to make it much more user-friendly for the next release!

## Clear Boundary with the Host Language

Formerly, we were deforesting any appearance of `map`, `filter`, `foldl`, and so on, in Qi source code. This led to some ambiguity in the syntax. When we write `map`, is this an application of the function from `racket/base`? Or is it to be treated as a syntactic form? In the former case, if we are using that function, why does Qi's version behave differently from it, including exhibiting a different [order of effects](https://docs.racket-lang.org/qi/Field_Guide.html#%28part._.Order_of_.Effects%29)? And if the latter, why isn't `map` just a Qi macro in that case, instead of being matched as a datum in an ad hoc way? From the perspective of the Qi language, formally, how are we to treat `map`, `filter` and `foldl`?

This ambiguity was leading to some superficial problems such as local definitions named `map` and `filter` not overriding the behavior of `map` and `filter` when used in Qi, but at a deeper level, it also made reasoning about Qi's invariants vs Racket's invariants more challenging.

Providing function bindings in the Qi binding space was one option we considered, which could have addressed these concerns in practice. But an even more well-defined separation was to enrich the core language so that it is capable of expressing deforestation. This led to the introduction of a new core form called `#%deforestable`, and the translation of `map` and `filter` as Qi macros. With this change, all compiler optimizations including deforestation are done purely in terms of the Qi core language, without transgressing the `esc` boundary into Racket expressions, forging a clear separation between the two languages and their respective invariants.

## "Common Core" Architecture

Compilers traditionally produce any number of intermediate languages (intermediate representations or IRs) along the way to generating target language code. But Qi's compiler passes are Qi₀ → Qi₀, mapping core language expressions to core language expressions. This is possible because the core language includes `esc`, allowing us to wrap target language expressions while still remaining in the source language.

The advantage we see in this [experimental approach](https://github.com/drym-org/qi/wiki/Qi-Meeting-Oct-11-2024#common-core-architecture) of encapsulating any necessary "IRs" _within each pass_ (as, e.g., compiler support utilities that are made available to all passes) is that it keeps the contract for any pass simple, defining it in terms of the publicly advertised core language. It thus further supports user-extensibility of the compiler without requiring intimate familiarity with obscure internal details, and hopefully, too, without loss of expressiveness.

## And More!

Those are some of the goodies that are in store! But there are other improvements as well, including (the upcoming) `zip` functionality, faster build times, among other things.

It was now time to do the release.

# Release

We merged the release branch and it was uneventful.

… said no one, ever!

## Coverage Failure

After the merge, we found that the CI job to check test coverage was failing. Looking at the job log, it turned out it was failing to install the Qi SDK. The SDK declares dependencies that are used in checking test coverage and also other things like running benchmarks. The specific error was:

```
Downloading repository git://github.com/lexi-lambda/racket-collections?path=collections-lib commit c4822fc200b0488922cd6e86b4f2ea7cf8c565da
Downloading repository https://git.matthewbutterick.com/mbutterick/describe.git commit 6489f1b499cbfcda74ced18555c5c2ca255921e5
tcp-connect: connection failed
  hostname: git.matthewbutterick.com
  port number: 443
  system error: Connection timed out; errno=110
```

Upon investigation, we found [this issue](https://github.com/racket/racket/issues/5179) on the Racket repo. It looked like a package maintained by Matthew Butterick was inaccessible. We created an issue at its new GitLab location, as a matter of course. In the meantime, we scanned through the build log to identify which package was using `describe`, and whether anything could be done to avoid the dependency. This was a manual process of looking at each package's page on the [Racket Package Catalog](https://pkgs.racket-lang.org/index.html) and scrutinizing the listed dependencies. In addition to this information, we felt it would be useful to have another field on this page for, or at least a way to do an inverse lookup, showing "packages depending on this one."

In any case, it turned out it was the [`relation` package](https://docs.racket-lang.org/relation/index.html), which, luckily, is maintained by Sid. We made a small change to avoid the dependency and then, after a short while, retried the build, and this time, it succeeded.

## Benchmarks Failure

Once the build job passed, we noticed that the "benchmark trends" job was failing. This happens if there is a severe performance regression on any tracked benchmark.

The benchmarks in question were these:

```
Possible performance regression was detected for benchmark **'Qi Performance Trends'**.
Benchmark result of this commit is worse than the previous benchmark result exceeding threshold `2`.

| Benchmark suite | Current: d0566bb786d92d2fa6a9c004bd20d9df6eb61aa4 | Previous: 442e5e4898c1d8a9c249a0496fff3b94913d9ed8 | Ratio |
|-|-|-|-|
| `range-map-car` | `166` ms | `13` ms | `12.77` |
| `long-functional-pipeline` | `1690` ms | `79` ms | `21.39` |
```

Both of these regressions (on the order of 13x and 21x slower!) were attributable to using (variadic) Qi in higher-order positions where formerly we were using Racket hardcoded to expect a single value.

We could address the change by simply restoring the higher-order use of Qi to Racket, but we felt that, as we hope to improve performance of variadic flows by optimizing to fixed-arity ones where we can infer this (in particular, for `map` and `filter`, we know that the flow always accepts a single input value), it would be handy to have these benchmarks around to show whether we are able to restore performance in such cases to single-valued Racket lambda levels.

## All OK

With that, there were no remaining issues.

# Ferdinand Sleeps

Sid had given Ferdy only half of his morning quota of treats before the meeting, with the promise of the other half if he performed tricks for the release party (as he did [last year](https://github.com/drym-org/qi/wiki/Qi-Compiler-Sync-Jan-12-2024#ferdinand-does-tricks)), but by this time, he was sound asleep at the desk, and we decided to let sleeping cats lie.

<div align="center">
  <img src="https://github.com/user-attachments/assets/c571be05-676d-4f0d-87d1-752e3132df51" width=40%>
</div>

# What's Next for Qi?

Converging on Qi's compiler and deforestation architecture was the main focus of this release. We discussed the interesting property that Qi's compiler is now open and extensible. We wondered if this made it unique among DSLs. In any event, this foundational work opens up a lot of interesting future explorations.

## More Extensible Deforestation

The first of these is to continue our work on deforestation and broaden its scope. This includes:

- further developing the core deforested runtime as parametrized producers, transformers, and consumers.
- comprehensive deforestation of standard list APIs [modeled after `racket/list`](https://github.com/drym-org/qi/issues/118)
- augment the "deep macro" approach to support specifying the parameters for the deforested runtime
- develop a simple high-level API with which to extend the underlying deforested runtime to custom operations, e.g., `define-producer`, `define-transformer` and `define-consumer`, built on top of the current, low-level, `define-deforestable`
- generalizing to any sequence, including bespoke data types (like Clojure transducers or [generalized arrays](https://github.com/drym-org/qi/wiki/Qi-Compiler-Sync-Nov-17-2023#generalized-arrays))
- rewriting values-oriented pipelines into (deforested) list-oriented ones where possible

Along the way, we will see whether the core language is adequate for describing deforestation via just the newly-introduced `#%deforestable` core form, or whether additional forms (such as, perhaps, `#%producer`, `#%transformer`, and `#%consumer`) would be warranted.

## Qi's Killer App?

At RacketCon, [Douglas urged the Racket community](https://github.com/drym-org/qi/wiki/Qi-Meeting-Oct-11-2024#dougs-feedback-at-racketcon) to focus more on end-user applications in order to grow the community. That is, not just using Racket to implement new tools for other Racketeers (such as libraries or languages), but instead, using Racket to provide services to users in general.

One such end user application that he was impressed by was [Frosthaven Manager](https://github.com/benknoble/frosthaven-manager/), and his exact words, I believe, were, "you need more of that."

Another prominent end-user application we've seen in recent times is [Denxi](https://docs.racket-lang.org/denxi-white-paper/index.html), intended to be used in perhaps similar settings as Guix.

We don't know what Racket's killer app is, but we can at least try and figure out what _Qi_'s killer app is.

One goal we've talked about for Qi is the ability to swap out its backend by simply changing the `#lang` line, for potential data science applications. Something like:

- `#lang qi` --- the usual Qi where flows are functions
- `#lang qi/future` --- Flows are futures computed in parallel
- `#lang qi/aws-lambda` --- Flows are AWS lambda instances

Why would this be useful? Well, today in industry, typically, data scientists write models and algorithms in an isolated environment, usually a Jupyter Notebook. Once they're happy with it, they work with data engineers to work these models into production data pipelines. Data engineers collaborate with application engineers for any support on augmenting the application to get the data they need.

The initial prototype is related to the final production implementation only in essence but not in form, and it may even look dramatically different. The data scientist is no longer in a position to easily iterate on the model, and any changes involve a lot of coordination and overhead.

But with the ability to employ the flow abstraction in defining the computations, it's possible that the single program written by the data scientist would exhibit the right properties that would scale up even to the final production implementation just by changing from `#lang qi` during testing to `#lang qi/aws-lambda` in production, empowering them to be more autonomous and creative.

This is something that we can perhaps only do with the unique power and specialties of Racket, but of course, that alone doesn't mean it's worth doing. Yes, it's cute, but is it actually useful? Or just something exciting for PL enthusiasts? In discussion, there was skepticism, optimism, and obliviousness expressed on this point. We agreed that this combination is the holy trinity of healthy discourse and is just what's needed to find good answers.

On the skeptical side: in practice, complex data pipelines involve a lot of _tailored_ optimization effort, and there are already platforms that sport the ability to lay out and test things locally before deploying at scale, like MapReduce and SPARQL. What makes us think that a general solution like changing the `#lang` line could achieve comparable results?

The essence of Qi is the _flow_ abstraction. It exhibits the properties (e.g., composability, separation of concerns, immutability, localized effects) that we seek to cultivate in programs of any size, running at any scale. Indeed, flows are a scale-invariant abstraction --- very large flows composed of many flows themselves composed of flows, are just flows themselves that may be composed in the same way.

So arguably (says the optimist), there's something "natural" about a flow that makes it the right abstraction to implement with dramatically different runtimes. Some time ago, [Noah and Nia opined](https://github.com/drym-org/qi/issues/116) that the path to this generality is to be found in category theory, formally understanding the flow abstraction in one, familiar, category, and then using that to understand its semantics in other categories, from functions to matrix multiplication to processes, and beyond. Nia and Sid also expressed the view that it would be useful to write Qi in a backend-agnostic way, [an approach](https://countvajhula.com/oldsite/qi/langcomp/index.html) that we've for the moment abandoned. [Sergiu also observed](https://racket.discourse.group/t/construct-monad-in-sicp-pict/985/2) that the flow abstraction appears to be identical to Arrows (not to be confused with morphisms), another concept from category theory. That's fascinating, and maybe it means we're on the right track.

Noah recently wrote a book on [category theory in programming](https://docs.racket-lang.org/ctp/index.html), which may be especially useful to study in exploring these directions.

Sam P also mentioned [choreographic programming](https://decomposition.al/zines/) as another idea to look into.

In the end, will all this just be revealed to be some fancy PL pixie dust? Or is the flow abstraction the natural one, and is Racket the right platform, that opens the door to this new kind of prototyping model, allowing automatic, "good enough" parallelization of computations, and more? There's only one way to find out!

### Make a New Backend Using Parameters and Glue?

One way to achieve the above that we've talked about is to implement [completely different code generation modules](https://github.com/drym-org/qi/wiki/Qi-Meeting-May-31-2024#compiling-to-different-backends) that take the expanded and optimized Qi core language and compile it to futures, etc.

But another option Sam P pointed out is to:

1. Make flows and the "glue" connecting flows explicit abstractions in the compiler.

2. Obtain the implementations of each of these abstractions, in the compiler, from a _parameter_.

3. Provide the desired alternate implementations of these abstractions via, effectively, libraries (for example, with canonical Qi, the glue is (or could be made so that it is) fulfilled by `call-with-values`).

This would allow us to reuse not just the expander and optimizing compiler but potentially even the code generation and bindings implementations. That would be quite nice, indeed.

## Language Experiments

A little while back, Ben presented [curlique](https://benknoble.github.io/frosthaven-manager/Developer_Reference.html#%28part._curlique%29), a way to embed Qi into Racket using curly brackets alone, without explicitly using the `flow` macro. Although subtle, it is in a way a significant shift in orientation, as it promotes Qi from being just a macro provided by a library to being a primary language facility, accessible via a dedicated syntax.

This opened the door to experimenting with language designs that pervasively incorporate Qi and the flow-oriented paradigm. Of course, we'd idly talked about the possibility of a "#lang qi" before, but now we had one concrete syntactic approach. Additionally, with the introduction of the expressive and performant list-oriented forms in `qi/list`, we also had other standard language facilities that exhibited flow-orientation, which we've found to make them generally more expressive and readable, as we saw above.

So we started to wonder: can we design a language that curates and synthesizes the best parts of Racket, and which profitably and pervasively exhibits flow-orientation?

There were some concerns that work on such a `#lang` could fragment efforts on the core Qi language, or distract from existing language efforts like Rhombus. Sid wrote [a blog post](https://countvajhula.com/2024/12/09/langs-that-fit-in-your-head/) not too long ago about how this could be ameliorated, by approaching these `#lang` experiments as just superficial compositions of deeper functionality offered in standalone form in the Racket ecosystem, so that there would be minimal distinct effort (including documentation) on the composed language itself, which would be primarily syntax and hardly any peculiar semantics. The effort could perhaps even suggest ways that Qi could be integrated into Rhombus, or a variant of Rhombus, down the line.

Sid started a repo to do such [language experiments](https://github.com/countvajhula/raqit), and professes that it is quite fun (too much fun) to do these experiments.

## Explore Continuations

In a language like python, lambdas are an advanced concept, and closures are even more advanced. It's not just that they are stylistically uncommon, but that the design of the language makes these concepts feel austere and complicated. It's probably no exaggeration to say that even many experienced python developers aren't familiar with closures and don't use them.

But in Scheme, these are the most basic concepts that we learn from the very beginning. Indeed, Scheme makes lexical scope very easy to think about, and of course, nimbly explores this concept in [all of its generality](https://www-old.cs.utah.edu/plt/scope-sets/) for the purpose of modeling macro scope.

Tree-structured lexical scope is _natural_ in Scheme, making concepts like closures also natural and _easy_.

One concept that is advanced in Scheme is continuations. Yes, it's very basic in the sense that they are part of the implementation of the language, and manifest in various ways on the surface such as in how individual expressions receive and produce values. But their nature and use, in Scheme, is arcane knowledge, and not many Schemers wind up using them in practice. To think about a continuation, we must identify the current, "reducible" expression, and understand the "rest of the computation" as being reified as some kind of closure wrapping the current dynamic environment. Easy peasy, right? (… no, not really!).

Now, forget about all that for a second, and just imagine a stream flowing by the side of a house, in a green meadow surrounded by hills. Just downhill from the house, the stream divides into two. One of these streams collects in a pond before overflowing out again on the other side, descending gently down and around the hillside. The other descends more steeply, but they both join together again before flowing out into the lake, down in the valley.

Just imagine if you floated a paper boat on this stream by the house. It might follow either of these paths down to the lake. By slightly varying where you place the boat, you could make it go deterministically down one or the other path. Once down at the lake, you could even pick up the same boat and bring it back upstream, and place it somewhere so that it follows another path you'd like to watch it go down.

For some time, we've suspected that this may be a representative way to think about continuations in Qi. In particular, we could think of a continuation as just an abstraction for the rest of the flow beginning at a certain point. Hmm, don't we already have an abstraction for a sequence of flows? Now, what was it? 🤔

Why, a _flow_, of course!

So it would seem that a continuation in a flow is just a flow itself. As a flow, it could be used and composed in flows just like any other flow. Any two points in a flow (the lake and the pond, say) could be selected, and that portion (a kind of induced subgraph) of the flow could be naturally and easily defined as a flow itself. The difference between these two points feels something like a "potential difference" in classical mechanics, and may represent a delimited continuation.

We don't know exactly how continuations would look and feel in Qi, but if the above picture is any guide, it will be very interesting, and it may well be that continuations are a natural and easy concept in Qi, where they are hard in Scheme and Racket, since _time is natural_ and explicit in Qi. Maybe Qi could be used to teach continuations as well as research them further, perhaps enabling a useful formal way to represent them that is also intuitive and suggestive of generalizations.

We discussed that one possible practical use of continuations in Qi could be to implement features at the user level that would otherwise need to be distinct dialects of Qi, such as "generator Qi," where flows produce and exchange values one at a time.

Dominik has already experimented with continuations in [Actor Basic](https://joe.cz/rrll/RRLL__Actor_Basic_2_0.html), and Jair was interested in pursuing this idea as well, some time back.

## Libraries Generalizing qi/list's Pointfree Approach

In a way, `qi/list` simplifies list operations by making the _list_ argument implicit. That is, we could say, `qi/list` is pointfree in relation to lists.

Could we imagine modules where other types are implicit arguments in this way?

Sid has developed pointfree user interfaces in Emacs, especially in the [Rigpa](https://github.com/countvajhula/rigpa) modal UI framework. This framework partitions Vim's modal editing style into narrow editing modes like "Line mode" for working with lines in a text buffer, "Word mode" for working with words, "Window mode" for working with windows, and so on. In each of these cases, the current line, word, or window, is the implicit context of any action, making the actual commands very short. For instance, in Vim, `x` deletes a character, `dw` deletes a word, and `dd` deletes a line. In Rigpa, just `x` deletes a character in Character mode, a line in Line Mode, a window in Window mode, and so on.

The interfaces of `qi/list` seem to exhibit the same feature and could potentially be the first of many such collections. We could have `qi/hash`, for instance, for operations on hashes, with specialized syntactic conveniences for such operations.

Consider these APIs:

|     List      |     Hash     |     String      |
|---------------|--------------|-----------------|
| `length`      | `hash-ref`   | `string-length` |
| `list-ref`    | `hash-ref`   | `string-ref`    |
| `append`      | `hash-union` | `string-append` |

Maybe, similar to Rigpa where the names of the commands stay the same across the different modes, it could also make sense for names like `hash-keys`, `hash-values`, and `hash-for-each` to be named simply `keys`, `values`, and `for-each`, as, being DSL macros, they would not conflict with the functions of those names, and, if we wanted, we could always `(require (prefix-in hash- qi/hash))` to restore the common names.

```
(~> (h) (-< keys values) ▽)
```

Of course, another approach we've talked about would be to define _generic_ operations like `length` to work with any sequence type, so that `(require qi/sequence)` would work in every case with the same syntax. But this comes with some performance challenges and will probably only be possible if we have generic deforestation, which seems a more tangible goal in this direction.

## Memory Benchmarking

[_This was discussed on Jan 31 --- Dominik, Jens, Sid and Stephen attended._]

We expect deforestation to result in faster performance, and we have benchmarks to prove that. But we also expect it to result in significantly better memory efficiency, but at this time, we don't have a way of seeing this.

There _are_ some clues in the data we have, however. Looking at the current benchmark charts generated by [`vlibench`](https://docs.racket-lang.org/vlibench/index.html):

<div align="center">
  <a href="https://drym-org.github.io/qi/competitive-benchmarks/"> <img src="https://github.com/user-attachments/assets/05c5d933-cb16-43b1-a4aa-d8db6a08c4c2" width=40%> </a>
</div>

Even after all the outliers are removed and garbage collection is accounted for, the charts still show these strange steps.

<div align="center">
  <img src="https://cdn.britannica.com/32/208532-050-7704E303/step-pyramid-King-Djoser-Saqqarah-Egypt.jpg" width=40%>
</div>

Dominik's analysis of this is that these are artifacts of the processor architectures used in benchmarking, and the points at which different caches --- L1, L2, L3, L4, and so on --- are exhausted. Tellingly, the jumps for the deforested benchmarks _trail_ the undeforested ones, typically by an order of magnitude difference in input size. This would be explained by the fact that the deforested versions use, as we expect, significantly less memory!

We don't have a clear idea at this time of how to measure memory usage within Racket, but doing so would be a valuable addition to `vlibench` and our CI benchmarking.

## Core Performance Issue

While running benchmarks to understand the performance regression of the "long functional pipeline" upon merging the release branch, we also had a chance to look at the benchmarks with fresh eyes :

```
Performance relative to baseline:
((pingala 266)
 (collatz 77)
 (factorial 65)
 (eratosthenes 24.6)
 (conditionals 24.22)
 (long-functional-pipeline 8.6)
 (double-list 3.51)
 (root-mean-square 3.4)
 (double-values 2.26)
 (filter-map-values 1.82)
 (range-map-sum 1)
 (composition 1)
 (filter-map 1)
 (filter-map (large list) 0.44)
 (filter-map-foldl 0.38)
 (filter-map-foldr 0.26)
 (range-map-car 0.22))
```

(_lower is better_)

Obviously, while Qi is faster than equivalent Racket on deforested functional list operations, it is still way slower for complex recursive algorithms, as we see here.

This is because such algorithms end up converting back and forth between lists and values every step of the way, that is, running into Qi's [core performance issue](https://github.com/drym-org/qi/wiki/Qi-Compiler-Sync-Jan-6-2023) when working with pure values (rather than collections like lists).

### Arity Optimizations in Qi and their Promotion to Racket

Sam P pointed out that one way we could improve this is to avoid creating lists of arguments in cases where they are immediately applied, and where the arity is in principle known. That is, avoid generating code like this:

```
(lambda args (apply qi-knows-arity-of-this args))
```

Sam T pointed out on Discord that this optimization could be done lower down in compilation, in the Racket compiler's `schemify` or `cp0` stages. This would allow Qi to benefit from the optimization but also would benefit any other code in the Racket ecosystem.

Doing the optimization in Racket is a little more challenging, however, as it requires carefully distinguishing and preserving the respective invariants of Racket and Chez Scheme. Additionally, the transformations at that level would be in low-level terms, since those compiler passes are expressed at or beneath the [Racket core language](https://docs.racket-lang.org/reference/syntax-model.html#%28part._fully-expanded%29), while the Qi compiler sits relatively high in the stack, and close to the user, so that the transformations would be expressed in Racket surface language terms.

We therefore felt that adding such optimizations to the Qi compiler would be a good first step, as it presents a lower barrier to entry. For each such optimization, we could suggest its candidacy for promotion into the Racket compiler, and get input and help from Racket core contributors on integrating any such optimizations upstream, creating a meaningful partnership with these deeper levels of the stack and the people that work on them.

A general principle that we came away with from these discussions is:

_Whenever an optimization would help Qi, if it isn't specifically derived from Qi's theory of optimization, it should be considered a candidate for promotion to the Racket compiler._

## Formalize Qi's Theory of Optimization

On that subject, we've made a lot of progress towards understanding [Qi's theory of optimization](https://github.com/drym-org/qi/pull/165), its handling of effects, and how, precisely, these are different from Racket's. Work still remains to be done on it, and that's another thing "in flight" that we hope to land soon.

## Community Compiler Competition

[_This was discussed on Jan 31 --- Dominik, Jens, Sid and Stephen attended._]

Which brings us to the most fun plan of them all. Qi's compiler architecture is now fairly well understood and stable. It is also _extensible_ and provides convenient ways for developers to add new compiler passes, each of which operates on the publicly advertised core language. We have reliable and thorough benchmarking. And finally, we have begun to understand Qi's theory of optimization and how it differs from Racket's.

All of these together are just the ingredients we need for ... a [community compiler competition](https://github.com/drym-org/qi/wiki/Qi-Meeting-Oct-11-2024#crowdsourcing-a-compiler)!

Enabling casual community members who may not even be Qi users to write compiler optimizations sounds like a tall order, but given all of these ingredients, it's not so unbelievable.

For instance, let's imagine a hypothetical series of optimizations.

Say the user enters:

```
(~> (~> sqr add1) sub1)
```

Naively, this compiles to something like:

```
(compose sub1 (compose add1 sqr))
```

But we could imagine a series of optimizations like the following:

0. Original

```
(~> (~> sqr add1) sub1)
```

1. Remove the duplicate wrapping `~>`:
```
(~> sqr add1 sub1)
```

2. Observe that `add1` followed by `sub1` is an identity transformation, a no-op.

```
(~> sqr)
```

3. Remove the `~>` composition since there is only one function in this flow.

```
sqr
```

… which should be much faster than the naive version!

### Submitting an Entry

An entry could be as simple as indicating two things:

1. An optimization rule or series of rules, as a pattern-based macro (e.g., a `syntax-parse` expression)

2. A strategy for applying them (e.g., _traverse_ the full syntax and apply the rule wherever we can, is a common strategy).

```
(define-qi-compiler-optimization
 (strategy traverse)
 (syntax-parse
   [(~> a (~> b ...) c ...) #'(~> a b ... c ...)]
   [(~> a ... (~literal add1) (~literal sub1) b ...) #'(~> a ... b ...)]
   [(~> a) #'a])
```

And that implements the sample optimization series above. Of course, we would need to implement the necessary macros to support this simple interface, as well as any supporting utilities for participants to validate optimizations.

We also discussed that if we do a compiler competition for the community, it would be wise to write tutorials for participation aimed even at non-Racketeers, as compilers are something that people in any language community could get excited about. We should also involve other languages in the Racket ecosystem that may be interested and in a position to write simple interfaces to contribute optimizations as entries (or at least write accessible materials for learning more about it), such as [Rash](https://github.com/willghatch/racket-rash), and potentially, Racket itself.

# Next Steps

(Some of these are carried over from last time)

- Implement more fusable stream components like `drop`, `append`, and `member`.
- Define the `define-producer`, `define-transformer`, and `define-consumer` interface for extending deforestation, and re-implement existing operations using it.
- Ensure (eventually) that both codegen and deforested runtimes are included in the info struct and not in the IR.
- Resolve the issue with bindings being prematurely evaluated.
- Fix the bug in using bindings in deforestable forms like `range`
- Finalize and document guiding principles for Git commits in the developer wiki
- Revisit [extending deforestation to multi-valued settings](https://github.com/drym-org/qi/issues/157).
- Write a proof-of-concept compiling Qi to another backend (such as threads or futures), and document the recipe for doing this.
- Ask Ben to review tests from the perspective of Frosthaven Manager.
- Review Cover's methodology for checking coverage.
- Document the release model in the user docs and announce the performance regression (and the remedy) to users.
- Improve unit testing infrastructure for deforestation.
- Discuss and work out Qi's [theory of effects](https://github.com/drym-org/qi/wiki/Qi-Meeting-Jan-26-2024) and merge the [corresponding PR](https://github.com/drym-org/qi/pull/165).
- Decide on appropriate reference implementations to use for comparison in the [new benchmarks report](https://drym-org.github.io/qi/competitive-benchmarks/) and add them.
- Decide on whether there will be any deforestation in the Qi core, upon `(require qi)` (without `(require qi/list)`)
- Continue investigating options to preserve or synthesize the appropriate source syntax through expansion for blame purposes.

# Attendees

Ben, Dominik, Ferdinand, Michael, Sam P, Sid, Stephen
