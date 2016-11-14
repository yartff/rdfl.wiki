```
[":"]? idFuncName [ '(' idType idParamName [ "," idType idParamName ]* ')' ]? [ idReturnType ]?

prm ::= idType idParamName;
[":"]? idFuncName [ '(' :listFmt(prm, ",") ')' ]? [ idReturnType ]?
```

```
:error(string str) type ::= { return (TODO); };
d_opt_mandatory ::= {
  if (:argsGet("d") == nil)  {
    :raiseError("d option unspecified");
  }
};

default_opt(string opt, string default) > string r ::= {
  local string u = :argsGet(opt);
  if (u == nil) { return default; }
  return (u);
};
```

Types are just chunk of data validated by a rule.  
Native types:
```
nil, string, number, floating point, 
```
You can create custom types by returning a validated chunk or string.

CSV
```
sepchar ::= :argsGet("p", ","); // comma by default
simpleField() +spaceSensitive ::= -< sepchar;
quoteField ::= '"' -> '"' [ '"' quoteField ]?;

field(+group) ::= quoteField | simpleField;
fline = r ::= field [ sepchar field ]* > r +escapeStr("\n");
line(nb) ::= field [sepchar field]{nb}
main ::= fline > nb line(nb);
```

json_number
```
digit19 ::= '1' | '2' | '3' | '4' | '5' | '6' | '7' | '8' | '9';
digit ::= '0' | digit19;
number(+spaceSensitive) ::= [ "-" ]? ( "0" | ( digit19 [digit]*))  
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