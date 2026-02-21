# Scheduler Configuration

![](../../../../HxScheduler.bmp)

The Scheduler allows the following values to be configured using the built-in library functions [[GetSchedulerSettings|Scheduler/Library Functions#GetSchedulerSettings]], [[SetSchedulerSettings|Scheduler/Library Functions#SetSchedulerSettings]], [[GetSchedulerSettings2|Scheduler/Library Functions#GetSchedulerSettings2]] and [[SetSchedulerSettings2|Scheduler/Library Functions#SetSchedulerSettings2]] respectively:

| Name | Value | Type | Description |
| --- | --- | --- | --- |
| ControlCycleTime | 1000 | long | Specifies the time interval (in milliseconds) between two control cycles of the Scheduler (sensitivity to start activities). |
| ControlPolicy | 0 | long | Indicates whether its allowed to start activities earlier than originally planned (0 = allowed, 1 = not allowed). |
| ErrorPolicy | 0 | long | Indicates whether the task cancel handler of the currently running activity should be executed if an unhandled exception (Vector Error) has been raised in the activity (0 = execute task cancel handler if an unhandled exception has been raised, 1 = dont execute task cancel handler if an unhandled exception has been raised). |
| TaskPreActivationTime | 10 | long | Specifies the time interval (in seconds) between the pre-activation and the activation of a task (if necessary), which is used to parse a new method tree for the task. |
| BranchingMode | 0 | long | Specifies the mode of the Schedulers underlying branch-and-bound algorithm     | Value | Description | | 0 | accelerated task and activity branching | | 1 | exhaustive task and activity branching | | 2 | exhaustive task branching and accelerated activity branching | | 3 | accelerated task branching and exhaustive activity branching | |
| MaxDisposableTasks | 5 | long | Specifies the maximum number of processed/cancelled tasks to preserve in the time schedule during the next (re)schedule. |
| MaxOptimizedUnits | 30 | long | Specifies the threshold at which the units of a resource are no longer optimized. Adjusting this threshold is especially useful to speed up scheduling for a resource with a high number of units. |
| MaxActivityDurationFactor | 2 | float | Specifies the default maximum planned duration factor for an activity as    MaxActivityDuration = MaxActivityDurationFactor \* ActivityDuration    Adjusting this factor is especially useful in limiting the scheduler's ability to extend the maximum planned duration of an activity. The maximum planned duration of the activities aren't monitored. The factor must be greater than or equal to 1. |
| SearchingIntervalFactor | 6 | float | Specifies the default factor for the incremental time interval where the scheduler searches a solution for a task as    SearchingInterval = SearchingIntervalFactor \* DurationOfShortestActivity |
| LogActivityDurations | 0 |  | Indicates whether to log the activity durations at runtime (integer; 0 = don't log, 1 = log; defaults to 1 = log). Logging activity durations is useful to statistically improve the time estimate of the activity durations. |
| EstimateActivityDurations | 0 |  | Indicates whether to statistically improve the time estimate of the activity durations at runtime (integer; 0 = don't improve time estimate, 1 = improve time estimate; defaults to 1 = improve time estimate). |