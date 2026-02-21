# Element function call

The call of an element function of an object has the form

```csharp
function_reference :
    typeid '.' funcid '(' bindings ')'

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
```

The call of an element function is a name of an object followed a point and a function name. The function name must be the name of an element function of the object type. An element function of an object can be called only if a declaration of the appropriate object is accessible within the scope of the call.