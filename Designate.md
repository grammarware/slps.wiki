An unlabeled production is labeled. The argument production is the intended result, i.e., the labeled production rule, the transformation refuses to work if the argument production contains no label.

Labelling transformations serve two roles usually: they can be used directly to make the labels in both grammars agree so that they can converge; or they are used to mark the target for the transformations that follow them and perform local manipulations.

### Syntax
```
designate:
        production
```

### Example
Given the input:

```
expr:
        int
```

After using this transformation:

```
designate(
 [intexpr] expr:
        int
);
```

Will look like this:

```
[intexpr] expr:
        int
```

## Relevant files
* [`shared/xsd/xbgf.xsd`](../blob/master/shared/xsd/xbgf.xsd)
* [`shared/prolog/xbgf1.pro`](../blob/master/shared/prolog/xbgf1.pro)
* [`shared/prolog/xbgf2.pro`](../blob/master/shared/prolog/xbgf2.pro)
* [`shared/rascal/src/transform/library/Labels.rsc`](../blob/master/shared/rascal/src/transform/library/Labels.rsc)

## See also
* Designate is a part of [[XBGF]]

## Contributors
* [Ralf Lämmel (@rlaemmel)](https://github.com/rlaemmel)
* [Vadim Zaytsev (@grammarware)](https://github.com/grammarware)

