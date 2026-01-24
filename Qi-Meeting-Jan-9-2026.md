# Designing a Multi-language Macro System

***Qi Meetings during the holidays, Nov-Jan, 2025***

**Adjacent meetings:** [[Previous|Qi Meeting Nov 21 2025]] | [[Up|Meeting Notes]] | [[Next|Qi Meeting Jan 23 2026]]

# Summary

We made some progress on a proof-of-concept multi-language macro system as part of the [`#lang raqit` experiments](https://countvajhula.github.io/raqit/), and uncovered some challenges when generalizing it to user-written DSLs.

# Background

As part of his recent forays into the rabbit hole of reader extensions and language design for `#lang raqit`, Sid implemented a multi-language `macro` form capable of extending either the host language (in this case, Raqit, but not necessarily) or Qi (one particular hosted DSL). We wanted to generalize this form so that it could be used even to extend user-written DSLs.

# `macro`

The `macro` form in `#lang raqit` is simple and retains the expressiveness of Racket's forms. Here are some basic examples of its use:

```
;; Host-language macro
(macro (where e b ...)
  (let (b ...) e))

(where (+ a b)
  [a 3]
  [b 5]) ;=> 8

;; Qi macro
(macro ☯(pare car-flo cdr-flo)
  (group 1 car-flo cdr-flo))

(☯(pare _ +) 1 2 3) ;=> 1, 5
```

`macro` supports both single as well as case-based macros, and these rewrite to the appropriate language's syntax-parse macro-defining forms, e.g., `define-syntax-parse-rule` or `define-qi-syntax-rule`, behind the scenes.

The `☯floe` here is reader syntax that produces `(#%flow floe)`, where `#%flow` is Qi's usual `flow` macro. Note that, as any wrapping parens in `floe` are preserved inside `#%flow`, for example, `☯(~> f ...)` is sufficient in Raqit, cf. `(☯ (~> f ...))` in Racket. Indeed, it is this compact flow syntax --- first seen in [Curlique](https://github.com/drym-org/qi/wiki/Qi-Meeting-May-3-2024#curlique) --- that motivated our "Raqit" explorations in the first place.

# The Challenge

The above *already works* in `#lang raqit`. But it only works for DSLs that *come built-in*. We'd like the same `macro` form to also be user-extensible to other (specifically Syntax Spec) DSLs. That is, it would be ideal if we could make `macro` itself macro-extensible.

A macro-extensible DSL? Of course, Sid figured, we could use Syntax Spec for this.

But his first approach didn't work out.

## First Approach --- "Pass Through" DSL

The first approach involved:

1. Writing a `mac` DSL in Syntax Spec that compiles directly to macro-defining forms (e.g., `define-syntax-parse-rule`)

2. Writing a macro for `mac` named `#%flow` that compiles to Qi macro-defining forms (e.g., `define-qi-syntax-rule`).

Note that this bypasses any notion of a "core language" for the DSL (effectively always using something like Qi's `esc`).

3. Writing a `macro` Racket macro that delegates convenient reader syntax to a standard use of `mac`, achieving the current syntax as seen in the above examples.

[The initial code](https://gist.github.com/countvajhula/1b2dec1cfba11a864d50e453d75c9212/4aba88507748ac8d5af17a0267428688ae23d12f).

When Sid tried this, Syntax Spec complained:

```
/Applications/Racket-Latest/collects/syntax/parse/define.rkt:13:7: define-syntax: not allowed in an expression context
  in: (define-syntax my-mac (syntax-parser/template (define-syntax-parse-rule (my-mac a) a) (((~var my-mac id) a) a)))
 /Applications/Racket-Latest/collects/syntax/parse/define.rkt:13:7
```

When we stepped through this with the macro-stepper in the meeting, it appeared that Syntax Spec wraps its produced syntax with `(expression ...)`, which perhaps disallows compiling to *definitions*, expecting specifically an *expression* instead.

## Second Approach --- Generic Parser DSL + Separate Defining Forms

In the meeting, we then tried a second approach, of compiling `mac` to a generic `syntax-parser` expression, not coupled to any particular language, and then making the host-language `macro` do the heavy lifting of accepting a DSL extension class and compiling to a syntax parser (via use of `mac`) that is then bound using `define-dsl-syntax` or `define-syntax`, as appropriate.

After some hacking we managed to prove out the scaffolding for this approach, which Sid finished up after the meeting.

[Code for the second approach](https://gist.github.com/countvajhula/1b2dec1cfba11a864d50e453d75c9212/22ef95d004390791ad36e3f6152573e0b3072f85).

We discussed that in this second approach, the `mac` DSL is hardly necessary at all, as we might as well compile `macro` directly to Syntax Parse and to the appropriate defining forms, without a Syntax Spec intermediary. `mac` could still provide some syntactic sugar by virtue of the fact that it exists in a distinct binding space from the host language, thus allowing, for example, use of binding forms named `let` and `def` (or `define`, in Racket), instead of `with-syntax` or `#:with`.

But there were deeper problems. The user experience with this approach isn't nearly as nice as the former. In order to define a DSL macro, one would have to:

```
(macro (dsl qi-macro) (pare car-flo cdr-flo)
  #'(group 1 car-flo cdr-flo))
```

At that point, we might as well use separate forms for host and DSL macros, as the benefits here are questionable at best, and insubstantial.

## Ideal Design

A sketch of one ideal design is the following:

There could be two hosted DSLs, `mac` and `defmacro` (with apologies to Common Lisp expats). The former produces a generic syntax parser *expression*, while the latter produces a *definition* binding it as a macro in the appropriate language. Finally, there would also be a superficial host-language `macro` that delegates convenient reader syntax to these, as appropriate.

Macros are defined this way:

```
(macro (backlist v ...)
  (let ([(w ...) (reverse (syntax->list #'(v ...)))])
    #'(list w ...)))
```
or alternatively:

```
(macro (backlist v ...)
  (def (w ...) (reverse (syntax->list #'(v ...))))
  #'(list w ...)))
```

Note the use of familiar names for binding forms (e.g., in Raqit, `def` and `let` bind ordinary variables), as Syntax Spec DSLs exist in a distinct binding space, and thus these names do not collide with those of the host.

As `defmacro` is macro-extensible, DSL macros such as Qi macros would be defined via a macro, say `#%flow`. Then, leveraging the reader syntax for Qi (or another DSL), Qi macros could be defined as:

```
(macro ☯(<~ f ...)
  (let ([(g ...) (reverse (syntax->list #'(f ...)))])
    (~> g ...)))
```

All of these expand to uses of the `defmacro` and `mac` hosted DSLs, something like:

```
(defmacro backlist
  (mac (rule (_ v ...)
         (let ([(w ...) (reverse (syntax->list #'(v ...)))])
           #'(w ...)))))

(defmacro (#%flow <~)
  (mac (rule (_ f ...)
         (let ([(g ...) (reverse (syntax->list #'(f ...)))])
           #'(~> g ...)))))
```

... which ultimately would likely expand to something like:

```
(define-syntax backlist
  (syntax-parser
    [(_ v ...)
     #:with (w ...) (reverse (syntax->list #'(v ...)))
     #'(w ...)]))

(define-dsl-syntax <~ qi-macro
  (syntax-parser
    [(_ f ...)
     #:with (g ...) (reverse (syntax->list #'(f ...)))
     #'(~> g ...)]))
```

### Benefits

The benefits are subtle but could have a dramatic impact on usability:

1. Users would only learn a single pattern-based language, and would be able to use it to write macros in any language, including both host as well as DSLs, and it unifies both case as well as rule forms --- i.e., just `macro`, rather than `define-syntax-parse-rule`, `define-syntax-parser`, `define-qi-syntax-rule`, `define-match-expander`, etc.!

In this respect, it is similar to Rhombus's `macro` form, although with an emphasis on generic DSLs rather than the latter's emphasis on syntactic categories such as [operators, expressions, patterns, and definitions](https://docs.racket-lang.org/rhombus-meta/General_Spaces_and_Macros.html).

2. The macro language has forms with ordinary names like `let`, `def`, `and` and `or`, instead of special names like `with-syntax`, `~and` and `~or*`. This is possible because hosted DSLs exist in a distinct binding space from the host language and can define bindings with the same name, without collision.

In language design, *it is better to have one concept used in ten different ways than to have ten different concepts*. Thus, reusing familiar ideas (binding) and syntax (e.g., `let`) to write macros is likely to be intuitive and clear.

### Unknowns

1. Does Syntax Spec support DSLs that extend definition (non-expression) positions? This would be necessary to write the `defmacro` DSL. If not, could we use Racket's macro primitives like `syntax-local-apply-transformer` to achieve macro-extensible definitions?

2. This macro system is written in Syntax Spec but compiles to Syntax Parse. Could we delegate all the heavy-lifting wrt. parsing to the target syntax-parse expressions, through simple pattern-based rewrites? Or would we need to implement complex parsing and scoping rules (for e.g., `let`) at the Syntax Spec level?

In the meeting, we felt that this macro system is intriguing, but we also recognized it for what it is: a rabbit hole. A nice, tempting, dressed-up rabbit hole, but there's no mistaking it! We will have to tread carefully.

# Eyeing a return to deforestation

We started to look at where the deforestation work was when we last left off, and it's looking like we should be able to make progress on the refactor and on [identified deforestable APIs](https://github.com/drym-org/qi/issues/118) in the near future, towards the next release. We would then be in a solid position to start integrating streams into the core language after that. Needless to say, these are very exciting additions to Qi to look forward to.

# Miscellaneous Quibbling about Syntax

## Unify struct types and classes with immutable OOP?

[Raqit uses "`protocol`"](https://countvajhula.github.io/raqit/Generics.html) as the term for Racket's [generic interfaces](https://docs.racket-lang.org/reference/struct-generics.html). We considered `interface`, instead. The problem is, Racket uses this to denote [an OOP concept](https://docs.racket-lang.org/reference/createinterface.html#%28form._%28%28lib._racket%2Fprivate%2Fclass-internal..rkt%29._interface%29%29) (which largely serves the same purpose, but for objects). Raqit is largely a "porcelain" for Racket (to use a Git term), and we do want to be able to freely use Racket collections in Raqit modules, and so, using `interface` here doesn't seem to be an option.

Yet, we've also been talking about [FLOOP](https://github.com/drym-org/qi/wiki/Qi-Meeting-May-30-2025#object-oriented-qi) — an immutable style of object oriented programming, where the values are object-oriented but where method invocations produce fresh objects instead of mutating the existing ones. If we can implement this in a performant way (e.g., using data sharing, as [Sam did for the dataframe type in Uke](https://github.com/drym-org/qi/wiki/Qi-Meeting-Aug-27-2025#uke--and-machete-)), then these object-oriented values could serve as a useful and familiar generalization of struct types, retaining the benefits of the latter (immutability, and the ability to serve as "product types") while also exhibiting the expressiveness of the former.

In that case, we may be able to use `interface` to unify these concepts, and use the common FLOOP model in place of both struct types and (mutable) classes. This would likely have a significant positive impact on the overall language semantics, analogous to the impact of pervasive immutable data in Clojure, but additionally with the power of Qi to work with such data conveniently and in a performant way.

Interestingly, it appears that [Rhombus uses the name `interface`](https://docs.racket-lang.org/rhombus-reference/interface.html) for this very thing, and it, too, provides a unified, object-oriented, type model. However, it does not appear that this model is *immutable* in the flow-oriented sense. Still, it's worth exploring whether Raqit could use Rhombus's interfaces and types instead of Racket's.

## Hash syntax

Dominik isn't a fan of Racket's hash syntax, which is also used as is in `#lang raqit` via `{}` reader syntax:

```
{'a 1 'b 2 'c 3}
```

He prefers key and value to be grouped explicitly, rather than implicitly as odd and even indices.

```
{['a 1] ['b 2] ['c 3]}
```

Explicitness certainly is valuable and makes some things easier, such as pattern-matching, although it is less convenient to type (but arguably easier to read).

This would almost allow `{}` syntax to be used for sets when there is no internal grouping, but unfortunately, that would be ambiguous as `[]` in the above example could be interpreted as a literal list. So, even with this explicit grouping, sets would need to have separate syntax (currently `#{}`).

He also felt that there may be an opportunity to do more to handle the most common case of keys being symbols.

## Literal data DSLs?

Stephen brought up `#lang 2d` as an unusual way of entering expressions, including literal data. It got us thinking that maybe we could have DSLs tailored to each type of data, enabling convenient literal data entry for that type.

In this light, we can see that syntax like `[a ...]` and `{[k v] ...}` are already DSLs of this kind — they are syntax specialized to convenient entry of lists and hashes, respectively. Following this thought further, we could introduce syntax to customize aspects of the hash, such as the equality relation used. Something like, `{eq? [k v] ...}`.

Incidentally, once again, Rhombus does something like this: `Map.by(===){"a": 1, "b": 2}`.

It's a good sign that we're on the right track (and also shows the thought and care that has gone into Rhombus!).

Likewise, we could conceivably use some form of 2d syntax for entering tabular data such as a matrix or dataframe. Really, with the explicit grouping of keys and values, the hash syntax above is already appropriately tabular:

```
{['a 1]
 ['b 2]
 ['c 3]}
```

But again, syntactically, Raqit is just porcelain on top of Racket. [We generally are content](https://github.com/drym-org/qi/wiki/Qi-Meeting-May-3-2024#feedback) to rely on Racket idioms except where they detract from clarity and flow. The primary focus of Raqit is not syntax but pervasive and deep integration with *DSLs*, including *Qi*.

# Other Favorite Rabbit Holes

## MUD for meetings?

We formerly used to meet on Gather.town. That was great because anyone could drop in serendipitously at any time, and there was no login needed, and of course, the RPG-style world was charming and fun. It was also somehow nicer to CPUs than other videoconferencing services.

Sid considered purchasing a Gather subscription on behalf of ABE projects, but from initial research it appeared that Gather v2 is more corporate-focused, offering features and spaces specifically targeting virtual offices. He hasn't had a chance to dig deeper and see whether that's actually the case.

In the meantime, we've been meeting on Jitsi, which is great, but unfortunately loses some of the benefits we've grown fond of.

In light of all this, we floated the idea of writing some form of [MUD](https://www.british-legends.com/CMS/)-style meeting tool in Racket, which could use Dominik's 3-d rendering engine that could potentially be embedded in a browser. We would navigate a maze and find each other first before the meeting can begin, 'cause why not.

<div align="center">
  <img width="40%" src="https://github.com/user-attachments/assets/cd6c6450-70c4-47b6-9227-1e5ecd43cff9" />
</div>

We were only half joking.

## `#lang bibtex`

Dominik needed to do a literature review to lay the foundation for his doctoral research, and he approached this in the Rackety-est way possible --- by writing [a `#lang` to describe and reason about a bibliography](https://gitlab.com/racketeer/bibtex-lang) [[docs](https://joe.cz/bibtex-lang/)].

He is in the process of adding features including a SQL-like query language, traversal of the DAG of citations, and more.

This reminded Sid of a similar tool he uses for his own personal "mathwiki" where he uses a simple schema to describe various math and math-adjacent concepts, and which he queries using a set of "insight" scripts written in, of course, Racket. There is some overlap in features with `#lang bibtex` and it's possible there will be some fruitful exchange here.

<div align="center">
  <img width="40%" src="https://github.com/user-attachments/assets/fb5b3071-28c7-43a9-8856-829ceb14da20" />
</div>

The potential value of `#lang bibtex` to academics prompted Matthias on Discourse to declare, "[assuming certain conditions can be met] you’ve won the bib war."

## Pie charts

Stephen recently noticed that the `plot` library in Racket doesn't include a way to generate pie charts, and is thinking about adding this. He's also considering writing a tool to generate ICO files in Racket, and a tool to simplify URL dispatch for web applications. He anticipates having some spare time in the near future and might work on these then.

## Advent of Code, Inc.

Dominik considered participating in Advent of Code this year, but he is a principled eschewer of BigCorp tech, and it turns out that this excludes him from participating, as AoC expects you to sign up using one of GitHub, Google, Twitter, or Reddit! That's surprising, to say the least.

## Ferdy Standard Time

If you thought our timezone woes were behind us (at least for the next six months), think again. Sid arrived at a meeting and found no one else there, and it emerged that he was an hour early. It turned out that this was because he has set all of his clocks forward an hour from the actual local time in California. He did this because Ferdy (his cat) wakes up and goes outside at dawn regardless of what the clock says, and Sid likes waking up at 8am better than waking up at 7am. In any case, the sun sets too early (at around 4:50!) around this time of year, so this has become an annual ritual where he ignores the transition from Daylight Saving Time. His friends in California refer to Sid's personal timezone as "Ferdy Standard Time". Ironically, Sid recently also arrived at a vet appointment for Ferdy an hour early!

# Next Steps

(Some of these are carried over from last time)

- Add bindings and effects to the Redex semantics (including: ensure that test cases validate that scoping rules are purely lexical and not dynamic)
- Incorporate Chai into Qi.
- Implement a compile-time table of known arities and add an entry to it as part of `define-flow`.
- Ready the [inlining PR](https://github.com/drym-org/qi/pull/200) to be merged and tag for code review.
- Write phase 1 unit tests for inlining.
- Define the `define-producer`, `define-transformer`, and `define-consumer` interface for extending deforestation (also encapsulating both naive and stream semantics in the definition), and re-implement existing operations using it.
- Implement the remaining producers and transformers in `racket/list` for `qi/list`.
- Attach a `deforested` syntax property in the deforestation pass, and use it in compiler rules tests (instead of string matching).
- Improve `qi/list` and deforestation testing by writing a macro to simultaneously test the expansion and the semantics.
- Investigate whether the deforested operations could be expressed using a small number of core forms like `#%producer`, `#%transformer`, `#%consumer`, and `#%stream`.
- Decide on whether there will be any deforested operations provided in `(require qi)` (without `(require qi/list)`)
- Review which `racket/list` forms are actually needed in `qi/list`
- Come up with a good way to validate the syntactic arguments to `range` using contracts.
- Start organizing `qi-lib` into `qi` and `qi/base` collections
- Publish `qi/class` in some form.
- Implement DAG-like binding rules for branching forms [[Syntax Spec parallel binding-spec PR](https://github.com/michaelballantyne/syntax-spec/pull/85/)]
- Formalize Qi's semantics using Redex.
- Incorporate effects and bindings into Qi's pen-and-paper semantic model.
- Return to developing Qi's theory of effects, including accounting for binding rules.
- Write a proof-of-concept for implementing code generation from abstractions of "flow" and "connective tissue" that are set by a context parameter.
- Why is `range-map-car` slower against Racket following the Qi 5 release?
- Decide on appropriate reference implementations to use for comparison in the new benchmarks report and add them.
- Add reader flow syntax in `#lang qi`
- Develop a backwards-incompatibility migration tool using Resyntax, to be used in the next Qi release.

# Attendees

(At various times)

Dominik, Eutro, Sid, Stephen
