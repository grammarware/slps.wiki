**SubGrammar** _(G,N)_ is a [[grammar mutation]] that constructs a new [[grammar]] from all the production rules of the input grammar _G_, which define the given root nonterminal _N_ and all nonterminals it eventually references. If _N_ already was the only root, then the resulting subgrammar is equal to _G_ in the sense that only dead (unreachable) nonterminals are dropped.

It has been implemented in [[Rascal]], [[Python]] and as a [[command line tool]].

## Relevant files
* [`shared/rascal/src/mutate/Mutations.rsc`](../blob/master/shared/rascal/src/mutate/Mutations.rsc)
* [`shared/rascal/src/mutate/SubGrammar.rsc`](../blob/master/shared/rascal/src/mutate/SubGrammar.rsc)
* [`shared/tools/subgrammar`](../blob/master/shared/tools/subgrammar)
* [`topics/mutation/subgrammar/subgrammar.py`](../blob/master/topics/mutation/subgrammar/subgrammar.py)

## Contributors
* [Vadim Zaytsev (@grammarware)](https://github.com/grammarware)
