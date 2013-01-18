The same as [[RAssoc]], but replaces an iterative production found in the grammar by a left associative repeating equivalent. The “l” in “lassoc” refers to the intended effect at the level of derivation trees: the list of subtrees is to be converted into a nested binary tree in a left-associative manner.

### Syntax
```
lassoc:
        production
```

### Example
For instance,
```
[terminal] expr:
        string
[sequence] expr:
        expr+
```

After using this transformation:

```
lassoc(
 [sequence] expr:
        expr expr
);
```

Will look like this:

```
[terminal] expr:
        string
[sequence] expr:
        expr expr
```

## Relevant files
* [`shared/xsd/xbgf.xsd`](../blob/master/shared/xsd/xbgf.xsd)
* [`shared/prolog/xbgf1.pro`](../blob/master/shared/prolog/xbgf1.pro)
* [`shared/prolog/xbgf2.pro`](../blob/master/shared/prolog/xbgf2.pro)
* [`shared/rascal/src/transform/library/Associativity.rsc`](../blob/master/shared/rascal/src/transform/library/Associativity.rsc)

## See also
* Extract is a part of [[XBGF]]

## Contributors
* [Ralf Lämmel (@rlaemmel)](https://github.com/rlaemmel)
* [Vadim Zaytsev (@grammarware)](https://github.com/grammarware)

