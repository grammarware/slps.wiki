This is a debugging trick for the [[Prolog]] implementation of [[XBGF]]. When the `dump` command is encountered, the transformation sequence stops and the grammar in its current state is dumped to the file `xbgf.log`.

The contents of xbgf.log can be used as an input for grammar comparator or for copy-pasting productions and expressions from the grammar to the construction point of the XBGF sequence.

### Syntax
```
dump:
        ε
```

## Relevant files
* [`shared/prolog/xbgf1.pro`](../blob/master/shared/prolog/xbgf1.pro)
* [`shared/xsd/xbgf.xsd`](../blob/master/shared/xsd/xbgf.xsd)

## See also
* Dump is a part of [[XBGF]]

## Contributors
* [Ralf Lämmel (@rlaemmel)](https://github.com/rlaemmel)
* [Vadim Zaytsev (@grammarware)](https://github.com/grammarware)

