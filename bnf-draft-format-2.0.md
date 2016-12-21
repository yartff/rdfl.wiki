```c
// syntax

stx_nativeValue					::= [ "nil" | "true" | "false" ]#as(&:identifier);
stx_nativeType					::= [ "func" | "bool" | "int" | "str" ]#as(&:identifier);
stx_keyword						::= [ "while" | "if" | "else" | "throw" | "for"  | "this"]#as(&:identifier);
stc_nativeContainerType			::= [ "list" ]#as(&:identifier%BNF)
// std.bnf

:list(rule elem, str sep = ",") > int i ::=
	{ i = 0; } [ elem { ++i; } [ sep#continue elem { ++i; } ]* ]? ")";

// !#$%^&*_+=-.,/?
// ::= @container
// rule[params] [-option]* [ ">" var]

postRName
postRExec -sp	::= "#"#continue postRName [ "("#continue [ paramList ]? ")" ]?
postRExecList	::= [ postRExec ]*;


ruleCall -sp	::=	[ ":" ]?#continue :identifier [ paramList ]?;
match			::=	:str | ruleCall;
group			::=	"[" rule "]" [ "*" | "?" | "+"]?;

routine			::=	group | match;
factor			::=	routine postRExecList [ codeSegment ]?
orList			::=	:list(factor, "|");
rule			::= :list(orList, null); // null -> needs blank separator

/*
** routine "#" :identifier		-> post-routine condition/execution
**
**		#continue(factor | group | rule):	If factor or group is success, the rest of the routine must match.
**								If not, throws a syntaxError exception.
**								> consumes because contexts are useless if we know what to expect
**		#as(match):				Matches with str or rule
**		#catch codeSegment:		Execute code upon exception caught
**		#0 codeSegment:			Execute code if factor returned
*/

/*
** "@" :identifier				-> container
**
**		@list<type>, tree, json, stack, queue
**		
*/
/*
** 1
** Language
*/

paramList          ::= :list(&varDecl);

ruleOption -spaceSensitive ::= "-" :identifier [ "=" ["yes" | "no"]#as(&:identifier) ]?;
ruleCall_name   ::= :identifier;
ruleCall        ::= [ ":" ]? ruleCall_name;
ruleCalls       ::= [ ruleCall ]*;
rule            ::= :identifier
                    [ paramList ]? // ? -> .0 {}
                    [ ">"#continue varDecl ]?
                    [ ruleOption ]*
                    "::="
                    :list(&factor, "|"); // apply #continue on factor

containerType -spaceSensitive  ::= "@"#continue stx_nativeContainer;
type            ::= nativeType | customType;


ruleInd         ::= "&" ruleCall /*_ind ? */;
varDecl         ::= type :identifier;



// > RAII
// > Params Polymorphism
// > Detect terminal symbols
// file.func ?
// > rule ptr with prototype (or rule arrays)
// custom types (structs)
/*
** this.count
** this.result (0: none, 1: count, 2: syntaxError)
*/

/*
**
** Examples
*/
```