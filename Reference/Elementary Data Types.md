# Elementary Data Types

The following elementary data types are available: `variable`, `sequence`, `string`, `device`, `dialog`, `object`, `timer`, `event`, `file`, `error`, `char`, `short`, `long`, and `float`. The elementary data types are divided in two groups. Objects of the data types of the group `type` can only be defined directly, but not in vectors and structures. They represent variables, sequences, strings, devices, dialogs, automation objects, timers, events and files. Objects of the data types of the group `storage` can only be defined in user-defined vectors and structures, but not directly.

```csharp
type :
    variable
    sequence
    string
    device
    dialog
    object
    timer
    event
    file

storage :
    char
    short
    long
    float
```

### Examples

Elementary:

```csharp
variable v1, v2, v3[];
sequence q1, q2[];
string s1, s2[];
device d1("SystemDeckLayout.lay", "ML_STAR", hslTrue), d2("SystemDeckLayout.lay", "ML_STAR_2", hslTrue);
dialog g1, g2[];
object o1, o2[];
timer t1, t2[];
event e1, e2[];
file f1, f2[];
```

User defined:

```csharp
struct point
{
    long x;
    long y;
};

long arr[10];
```