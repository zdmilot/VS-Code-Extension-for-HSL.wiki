# Expressions

The following table shows the priority and the associativity of the operators used in expressions. Each box contains operators of the same priority, whereby an operator has always lower priority than the operators in the following section.

| Symbol | Operator | Associativity |
| --- | --- | --- |
| ||  &&  |  & | [[logical OR|Operators/Logical Or]]  [[logical AND|Operators/Logical And]]  [[bitwise OR|Operators/Bitwise Or]]  [[bitwise AND|Operators/Bitwise And]] | left  left  left  left |
| <  <=  ==  !=  >=  > | [[less than|Operators/Comparison Operators]]  [[less than or equal to|Operators/Comparison Operators]]  [[equal|Operators/Comparison Operators]]  [[not equal|Operators/Comparison Operators]]  [[greater than or equal to|Operators/Comparison Operators]]  [[greater than|Operators/Comparison Operators]] | left  left  left  left  left  left |
| % | [[remainder|Operators/Remainder]] | left |
| +  - | [[add|Operators/Addition]]  [[subtract|Operators/Subtraction]] | left  left |
| \*  / | [[multiply|Operators/Multiplication]]  [[divide|Operators/Division]] | left  left |
| ! | [[not|Operators/Logical Not]] | right |
| ^ | [[power|Operators/Power]] | right |
| - | [[unary minus operator|Operators/Subtraction]] | right |
| ++  -- | [[increment|Operators/Increment And Decrement]]  [[decrement|Operators/Increment And Decrement]] | left  left |

### Primary expressions

The following primary expressions are supported: [[names|Reference/Names]], [[constants|Reference/Constants]] and expressions in parentheses. The `__filename__` keyword expands to the name of the current source file (without extension).

```csharp
expression :
    id
    constant
    __filename__
    '(' expression ')'
```

Examples:

```csharp
var1
1999
(v1 + v2)
```

### Postfix Expressions

The following postfix expressions are supported: vector references, structure references and function calls.

```csharp
expression :
    dmemid
    function_reference
```

Vector and structure references:

An indexed vector reference is an expression followed by an expression in square brackets. The first expression must be a vector and the second expression must have an integer type. A vector reference is an l-value. A structure reference is an expression followed by a point and a name. The first expression must be a structure and the name must designate a component in the structure. The value is the named part of the structure, its type is the type of this part and it is an l-value.

```csharp
dmemid :
    id '[' expression ']'
    id '.' id
    id '.' id '[' expression ']'
```

Examples:

```csharp
arr[v1]
point.x
```

### Function Calls

A function call is a function name followed by a list of assignment expressions that are separated by commas and enclosed in parentheses. If the function refers to an [[element function|Reference/Element Functions]] of an object, then the function name consists of the name of the object followed by a point and a function name. In this case, the function name must be the name of an element function of the object-type. A function can be called only if a declaration is accessible within the scope of the function call. The list of assignment expressions within the parentheses can be empty. The values of the expressions are the function arguments. Before calling a function, a copy of each argument is established. Basically two kinds of argument passing are distinguished, by value and by reference. If arguments are passed by value, only copies of the argument values are transferred. A function can modify the values of the copies of their arguments, but these modifications cannot reach the values of the arguments. If arguments are passed by reference, references to the argument values are transferred. In this case, a function can reach and modify the values of their arguments.

Functions can't be called recursively (directly or indirectly). Nested calls of different functions are allowed. A function call is not an l-value.

| Overview of passing formal parameters |

| Type   ``` (type) ``` | By value | By reference |
| --- | --- | --- |
| ``` variable ``` | yes | yes |
| ``` sequence ``` | yes | yes |
| ``` string ``` | yes | yes |
| ``` device ``` | NA | always |
| ``` resource ``` | NA | always |
| ``` dialog ``` | NA | always |
| ``` object ``` | NA | always |
| ``` timer ``` | NA | always |
| ``` event ``` | NA | always |
| ``` file ``` | NA | always |
| ``` type id[] ``` | NA | always |

```csharp
function_reference :
    funcid '(' bindings ')'
    protoid '(' bindings ')'
    typeid '.' funcid '(' bindings ')'
    arrayid'['expression']''.'funcid'('bindings')'

bindings:
    binding_list

binding_list :
    binding_list ',' simple_statement
    simple_statement

simple_statement :
    assignment_expression
    sequence_expression
    string_expression
    device_expression
    resource_expression
    dialog_expression
    object_expression
    array_expression
    timer_expression
    event_expression
    file_expression
    expression
```

Examples:

```csharp
f(1)
f(g(v1))
ML_STAR.GetSequence("Samples")
timers[index].SetTimer(timeout)
```

### Unary Expressions

The following unary operators are supported: the unary minus, the logical not operator, the increment and the decrement operator. Expressions with unary operators are summarized from right to left.

