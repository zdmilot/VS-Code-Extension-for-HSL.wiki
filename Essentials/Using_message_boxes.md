# Using Message Boxes

### Message Box

The message box function has two required arguments: the text string to display to the user and the title of the message box. By default, the message box displays an OK button, and it is modal. Select OK to close the box and continue.

An optional third parameter enables the specification of any combination of predefined icons and buttons (go to [MessageBox](../Reference/Library_functions.htm#MessageBox) for more information).

```csharp
variable type, answer;
string message, title;

message = "Abort the method ?";
title = "Method : CreateElisa.hsl";
type = hslYesNo | hslExclamation;

answer = MessageBox(message, title, type);
if (hslYes == answer)
    abort;
```

### Input Box

The input box provides a text field to enter an answer in response to the prompt. The input box displays an OK button, and it is modal. Enter a value and select OK to close the box and continue

```csharp
string user;
user = InputBox("Enter your name here:", "Input Box", "s");
```