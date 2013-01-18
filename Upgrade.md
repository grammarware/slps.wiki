Upgrading is a special variation of replacement and a slightly more powerful and liberal form of [[folding|fold]]. This operator replaces an expression by a nonterminal that can be evaluated to it. The first parameter is the scope production with an expression marked. The second parameter is one of that nonterminal’s definitions, which right hand side equals that expression.

### Syntax
```
upgrade:
        marked-production production
```

### Example
Given the input:

```
a:
        d e c
b:
        d e
b:
        f g
```

After using this transformation:

```
upgrade(
 a:
        <b> c
 b:
        d e
);
```

The result will look like this:

```
a:
        b c
b:
        d e
b:
        f g
```

## Relevant files
* [`shared/xsd/xbgf.xsd`](../blob/master/shared/xsd/xbgf.xsd)
* [`shared/prolog/xbgf1.pro`](../blob/master/shared/prolog/xbgf1.pro)
* [`shared/prolog/xbgf2.pro`](../blob/master/shared/prolog/xbgf2.pro)
* [`shared/rascal/src/transform/library/Folding.rsc`](../blob/master/shared/rascal/src/transform/library/Folding.rsc)

## See also
* Upgrade is a part of [[XBGF]]

## Contributors
* [Ralf Lämmel (@rlaemmel)](https://github.com/rlaemmel)
* [Vadim Zaytsev (@grammarware)](https://github.com/grammarware)

