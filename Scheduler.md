The HSL Scheduler is a powerful component for managing complex laboratory workflows involving multiple instruments and resources. It enables automated scheduling and execution of laboratory methods while handling resource allocation, timing constraints, and dynamic rescheduling.

This documentation covers all aspects of the Scheduler including:

- **Core Concepts**: Definitions, terminology, and fundamental scheduling principles
- **Workflow Management**: How to define, plan, and control workflows
- **Resources and Activities**: Modeling instruments and defining schedulable units of work
- **Task Control**: Managing task states, cancellation, and error handling
- **Configuration**: Scheduler settings and control directives
- **Library Functions**: Built-in functions for scheduling operations

The Scheduler operates in three distinct phases: Planning (building the activity graph), Scheduling (arranging activities to fulfill optimality criteria), and Controlling (executing and managing the workflow at runtime).

<!-- Legacy anchors for compatibility with older wiki links -->
<a id="workflow"></a>
<a id="method"></a>
<a id="task"></a>
<a id="activity"></a>
<a id="resource"></a>
<a id="unit"></a>
<a id="block"></a>
<a id="processing-specification"></a>
<a id="task-graph"></a>
<a id="activity-graph"></a>
<a id="gantt-chart"></a>
<a id="rgb"></a>
<a id="registermethod"></a>
<a id="activateat"></a>
<a id="activatedelay"></a>
<a id="activateafter"></a>
<a id="activatebefore"></a>
<a id="getmaxcount"></a>
<a id="getschedulersettings"></a>
<a id="setschedulersettings"></a>
<a id="getschedulersettings2"></a>
<a id="setschedulersettings2"></a>
<a id="getcurrenttaskid"></a>
<a id="taskiscancelable"></a>
<a id="taskisunschedulable"></a>
<a id="unscheduletask"></a>

---

## Definition and Acronyms

