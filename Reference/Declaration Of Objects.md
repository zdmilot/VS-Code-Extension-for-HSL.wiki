# Declaration of Objects

An object declaration introduces a new object and links this with a unique name and a fixed data type. Objects whose names are in the same declaration list have the same data type. The data type determines both the range of the values of the object, as well as the operators and [[element functions|Reference/Element Functions]] applicable to it.

### Initializers

Initializers can specify the initial value for objects. The part of the declarator that specifies this initial value is called the initializer The initializer can contain only expressions. Only objects of the type `variable`, `sequence`, `string`, `device`, `resource`, `dialog`, `object`, `timer`, `event` and `file` can be initialized with the function-style syntax.

| Type | Description of Initializer |
| --- | --- |
| ``` variable ``` | One [[expression|Reference/Grammar#expression]] that results in an integer, float or string value after evaluation is accepted as initializer. Initializes the variable object with the value provided. |
| ``` sequence ``` | No initializer is accepted. |
| ``` string ``` | One [[expression|Reference/Grammar#expression]] that results in a string value after evaluation is accepted as initializer. Initializes the string object with the value provided. |
| ``` device ``` | There are three different forms of a device statement:   1. Device statement without initializer   If no initializer is specified at all, the device object is initialized with the deck template file of the instrument that is registered in the registry under the same name as the device object. No connection to the physical instrument is established.  Example   ``` device ML_STAR; ```  2. Device statement with one initializer   One [[expression|Reference/Grammar#expression]] that results in a string value is accepted as initializer.   * If the string value is the name of an old style deck layout file (.lay or .tpl) containing a single deck layout, the device object is initialized with the value entered as its deck layout.   Note!  This form of the device statement is obsolete and is only supported due to compatibility reasons. Therefore do not use this form of the device statement in new methods!  Example   ``` device ML_STAR("OldStyleLayout.lay"); ```  * If the string value is a key to an instrument registered in the registry, the device object is initialized without a deck layout.   Example   ``` device decklessInstrument("A_DECKLESS_INSTR"); ```  3. Device statement with three initializer   The following three [[expressions|Reference/Grammar#expression]] are accepted as initializer:   * The first initializer is the name of a new style system deck layout file (.lay) that contains one or more different single deck layouts (string). * The second parameter is the name of a particular deck layout of the system deck (string). * The third parameter is reserved for future use (bool). It should be set to `hslTrue`.   The device object is initialized with the layout defined by the system deck layout file and the particular deck layout name as its deck layout.  Note!  Use always this new form of the device statement in new methods!  Example   ``` device ML_STAR("SystemLayout.lay", "ML_STAR", hslTrue); device ML_STAR_Ref("", "", hslTrue); //... ML_STAR_Ref = ML_STAR; // ML_STAR_Ref is a reference to ML_STAR ```     The deck layout file is searched in the following directories in the following sequence:   1. In the same directory of the file that contains the declaration of the `device` object, and then in the directories of whatever files that include that file. 2. In the directory that is listed under the registry key Methods. 3. In the directory that is listed under the registry key Library. 4. In the directories that are listed in the PATH environment variable. |
| ``` resource ``` | Go to [[Resource Relevant Data|Scheduler/Resource Relevant Data]] for more information. |
| ``` dialog ``` | One [[expression|Reference/Grammar#expression]] that results in a string value after evaluation is accepted as initializer. Initializes the dialog object with the value entered as its title. |
| ``` object ``` | No initializer is accepted. |
| ``` timer ``` | Two optional initializers are accepted:     | Initializer | Description | | name | Timer name (string, optional; can be empty). | | viewName | Timer view name used in timer display (string, optional; can be empty). | |
| ``` event ``` | One [[expression|Reference/Grammar#expression]] that results in a string value after evaluation is accepted as initializer. Initializes the event object with the value entered as its name ( named event). |
| ``` file ``` | One [[expression|Reference/Grammar#expression]] that results in a string value after evaluation is accepted as initializer. Initializes the file object with the value entered as connection string to its data source.    The connection string indicates the information used to establish a connection to a data source. As default provider to the data source HSL uses the OLE DB Provider for Microsoft Jet. The OLE DB Provider for Microsoft Jet allows HSL to access Microsoft Jet databases.  The default connection string used by HSL for this provider has the form:    "Provider=Microsoft.Jet.OLEDB.4.0;Data Source=databaseName;  properties;"    where    `databaseName` `=` the path to the file data source supplied in the file.Open function, and`properties` =  `Extended Properties=Excel 8.0` for Microsoft Excel files (.xls),  `Extended Properties=Text` for Text files (.txt,.csv,.tab,.asc), and  empty for Microsoft Jet databases (.mdb). |
| ``` type id[] ``` | One [[expression|Reference/Grammar#expression]] that results in an integer value after evaluation is accepted as initializer for dynamic arrays. Initializes the array object with the specified value as its size. |

### Declarators

The `static` declarator controls the export of named objects and functions from the analysis of HSL source files. When declaring an object or function at global scope, the `static` keyword specifies that its name is not exported by the Analyzer.

The `private` declarator controls the export of named objects and functions from the analysis of HSL source files. When declaring an object or function at global scope, the `private` keyword specifies that its name is not exported by the Analyzer if the declaration is not located in the HSL source file supplied to the Analyzer.

The `const` keyword can be used to specify that an object or variable can't be modified.

Use the `global` keyword if a named object should be shared with the entire system, particularly to share a named object among processes in a method or among [[Tasks|Scheduler/Definition And Acronyms#Task]] in a [[Workflow|Scheduler/Definition And Acronyms#Workflow]]. The `global` keyword declares a named object outside of any namespace. If a named global object is declared repeatedly, for example a device as the Microlab Star, all declarations are used as aliases for one and the same instance of the object.

```csharp
translation_unit :
    translation_unit declaration ';'
    translation_unit opt_decl_specifier type variable_list ';'

locals :
    locals type variable_list ';'
    locals declaration ';'
    locals control_line
    type variable_list ';'
    declaration ';'

declaration:
    structure
    array
    function_declaration

variable_list :
    variable_list ',' typeid opt_initializer
    typeid opt_initializer

opt_decl_specifier :
    opt_decl_specifier decl_specifier

decl_specifier :
    synchronized
    private
    static
    global
    const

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

opt_initializer :
    '(' initializer_list ')'

initializer_list :
    initializer_list ',' expression
    expression
```

### Declaration of Structure Objects

A structure defines an object that consists of a sequence of named components with different types. The named components have the structure as scope. They can be addressed by means of structure references.

```csharp
structure:
    struct id '{' tag_declaration_list ';' '}'
    struct '{' tag_declaration_list ';' '}' id
    struct id '{' tag_declaration_list ';' '}' id

tag_declaration_list :
    tag_declaration_list ';' tag_declaration
    tag_declaration

tag_declaration :
    vardec
    vardec '[' number ']'

vardec :
    storage id

storage :
    char
    short
    long
    float
```

### Declaration of Vector Objects

A vector defines an object that consists of a fixed number of items of the same type. The items of the vector are designated by indices, whose values must be of the integer type. They can be addressed via vector references.

```csharp
array :
    vardec '[' expression ']'

vardec :
    storage id

storage :
    char
    short
    long
    float
```

### Declaration of Functions

The declaration of a function has the form

```csharp
function_declaration :
    opt_decl_specifier function id '(' opt_formals ')' opt_return_type
    opt_decl_specifier function protoid '(' opt_formals ')' opt_return_type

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

and introduces the new function name into the global scope.