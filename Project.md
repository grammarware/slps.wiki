The argument production defines the intended result of the transformation — a production that has fewer components in the sequential composition, when compared to the corresponding production in the input grammar with the same defined nonterminal and the same label, if any.

### Syntax
```
project:
        marked-production
```

### Example
Given the input:

```
a:
        b c d
```

After using this transformation:

```
project(
 a:
        b <c> d
);
```

Will look like this:

```
a:
        b d
```

## Relevant files
* [`shared/prolog/xbgf1.pro`](../blob/master/shared/prolog/xbgf1.pro)
* [`shared/prolog/xbgf2.pro`](../blob/master/shared/prolog/xbgf2.pro)
* [`shared/rascal/src/transform/library/Sequential.rsc`](../blob/master/shared/rascal/src/transform/library/Sequential.rsc)
* [`shared/xsd/xbgf.xsd`](../blob/master/shared/xsd/xbgf.xsd)

## See also
* Project is a part of [[XBGF]]

## Contributors
* [Ralf Lämmel (@rlaemmel)](https://github.com/rlaemmel)
* [Vadim Zaytsev (@grammarware)](https://github.com/grammarware)

