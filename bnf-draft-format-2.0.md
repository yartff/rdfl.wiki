```
/*
** 0
** Default Behaviour
*/

// > RAII
// > Params Polymorphism

// !#$%^&*_+=-.,/?
// ::= @container
// rule[params] [-option]* [> var]

/*
** 1
** Basics
*/

:list(rule elem, str sep = ",") > int i ::= { i = 0; } sep#continue [ elem { ++i; } [ sep elem { ++i; } ]* ]? ")";

params          ::= :list(&varDecl);

// file.func ?

ruleCall_name   ::= :identifier;
ruleCall        ::= [ ":" ]? ruleCall_name
ruleCalls       ::= [ ruleCall ]*
func            ::= :identifier
                    [ params ]? // ? -> .0 {}
                    [ ">"#continue varDecl ]?
                    "::="

                    :list(&ruleCalls, "|");

value           ::= [ "nil" | "true" | "false" ]#match(&:identifier);
nativeType      ::= [ "func" | "bool" | "int" | "str" ]#match(&:identifier);
containerType   ::= "@"#continue [ "list" | "tree" | "stack" | "queue" ]#match(&:identifier);
type            ::= nativeType | customType;
keyword         ::= [ "while" | "if" | "throw" ]#match(&:identifier);

ruleInd         ::= "&" ruleCall_name;
varDecl         ::= type :identifier;


/*
**
** Examples
*/
```