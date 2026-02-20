# Using Dynamic Arrays

### Understanding Arrays

A dynamic array is a variable that can contain multiple values. Arrays are useful when a number of values of the same type need to be stored but the number of values is unknown, or to avoid creating individual variables to store them all.

When working with dynamic arrays, use loops (together with some special functions) to assign values to or to retrieve values from the various elements of a dynamic array.

### Creating Arrays

Two types of arrays can be created in HSL: [fixed-size arrays](../Reference/Declaration_of_objects.htm#Vector declaration) (vectors) and [dynamic arrays](../Reference/Declaration_of_objects.htm). A fixed-size array has a fixed number of elements, and is useful only when the exact number of elements in the array is known when the code is written. Since this is a rare occasion, most of the time dynamic arrays are created.

Fixed-size arrays can be of data type `char`, `short`, `long`, `float` and dynamic arrays can be of data type `variable`, `sequence`, `string`, `dialog`, `object`, `timer`, `event` and `file`. The data type for an array specifies the data type for each element of the array; e.g., each element of an array of type `string` can contain a `string` value. The following code fragment declares a dynamic array variable of the type `string`:

```csharp
string barcodes[];
```

Once a dynamic array has been declared, the array can be resized by using the [SetSize()](../Reference/Element_functions.htm#SetSize) element function. To resize the dynamic array, a value for the upper bound must be provided. The upper bound of an array refers to the ending index for the array.

```csharp
barcodes.SetSize(10);
```

Assigning one Dynamic Array to Another:

If two dynamic arrays have the same data type, one array can be assigned to another. Assigning one array to another of the same type copies all elements from the first array and stores them to the second array.

For example, the following code fragment assigns one string array to another:

```csharp
string barcodes_1[], barcodes_2[];
//...
barcodes_1 = ML_STAR.LoadCarrier();
barcodes_2 = barcodes_1;
```

This type of assignment works only for dynamic arrays of the same type. The two arrays must both be dynamic arrays, and they must be declared as the exact same type: if one is type `string`, the other must be type `string`. It cannot be of the type `variable` or any other data type. When assigning an arrays elements to an array of a different type, create a loop and assign each element individually.

Returning an Array from a Function:

In addition to assigning one array variable to another, call a function that returns an array and assign it to another array as follows:

```csharp
function Get3DPoint()
{
    string prompt;
    variable index, point[];
    prompt = "Enter x"
    for (index = 1; index <= 3; index++)
        point.AddAsLast(InputBox(prompt + IStr(index), "Get Input", "i"));
    return point;
}

variable point[];
point = Get3DPoint();
```

Passing an Array to a Function:

An array can be declared in one function and then passed along to another function to be modified. The function that modifies the array does not necessarily need to return an array. Arrays are always passed [[by reference|Essentials/Passing_formal_parameters]]. When the second function modifies the array, it modifies the original array. Therefore, when the execution returns to the first procedure, the array variable refers to the modified array.

```csharp
function Trace3DPoint(variable point[])
{
    variable index;
        for (index = 0; index < point.GetSize(); index++)
            Trace("x", IStr(index), " = ", point[index]);
}

variable point[];
point = Get3DPoint();
Trace3DPoint(point);
```

Remarks:

* Arrays of type `device` cannot be created.
* Array elements created by the function [SetSize()](../Reference/Element_functions.htm#SetSize) are owned by the array.
* Array elements of type `variable`, `string`, or `sequence`, which are set or added by one of the functions [SetAt()](../Reference/Element_functions.htm#SetAt) or [AddAsLast()](../Reference/Element_functions.htm#AddAsLast), are passed [[by value|Essentials/Passing_formal_parameters]]. The same is true when assigning one array of these types to another.
* Array elements of type `variable`, `string` or `sequence`, which are retrieved by one of the functions [GetAt()](../Reference/Element_functions.htm#GetAt) or [Operator[ ]()](../Reference/Element_functions.htm#Array subscript), are returned [[by value|Essentials/Passing_formal_parameters]]. If the subscript operator is used to get a target object for a call to an element function, the object is returned by reference, i.e., the expression stringArr[i] is equivalent to stringArr.GetAt(i), and the expression stringArr[i].MakeUpper() is equivalent to stringArr.ElementAt(i).MakeUpper(). Where the first expression returns a copy of the element at the desired index, the second returns a temporary reference to the element pointer within the array. For example:

  This will work as expected:

```csharp
  sequence sequenceArr[]; sequenceArr.SetSize(10); // the following line adds a labware item to the ssequence sequenceArr[0]
  sequenceArr[0].Add("nunc_96_flat_l1", "1");
  ```
* Array elements of the types `dialog`, `object`, `timer`, `event` or `file`, which are set or added by one of the functions [SetAt()](../Reference/Element_functions.htm#SetAt) or [AddAsLast()](../Reference/Element_functions.htm#AddAsLast), are passed [[by reference|Essentials/Passing_formal_parameters]]. The same is true when assigning one array to another.
* Array elements of the types `dialog`, `object`, `timer`, `event` or `file`, which are retrieved by one of the functions [GetAt()](../Reference/Element_functions.htm#GetAt) or [Operator[ ]()](../Reference/Element_functions.htm#Array subscript), are returned [[by reference|Essentials/Passing_formal_parameters]]. The same is true when assigning one array to another.
* Array elements of the type `device`, which are set or added by one of the functions [SetAt()](../Reference/Element_functions.htm#SetAt) or [AddAsLast()](../Reference/Element_functions.htm#AddAsLast), are rejected. The same is true when assigning one array of these types to another.
* When passing an array as parameter to a function, the array is always passed [[by reference|Essentials/Passing_formal_parameters]]. The same is true when passing objects of the types `device`, `dialog`, `object`, `timer`, `event` or `file`.
* When returning an array containing references to local objects from a function (`dialog`, `object`, `timer`, `event`, `file``)`, and later accessing the array elements form outside of the function, a runtime error is reported. For example:

  This will not work:

```csharp
  function f()
  {
      timer t;
      timer timerArr[];
      timerArr.AddAsLast(t);
      return(timerArr);
  }

  method m()
  {
      timer timerArr[];
      timerArr = f();
      timerArr[0].SetTimer(10); /* error: failed to set timer */
  }
  ```

  This would work:

```csharp
  function f()
  {
      timer timerArr[];
      timerArr.SetSize(1);
      return(timerArr);
  }

  method m()
  {
      timer timerArr[];
      timerArr = f();
      timerArr[0].SetTimer(10);
  }
  ```

Overview of setting/getting elements to/from an array:

| Type | By value | By reference |
| ``` variable ``` | always | NA |
| ``` sequence ``` | always | NA |
| ``` string ``` | always | NA |
| ``` device ``` | NA | NA |
| ``` dialog ``` | NA | always |
| ``` object ``` | NA | always |
| ``` timer ``` | NA | always |
| ``` event ``` | NA | always |
| ``` file ``` | NA | always |

### More examples using dynamic arrays:

1) Array of strings:

```csharp
method Main()
{
    variable index;
    variable upperBound;
    string barcodes[];

    ML_STAR.Initialize( "9f2777b5_cdb5_11d3_809708005ad23dc7" );

    barcode = ML_STAR.LoadCarrier( "a41b01f4_d22c_11d3_809b08005ad23dc7" );

    upperBound = barcodes.GetSize()- 1;
    for (index = 0; index <= upperBound; index++)
    {
        Trace("barcodes[ ", index, "] = ", barcodes[index]);
        //...
    }
}
```

2) Array of variables and timers:

```csharp
function WaitForMultipleTimers(timer ta[])
{
    variable index;
    for (index = 0; index < ta.GetSize(); index++)
    {
        ta[index].WaitTimer();
        Trace("timer[", IStr(index), "] expired");
    }
}

function SetMultipleTimers(timer timers[], variable timeouts[])
{
    variable index;
    if (timers.GetSize() != timeouts.GetSize())
        return(0);
    for (index = 0; index < timers.GetSize(); index++)
        timers[index].SetTimer(timeouts[index]);
    return(1);
}

method Main()
{
    variable index, timeouts[];
    timer timers[];

    timers.SetSize(10);
    timeouts.SetSize(timers.GetSize());

    for (index = 0; index < timeouts.GetSize(); index++)
        timeouts[index] = 2*index;

    SetMultipleTimers(timers, timeouts);
    //...
    WaitForMultipleTimers(timers);
    //...
}
```