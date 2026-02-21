# Resource Relevant Data

![](../../../../HxScheduler.bmp)

A [[resource|Scheduler/Definition And Acronyms#Resource]] represents something that can perform some [[activity|Scheduler/Definition And Acronyms#Activity]] or is needed for those activities to occur, e.g., a Microlab STAR. The Scheduler needs information about the available and required resources involved in the [[workflow|Scheduler/Definition And Acronyms#Workflow]]. That information is provided by the method programmer and is used to synchronize the activities scheduled according to the [[processing specification|Scheduler/Definition And Acronyms#Processing_Specification]] associated to the activity. Resources are built-in HSL objects, that can be declared at global or local scope. Because scheduling is divided into three [[phases|Scheduler/Scheduling Phases]] - Planning, Scheduling and Controlling the Scheduler requires resources to be declared at global scope. Resources have a finite capacity, are not consumable, dont have a lifetime and cannot be aggregated.

#### Resource definition syntax

```csharp
translation_unit :
    translation_unit resource resourceid '(' expression ', ' expression ',' expression ')' ';'
locals :
    locals resource resourceid '(' expression ',' expression ',' expression ')' ';'
```

Initializers can specify the initial values for resources. Two expressions that evaluate to an integer number and one expression that evaluates to a string are accepted as initializers.

#### Resource initializers

| Name | [Direction] Type | Description |
| --- | --- | --- |
| maxCount | [in] integer | The maximum usage count (number of identical units) for the resource. Must be greater than or equal to zero (0). |
| color | [in] integer | The color associated to the resource. Used in [[Gantt-Charts|Scheduler/Definition And Acronyms#Gantt-Chart]]. It can be one of the predefined color constants (`hslRed`, `hslGreen` etc.) or an integer number representing an [[RGB|Scheduler/Definition And Acronyms#RGB]] color value. |
| viewName | [in] string | The view name of the resource. Used in Gantt-Charts. |

Objects of the type resource have pre-defined element functions. Their names are reserved.

#### Resource element functions

| Type | Element function | Description |
| --- | --- | --- |
| `resource` | GetMaxCount() | Returns the maximum number of resource units (integer, constant during a run). |
|  | GetEnabledCount() | Returns the number of currently enabled resource units (integer). |
|  | GetAvailable() | Returns the number of currently available resource units (integer, numberOfAvailableUnits = numberOfActualUnits - numberOfDisabledUnits). Remark This value is not available until the workflow is executed. |
|  | GetViewName() | Returns the (user defined) view name of the resource (string). |
|  | Disable(  unit  [,cancelTaskOnDemand]) | Disables the specified unit of the resource. Parameters [in] unit  The unit of the resource to disable (integer, must be greater than or equal to 1 and less than or equal to [GetMaxCount()](#GetMaxCount)).    [in, optional] cancelTaskOnDemand  Indicates whether a task that requires this unit to execute an activity should be cancelled on demand (i.e., as soon as the next activity requires this unit) or whether the activity requiring this unit should wait (integer; if zero dont cancel task, otherwise cancel task; defaults to dont cancel task). Return Non-zero if the function was successful; otherwise zero (0). Remarks 1) This is especially useful to signal a resource breakdown to the Scheduler before re-scheduling the workflow based on the new resource availability.  2) An activity that requires a disabled unit to execute can't start until the disabled unit is enabled.  3) If a task is cancelled during the transition from one activity to the next, its not determined whether the cancel handler of the first or the second activity is executed. The cancel handler of both activities must be able to handle the cancellation of the task. |
|  | Enable(unit) | Enables the specified unit of the resource. Parameter [in] unit  The unit of the resource to be enabled (integer, must be greater than or equal to 1 and less than or equal to [GetMaxCount()](#GetMaxCount)). Return Non-zero if the function was successful; otherwise zero (0). Remark This is especially useful to make a previously broken resource available again to the Scheduler before re-scheduling the workflow based on the new resource availability. |
|  | IsEnabled(unit) | Indicates whether the specified unit of the resource is enabled Parameters [in] unit  The unit of the resource (integer, must be greater than or equal to 1 and less than or equal to [GetMaxCount()](#GetMaxCount)). Return Non-zero if the unit is enabled; otherwise zero (0). |
|  | DisableAll(  [cancelTaskOnDemand]) | Disables all units of the resource. Parameters [in, optional] cancelTaskOnDemand  Indicates whether a task that requires this unit to execute an activity should be cancelled or whether the activity requiring this unit should wait (integer; if zero dont cancel task, otherwise cancel task; defaults to dont cancel task). Return Non-zero if the function was successful; otherwise zero (0). |
|  | EnableAll() | Enables all units of the resource. Return Non-zero if the function was successful; otherwise zero (0). |
|  | EqualsToResource(res) | Determines whether the specified resource is equal to the current resource. Parameters [in] res  The resource to compare with the current resource. Return Non-zero if the specified resource is equal to the current resource; otherwise zero (0). |
|  | SetDistribution(  distribution  [,distributionOption]) | Specifies the distribution of the resource units that the Scheduler uses. Parameters [in] distribution  Specifies the distribution of the resource units as:     | Distribution | Description | | 0 | First fit, the Scheduler selects the first unit that fits best. | | 1 | Next fit, the Scheduler selects the next unit that fits best. | | 2 | Random fit, the Scheduler selects a random unit that fits best. |     [in] distributionOption  The meaning of this optional parameter depends of the distribution as follows:     | Distribution | Meaning | | 0 | None | | 1 | Specifies the starting value for the next fit distribution (integer, must be greater than or equal to 1 and less than or equal to [GetMaxCount()](#GetMaxCount)).  Specifying zero for this parameter, draws a random starting value for the next fit distribution. | | 2 | Specifies the seed for the random fit distribution (integer, must be greater than or equal to zero).  Specifying zero for this parameter, initializes the random-number generator with a seed based on the system timer. Remark Because the random-number generator is global to all resources, the last seed specified wins. |    Return The seed that was used to initialize the random-number generator (integer). |

#### Example

Fine grained resource model of a Microlab STAR.

```csharp
resource arm(1, hslBlack, "Arm");
resource autoload(1, hslGrey, "Autoload");
resource iSWAP(1, hslDarkGrey, "iSWAP");
resource temperatureCarrier_1(1, hslRed, "Temperature Carrier 1");
resource temperatureCarrier_2(1, hslDarkRed, "Temperature Carrier 2");
resource washer_1(1, hslBlue, "Washer 1");
resource washer_2(1, hslDarkBlue, "Washer 2");
```

Coarse grained resource model of a Microlab STAR.

```csharp
resource ML_STARRes(1, hslBlack, "Microlab STAR");
```

Instruments are the candidates modeled by resources. Instruments can be integrated into a method in many different ways:

1) by a command (COMponent), e.g., the Microlab STAR

2) by a terminal program (COM port), e.g., AGOWA Magnetic Separator

3) by an external program (Shell)

4) by a component (Automation object), e.g., Bio-Tek Microplate Reader

The granularity of the resource modeling depends on the problem domain, and therefore must be defined by the method programmer.

Commands are involved in a method by the instantiation of a device object. To avoid multiple instantiation of the same command in a workflow, device objects must be shared among the methods in a workflow using the global declaration specifier. They must have an identical name as well as an identical deck layout. Consequently, resources and deck sequences are shared among the methods in a workflow, thereby representing the correct model.

// Microlab STAR device

```csharp
global device ML_STAR("SystemDeckLayout.lay", "ML_STAR", hslTrue);
```

// Microlab STAR resource

```csharp
global resource ML_STARRes(1, hslBlack, "Microlab STAR");
method Method1()
{
}
```