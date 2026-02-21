# Scheduling Control

![](../../../../HxScheduler.bmp)

An HSL Application program must be able to either include the user at runtime to create an interactive [[workflow|Scheduler/Definition And Acronyms#Workflow]] or operate without a user in an automated environment.

A scheduling statement of the form

```csharp
sched_statement :
    schedule block
```

activates the Scheduler at runtime and schedules the sub-workflow specified in the HSL code [[block|Scheduler/Definition And Acronyms#Block]] in the current context. This is especially useful to activate the Scheduler in an automated environment at runtime at any time to reschedule newly requested workflows. Scheduling and unscheduling (go to [[UnscheduleTask|Scheduler/Library Functions#UnscheduleTask]] for more information) are serialized by the system (i.e., no parallel unscheduling and scheduling).

A scheduling statement of the form

```csharp
sched_statement :
    schedule ';'
```

Activates the Scheduler at runtime and schedules all [[tasks|Scheduler/Definition And Acronyms#Task]] being currently in state notScheduled or unscheduled (i.e., all tasks that previously have been unscheduled). Go to [[Task States|Scheduler/Task States]] for more information.

#### Remark

Any sched\_statements in an abort handler registered via [[RegisterAbortHandler( )|Reference/Library Functions]] are ignored (i.e., additional tasks cannot be activated when a workflow is being aborted.

#### Example

```csharp
workflow W()
{
    //...
    // Register methods
    RegisterMethod( "HCVMethod.hsl", "HCV Method, vol = 20 ul", hcv20MethodId, 20);
    RegisterMethod( "HCVMethod.hsl", "HCV Method, vol = 50 ul", hcv50MethodId, 50);

    //...
    while(!done)
    {
        // Read worklist, interpret worklist,
        // switch over methods to be activated
        //...
        if (methodName == "HCV" && volume == 50)
        {
            schedule
            {
                ActivateDelay(delay, hslSchedulingStart, hcv50MethodId, "000", taskId);
            }
        }
        //...
    }
}
```

File: HCVMethod.hsl

```csharp
method M()
{
    //...
    activity(...)
    {
    }
    //...
}
```

A scheduling statement of the form

```csharp
sched_statement :
    reschedule ';'
```

activates the Scheduler at runtime and reschedules all currently unschedulable tasks (go to [[Task States|Scheduler/Task States]] for more information) in the workflow based on the current resource availability. This is especially useful to activate the Scheduler in an automated environment at runtime at any time to reschedule a running workflow after a resource breakdown. This statement is ignored in [[scheduling phase I|Scheduler/Scheduling Phases]] (planning). Rescheduling and unscheduling (go to [[UnscheduleTask|Scheduler/Library Functions#UnscheduleTask]] for more information) are serialized by the system (i.e., no parallel unscheduling and scheduling).

A scheduling statement of the form

```csharp
sched_statement :
    reschedule '(' expression ')' ';'
```

activates the Scheduler at runtime and reschedules all activities of the specified running task (go to [[Task States|Scheduler/Task States]] for more information) that have not yet been started. This is especially useful to activate the Scheduler in an automated environment at runtime at any time to reschedule a running task after an activity completed earlier than planned. This statement is ignored in [[scheduling phase I|Scheduler/Scheduling Phases]] (planning) and for tasks that are not running (go to [[Task States|Scheduler/Task States]] for more information). Rescheduling and unscheduling (go to [[UnscheduleTask|Scheduler/Library Functions#UnscheduleTask]] for more information) are serialized by the system (i.e., no parallel unscheduling and scheduling).

#### Example 1

```csharp
global variable resourceBreakdown(hslFalse);
global variable cs(0);
workflow W()
{
    cs = SynInitializeCriticalSection();
    //...
    //...
    executoronly
    {
        SynEnterCriticalSection(cs);
        if (resourceBreakdown)
        {
            SynLeaveCriticalSection(cs);
            reschedule;
        }
        else
        {
            SynLeaveCriticalSection(cs);
        }
    }
    //...
}
```

#### Example 2

```csharp
method M()
{
    //...

    activity(10*60, Cytomat, 1, dedicatedUnit, hslGreen, "Incubate")
    {
        //...
    }
    executoronly
    {
        reschedule(GetCurrentTaskId());
    }
    //...
}
```