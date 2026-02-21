# Data elements

Objects of the type `device` have data elements additionally to the pre-defined function elements.

Data elements are:

| Type | Data element | Description |
| --- | --- | --- |
| ``` device ``` | Layout-specific    Identifier:  sequenceName    Type:   ``` sequence ``` | The data elements supported by a `device` object are the sequences defined in its appropriate layout. They are queried at the component represented by the object and are therefore not known until run-time. |