An unused definition (at most used within the definition itself) is removed. The [[undefine]] operator should be used instead when the definition must be removed despite remaining uses. The [[removeV]] operator should be used instead when only part of the definition (i.e., a production of a vertical definition) is to be removed.

### Syntax
```
eliminate:
        nonterminal::nonterminal
```

### Example
For instance,

```
expr:
        int
intexpr:
        int
```

After using this transformation:

```
eliminate(intexpr);
```

Will look like this:

```
expr:
        int
```

## Relevant files
* [`shared/xsd/xbgf.xsd`](../blob/master/shared/xsd/xbgf.xsd)
* [`shared/prolog/xbgf1.pro`](../blob/master/shared/prolog/xbgf1.pro)
* [`shared/prolog/xbgf2.pro`](../blob/master/shared/prolog/xbgf2.pro)
* [`shared/rascal/src/transform/library/Productions.rsc`](../blob/master/shared/rascal/src/transform/library/Productions.rsc)

## See also
* Eliminate is a part of [[XBGF]]

## Contributors
* [Ralf Lämmel (@rlaemmel)](https://github.com/rlaemmel)
* [Vadim Zaytsev (@grammarware)](https://github.com/grammarware)

