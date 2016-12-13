```
listNFmt(string sep, rule route, int n) > bool ::= {
  int   i = 0;
  while (i < n) {
    if (i /* != 0 */)
      sep#asRule() .0 { return (false); };
    route() .0 { return (false); };
    ++i;
  }
  return (true);
}
```

```
listFmt(string sep, rule route) > int ::= {
  int   i;
  route() /* .catch { return (ERR_BNF); } */ .0 { return (0) };
  i = 0;
  while {
    sep#asRule() .0 { return (i); };
    route() .catch .0 { return (ERR_BNF); };
    ++i;
  }
  return (i);
}
```

Types are just chunk of data validated by a rule.  
Native types:
```
nil, string, number, rule, bool.
```
You can create custom types by returning a validated chunk or string.

CSV
```
sepchar ::= ',';
simpleField() -spaceSensitive ::= :readUntil(sepchar);
quoteField ::= '"' :readUntil('"') .fail { ERR_BNF } [ '"'#continue quoteField.0{ :raiseError( ]?;
```

json_number
```
digit19 ::= :range(1, 9);
digit ::= :range(0, 9);
number() -spaceSensitive ::= [ "-" ]? ( "0" | ( digit19 [digit]*))  
[ '.' [digit]+ ]? [ ("e" | "E") ["+" | "-"]? [digit]+ ]?;
```

Op list
```
=
::=
>
[]*+?
{}
->
-<
+id
()
```
```-> until (includes)```  
```-< until (excludes)```  
```> var;```

contexts:
ids
if a rule > 0 && rdfl_p_setcontext, then the last context has been set to current
ctxid_t getLastCtxId(void);

```
(("abcd"))  \1 \2
lol ::= a > var_a b > var_b { } ;
mdr ::= a;

command ::= "/u/([.]+)['/']?".regexp() { this[1]; } | "mdr";
rule -extern ::= command(first_arg) {
  this.funcExec();
}
```