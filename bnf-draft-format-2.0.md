```c
// syntax

stx_nativeValue					::= [ "nil" | "true" | "false" ]#match(&:identifier);
stx_nativeType					::= [ "func" | "bool" | "int" | "str" ]#match(&:identifier);
stx_keyword						::= [ "while" | "if" | "else" | "throw" | "for" ]#match(&:identifier);

// std.bnf

:list(rule elem, str sep = ",") > int i ::= { i = 0; } [ elem { ++i; } [ sep elem { ++i; } ]* ]? ")";

// !#$%^&*_+=-.,/?
// ::= @container
// rule[params] [-option]* [> var]

ruleCall -sp	::=	[ ":" ]?#continue :identifier;
match		::=	str | ruleCall;
group		::=	"[" rule "]" [ "*" | "?" | "+"]?;
factor		::=	group | match [ codeSegment ]?;
rule		::=	factor [ "|"#continue factor ]*;

/*
** "#"
**   ruleCall# []# ""# -> post-routine condition/execution
**   #continue:			If factor or group is success, the rest of the factor must match.
**						If not, throws a syntaxError exception.
**
/*
** 1
** Language
*/

params          ::= :list(&varDecl);

// file.func ?

/*
** this.count
** this.result (0: none, 1: count, 2: syntaxError)
*/

ruleOption -spaceSensitive ::= "-" :identifier [ "=" ["yes" | "no"]#match(&:identifier) ]?;
ruleCall_name   ::= :identifier;
ruleCall        ::= [ ":" ]? ruleCall_name;
ruleCalls       ::= [ ruleCall ]*;
rule            ::= :identifier
                    [ params ]? // ? -> .0 {}
                    [ ">"#continue varDecl ]?
                    [ ruleOption ]*
                    "::="
                    :list(&factor, "|"); // apply #continue on factor

containerType -spaceSensitive  ::= "@"#continue [ "list" | "tree" | "stack" | "queue" | "json" ]#match(&:identifier);
type            ::= nativeType | customType;


ruleInd         ::= "&" ruleCall /*_ind ? */;
varDecl         ::= type :identifier;



// > RAII
// > Params Polymorphism

/*
**
** Examples
*/
```