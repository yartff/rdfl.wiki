```c
// syntax

stx_nativeValue					::= [ "nil" | "true" | "false" ]#as(&:identifier%BNF);
stx_nativeType					::= [ "func" | "bool" | "int" | "str" ]#as(&:identifier%BNF);
stx_keyword						::= [ "while" | "if" | "else" | "throw" | "for"  | "this"]#as(&:identifier%BNF);
stc_nativeContainerType			::= [ "list" ]#as(&:identifier%BNF)
// std.bnf

:list(rule elem, str sep = ",") > int i ::=
	{ i = 0; } [ elem { ++i; } [ sep#continue elem { ++i; } ]* ]? ")";
:needBlank -sp	::= " " | "\t" | "\n" | "\r"
	
// !#$%^&*_+=-.,/?
// ::= @container
// rule[params] [-option]* [ ">" var]

postRName
postRExec -sp	::= "#"#continue postRName [ "("#continue [ paramList ]? ")" ]?
postRExecList	::= [ postRExec ]*;


ruleCall -sp	::=	[ ":" ]?#continue :identifier%BNF [ paramList ]?;
match			::=	:str%D | ruleCall;
group			::=	"[" ruleBody "]" [ "*" | "?" | "+"]?;

routine			::=	group | match;
factor			::=	routine postRExecList [ codeSegment ]?
orList			::=	:list(&factor, "|");
ruleBody		::= :list(&orList, null); // null -> needs blank separator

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
**		action on
**		flag_activates, flag_run - (int level)
**		-spaceSensitive
**		-terminalSymbol
**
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
ruleDecl		::= :identifier
                    [ paramList ]? // ? -> .0 {}
                    [ ">"#continue varDecl ]?
                    [ ruleOption ]*;
rule            ::=  ruleDecl "::=" ruleBody;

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

// RDFL_P_NEEDBLANK
/*
** this.count
** this.result (0: none, 1: count, 2: syntaxError)
*/


/*
**
** Examples
*/
```