# Grammar

### Keywords

| General keywords |

| [`abort`](Statements.htm#Abort statement) | ``` goto ``` | ``` resume ``` |
| --- | --- | --- |
| [`break`](Statements.htm#Break statement) | ``` if ``` | ``` sequence ``` |
| ``` char ``` | ``` ifdef ``` | ``` short ``` |
| ``` const ``` | ``` ifndef ``` | ``` static ``` |
| ``` device ``` | ``` include ``` | ``` struct ``` |
| ``` debug ``` | ``` lock ``` | ``` string ``` |
| ``` define ``` | ``` long ``` | ``` synchronized ``` |
| ``` dialog ``` | ``` loop ``` | ``` timer ``` |
| ``` echo ``` | ``` method ``` | ``` unlock ``` |
| ``` else ``` | ``` namespace ``` | ``` variable ``` |
| ``` endif ``` | ``` next ``` | ``` void ``` |
| ``` error ``` | ``` object ``` | ``` while ``` |
| ``` event ``` | ``` once ``` | ``` __filename__ ``` |
| ``` file ``` | ``` onerror ``` |  |
| ``` float ``` | ``` pause ``` |  |
| ``` for ``` | ``` pragma ``` |  |
| ``` function ``` | ``` private ``` |  |
| ``` global ``` | ``` return ``` |  |

| Scheduling keywords |
| --- |
| ``` activity ``` |
| ``` executoronly ``` |
| ``` actionblock ``` |
| ``` oncancelaction ``` |
| ``` oncanceltask ``` |
| ``` resource ``` |
| ``` reschedule ``` |
| ``` schedule ``` |
| ``` scheduleronly ``` |
| ``` schedulerprompt ``` |
| ``` workflow ``` |

### Productions

```csharp
translation_unit :
    translation_unit control_line
    translation_unit declaration ';'
    translation_unit opt_decl_specifier type variable_list ';'
    translation_unit function_definition
    translation_unit namespace_definition

control_line :
    debug '=' number ';'
    echo '=' number ';'
    '#' include cstring
    '#' include __filename__ cstring
    '#' define id constant
    '#' ifdef id
    '#' ifndef id
    '#' endif
    '#' pragma once
    '#' pragma global
```

```csharp
declaration:
    structure
    array
    function_declaration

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

variable_list :
    variable_list ',' typeid opt_initializer
    typeid opt_initializer

opt_initializer :
    '(' initializer_list ')'

initializer_list :
    initializer_list ',' expression
    expression

function_definition :
    opt_decl_specifier function id '(' opt_formals ')' opt_return_type
    block
    opt_decl_specifier function protoid '(' opt_formals ')' opt_return_type
    block
    opt_decl_specifier method id '(' opt_formals ')' opt_return_type
    block

namespace_definition :
    namespace_id '{' translation_unit '}'

structure:
    struct id '{' tag_declaration_list ';' '}'
    struct '{' tag_declaration_list ';' '}' id
    struct id '{' tag_declaration_list ';' '}' id

array :
    vardec '[' expression ']'

function_declaration :
    opt_decl_specifier function id '(' opt_formals ')'
    opt_decl_specifier function protoid '(' opt_formals ')'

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

opt_formals :
    formal_list

formal_list :
    formal_list ',' opt_formal_type '&' typeid
    formal_list ',' opt_formal_type typeid
    opt_formal_type '&' typeid
    opt_formal_type typeid

opt_formal_type :
    type

opt_return_type :
    type
    type '[' ']'
    void

block :
    '{' opt_control_line opt_locals opt_statement_list '}'

opt_control_line :
    opt_control_line control_line

opt_locals :
    locals

opt_statement_list :
    statements

locals :
    locals type variable_list ';'
    locals declaration ';'
    locals control_line
    type variable_list ';'
    declaration ';'

statements :
    statements statement
    statements control_line
    statement

statement :
    simple_statement ';'
    compound_statement
    flow_control_statement ';'
    control_statement ';'
    error_handler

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

compound_statement:
    if_statement
    iteration_statement
    block

flow_control_statement :
    break
    return
    return '(' simple_statement ')'
    abort
    pause
    onerror goto id
    onerror goto '0'
    onerror resume next
    resume next
    lock
    unlock

control_statement :
    '<<' cstring
    '<<' stringid

error_handler :
    id ':' block

assignment_expression :
    id '=' simple_statement
    dmemid '=' simple_statement

sequence_expression :
    sequenceid '=' sequence_expression
    sequenceid '=' function_reference
    sequenceid '++'
    sequenceid '--'
    sequenceid

string_expression :
    stringid '=' string_expression
    stringid '=' function_reference '+' string_expression
    stringid '=' cstring '+' string_expression
    stringid '=' id '+' string_expression
    stringid '=' function_reference
    stringid '=' cstring
    stringid '=' id
    stringid '+' string_expression
    stringid '+' function_reference
    stringid '+' cstring
    stringid '+' id
    stringid

device_expression :
    deviceid '=' device_expression
    deviceid '=' function_reference
    deviceid

resource_expression :
resourceid

dialog_expression :
    dialogid

object_expression :
    objectid '=' object_expression
    objectid '=' function_reference
    objectid
    objectid '.' id '=' expression
    objectid '.' id '=' object_expression

array_expression :
    arrayid '=' arrayid
    arrayid '=' function_reference
    arrayid '[' expression ']' '=' simple_statement
    arrayid '[' expression ']'
    arrayid

timer_expression :
    timerid '=' timer_expression
    timerid

event_expression :
    eventid '=' event_expression
    eventid

file_expression :
    fileid

expression :
    expression '+' expression
    expression '-' expression
    expression '*' expression
    expression '/' expression
    expression '^' expression
    expression '%' expression
    expression '<' expression
    expression '<=' expression
    expression '==' expression
    expression '!=' expression
    expression '>=' expression
    expression '>' expression
    expression '||' expression
    expression '&&' expression
    expression '|' expression
    expression '&' expression
    '-' expression
    '!' expression
    '(' expression ')'
    id
    id '++'
    id '--'
    '++' id
    '--' id
    dmemid
    function_reference
    constant
    __filename__

if_statement :
    if '(' expression ')' statement
    if '(' expression ')' statement else statement

iteration_statement :
    while '(' expression ')' statement
    loop '(' expression ')' statement
    for '(' opt_init_expression ';' opt_expression ';' opt_for_expression ')' statement

opt_init_expression :
    simple_statement

opt_expression :
    expression

opt_for_expression :
    simple_statement

function_reference :
    funcid '(' bindings ')'
    protoid '(' bindings ')'
    typeid '.' funcid '(' bindings ')'
    arrayid '[' expression ']' '.' funcid '(' bindings ')'

dmemid :
    id '[' expression ']'
    id '.' id
    id '.' id '[' expression ']'

constant :
    number
    cstring

bindings:
    binding_list

binding_list :
    binding_list ',' simple_statement
    simple_statement

typeid :
    sequenceid
    stringid
    deviceid
    resourceid
    dialogid
    objectid
    arrayid
    timerid
    eventid
    fileid
    id

number :
    NUMBER

cstring :
    CSTRING

id :
    ID

sequenceid :
    deviceid '.' id
    SEQUENCEID

deviceid :
    DEVICEID

resourceid :
    RESOURCEID

dialogid :
    DIALOGID

objectid :
    OBJECTID

arrayid :
    id '[' ']'
    ARRAYID

timerid :
    TIMERID

eventid :
    EVENTID

fileid :
    FILEID

stringid :
    STRINGID

funcid :
    FUNCID

protoid :
    PROTOID

namespace_id :
    namespace id
```