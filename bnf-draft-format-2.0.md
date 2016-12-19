```c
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


/*
** this.count
** this.result (0: none, 1: count, 2: syntaxError)
*/


ruleOption -spaceSensitive ::= "-" :identifier;
ruleCall_name   ::= :identifier;
ruleCall        ::= [ ":" ]? ruleCall_name;
ruleCalls       ::= [ ruleCall ]*;
rule            ::= :identifier
                    [ params ]? // ? -> .0 {}
                    [ ">"#continue varDecl ]?
                    [ ruleOption ]*
                    "::="
                    :list(&or_expr, "|");

value           ::= [ "nil" | "true" | "false" ]#match(&:identifier);
nativeType      ::= [ "func" | "bool" | "int" | "str" ]#match(&:identifier);
containerType -spaceSensitive  ::= "@"#continue [ "list" | "tree" | "stack" | "queue" | "json" ]#match(&:identifier);
type            ::= nativeType | customType;
keyword         ::= [ "while" | "if" | "throw" ]#match(&:identifier);

ruleInd         ::= "&" ruleCall_name;
varDecl         ::= type :identifier;


/*
**
** Examples
*/
```