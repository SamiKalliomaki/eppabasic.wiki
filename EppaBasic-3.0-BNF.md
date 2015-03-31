```
Constant                 ::= 'number' | 'string'

VariableReferenceContinuation ::= empty
                               |  '[' Expression ']' VariableReferenceContinuation

VariableReference        ::= 'identifier' VariableReferenceContinuation

ParameterListContinuation ::= empty
                           |  ',' Expression ParameterListContinuation

ParameterList            ::= empty
                          |  Expression ParameterListContinuation

FunctionCall             ::= VariableReference '(' ParameterList ')'

Expression7              ::= '(' Expression ')'
                          |  'not' Expression7
                          |  '-' Expression7
                          |  Constant
                          |  FunctionCall
                          |  'identifier'

Expression6              ::= Expression7
                          |  Expression6 '^' Expression7

Expression5              ::= Expression5 '*' Expression6
                          |  Expression5 '/' Expression6
                          |  Expression5 '\' Expression6
                          |  Expression5 'mod' Expression6
                          |  Expression6

Expression4              ::= Expression4 '+' Expression5
                          |  Expression4 '-' Expression5
                          |  Expression5

Expression3              ::= Expression3 '&' Expression4
                          |  Expression4

Expression2              ::= Expression2 '=' Expression3
                          |  Expression2 '<>' Expression3
                          |  Expression2 '<' Expression3
                          |  Expression2 '<=' Expression3
                          |  Expression2 '>' Expression3
                          |  Expression2 '>=' Expression3
                          |  Expression3

Expression1              ::= Expression1 'or' Expression2
                          |  Expression1 'and' Expression2
                          |  Expression1 'xor' Expression2
                          |  Expression2

Expression               ::= Expression1

TypeListContinuation     ::= empty
                          |  ',' Type TypeListContinuation

TypeList                 ::= empty
                          |  Type TypeListContinuation

Type                     ::= 'identifier'
                          |  Type '[' Expression ']'
                          |  Type '(' TypeList ')'
                          |  '(' TypeList ')'

TypeSpecifier            ::= 'as' Type

Initializer              ::= '=' Expression

OptionalInitializer      ::= empty
                          |  Initializer

VariableDefinitionEnding ::= TypeSpecifier OptionalInitializer
                         ::= Initializer

VariableDefinition       ::= 'dim' 'identifier' VariableDefinitionEnding

VariableAssignment       ::= VariableReference '=' Expression

BaseFunctionCall         ::= VariableReference ParameterList

ReturnStatement          ::= 'return' Expression

Statement                ::= VariableDefinition
                          |  VariableAssignment
                          |  BaseFunctionCall
                          |  FunctionCall
                          |  ReturnStatement

ForStep                  ::= 'step' Expression
                          |  empty

ForHeader                ::= 'for' 'identifier' '=' Expression 'to' Expression ForStep

ForFooter                ::= 'next' 'identifier'

ForBlock                 ::= ForHeader 'eol' Block 'eol' ForFooter

DoBlock                  ::= 'do' 'eol' Block 'eol' 'loop'
                          |  'do' 'while' Expression 'eol' Block 'eol' 'loop'
                          |  'do' 'until' Expression 'eol' Block 'eol' 'loop'
                          |  'do' 'eol' Block 'eol' 'loop' 'while' Expression
                          |  'do' 'eol' Block 'eol' 'loop' 'until' Expression

ElsePart                 ::= 'else' Statement
                          |  empty

ElseIfBlock              ::= 'elseif' Expression 'then' 'eol' Block 'eol' ElseIfStatement
                          |  empty

ElseBlock                ::= 'else' 'eol' Block
                          |  empty

IfBlock                  ::= 'if' Expression 'then' Statement ElsePart
                          |  'if' Expression 'then' 'eol' Block 'eol' ElseIfBlock 'eol' ElseBlock 'endif'

BlockStatement           ::= Statement
                          |  DoBlock
                          |  ForBlock
                          |  IfBlock
                          |  DoBlock

Block                    ::= BlockStatement*

ParameterDefinitionList  ::= 'identifier' TypeSpecifier (',' 'identifier' TypeSpecifier)*
                          |  empty

FunctionDefinition       ::= 'function' 'identifier' '(' ParameterDefinitionList ')' TypeSpecifier 'eol' Block 'eol' 'endfunction'

SubDefinition            ::= 'sub' 'identifier' '(' ParameterDefinitionList ')' 'eol' Block 'eol' 'endsub'

BaseLevelStatement       ::= BlockStament
                          |  FunctionDefinition
                          |  SubDefinition

BaseLevelBlock           ::= BaseLevelStatement*