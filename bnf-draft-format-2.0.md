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

testcall        ::= 

value           ::= [ "nil" | "true" | "false" ]#match(:identifier);
nativeType      ::= [ "func" | "bool" | "number" | "string" ]#match(:identifier);
containerType   ::= "@".continue [ "list" | "tree" | "stack" | "queue" ]#match(:identifier);
type            ::= nativeType | customType;
keyword         ::= [ "while" | "if" ]#match(:identifier);

var             ::= type :identifier;


/*
**
** Examples
*/
```