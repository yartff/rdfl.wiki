BNF protocol ideas/draft

rule attributes
```
hash(+spaceSensitive) ::= xb{8} "-" xb{4} "-" xb{4} "-" xb{4} "-" xb{12};
// Won't consume blank characters between tokens
```

built-ins
```
:str(T)
T: SHELL, C, DOUBLEQUOTE, SINGLEQUOTE, QUOTE.
shellString ::= :str(SHELL);
```
```
:identifier(T)
T: C, BLOCK, ALLOW_DASH, DISALLOW_UNDERSCORE.
```