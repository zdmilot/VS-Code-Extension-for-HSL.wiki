# Operators

HSL has a full range of operators, including arithmetic, logical, bit-wise, and assignment operators.

| Symbol | Operator | Associativity |
| ||  &&  |  & | [logical OR](../Operators/Logical_OR.htm)  [logical AND](../Operators/Logical_AND.htm)  [bitwise OR](../Operators/Bitwise_OR.htm)  [bitwise AND](../Operators/Bitwise_AND.htm) | left  left  left  left |
| <  <  ==  !=  >=  > | [less than](../Operators/Comparison_operators.htm)  [less than or equal to](../Operators/Comparison_operators.htm)  [equal](../Operators/Comparison_operators.htm)  [not equal](../Operators/Comparison_operators.htm)  [greater than or equal to](../Operators/Comparison_operators.htm)  [greater than](../Operators/Comparison_operators.htm) | left  left  left  left  left  left |
| % | [remainder](../Operators/Remainder.htm) | left |
| +  - | [add](../Operators/Addition.htm)  [subtract](../Operators/Subtraction.htm) | left  left |
| \*  / | [multiply](../Operators/Multiplication.htm)  [divide](../Operators/Division.htm) | left  left |
| ! | [not](../Operators/Logical_not.htm) | right |
| ^ | [power](../Operators/Power.htm) | right |
| - | [unary minus operator](../Operators/Subtraction.htm) | right |
| ++  -- | [increment](../Operators/Increment_and_decrement.htm)  [decrement](../Operators/Increment_and_decrement.htm) | left  left |
| = | [assignment](../Operators/Assignment.htm) | right |

### Operator Precedence

Operators in HSL are evaluated in a particular order. This order is known as the operator precedence. Each box in the preceding table contains operators of the same priority, whereby an operator has always lower priority than the operators in the following section.

Use parentheses to alter the order of evaluation. The expression within parentheses is fully evaluated before its value is used in the remainder of the statement.

An operator with higher precedence is evaluated before one with lower precedence. For example:

z = 78 \* (96 + 3 + 45)

This expression contains five operators: =, \*, (), +, and +. According to precedence, they are evaluated in the following order: (), \*, +, +, =.

Evaluation of the expression within the parentheses is first: There are two addition operators, and they have the same precedence: 96 and 3 are added together and 45 is added to that total, resulting in a value of 144.

Multiplication is next: 78 and 144 are multiplied, resulting in a value of 11232.

Assignment is last: 11232 is assigned into z.