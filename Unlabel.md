This is a reverse of designate that strips an existing production from a label.

### Syntax
```
unlabel:
        label
```

### Example
Unlike [[designate]], this transformation relies on the fact that all labels are unique within a grammar. This assumption allowed us to simplify the calling syntax. So, given the input:

```
[intexpr] expr:
        int
```

After using this transformation:

```
unlabel([intexpr]);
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
* [`shared/rascal/src/transform/library/Labels.rsc`](../blob/master/shared/rascal/src/transform/library/Labels.rsc)

## See also
* Unlabel is a part of [[XBGF]]

## Contributors
* [Ralf Lämmel (@rlaemmel)](https://github.com/rlaemmel)
* [Vadim Zaytsev (@grammarware)](https://github.com/grammarware)

