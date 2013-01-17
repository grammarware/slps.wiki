**XBGF** is a an operator suite for programmable manipulation of grammars in [[BGF]].

It has been implemented in [[Rascal]], [[Prolog]], [[XSD]] and as a [[commmand line tool]].

## Operator list
* Folding and unfolding transformations: [[unfold]], [[fold]], [[inline]], [[extract]], [[abridge]], [[detour]], [[unchain]], [[chain]]
* Other refactoring transformations: [[massage]], [[distribute]], [[factor]], [[deyaccify]], [[yaccify]], [[eliminate]], [[introduce]], [[import]], [[vertical]], [[horizontal]], [[rassoc]], [[lassoc]], [[equate]]
* Language increasing transformations: [[add]], [[appear]], [[widen]], [[upgrade]], [[unite]]
* Language decreasing transformations: [[remove]], [[disappear]], [[narrow]], [[downgrade]]
* Refactorings in term-oriented semantics: [[abstractize]], [[concretize]], [[permute]]
* Semantics revising transformations: [[define]], [[undefine]], [[redefine]], [[inject]], [[project]], [[replace]]
* Decorative transformations: [[designate]], [[unlabel]], [[deanonymize]], [[anonymize]]
* Renaming transformations: [[renameL]], [[renameN]], [[renameS]], [[renameT]]
* Miscellaneous: [[dump]], [[reroot]]

## Relevant files
* [`shared/tools/xbgf`](../blob/master/shared/tools/xbgf)
* [`shared/xsd/xbgf.xsd`](../blob/master/shared/xsd/xbgf.xsd)
* [`shared/prolog/cli/xbgf.pro`](../blob/master/shared/prolog/cli/xbgf.pro)
* [`shared/rascal/src/transform/XBGF.rsc`](../blob/master/shared/rascal/src/transform/XBGF.rsc)

## Related publications
* [_BGF transformation operator suite v.1.0_](http://slps.github.com/xbgf) — reference manual
* [_An Introduction to Grammar Convergence_](http://grammarware.net/writes/#Convergence2009) — at **iFM 2009**
* [_Recovering Grammar Relationships for the Java Language Specification_](http://grammarware.net/writes/#JLS-SCAM2009) — at **SCAM 2009**
* [_Reverse Engineering Grammar Relationships_](http://grammarware.net/writes/#REGR2010) — at **WSR 2010**
* [_Recovering Grammar Relationships for the Java Language Specification_](http://arxiv.org/abs/1008.4188) — at CoRR
* [_Recovery, Convergence and Documentation of Languages_](http://grammarware.net/writes/#Zaytsev-Thesis2010)
* [_Language Convergence Infrastructure_](http://grammarware.net/writes/#LCI2011) — at **GTTSE 2009**
* [_Recovering Grammar Relationships for the Java Language Specification_](http://grammarware.net/writes/#JLS-SQJ2011) — at **SQJ**
* [_The Grammar Hammer of 2012_](http://arxiv.org/abs/1212.4446) — at CoRR

## See also
* [[BGF]]
* [[ΞBGF]]
* [[EXBGF]]

## Contributors
* [Ralf Lämmel (@rlaemmel)](https://github.com/rlaemmel)
* [Vadim Zaytsev (@grammarware)](http://github.com/grammarware)
