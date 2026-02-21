# Definition of Functions

A function definition consists of a function header and a block, the function body. The header specifies the function name and the formal parameters. The function body contains declarations and statements. All objects defined within the function body exist locally to the function. The values of local objects are undefined at the entry to the function. Function definitions cannot be nested. In a function also the global objects are well-known and accessible beside the formal parameters and the local objects.

### Declarators

The `static` declarator controls the export of named objects and functions from the analysis of HSL source files. When declaring an object or function at global scope, the `static` keyword specifies that its name is not exported by the Analyzer.

The `private` declarator controls the export of named objects and functions from the analysis of HSL source files. When declaring an object or function at global scope, the `private` keyword specifies that its name is not exported by the Analyzer if the declaration is not located in the HSL source file supplied to the Analyzer.

The `const` keyword can be used to specify that an object or variable can't be modified.

Use the `global` keyword if a named object should be shared with the entire system, particularly to share a named object among processes in a method or among [[Tasks|Scheduler/Definition And Acronyms#Task]] in a [[Workflow|Scheduler/Definition And Acronyms#Workflow]]. The `global` keyword declares a named object outside of any namespace. If a named global object is declared repeatedly, for example a device as the Microlab Star, all declarations are used as aliases for one and the same instance of the object.

```csharp
function_definition :
    opt_decl_specifier function id '(' opt_formals ')' opt_return_type
    block
    opt_decl_specifier function protoid '(' opt_formals ')' opt_return_type
    block
    opt_decl_specifier method id '(' opt_formals ')' opt_return_type
    block

opt_decl_specifier :
    opt_decl_specifier decl_specifier

decl_specifier :
    synchronized
    private
    static
    global
    const

opt_return_type :
    type
    type '[' ']'
    void

type :
    variable
    sequence
    string
    device
    resource
    dialog
    object
    timer
    event
    file
```

### Formal Parameters

Formal parameters are names. They designate actual parameters that are not specified until the function call. The binding between formal and actual parameters is done at the call of the function. Value parameters and reference parameters are supported. Formal parameters are locally defined to the function, i.e. its scope is limited to the function body.

```csharp
opt_formals :
    formal_list

formal_list :
    formal_list ',' opt_formal_type '&' typeid
    formal_list ',' opt_formal_type typeid
    opt_formal_type '&' typeid
    opt_formal_type typeid

opt_formal_type :
    type
```