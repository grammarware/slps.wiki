As [[project]], but with an additional precondition that the part to be removed should consist of terminals. This is checked automatically by the XBGF engine: if the precondition fails, the transformation is inapplicable.

### Syntax
```
abstractize:
        marked-production
```

### Example
Given the input:

```
A:
        b "x" c "y"
```

After using this transformation:

```
abstractize(
 A:
        b <"x"> c "y"
);
```

Will look like this:

```
A:
        b c "y"
```

## Relevant files
* [`shared/xsd/xbgf.xsd`](../blob/master/shared/xsd/xbgf.xsd)
* [`shared/prolog/xbgf1.pro`](../blob/master/shared/prolog/xbgf1.pro)
* [`shared/prolog/xbgf2.pro`](../blob/master/shared/prolog/xbgf2.pro)
* [`shared/rascal/src/transform/library/Terminals.rsc`](../blob/master/shared/rascal/src/transform/library/Terminals.rsc)

## See also
* Abstractize is a part of [[XBGF]]

## Contributors
* [Ralf Lämmel (@rlaemmel)](https://github.com/rlaemmel)
* [Vadim Zaytsev (@grammarware)](https://github.com/grammarware)

