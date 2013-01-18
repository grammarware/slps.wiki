Labels, nonterminals, selectors and terminals can be renamed. Being in line with the fundamental notion of renaming, such renaming must be done consistently throughout the entire grammar, without introducing any clashes.

Renaming labels is a semantic preserving grammar transformation pretty-printed as renameL. Given two label names, it simply searches the grammar for productions with the original label and re-designates them with the new one.

`renameL` is essentially syntactic sugar for the specific combination of [[unlabel]] and [[designate]].

### Syntax
```
[label] rename:
        from::label to::label
```

### Example
Given the input:

```
[constant] expr:
        int
[binary] expr:
        expr op::binary_op expr
[unary] expr:
        op::unary_op expr
```

After using this transformation:

```
renameL([binary], [binary_expr] );
```

Will look like this:

```
[constant] expr:
        int
[binary_expr] expr:
        expr op::binary_op expr
[unary] expr:
        op::unary_op expr
```

## Relevant files
* [`shared/xsd/xbgf.xsd`](../blob/master/shared/xsd/xbgf.xsd)
* [`shared/prolog/xbgf1.pro`](../blob/master/shared/prolog/xbgf1.pro)
* [`shared/prolog/xbgf2.pro`](../blob/master/shared/prolog/xbgf2.pro)
* [`shared/rascal/src/transform/library/Labels.rsc`](../blob/master/shared/rascal/src/transform/library/Labels.rsc)

## See also
* RenameL is a part of [[XBGF]]

## Contributors
* [Ralf Lämmel (@rlaemmel)](https://github.com/rlaemmel)
* [Vadim Zaytsev (@grammarware)](https://github.com/grammarware)

