# Accessing data elements

The access to a [[data element|Reference/Data Elements]] of an object of the type `device` is an expression of the following:

```csharp
sequence_expression :
    sequenceid
    
sequenceid :
    deviceid '.' id
```

The access to a data element is a name of an object of the type `device`, followed by a point (.) and a name of an object of the type `sequence`.

The second name must be the name of a data element of the type of the first object. A data element of an object can be accessed only if a declaration of the appropriate object is accessible within the scope.