# Action Relevant Data

![](../../../../HxScheduler.bmp)

Actions are similar to activities. The only difference from the schedulers point of view is that they dont require resources. They are useful to represent something that takes some time.

```csharp
action_statement :
    actionblock '(' bindings ')' block oncancelaction block
    actionblock '(' bindings ')' block

    bindings :
    binding_list

binding_list :
    binding_list ',' simple_statement
    simple_statement
```

#### Parameters (bindings)

| Name | [Direction] Type | Description |
| --- | --- | --- |
| duration | [in] integer | The estimated time needed to execute the action (s). |
| color | [in] integer | The color associated to the action (used in Gantt views). It can be one of the predefined color constants (hslRed, hslGreen etc.) or an integer number representing an RGB color value. |
| viewName | [in] string | The view name associated to the action. Used in Gantt views. |
| statisticIndex | [in, optional] integer | Specifies the index of the statistic to use to estimate the action duration from the statistical data. Supported statistics are:     | Index | Statistic | | 0 | Don't estimate the action duration (default). | | -1 | Use arithmetic mean of measured action durations to estimate the action duration. | | -2 | Use min of measured action durations to estimate the action duration. | | -3 | Use max of measured action durations to estimate the action duration. | | N | Use moving average over the last N (> 0) measured action durations to estimate the action duration. | |
| actionGUID | [in, optional] string | A "globally" unique identifier (GUID) that allows the statistic to distinguish this action from other actions (up to 255 characters; must not be empty; defaults to the view name). Use the predefined constant hslUseDefault to automatically assign the view name as a GUID to this action. |

#### 

#### Description

The `actionblock` specifies the passage of time to execute a block in a method. This can correspond to a period of working or a period of waiting. Specifying an estimated execution time for an action using the `actionblock` prevents the Scheduler from delving into the associated block during the syntax tree walking (go to [[scheduling phases|Scheduler/Scheduling Phases]] for more information). The `actionblock` has no effect at execution time, except that the parameter expressions are evaluated, and the statements inside the associated block are executed. The workflow definition can't contain `actionblock`s (scheduling error).

If a cancel handler has been specified for an `actionblock` by means of the optional `oncancelaction` block, program control on an aborted method is transferred directly to the cancel handler. This is especially useful for method cleanup operations. A cancel handler may not contain `actionblock`s.

If a method gets aborted during the transition from one action to the next, its not determined whether the cancel handler of the first or the second `actionblock`s gets executed. The cancel handler of both actions must be able to handle the cancellation of the method.

Aborting a method after the last action has no effect, the method is considered as processed.

An aborted method can resume in a cancel-handler. Resuming continues after the aborted action. A cancel handler is never executed in a non-scheduled method.

In non-scheduled methods (i.e., methods not involved in a workflow), `actionblock`s are executed, but `oncancelaction` blocks aren't. The same applies to abort handlers. Method blocks in abort handlers aren't scheduled.

If a Vector error is raised outside of a action, the same exception handling as in non-scheduled methods applies. If a Vector error is raised inside of a action the exception handling proceeds as follows:

1. If an error handler has been activated, the error handler gets executed
2. If no error handler has been activated but the action has a cancel handler, the cancel handler gets executed if the scheduler configuration setting [[ErrorPolicy|Scheduler/Scheduler Configuration]] has been set to zero (0; execute method cancel handler if an unhandled exception has been raised; default), otherwise the cancel handler will not be executed
3. If no error handler has been activated and the action has no cancel handler, the exception is propagated back up the call stack. If the exception is unhandled the workflow gets aborted.

In scheduling phase I (planning, go to [[scheduling phases|Scheduler/Scheduling Phases]] for more information), all but the `actionblock`s are ignored.

Example:

To specify that the action Pipette takes 300 seconds to perform let the corresponding method execute the statements:

```csharp
actionblock(300, hslBlue, "Pipette with Tips")
{
    Pipette(ML_STAR, ...);
}
oncancelaction
{
    // Method has been cancelled -> cleanup
}
```