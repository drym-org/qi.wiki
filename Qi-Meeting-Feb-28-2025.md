# Compile Time

***Qi Meeting Feb 28 2025***

**Adjacent meetings:** [[Previous|Qi Meeting Feb 21 2025]] | [[Up|Meeting Notes]] | [[Next|Qi Meeting Mar 7 2025]]

# Summary

We discussed high level goals that have been identified for Qi, and narrowed down the ones that we want to work on next.

# Background

[Last week](https://github.com/drym-org/qi/wiki/Qi-Meeting-Feb-21-2025), we reviewed the day-to-day accumulated TODOs and brought them up to date, filing them appropriately. That was the the "read" stage in identifying next steps for Qi, if you will 😜. We still needed to "compile" medium to long term goals and prioritize what we want to work on, or evaluate, as it were. 😄 OK, I'll show myself out.

# Possible Goals

We reviewed this collected list of goals that [have been identified for Qi](https://github.com/drym-org/qi/wiki/Qi-Meeting-Jan-17-2025#whats-next-for-qi) in the community at various times.

1. Extensible deforestation
2. Generic deforestation (transducers)
3. Swappable semantics
4. "#lang qi" experiments
5. First class continuations
6. Pointfree libraries (qi/hash, etc.)
7. Language design and category theory
8. Theory of optimization
9. Benchmarking
10. Core values optimization
11. Compiler competition

We went through these one at a time.

# Extensible Deforestation

We are already in the midst of this and agreed that we will continue working on a nice interface for extending deforestation to user-defined operations.

# Generic Deforestation (Transducers)

We would like Qi's deforestation to be generic to any sequence the way that Clojure's transducers are. We needed to understand:

1. Is there something fundamentally different between transducers and stream fusion (the deforestation approach in Qi)?
2. Do producers and consumers need to be decoupled from the fusion pipeline in order to achieve generic operation?

## Transducers vs Fusion

Is there something transducers can do that fusion cannot, or vice versa?

### How do they work?

Transducers are based on the ["universality of fold,"](https://people.cs.nott.ac.uk/pszgmh/fold.pdf) that is, the ability of any sequence operation to be expressible as a fold. A fold uses a _reducing function_, that is, one with the signature `a -> b -> b` (e.g., `+` or `cons`), to iterate through the values of a sequence and produce a result computed from the entire sequence. The result could be another sequence, or a "reduced" value like a sum, or many other things, as it is quite general. Theoretically, folds can compute the class of "primitive recursive" functions, which includes arithmetic operations, sorting, and more. But it seems that with sequence operations in general, folds can not only express them but do so in a _single fold_, making a single pass over the input.

Transducers leverage this insight to compose reducing (`a->b->b`) functions and apply the composed function to the input elements individually in a fold operation. After all, the final, composed, sequence operation must itself be expressible as a single fold, and composing the individual reducing functions in the natural way constructs the (or at least, one) reducing function to achieve that composed operation.

Stream fusion expresses arbitrary sequence operations in terms of a tuple of functions named `done`, `skip`, and `yield`. Each operation can make the determination, upon processing an input value, to terminate the sequence, skip a value, or produce a fresh value and any state (such as the rest of the sequence).

The `yield` operation accepts a value and a state and produces a value and a state, so it seems equivalent to a reducing function if you squint a bit. In order for reducing functions to indicate early termination or skipping values (neither of which are entailed in ordinary folds), [special sentinel values are needed](https://clojure.org/reference/transducers#_early_termination) in Clojure's transducer implementation. These sentinel values appear equivalent to fusion's `done` and `skip`, so that, ultimately, transducers and stream fusion seem to be equivalent in their expressive power.

It would be useful to study them further and formally establish their equivalence, but for now, our working understanding is that they are theoretically equivalent.

### Tour of Transducers

To give a sense of their use in practice, Jacqueline showed a number of handy tranducer interfaces she has written in Rebellion, including:

- [grouping](https://docs.racket-lang.org/rebellion/Entries.html#%28def._%28%28lib._rebellion%2Fcollection%2Fentry..rkt%29._grouping%29%29)
- [batching](https://docs.racket-lang.org/rebellion/Transducers.html#%28def._%28%28lib._rebellion%2Fstreaming%2Ftransducer..rkt%29._batching%29%29)
- [windowing](https://docs.racket-lang.org/rebellion/Transducers.html#%28def._%28%28lib._rebellion%2Fstreaming%2Ftransducer..rkt%29._windowing%29%29)
- [and more](https://docs.racket-lang.org/rebellion/Transducers.html#%28def._%28%28lib._rebellion%2Fstreaming%2Ftransducer..rkt%29._sorting%29%29)

We generally had the impression that each of these operations could in principle just be ordinary sequence APIs, like the ones we might find in `racket/list`, except that, crucially, transducers compose these operations so that they remain efficient, processing the input just once and constructing no intermediate representations. Whereas any such APIs in `racket/list`, if composed, would construct intermediate representations each time. Said another way, transducers provide a language for writing such APIs so that they are efficient and efficiently composable with one another, and may therefore reuse other such APIs in their implementation. On the other hand, each API in `racket/list` must have a custom implementation, and cannot reuse the other `racket/list` APIs in their implementation, if they are to remain efficient.

We felt that transducer interfaces of this kind would be valuable for expressing signal processing computations like Nyquist sampling, generating a sequence of frequency peaks derived from the input, or in information theory settings like computing Hamming codes.

### Assessment

This kind of efficient composition is also what stream fusion achieves, of course.

One big difference is that transducers are invoked at runtime, whereas fusion is typically done at compile-time.

In one respect, we felt that this was just incidental, as we could in principle implement a runtime interface to either, and likewise, implement transducers in a compiler (operating under the impression we came to that they are theoretically equivalent). Yet, a more significant consequence of operating at compile-time is that once the fused streams are produced, they are not composable _at runtime_. Separately defined flows would be separately deforested. It would take some nonlocal static analysis (of the kind that may be possible in a "#lang qi") to remedy this.

From a UX standpoint, a key difference is that a compile-time approach _implicitly_ rewrites ordinary sequences of functional operations written by the user, while a runtime approach is invoked explicitly via a special interface separate from these built-in sequence operations. The former thus presents a much simpler interface, saving the user the trouble of making these performance assessments that are fairly deterministic, and which are amenable to compile-time heuristics. Indeed, some in the Clojure community recommend [_always_ using transducers](https://dawranliou.com/blog/default-transducers/). But they must rely on mere convention (which, certainly, has its place), and on an [awkward specialized interface](https://andreyor.st/posts/2024-01-31-using-transducers/), instead of just being able to write idiomatic code and not worry about this at all. A compile-time approach seems preferable, from this perspective.

Finally, there is another noteworthy difference. Qi allows elegant computations in terms of a variable number of values, where every flow may consume and produce an arbitrary number of values. This makes the language expressive, but comes at a cost: the need for frequent conversion between lists and values. Indeed, in the past we've referred to this as Qi's [core performance problem](https://github.com/drym-org/qi/wiki/Qi-Compiler-Sync-Jan-6-2023). For example, in nice flows like this one that operate on pure values:

```
(define-flow count
  (~> (>< 1) +))
```

Each component flow must first collect the variadic inputs into a list before once again producing values as output. Likewise, the next flow must do the same thing. This ends up making a significant difference in performance especially in recursive flows where this cost compounds.

It would be better if we could avoid intermediate representations here.

A long time ago, Jair noticed the similarity of Qi's operation on pure values to Clojure's transducers composing functions that operate on pure values (and indeed, as we now know, to the same property of stream fusion), and now in retrospect, had suggested that Qi take advantage of such an approach to avoid the intermediate representations (there was even an allusion to this in the [original Qi talk](https://www.youtube.com/watch?v=XkIoGmWkEpM) at RacketCon, based on his input way back then!).

We cannot use our existing implementation of stream fusion for this as it operates in terms of a single value being passed between components. We could even perhaps generalize it to a _fixed number_ of values without performance penalty.

But Qi flows in general don't produce a fixed number, and may even produce none, so it may be that a parallel implementation of fusion would be needed that could be used in multi-valued settings like computations on pure values. It would be interesting to see how Clojure transducers do it, as they do support an arbitrary number of values. How do they manage to avoid packing and unpacking these values at each stage?

## Extract Producers and Consumers?

We discussed the other main question, regarding genericity -- is it necessary to decouple producers and consumers from the fusion pipeline in order for it to be generic?

We felt that stream fusion fundamentally operates on _streams_ of values, not on lists, so it is technically _already_ generic. We currently do have an implicit list->stream conversion at the start of the deforested pipeline, and a corresponding stream->list at the end, but only if an explicit producer and consumer haven't been indicated.

So we felt that even something as simple as this could work to deforest vector operations:

```
(~> (my-vector) vector->list ... (map f) ... list->vector)
```

… if we added `vector->list` and `list->vector` themselves as a producer and consumer, respectively.

It does require the user to explicitly translate to and from a list so that the fusion pipeline is in terms of lists _at least from a user perspective_. But we could potentially introduce a runtime type check at the beginning of the pipeline and the type translations on either end, during compilation, to make it generic from the user's perspective. As these are one-time costs rather than dependent on input length, they shouldn't affect asymptotic performance.

This would suffice for the stream-based `map` and `filter`, but in the event the sequence is not deforested (say, the sequence comprises just one deforestable operation), then we would also need to ensure that code generation (the final stage of Qi compilation to Racket) produces a generic `map` or `filter` operation. Alternatively, we could _always_ use the deforested runtime for sequence operations, although that would be less efficient in such edge cases.

## Takeaways

We felt that sticking with a compile-time approach is the best option (either fusion or transducers should suffice, and we already have a solid implementation of the former), and there are nice features in Clojure's implementation that we still do not have, and which would be great to emulate.

There was broad interest in pursuing generic deforestation with Qi.

(Note: also see "Core Values Optimization" below regarding the potential value of implementing transducers at the Racket level.)

# Swappable Semantics

This is another one that we talked about for a while, and there was obviously some excitement to pursue this.

One new direction that came up in discussion this time was that GPU optimized libraries and frameworks often "feel like a hack job." But if we could offer a `qi/cuda` dialect that compiles to the CUDA framework, it could be an elegant way to write GPU-optimized code, which especially nowadays could be quite valuable for AI applications.

Dominik has access to some serious hardware for a contract he is working on, and this hardware is likely to sit idle for much of the duration of the project, so it's possible he could use it to show benefits of such a `qi/cuda` dialect that may run matrix operations on GPUs, or even a `qi/future` dialect parallelized on multiple cores. The hardware in question has an H100 graphics card (weighing in at $30k! "Don't drop it." - Jacqueline), 1 TB of RAM, and 128 cores!

## LOP: One Level Deeper

Jacqueline pointed out that Racket offers a lot of composability above the level of the VM, but not so much in the VM itself. She suggested it could be valuable if Racket could allow composing custom VMs from simple parts, for instance, excluding continuations but including GPU support, and so on. Then, if [linkets](https://docs.racket-lang.org/reference/linklets.html#%28tech._linklet%29) could be tagged by the VM they are compiled for (or by the components of the VM-to-be-composed), they could coexist by leveraging separate VMs, and using no more functionality than they actually need (maybe the shared components of VMs could even be shared across compiled modules?).

This could be interesting to develop as we think about more ways to usefully collaborate with Racket compiler development.

## Takeaways

There was broad interest in pursuing this.

# "#lang qi" Experiments

Ever since Ben presented [Curlique](https://benknoble.github.io/frosthaven-manager/Developer_Reference.html#%28part._curlique%29), we've been [experimenting with a top level language](https://github.com/countvajhula/raqit) (#lang) that exhibits seamless flow-orientation.

This has mostly felt like a side project (even a guilty pleasure, for Sid), but in discussion today there was interest expressed in some new possibilities a toplevel language would open the door to, including:

- it could be more aggressive than Racket at parallelizing things. This would be especially compelling when combined with the `qi/future` idea — that is, we could invoke that dialect of Qi to seamlessly parallelize computations, using the same language (Qi) that is pervasively available in other contexts to compose functions (i.e. the usual Qi dialect)
- a toplevel language could do nonlocal static analysis, composing separately defined fusable list operations

This is aside from the benefits we've already discussed before, of curating for the user an optimal subset of Racket, presenting a small language that [fits in your head](https://countvajhula.com/2024/12/09/langs-that-fit-in-your-head/), made up of small and expressive DSLs for each language facility.

## Takeaways

Surprisingly (as there was [lukewarm reception](https://github.com/drym-org/qi/wiki/Qi-Meeting-May-3-2024) the last time this was discussed!), this time there was some enthusiasm. Some of these new directions that emerged surely helped make the idea of a "`#lang` with seamless flow-orientation and the best of Racket" more compelling. Certainly a `#lang` could provide a platform to unify all of the diverse project directions, including, especially, the variant dialects of Qi.

# First Class Continuations

Many people have expressed interest in first class continuations in Qi, including Dominik, Jair, Noah and Sid. But we still don't have any clear use cases identified besides that being able to do things like `(~> (-< portal-1 portal-2) combine ...))` seems really cool. Jacqueline has a term for such things that are cool but don't have a specific application: "shiny problems."

Dominik mentioned how [Actor Basic](https://joe.cz/rrll/RRLL__Actor_Basic.html) introduced continuations to be able to achieve a specific goal: deterministic concurrency across actors. This made it a kind of "flow-oriented Esterel." (referring to [Robby's talk at RacketCon 2023](https://www.youtube.com/watch?v=qq1TDJky__s)).

We agreed that we need to identify similar specific goals that may be compelling for Qi, such as whether it could help model exceptions within flows, or implement some useful functionality at the user level without requiring us to augment the language in other ways.

We also noted that technically, Qi already has first class continuation support since continuations are just functions, and functions are flows. What's missing is the ability to capture the continuation without escaping to Racket, and perhaps, more importantly, having a proper design for continuations in Qi and understanding their meaning within a flow context, and their implications for Qi's compiler and theory of optimization. For instance, maybe a special continuation-aware tee junction would be more useful, as it could capture return continuations before escaping, and facilitate bidirectional exchange through cooperation with other continuation-aware forms.

So shiny!

We all agreed that more research is needed before we can pursue this shiny problem.

# Pointfree Libraries (qi/hash, etc.)

We felt that providing such libraries (analogous to `qi/list`) could be convenient for users, but we weren't able to identify any specific compelling reasons for pursuing these, especially since we don't have any compiler benefits we can offer here at this time. We felt that generic deforestation is a more worthy goal.

# Language Design and Category Theory

We agreed we would continue to pursue this, reconciling Qi's design goals of being fun and intuitive for Racket users while also finding natural generality in category theory, supporting Noah, Nia, Sergiu and anyone else taking the lead here.

# Theory of Optimization

Sid will continue work on the [PR for this](https://github.com/drym-org/qi/pull/165), after incorporating our very productive discussions on this from last year.

# Benchmarking

## Memory Benchmarking

Memory benchmarking is the main thing we don't yet have here. In his initial attempts to get accurate tracking of memory allocation, a while ago, Dominik felt that custodians perhaps didn't provide the required level of granularity, though he didn't spend a lot of time digging into it then. Jacqueline mentioned there are ways to get it to provide that level of granularity by providing the right flags, so Dominik plans to take another look at it.

## Reference Benchmarks

We also noted that currently there is some copy-pasting involved in writing benchmarks for `vlibench`, and it would be useful to unify some representations to avoid that. We also would like to include additional reference benchmarks like `racket/sequence`.

# Core Values Optimization

Frequent conversions between values and list representations, especially in cases where we are doing list-like operations on large sets of values, remains Qi's ["core performance issue."](https://github.com/drym-org/qi/wiki/Qi-Compiler-Sync-Jan-6-2023) We did not identify any specialized solutions to invest in at this time, and as discussed in the section on transducers, compiling pure values computations to a variadic fusion runtime seems more promising than a specialized solution here.

Yet, another option is to implement something like transducers directly in [Racket's implementation of continuations](https://docs.racket-lang.org/reference/eval-model.html#%28part._values-model%29) (as Sid suggested in the original Qi talk), which pass values between intermediate steps in a computation in the Racket (Chez) VM. If feasible, this would solve Qi's core performance problem while also bringing these benefits to the broader ecosystem. This approach might also benefit from the "composable VMs" approach advocated by Jacqueline, if certain Racket applications benefit from the transducing strategy while others don't.

# Compiler Competition

Stephen wasn't entirely convinced in previous discussions that a compiler competition could be widely engaging, but recently has noticed that people in software communities seem to have a special affinity for compilers. Dominik mentioned how he has rarely set out to write a compiler but has often ended up writing a language or compiler accidentally! Jacqueline summarized the phenomenon by observing that compilers are "a culturally valued artifact."

We felt that to maximize the appeal, such a competition could be broadened to include [Resyntax](https://docs.racket-lang.org/resyntax/) rule submissions, as well as submissions to anything else in the community that's rule-based and compiler-like. This could include compilers for other DSLs (perhaps [Rash](https://github.com/willghatch/racket-rash)) or even Racket's own compiler.

Mitigating considerations include: we have the infrastructure in place to make it reasonably easy to contribute such rules to Qi (and likely to Resyntax), but there are many deeper compiler considerations like generic deforestation that are unlikely to be accessible in such a competition format. Also, some optimizations may satisfy the needs of the competition (for instance, using facilities from Rebellion to optimize certain Qi flows), but would not actually be usable in the Qi compiler (e.g., due to introducing external dependencies). Finally, it's unclear how easy it would be to contribute such rules to projects other than Qi, including the Racket compiler. Some work would be needed, surely, on a competition-ready interface to these projects (and even for Qi, though we have been preparing for this), if we are to hold a broad community compiler competition.

Finally, we recalled that a couple of years ago, Micah Cantor noted in his [talk at RacketCon](https://www.youtube.com/watch?v=TLHYhiyuank) that writing a compiler for a `#lang` in the Racket ecosystem has a different structure than the traditional one, where we first need to read the input to produce symexes / S-expressions before continuing with expansion of macros and then, finally, compilation. Yet, Racket's documentation does not address this difference from the traditional model at all, and is targeted at people who are already familiar with the ["bicameral" nature](https://parentheticallyspeaking.org/articles/bicameral-not-homoiconic/) of Racket's parsing pipeline. In order to appeal to the compiler crowd outside the Racket community (which would be one goal of the competition), we would need to bridge this gap.

# The Compiled Output 😄

Summarized result of our discussions regarding directions to pursue for the project.

(Names of main contributors to each in brackets, if already in progress)

## In Progress

- Extensible deforestation [Dominik]
- "#lang qi" experiments [Sid]
- Language design and category theory [Ben, Noah, Sid]
- Theory of optimization [Michael,Sid]
- Benchmarking [Dominik]

## Will Do

- Generic deforestation (transducers)
- Swappable semantics
- Compiler competition

## Maybe Later

- First class continuations
- Core values optimization

## Won't Do

- Pointfree libraries (qi/hash, etc.)

# Next Steps

(Some of these are carried over from last time)

- Define the `define-producer`, `define-transformer`, and `define-consumer` interface for extending deforestation, and re-implement existing operations using it.
- Implement more fusable stream components _like_ `drop`, `append`, and `member`. [issue #118]
- Ensure (eventually) that both codegen and deforested runtimes are included in the info struct and not in the IR.
- Resolve the issue with bindings being prematurely evaluated. [issue syntax-spec#61]
- Fix the bug in using bindings in deforestable forms like `range` [issue #195]
- Write a proof-of-concept compiling Qi to another backend (such as threads or futures), and document the recipe for doing this.
- Review Cover's methodology for checking coverage (e.g. wrt. phases) [related issue: #189]
- Improve unit testing infrastructure for deforestation.
- Decide on appropriate reference implementations to use for comparison in the [new benchmarks report](https://drym-org.github.io/qi/competitive-benchmarks/) and add them.
- Decide on whether there will be any deforestation in the Qi core, upon `(require qi)` (without `(require qi/list)`)

# Attendees

Dominik, Jacqueline, Sid, Stephen
