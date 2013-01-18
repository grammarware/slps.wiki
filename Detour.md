A reverse of [[abridge]] that can introduce a reflexive chain production.

### Syntax
```
detour:
        production
```

### Example

In the same way it was removed in the example for [[abridge]], the bracketing production can be added to the grammar. The transformation that reverts the impact of the previous abridge, looks like this:

```
detour(
 [bracket] expr:
        expr
);
```

## Relevant files
* [`shared/xsd/xbgf.xsd`](../blob/master/shared/xsd/xbgf.xsd)
* [`shared/prolog/xbgf1.pro`](../blob/master/shared/prolog/xbgf1.pro)
* [`shared/prolog/xbgf2.pro`](../blob/master/shared/prolog/xbgf2.pro)
* [`shared/rascal/src/transform/library/Chaining.rsc`](../blob/master/shared/rascal/src/transform/library/Chaining.rsc)

## See also
* Detour is a part of [[XBGF]]

## Contributors
* [Ralf Lämmel (@rlaemmel)](https://github.com/rlaemmel)
* [Vadim Zaytsev (@grammarware)](https://github.com/grammarware)


