# ☯️ Design Challenge #1 🏟️ 

How would we compose a value with itself `N` times using some operator? E.g. `5 * 5 * 5` (expected output: `125`), or `3 + 3 + 3 + 3 + 3` (expected output: `15`).

Acceptable solutions: any way of doing it in Qi or any other language [addendum], or a suggestion for a better way to do it than Qi currently supports 😊 [Addendum: Please also include a short summary of how your implementation works -- optional but would be helpful for everyone to understand your approach]

[Posted on Discord on Jun 04 2022]

# Entries

##### Table of Contents  

[Ben Kenobi (Qi)](#Ben-Kenobi-Qi)

[Eutro (Haskell, point-free)](#Eutro-Haskell-point-free)

[pythongirl (Dyalog APL)](pythongirl-dyalog-apl)

[jimpjorps (Elixir, lazy streams)](jimpjorps-Elixir-lazy-streams)

[1e1001 (Racket, tail-recursive)](1e1001-Racket-tail-recursive)

[a11ce (Racket, using fold)](a11ce-Racket-using-fold)

[6cdh (Racket, using Church encoding)](6cdh-Racket-using-Church-encoding)

## @Ben Kenobi (Qi)

```
(~> (5) (clos *) (fanout 3) compose apply) ;=> 125
(define (compose-val N f)
  (flow (~> (clos f)
            (-< (gen N) _) ;; since (fanout N) only works when N is a literal
            fanout compose apply)))
((compose-val 3 *) 5) ;=> 125
```

Perhaps a nicer "shape" is
```
(define (compose-val N)
  (flow (~> (-< (gen N) _)
            fanout compose apply)))
((compose-val 3) (flow (* 5)))
```

The idea is to fanout a series of closures and compose them. It’s almost the same as folding compose over a list, or applying compose to the list, where the list is made of something like “repeat f”. The nice thing about Qi’s values and Racket’s compose is that they are all variadic, so compose composes variadic functions :). The solution should work as long as the function consumes as many values as it returns. 

## @Eutro (Haskell, point-free)

```
f = (. replicate) . (.) . foldr1

f (*) 3 5 -- => 125
f (+) 5 3 -- => 15
```

How it works:

This is the point-free version of
`\ op n x = foldr1 op (replicate n x)`
which creates a list of n xs, then folds over them with op.

## @pythongirl (Dyalog APL)

```
rep←{αα/αρω}

3 ×rep 5 ⍝ => 125

5 +rep 3 ⍝ => 15
```

Breaking down the APL:

`rep←{αα/αρω}` creates a operator and assigns it to the name rep. The curly brackets make a function with the variables `α` for left operand and `ω` for right operand
        `α ρ ω` creates an array using the length from the left operand (`α` variable) and fills it with the right operand (`ω` variable) using the reshape function (`ρ`)
        `αα/` folds (`/`) over the array using a function provided to the left of the operator (the `αα` variable)

`3 ×rep 5` equivalent to `5 × 5 × 5`
`5 +rep 3` equivalent to `3 + 3 + 3 + 3 + 3`

[Additional clarification: In general,] `α` is for left operand and `ω` is for right operand and `αα` is for left operator operand.

## @jimpjorps (Elixir, lazy streams)

```
defmodule Function do
  def rep(f, times, start) do
    Stream.iterate(start, &(f.(&1, start))) |> Enum.at(times - 1)
  end
end
```

This makes a lazy stream that repeatedly applies `f` to the current accumulator and the initial value, then since if there are `n` elements to compose over, `f` is applied `n-1` times, takes the `n-1`th element.

[Invoking it:]
```
Function.rep(&Kernel.*/2, 3, 5) 
# = 3 * 3 * 3 * 3 * 3

Function.rep(&Kernel.+/2, 5, 3) 
# = 5 + 5 + 5
 
```
where `&Kernel.*/2` means "the function named * in module Kernel with arity 2", since in Elixir you can have multiple functions with the same name but different arities.

## @1e1001 (Racket, tail-recursive)

Basic tail-recursive racket version.

```
{define (recurse proc value count)
  {define (inner count total)
    (if (= count 1)
        total
        (inner (sub1 count) (proc value total)))}
  (inner count value)}
```

## @a11ce (Racket, using fold)

Fold-y racket version.

```
(define (n-compose op val iters)
  (for/fold ([acc val])
            ([_ (in-range (sub1 iters))])
    (op acc val)))
```

## @6cdh (Racket, using Church encoding)

Racket version using church encoding.

```
(define (rep op times val)
  (((number->church (sub1 times))
    (curry op val))
   val))

(define (number->church x)
  (define church-zero (λ (f) (λ (x) x)))
  (define (church-add1 v)
    (λ (f) (λ (x) (f ((v f) x)))))

  (if (= x 0) church-zero
      (church-add1 (number->church (- x 1)))))
```
