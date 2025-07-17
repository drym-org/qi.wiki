# Qi: Top Chef Edition

***Qi Meeting July 9 2025***

**Adjacent meetings:** [[Previous|Qi Meeting July 3 2025]] | [[Up|Meeting Notes]] | [[Next|Qi Meeting July 16 2025]]

# Summary

We discussed Qi's binding rules for the `tee` form and came up with an ideal set of rules for it. We then went about seeing if they could be enforced either by Syntax Spec or by the Qi compiler, and came up with some options. We also discussed some edge cases in bindings, and Qi's binding model in the abstract.

# Background

A lot of folks had dropped many hints that they would be there for this week's "Top Chef" edition of the Qi meeting. It could have been big! But ultimately, only Stephen, Dominik and Sid made it to the kitchen this week.

We recently discovered [Cassandra's binding](https://github.com/drym-org/qi/wiki/Qi-Meeting-June-20-2025#cassandras-binding), which complicates plans for exploring alternative backends. We wanted to find a way to close the box to avoid solving the problems arising from the deluge.

# Top Chef

As expected, Stephen was hard at work on dinner as the meeting was getting started, and was getting some pizzas ready to go in the oven. He was only able to stay for a short while, but he did share the finished product on Discord:

<div align="center">
  <img src="https://github.com/user-attachments/assets/b1538d0b-21fc-404a-9641-f71a03f4d18c" width=32%>
</div>

Sid was also making focaccia today (mostly after the meeting), and that turned out pretty good, too:

<div align="center">
  <img src="https://github.com/user-attachments/assets/92dfae9e-dc93-40fe-8123-57900c0cc886" width=27%>
</div>

# Qi's Approach to Bindings

We've recently been making changes for consistency in scoping rules across Qi forms, including, in particular, a change to allow `if` conditions to bind both alternative flows as well as downstream (formerly, `if` did not bind downstream).

In this connection, Dominik shared an example of code he's worked on for a triangle rasterizer using baricentric coordinates. In order to minimize computations to just the necessary ones as it is a CPU-intensive application, he has written many elementary conditions as well as composed ones, and then checks the exact one he needs at each stage of a computation to guard against redundant work. He felt that although fairly specialized, this pattern, of binding the result of conditions to avoid reevaluating them if they are needed later, is a common pattern in software development. It would seem that Qi's ability to bind the result of conditions would support this pattern (and someday, Dominik hopes to wire his 3D rendering engine's various high level components together using Qi, as he feels it would express the high level systemic operation well), so it seems to have practical value.

OTOH, in reviewing [the PR introducing the change](https://github.com/drym-org/qi/pull/201) to `if` binding rules, Ben had expressed the concern that the ability of a nested form to bind outside what appears to be its lexical scope felt "nonlocal" and "dynamic." There was some discussion on the PR, and we observed that the recent changes only make the behavior of `if` consistent with a scoping strategy we have already adopted since the beginning with `~>` (that is, that bindings are scoped to the outermost threading form, regardless of how nested it may be). But that strategy, too, was adopted on practical rather than formal grounds.

Indeed, we realized, Qi's approach to bindings is yet to be formalized.

## Formalizing Qi's Approach

Sid wondered if Qi's bindings *are* in fact dynamic, since, in a sense, earlier flows bind later flows in order of "time." But Eutro had pointed out that there is nothing truly dynamic, as the binding is always statically resolvable. So it is indeed lexical, even if the scope isn't textually contained inside a binding form.

So it is lexical yet feels dynamic. What could account for this, formally? In the meeting, we wondered if perhaps bindings could be considered an "effect," in which case, it would make sense that the scope would be "well-ordered" in the sense of effect dependencies in Qi's [theory of optimization](https://github.com/drym-org/qi/pull/165). Dominik expressed doubt that bindings could be considered effects in this way as there is no mutation involved, on the surface. A binding in a functional language just associates a name with an immutable value. So it is "pure" in this sense.

Yet, under the hood, the actual implementation of Qi bindings involves a `set!` operation at the site of the `as` binding form, entailing an antecedent wrapping of the entire flow with a `let` binding form --- a standard approach called A-normal form (aka "lifting lets"). If we pierce the surface abstraction for a moment, then this is indeed an instance of mutation within a broader lexical scope. So if we see `as` as `set!` of an implicit nonlocal variable, we could indeed treat this as an effect, and then it would fit neatly into Qi's theory of effects, and it could explain why Qi bindings *should* have *well-ordered* scope, which is effectively the rule we've adopted out of practical considerations.

Of course, technically, perhaps, we must not see through the surface abstraction in formalizing aspects of the language. So this might just be one of those convenient theoretical tricks like "renormalization" and the "small angle approximations" used in physics, where it works and feels right, but which isn't always formally clear cut.

But there might be a path to formalizing this. To sketch one possible approach, consider these two flows:

```
;; Flow A
(~> (1 2)
    (~> (== (as x) _) add1)
    (-< _ (gen x))
    +)
;; => 4

;; Flow B
(let ([x (void)])
  (~> (1 2)
      (~> (== (esc (λ (arg) (set! x arg) (values))) _) add1)
      (-< _ (gen x))
      +))
;; => 4
```

The latter incorporates the compiled form of the binding but is otherwise identical to the former. With this change, the latter remains a Qi flow, and its semantics are (perhaps?) provably equivalent to the former flow (TODO: are there any tools of the PLT trade that would establish a usable result of this kind in a standard way?). Now, as the latter clearly includes an effect, we assert that the theory of effects (that is, entailing guarantees on effects) applies to it. Together, these two results could establish that the TOE and its attendant guarantees should apply to the former flow, as well.

In particular, the TOE guarantees that if there is a logical dependency of the output of a flow invocation f₂ on that of another invocation f₁, then the effects in f₂ must follow f₁ as well.

But here, in flow B above, the result of mutation *isn't an output*. We could potentially construct yet another equivalence, of the above flow with one where the binding is replaced with an explicit extra value being introduced into the flow. If we could show the equivalence of the flow *with* the binding with this constructed flow of [volume](https://docs.racket-lang.org/qi/Principles_of_Qi.html#(part._.Flows_as_.Graphs)) n+1 at every point *without* the binding (developing this as a basis for formal handling of bindings within Qi, in general), then we could, at last, use the well-ordering guarantee to conclude that binding follows well-ordering.

Feels a bit contrived, but there might be something there 😝

## So What is Qi's Binding Style?

Referring to the terminology in [this resource](https://www.cs.cmu.edu/Groups/AI/html/cltl/clm/node43.html), it appears that Racket bindings would be considered to have *lexical* scope and *indefinite* extent. It would seem that Qi bindings have *well-ordered* scope and *indefinite* extent. Furthermore, well-ordered scope must be a special case, a subset or subgraph, of lexical scope (TODO: in what sense, precisely?).

# Cross-language Binding?

We discovered that a Qi binding could be referenced in a downstream Racket expression wrapped with `esc`:

```
(~> (3) (as num) (esc (λ () num))) ; 3

(~> (3) (as num) (esc (☯ (gen num)))) ; 3
```

… but a Qi binding made within a nested use of `flow` *inside* this Racket expression does not bind downstream Qi flows in the containing (outer) flow:

```
(~> (3)
    (as num)
    (esc (☯ (~> (gen num) (as num-too))))
    (gen num-too)) ;ERROR: unbound identifier
```

Although it seems to make sense that the bindings guarantees do not cross the boundary of the use of an *interface macro* between the two languages (in this case, ☯ on the third line), we were unsure whether this asymmetry could be confusing in practice, and whether it should be considered expected behavior or not.

# Tee Junction Scoping Rules

We recently discovered that "Cassandra's binding" --- that is, tines of the tee junction binding other, succeeding, tines --- implies undesirable dependencies that would constrain (or at least, significantly complicate) possibilities with alternative compilation backends.

Without the peer-binding behavior, we could easily support backends including:

- Futures
- Places
- [OpenCL](https://en.wikipedia.org/wiki/OpenCL)
- CUDA
- Cloud platforms, including AWS Lambda

But with the peer-binding behavior, we would need to enforce the bindings dependency graph via special mechanisms for each backend, for example, a [`sync`](https://docs.racket-lang.org/reference/sync.html#%28def._%28%28quote._~23~25kernel%29._sync%29%29)-based mechanism for futures.

Some time ago, we had discussed that the desired tee junction scoping rules, of binding downstream but *not* binding peers, weren't supported in Syntax Spec, as it [implies a DAG-structured binding model](https://github.com/drym-org/qi/wiki/Qi-Compiler-Sync-Sept-30-2022#tree-vs-dag-binding-models) rather than the tree-structured model employed by Racket itself.

We discussed then that we could [consider runtime checks](https://github.com/drym-org/qi/wiki/Qi-Compiler-Sync-Nov-18-2022#declaring-scoping-rules) to validate binding rules that can't be asserted at compile time. But that would mean distinct, independent, implementations checking bindings for each backend, which wouldn't be ideal.

We wondered why the desired bindings rules imply a DAG, since it seems that we're only imposing additional constraints on the binding structure, "pruning the tree," as it were, rather than introducing additional structure.

The ideal rules we would like the tee junction to exhibit are:

1. Tines (or branches) of the tee bind downstream.
2. Tines do not bind each other.
3. Shadowing across tines is explicitly disallowed via a compile-time error.

These rules are closely analogous to Racket's `let` form, if we consider the binding clauses to be branches of the tee junction, and the body to be the flows downstream of the `tee`.

As `let` obviously follows tree-structured binding, we wanted to see whether we could model the behavior of the `tee` junction as a `let` form using a kind of "reverse Petrofsky extraction," treating each branch of the tee junction as having an implicit `as` binding at the end.

After some effort at making this model express `tee`'s actual behavior, we eventually ended up needing to use a `let*`, thus finding an isomorphism of `let*` to `tee` instead of `let` to `tee`, which seemed to substantiate that binding downstream without binding peers would not be possible using tree-structured scope, after all (TODO: not sure I understand this!).

## Enforcing DAG-structured Rules in the Qi Compiler

If it isn't possible to do out-of-the-box with Syntax Spec, then there are a couple of alternatives we could consider:

1. Implement the binding rules as a runtime check.
2. Implement checking of binding rules as a compiler pass.

The former would not be ideal, as already discussed.

For the latter, we considered introducing an additional bindings analysis pass, prior to the existing compilation of bindings.

This pass would collect bindings for each branch of a tee junction (for which we could use the existing `bound-identifiers` function used in the bindings pass), and then:

1. Identify peer references and raise an error.
2. Identify shadowing and raise an error.

With these two added checks, the existing binding rules for `tee` enforced by Syntax Spec should suffice for our needs, as we would simply be layering these additional constraints onto those more liberal rules.

We discussed whether it would be OK to simply compare bindings and references symbolically, as datum literals. Might there be cases where this wouldn't work, or would be unsound, for some reason?

We felt we should run this idea by Ben, Eutro, and Michael.

# Next Steps

(Some of these are carried over from last time)

- Get feedback on implementing DAG binding rules for tee as a compiler pass.
- Return to developing Qi's theory of effects, including accounting for binding rules.
- Write phase 1 unit tests for inlining.
- Get feedback on `try` binding syntax.
- Create an issue for the general bindings syntax to get feedback on it.
- Consider defining a formal semantics for Qi using Redex.
- Start organizing `qi-lib` into `qi` and `qi/base` collections
- Invite Sam to tell us about data sharing approaches used in the `uke` library
- Fix linking of bindings issue in Qi docs.
- Ready the inlining PR to be merged and tag for code review.
- Publish `qi/class` in some form.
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

Dominik, Sid, Stephen
