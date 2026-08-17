# Compilers

Sclp: A Language Processor for a Small C-like Language
(version 2.0)
Uday Khedker
Department of Computer Science & Engg., IIT Bombay


About	History	Future	Functionality	Building SCLP	Input Language	Phases of SCLP	SCLP Levels	Assignments	Design of SCLP


About Sclp

The language processor sclp has been implemented for UG courses cs302+cs316: Implementation of Programming Languages (theory and lab) at IIT Bombay. It is designed and implemented by Uday Khedker with the help of many students. You can read details about its history and possible future.

If you are new to the area of compilers, you may want to see this for an overview before proceeding further.

The main motivation behind this implementation has been to create a small well-crafted code base for a UG compiler construction class such that it can be enhanced systematically by the students. The focus in on incremental construction with some increments coming from language features and some coming from the phases in compilation. Thus the complexity of understanding the complete compilation is controlled by restricting the input language also apart from omitting phases or modules of the language processor. We believe that this provides a much better feel of compiler construction than the traditional approach of enhancing the compiler phase-wise for the full language. A secondary goal of sclp is to support interpretation so that students can understand the relationship between compilation and interpretation first-hand.

We welcome feedback and suggestions on improving sclp, as also bug reports.


Functionality of Sclp

This language processor takes as input programs written in a subset of C with some extensions (described below). Based on command line parameters, the read program is either interpreted or compiled to generate equivalent spim assembly language program. You may find this course on MIPS assembly programming to be very useful.

Compilation of a program through sclp involves translating a representation of the program into another through a series of steps. This sequence of translation is illustrated below:

SCLP IRs

All these representations (other than the concrete syntax tree, which is constructed implicitly during parsing) are available as text files produced by appropriate command line switches. The complete usage of the sclp command with all options is as shown below.

