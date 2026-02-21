# Workflow Relevant Data

![](../../../../HxScheduler.bmp)

The [[workflow|Scheduler/Definition And Acronyms#Workflow]] definition represents a workflow in HSL in a form that allows scheduling by the Scheduler. The workflow definition consists of a set of [[methods|Scheduler/Definition And Acronyms#Method]] and their precedence relations, criteria to indicate the earliest start of the methods, and information about the [[resources|Scheduler/Resource Relevant Data]], such as available and requested resources etc.

An HSL program can have, at most, one workflow (i.e., one function specified with the keyword workflow). If defined, the workflow represents the start and the end of the HSL program. It doesn't accept arguments and can't be called from the program. A return statement in the workflow terminates the program and waits until all runnable tasks completed. The definition of a workflow in an HSL program causes the Scheduler to be invoked automatically at runtime. Workflows support error handlers and abort handlers in the same way as methods and functions do.

#### Workflow definition syntax

```csharp
function_definition :
    opt_decl_specifier workflow id '(' opt_formals ')' opt_return_type block
    opt_decl_specifier method id '(' opt_formals ')' opt_return_type block
    opt_decl_specifier function id '(' opt_formals ')' opt_return_type block
```

#### Function list

[RegisterMethod( )](#RegisterMethod)

[ActivateAt( )](#ActivateAt)

[ActivateDelay( )](#ActivateDelay)

[ActivateAfter( )](#ActivateAfter)

[ActivateBefore( )](#ActivateBefore)

Before activating methods in a workflow, the methods must be registered together with their actual parameter values. This operation is a call to the built-in registration function:

| ``` RegisterMethod( ``` | ``` someMethod, ``` | ``` // [in]: file name of method to be registered ``` |
| --- | --- | --- |
|  | ``` someMethodViewName, ``` | ``` // [in]: view name of method to be registered ``` |
|  | ``` someMethodId, ``` | ``` // [out] resp. [in]: ID of registered method ``` |
|  | ``` [,...]); ``` | ``` // [in], [out] or [in/out]: params of the method to be registered ``` |

#### Parameters

| Name | [Direction] Type | Description |
| --- | --- | --- |
| someMethod | [in] string | The file name of the method to be registered. The file name can be relative or absolute. The file specified is searched in the following directories in the following sequence:  1) in the same directory of the file that contains the call to the built-in registration function  2) in the directory that is listed under the registry key Methods  3) in the directory that is listed under the registry key Library  4) in the directories that are listed in the PATH environment variable. Remark If the parameter someMethodId specifies an already registered method, this parameter is ignored in [[Scheduling Phase III|Scheduler/Scheduling Phases]] (controlling). |
| someMethodViewName | [in] string | The view name of the method to be registered. Used in views. Remark If the parameter someMethodId specifies an already registered method, this parameter is ignored in [[Scheduling Phase III|Scheduler/Scheduling Phases]] (Controlling). |
| someMethodId | [out] integer      [in] integer  [out] integer | The direction and meaning of this parameter depends on the [[scheduling phases|Scheduler/Scheduling Phases]] as follows: Phase I: Planning If the function succeeds, a unique identifier (integer; > 0) of the registered method is returned via this parameter. Phase III: Controlling [in] The unique identifier of the registered method returned via this parameter during the [[Scheduling Phase I|Scheduler/Scheduling Phases]] (Planning). This is especially useful to bind a new parameter set to an already registered method at runtime. The parameters someMethod and someMethodViewName are ignored in this case (--> pass empty strings).  [out] If the function succeeds, a unique identifier (integer; > 0) of the registered method is returned via this parameter. Remark Because scheduling is divided into three phases -- Planning, Scheduling, and Controlling ([[scheduling phases|Scheduler/Scheduling Phases]]), the Scheduler requires this parameter to be declared at global scope if a task is scheduled in the Controlling phase, which uses a method registered in the Planning phase. |
| [,...] | [in, optional] \*,  [out, optional] \*,  [in/out, optional] \* | Zero or more arguments to be passed from the workflow to the method to be activated (\* = any built-in type). Remarks 1) If an argument must be passed by a variable, the variable must be declared in the global scope.  2) Each of the arguments are passed twice to the method, the first time in the [[Scheduling Phase I|Scheduler/Scheduling Phases]] (Planning) and the second time in  [[Scheduling Phase III|Scheduler/Scheduling Phases]] (Controlling). |

#### Return

Non-zero if the function succeeds; otherwise zero (0).

#### Description

The built-in registration function registers a method together with its actual parameter values for subsequent use in calls to one of the built-in activation functions (see below). The same method can be registered more than once. This is especially useful to bind multiple parameter sets to the same method.

#### Example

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

#### Parameters

| Name | [Direction] Type | Description |
| --- | --- | --- |
| YYYY,MM,DD,hh,mm,ss | [in] integer | Absolute earliest start time of the method to be activated. Remark These parameters are ignored in [[Scheduling Phase III|Scheduler/Scheduling Phases]] (controlling). |
| somePeriod | [in] integer | Earliest start time of the specified method to be activated relative to another already activated method (task) [s]. Remark This parameter is ignored in [[Scheduling Phase III|Scheduler/Scheduling Phases]] (Controlling). |
| someMethodId | [in] integer | Either the ID of a registered method to be activated, or the ID of an already activated method (task). The second case is especially useful to introduce an additional precedence relation between two already activated methods (tasks). Remark This parameter is ignored in [[Scheduling Phase III|Scheduler/Scheduling Phases]] (Controlling). |
| someTaskViewName | [in] string | The view name of the task to be activated. Used in views. Remark This parameter is ignored in [[Scheduling Phase III|Scheduler/Scheduling Phases]] (Controlling). |
| someTaskId | [out] integer        [in/out] integer | The direction and meaning of this parameter depends on the [[scheduling phases|Scheduler/Scheduling Phases]] as follows: Phase I: Planning If the function succeeds, a unique identifier (integer; > 0) of the task associated to the activated method (see built-in library functions Fork and Join) is returned via this parameter. Phase III: Controlling [in/out] This parameter is ignored in [[Scheduling Phase III|Scheduler/Scheduling Phases]] (controlling). Remark Because scheduling is divided into three phases - Planning, Scheduling and Controlling ([[Scheduling phases|Scheduler/Scheduling Phases]]) the Scheduler requires this parameter to be declared at global scope if it is used in an executoronly statement. |
| anotherTaskId | [in] integer | The ID of an already activated method (task) that is related to the method to be activated. Remarks 1) Each of the built-in activation functions returns via the parameter someTaskId a unique identifier (integer; > 0) of the task associated to the activated method.    2) Specifying the predefined HSL constant `hslSchedulingStart` as the ID of the related task in the After, Before or Delay form of the activation functions relates the method to be activated to the start time of the scheduling.        3) Specifying the predefined HSL constant hslLatestTaskStart as the ID of the related task in the Delay form of the activation functions relates the method to be activated to the start time of the latest task. If the workflow contains no tasks, `hslLatestTaskStart` defaults to `hslSchedulingStart`.        4) Specifying the predefined HSL constant `hslLatestTaskEnd` as the ID of the related task in the After form of the activation functions relates the method to be activated to the completion time of the latest task. If the workflow contains no tasks, `hslLatestTaskEnd` defaults to hslSchedulingStart.        5) This parameter is ignored in [[Scheduling Phase III|Scheduler/Scheduling Phases]] (controlling). |
| inheritCancel | [in, optional] integer | Indicates whether the new task inherits the cancel from the predecessor task. If the value of this parameter is not equal to zero (0) and if the predecessor task is canceled, the new task is canceled. If omitted, this parameter defaults to zero (0; false). Remarks 1) This parameter is a per task property, not a per precedence property.  2) This parameter is ignored in [[Scheduling Phase III|Scheduler/Scheduling Phases]] (Controlling). |

