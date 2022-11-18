# Summary

We discussed some options for scoping rules for the `as` binding form, and ways to declare that in the syntax-spec (the artist formerly known as bindingspec) meta-DSL.

# Background

[[Last time|Qi Compiler Sync Nov 11 2022]], we completed an initial implementation of bindings in the compiler (with a remaining issues noted). It remained to declare the scoping rules at the expander level so that some inappropriate uses of bindings or references to bindings can be caught at the expander level.

# Declaring Scoping Rules

There were a few different options:

TODO: this will be fleshed out soon:

To capture:

- compile-time vs runtime errors with bindings in Racket. "Referenced before definition" vs "Unbound identifier".
- handling the former in syntax-spec and the latter in the compiler via transformations that report runtime errors when the binding is still found to be `undefined?`
- nesting nonterminal as an "expansion continuation"
- how nesting nonterminals treat each subsequent position as another layer of nesting, and the ability to declare the scoping of the continuation in relation to those
- the ways in which control flow relates to scoping with different forms, e.g. in the clauses of `or` and subsequent stages in a containing threading flow.

# Next Steps

- Address the unbounded nesting problem (discussed in previous meetings - see notes).
- Adopt some initial scoping rules to validate handling of bindings at the expander and compiler level.

# Attendees

Hans, Michael, Sid
