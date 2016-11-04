```-> until (includes)```  
```-< until (excludes)```  
```> var;```  

CSV
```
sepchar ::= +ifExists(+args["p"], ","); // comma by default
simpleField(+spaceSensitive) ::= -< sepchar;
quoteField ::= '"' -> '"' [ '"' quoteField ]?;

field(+group) ::= quoteField | simpleField;
fline = r ::= field [ sepchar field ]* > r +escapeStr("\n");
line(nb) ::= field [sepchar field]{nb}
main ::= fline > nb line(nb);
```

json_number
```
digit19 ::= "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9";
digit ::= "0" | digit19;
number(+spaceSensitive) ::= [ "-" ]? ( "0" | ( digit19 [digit]*)) [ '.' [digit]+ ]? [ ("e" | "E") ["+" | "-"]? [digit]+ ]?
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
