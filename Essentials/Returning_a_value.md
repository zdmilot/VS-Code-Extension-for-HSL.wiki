# Returning a Value

Use the [`return`](../Reference/Statements.htm#Return statement) statement to stop the
execution of a function and to return an optional scalar or aggregate
value to the calling context of the function. The type of an optional
scalar return value can be [`variable`](../Reference/Declaration_of_objects.htm), [`string`](../Reference/Declaration_of_objects.htm), or [`sequence`](../Reference/Declaration_of_objects.htm), and the type of optional
aggregate return value can be one of the following : [`variable`](../Reference/Declaration_of_objects.htm), [`string`](../Reference/Declaration_of_objects.htm), [`sequence`](../Reference/Declaration_of_objects.htm), [`dialog`](../Reference/Declaration_of_objects.htm), [`object`](../Reference/Declaration_of_objects.htm), [`timer`](../Reference/Declaration_of_objects.htm), [`event`](../Reference/Declaration_of_objects.htm), or [`file`](../Reference/Declaration_of_objects.htm).

The following example illustrates the use
of the return statement:

```csharp
function AddSequence(
    variable index,      // index of source sequence
    string seqBaseName,  // base name of source sequence
    sequence targetSeq)  // target sequence (copy)
{
    string seqName;      // name of source sequence
    sequence sourceSeq;  // source sequence
    variable currentPos; // current position
    seqName = seqBaseName + IStr(index);
    sourceSeq = ML_STAR.GetSequence(seqName);
    for (currentPos = sourceSeq.SetCurrentPosition(1);
        currentPos != 0;
        currentPos = sourceSeq.Increment(1))
    {
        targetSeq.Add(sourceSeq.GetLabwareId(), sourceSeq.GetPositionId());
    }
    return(targetSeq);
}
```

| Overview of returning values from a function |

| Type`(type)` | By value | By reference |
| --- | --- | --- |
| ``` variable ``` | always | NA |
| ``` sequence ``` | always | NA |
| ``` string ``` | always | NA |
| ``` device ``` | NA | NA |
| ``` dialog ``` | NA | NA |
| ``` object ``` | NA | NA |
| ``` timer ``` | NA | NA |
| ``` event ``` | NA | NA |
| ``` file ``` | NA | NA |
| ``` type id[] ``` | always | NA |