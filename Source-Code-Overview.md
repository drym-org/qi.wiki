[**Note**: the overview below describes the code in the [compiler branch](https://github.com/drym-org/qi/pull/74) of the repo which will eventually be merged into the main branch. The code in the main branch has a simpler, more "flat" layout that does not distinguish a core language, and does not contain a distinct expansion step.]

See [[Repo Layout]] for the overall structure of the repo and the package organization scheme. The source code for the Qi language is contained in the `qi-lib` folder and this is described below.

At a high level, the code includes:

- Interface macros that embed Qi into Racket
- The Qi language specification which is divided into a core language and extended forms
- An expander that translates extended forms into core forms
- A compiler that translates core forms into Racket

```
qi-lib
│
├── flow
│   ├── aux-syntax.rkt
│   ├── core
│   │   ├── compiler.rkt
│   │   ├── debug.rkt
│   │   ├── deforest.rkt
│   │   ├── impl.rkt
│   │   ├── normalize.rkt
│   │   ├── syntax.rkt
│   │   └── util.rkt
│   ├── extended
│   │   ├── expander.rkt
│   │   ├── forms.rkt
│   │   ├── impl.rkt
│   │   └── syntax.rkt
│   └── space.rkt
├── flow.rkt
├── info.rkt
├── macro.rkt
├── main.rkt
├── on.rkt
├── private
│   └── util.rkt
├── switch.rkt
└── threading.rkt
```

The top level of the folder contains the Racket-level [interface macros](https://docs.racket-lang.org/qi/Language_Interface.html) and any supporting utilities for embedding Qi into Racket. `flow.rkt` invokes the expander followed by the compiler to generate target (Racket) code from source (Qi) code. It also contains `main.rkt` which is the implicit module required when doing `(require qi)`, and `macro.rkt` which contains APIs for writing Qi macros, and `info.rkt` which contains package configuration for Raco.

The `flow` folder contains the [Qi language](https://docs.racket-lang.org/qi/Qi_Forms.html) (i.e. not concerned with its embeddings into Racket). Within the `flow` folder, `core` contains the core language, including the compiler (which is responsible for generating Racket code from _core Qi_ expressions), and `extended` includes all of the non-core forms and the expander (which generates core Qi forms from non-core forms). The non-core forms are defined as Qi macros in `extended/forms.rkt`. The expander is implemented using [syntax-spec](https://github.com/michaelballantyne/syntax-spec), which allows us to declare a core-language grammar using a custom syntax, from which it generates the expander for us.

The `core` folder also contains individual modules for each pass of the compiler. Currently, that's just two passes, normalization (`normalize.rkt`) and deforestation (`deforest.rkt`). It also contains `debug.rkt` which has macros that interface with Racket's expansion machinery to report transformations performed by the compiler so that they are visible in the Macro Stepper, and `util.rkt` which contains general purpose utilities (such as tree traversal and finding fixed points) that are used in various parts of the compiler.

The `syntax.rkt` file in each of `core` and `extended` contains syntax classes that help in parsing core and non-core syntax, respectively.

The `impl.rkt` file in each of `core` and `extended` contains the actual implementations (including helper code) for core and non-core forms, respectively.

`aux-syntax.rkt` contains "auxiliary" syntax classes used in both `core` and `extended` forms.

`space.rkt` contains provisions for using the Qi binding space, for instance, defining functions in the Qi binding space.

`private/util.rkt` contains non-implementation-related utilities used anywhere.