| Name | Description |
| --- | --- |
| Workflow,  Workflow-Process,  Process | A list of HSL methods and their precedence relations to be scheduled and executed by the Scheduler and by the Executor. |
| Method | A set of Activities to be scheduled and executed by the Scheduler and by the Executor. Associated with each [Activity](#activity) is a [Processing Specification](#processing-specification). |
| Task | An instance of a [Method](#method) compiled by the Scheduler. A Task consists of a sequence of [Activities](#activity) that must be processed in the order specified (i.e., there are precedence constraints). There is a [Resource](#resource) and a processing time associated with each Activity. A Task is represented as a single line in a task-oriented Gantt chart (see figure below). In some cases, [Method](#method) is used synonymously with Task. |
| Activity | An HSL [Block](#block) with an associated [Processing Specification](#processing-specification) represents an [Activity](#activity) to be scheduled and executed by the Scheduler and by the Executor (e.g., Pipetting Reagent). |
| Pre-Activity | A preprocessing [Activity](#activity) for another activity. Pre-activities are executed in parallel to the main-activities of a [Task](#task). |
| Post-Activity | A postprocessing [Activity](#activity) for another activity. Post-activities are executed in parallel to the main-activities of a [Task](#task). |
| Resource | Something that can perform some [Activity](#activity) or is needed for those Activities to occur, e.g., a Microlab STAR. |
| Unit | A resource is characterized by its type and the number of units it contains. Usually, each resource contains one set of units. In this case, the unit is called dedicated (dedicated instruments). If a resource contains more than one identical unit, the units are called parallel (parallel instruments). An activity that requires a resource with parallel units can be processed on any available unit. |
| Scheduling | Scheduling is the arrangement of the HSL methods to execute on a number of resources according to capacity, time, and precedence relations, and in a way that satisfies the [Optimality Criteria](#optimality-criteria). |
| Rescheduling | Dynamic scheduling of both, currently running workflows and newly requested workflows at any time. Rescheduling is the process of updating an existing schedule in response to disruptions. Disruptions (rescheduling factors) comprise:    - machine failure  - urgent task arrival  - task cancellation  - change in task priority  - delay in task arrival  - over or under estimation of processing times |
| Optimality Criteria | An aggregation of elementary objective criteria, e.g., minimization of the maximum execution time. |
| Block | A group of HSL statements enclosed in curly braces ({ }). |
| Processing Specification | A specification of the estimated duration and the resources required to perform an [Activity](#activity). |
| Gantt Chart | Schedules can be represented by Gantt charts (resource-oriented or task-oriented), as shown below. |
| RGB | The Red, Green, and Blue color space. |
| Syntax Error | An error, that occurs, when an HSL program is translated. Syntax errors are collected during the translation and reported in a summary. An HSL program, that contains syntax errors can not be executed. Examples: falsely written keywords, missing right parenthesis. |
| Scheduling Error | An error, that occurs, when an HSL program is scheduled. Scheduling errors are collected during the scheduling and reported in a summary. An HSL program, that contains scheduling errors can not be executed. Examples: Single steps outside of an [Activity](#activity), an Activity in a workflow definition, a cycle in the [Task Graph](#task-graph). |
| Execution Error,  Runtime Error | An error, that occurs, when an HSL program is executed. In the case of a runtime error the control of the program goes to an exception Handler. Examples: failed step execution, wrong type for an operation. |
| Task Graph | A set of nodes and directed arcs. The nodes represent the [Tasks](#task) and the directed arcs the precedence relations between the tasks. A weight is associated with each arc representing the time span between the two consecutive tasks. |
| Activity Graph | A set of nodes and directed arcs. The nodes represent the [Activities](#activity) and the directed arcs the precedence relations between the activities. A weight is associated with each arc representing the time span between the two consecutive activities. |

Task-oriented Gantt chart:

![](../image/TaskOrientedGanttChart.bmp)

Resource-oriented Gantt chart:

![](../image/ResourceOrientedGanttChart.bmp)

---

## Scheduling Concept

A scheduler must be able to schedule a [workflow](#workflow) of a system based on the current conditions and requests of the system and its [resources](#resource). A workflow is a single instance of one or more [methods](#method) that have been requested to run. The resources of a system include both the samples being processed and the instruments available to handle the workflow. A dynamic scheduler must also be able to reschedule both currently running workflows and newly requested workflows at any time.

The HxStandardLanguage component provides a Scheduler for workflows defined in HSL. The objective of the Scheduler is to minimize the maximum execution time of a set of methods to be executed on a number of resources and submitted to capacity, time, and precedence relations. HSL allows the application programs to define and manipulate the following scheduling objects:

- [Workflows](#workflow-relevant-data)
- [Resources](#resource-relevant-data)
- [Activities](#activity-relevant-data)

HSL provides scheduling objects and functions that method programmers can embed in their application program. The application program can define a scheduling problem (resource and workflow definition) and execute it by using the scheduling objects and functions provided by HSL.

The method programmer is responsible to define the resources, the workflow, and the [processing specification](#processing-specification) of the [activities](#activity) to be scheduled. The activities, an HSL block with an associated processing specification, build the basic scheduling units. An activity may reference zero or more low single steps of the commands involved in the workflow.

### Best Practices

Tips for effective scheduling:

- Keep the resource model as simple as possible
- Proceed from a simple resource model to a more refined resource model
- Avoid scheduling high capacity resources that never reach their maximum occupation (e.g., a Cytomat Incubator)
- Always compare the schedule results after a modification
- Define as few activities as possible — remove succeeding activities requiring identical resources
- Whenever possible, insert start-start-dependencies between the tasks
- Try to get a stair of tasks as regular as possible by increasing the delay between succeeding tasks and/or by increasing the duration of some specific activities
- For a cyclic reschedule at runtime, keep the number of tasks that are scheduled but not yet started as minimal as possible
- Write tasks (methods) that perform a complete process for one single entity like one probe, one plate, one batch, etc.

---

## Scheduling Phases

Three phases are distinguished during the scheduling of an HSL [workflow](#workflow). In a first phase, the Scheduler walks over the syntax trees built by the Parser. During the syntax tree walking the Scheduler constructs an [activity graph](#activity-graph). The activity graph built during this phase is a non-editable simple graph of plannable nodes. The graph contains only time and precedence constraints specified by the methods in the workflow. The graph contains no resource constraints. In a second phase, the Scheduler arranges the activities of the methods by inserting [resource](#resource) constraints into the graph in a way that fulfils the [optimality criteria](#optimality-criteria). In the third phase the Scheduler controls the workflow as described in [Workflow Control](#workflow-control).

![](../image/SchedulingPhases.bmp)

---

## Workflow Planning

During the planning phase the Scheduler walks over the syntax trees built by the Parser and breaks down the methods in the workflow into tasks and activities. The time estimates for these activities are then determined, and an activity graph is constructed with each of its nodes representing an activity. The graph gives a representation of the interdependencies between the tasks and activities of the execution of the workflow.

![](../image/WorkflowPlanning.bmp)

---

## Workflow Scheduling

The objective of the scheduling phase is to arrange the tasks and activities of the workflow in a way that fulfills the [optimality criteria](#optimality-criteria), and to construct a time schedule showing the start and finish time for each activity. The basic scheduling decision is to order the [activities](#activity-relevant-data) on each [resource](#resource-relevant-data), i.e., to fix the precedence relations between the activities.

![](../image/WorkflowScheduling.bmp)

---

## Workflow Relevant Data

The [workflow](#workflow) definition represents a workflow in HSL in a form that allows scheduling by the Scheduler. The workflow definition consists of a set of [methods](#method) and their precedence relations, criteria to indicate the earliest start of the methods, and information about the [resources](#resource-relevant-data), such as available and requested resources etc.

An HSL program can have, at most, one workflow (i.e., one function specified with the keyword workflow). If defined, the workflow represents the start and the end of the HSL program. It doesn't accept arguments and can't be called from the program. A return statement in the workflow terminates the program and waits until all runnable tasks have completed. The definition of a workflow in an HSL program causes the Scheduler to be invoked automatically at runtime. Workflows support error handlers and abort handlers in the same way as methods and functions do.

### Workflow definition syntax

HSL has three callable unit types, each with a specific purpose:

| Keyword | Purpose | Can be entry point? |
|---------|---------|---------------------|
| `workflow` | Orchestrates multiple methods with scheduling | Yes (automatic) |
| `method` | Standalone executable unit | Yes (`Main`) |
| `function` | Reusable code block | No |

**Basic workflow syntax:**
```csharp
workflow MyWorkflow()
{
    // Register and activate methods here
}
```

### Workflow Functions

- [RegisterMethod( )](#registermethod)
- [ActivateAt( )](#activateat)
- [ActivateDelay( )](#activatedelay)
- [ActivateAfter( )](#activateafter)
- [ActivateBefore( )](#activatebefore)

Before activating methods in a workflow, the methods must be registered together with their actual parameter values. This operation is a call to the built-in registration function:

| ``` RegisterMethod( ``` | ``` someMethod, ``` | ``` // [in]: file name of method to be registered ``` |
| --- | --- | --- |
|  | ``` someMethodViewName, ``` | ``` // [in]: view name of method to be registered ``` |
|  | ``` someMethodId, ``` | ``` // [out] resp. [in]: ID of registered method ``` |
|  | ``` [,...]); ``` | ``` // [in], [out] or [in/out]: params of the method to be registered ``` |

#### RegisterMethod Parameters

| Name | [Direction] Type | Description |
| --- | --- | --- |
| someMethod | [in] string | The file name of the method to be registered. The file name can be relative or absolute. The file specified is searched in the following directories in the following sequence:  1) in the same directory of the file that contains the call to the built-in registration function  2) in the directory that is listed under the registry key Methods  3) in the directory that is listed under the registry key Library  4) in the directories that are listed in the PATH environment variable. Remark If the parameter someMethodId specifies an already registered method, this parameter is ignored in [Scheduling Phase III](#scheduling-phases) (controlling). |
| someMethodViewName | [in] string | The view name of the method to be registered. Used in views. Remark If the parameter someMethodId specifies an already registered method, this parameter is ignored in [Scheduling Phase III](#scheduling-phases) (Controlling). |
| someMethodId | [out] integer      [in] integer  [out] integer | The direction and meaning of this parameter depends on the [scheduling phases](#scheduling-phases) as follows: Phase I: Planning If the function succeeds, a unique identifier (integer; > 0) of the registered method is returned via this parameter. Phase III: Controlling [in] The unique identifier of the registered method returned via this parameter during the [Scheduling Phase I](#scheduling-phases) (Planning). This is especially useful to bind a new parameter set to an already registered method at runtime. The parameters someMethod and someMethodViewName are ignored in this case (--> pass empty strings).  [out] If the function succeeds, a unique identifier (integer; > 0) of the registered method is returned via this parameter. Remark Because scheduling is divided into three phases -- Planning, Scheduling, and Controlling ([scheduling phases](#scheduling-phases)), the Scheduler requires this parameter to be declared at global scope if a task is scheduled in the Controlling phase, which uses a method registered in the Planning phase. |
| [,...] | [in, optional] \*,  [out, optional] \*,  [in/out, optional] \* | Zero or more arguments to be passed from the workflow to the method to be activated (\* = any built-in type). Remarks 1) If an argument must be passed by a variable, the variable must be declared in the global scope.  2) Each of the arguments are passed twice to the method, the first time in the [Scheduling Phase I](#scheduling-phases) (Planning) and the second time in  [Scheduling Phase III](#scheduling-phases) (Controlling). |

#### RegisterMethod Return

Non-zero if the function succeeds; otherwise zero (0).

#### RegisterMethod Description

The built-in registration function registers a method together with its actual parameter values for subsequent use in calls to one of the built-in activation functions (see below). The same method can be registered more than once. This is especially useful to bind multiple parameter sets to the same method.

#### RegisterMethod Example

```csharp
scheduleronly
{
    // Register HCV methods parametrized by a reagent volume (20 or 50)
    RegisterMethod("HCVMethod.hsl", "HCV Method, vol = 20 ul",hcv20MethodId, 20);
    RegisterMethod("HCVMethod.hsl", "HCV Method, vol = 50 ul", hcv50MethodId, 50);
}
//...
executoronly
{
    // Re-Register HCV methods parametrized by a new reagent volume (40 or 100)
    RegisterMethod("", "", hcv20MethodId, 40);  // param 1 and 2 ignored
    RegisterMethod("", "", hcv50MethodId, 100); // param 1 and 2 ignored
}
```

The basic operation on the registered methods in a workflow is activation, which schedules a method to become active at a certain time. This operation is a call to one of the built-in activation functions:

| ``` ActivateAt( ``` | ``` YYYY, ``` | ``` // [in]: year (integer) ``` |
| --- | --- | --- |
|  | ``` MM, ``` | ``` // [in]: month (integer) ``` |
|  | ``` DD, ``` | ``` // [in]: day of the month (integer) ``` |
|  | ``` hh, ``` | ``` // [in]: hour (integer) ``` |
|  | ``` mm, ``` | ``` // [in]: minute (integer) ``` |
|  | ``` ss, ``` | ``` // [in]: second (integer) ``` |
|  | ``` someMethodId, ``` | ``` // [in]: ID of registered method to be activated ``` |
|  | ``` someTaskViewName, ``` | ``` // [in]: view name of task to be activated ``` |
|  | ``` someTaskId, ``` | ``` // [out] resp. [in/out]: ID of activated method (task) ``` |
|  | ``` [,inheritCancel]); ``` | ``` // [in, optional]: cancel inheritance option ``` |
|  |  |  |
| ``` ActivateDelay( ``` | ``` somePeriod, ``` | ``` // [in]: relative time span (integer) ``` |
|  | ``` anotherTaskId, ``` | ``` // [in]: ID of already activated method (task) ``` |
|  | ``` someMethodId, ``` | ``` // [in]: ID of registered method to be activated ``` |
|  | ``` someTaskViewName, ``` | ``` // [in]: view name of task to be activated ``` |
|  | ``` someTaskId, ``` | ``` // [out] resp. [in/out]: ID of activated method (task) ``` |
|  | ``` [,inheritCancel]); ``` | ``` // [in, optional]: cancel inheritance option ``` |
|  |  |  |
| ``` ActivateAfter( ``` | ``` somePeriod, ``` | ``` // [in]: relative time span (integer) ``` |
|  | ``` anotherTaskId, ``` | ``` // [in]: ID of already activated method (task) ``` |
|  | ``` someMethodId, ``` | ``` // [in]: ID of registered method to be activated ``` |
|  | ``` someTaskViewName, ``` | ``` // [in]: view name of task to be activated ``` |
|  | ``` someTaskId, ``` | ``` // [out] resp. [in/out]: ID of activated method (task) ``` |
|  | ``` [,inheritCancel]); ``` | ``` // [in, optional]: cancel inheritance option ``` |
|  |  |  |
| ``` ActivateBefore( ``` | ``` somePeriod, ``` | ``` // [in]: relative time span (integer) ``` |
|  | ``` anotherTaskId, ``` | ``` // [in]: ID of already activated method (task) ``` |
|  | ``` someMethodId, ``` | ``` // [in]: ID of registered method to be activated ``` |
|  | ``` someTaskViewName, ``` | ``` // [in]: view name of task to be activated ``` |
|  | ``` someTaskId, ``` | ``` // [out] resp. [in/out]: ID of activated method (task) ``` |
|  | ``` [,inheritCancel]); ``` | ``` // [in, optional]: cancel inheritance option ``` |

#### Activation Parameters

| Name | [Direction] Type | Description |
| --- | --- | --- |
| YYYY,MM,DD,hh,mm,ss | [in] integer | Absolute earliest start time of the method to be activated. Remark These parameters are ignored in [Scheduling Phase III](#scheduling-phases) (controlling). |
| somePeriod | [in] integer | Earliest start time of the specified method to be activated relative to another already activated method (task) [s]. Remark This parameter is ignored in [Scheduling Phase III](#scheduling-phases) (Controlling). |
| someMethodId | [in] integer | Either the ID of a registered method to be activated, or the ID of an already activated method (task). The second case is especially useful to introduce an additional precedence relation between two already activated methods (tasks). Remark This parameter is ignored in [Scheduling Phase III](#scheduling-phases) (Controlling). |
| someTaskViewName | [in] string | The view name of the task to be activated. Used in views. Remark This parameter is ignored in [Scheduling Phase III](#scheduling-phases) (Controlling). |
| someTaskId | [out] integer        [in/out] integer | The direction and meaning of this parameter depends on the [scheduling phases](#scheduling-phases) as follows: Phase I: Planning If the function succeeds, a unique identifier (integer; > 0) of the task associated to the activated method (see built-in library functions Fork and Join) is returned via this parameter. Phase III: Controlling [in/out] This parameter is ignored in [Scheduling Phase III](#scheduling-phases) (controlling). Remark Because scheduling is divided into three phases - Planning, Scheduling and Controlling ([Scheduling phases](#scheduling-phases)) the Scheduler requires this parameter to be declared at global scope if it is used in an executoronly statement. |
| anotherTaskId | [in] integer | The ID of an already activated method (task) that is related to the method to be activated. Remarks 1) Each of the built-in activation functions returns via the parameter someTaskId a unique identifier (integer; > 0) of the task associated to the activated method.    2) Specifying the predefined HSL constant `hslSchedulingStart` as the ID of the related task in the After, Before or Delay form of the activation functions relates the method to be activated to the start time of the scheduling.        3) Specifying the predefined HSL constant hslLatestTaskStart as the ID of the related task in the Delay form of the activation functions relates the method to be activated to the start time of the latest task. If the workflow contains no tasks, `hslLatestTaskStart` defaults to `hslSchedulingStart`.        4) Specifying the predefined HSL constant `hslLatestTaskEnd` as the ID of the related task in the After form of the activation functions relates the method to be activated to the completion time of the latest task. If the workflow contains no tasks, `hslLatestTaskEnd` defaults to hslSchedulingStart.        5) This parameter is ignored in [Scheduling Phase III](#scheduling-phases) (controlling). |
| inheritCancel | [in, optional] integer | Indicates whether the new task inherits the cancel from the predecessor task. If the value of this parameter is not equal to zero (0) and if the predecessor task is canceled, the new task is canceled. If omitted, this parameter defaults to zero (0; false). Remarks 1) This parameter is a per task property, not a per precedence property.  2) This parameter is ignored in [Scheduling Phase III](#scheduling-phases) (Controlling). |

#### Activation Return

Non-zero if the function succeeds; otherwise zero (0).

#### Activation Description

The At form of the built-in activation functions specifies the earliest start of the method someMethodId by its absolute activation time. The earliest activation time is max(currentTime, someTime), where someTime = { YYYY, MM, DD, hh, mm, ss }. The scheduler configuration setting [ControlPolicy](#scheduler-configuration) has no influence on tasks activated using the At form of the built-in activation functions.

![](../image/ActivateAt.bmp)

The Delay form of the built-in activation functions specifies the earliest start of the method someMethodId by its activation time relative to the start of anotherTaskId (start-start precedence). The earliest activation time is max(currentTime, someTime + somePeriod), where someTime is the absolute activation time of anotherTaskId. Specifying `hslSchedulingStart` as the ID of the related task in the Delay form of the activation functions relates the method to be activated to the start time of the scheduling.

![](../image/ActivateDelay.bmp)

The last two forms specify the earliest start of the method someMethodId by its activation time relative to the end of anotherTaskId (end-start precedence).

The After form of the built-in activation functions specifies that someMethodId must start after anotherTaskId completed. The earliest activation time of someMethodId is max(currentTime, completionTime + somePeriod), where completionTime is the completion time of anotherTaskId.

![](../image/ActivateAfter.bmp)

The Before form of the built-in activation functions specifies that someMethodId must complete before anotherTaskId starts. The latest completion time of someMethodId is max(currentTime, someTime + somePeriod), where someTime is the activation time of anotherTaskId.

![](../image/ActivateBefore.bmp)

Scheduling always maintains the precedence relations of the methods as they are defined in the workflow. These precedence relations can be represented by an arbitrary acyclic directed graph ([task graph](#task-graph)). If the graph is not acyclic, the Scheduler reports a scheduling error.

Pre-empting a method isn't allowed, so a method can't be interrupted
while processing and resumed at a later time. Each method is executed in a
separate thread of control, and the methods in a workflow are processed in
parallel.

Because the activation functions [ActivateAt](#activateat), [ActivateDelay](#activatedelay), [ActivateAfter](#activateafter), and [ActivateBefore](#activatebefore) do not change scheduling decisions during execution time (they return non-zero for success), it is best practice to place these activation calls in a `scheduleronly` block (go to [Scheduling Flow Control](#scheduling-flow-control) for more information).

The definition files of the methods activated in a workflow must automatically be included by the Scheduler into the workflow definition file. Multiple activation of the same method requires the associated definition file to be included once per activation. To avoid name clashes in this case, the definition files must be included into different namespaces.

#### Workflow Example

```csharp
// Workflow definition
variable firstMethodId(0);
variable secondMethodId(0);
variable firstTaskId(0);
variable secondTaskId(0);
variable thirdTaskId(0);
workflow Workflow1()
{
    scheduleronly
    {
        variable year(2002), month(08), day(06), hour(10), minute(00), second(00);
        variable somePeriod(10*60);

        // Register methods
        RegisterMethod("FirstMethod.hsl", "First Method", firstMethodId);
        RegisterMethod("SecondMethod.hsl", "Second Method", secondMethodId);

        // Activate methods
        ActivateAt(year, month, day, hour, minute, second,
                firstMethodId,
                "001",
                firstTaskId);
                ActivateDelay(somePeriod,
                firstTaskId,
                secondMethodId,
                "002",
                secondTaskId);
        ActivateDelay(somePeriod,
                secondTaskId,
                secondMethodId,
                "003",
                thirdTaskId);
    }

    executoronly
    {
        // Synchronize methods
        Join(firstTaskId, hslInfinite);
        Join(secondTaskId, hslInfinite);
        Join(thirdTaskId, hslInfinite);
    }
}
```

---

## Writing Workflows

A generic HSL [workflow](#workflow) consists of three blocks of code:

 - a [scheduleronly](#scheduling-flow-control) block

 - an intermediate block

 - an [executoronly](#scheduling-flow-control) block

---

## Resource Relevant Data

A [resource](#resource) represents something that can perform some [activity](#activity) or is needed for those activities to occur, e.g., a Microlab STAR. The Scheduler needs information about the available and required resources involved in the [workflow](#workflow). That information is provided by the method programmer and is used to synchronize the activities scheduled according to the [processing specification](#processing-specification) associated with the activity. Resources are built-in HSL objects that can be declared at global or local scope. Because scheduling is divided into three [phases](#scheduling-phases) - Planning, Scheduling, and Controlling - the Scheduler requires resources to be declared at global scope. Resources have a finite capacity, are not consumable, do not have a lifetime, and cannot be aggregated.

### Resource definition syntax

Declare resources at global scope for scheduling:

```csharp
// Syntax: resource name(maxCount, color, "viewName");
resource ML_STARRes(1, hslBlack, "Microlab STAR");
```

Resources can also be declared locally within functions, but global scope is required for scheduling across multiple methods.

### Resource initializers

| Name | [Direction] Type | Description |
| --- | --- | --- |
| maxCount | [in] integer | The maximum usage count (number of identical units) for the resource. Must be greater than or equal to zero (0). |
| color | [in] integer | The color associated to the resource. Used in [Gantt-Charts](#gantt-chart). It can be one of the predefined color constants (`hslRed`, `hslGreen` etc.) or an integer number representing an [RGB](#rgb) color value. |
| viewName | [in] string | The view name of the resource. Used in Gantt-Charts. |

Objects of the type resource have pre-defined element functions. Their names are reserved.

### Resource element functions

| Type | Element function | Description |
| --- | --- | --- |
| `resource` | GetMaxCount() | Returns the maximum number of resource units (integer, constant during a run). |
|  | GetEnabledCount() | Returns the number of currently enabled resource units (integer). |
|  | GetAvailable() | Returns the number of currently available resource units (integer, numberOfAvailableUnits = numberOfActualUnits - numberOfDisabledUnits). Remark This value is not available until the workflow is executed. |
|  | GetViewName() | Returns the (user defined) view name of the resource (string). |
|  | Disable(  unit  [,cancelTaskOnDemand]) | Disables the specified unit of the resource. Parameters [in] unit  The unit of the resource to disable (integer, must be greater than or equal to 1 and less than or equal to [GetMaxCount()](#getmaxcount)).    [in, optional] cancelTaskOnDemand  Indicates whether a task that requires this unit to execute an activity should be cancelled on demand (i.e., as soon as the next activity requires this unit) or whether the activity requiring this unit should wait (integer; if zero don't cancel task, otherwise cancel task; defaults to don't cancel task). Return Non-zero if the function was successful; otherwise zero (0). Remarks 1) This is especially useful to signal a resource breakdown to the Scheduler before re-scheduling the workflow based on the new resource availability.  2) An activity that requires a disabled unit to execute can't start until the disabled unit is enabled.  3) If a task is cancelled during the transition from one activity to the next, it's not determined whether the cancel handler of the first or the second activity is executed. The cancel handler of both activities must be able to handle the cancellation of the task. |
|  | Enable(unit) | Enables the specified unit of the resource. Parameter [in] unit  The unit of the resource to be enabled (integer, must be greater than or equal to 1 and less than or equal to [GetMaxCount()](#getmaxcount)). Return Non-zero if the function was successful; otherwise zero (0). Remark This is especially useful to make a previously broken resource available again to the Scheduler before re-scheduling the workflow based on the new resource availability. |
|  | IsEnabled(unit) | Indicates whether the specified unit of the resource is enabled Parameters [in] unit  The unit of the resource (integer, must be greater than or equal to 1 and less than or equal to [GetMaxCount()](#getmaxcount)). Return Non-zero if the unit is enabled; otherwise zero (0). |
|  | DisableAll(  [cancelTaskOnDemand]) | Disables all units of the resource. Parameters [in, optional] cancelTaskOnDemand  Indicates whether a task that requires this unit to execute an activity should be cancelled or whether the activity requiring this unit should wait (integer; if zero don't cancel task, otherwise cancel task; defaults to don't cancel task). Return Non-zero if the function was successful; otherwise zero (0). |
|  | EnableAll() | Enables all units of the resource. Return Non-zero if the function was successful; otherwise zero (0). |
|  | EqualsToResource(res) | Determines whether the specified resource is equal to the current resource. Parameters [in] res  The resource to compare with the current resource. Return Non-zero if the specified resource is equal to the current resource; otherwise zero (0). |
|  | SetDistribution(  distribution  [,distributionOption]) | Specifies the distribution of the resource units that the Scheduler uses. Parameters [in] distribution  Specifies the distribution of the resource units as:     | Distribution | Description | | 0 | First fit, the Scheduler selects the first unit that fits best. | | 1 | Next fit, the Scheduler selects the next unit that fits best. | | 2 | Random fit, the Scheduler selects a random unit that fits best. |     [in] distributionOption  The meaning of this optional parameter depends of the distribution as follows:     | Distribution | Meaning | | 0 | None | | 1 | Specifies the starting value for the next fit distribution (integer, must be greater than or equal to 1 and less than or equal to [GetMaxCount()](#getmaxcount)).  Specifying zero for this parameter, draws a random starting value for the next fit distribution. | | 2 | Specifies the seed for the random fit distribution (integer, must be greater than or equal to zero).  Specifying zero for this parameter, initializes the random-number generator with a seed based on the system timer. Remark Because the random-number generator is global to all resources, the last seed specified wins. |    Return The seed that was used to initialize the random-number generator (integer). |

### Resource Example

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

---

## Dedicated Units

Usually all [resources](#resource) contain one element sets of [units](#unit). In this case the unit is called dedicated. If a resource contains more than one identical units the units are called parallel. An [activity](#activity) that requires a resource containing parallel units can be processed on any of the available units.

An activity can be dedicated to a specific unit of a resource that schedules the activity to be activated on the specified unit. This constraint can be specified by passing the specific unit in the parameter dedicatedUnits to the activity block associated to the activity (go to [Activity Relevant Data](#activity-relevant-data) for more information).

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

---

## Activity Relevant Data

An HSL block with an associated [processing specification](#processing-specification) represents an [activity](#activity) to be scheduled by the Scheduler. Activities are the basic scheduling units. The Scheduler may receive information (a processing specification) about the estimated execution time of the activities involved in the [workflow](#workflow). For this purpose, a function or method may activate itself at a later time by the execution of the passivation statement activity. This is useful to represent an activity that takes some time.

### Activity definition syntax

Activities are HSL blocks with scheduling metadata. They define what work needs to be done and what resources are required:

```csharp
// Basic activity block
activity (duration, requiredResource, count, dedicatedUnit, color, "name") 
{
    // Activity code here
}

// Activity with cancellation handler
activity (duration, resArray, countArray, unitArray, color, "name", minDur, maxPlanDur, maxExecDur)
{
    // Activity code
}
oncanceltask
{
    // Cleanup if task is cancelled
}
```

### Activity Parameters (bindings)

| Name | [Direction] Type | Description |
| --- | --- | --- |
| duration | [in] integer | The estimated time needed to execute the activity (s). |
| requiredResources[ ] | [in] array of resources or single resource | An array of resources or a single resource that are (is) needed to perform the activity. This can be an empty array or a resource containing no service units. This allows to model activities that require no resources to perform. The parameters requiredResources and requiredCounts must either both be single valued or both be an array. The arrays requiredCounts and requiredResources must have the same size. |
| requiredCounts[ ] | [in] array of integers or single integer | An array of associated usage counts or a single usage count that are (is) needed to perform the activity. This can be an empty array or a zero usage count. This allows to model activities that require no resources to perform. The parameters requiredResources and requiredCounts must either both be single valued or both be an array. The arrays requiredCounts and requiredResources must have the same size. Remarks 1) The required usage counts must have a value of zero or one.  2) For more than one unit from the same resource, repeat the resource in the array of required resources as many times as needed, each time requiring one unit. |
| dedicatedUnits[ ] | [in/out], [out] reference to array of variables or single variable | A reference to an array of variables or to a single variable to retrieve (specify) the units of the resources the activity is (must be) planned on. To avoid specifying the units of the planned resources for the activity, use an empty array or pass zero (0) as the value of the variable(s).  To specify that these activities must be planned on any other unit of any resource, pass the same (arbitrary) negative integer number as the value of the variable(s) to two or more activities within the same task.  The size of the array dedicatedUnits must be less than or equal to the size of the array requiredResources. The dedicated unit of a resource is returned as a positive integer value. Remarks 1) These values are not available until the workflow is executed.  2) The method programmer is responsible to map these logical units dedicated by the Scheduler to physical units as they are needed by the Executor. Example  | Logical unit | Physical unit | | 1 | Washer 1 | | 2 | Washer 2 | |
| color | [in] integer | The color associated to the activity. Used in Gantt views. This can be one of the predefined color constants (`hslRed`, `hslGreen` etc.) or an integer number representing an [RGB](#rgb) color value. |
| viewName | [in] string | The view name associated to the activity. Used in [Gantt-Charts](#gantt-chart). |
| minExecutedDuration | [in, optional] integer | Minimum executed duration for the activity (s; defaults to duration). Must be greater than or equal to 0 and less than or equal to duration. If specified explicitly (and not equal to `hslUseDefault`), the Scheduler monitors the minimum executed duration constraint at runtime, otherwise not. Any violation of the constraint cancels the task associated to the causing activity. |
| maxPlannedDuration | [in, optional] integer | Maximum planned duration for the activity (s; defaults to [MaxActivityDurationFactor](#scheduler-configuration) x duration). Must be greater than or equal to duration and less than or equal to infinite. This is useful to specify that the maximum duration between the start of two succeeding activities must not exceed an upper limit at schedule time. Specifying a maximum planned duration allows to fully control any critical timings inside a method and ensures repeatability for every task executing this method. For example, to add a reagent, incubate and then wash to a plate. Then, set the time for these consecutive activities to the desired time the reagent is in contact with the samples on the plate. The Scheduler does NOT monitor the maximum planned duration constraint at runtime (use parameter maxExecutedDuration instead). |
| maxExecutedDuration | [in, optional] integer | Maximum executed duration for the activity (s; defaults to [MaxActivityDurationFactor](#scheduler-configuration) x duration). Must be greater than or equal to duration and less than or equal to infinite. This is useful to specify that the maximum duration between the start of two succeeding activities must not exceed an upper limit at runtime. Specifying a maximum duration allows to fully control any critical timings inside a method and ensures repeatability for every task executing this method. For example, to add a reagent, incubate and then wash to a plate. Then, set the time for these consecutive activities to the desired time the reagent is in contact with the samples on the plate. If specified explicitly (and not equal to `hslInfinite` or `hslUseDefault`), the Scheduler monitors the maximum executed duration constraint at runtime. Any violation of the constraint cancels the task associated to the causing activity.  If maxExecutedDuration is less than maxPlannedDuration, maxPlannedDuration is set to maxExecutedDuration. |
| statisticIndex | [in, optional] integer | Specifies the index of the statistic to use to estimate the activity duration from the statistical data. Supported statistics are:     | Index | Statistic | | 0 | Don't estimate activity duration (default). | | -1 | Use arithmetic mean of measured activity durations to estimate activity duration. | | -2 | Use min of measured activity durations to estimate activity duration. | | -3 | Use max of measured activity durations to estimate activity duration. | | N | Use moving average over the last N (> 0) measured activity durations to estimate activity duration. |     Use the predefined constant hslUseDefault to specify statistic index 0. |
| activityGUID | [in, optional] string | A "globally" unique identifier (GUID) that allows the statistic to distinguish this activity from other activities (up to 255 characters; must not be empty; defaults to the view name). Use the predefined constant hslUseDefault to automatically assign the view name as a GUID to this activity. |

### Activity Description

The activity statement specifies the passage of time to execute an activity in a method on a number of resources with associated usage counts. This can correspond to a period of working or a period of waiting. Specifying an estimated execution time for an activity using the activity statement prevents the Scheduler from delving into the associated [block](#block) during the syntax tree walking (go to [scheduling phases](#scheduling-phases) for more information). If the minimum or maximum duration are not specified explicitly, they default to the duration and [MaxActivityDurationFactor](#scheduler-configuration) x duration. The activity statement has no effect at execution time, except that the parameter expressions are evaluated and the statements inside the associated block are executed. The workflow definition must not contain activity statements ([scheduling error](#scheduling-errors)).

If a cancel handler has been specified for an activity block by means of the optional oncanceltask block, program control on a cancelled task is transferred directly to the cancel handler. This is especially useful for task cleanup operations. A cancel handler may contain activity blocks. These activity blocks however, will not be scheduled until the exceptional situation when the handler is executed. The activity blocks contained in a cancel handler have higher priority when they are scheduled against the current resource occupation.

If a task gets cancelled during the transition from one activity to the next, it's not determined whether the cancel handler of the first or the second activity gets executed. The cancel handler of both activities must be able to handle the cancellation of the task.

Cancelling a task after the last activity has no effect, the task is considered as processed.

A cancelled task cannot be resumed, neither in a cancel nor in an error handler. A cancel handler will never be executed in a non-scheduled method.

In non-scheduled methods (i.e., methods not involved in a workflow), activity blocks are executed but oncanceltask blocks aren't. The same is true in abort handlers. Activities in abort handlers will not be scheduled.

If a Vector error is raised outside of an activity, the same exception handling as in non-scheduled methods are applied.

If a Vector error is raised inside of an activity the exception handling proceeds as follows:

1. If an error handler has been activated, the error handler gets executed
2. If no error handler has been activated but the activity has a cancel handler, the cancel handler gets executed if the scheduler configuration setting [ErrorPolicy](#scheduler-configuration) has been set to 0 (execute task cancel handler if an unhandled exception has been raised; default), otherwise the cancel handler will not be executed
3. If no error handler has been activated and the activity has no cancel handler, the exception is propagated back up the call stack. If the exception is unhandled, the workflow is aborted.

If two consecutive activities require the same resource, both activities are scheduled on the same resource unit. The same is true for the cancel handler activities.

### Activity Remark

Each of the parameters (bindings) of the activity statement are evaluated twice: the first time in [scheduling phase I](#scheduling-phases) (planning), and the second time in [scheduling phase III](#scheduling-phases) (controlling).

### Activity Example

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

---

## Action Relevant Data

Actions are similar to activities, but don't require resources. They represent something that takes time without needing exclusive access to equipment.

```csharp
// Basic action block
actionblock (duration, color, \"name\")\n{\n    // Action code here\n}\n\n// Action with cancellation handler\nactionblock (duration, color, \"name\", statisticIndex, \"actionGUID\")\n{\n    // Action code\n}\noncancelaction\n{\n    // Cleanup if action is cancelled\n}\n```

### Action Parameters (bindings)

| Name | [Direction] Type | Description |
| --- | --- | --- |
| duration | [in] integer | The estimated time needed to execute the action (s). |
| color | [in] integer | The color associated to the action (used in Gantt views). It can be one of the predefined color constants (hslRed, hslGreen etc.) or an integer number representing an RGB color value. |
| viewName | [in] string | The view name associated to the action. Used in Gantt views. |
| statisticIndex | [in, optional] integer | Specifies the index of the statistic to use to estimate the action duration from the statistical data. Supported statistics are:     | Index | Statistic | | 0 | Don't estimate the action duration (default). | | -1 | Use arithmetic mean of measured action durations to estimate the action duration. | | -2 | Use min of measured action durations to estimate the action duration. | | -3 | Use max of measured action durations to estimate the action duration. | | N | Use moving average over the last N (> 0) measured action durations to estimate the action duration. | |
| actionGUID | [in, optional] string | A "globally" unique identifier (GUID) that allows the statistic to distinguish this action from other actions (up to 255 characters; must not be empty; defaults to the view name). Use the predefined constant hslUseDefault to automatically assign the view name as a GUID to this action. |

### Action Description

The `actionblock` specifies the passage of time to execute a block in a method. This can correspond to a period of working or a period of waiting. Specifying an estimated execution time for an action using the `actionblock` prevents the Scheduler from delving into the associated block during the syntax tree walking (go to [scheduling phases](#scheduling-phases) for more information). The `actionblock` has no effect at execution time, except that the parameter expressions are evaluated, and the statements inside the associated block are executed. The workflow definition can't contain `actionblock`s (scheduling error).

If a cancel handler has been specified for an `actionblock` by means of the optional `oncancelaction` block, program control on an aborted method is transferred directly to the cancel handler. This is especially useful for method cleanup operations. A cancel handler may not contain `actionblock`s.

If a method gets aborted during the transition from one action to the next, it's not determined whether the cancel handler of the first or the second `actionblock`s gets executed. The cancel handler of both actions must be able to handle the cancellation of the method.

Aborting a method after the last action has no effect, the method is considered as processed.

An aborted method can resume in a cancel-handler. Resuming continues after the aborted action. A cancel handler is never executed in a non-scheduled method.

In non-scheduled methods (i.e., methods not involved in a workflow), `actionblock`s are executed, but `oncancelaction` blocks aren't. The same applies to abort handlers. Method blocks in abort handlers aren't scheduled.

If a Vector error is raised outside of a action, the same exception handling as in non-scheduled methods applies. If a Vector error is raised inside of a action the exception handling proceeds as follows:

1. If an error handler has been activated, the error handler gets executed
2. If no error handler has been activated but the action has a cancel handler, the cancel handler gets executed if the scheduler configuration setting [ErrorPolicy](#scheduler-configuration) has been set to zero (0; execute method cancel handler if an unhandled exception has been raised; default), otherwise the cancel handler will not be executed
3. If no error handler has been activated and the action has no cancel handler, the exception is propagated back up the call stack. If the exception is unhandled the workflow gets aborted.

In scheduling phase I (planning, go to [scheduling phases](#scheduling-phases) for more information), all but the `actionblock`s are ignored.

### Action Example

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

---

## Task States

Overview of the processing states of a task:

| State | Description | Visible in view data |
| --- | --- | --- |
| notScheduled | The task is not scheduled. | no |
| notSchedulable | The task is not schedulable. | yes |
| scheduled | The task is scheduled. | yes |
| running | The task is running. | yes |
| processed | The task is processed. | yes |
| cancelling | The task is cancelling. | yes |
| cancelled | The task is cancelled. | yes |
| unscheduled | The task is unscheduled. | yes |

![](../image/TaskStates.bmp)

---

## Workflow Control

An important use of the [activity graph](#activity-graph) - built by the Scheduler - occurs during the execution of the workflow. Normally, the time schedule cannot be followed exactly during the execution. As soon as a disturbance occurs in the original plan, it becomes necessary to reschedule a new time schedule for the remaining portion of the workflow.

---

## Scheduling Control

An HSL Application program must be able to either include the user at runtime to create an interactive [workflow](#workflow) or operate without a user in an automated environment.

### Schedule Statement

Activate the Scheduler at runtime to schedule a sub-workflow:

```csharp
schedule
{
    // Sub-workflow code to be scheduled
    ActivateDelay(delay, hslSchedulingStart, methodId, "000", taskId);
}
```

Or schedule all unscheduled tasks:

```csharp
schedule;  // Schedules all tasks in state notScheduled or unscheduled
```

### Remark

Any sched\_statements in an abort handler registered via [RegisterAbortHandler( )](Functions#built-in-library-functions) are ignored (i.e., additional tasks cannot be activated when a workflow is being aborted.

### Scheduling Control Example 1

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

### Reschedule Statement

```csharp
reschedule;  // Reschedule all unschedulable tasks based on current resource availability
```

This activates the Scheduler at runtime and reschedules all currently unschedulable tasks (go to [Task States](#task-states) for more information) in the workflow based on the current resource availability. This is especially useful to activate the Scheduler in an automated environment at runtime at any time to reschedule a running workflow after a resource breakdown. This statement is ignored in [scheduling phase I](#scheduling-phases) (planning). Rescheduling and unscheduling (go to [UnscheduleTask](#unscheduletask) for more information) are serialized by the system (i.e., no parallel unscheduling and scheduling).

```csharp
reschedule(taskId);  // Reschedule remaining activities of a specific running task
```

This activates the Scheduler at runtime and reschedules all activities of the specified running task (go to [Task States](#task-states) for more information) that have not yet been started. This is especially useful to activate the Scheduler in an automated environment at runtime at any time to reschedule a running task after an activity completed earlier than planned. This statement is ignored in [scheduling phase I](#scheduling-phases) (planning) and for tasks that are not running (go to [Task States](#task-states) for more information). Rescheduling and unscheduling (go to [UnscheduleTask](#unscheduletask) for more information) are serialized by the system (i.e., no parallel unscheduling and scheduling).

### Scheduling Control Example 2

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

### Scheduling Control Example 3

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

---

## Scheduling Control Directives

Control directives are used to control the scheduler.

```csharp
schedulerprompt = 0;  // 0, 1, or 2
```

| Directive | Description |
| --- | --- |
| schedulerprompt = number | Controls the dialog box prompting a security warning message before scheduling starts. The number must be one of { 0, 1, 2 }.  The control directive is ignored in all input files except the one supplied to the Executor via IHxExecute::SetInput().     | Value | Description | | 0 | A warning is displayed before scheduling starts (at edit and run time; default). | | 1 | A warning is displayed before scheduling starts in HxRun, if the simulation flag is switched off (at run time only, no warning at edit time). | | 2 | No warning is be displayed before scheduling starts (neither at edit nor at run time). | |

---

## Scheduling Flow Control

Just as the `executoronly` statement prevents the Scheduler - but not the Executor - from delving into the associated block during the syntax tree walking (go to [Scheduling Phases](#scheduling-phases) for more information), the `scheduleronly` statement prevents the Executor - but not the Scheduler - from delving into the associated block during the syntax tree walking. The `scheduleronly` statement has no effect at execution time except that the statements inside the associated block will not be executed. Consequently programming an `executoronly` block inside a `scheduleronly` block or vice versa represents a semantic error. The full HSL grammar is supported inside `scheduleronly` and `executoronly` blocks. The `executoronly` and the `scheduleronly` statement allows to separate the statements in a workflow or method into a schedulable and a executable set.

In non-scheduled methods (i.e., methods not involved in a workflow), executoronly blocks are executed, but scheduleronly blocks aren't. The same is true in abort handlers.

### Flow control syntax

Use `executoronly` and `scheduleronly` blocks to separate code for the Scheduler vs the Executor:

```csharp
scheduleonly
{
    // Only processed during scheduling phase (planning)
    // NOT executed at runtime
}

executoronly
{
    // Only processed during execution phase
    // Skipped during scheduling
}
```

---

## Constraint Monitoring

The Scheduler monitors timing constraints at runtime, if, and only if, specified explicitly in the activity statement. Any violation of the explicit constraint cancels the [task](#task) associated to the causing [activity](#activity).

### Constraint Monitoring Example 1

To specify a timing constraint for the minimum executed duration of an activity, explicitly set a value for the parameter minExecutedDuration in the [activity statement](#activity-relevant-data). In this case, the minimum executed duration is monitored, but the maximum executed duration is not.

```csharp
duration = 120 ;
minExecutedDuration = 2*duration/3 ;
activity (duration, washer, 1, dedicatedUnit, hslBlue, "Wash", minExecutedDuration)
{
    //...
}
```

### Constraint Monitoring Example 2

To specify a timing constraint for the maximum executed duration of an activity explicitly set a value for the parameter maxExecutedDuration in the [activity statement](#activity-relevant-data). In this case, the maximum executed duration is monitored, but the minimum executed duration is not.

```csharp
duration = 120 ;
maxExecutedDuration = 3*duration/2 ;
activity (duration, washer, 1, dedicatedUnit, hslBlue, "Wash", hslUseDefault, hslUseDefault, maxExecutedDuration)
{
    //...
}
```

### Constraint Monitoring Example 3

To specify a timing constraint for both, the minimum and the maximum executed duration of an activity explicitly set a value for both, the parameter minExecutedDuration and the parameter maxExecutedDuration in the [activity statement](#activity-relevant-data). In this case, both the minimum executed duration and the maximum executed duration are monitored.

```csharp
duration = 120 ;
minExecutedDuration = 2*duration/3 ;
maxExecutedDuration = 3*duration/2;
activity (duration, washer, 1, dedicatedUnit, hslBlue, "Wash", minExecutedDuration, hslUseDefault, maxExecutedDuration)
{
    //...
}
```

---

## Optimality Criteria

The objective of the Scheduler is to minimize the maximum execution time

![](../image/OptimalityCriteria.bmp)

where Ci denotes the completion time of [task](#task) i.

---

## Predefined Constants

Since the following constants are built
into HSL (i.e., it isn't necessary to explicitly define them before use).
These constants can be used anywhere in the code to represent the values
shown.

| Name | Value | Meaning |
| --- | --- | --- |
| hslWhite | 0x00ffffff | A system-defined color. |
| hslBlack | 0x00000000 | A system-defined color. |
| hslDarkGray | 0x00404040 | A system-defined color. |
| hslGray | 0x00c0c0c0 | A system-defined color. |
| hslRed | 0x000000ff | A system-defined color. |
| hslDarkRed | 0x00000080 | A system-defined color. |
| hslYellow | 0x0000ffff | A system-defined color. |
| hslDarkYellow | 0x00008080 | A system-defined color. |
| hslGreen | 0x0000ff00 | A system-defined color. |
| hslDarkGreen | 0x00008000 | A system-defined color. |
| hslCyan | 0x00ffff00 | A system-defined color. |
| hslDarkCyan | 0x00808000 | A system-defined color. |
| hslBlue | 0x00ff0000 | A system-defined color. |
| hslDarkBlue | 0x00800000 | A system-defined color. |
| hslMagenta | 0x00ff00ff | A system-defined color. |
| hslDarkMagenta | 0x00800080 | A system-defined color. |
| hslSchedulingStart | -2147483648 | Specifying the predefined HSL constant hslSchedulingStart as the ID of the related task in the [After](#activateafter), [Before](#activatebefore) or [Delay](#activatedelay) form of the task activation functions relates the method to be activated to the start time of the scheduling. |
| hslLatestTaskStart | -2147483647 | Specifying the predefined HSL constant hslLatestTaskStart as the ID of the related task in the [Delay](#activatedelay) form of the task activation functions relates the method to be activated to the start time of the latest task. If the workflow contains no tasks, hslLatestTaskStart defaults to hslSchedulingStart. |
| hslLatestTaskEnd | -2147483646 | Specifying the predefined HSL constant hslLatestTaskEnd as the ID of the related task in the [After](#activateafter) form of the task activation functions relates the method to be activated to the completion time of the latest task. If the workflow contains no tasks, hslLatestTaskEnd defaults to hslSchedulingStart. |
| hslUseDefault | -2147483648 | Use system-defaults. |
| HSL\_SCHEDULE |  | Scheduler constant, automatically defined if the Parser recognizes a [workflow definition](#workflow-relevant-data). |
| HSL\_ACTION\_METHOD |  | Scheduler constant, automatically defined if the Parser recognizes a method containing actions. |

---

## Scheduler Configuration

The Scheduler allows the following values to be configured using the built-in library functions [GetSchedulerSettings](#getschedulersettings), [SetSchedulerSettings](#setschedulersettings), [GetSchedulerSettings2](#getschedulersettings2) and [SetSchedulerSettings2](#setschedulersettings2) respectively:

| Name | Value | Type | Description |
| --- | --- | --- | --- |
| ControlCycleTime | 1000 | long | Specifies the time interval (in milliseconds) between two control cycles of the Scheduler (sensitivity to start activities). |
| ControlPolicy | 0 | long | Indicates whether it's allowed to start activities earlier than originally planned (0 = allowed, 1 = not allowed). |
| ErrorPolicy | 0 | long | Indicates whether the task cancel handler of the currently running activity should be executed if an unhandled exception (Vector Error) has been raised in the activity (0 = execute task cancel handler if an unhandled exception has been raised, 1 = don't execute task cancel handler if an unhandled exception has been raised). |
| TaskPreActivationTime | 10 | long | Specifies the time interval (in seconds) between the pre-activation and the activation of a task (if necessary), which is used to parse a new method tree for the task. |
| BranchingMode | 0 | long | Specifies the mode of the Schedulers underlying branch-and-bound algorithm     | Value | Description | | 0 | accelerated task and activity branching | | 1 | exhaustive task and activity branching | | 2 | exhaustive task branching and accelerated activity branching | | 3 | accelerated task branching and exhaustive activity branching | |
| MaxDisposableTasks | 5 | long | Specifies the maximum number of processed/cancelled tasks to preserve in the time schedule during the next (re)schedule. |
| MaxOptimizedUnits | 30 | long | Specifies the threshold at which the units of a resource are no longer optimized. Adjusting this threshold is especially useful to speed up scheduling for a resource with a high number of units. |
| MaxActivityDurationFactor | 2 | float | Specifies the default maximum planned duration factor for an activity as    MaxActivityDuration = MaxActivityDurationFactor \* ActivityDuration    Adjusting this factor is especially useful in limiting the scheduler's ability to extend the maximum planned duration of an activity. The maximum planned duration of the activities aren't monitored. The factor must be greater than or equal to 1. |
| SearchingIntervalFactor | 6 | float | Specifies the default factor for the incremental time interval where the scheduler searches a solution for a task as    SearchingInterval = SearchingIntervalFactor \* DurationOfShortestActivity |
| LogActivityDurations | 0 |  | Indicates whether to log the activity durations at runtime (integer; 0 = don't log, 1 = log; defaults to 1 = log). Logging activity durations is useful to statistically improve the time estimate of the activity durations. |
| EstimateActivityDurations | 0 |  | Indicates whether to statistically improve the time estimate of the activity durations at runtime (integer; 0 = don't improve time estimate, 1 = improve time estimate; defaults to 1 = improve time estimate). |
| ProgressChangedInterval | 1000 | long | Specifies the time interval (in milliseconds) at which progress changed events are fired during scheduling. |
| ShowTaskDialog | 1 | long | Indicates whether to show the task dialog during workflow execution (0 = don't show, 1 = show; defaults to 1 = show). |
| TimeScaleFactor | 1.0 | float | The time scale factor for simulation mode. When simulation is on, this scales task dependencies and activity durations. Can be adjusted using GetTimeScaleFactor() and SetTimeScaleFactor(). |

---

## Library Functions

Library functions are pre-defined. Their names are reserved. Library functions are:

| Function | Description |
| --- | --- |
| GetTaskIds(  taskStatus,  taskIdArray) | The GetTaskIds function retrieves the identifiers of all tasks with the specified status. Parameters [in] taskStatus  Task status (0 = all task statuses)     | Status | Description | | 1 | The task is not scheduled. | | 2 | The task is not schedulable. | | 3 | The task is scheduled. | | 4 | The task is running. | | 5 | The task is canceling. | | 6 | The task is canceled. | | 7 | The task is processed. |     [in/out] taskIdArray  Array of variables to retrieve the identifiers of all tasks with the given status. Return Non-zero if the function succeeds; otherwise zero (0). |
| GetCurrentTaskId( ) | The GetCurrentTaskId function retrieves the identifier of the current task. Return A positive integer value if there is a current task, zero if there is no current task. |
| GetCurrentTaskViewName( ) | The GetCurrentTaskViewName function retrieves the view name of the current task. Return The view name of the current task if there is a current task, an empty string if there is no current task. |
| GetTaskViewName(taskId) | The GetTaskViewName function retrieves the view name of the specified task. Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data) . Return If the specified task exists, the view name of the specified task, otherwise an empty string. |
| GetMethodViewName(taskId) | The GetMethodViewName function retrieves the view name of the method associated to the specified task. Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data). Return If the specified task exists, the view name of the method associated to the specified task, otherwise an empty string. |
| GetCurrentActivityViewName() | The GetCurrentActivityViewName function retrieves the view name of the current activity of the current task. Remark This function should only be called within activity blocks. Return The view name of the current activity if there is a current activity, an empty string if there is no current activity. |
| GetCurrentActivityDuration() | The GetCurrentActivityDuration function retrieves the ideal duration of the current activity of the current task.       Remark This function should only be called within activity blocks. Return The ideal duration (in seconds) of the current activity if there is a current activity, -1 if there is no current activity. |
| GetCurrentActivityPlannedDuration() | The GetCurrentActivityPlannedDuration function retrieves the planned duration of the current activity of the current task.       Remark This function should only be called within activity blocks. Return The planned duration (in seconds) of the current activity if there is a current activity, -1 if there is no current activity. |
| GetCancelledActivityViewName(taskId) | The GetCancelledActivityViewName function retrieves the view name of the canceled activity of the specified task. Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data). Return If the specified task exists and has been canceled, the view name of the canceled activity of the specified task, otherwise an empty string. |
| GetWorkflowFileName() | The GetWorkflowFileName function retrieves the path and name of the topmost HSL source file that includes the current HSL source file. Usually, this is the name of the file containing the workflow. |
| TaskIsCancelable(taskId) | Returns whether the task with the specified ID is cancelable. A task is then cancelable if the run state of the Executor is initialized or running and if the processing state of the task (go to [Task States](#task-states) for more information) is running or is scheduled. Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data). Return Non-zero if the task is cancelable; otherwise zero (0). Remark The function must not be used in connection with actions. |
| CancelTask(taskId) | Cancels the processing of the specified task. The task must be cancelable (see function [TaskIsCancelable()](#taskiscancelable)). The task is canceled before it executes the next statement in an activity. That means outstanding blocking calls as for example instrument low-level steps cannot be canceled immediately. The processing state of a canceled task changes first to canceling and then canceled. All planned resources of a canceled task are released. A canceled task will not be removed neither from the task graph nor from the activity graph. A canceled task will further be returned in any view data.If a cancel handler has been specified for the activity block currently being executed (go to [Activity Relevant Data](#activity-relevant-data) for more information), program control on a canceled task is transferred directly to the cancel handler. This is especially useful for task cleanup operations. A canceled task cannot be resumed, neither in a cancel nor in an error handler.  If a task gets canceled during the transition from one activity to the next, it's not determined whether the cancel handler of the first or the second activity gets executed. The cancel handler of both activities must be able to handle the cancellation of the task.  Canceling a task after the last activity has no effect; the task is considered processed. Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data). Specifying 0 for this parameter cancels all currently cancelable tasks. Return Non-zero if the task has been canceled; otherwise zero (0). Remark The function must not be used in connection with actions. |
| TaskIsUnschedulable(taskId) | Returns whether the task with the specified ID is unschedulable. A task is then unschedulable if its processing state (go to [Task States](#task-states) for more information) is scheduled. Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data). Return Non-zero if the task is unschedulable; otherwise zero (0). Remark The function must not be used in connection with actions. |
| UnscheduleTask(  taskId,  removeTask) | Unschedules the specified task. The task must be unschedulable (see [TaskIsUnschedulable()](#taskisunschedulable) function). Unscheduling a task unschedules all successors of the specified task in the task graph. All planned resources of an unscheduled task are released. Unscheduling and scheduling are serialized by the system (→ no parallel unscheduling and scheduling). Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data). Specifying 0 for this parameter unschedules all currently unschedulable tasks.    [in] removeTask  Specifies whether to remove the task and its activities from the task and the activity graph respectively. Return Non-zero if the task has been unscheduled; otherwise zero (0). Remark The function must not be used in connection with actions. |
| GetTaskStatus(taskId) | The GetTaskStatus function retrieves the status of the specified task. Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data). Return If the specified task exists, the status of the specified task (see below) is displayed; otherwise, zero (0) is displayed.     | Status | Description | | 1 | The task is not scheduled. | | 2 | The task is not schedulable. | | 3 | The task is scheduled. | | 4 | The task is running. | | 5 | The task is canceling. | | 6 | The task is canceled. | | 7 | The task is processed. | | 8 | The task is unscheduled. | |
| GetTaskCancelReason(taskId) | The GetTaskCancelReason function retrieves the reason why the specified task has been canceled. Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data). Return If the specified task exists and has been canceled, the reason for the cancellation is displayed; otherwise, zero (0) is displayed.     | Reason | Description | | 0 | The task was not found or has not been canceled. | | 1 | The task has been canceled by the user. | | 2 | The task has been canceled by the method. | | 3 | The task has been canceled by the system. | | 4 | The task has been canceled because of a constraint violation. | | 5 | The task has been canceled because it was no longer schedulable. | | 6 | The task has been canceled because it was no longer executable. | | 7 | The task inherited the cancel from its predecessor. | |
| ValidateTaskResources(taskId) | The ValidateTaskResources function ensures that the resources associated to the activities of the specified task are all enabled. The task must be runnable (i.e., running or scheduled), and only activities of the task that have not yet started are taken into account. Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data). Return Non-zero if all resources associated to the activities of the specified task are enabled; otherwise zero (0; i.e., the task is not runnable or not all resources associated with the activities of the task are enabled). |
| GetMethodProperties(  methodId,  isVisible) | The GetMethodProperties function gets the properties that specify the behavior of a registered method. Parameters [in] methodId  The ID of the registered method as returned by the register function [RegisterMethod()](#registermethod).    [out] isVisible  Specifies whether the registered method with the specified ID is visible via the user interface function (default is "true"). Return Non-zero if the function succeeds; otherwise zero (0). |
| SetMethodProperties(  methodId,  isVisible) | The SetMethodProperties function sets the properties that modify the behavior of a registered method. Parameters [in] methodId  The ID of the registered method as returned by the register function [RegisterMethod()](#registermethod).    [in] isVisible  Specifies whether the registered method with the specified ID is visible via the user interface function (default is "true"). Return Non-zero if the function succeeds; otherwise zero (0). Remark The function must not be used in connection with actions. |
| SetTaskProperties(  taskId,  isUnschedulable,  isCancelable) | The SetTaskProperties function sets the properties that modify the behavior of a scheduled task. Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data).    [in] isUnschedulable  Specifies whether the task with the specified ID is unschedulable via the interface functions IHxSchedule::TaskIsUnschedulable() or IHxSchedule::UnscheduleTask() (default is "true").    [in] isCancelable  Specifies whether the task with the specified ID is cancelable via the interface functions IHxSchedule::TaskIsCancelable() or IHxSchedule::CancelTask() (default is "true"). Return Non-zero if the function succeeds; otherwise zero (0). Remark Note that setting the task properties using the SetTaskProperties function doesn't influence the return values of the built-in HSL library functions [TaskIsUnschedulable()](#taskisunschedulable), [UnscheduleTask()](#unscheduletask), TaskIsCancelable(), and CancelTask().    The function must not be used in connection with actions. |
| SetTaskViewName(  taskId,  taskViewName) | The SetTaskViewName function sets the view name of the specified task. Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data).    [in] taskViewName  The view name of the task (string). Return Non-zero if the function succeeds; otherwise zero (0). |
| EnableReschedule() | Enables the reschedule-statement if it's triggered by the interface function IHxSchedule::Schedule(). Remark Note that the EnableReschedule function doesn't influence the behavior of the reschedule-statement if it's triggered by the workflow definition.    The function must not be used in connection with actions. |
| DisableReschedule() | Disables the reschedule-statement if it's triggered by the interface function IHxSchedule::Schedule(). Remark Note that the DisableReschedule function doesn't influence the behavior of the reschedule-statement if it's triggered by the workflow definition. |
| RescheduleIsEnabled() | Indicates whether the reschedule-statement is enabled if it's triggered by the interface function IHxSchedule::Schedule() (defaults to hslTrue = enabled). Remark Note that the RescheduleIsEnabled function doesn't reflect the behavior of the reschedule-statement if it's triggered by the workflow definition. |
| GetSchedulerSettings(  controlCycleTime, taskPreActivationTime,  controlPolicy,  errorPolicy,  branchingMode, maxDisposableTasks,  maxOptimizedUnits,  maxActivityDurationFactor,  searchingIntervalFactor) | The GetSchedulerSettings function retrieves the current Scheduler control settings. This is especially useful to configure the Scheduler control settings on a per method level using the SetSchedulerSettings function. Parameters [out] controlCycleTime  Specifies the time interval (in milliseconds) between two control cycles of the Scheduler (sensitivity to start activities; integer; defaults to 1000 milliseconds).    [out] taskPreActivationTime  Specifies the time interval (in seconds) between the pre-activation and the activation of a task (if necessary, used to parse a new method tree for the task; integer; defaults to 10 seconds).    [out] controlPolicy  Indicates whether activities can start earlier than originally planned (0 = allowed, 1 = not allowed; defaults to 0 = allowed)    [out] errorPolicy  Indicates whether the task cancel handler of the currently running activity should be executed if an unhandled exception (Vector Error) has been raised in the activity (0 = execute task cancel handler if an unhandled exception has been raised, 1 = don't execute task cancel handler if an unhandled exception has been raised).    [out] branchingMode  Specifies the mode of the Schedulers underlying branch-and-bound algorithm (0 = accelerated, 1 = exhaustive; defaults to 0 = accelerated).    [out] maxDisposableTasks  Specifies the maximum number of processed/canceled tasks to preserve in the time schedule during the next (re)schedule (integer; defaults to 5).    [out] maxOptimizedUnits  Specifies the threshold at which the units of a resource are no longer optimized (integer; defaults to 30). Adjusting this threshold is especially useful to speed up scheduling for a resource with a high number of units.    [out] maxActivityDurationFactor  Specifies the default maximum planned duration for an activity as    MaxActivityDuration = maxActivityDurationFactor \* ActivityDuration    (float; must be greater than or equal to 1; defaults to 2). Adjusting this factor is especially useful in limiting the scheduler's ability to extend the maximum planned duration of an activity. The maximum planned duration of the activities aren't monitored.    [out] searchingIntervalFactor  Specifies the default factor for the incremental time interval where the scheduler searches a solution for a task as    SearchingInterval = SearchingIntervalFactor \* DurationOfShortestActivity    (float; must be greater than or equal to 1; defaults to 6). Increasing this factor may speed up scheduling if the tasks contain long activities. |
| SetSchedulerSettings(  controlCycleTime, taskPreActivationTime,  controlPolicy,  errorPolicy,  branchingMode, maxDisposableTasks,  maxOptimizedUnits,  maxActivityDurationFactor,  searchingIntervalFactor) | The SetSchedulerSettings function sets the current Scheduler control settings. This is especially useful to configure the Scheduler control settings on a per method level. Parameters [in] controlCycleTime  Specifies the time interval (in milliseconds) between two control cycles of the Scheduler (sensitivity to start activities; integer; defaults to 1000 milliseconds).    [in] taskPreActivationTime  Specifies the time interval (in seconds) between the pre-activation and the activation of a task (if necessary), which is used to parse a new method tree for the task (integer; defaults to 10 seconds).    [in] controlPolicy  Indicates whether activities can start earlier than originally planned (0 = allowed, 1 = not allowed; defaults to 0 = allowed)    [in] errorPolicy  Indicates whether the task cancel handler of the currently running activity should be executed if an unhandled exception (Vector Error) has been raised in the activity (0 = execute task cancel handler if an unhandled exception has been raised, 1 = don't execute task cancel handler if an unhandled exception has been raised; defaults to 0).    [in] branchingMode  Specifies the mode of the Schedulers underlying branch-and-bound algorithm (0 = accelerated, 1 = exhaustive; defaults to 0 = accelerated).    [in] maxDisposableTasks  Specifies the maximum number of processed/canceled tasks to preserve in the time schedule during the next (re)schedule (integer; defaults to 5).    [in] maxOptimizedUnits  Specifies the threshold at which the units of a resource are no longer optimized (integer; defaults to 30). Adjusting this threshold is especially useful to speed up scheduling for a resource with a high number of units.    [in] maxActivityDurationFactor  Specifies the default maximum planned duration for an activity as    MaxActivityDuration = maxActivityDurationFactor \* ActivityDuration    (float; must be greater than or equal to 1; defaults to 2). Adjusting this factor is especially useful in limiting the scheduler's ability to extend the maximum planned duration of an activity. The maximum planned duration of the activities aren't monitored.    [in] searchingIntervalFactor  Specifies the default factor for the incremental time interval where the scheduler searches a solution for a task as    SearchingInterval = SearchingIntervalFactor \* DurationOfShortestActivity    (float; must be greater than or equal to 1; defaults to 6). Increasing this factor may speed up scheduling if the tasks contain long activities. |
| GetSchedulerSettings2(  logActivityDurations,  estimateActivityDurations) | The GetSchedulerSettings2 function retrieves the current Scheduler activity logging settings. Parameters [out] logActivityDurations  Indicates whether to log the activity durations at runtime (integer; 0 = don't log, 1 = log; defaults to 1 = log). Logging activity durations is useful to statistically improve the time estimate of the activity durations.    [out] estimateActivityDurations  Indicates whether to statistically improve the time estimate of the activity durations at runtime (integer; 0 = don't improve time estimate, 1 = improve time estimate; defaults to 1 = improve time estimate). Remarks Activity logging will always be disabled if simulation is switched on. |
| SetSchedulerSettings2(  logActivityDurations,  estimateActivityDurations) | The SetSchedulerSettings function sets the current Scheduler activity logging settings. Parameters [in] logActivityDurations  Indicates whether to log the activity durations at runtime (integer; 0 = don't log, 1 = log; defaults to 1 = log). Logging activity durations is useful to statistically improve the time estimate of the activity durations.    [in] estimateActivityDurations  Indicates whether to statistically improve the time estimate of the activity durations at runtime (integer; 0 = don't improve time estimate, 1 = improve time estimate; defaults to 1 = improve time estimate). Remarks Activity logging will always be disabled if simulation is switched on. |
| GetRunState() | The GetRunState function returns the current state for the run execution. Possible values are     | State | Description | | 1 | Scheduling, the workflow has not yet been started. | | 2 | Executing, the workflow / method is being executed. | |
| SetTaskDescription(  taskId,  description) | The SetTaskDescription function sets the description of the specified task (displayed in views). Parameters [in] taskId  The ID of the task as returned by one of the functions [GetCurrentTaskId()](#getcurrenttaskid) or [ActivateXxx()](#workflow-relevant-data).    [in] description  The description (string). Return Non-zero if the function succeeds; otherwise zero (0). |
| SetCurrentActivityDescription(  description) | The SetCurrentActivityDescription function sets the description of the current activity of the calling task (displayed in views). Parameters [in] description  The description (string). Return Non-zero if the function succeeds; otherwise zero (0). |
| GetEstimatedActivityDuration(  activityGUID,  statisticIndex) | The GetEstimatedActivityDuration function returns the statistical time estimate for the duration of an activity. Parameters [in] activityGUID  The "globally" unique identifier (GUID) that identifies the activity in the log data (go to [Activity Relevant Data](#activity-relevant-data) for more information).    [in] statisticIndex  Specifies the index of the statistic to use to estimate the activity duration from the statistical data. Supported statistics are:     | Index | Statistic | | -1 | Use arithmetic mean to estimate activity duration. | | -2 | Use min to estimate activity duration. | | -3 | Use max to estimate activity duration. | | N | Use moving average over the last N (> 0) measured activity durations to estimate activity duration. |  Return The statistical time estimate for the duration of the activity if the function succeeds (integer; in seconds), otherwise -1 (i.e., there are no data available or the specified activity was not found). Remarks Statistical data must have been recorded prior to use this function. Use function [SetSchedulerSettings2( )](#setschedulersettings2) to enable activity duration logging. |
| ResetActivityDurationLog(  activityGUID,  recordsAffected) | The ResetActivityDurationLog function resets the log data for a specific activity or for all activities respectively. Parameters [in] activityGUID  The "globally" unique identifier (GUID) that identifies the activity in the log data (string). Supply an empty string to reset the log data for all activities.    [out] recordsAffected  A variable to retrieve the number of records that the operation affected. Return Non-zero if the function succeeds; otherwise zero (0; i.e., the specified activity was not found). |
| PreActivity(  someFunctionName,  [,...]) | The PreActivity function specifies a preprocessing activity for another activity. Pre-activities are executed in parallel to the (main) activities of a task.       Parameters [in] someFunctionName  The name of the function that implements the pre-activity (string).    [in, optional], [out, optional] or [in/out, optional] [,...]  Zero or more arguments to be passed from the workflow to the function that implements the pre-activity (\* = any built-in type). Return Non-zero if the function succeeds; otherwise zero (0). Remarks  * The function that implements the pre-activity is executed in   a newly created temporary thread of control. * If an argument must be passed by a variable to function that implements the pre-activity, the variable must be declared in the global scope. * Each of the arguments are passed twice to the function that implements   the pre-activity: the first time in the [scheduling phase I](#scheduling-phases)   (planning), and the second time in [scheduling   phase III](#scheduling-phases) (controlling). * The function must not be used in connection with actions. |
| PostActivity(  someFunctionName,  [,...]) | The PostActivity function specifies a postprocessing activity for another activity. Post-activities are executed in parallel to the (main) activities of a task.       Parameters [in] someFunctionName  The name of the function that implements the post-activity (string).    [in, optional], [out, optional] or [in/out, optional] [,...]  Zero or more arguments to be passed from the workflow to the function that implements the post-activity (\* = any built-in type). Return Non-zero if the function succeeds; otherwise zero (0). Remarks  * The function that implements the post-activity is executed in a newly created temporary thread of control. * If an argument must be passed by a variable to function that implements the post-activity, the variable must be declared in the global scope. * Each of the arguments are passed twice to the function that implements the post-activity:   the first time in the [scheduling phase I](#scheduling-phases) (planning), and   the second time in [scheduling phase III](#scheduling-phases) (controlling). * The function must not be used in connection with actions. |

---

## Errors

### Scheduling Errors

A scheduling error is an error, that occurs, when an HSL program is scheduled. Scheduling errors are collected during the scheduling and reported in a summary. An HSL program, that contains scheduling errors can not be executed. The characters %s represent parameters, which are replaced by names of variables, by a single character or by a character string.

#### Overview scheduling errors

| Error code | Description |
| --- | --- |
| 2000 | no scheduler |
| 2001 | unable to register method %s |
| 2002 | the variable '%s' must be declared at global scope |
| 2003 | the scheduler prompt has already been set |
| 2004 | argument %s must be a constant number |
| 2005 | argument %s must be a constant string |
| 2006 | activities and actions must not be mixed |
| 2007 | method must not contain actions |

### Runtime Errors

| Error Name | Description | Example |
| --- | --- | --- |
| Action mismatch | The executor detected at the specified line an action mismatch, i.e., either an action has been scheduled but not executed or an action that has not been scheduled is tried to execute. | ```csharp if (0 == 1) {     actionblock(...)     {         // ...     } } actionblock(...)                 // error 0xa2230050 : action mismatch {     // ... } ``` |
| Activity mismatch | The executor detected at the specified line an activity mismatch (i.e., either an activity has been scheduled but not executed or an activity that has not been scheduled is trying to execute). | ```csharp scheduleronly {     ativity(...)     {         // ...     } } ativity(...) {     // ... } ``` |
| Dependencies not mutable | The dependencies of a scheduled task are immutable and cannot be changed. | ```csharp executoronly {     schedule     {         ActivateDelay( 0, hslSchedulingStart, methodHandle1, "Task 1", taskHandle1);         ActivateDelay( 0, hslSchedulingStart, methodHandle2, "Task 2", taskHandle2);     }      //...      schedule     {         ActivateDelay( 0, taskHandle1, taskHandle2, "Task 2", taskHandle2);         // error 0xa123004a : the dependencies of a scheduled task are immutable and cannot be changed     } } ``` |
| Invalid method or task id | The scheduler/executor detected at the specified line an invalid method or task identifier. | ```csharp workflow W() {     variable methodHandle(0);     variable taskHandle(0);     ActivateDelay(0, hslSchedulingStart, methodHandle, "Task 1", taskHandle);     // error 0xa2230043 : the method or task identifier is invalid } ``` |
| Must not contain actions | The scheduler detected at the specified line an action that cannot be assigned to a method (e.g., an action defined in the workflow). | ```csharp workflow W() {     //...      actionblock (10, hslRed, "Action 1")     {         //...     }     // error 0xa2230051 : workflow must not contain actions } ``` |
| Must not contain activities | The scheduler detected at the specified line an activity that cannot be assigned to a task (e.g., an activity defined in the workflow). | ```csharp workflow W() {     //...      activity (10, requiredResources, requiredCounts, dedicatedUnits, hslRed, "Activity 1")     {         //...     }     // error 0xa1230048 : workflow must not contain activities } ``` |
| No method | The method definition file supplied to the [RegisterMethod()](#registermethod) function does not contain a method entry point. | ```csharp workflow W() {     variable methodHandle(0);     variable taskHandle(0);      RegisterMethod("HSLMthLib.hsl", "Method 1", methodHandle);     ActivateDelay(0, hslSchedulingStart, methodHandle, "Task 1", taskHandle);     // error 0xa2230045 : no method found in method definition file     // C:\Program Files\Hamilton\Library\HSLMthLib.hsl' } ``` |
| Pre post activity mismatch | The executor detected at the specified line a pre post activity mismatch. |  |
| Resource out of units | The resource ran out of units during scheduling. Reduce the number of required units of the affected resource. | ```csharp global resource myResource(1, hslRed, "My resource");  method M() {     resource requiredResources[];     variable requiredCounts[];     variable dedicatedUnits[];      //...      dedicatedUnits.SetSize(0);     requiredResources.SetSize(2); requiredCounts.SetSize(2);     requiredResources.SetAt(0, myResource); requiredCounts.SetAt(0, 1);     requiredResources.SetAt(1, myResource); requiredCounts.SetAt(1, 1);     activity (60, requiredResources, requiredCounts, dedicatedUnits, hslRed, "My activity")     {     }     // error 0xa1230047: resource out of units } ``` |
| Task cancelled | The specified task has been cancelled by the scheduler / executor. | ```csharp method M() {     //...      activity (10, requiredResources, requiredCounts, dedicatedUnits, hslRed, "Activity 1")     {         //...         CancelTask(GetCurrentTaskId()); // error 0xa2230040 : task 'Task 1' has been cancelled     } } ``` |
| Task graph contains cycle | The scheduler detected a directed cycle in the task graph. ![](../image/TaskGraphContainsCycle.bmp) | ```csharp workflow W() {     variable methodHandle(0);     variable taskHandle1(0);     variable taskHandle2(0);     variable taskHandle3(0);      //...     ActivateDelay(0, hslSchedulingStart, methodHandle, "Task 1", taskHandle1);     ActivateDelay(10, taskHandle1, methodHandle, "Task 2", taskHandle2);     ActivateDelay(10, taskHandle2, methodHandle, "Task 3", taskHandle3);     ActivateDelay(10, taskHandle3, taskHandle1, "Task 1", taskHandle1); } ``` |
| Unable to register method | The scheduler / executor failed at the specified line to register the given method. |  |

---

## Timer Best Practices

When developing methods that include timer-driven waits, use development-safe settings to reduce operator error and test time.

- Avoid enabling stoppable timer options during development unless explicitly required for a test case.
- In development or simulation, use very short timer values (for example 1 second) to validate logic quickly.
- Assign timer durations conditionally using variables so development/simulation and production timing can share the same method structure.
- Validate both timer set and timer wait behavior under simulation before full runtime testing.
- If simulation scaling is used, coordinate with [GetTimeScaleFactor() / SetTimeScaleFactor()](Functions#built-in-library-functions) and simulation mode checks.
