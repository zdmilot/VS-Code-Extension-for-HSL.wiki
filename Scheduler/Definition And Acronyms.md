# Definition and Acronyms

![](../../../../HxScheduler.bmp)

| Name | Description |
| --- | --- |
| Workflow,  Workflow-Process,  Process | A list of HSL methods and their precedence relations to be scheduled and executed by the Scheduler and by the Executor. |
| Method | A set of Activities to be scheduled and executed by the Scheduler and by the Executor. Associated with each [Activity](#Activity) is a [Processing Specification](#Processing_Specification). |
| Task | An instance of a [Method](#Method) compiled by the Scheduler. A Task consists of a sequence of [Activities](#Activity) that must be processed in the order specified (i.e., there are precedence constraints). There is a [Resource](#Resource) and a processing time associated with each Activity. A Task is represented as a single line in a task-oriented Gantt chart (see figure below). In some cases, [Method](#Method) is used synonymously with Task. |
| Activity | An HSL [Block](#Block) with an associated [Processing Specification](#Processing_Specification) represents an [Activity](#Activity) to be scheduled and executed by the Scheduler and by the Executor (e.g., Pipetting Reagent). |
| Pre-Activity | A preprocessing [Activity](#Activity) for another activity. Pre-activities are executed in parallel to the main-activities of a [Task](#Task). |
| Post-Activity | A postprocessing [Activity](#Activity) for another activity. Post-activities are executed in parallel to the main-activities of a [Task](#Task). |
| Resource | Something that can perform some [Activity](#Activity) or is needed for those Activities to occur, e.g., a Microlab STAR. |
| Unit | A resource is characterized by the type of the resource and the number of units contained in the resource. Usually all resources contain one element sets of units. In this case the unit is called dedicated (dedicated instruments). If a resource contains more than one identical units, the units are called parallel (parallel instruments). An activity that requires a resource containing parallel units can be processed on any of the available units. |
| Scheduling | Scheduling is the arrangement of the HSL methods to execute on a number of resources according to capacity, time, and precedence relations, and in a way that satisfies the [Optimality Criteria](#Optimality_Criteria). |
| Rescheduling | Dynamic scheduling of both, currently running workflows and newly requested workflows at any time. Rescheduling is the process of updating an existing schedule in response to disruptions. Disruptions (rescheduling factors) comprise:    - machine failure  - urgent task arrival  - task cancellation  - change in task priority  - delay in task arrival  - over or under estimation of processing times |
| Optimality Criteria | An aggregation of elementary objective criteria, e.g., minimization of the maximum execution time. |
| Block | A group of HSL statements enclosed in curly braces ({ }). |
| Processing Specification | A specification of the estimated duration and the resources required to perform an [Activity](#Activity). |
| Gantt Chart | Schedules can be represented by Gantt charts (resource-oriented or task-oriented), as shown below. |
| RGB | The Red, Green, and Blue color space. |
| Syntax Error | An error, that occurs, when an HSL program is translated. Syntax errors are collected during the translation and reported in a summary. An HSL program, that contains syntax errors can not be executed. Examples: falsely written keywords, missing right parenthesis. |
| Scheduling Error | An error, that occurs, when an HSL program is scheduled. Scheduling errors are collected during the scheduling and reported in a summary. An HSL program, that contains scheduling errors can not be executed. Examples: Single steps outside of an [Activity](#Activity), an Activity in a workflow definition, a cycle in the [Task Graph](#Task_Graph). |
| Execution Error,  Runtime Error | An error, that occurs, when an HSL program is executed. In the case of a runtime error the control of the program goes to an exception Handler. Examples: failed step execution, wrong type for an operation. |
| Task Graph | A set of nodes and directed arcs. The nodes represent the [Tasks](#Task) and the directed arcs the precedence relations between the tasks. A weight is associated with each arc representing the time span between the two consecutive tasks. |
| Activity Graph | A set of nodes and directed arcs. The nodes represent the [Activities](#Activity) and the directed arcs the precedence relations between the activities. A weight is associated with each arc representing the time span between the two consecutive activities. |

Task-oriented Gantt chart:

![](../image/TaskOrientedGanttChart.bmp)

Resource-oriented Gantt chart:

![](../image/ResourceOrientedGanttChart.bmp)