$ ./sclp --help
Usage: sclp [OPTION...] [FILE]
Sclp - A language processor for C-like language

      --sa-scan              Stop after scanning
      --sa-parse             Stop after parsing
      --sa-ast               Stop after constructing Abstract Syntax Tree
                             (AST)
      --sa-tac               Stop after constructing Three Address Code (TAC)
      --sa-rtl               Stop after constructing Register Transfer Language
                             (RTL) code
      --show-tokens          Show the tokens in FILE.toks (or out.toks)
      --show-ast             Show abstract syntax trees in FILE.ast (or
                             out.ast)
      --show-tac             Show the Three Address Code in FILE.tac (or
                             out.tac)
      --show-rtl             Show the Register Transfer Language code in
                             FILE.rtl (or out.rtl)
      --show-symtab          Show the symbol table after RTL construction (when
                             offsets are allocated) in FILE.sym, (or out.sym)
      --show-asm             Generate the assembly program in FILE.spim (or
                             out.spim). This is the default action and is
                             suppressed only if a valid `sa-...' option is
                             given to stop the compilation after some earlier
                             phase.
      --show-json-ast        Show the Abstract Syntax Tree in JSON format
      --show-json-tac        Show the Three Address Code in JSON format
      --show-json-rtl        Show the Register Transfer Language code in JSON
                             format
      --read-json-ast        Use the input file (in JSON format) to generate
                             the AST and skip all the phases from scanning to
                             parsing
      --read-json-tac        Use the input file (in JSON format) to generate
                             the TAC and skip all the phases from scanning to
                             TAC generation
      --read-json-rtl        Use the input file (in JSON format) to generate
                             the RTL code and skip all the phases from scanning
                             to RTL generation
  -d, --demo                 Demo version. Use stdout for the output instead of
                             files
      --gen-temp-symb-table  Populate Symbol Table For Temporaries
  -e, --single-stmt-bb       Flag to construct single statement basic blocks
  -?, --help                 Give this help list
      --usage                Give a short usage message
  -V, --version              Print program version


The usage with optional passes enabled produces a much longer output.

The compilation can also be stopped after a given phase. Besides, AST, TAC, and RTL IRs can be exported in JSON format or imported in JSON format. When the --read-jason-<IR>is given, the compilation skips all the earlier phases, takes the given IR as input, and executes the subsequent phases depending upon the other flags.

For simplicity, we have divided sclp into two parts: Interpreter and Compiler. Currently only the compilation mode is enabled (and hence the -eval option has been withdrawn). Currently, the compiler does not do register allocation (or any other optimization).


Building Sclp



sclp
          usage



Language supported by Sclp

The language supported by sclp is based on C with several simplifications and some enrichments. We describe it in terms of data types, values, operations on them, and data and control constructs. This description is based on the current design. The language and sclp is a work in progress and will be updated later.

Data type, values, and operations on values

sclp supports integers, floating point numbers, booleans values, and strings:
Integer (int) and floating point (float) numbers have the usual semantics in C (4 byte values for integers and 8 byte values for floating point numbers). They appear as constants in programs and new values can be computed using the following arithmetic operators: ternary operator ?: (conditional expression); binary operators +, -, *, /; and unary operator -. They can be compared using the comparison operators <,  <=, >, >=, !=, and ==. These values can be read from standard input and can be printed on standard output. The floating point numbers appearing in the program are accepted only in decimal point format. However, the spim input-output support accepts without a decimal point as input value for a floating point variable.

Unlike C, integers are not interpreted as boolean values. Instead there is a type called bool and boolean values are computed using the comparison operators. They can be assigned to variables and can be operated by the boolean operators &&, ||, and !. Note that boolean values do not have a concrete syntax to appear in the programs and thus we cannot use true or false as constants in a program. (This design choice has been made to keep the number of classes in sclp implementation small, primarily for rolling out a reference implementation on time; it may change later.)  If true and false values are required, they can be computed by assigning comparison expressions such as 3>5 (for false value) and 3<5 (for true value) to variables declared as bool. These values cannot be read from standard input or printed on standard output.

The strings (string) supported by sclp appear as sequences of characters in a pair of double quotes (").  There are no operators on strings (nor any library functions) to compute strings or compare them. They can be assigned to variables and can be passed around from a variable (declared as string) to another through assignments. They cannot be read from standard input but can be printed on standard output. Since there are no operations on strings, they are not null terminated. Besides, there is no escape character and hence a double quote cannot appear within a string.
Language Constructs

At the moment, the language supports scalar values (int, float, bool, string), pointers and multi-dimensional arrays. Pointers can point only to scalars and arrays can contain only scalars. There are no user defined types. Pointers and arrays are written in the usual C syntax.

The computations in a program are organized using the following constructs:

A program is contained in a single file (i.e. separate compilation is not supported).

Comments can be introduced in C++ style. They ignore everything appearing after // until the end of the line containing it.

There are three kinds of expression: arithmetic, comparison (or relational), and boolean.
The arithmetic operators have higher precedence than the relational operators which in turn have a higher precedence than the boolean operators. Within a group of operators (arithmetic, relational, and boolean), the operators have the usual precedences. The relational operators are non-associative; other operators have the usual associativity as in C.
The arithmetic expressions can be used in comparison expressions (but not the other way round), which in turn, can be used in logical expressions (but not the other way round). Also, no operator accepts values of different types. All expressions are free of side effects, i.e. pre- or post- increment or decrement operators (++ or --) are not supported. Note that as a consequence of this decision, --x is -(-x) in our language and so is --5 (whose value is 5) which is an error in C (side-effect operators can work only on variables).
An arithmetic expression (or a comparison expression) takes the arguments of either int type or float type but they are not allowed to be mixed. For example the expression a+b<c+d is a valid relational expression with the implied (syntactic) grouping (a+b)<(c+d); the compiler does not treat the grouping as a+(b<c)+d because it is invalid as an arithmetic expression. As a consequence, the expression a<b+c<d is invalid under sclp semantics with any grouping. Similarly, the expression a<b&&c<d is a valid logical expression with the implied grouping (a<b)&&(c<d) but a possible grouping a<(b&&c)<d is invalid as a relational expression. Note that some of these distinctions cannot be made purely syntactically and semantic actions are used for prohibiting these errors. Hence some of these errors are not detected when the -sa-parse switch which disables the semantic actions, is used. In summary, relational operators do not take boolean or string operands. Bolean operators take only boolean values as operators.
The result of ternary expression can be a boolean or a string value too.
Expression (a<b)&&(c<d) can also be written as a sequence of statements x = a<b; y = c<d; z = x&&y; where x, y, and z, have been declared as bool variables.
Note that an assignment is not an expression. Hence unlike C, the assignment operator = cannot appear within an expression and a=b=c is disallowed.
Operators have the following precedences and associativities. The higher numbers indicate higher precedence. In the type signature below 
B
 represents the bool type, 
α
 can be either int or float type, and 
α'
 can be one of the int,float, bool, or string type.


Precedence Level
Operator Group
Operators
Type Signature
Associativity
1 (lowest)
Ternary Expression
?, :	
B
×
α'
×
α'
→
α'

Right
2
Boolean
||
B
×
B
→
B

Left
3
&&
B
×
B
→
B

Left
4
!
B
→
B

Right
5
Relational
!=, ==, <, <=, >, >=	
α
×
α
→
B

Non-associative
6
Arithmetic
+, -
α
×
α
→
α

Left
7
*, /
α
×
α
→
α

Left
8 (highest)
- (unary)
α
→
α

Right
       

Statements represent the executable instructions and include the following.

Assignment statements are terminated by a semicolon. A variable of a given type can only be assigned the values of the same type.
Selection statements type if and if-else statements in the usual C syntax.
Iteration statements while and do-while in the usual C syntax. Other statements such as for, switch, and goto are not supported as of now.
Compound statement contain a sequence of statements in a pair of braces ({ and }). Unlike C, compound statements cannot include declarations. Compound statements can be empty (i.e., { } is a valid compound statement).
Unlike C, expressions terminated by a semicolon do not become statements.
Function calls are in C syntax. Unlike C, function calls do not appear as operands of expressions. A function call may appear in the right hand side of an assignment or may be terminated by a semicolon to become an independent statement. If the result of a function is required in an expression, it must be assigned to a variable and the variable used in the expression. A function may be defined anywhere but its prototype declaration must appear as a global declaration.
Print statement prints the value of a variable of the typles int, float, or a string (but not bool), and constants of type  int, float, or a string. A bool value has no concrete syntax hence there is no question of printing it. Unlike C, there is no format string for printing.
Read statement reads the value of an int or a float variable. Strings cannot be read from the input. They can only appear as constants in the program. Unlike C, there is no format string for reading.
Return statement that returns a value for a value-returning function.
All statements can appear only within a function body. Thus there are no static initializations, unlike C.

Functions have optional parameters and optional return value. Function headers are specified in C syntax and are followed by a compound statement. A void function does not return a value and hence does not contain a return statement. Besides, a function may not have parameters. Similar to C, functions are not nested. They may have local variables and may also access global variables. Function prototypes must precede function definitions. Function names cannot be used as variables.

Declarations are in C syntax (type specifier followed by a comma separated list of variables terminated by a semicolon). All local declarations must appear in the beginning before any executable statement (and hence declarations may not contain initializers). Global declarations of variables and functions may be interleaved but every function call or occurrence of a variable must be preceded by its declaration. As usual, local declarations shadow the global declarations in that it is okay for both of them to have a variable with the same name but the global declaration of variable becomes invisible, i.e. a use of the variable correspond to its local declaration.
As usual, a variable name (or a function name) is a sequence of letters (underscore "_" inclusive) or digits but must begin with a letter. All keywords (for introducing types and statements) are reserved and cannot be used as names.
Several example of valid programs have been provided below. The finer details of the language can be discovered by creating examples and running them through the reference implementation.


Phases of Sclp Compiler

Sclp compiles a program by constructing a series of intermediate representations (IRs) such that each IR is computed from the earlier IR. Sclp embodies object oriented design and implementation. The implementation language is C++. Parser and scanner are implemented using lex and yacc (lex/flex manual, yacc/bison manual, lex & yacc book). The overall compilation flow is the classical sequence of various phases as illustrated below.


Schematic of sclp
            compiler


The tasks performed by various modules in the above block diagram are briefly described below.
A scanner reads a program and identifies tokens by grouping together meaningful sequences of characters in the program and removes all comments. It is invoked by the parser and hence returns the tokens to the parser. The parser invokes the scanner repeatedly. The scanner in sclp is implemented using lex. In order to print tokens on demand and also return them to the parser, sclp stores the tokens in a buffer. If the command line switch -tokens is provided, the buffer contents are printed. The command line switch -sa-scan requires sclp to stop processing after scanning. Hence the scanner is called directly from the main program.

The parser receives tokens from the scanner. The execution of the parser constructs the parse tree for the given program implicitly by identifying syntactic categories (such as expressions, statements, function calls etc.) in terms of the relationships of tokens. As each syntactic category is identified, the parser constructs its abstract syntax tree (AST) and performs semantic analysis on it (in our case, type checking and identifying symbols in the current scope). This also requires the parser to enter symbols (i.e. names of variables and functions) in a symbol table. Thus it interacts with the symbol table handler too. The command line switch -ast causes the ASTs to be printed. If the command line switch -sa-parse is given, only parsing is performed but not the semantic analysis and subsequent phases. This option has been implemented by surrounding every block of code corresponding to the semantic actions in the yacc script by a condition check. If the command line switch -sa-ast is given, the semantic analysis is also performed but the processing stops after constructing the ASTs. Command line switch --show-json-ast outputs the AST in JSON format.

The IR Generators reads in ASTs and generates the corresponding TAC (three address code statements). The AST may be constructed by the earlier phases or may be imported using --read-json-ast switch. Similar to an AST, TAC is a machine-dependent IR. Note that the AST structure is a hierarchical structure (i.e. an AST consists of smaller ASTs) whereas the structure of a three address code is a linear structure. It is a sequence of statements such that each statement contains at most three addresses (a result and two operands). This linearization of the tree structure is done by introducing new temporary variables to hold the intermediate results. This representation is a convenient representation for optimizing. Typically, optimizations are performed by constructing a control flow graph over TAC statements but sclp does not construct a control flow graph yet and thus does not perform any optimization. The command line switch -tac prints the TAC statements and -sa-tac stops the processing after three address code generation. Command line switch --show-json-tac outputs the TAC in JSON format.

The Instruction Selector reads TAC constructed by the earlier phases or imported using the --read-json-tac switch. It identifies the machine instruction for each TAC statement and generates statements in a register transfer language (RTL) in which all computations take place in registers. As a consequence, this is a machine dependent IR and uses spim registers in RTL statements. Currently, sclp design is naive because the generated target code loads the values in registers for computation and stores them back after each statement. This repeated loading of values can be avoided by performing register allocation. A global register allocation tries to keep variables in registers across statements whereas a local register allocation uses register efficiently within an expression tree. Currently, sclp performs neither. The only small optimization that sclp does is that it does not load and store values of temporary variables. However, it does not minimize the number of registers that can be used for computing an expression tree and may run out of registers for a large expression. Apart from selecting instructions and using actual spim registers, this phase also decides the position of variables in the stack frame by assigning offsets to them. The -rtl switch causes the RTL code to be printed and the -sa-rtl switch suppresses the subsequent step of emitting the assembly program. Command line switch --show-json-rtl outputs the RTL code in JSON format.

The Assembly Emitter converts RTL statements into assembly statements. The RTL IR may be constructed by the earlier phases of may be imported using the --read-json-rtl switch. This pass replaces local variables by their offsets in stack frames. It also emits a prologue and epilogue for a function; the former contains the code to set up the activation record of the function when the function is invoked. The latter contains the code to pop the activation record and the execution of the function ends. The assembly emitter also emits assembly code to create data for global variables and store string constants in the global data section. Printing of the generated assembly program is the default action and no command line switch is required for enabling it.
The main procedure of the sclp compiler is reproduced below verbatim. All passes are registered with the pass manager by storing a pointer to the entry function of the pass.


int main(int argc, char * argv[])
{   
  // Initializing the pass list
    pass_manager.init_pass_list();

  // Process the command line options
    command_options.process_user_command_options(argc, argv);

  // Executing the passes
      pass_manager.execute_passes();
 
    program_object.delete_all();
 
    return 0;
}


Sclp Levels

We define the following levels of the input language accepted by the sclp compiler. Each level includes all the features of the previous level as illustrated below.

Language Levels

The language features included in different levels are as follows. Although some keywords do not appear in some levels, they continue to be reserved and cannot be used as variable or function names.
Level 1. This level allows:
A single procedure which is the void main procedure.
There can be local or global declarations.
The only statements that are allowed are assignment, print, and read. Note that there is no return statement because the main function is void.
The right hand sides of an assignment can be a variable or a constant.
Here are some examples of valid programs and some examples of invalid programs for level 1.

Level 2. This level extends level 1 by supporting arithmetic expressions in the right hand side. They may involve the binary operators +, -, *, /; and unary operator -a. A conditional expression with the ternary operator is not supported. Here are some examples of valid programs and some examples of invalid programs for level 2.
Level 3. This level extends level 2 by supporting comparison (or relational) expressions, logical expressions, and arithmetic expressions with the ternary operator (eg. e1?e2:e3). Here are some examples of valid programs and some examples of invalid programs for level 3.

Level 4. This level extends level 3 by supporting alterations in control using while, do-while, if, and if-else statements. Other control flow statements such as for, switch, and goto are not supported. This level introduces compound statements. Here are some examples of valid programs and some examples of invalid programs for level 4.

Level 5. This level extends Level 4 by supporting function calls (including recursion). Thus this level adds a return statement to the language as well as return type to the functions.  Here are some examples of valid programs and some examples of invalid programs for level 5.
Level 6. This level extends Level 5 by supporting arrays (using the usual `[ ]' notation) and pointers (using the usual `*' and `&' operators) as in C. However, they cannot be mixed (i.e. arrays of pointers or pointers to arrays are excluded). Also, the formal parameters (as well as the arguments in the print statement) continue to remain the basic types. Here are some examples of valid programs and some examples of invalid programs for level 6.
There is a plan to extend the language further by supporting classes. Besides, dynamic memory allocation  may also be included in future.


The Proposed series of assignment based on incremental construction


The full sclp construction is recommended to be done in a series of six assignments whose deliverables are based on monotonic increments as illustrated below. Different phases have been named with the IR that they produce. The accepted input language is shown in terms of nestings of levels in terms of containment of features. The black boxes show the language features and the compiler phases supported by the deliverable of a particular assignment. They are named A1 to A6 and the names are shown in the top right corner in light blue circles.

Assignment
          series

Assignment A1 requires constructing the scanner and the parser for Level 2 of the language.
Assignment A2 requires enhancing the implementation of A1 by supporting the features of Level 3 and by additionally producing the AST of the input program.
Assignment A3 requires enhancing the implementation of A2 by additionally producing the TAC IR of the input program.

Assignment A4 requires enhancing the implementation of A3 by including the features of Level 4 and extending it to generate RTL.
Assignment A5 requires enhancing the implementation of A4 by additionally producing the RTL IR of the input program.
Assignment A6 requires enhancing the implementation of A5 by including the features of Level 5 and by additionally producing the assembly code for the input program.
Note that these increments are monotonic and the implementation of Assignment i should continue to support all features of Assignment i-1. These increments differ from the conventional increments in which the language remains constant and all phases are implemented for the full language. The blue arrows in the picture below show the sequence of conventional increments whereas the red arrows show the proposed increments.


Increments in assignments


Design of Sclp


The main classes that constitute sclp are:
program, procedure, abstract syntax trees (AST), three address code (TAC), and register transfer language (RTL) statements.
symbol table (persistent as well as volatile symbol table for scope analysis)
register and instruction descriptor
In order to understand the working of a compiler, one needs to understand the grammar and construction of AST. There are other non-trivial questions that need to be answered:
Why multiple TAC statements may be generated for a single AST and why multiple RTL statements may be generated for a single TAC statement.
Why it is useful to also record the place (temporary variable for TAC and register for RTL) that contains the final result of the computation described by a list of TAC or RTL statements.
How the register information has been encoded in the data structures.
How the statement categories (eg. register-to-memory, memory-to-register etc.) have been used for register allocation.
How offsets are assigned to variables.
The activation record structure.
How the machine instructions have been encoded in the data structures.
Points 1, 2, 5, and 6 are generic concepts that can be understood from the first principles. Points 3, 4, and 7 are specific to sclp design. Points 1 and 2 implement the spirit of the syntax directed definition provided in Figure 6.19 (page 379) of the text book (Compilers: Principles, Techniques, and Tools by Aho, Lam, Sethi, and Ullman).

While understanding points 3, 4, 6, and 7, please keep the spim instruction set architecture in mind. You may find this course on MIPS assembly programming to be very useful.


In the rest of this section, the grammar and the top level data structures have been described.
SCLP Grammar

Level 6 of sclp is defined using the following grammar consisting of 100 rules. Each rule has been described using yacc syntax (except for the inclusion of rule numbers). Lower levels restrict the grammar by omitting some rules or by using simpler rules. For example, Level 1 programs contain a single procedure and hence, func_def_list in rule 2 is replaced by func_def in Level 1.



program
	: global_decl_statement_list func_def_list                                               (rule 1)
	| func_def_list                                                                          (rule 2)
;

global_decl_statement_list
	: global_decl_statement_list func_decl                                                   (rule 3)
	| global_decl_statement_list var_decl_stmt                                               (rule 4)
	| var_decl_stmt                                                                          (rule 5)
	| func_decl                                                                              (rule 6)
;

func_decl
	: func_header '(' formal_param_list ')' ';'                                              (rule 7)
	| func_header '('')' ';'                                                                 (rule 8)
;

func_def_list
	: func_def_list func_def                                                                 (rule 9)
	| func_def                                                                               (rule 10)
;

func_header
	: named_type NAME                                                                        (rule 11)
;

func_def
	: func_header '('formal_param_list')' '{'optional_local_var_decl_stmt_list statement_list'}'(rule 12)
	| func_header '(' ')' '{' optional_local_var_decl_stmt_list statement_list '}'           (rule 13)
;

formal_param_list
	: formal_param_list ',' formal_param                                                     (rule 14)
	| formal_param                                                                           (rule 15)
;

formal_param
	: param_type NAME                                                                        (rule 16)
;

param_type
	: INTEGER                                                                                (rule 17)
	| FLOAT                                                                                  (rule 18)
	| BOOL                                                                                   (rule 19)
	| STRING                                                                                 (rule 20)
;

statement_list
	: statement_list statement                                                               (rule 21)
	| %empty                                                                                 (rule 22)
;

statement
	: assignment_statement                                                                   (rule 23)
	| if_statement                                                                           (rule 24)
	| do_while_statement                                                                     (rule 25)
	| while_statement                                                                        (rule 26)
	| compound_statement                                                                     (rule 27)
	| print_statement                                                                        (rule 28)
	| read_statement                                                                         (rule 29)
	| call_statement                                                                         (rule 30)
	| return_statement                                                                       (rule 31)
; 

call_statement
	: func_call ';'                                                                          (rule 32)
;

func_call
	: NAME '(' actual_arg_list ')'                                                           (rule 33)
;

actual_arg_list
	: non_empty_arg_list                                                                     (rule 34)
	| %empty                                                                                 (rule 35)
;

non_empty_arg_list
	: non_empty_arg_list ',' actual_arg                                                      (rule 36)
	| actual_arg                                                                             (rule 37)
;

actual_arg
	: expression                                                                             (rule 38)
;

return_statement
	: RETURN expression ';'                                                                  (rule 39)
;

optional_local_var_decl_stmt_list
	: %empty                                                                                 (rule 40)
	| var_decl_stmt_list                                                                     (rule 41)
;

var_decl_stmt_list
	: var_decl_stmt                                                                          (rule 42)
	| var_decl_stmt_list var_decl_stmt                                                       (rule 43)
;

var_decl_stmt
	: named_type var_decl_item_list ';'                                                      (rule 44)
;

var_decl_item_list
	: var_decl_item_list ',' var_decl_item                                                   (rule 45)
	| var_decl_item                                                                          (rule 46)
;

var_decl_item
	: NAME                                                                                   (rule 47)
	| NAME array_decl                                                                        (rule 48)
	| pointer_decl NAME                                                                      (rule 49)
;
pointer_decl
	: '*'                                                                                    (rule 50)
	| '*' pointer_decl                                                                       (rule 51)
;

array_decl
	:   '[' INTEGER_NUMBER  ']'                                                              (rule 52)
	|   '[' INTEGER_NUMBER  ']' array_decl                                                   (rule 53)
;

named_type
	: INTEGER                                                                                (rule 54)
	| FLOAT                                                                                  (rule 55)
	| VOID                                                                                   (rule 56)
	| STRING                                                                                 (rule 57)
	| BOOL                                                                                   (rule 58)
;

assignment_statement
	: variable_as_operand ASSIGN expression ';'                                              (rule 59)
	| variable_as_operand ASSIGN func_call ';'                                               (rule 60)
	| variable_as_operand ASSIGN ADDRESSOF variable_name ';'                                 (rule 61)
;

if_condition
	: '(' expression ')'                                                                     (rule 62)
;

if_statement
	: IF if_condition statement ELSE statement                                               (rule 63)
	| IF if_condition statement                                                              (rule 64)
;

do_while_statement
	: DO statement WHILE '(' expression ')' ';'                                              (rule 65)
;

while_statement
	: WHILE '(' expression ')' statement                                                     (rule 66)
;

compound_statement
	: '{' statement_list '}'                                                                 (rule 67)
; 

print_statement
	: WRITE expression ';'                                                                   (rule 68)

;

read_statement
	: READ variable_name ';'                                                                 (rule 69)

;

expression
	: expression '+' expression                                                              (rule 70)
	| expression '-' expression                                                              (rule 71)
	| expression '*' expression                                                              (rule 72)
	| expression '/' expression                                                              (rule 73)
	| '-' expression                                                                         (rule 74)
	| '(' expression ')'                                                                     (rule 75)
	| expression '?' expression ':' expression                                               (rule 76)
	| expression AND expression                                                              (rule 77)
	| expression OR expression                                                               (rule 78)
	| NOT expression                                                                         (rule 79)
	| rel_expression                                                                         (rule 80)
	| variable_as_operand                                                                    (rule 81)
	| constant_as_operand                                                                    (rule 82)
;

rel_expression
	: expression LT expression                                                               (rule 83)
	| expression LE expression                                                               (rule 84)
	| expression GT expression                                                               (rule 85)
	| expression GE expression                                                               (rule 86)
	| expression NE expression                                                               (rule 87)
	| expression EQ expression                                                               (rule 88)
;

variable_as_operand
	: variable_name                                                                          (rule 89)
	| array_access                                                                           (rule 90)
	| pointer_access                                                                         (rule 91)
;

variable_name
	: NAME                                                                                   (rule 92)
;

array_access
	: variable_name array_dimensions                                                         (rule 93)
;

pointer_access
	: '*' variable_name                                                                      (rule 94)
	| '*' pointer_access                                                                     (rule 95)
;

array_dimensions
	: '[' expression ']'                                                                     (rule 96)
	| array_dimensions '[' expression ']'                                                    (rule 97)
;

constant_as_operand
	: INTEGER_NUMBER                                                                         (rule 98)
	| DOUBLE_NUMBER                                                                          (rule 99)
	| STRING_CONSTANT                                                                        (rule 100)
;


SCLP Data Structures
The main data structures of sclp and the relationship between them is shown below. Note that the arrow in the picture below does not who inheritance but containment, e.g., program contains a global symbol table, multiple procedures, and each procedure contains local symbol table, a formal parameter list, an AST, a list of TAC, RTL, and ASM statements.






The main class hierarchies used for the intermediate representations in sclp are as shown below. The most interesting aspect of this translation is that
a single  AST may be translated into multiple TAC statements (e.g., and expression AST),
a single TAC statement may give be translated into multiple RTL statements (e.g., floating point comparison statements), and
a single RTL statement may be translated into multiple ASM statements (e.g., push, pop statements).

Note that in the pictures below, an arrow indicates inheritance. These pictures have been obtained from a documentation of the source code created using doxygen.

Abstract Syntax Tree. This class hierarchy has the following classes. There are two broad categories of classes Expression_Ast and Statement_Ast. Expression_Ast further derive classes for Unary_Expr_Ast, Binary_Expr_Ast, Ternary_Expr_Ast, and Base_Expr_Ast (with are expressions with arity 0).
AST class hierarchy

TAC. This IR has two abstract classes for statements (TAC_Stmt) and their operands (TAC_Opd) from which all other classes derive.
TAC Statement Class
              HierarchyTAC Opd Classes
RTL. Similar to TAC, here also we have classes for statements (RTL_Stmt) and their operands (RTL_Opd). Note that there are four different kinds of control flow statements.
RTL ClassesRTL Opd classes
ASM. Similar to TAC and RTL, here also we have classes for statements (ASM_Stmt) and their operands (ASM_Opd). Note that there are four different kinds of control flow statements.

ASM ClassesASM Opd Classes


