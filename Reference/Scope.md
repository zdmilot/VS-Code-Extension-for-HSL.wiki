# Scope

The following types of scopes exist:

* Local: A name, defined within a block, is local to this block and can be used only within this block and in enclosed blocks.
* Global: A name, defined outside of all blocks and structures, has the file as scope and can after the declaration be freely used within the file.
* Structure: The name of a structure element is local to its structure and can only be used behind the . operator that acts on an object of its structure.

### Examples

Local:

```csharp
{
    variable v;
    v = 5;
}
```

Global:

```csharp
variable v;
method myMethod()
{
    //...
    v = 5;
    //...
}
```

Structure:

```csharp
struct s
{
    long i;
};
s.i = 5;
```

### Namespaces

The HSL language provides a single global namespace. This can cause problems with global name clashes. For instance, consider these two HSL files:

```csharp
/* one.hsl */
variable path;

/* two.hsl */
variable path;
```

With these definitions, it is impossible to use both HSL files in a single program; the `path` variables will clash.

A namespace is a declarative region that attaches an additional identifier to any names declared inside it. The additional identifier makes it less likely that a name will conflict with names declared elsewhere in the program. It is possible to use the same name in separate namespaces without conflict even if the names appear in the same translation unit. As long as they appear in separate namespaces, each name is unique because of the addition of the namespace identifier. For example:

```csharp
/* one.hsl */
namespace One
{
    variable path;
}

/* two.hsl */
namespace Two
{
    variable path;
}
```

Now the variable names will not clash because they become `One::path` and `Two::path`, respectively.

Declarations in the file scope of a translation unit, outside all namespaces, are still members of the global namespace.

Namespace Definition

A namespace-definition can be nested within another namespace-definition. Every namespace-definition must appear either at file scope or immediately within another namespace-definition.

For example:

```csharp
namespace A
{
    variable j(3);
    function f(variable k);
}

namespace Outer
{
    variable j(6);
    function f(variable k);

    namespace Inner
    {
        variable f(9.993);
    }
}

method main()
{
    namespace local { ... } /* error: not at global scope */
    //...
}
```

The definition of a namespace can be split over several parts of a single translation unit.

```csharp
namespace A
{
    /* declare namespace A variables */
    variable i;
    variable j;
}

namespace B
{
    //...
}

namespace A
{
    /* declare namespace A functions */
    function f1();
    function f2(variable i);
}
```

When a namespace is continued in this manner, after its initial definition, the continuation is called an extension-namespace-definition.

Defining namespace members

Members of a namespace can be defined within that namespace. For example:

```csharp
namespace X
{
    function f(){ }
}
```

Members of a namespace can be defined outside the namespace in which they are declared by explicit qualification of the name being defined. However, the entity being defined must already be declared in the namespace. In addition, the definition must appear after the point of declaration in a namespace that encloses the declarations namespace. For example:

```csharp
namespace Q
{
    namespace V
    {
        function f();
    }

    function V::f() { } /* ok */
    function V::g() { } /* error, g() is not yet a member of V */

    namespace V
    {
        function g();
    }
}
```

### Namespace declaration

A namespace declaration identifies and assigns a name to a declarative region.

```csharp
translation_unit :
    translation_unit namespace_definition
```

```csharp
namespace_definition :
    namespace_id '{' translation_unit '}'
```

```csharp
namespace_id :
    namespace id
```

The `id` must be unique in the declarative region it's used in. The `id` is the name of the namespace, and it is used to reference its members. A namespace can contain data and function declarations.