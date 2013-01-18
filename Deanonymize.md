While labels are only used to name individual productions, selectors can name arbitrary parts of any BGF expression. This command allows to add a selector to the existing production. To avoid disambiguations, the whole production rule is required as an argument, with the newly introduced part being marked.

### Syntax
```
deanonymize:
        marked-production
```

### Example

Selectors can be introduced one at a time or in batch, but each one must be marked separately. For instance, given the input:

```
A:
        first::"a" "a" "a"
```

After using this transformation:

```
deanonymize(
 A:
        first::"a" <second::"a"> <third::"a">
);
```

Will look like this:

```
A:
        first::"a" second::"a" third::"a"
```

## Relevant files
* [`shared/xsd/xbgf.xsd`](../blob/master/shared/xsd/xbgf.xsd)
* [`shared/prolog/xbgf1.pro`](../blob/master/shared/prolog/xbgf1.pro)
* [`shared/prolog/xbgf2.pro`](../blob/master/shared/prolog/xbgf2.pro)
* [`shared/rascal/src/transform/library/Labels.rsc`](../blob/master/shared/rascal/src/transform/library/Labels.rsc)

## See also
* Deanonymize is a part of [[XBGF]]

## Contributors
* [Ralf Lämmel (@rlaemmel)](https://github.com/rlaemmel)
* [Vadim Zaytsev (@grammarware)](https://github.com/grammarware)

