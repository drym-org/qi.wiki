This is a placeholder for a guide to understanding how the compiler is implemented, as well as possible avenues for possible optimization, workflows and tools for validating performance and checking compiled output at various stages, etc.

# Layout

TODO.

# Theory of Optimization

Functional, immutable. No accidental side-effects.

# Optimizations

Stream fusion.

# Workflows and Tools

- Using environment variables like `PLT_LINKLET_SHOW_CP0=1`.
- Inspecting compiler output at intermediate stages.
- Inspecting expansions using `raco expand`.
- Gotchas: stale compilation. Use `racket -y`.

# Verification

Different strategies for testing the compiler are appropriate depending on what you're trying to do.

- Are you trying to verify the meaning of a compiled expression? Write a regular unit test in `qi-test/tests/flow.rkt`.
- Are you trying to verify that an optimization was applied? Do you already know exactly what the optimized Qi version should look like? Write a "functorial" test in `qi-test/tests/compiler.rkt` (see the normalization tests for example), verifying that independently compiling the original expression and the optimized expression produce the same result.
- Otherwise, if you don't already know the optimized expression, then write a granular test like the ones for the deforestation pass.

In addition, also consider writing a benchmark to validate the performance improvement, in `qi-sdk/profile/nonlocal`.

Ideally, it would be good to develop a body of proofs of the correctness of every compiler transformation (see [Validly Verifying that We're Compiling Correctly](https://github.com/drym-org/qi/wiki/Qi-Compiler-Sync-Oct-6-2023)).

Also see [Best Practices for Testing Compiler Optimizations?](https://racket.discourse.group/t/best-practices-for-testing-compiler-optimizations/2369).

# Research Directions

- Alternative layouts - E-graphs, etc.
- Applying stream fusion to core routing forms (may involve new forms of fusion that aren't exactly the traditional kind -- especially to handle multiple values, but also potentially for combinators like `-<`).
- Avoiding values->list->values at the level of interface macros, and in host expressions that are subexpressions of flows.
