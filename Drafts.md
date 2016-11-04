BNF protocol ideas/draft

```
hash ::= xb{8} "-" xb{4} "-" xb{4} "-" xb{4} "-" xb{12};
```

```
shellString ::= :str(SHELL);
```

built-ins
```
:str(T);
T: SHELL, C, DOUBLEQUOTE, SINGLEQUOTE, QUOTE
```