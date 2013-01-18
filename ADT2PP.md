A tool to generate a minimalistic [[pretty-printer]] in Rascal, if the [[ADT|Algebraic Data Type]] is already defined. The only important difference from just using the standard conversion to string is that the generated pretty-printer relies on the presence of a `pp()` function for the arguments of inner types, so the framework becomes much more configurable.

## Relevant files
* [`shared/rascal/src/metarascal/ADT2PP.rsc`](../blob/master/shared/rascal/src/metarascal/ADT2PP.rsc)


## Contributors
* [Vadim Zaytsev (@grammarware)](https://github.com/grammarware)

