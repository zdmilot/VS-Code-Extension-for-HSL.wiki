# Activity Relevant Data

![](../../../../HxScheduler.bmp)

An HSL block with an associated [[processing specification|Scheduler/Definition And Acronyms#Processing_Specification]] represents an [[activity|Scheduler/Definition And Acronyms#Activity]] to be scheduled by the Scheduler. Activities are the basic scheduling units. The Scheduler may receive information (a processing specification) about the estimated execution time of the activities involved in the [[workflow|Scheduler/Definition And Acronyms#Workflow]]. For this purpose, a function or method may activate itself at a later time by the execution of the passivation statement activity. This is useful to represent an activity that takes some time.

#### Activity definition syntax

```csharp
statement :
    activity_statement
    activity_statement :
    activity '(' bindings ')' block oncanceltask block
    activity '(' bindings ')' block

bindings :
    binding_list
    binding_list :
    binding_list ',' simple_statement
    simple_statement
```

#### Parameters (bindings)

| Name | [Direction] Type | Description |
| --- | --- | --- |
| duration | [in] integer | The estimated time needed to execute the activity (s). |
| requiredResources[ ] | [in] array of resources or single resource | An array of resources or a single resource that are (is) needed to perform the activity. This can be an empty array or a resource containing no service units. This allows to model activities that require no resources to perform. The parameters requiredResources and requiredCounts must either both be single valued or both be an array. The arrays requiredCounts and requiredResources must have the same size. |
| requiredCounts[ ] | [in] array of integers or single integer | An array of associated usage counts or a single usage count that are (is) needed to perform the activity. This can be an empty array or a zero usage count. This allows to model activities that require no resources to perform. The parameters requiredResources and requiredCounts must either both be single valued or both be an array. The arrays requiredCounts and requiredResources must have the same size. Remarks 1) The required usage counts must have a value of zero or one.  2) For more than one unit from the same resource, repeat the resource in the array of required resources as many times as needed, each time requiring one unit. |
| dedicatedUnits[ ] | [in/out], [out] reference to array of variables or single variable | A reference to an array of variables or to a single variable to retrieve (specify) the units of the resources the activity is (must be) planned on. To avoid specifying the units of the planned resources for the activity, use an empty array or pass zero (0) as the value of the variable(s).  To specify that these activities must be planned on any other unit of any resource, pass the same (arbitrary) negative integer number as the value of the variable(s) to two or more activities within the same task.  The size of the array dedicatedUnits must be less than or equal to the size of the array requiredResources. The dedicated unit of a resource is returned as a positive integer value. Remarks 1) These values are not available until the workflow is executed.  2) The method programmer is responsible to map these logical units dedicated by the Scheduler to physical units as they are needed by the Executor. Example  | Logical unit | Physical unit | | 1 | Washer 1 | | 2 | Washer 2 | |
| color | [in] integer | The color associated to the activity. Used in Gantt views. This can be one of the predefined color constants (`hslRed`, `hslGreen` etc.) or an integer number representing an [[RGB|Scheduler/Definition And Acronyms#RGB]] color value. |
| viewName | [in] string | The view name associated to the activity. Used in [[Gantt-Charts|Scheduler/Definition And Acronyms#Gantt-Chart]]. |
| minExecutedDuration | [in, optional] integer | Minimum executed duration for the activity (s; defaults to duration). Must be greater than or equal to 0 and less than or equal to duration. If specified explicitly (and not equal to `hslUseDefault`), the Scheduler monitors the minimum executed duration constraint at runtime, otherwise not. Any violation of the constraint cancels the task associated to the causing activity. |
| maxPlannedDuration | [in, optional] integer | Maximum planned duration for the activity (s; defaults to [[MaxActivityDurationFactor|Scheduler/Scheduler Configuration#MaxActivityDurationFactor]] x duration). Must be greater than or equal to duration and less than or equal to infinite. This is useful to specify that the maximum duration between the start of two succeeding activities must not exceed an upper limit at schedule time. Specifying a maximum planned duration allows to fully control any critical timings inside a method and ensures repeatability for every task executing this method. For example, to add a reagent, incubate and then wash to a plate. Then, set the time for these consecutive activities to the desired time the reagent is in contact with the samples on the plate. The Scheduler does NOT monitor the maximum planned duration constraint at runtime (use parameter maxExecutedDuration instead). |
| maxExecutedDuration | [in, optional] integer | Maximum executed duration for the activity (s; defaults to [[MaxActivityDurationFactor|Scheduler/Scheduler Configuration#MaxActivityDurationFactor]] x duration). Must be greater than or equal to duration and less than or equal to infinite. This is useful to specify that the maximum duration between the start of two succeeding activities must not exceed an upper limit at runtime. Specifying a maximum duration allows to fully control any critical timings inside a method and ensures repeatability for every task executing this method. For example, to add a reagent, incubate and then wash to a plate. Then, set the time for these consecutive activities to the desired time the reagent is in contact with the samples on the plate. If specified explicitly (and not equal to `hslInfinite` or `hslUseDefault`), the Scheduler monitors the maximum executed duration constraint at runtime. Any violation of the constraint cancels the task associated to the causing activity.  If maxExecutedDuration is less than maxPlannedDuration, maxPlannedDuration is set to maxExecutedDuration. |
| statisticIndex | [in, optional] integer | Specifies the index of the statistic to use to estimate the activity duration from the statistical data. Supported statistics are:     | Index | Statistic | | 0 | Don't estimate activity duration (default). | | -1 | Use arithmetic mean of measured activity durations to estimate activity duration. | | -2 | Use min of measured activity durations to estimate activity duration. | | -3 | Use max of measured activity durations to estimate activity duration. | | N | Use moving average over the last N (> 0) measured activity durations to estimate activity duration. |     Use the predefined constant hslUseDefault to specify statistic index 0. |
| activityGUID | [in, optional] string | A "globally" unique identifier (GUID) that allows the statistic to distinguish this activity from other activities (up to 255 characters; must not be empty; defaults to the view name). Use the predefined constant hslUseDefault to automatically assign the view name as a GUID to this activity. |

#### Description

The activity statement specifies the passage of time to execute an activity in a method on a number of resources with associated usage counts. This can correspond to a period of working or a period of waiting. Specifying an estimated execution time for an activity using the activity statement prevents the Scheduler from delving into the associated [[block|Scheduler/Definition And Acronyms#Block]] during the syntax tree walking (go to [[scheduling phases|Scheduler/Scheduling Phases]] for more information). If the minimum or maximum duration are not specified explicitly, they default to the duration and [[MaxActivityDurationFactor|Scheduler/Scheduler Configuration#MaxActivityDurationFactor]] x duration. The activity statement has no effect at execution time, except that the parameter expressions are evaluated and the statements inside the associated block are executed. The workflow definition must not contain activity statements ([[scheduling error|Scheduler/Scheduling Errors]]).

If a cancel handler has been specified for an activity block by means of the optional oncanceltask block, program control on a cancelled task is transferred directly to the cancel handler. This is especially useful for task cleanup operations. A cancel handler may contain activity blocks. These activity blocks however, will not be scheduled until the exceptional situation when the handler is executed. The activity blocks contained in a cancel handler have higher priority when they are scheduled against the current resource occupation.

If a task gets cancelled during the transition from one activity to the next, its not determined whether the cancel handler of the first or the second activity gets executed. The cancel handler of both activities must be able to handle the cancellation of the task.

Cancelling a task after the last activity has no effect, the task is considered as processed.

A cancelled task cannot be resumed, neither in a cancel nor in an error handler. A cancel handler will never be executed in a non-scheduled method.

In non-scheduled methods (i.e., methods not involved in a workflow), activity blocks are executed but oncanceltask blocks aren't. The same is true in abort handlers. Activities in abort handlers will not be scheduled.

If a Vector error is raised outside of an activity, the same exception handling as in non-scheduled methods are applied.

If a Vector error is raised inside of an activity the exception handling proceeds as follows:

1. If an error handler has been activated, the error handler gets executed
2. If no error handler has been activated but the activity has a cancel handler, the cancel handler gets executed if the scheduler configuration setting [[ErrorPolicy|Scheduler/Scheduler Configuration]] has been set to 0 (execute task cancel handler if an unhandled exception has been raised; default), otherwise the cancel handler will not be executed
3. If no error handler has been activated and the activity has no cancel handler, the exception is propagated back up the call stack. If the exception is unhandled, the workflow is aborted.

If two consecutive activities require the same resource, both activities are scheduled on the same resource unit. The same is true for the cancel handler activities.

#### Remark

Each of the parameters (bindings) of the activity statement are evaluated twice: the first time in [[scheduling phase I|Scheduler/Scheduling Phases]] (planning), and the second time in [[scheduling phase III|Scheduler/Scheduling Phases]] (controlling).

#### Example

To specify that the activity Pipette takes 300 seconds to perform on one of the two identical Microlab STAR Instruments, let the corresponding method execute the statements:

```csharp
variable dedicatedUnit;
global device ML_STAR_1("SystemLayout.lay", "ML_STAR_1", hslTrue);
global device ML_STAR_2("SystemLayout.lay", "ML_STAR_2", hslTrue);
global resource ML_STARRes(2, hslBlack, "Microlab STAR");
activity(300, ML_STARTRes, 1, dedicatedUnit, hslBlue, "Pipette with Tips")
{
    if (1 == dedicatedUnit)
        Pipette(ML_STAR_1, ...);
    if (2 == dedicatedUnit)
        Pipette(ML_STAR_2, ...);
}
oncanceltask
{
    // Task has been cancelled -> cleanup
    activity(30, ML_STARTRes, 1, dedicatedUnit, hslBlack, "Move Plate")
    {
        if (1 == dedicatedUnit)
            MovePlate(ML_STAR_1, ...);
        if (2 == dedicatedUnit)
            MovePlate (ML_STAR_2, ...);
    }
}
```