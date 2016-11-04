-> until (includes)
-< until (excludes)
'>' var;

```
sepchar ::= +ifExists(+args["p"], ",") | +escapeStr("\n");
simpleField ::= -< sepchar;
quoteField ::= '"' -> '"' [ '"' quoteField ]?;

field(+group) ::= quoteField | simpleField;
fline = r ::= field [ sepchar field ]* > r;
line(nb) ::= field [sepchar field]{nb}
main ::= fline > nb line(nb);
```
