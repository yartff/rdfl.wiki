```
/*
** 0
** Default Behaviour
*/

// > RAII
// > Params Polymorphism

// !@#$%^&*_+=-.,/?

/*
** 1
** Basics
*/


value           ::= [ "nil" | "true" | "false" ]#match(:identifier);
nativeType      ::= [ "func" | "bool" | "number" | "string" ]#match(:identifier);
customType      ::= [ "@".continue [ "list" | "tree" ]#match(:identifier);
type            ::= nativeType | customType;
keyword         ::= [ "while" | "if" ]#match(:identifier);

var             ::= type :identifier;


/*
**
** Examples
*/
```