```
:error(string str) = e
d_opt_mandatory ::= {
  if (_argsGet("d") == nil)  {
    :raiseError("d option unspecified");
  }
}
```

Native types
```
nil, string, number, floating point, ...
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