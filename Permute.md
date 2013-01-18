The argument production defines the intended result of the transformation — a production rule that has the same components in the sequential composition, but in a different order, when compared to the corresponding production in the input grammar with the same defined nonterminal and the same label, if any.

### Syntax
```
permute:
        production
```

### Example
Given the input:

```
a:
        b d* c
```

After using this transformation:

```
permute(
 a:
        b c d*
);
```

Will look like this:

```
a:
        b c d*
```

## Relevant files
* [`shared/xsd/xbgf.xsd`](../blob/master/shared/xsd/xbgf.xsd)
* [`shared/prolog/xbgf1.pro`](../blob/master/shared/prolog/xbgf1.pro)
* [`shared/prolog/xbgf2.pro`](../blob/master/shared/prolog/xbgf2.pro)
* [`shared/rascal/src/transform/library/Sequential.rsc`](../blob/master/shared/rascal/src/transform/library/Sequential.rsc)

## See also
* Extract is a part of [[XBGF]]

## Contributors
* [Ralf Lämmel (@rlaemmel)](https://github.com/rlaemmel)
* [Vadim Zaytsev (@grammarware)](https://github.com/grammarware)

