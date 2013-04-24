**XBGF** is a an operator suite for programmable manipulation of grammars in [[BGF]].

It has been implemented in [[Rascal]], [[Prolog]], [[XSD]] and as a [[commmand line tool]].

## Design goals

* **[[Grammar recovery]].** In order to recover a working grammar from a real grammar artifact one needs to perform various activities such as grammar extraction, grammar beautification, deyaccification, error fixing, etc,—all of them are present in XBGF.
* **[[Grammar convergence]].** An infrastructure for grammar convergence contains three essential parts: grammar extractors, a grammar comparator and a grammar transformer. The latter component is needed for changing the source grammars so that they become structurally identical at the convergence point. XBGF suite can be used as a framework for programmable grammar transformations, it provides all the required expressive power.
* **[[Language documentation]].** It is possible and quite expected that the grammar that is shown in the language standard, programmer's manual or any similar document is not exactly the same as the one used for creating a compiler. For instance, each [[Java Language Specification]] includes two grammars, each one created and maintained manually and separately. A transformation suite can be useful in such a case since it helps to generate one of the versions (perhaps the more reader-friendly one) from the other automatically, both making their relationship more explicit and reducing maintenance effort and increasing reliability.
* **[[Language evolution]].** A language rarely stays as it was developed on its first day. If any language is being used in practice for some time, new constructs are added to it to respond to the needs of the end users (programmers). XBGF suite has multiple operators for expressing language extensions and revisions, they can be used to document the changes between versions and dialects of the language.
* **[[Language design]].** DSL design is not a rare activity nowadays, and it is quite common to develop the language gradually, regularly synchronising with the needs and knowledge of domain experts. XBGF suite allows to document these steps as transformation steps departing from the base-line grammar or even an empty grammar and finally reaching the language ready to be deployed.
* **[[Disciplined grammar adaptation]].** In order to adapt the baseline grammar to the working circumstances one needs it to work in, it is useful to have a good support for grammar transformations. XBGF can be used to converge differently adapted grammars or as a standalone tool for applying grammar adaptation steps.

## Operator list
* Folding and unfolding transformations: [[unfold]], [[fold]], [[inline]], [[extract]], [[abridge]], [[detour]], [[unchain]], [[chain]]
* Other refactoring transformations: [[massage]], [[distribute]], [[factor]], [[deyaccify]], [[yaccify]], [[eliminate]], [[introduce]], [[importG]], [[vertical]], [[horizontal]], [[rassoc]], [[lassoc]], [[iterate]], [[equate]], [[clone]], [[concatT]], [[splitT]]
* Language increasing transformations: [[addV]], [[addH]], [[appear]], [[widen]], [[upgrade]], [[unite]]
* Language decreasing transformations: [[removeV]], [[removeH]], [[disappear]], [[narrow]], [[downgrade]]
* Refactorings in term-oriented semantics: [[abstractize]], [[concretize]], [[permute]]
* Semantics revising transformations: [[define]], [[undefine]], [[redefine]], [[inject]], [[project]], [[replace]], [[splitN]]
* Decorative transformations: [[designate]], [[unlabel]], [[deanonymize]], [[anonymize]]
* Renaming transformations: [[renameL]], [[renameN]], [[renameS]], [[renameT]]
* Miscellaneous: [[dump]], [[reroot]], [[bypass]]

## Relevant files
* [`shared/prolog/cli/xbgf.pro`](../blob/master/shared/prolog/cli/xbgf.pro)
* [`shared/prolog/xbgf1.pro`](../blob/master/shared/prolog/xbgf1.pro)
* [`shared/prolog/xbgf2.pro`](../blob/master/shared/prolog/xbgf2.pro)
* [`shared/python/XBGF3.py`](../blob/master/shared/python/XBGF3.py)
* [`shared/rascal/src/language/XBGF.rsc`](../blob/master/shared/rascal/src/language/XBGF.rsc)
* [`shared/rascal/src/syntax/XBGF.rsc`](../blob/master/shared/rascal/src/syntax/XBGF.rsc)
* [`shared/rascal/src/transform/Library.rsc`](../blob/master/shared/rascal/src/transform/Library.rsc)
* [`shared/rascal/src/transform/XBGF.rsc`](../blob/master/shared/rascal/src/transform/XBGF.rsc)
* [`shared/tools/xbgf`](../blob/master/shared/tools/xbgf)
* [`shared/xsd/xbgf.xsd`](../blob/master/shared/xsd/xbgf.xsd)

## Related publications
* [_BGF transformation operator suite v.1.0_](http://slps.github.com/xbgf) — core reference manual
* [_An Introduction to Grammar Convergence_](http://grammarware.net/writes/#Convergence2009) — at **iFM 2009**
* [_Recovering Grammar Relationships for the Java Language Specification_](http://grammarware.net/writes/#JLS-SCAM2009) — at **SCAM 2009**
* [_Reverse Engineering Grammar Relationships_](http://grammarware.net/writes/#REGR2010) — at **WSR 2010**
* [_Recovering Grammar Relationships for the Java Language Specification_](http://arxiv.org/abs/1008.4188) — at CoRR
* [_Recovery, Convergence and Documentation of Languages_](http://grammarware.net/writes/#Zaytsev-Thesis2010)
* [_Language Convergence Infrastructure_](http://grammarware.net/writes/#LCI2011) — at **GTTSE 2009**
* [_Recovering Grammar Relationships for the Java Language Specification_](http://grammarware.net/writes/#JLS-SQJ2011) — at **SQJ**
* [_The Grammar Hammer of 2012_](http://arxiv.org/abs/1212.4446) — at CoRR

## See also
* [[BGF]] — base grammar notation
* [[ΞBGF]] — bidirectional dialect of XBGF
* [[EXBGF]] — Extended XBGF

## Contributors
* [Ralf Lämmel (@rlaemmel)](https://github.com/rlaemmel)
* [Vadim Zaytsev (@grammarware)](https://github.com/grammarware)
