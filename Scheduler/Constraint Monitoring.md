# Constraint Monitoring

![](../../../../HxScheduler.bmp)

The Scheduler monitors timing constraints at runtime, if, and only if, specified explicitly in the activity statement. Any violation of the explicit constraint cancels the [[task|Scheduler/Definition And Acronyms#Task]] associated to the causing [[activity|Scheduler/Definition And Acronyms#Activity]].

#### Example

To specify a timing constraint for the minimum executed duration of an activity, explicitly set a value for the parameter minExecutedDuration in the [[activity statement|Scheduler/Activity Relevant Data]]. In this case, the minimum executed duration is monitored, but the maximum executed duration is not.

```csharp
duration = 120 ;
minExecutedDuration = 2*duration/3 ;
activity (duration, washer, 1, dedicatedUnit, hslBlue, "Wash", minExecutedDuration)
{
    //...
}
```

To specify a timing constraint for the maximum executed duration of an activity explicitly set a value for the parameter maxExecutedDuration in the [[activity statement|Scheduler/Activity Relevant Data]]. In this case, the maximum executed duration is monitored, but the minimum executed duration is not.

```csharp
duration = 120 ;
maxExecutedDuration = 3*duration/2 ;
activity (duration, washer, 1, dedicatedUnit, hslBlue, "Wash", hslUseDefault, hslUseDefault, maxExecutedDuration)
{
    //...
}
```

To specify a timing constraint for both, the minimum and the maximum executed duration of an activity explicitly set a value for both, the parameter minExecutedDuration and the parameter maxExecutedDuration in the [[activity statement|Scheduler/Activity Relevant Data]]. In this case, both the minimum executed duration and the maximum executed duration are monitored.

```csharp
duration = 120 ;
minExecutedDuration = 2*duration/3 ;
maxExecutedDuration = 3*duration/2;
activity (duration, washer, 1, dedicatedUnit, hslBlue, "Wash", minExecutedDuration, hslUseDefault, maxExecutedDuration)
{
    //...
}
```