#### Return

Non-zero if the function succeeds; otherwise zero (0).

#### Description

The At form of the built-in activation functions specifies the earliest start of the method someMethodId by its absolute activation time. The earliest activation time is max(currentTime, someTime), where someTime = { YYYY, MM, DD, hh, mm, ss }. The scheduler configuration setting [[ControlPolicy|Scheduler/Scheduler Configuration]] has no influence on tasks activated using the At form of the built-in activation functions.

![](../image/ActivateAt.bmp)

The Delay form of the built-in activation functions specifies the earliest start of the method someMethodId by its activation time relative to the start of anotherTaskId (start-start precedence). The earliest activation time is max(currentTime, someTime + somePeriod), where someTime is the absolute activation time of anotherTaskId. Specifying `hslSchedulingStart` as the ID of the related task in the Delay form of the activation functions relates the method to be activated to the start time of the scheduling.

![](../image/ActivateDelay.bmp)

The last two forms specify the earliest start of the method someMethodId by its activation time relative to the end of anotherTaskId (end-start precedence).

The After form of the built-in activation functions specifies that someMethodId must start after anotherTaskId completed. The earliest activation time of someMethodId is max(currentTime, completionTime + somePeriod), where completionTime is the completion time of anotherTaskId.

![](../image/ActivateAfter.bmp)

The Before form of the built-in activation functions specifies that someMethodId must complete before anotherTaskId starts. The latest completion time of someMethodId is max(currentTime, someTime + somePeriod), where someTime is the activation time of anotherTaskId.

![](../image/ActivateBefore.bmp)

Scheduling always maintains the precedence relations of the methods as they are defined in the workflow. These precedence relations can be represented by an arbitrary acyclic directed graph ([[task graph|Scheduler/Definition And Acronyms#Task_Graph]]). If the graph is not acyclic, the Scheduler reports a scheduling error.

Pre-empting a method isn't allowed, so a method can't be interrupted
while processing and resumed at a later time. Each method is executed in a
separate thread of control, and the methods in a workflow are processed in
parallel.

Because the activation functions [ActivateAt](#ActivateAt), [ActivateDelay](#ActivateDelay), [ActivateAfter](#ActivateAfter), and [ActivateBefore](#ActivateBefore), have no effect at execution time (always return non-zero → success), its best practice to put the activation functions into a scheduleronly block (go to [[Scheduling Flow Control|Scheduler/Scheduling Flow Control]] for more information).

The definition files of the methods activated in a workflow must automatically be included by the Scheduler into the workflow definition file. Multiple activation of the same method requires the associated definition file to be included once per activation. To avoid name clashes in this case, the definition files must be included into different namespaces.

#### Example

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