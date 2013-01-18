Production rules can be removed from existing vertical definitions. The remaining definition must not become empty, i.e., undefined. There is the [[undefine]] operator that can be applied in that case. There is also a horizontal mode (cf. [[RemoveH]]) of removing branches from choices.

### Syntax
```
[vertical] remove:
        production
```

Vertical removal operates on the level of productions: it takes away one production rule for some nonterminal leaving at least one more in the grammar.

### Example
Given the input:

```
expr:
        int
expr:
        id
```

After using this transformation:

```
removeV(
 expr:
        id
);
```

The result will look like this:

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
* Extract is a part of [[XBGF]]

## Contributors
* [Ralf Lämmel (@rlaemmel)](https://github.com/rlaemmel)
* [Vadim Zaytsev (@grammarware)](https://github.com/grammarware)