```csharp
expression :
    '-' expression
    '!' expression
    id '++'
    id '--'
    '++' id
    '--' id
```

Unary minus operator:

The operand of the - operator must be of integer or floating point type. The result is the negative value of the value of the argument.

Example:

```csharp
-1
```

Logical not operator:

The operand of the ! operator must be of integer or Boolean type. The value of the result is 1, if the value of the operand is 0 and 0 otherwise.

Example:

```csharp
!v1
!f.Eof()
```

Increment and decrement operator:

The operand of the ++ and -- operator must be of the integer type. The operand is incremented with ++ by 1 and decremented with -- by 1. The value of an expression containing one of these operators is the value before the increment/decrement if the operand precedes the operator (postfix expression) and the value after the increment/decrement if the operand succeeds the operator (prefix expression). The result is not an l-value.

Example:

```csharp
variable j, k;
k = 2;
j = k++;   /* j is assigned the value 2, as the increment occurs after the expression is evaluated. */
k = "A";
j = k++;   /* error: bad l-value */
```

### Multiplicative Operators

The following multiplicative operators are supported: \*, /, ^ and %. Expressions with multiplicative operators are summarized from left to the right.

```csharp
expression :
    expression '*' expression
    expression '/' expression
    expression '^' expression
    expression '%' expression
```

The operands of \*, /, ^ and % must be of integer or floating point types. The binary operator \* defines the multiplication and returns as result the product of its operands. The operator / defines the division and returns accordingly as result the quotients of its operands. The operator ^ defines the power. The operator % returns the remainder after division of the first operand by the second. If the second operand is 0, then the result is undefined.

Examples:

```csharp
v1 * v1
v1 / 2
v1 ^ 2
v1 ^ -1
-5.5 % 2.5
```

### Additive Operators

The following additive operators are supported: + and -. Expressions with additive operators are summarized from left to right.

```csharp
expression :
    expression '+' expression
    expression '-' expression
```

The operands of + must either both be of integer or floating point types, or must both be strings. The operands of - must be of integer or floating point types. The binary operator + defines the addition and returns as result the sum of its operands. The binary operator - defines the subtraction and returns as result the difference of its operands.

Example:

```csharp
v1 + v2
v1 - f(v1)
"A" + "B"
```

### Comparison Operators

The following comparison operators are supported: < (less), > (greater), <= (less equal) and >= (greater equal). Expressions with comparison operators are summarized from left to right.

```csharp
expression :
    expression '<' expression
    expression '>' expression
    expression '<=' expression
    expression '>=' expression
```

The operands of the comparison operators must either both be of integer or floating point types, or must both be strings. All comparison operators return 0, if the indicated relation is false, and 1, if the relation is true.

Example:

```csharp
v1 < v2
v1 > f(v1)
0 <= v1
v2 >= v1
"A" < "B"
```

### Equivalence Operators

The following equivalence operators are supported: == (equal) and ! = (not equal). Expressions with equivalence operators are summarized from left to right.

```csharp
expression :
    expression '==' expression
    expression '!=' expression
```

The operands of the equivalence operators must either both be of integer or floating point types, or must both be strings. Both equivalence operators return 0, if the indicated relation is false, and 1, if the relation is true.

Example:

```csharp
v1 == v2
v1 != v2
"A" == "B"
```

### Bitwise AND

```csharp
expression :
    expression '&' expression
```

The result is the bit-wise AND combination of each position of the bits of both operands. The operator may only be applied to integer types.

Example:

```csharp
v1 & v2
```

### Bitwise OR

```csharp
expression :
    expression '|' expression
```

The result is the bit-wise OR combination of each position of the bits of both operands. The operator may only be applied to integer types.

Example:

```csharp
v1 | v2
```

### Logical AND

The operator && is summarized from left to right (guaranteed).

```csharp
expression :
    expression '&&' expression
```

Both operands must be of integer or floating point types. The result is 1 if both operands are not equal to 0; otherwise 0. The first operand is calculated with all side effects, if it is 0, then the value of the expression is 0. Otherwise, the right operand is calculated, if it is 0, then the value of the expression is 0 and otherwise 1.

Example:

```csharp
(0 < v1) && (v1 < MAX)
```

### Logical OR

The operator || is summarized from left to right (guaranteed).

```csharp
expression :
    expression '||' expression
```

Both operands
must be of integer or floating point types. The result is 1 if at least
one of the operands is not equal to 0; otherwise 0. The first operand
is calculated with all side effects if it is not equal to 0, then the
value of the expression is 1. Otherwise, the right operand is calculated
if it is not equal to 0, and the value of the expression is 1; otherwise 0.

Example:

```csharp
(v1 <= 0) || (MAX <= v1)
```