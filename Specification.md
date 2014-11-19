# Specification
This is the official specification for EppaBasic, though it may still be incomplete.

# Syntax
Every keyword and identifier is case-insensitive.

## Identifier
Identifier is any non-keyword sequence of characters begining with an underscore or a letter followed by any sequence (including empty) of underscores, letters and digits. Letters and digits are defined as in unicode.

Example regex:
```
[_\\p{L}][_\\p{L}\\p{N}]*
```

## Program
A valid program is any sequence of base level statements separated by line breaks.

## Block
A block is any valid sequence of statements separated by line breaks.

## Statement
### Variable definition
A variable definition consists of keyword ```Dim``` followed by an identifier which specifies the variable name. The identifier must either be followed by keyword ```As``` and a type or ```=```-sign followed by an expression whose type is also the type of the variable. If the type is explictly defined the statement can conditionally specify initial value for the variable using ```=```-sign followed by expression whose type must be castable to the type of the variable.
```
Dim (identifier) As (type)
Dim (identifier) As (type) = (expression)
Dim (identifier) = (expression)
```

### Variable assignment
A variable assignment consists of an identifier (a variable name defined earlier in the scope) followed by ```=```-sign and expression. The expression must be castable to the type of the variable.
```
(identifier) = (expression)
```

### For
A for statement is a loop which runs the block it defines with different index values. A for statement consists of ```For``` followed by an identifier -- the index name. Then follows ```=```-sign followed by two expressions evaluating to a number separated by ```To```. Optionally the latter can be followed by ```Step``` followed by an expression. On the next line a block follows ending with ```Next``` followed by the index name identifier.

The index name is immutable. If no step is specified it is assumed to be 1. The loop must run ```⌊(end-start+1)/step⌋``` times before stopping, unless explicitly breaked.

Notice that negative steps should also work.

```
For <identifier> = <expression> To <expression> [Step <expression>]
    <block>
Next <identifier>
```
### If
If statement is an conditional statement. It is defined by token ```If``` followed by an expression evaluating boolean followed by ```Then```. If the true branch is only one statement long, it can be defined on the same line after ```Then```. If the true branch is a block, it must begin on the next line. If the conditional statement contains 

### Do-Loop
### Return?
### Comment

## Base-level statement
A base level statement can be any statement defined above. A base-level statement can also be:
### Function definition
### Sub-program definition

### Structure definition???

## Expression
## Type

# Types
## Base types
## Casting rules

# Operators
List of them and the evaluation order...