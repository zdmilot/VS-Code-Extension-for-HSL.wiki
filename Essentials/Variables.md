# Variables

Variables are used to store values. They are a way to retrieve and manipulate values using names. When used effectively they can help understanding what a program does.

### Declaring Variables

Variables must be declared before using them. To do this, use the `variable`, `sequence`, `string`, `device`, `dialog`, `object`, `timer`, `event`, or `file` keywords. Variables can be global or local to a block. Local variables are those that are only within the block.

The following code examples are of variable declaration:

```csharp
variable count, less, factor;
string barcode;
barcode = "12345";  // The value stored in barcode is string type. The sentence in quotes,
// the value assigned to barcode, is a string literal
count = 5;          // The value stored in count is numeric type
less = count < 10;  // The value stored in less is Boolean type
factor = 2.71;      // The value stored in factor is numeric type
```
### Variable Scope

HSL has two main scopes: global and local. If a variable is declared outside of any function definition, it is a global variable, and its value is accessible and modifiable throughout the program. If a variable is declared inside of a function definition, it is a local variable. It is created and destroyed every time the function is executed; it cannot be accessed by anything outside the function.

A local variable can have the same name as a global variable, but it is entirely distinct and separate. Consequently, changing the value of one variable has no effect on the other. Inside the function in which the local variable is declared, only the local version has meaning.

### Naming Variables

HSL is a case-sensitive language, so naming a variable Counter is different from naming it counter. In addition, variable names are restricted to a length of 255 characters (including any [namespace](https://example.com) qualifiers) and must follow these rules:

The first character must be a letter (either uppercase or lowercase) or an underscore (\_).

Subsequent characters can be letters, numbers, underscores.

The variable name can't be a [[keyword|Essentials/Keywords]].

Some examples of valid variable names:

```csharp
_count
Part9
Number_Of_Items
```

Some invalid variable names:

```csharp
96_nunc_flat      // Starts with a number
S&W               // Ampersand & is not a valid character for variable names
```

If a variable is declared without assigning any value to it, the variable will exist, however, its value is undefined.

```csharp
variable index;
index = index + 1; // The value in index is undefined
```

It is not possible to use a variable that has never been declared; if tried to use such a variable, an error is generated at parse time.

```csharp
count = 1;        // The variable count has not been declared
```

Conversion

Since HSL is a loosely-typed language, objects of the type `variable` have no fixed type. Instead, they have a type equivalent to the type of the value they contain. It is possible to convert a variable into a different type; for this, explicit conversion functions, IStr(), FStr(),IVal() and FVal() are provided.

```csharp
variable start, end;
string text;
start = 1;
end = 10;
text = "Count from ";
text = text + IStr(start);
text = text + " to ";
text = text + IStr(end);
```

After this code is executed, the text variable contains "Count from 1 to 10". The number data have been converted into string form.