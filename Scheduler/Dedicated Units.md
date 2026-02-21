# Dedicated Units

![](../../../../HxScheduler.bmp)

Usually all [[resources|Scheduler/Definition And Acronyms#Resource]] contain one element sets of [[units|Scheduler/Definition And Acronyms#Unit]]. In this case the unit is called dedicated. If a resource contains more than one identical units the units are called parallel. An [[activity|Scheduler/Definition And Acronyms#Activity]] that requires a resource containing parallel units can be processed on any of the available units.

An activity can be dedicated to a specific unit of a resource that schedules the activity to be activated on the specified unit. This constraint can be specified by passing the specific unit in the parameter dedicatedUnits to the activity block associated to the activity (go to [[Activity Relevant Data|Scheduler/Activity Relevant Data]] for more information).

```csharp
variable dedicatedUnit;
resource washer(2, hslBlue, "Washer");
dedicatedUnit = 2;
activity (120, washer, 1, dedicatedUnit, hslBlue, "Wash", 120, 180)
{
    // Wash on unit 2
    ...
}
```