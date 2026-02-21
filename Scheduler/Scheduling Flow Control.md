# Scheduling Flow Control

![](../../../../HxScheduler.bmp)

Just as the `executoronly` statement prevents the Scheduler - but not the Executor - from delving into the associated block during the syntax tree walking (go to [[Scheduling Phases|Scheduler/Scheduling Phases]] for more information), the `scheduleronly` statement prevents the Executor - but not the Scheduler - from delving into the associated block during the syntax tree walking. The `scheduleronly` statement has no effect at execution time except that the statements inside the associated block will not be executed. Consequently programming an `executoronly` block inside a `scheduleronly` block or vice versa represents a semantic error. The full HSL grammar is supported inside `scheduleronly` and `executoronly` blocks. The `executoronly` and the `scheduleronly` statement allows to separate the statements in a workflow or method into a schedulable and a executable set.

In non-scheduled methods (i.e., methods not involved in a workflow), executoronly blocks are executed, but scheduleronly blocks aren't. The same is true in abort handlers.

Flow control syntax:

```csharp
statement :
    sched_statement

sched_statement :
    executoronly block
    scheduleronly block
```