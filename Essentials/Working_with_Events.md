# Working with Events

HSL can automatically handle asynchronous notifications from Automation objects through events if the Automation server uses the connection point method for event notification. HSL makes it easy to develop methods that can handle these notifications. HSL reads the component type library and automatically connects to the default outgoing dispatch interface.

To intercept the events launched by an Automation component in HSL, perform these steps, which are explained by an example:

1.) Consult the components object library.

2.) Create an instance of a class that defines an object in the components object library by using its [`CreateObject()`](../Reference/Element_functions.htm#CreateObject) function and assign it to an object variable. Set the value of the parameter `withEvents` to `hslTrue`.

```csharp
// declare objects
variable withEvents(hslTrue);
object outlook;
```

```csharp
// create objects
outlook.CreateObject("Outlook.Application", withEvents);
```

3.) Create an event handler function. All the event handler functions must reside in the same namespace as the object sourcing events. All the event handler functions associated with an object sourcing events will have the object name followed by an underscore as a prefix. The signature of the event handler function must conform to the signature of the associated function which is defined in the components object library.

```csharp
function outlook_ItemSend(object item, variable cancel)
{
    // write code to handle event here
}
```

### Remarks

HSL supports the automation types listed in [Automation Types](../Reference/Automation_types.htm).

HSL does not support events having in/out or out parameters (event will be ignored).