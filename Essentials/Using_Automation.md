# Using Automation

When using Automation, components are integrated
in an HSL method in a way that appears seamless. Working with objects
through Automation is similar to working with objects in HSL itself in
that users set and retrieve the objects properties and apply its functions.

To use Automation in HSL:

1. refer to the components object library.
2. Create an instance of a class that defines an object in the components
   object library by using its [`CreateObject()`](../Reference/Element_functions.htm#CreateObject) function
   and assign it to an object variable.

   Example:

```csharp
   // declare objects
   object outlook;
   object mail;
   ```

```csharp
   // create objects
   outlook.CreateObject("Outlook.Application");
   mail = outlook.CreateItem(outlook.olMailItem);
   ```
3. Work with the new object by setting its properties and applying
   its functions.

   Example:

```csharp
   // use objects
   mail.To = "bandenmatten@hamilton.ch";
   mail.Subject = "Subject of mail message";
   mail.Body = "Body of mail message";
   mail.Send();
   ```
4. Release the memory that was allocated to the object variable by
   using its [`ReleaseObject()`](../Reference/Element_functions.htm#ReleaseObject) function.  
   (only needed in special situations, see notes below)

   Example:

```csharp
   // release objects
   mail.ReleaseObject();
   outlook.ReleaseObject();
   ```

Notes:

* HSL supports the automation types listed in [Automation Types](../Reference/Automation_types.htm).
* To intercept the events launched by an Automation
  component in HSL (go to [[Working with
  Events|Essentials/Working_with_Events]] for more information).
* The created objects are automatically released
  in HSL when the last object reference runs out of scope. Explicit release
  is only needed in special situations (see [`ReleaseObject()`](../Reference/Element_functions.htm#ReleaseObject) function).