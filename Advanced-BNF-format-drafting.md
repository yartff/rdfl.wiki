```
func ::= [":"]? idFuncName [ '(' idType idParamName [ "," idType idParamName ]* ')' ]? [ idReturnType ]?

prm ::= idType idParamName;
func ::= [":"]? idFuncName [ '(' :listFmt(prm, ",") ')' ]? [ idReturnType ]?
```

Types are just chunk of data validated by a rule.  
Native types:
```
nil, string, number, func.
```
You can create custom types by returning a validated chunk or string.

CSV
```
sepchar ::= {
  s = :argsGet("p");
  if (s == :nil) {
    s = ",";
  }
  return (s);
};

simpleField() +spaceSensitive ::= -< sepchar;
quoteField ::= '"' -> '"' [ '"' .fail {
  :raiseError("double quote expected");
} quoteField ]?;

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

```
(("abcd"))  \1 \2
lol ::= a > var_a b > var_b { } ;
mdr ::= a;

command ::= "/u/([.]+)['/']?".regexp() { this[1]; } | "mdr";
rule -extern ::= command(first_arg) {
  this.funcExec();
}
```