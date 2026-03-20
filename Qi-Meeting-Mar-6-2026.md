# Throwing More Macros at the Problem

***Qi Meeting Mar 6 2026***

**Adjacent meetings:** [[Previous|Qi Meeting Jan 23 2026]] | [[Up|Meeting Notes]] | [[Next|Qi Meeting Mar 13 2026]]

# Summary

We managed to unblock some next steps on the interface for defining stream consumers. We reaffirmed the need to better understand Qi from a category theoretic point of view to help illuminate design discussions.

# Background

A little while ago, we'd started to simplify the interface for defining stream operations in Qi by having the semantics of the operation fully specified within the defining form. Dominik had achieved this for producers and transformers, but ran into some difficulties with consumers.

[Noah proposed some syntactic improvements to Qi](https://github.com/drym-org/qi/issues/65) to better enable specifying closures, and for modulating flows at runtime more generally.

# Cadadrous Consumers

Dominik described how stream producers and transformers now encapsulate their semantics in a compile-time datatype, enabling the compiler to derive the appropriate runtime at different stages of compilation (e.g., either the optimized (stream) or naive (list) runtime).

For consumers, one difficulty encountered was that there are many different consumers that may share a stream runtime --- for example, `car`, `cadr`, and `list-ref` are all essentially the same operation, only parametrized differently. But there wasn't an obvious way to preserve the names of these distinct forms while using the common runtime, as the interface for consumers, which wrap the entire stream operation, is different from and more minimal than producers and transformers, and so we cannot use the same approach used there.

After some discussion we observed that `range` solves a similar problem by defining a single deforestable form called `range` and then wrapping that with an ordinary Qi macro called `range2` (renamed-out at the module level back to `range`!), where the latter rewrites all variations of range syntax to a single canonical form supported by `range`. Dominik felt that this approach should work for `car`, etc., too.

Eutro observed that we're solving the problem with the macro by writing more macros! Which, when you put it that way, does seem kind of obvious.

With these ideas, we were inspired and came up with the following haiku. Hopefully, we will now:

> *yield some nice results* <br>
>  *that we won't have to skip and* <br>
>    *then we will be done.* <br>

# What is the Category of Flows?

Towards better understanding the choices for ["bingdi" syntax](https://github.com/drym-org/qi/issues/65) (which arose out of Noah's explorations with [`qi-cat`](https://github.com/NoahStoryM/qi-cat)), we felt that it would be helpful to develop a category theoretic model of Qi. What are the objects in this category? What are the morphisms? What other categories are relevant to modeling Qi's semantics? With some progress on such underpinnings, it might help us see what kinds of concepts we would like to model syntactically in the language, and thus potentially help us find general and intuitive syntax, avoiding special cases.

As one starting point, which we didn't have a chance to discuss in the meeting, Sid considered a model of a category with the objects being *families of values* (where a "family" is a set of pairs like `{(1,a), (2,b), (3,c)}`, which would be termed a "family indexed by the integers"), and morphisms connecting two objects `a` and `b` if there is a flow that computes `b` from `a`. Thus, a flow could have any number of input values and any number of output values, and simply connects one such "family" (the input) to another (the output).

For example:

```
(~> (3) sqr)
3 → 9
{(1,3)} → {(1,9)}

(~> (1 2) (-< _ _))
1,2 → 1,2,1,2
{(1,1), (2,2)} → {(1,1), (2,2), (3,1), (4,2)}

(~> (1 2) (select 2 1))
1,2 → 2,1
{(1,1), (2,2)} → {(1,2), (2,1)}
```

As the `_` flow maps any family to itself, identity arrows always exist, and if `a -f→ b` and `b -g→ c`, then `a -(~> f g)→ c`, so composition is always defined.

Finally, composition appears to be associative, but it's possible that it may not be in the presence of effects, for example, if `f`, `g` and `h` are stream operations. This remains to be formalized.

Assuming composition is associative, this satisfies the category axioms.

If this is a suitable conception of the category, then it would be useful to understand the following concepts in these terms:

- Ordinary value vs flow-as-value — should we think about these differently?
- Flows taking ordinary values to ordinary values (ordinary flows)
- Flows taking ordinary values to flows-as-values (closures)
- Flows taking flows-as-values to flows-as-values (e.g., -<)
- Flows taking flows-as-values to ordinary values (something like `eval` or `apply`, `(_ ...)` in Qi)

# More Syntax Quibblings

Filipp shared that, while they love Lisp syntax, the one thing they wish for is dotted attribute notation, like:

```
(obj.add 5)
```

instead of:

```
(add obj 5)
```

… as in Common Lisp generic functions, or:

```
(send obj add 5)
```

… as in Racket for class-based objects.

… or even:

```
(.add obj 5)
```

… as in Clojure.

Others in the Racket community have also expressed a similar wish for dotted attribute syntax, including Jacqueline.

It could be a nice experiment to try in [Raqit](https://github.com/countvajhula/raqit), especially in connection with [unifying classes and structs with FLOOP](https://github.com/drym-org/qi/wiki/Qi-Meeting-Jan-9-2026#unify-struct-types-and-classes-with-immutable-oop).

# Ferdy's Last Trick

A truly marvelous little cat, but this world was too small to contain him. Sid wrote a [tribute to Ferdinand](https://www.facebook.com/sidkasivajhula/posts/pfbid0siDLUaWWuiC34ZzwwvcMhMaHkk7PDg5cs79rvVkKduhXrw1D5scWewgUAqGrDsael).

# Next Steps

Please see [[Qi 6]].

- Develop a category theoretic model for Qi (e.g., specify the objects and arrows)

# Attendees

Dominik, Eutro, Filipp, Sid
