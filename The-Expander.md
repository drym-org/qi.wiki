The Qi expander is implemented with [Syntax Spec](https://github.com/michaelballantyne/syntax-spec). See [[Source Code Overview]] to find the implementation in the codebase.

The expander expands Qi surface syntax (including macros) to the Qi core language. This core language is then compiled to Racket.

To see what a Qi expression expands to, you could use `phase1-eval` from the `syntax/macro-testing` collection. For example:

```
(require qi
         (submod qi/flow/extended/expander invoke)
         syntax/macro-testing)

(phase1-eval
 (expand-flow #'(~>> (filter odd?) (map sqr))))
```

which produces:

```
'(thread
  (#%blanket-template ((#%host-expression filter) (#%host-expression odd?) __))
  (#%blanket-template ((#%host-expression map) (#%host-expression sqr) __)))
```
