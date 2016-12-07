```
object_pair ::= string ":" value;
object ::= "{" :listPrm(object_pair, ",") "}";
array ::= "[" :listPrm(value, ",") "]";

value ::= string | number | object | array | true | false | null;

true ::= "true"#asIdentifier ;
false ::= "false"#asIdentifier ;
null ::= "null"#asIdentifier ;

string ::= '"' [ bs_char | unicode_char ] '"';

bs_char -spaceSensitive ::= '\' [ '"' | '\' | '/' | "b" | "f" | "n" | "r" | "r" | "u" hex#rep(4) ];

number -spaceSensitive ::= [ '-' ]? [ "0" | [ "http://json.org/" ] ];
```