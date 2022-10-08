[**Note**: the overview below describes the code in the [compiler branch](https://github.com/countvajhula/qi/pull/74) of the repo which will eventually be merged into the main branch. The code in the main branch has a simpler, more "flat" layout that does not distinguish a core language, and does not contain a distinct expansion step.]

The Qi repo consists of a number of packages:

- `qi-lib` contains the Qi language
- `qi-doc` contains [the documentation](https://docs.racket-lang.org/qi/index.html)
- `qi-test` contains tests
- `qi-probe` contains the [Probe Debugger](https://docs.racket-lang.org/qi/Field_Guide.html#%28part._.Using_a_.Probe%29)
- `qi-sdk` contains developer utilities including profiling tools
- `qi` contains the composite package which refers to all of the above packages in its configuration (except `qi-sdk` which is not listed on the Racket Package Index) [See [Composite Package](https://countvajhula.com/2022/02/22/how-to-organize-your-racket-library/#ib-toc-anchor-7) for more]

At a high level, the `qi-lib` package includes:

- Interface macros that embed Qi into Racket
- The Qi language specification which is divided into a core language and extended forms
- An expander that translates extended forms into core forms
- A compiler that translates core forms into Racket

```
├── flow
│   ├── aux-syntax.rkt
│   ├── core
│   │   ├── compiler.rkt
│   │   ├── impl.rkt
│   │   └── syntax.rkt
│   └── extended
│       ├── expander.rkt
│       ├── forms.rkt
│       ├── impl.rkt
│       └── syntax.rkt
├── flow.rkt
├── info.rkt
├── macro.rkt
├── main.rkt
├── on.rkt
├── private
│   └── util.rkt
├── switch.rkt
└── threading.rkt
```

The top level of the folder contains the Racket-level [interface macros](https://docs.racket-lang.org/qi/Language_Interface.html) and any supporting utilities at that level. The `flow` folder contains the [Qi language](https://docs.racket-lang.org/qi/Qi_Forms.html) (i.e. not concerned with its embeddings into Racket). Within the `flow` folder, `core` contains the core language, including the compiler (which is responsible for generating Racket code from _core Qi_ expressions), and `extended` includes all of the non-core forms and the expander (which generates core Qi forms from non-core forms). The non-core forms are defined as Qi macros in `extended/forms.rkt`. The expander is implemented using [bindingspec](https://github.com/michaelballantyne/bindingspec), which allows us to declare a core-language grammar using a custom syntax, from which it generates the expander for us.

The `syntax.rkt` file in each of `core` and `extended` contains syntax classes that help in parsing core and non-core syntax, respectively.

The `impl.rkt` file in each of `core` and `extended` contains the actual implementations (including helper code) for core and non-core forms, respectively.

`aux-syntax.rkt` contains "auxiliary" syntax classes used in both `core` and `extended` forms.

`private/util.rkt` contains non-implementation-related utilities used anywhere.
