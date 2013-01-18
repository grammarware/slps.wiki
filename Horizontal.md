Turn a definition based on multiple productions into a top choice-based one.

The action is a reverse of [[vertical]].

### Syntax
```
horizontal:
        nonterminal::nonterminal
```

### Example

If some or all of the original production rules are labelled:

```
[onedec] decs:
        dec
[moredecs] decs:
        dec decs
```

then, after using this transformation:

```
horizontal(decs);
```

each label is converted to a selector in a corresponding place:

```
decs:
        onedec::dec
        moredecs::(dec decs)
```

## Relevant files
* [`shared/xsd/xbgf.xsd`](../blob/master/shared/xsd/xbgf.xsd)
* [`shared/prolog/xbgf1.pro`](../blob/master/shared/prolog/xbgf1.pro)
* [`shared/prolog/xbgf2.pro`](../blob/master/shared/prolog/xbgf2.pro)
* [`shared/rascal/src/transform/library/Intermittent.rsc`](../blob/master/shared/rascal/src/transform/library/Intermittent.rsc)

## See also
* Horizontal is a part of [[XBGF]]

## Contributors
* [Ralf Lämmel (@rlaemmel)](https://github.com/rlaemmel)
* [Vadim Zaytsev (@grammarware)](https://github.com/grammarware)

