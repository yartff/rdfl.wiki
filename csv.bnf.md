-> until (includes)  
-< until (excludes)  
> var;  

```
sepchar ::= +ifExists(+args["p"], ","); // comma by default
simpleField(+spaceSensitive) ::= -< sepchar;
quoteField ::= '"' -> '"' [ '"' quoteField ]?;

field(+group) ::= quoteField | simpleField;
fline = r ::= field [ sepchar field ]* > r +escapeStr("\n");
line(nb) ::= field [sepchar field]{nb}
main ::= fline > nb line(nb);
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
