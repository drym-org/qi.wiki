The Qi library follows the [deconstructed (lib/test/doc) package organization scheme](https://countvajhula.com/2022/02/22/how-to-organize-your-racket-library/). In line with this, the repo consists of a number of packages:

- `qi-lib` contains the Qi language (see [[Source Code Overview]] for details of this package)
- `qi-doc` contains [the documentation](https://docs.racket-lang.org/qi/index.html)
- `qi-test` contains tests
- `qi-probe` contains the [Probe Debugger](https://docs.racket-lang.org/qi/Field_Guide.html#%28part._.Using_a_.Probe%29)
- `qi-sdk` contains developer utilities including profiling tools
- `qi` contains the composite package which entails all of the above packages via `info.rkt` configuration (except `qi-sdk` which is not listed on the Racket Package Index. `qi` also includes other packages not contained in this repo such as [Qi-Quickscripts](https://docs.racket-lang.org/qi-quickscripts/index.html). See the above link on "deconstructed" approach for more on this)
