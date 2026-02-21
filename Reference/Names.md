# Names

Names consist of a sequence of letters and digits. The first character must be a letter. The character \_ is considered as a letter. Lower and upper case letters are distinguished. Names cannot be longer than 255 characters (including any [[namespace|Reference/Scope#Namespaces]] qualifiers).

### Examples

valid:

```csharp
var_1
tempVar
```

invalid:

```csharp
variable // error: Keyword
1var // error: First character not a letter
```