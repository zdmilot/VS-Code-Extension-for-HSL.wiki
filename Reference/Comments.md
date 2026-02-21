# Comments

An HSL comment is written in one of the following ways:

The `/*` (slash, asterisk) characters, followed by any sequence of characters (including new lines), followed by the `*/` characters.

The `//` (two slashes) characters, followed by any sequence of characters. A new line not immediately preceded by a backslash terminates this form of comment. Therefore, it is commonly called a single-line comment.

The first form of comments cannot be nested. Comments can be inserted between any two symbols into the program. They do not influence the meaning of the program.

Examples:

valid:

```csharp
/* This is a comment */
/*
This is a
multiline comment
*/
// This is a comment too
```

invalid:

```csharp
/* This is a /* nested */ comment */
```