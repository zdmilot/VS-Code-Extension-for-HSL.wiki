# Translation units

A text accepted by the parser as unit is called translation unit. It consists of a sequence of declarations, which are either control directives, declarations or function definitions. The scope of declarations is the entire translation unit. The translation unit is the only level in which control directives and function definitions are defined.

```csharp
translation_unit :
    translation_unit control_line
    translation_unit declaration ';'
    translation_unit opt_decl_specifier type variable_list ';'
    translation_unit function_definition
```