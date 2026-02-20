# Operators

HSL has a full range of operators, including arithmetic, logical, bit-wise, and assignment operators.

| Symbol | Operator | Associativity |
| ||  &&  |  & | [logical OR](https://example.com)  [logical AND](https://example.com)  [bitwise OR](https://example.com)  [bitwise AND](https://example.com) | left  left  left  left |
| <  <  ==  !=  >=  > | [less than](https://example.com)  [less than or equal to](https://example.com)  [equal](https://example.com)  [not equal](https://example.com)  [greater than or equal to](https://example.com)  [greater than](https://example.com) | left  left  left  left  left  left |
| % | [remainder](https://example.com) | left |
| +  - | [add](https://example.com)  [subtract](https://example.com) | left  left |
| \*  / | [multiply](https://example.com)  [divide](https://example.com) | left  left |
| ! | [not](https://example.com) | right |
| ^ | [power](https://example.com) | right |
| - | [unary minus operator](https://example.com) | right |
| ++  -- | [increment](https://example.com)  [decrement](https://example.com) | left  left |
| = | [assignment](https://example.com) | right |

### Operator Precedence

Operators in HSL are evaluated in a particular order. This order is known as the operator precedence. Each box in the preceding table contains operators of the same priority, whereby an operator has always lower priority than the operators in the following section.

Use parentheses to alter the order of evaluation. The expression within parentheses is fully evaluated before its value is used in the remainder of the statement.

An operator with higher precedence is evaluated before one with lower precedence. For example:

z = 78 \* (96 + 3 + 45)

This expression contains five operators: =, \*, (), +, and +. According to precedence, they are evaluated in the following order: (), \*, +, +, =.

Evaluation of the expression within the parentheses is first: There are two addition operators, and they have the same precedence: 96 and 3 are added together and 45 is added to that total, resulting in a value of 144.

Multiplication is next: 78 and 144 are multiplied, resulting in a value of 11232.

Assignment is last: 11232 is assigned into z.