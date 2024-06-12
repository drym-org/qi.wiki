# Where to Put Tests?

See the guide to `qi-test` in the [[Source Code Overview]].

# Test Coverage

Qi aims for 100% test coverage. In some instances, code either need not, or cannot, be covered by tests. These are rare, but examples of this include:

- Code that is only hit when using a custom evaluator (e.g. a sandboxed evaluator), which does not count for coverage
- Contract code that is never hit due to arity fast-tracking (i.e. the Racket evaluator checking arity first before asserting a contract)

If you need to add an exclusion for such a reason, you can do this by placing the code that should not be covered in a submodule. Submodules are, by default, [ignored by the coverage checker](https://docs.racket-lang.org/cover/api.html#%28def._%28%28lib._cover%2Fmain..rkt%29._irrelevant-submodules%29%29).
