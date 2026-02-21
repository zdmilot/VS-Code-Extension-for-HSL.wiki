# Scheduling

![](../../../../HxScheduler.bmp)

Overview

A scheduler must be able to schedule a [[workflow|Scheduler/Definition And Acronyms#Workflow]] of a system based on the current conditions and requests of the system and its [[resources|Scheduler/Definition And Acronyms#Resource]]. A workflow is a single instance of one or more [[methods|Scheduler/Definition And Acronyms#Method]] that have been requested to run. The resources of a system include both the samples being processed and the instruments available to handle the workflow. A dynamic scheduler must also be able to reschedule both currently running workflows and newly requested workflows at any time.

The HxStandardLanguage component provides a Scheduler for workflows defined in HSL. The objective of the Scheduler is to minimize the maximum execution time of a set of methods to be executed on a number of resources and submitted to capacity, time, and precedence relations. HSL allows the application programs to define and manipulate the following scheduling objects:

[[Workflows|Scheduler/Workflow Relevant Data]]

[[Resources|Scheduler/Resource Relevant Data]]

[[Activities|Scheduler/Activity Relevant Data]]

Concept

HSL provides scheduling objects and functions that method programmers can embed in their application program. The application program can define a scheduling problem (resource and workflow definition) and execute it by using the scheduling objects and functions provided by HSL: [[Workflows|Scheduler/Workflow Relevant Data]], [[Resources|Scheduler/Resource Relevant Data]], [[Activities|Scheduler/Activity Relevant Data]].

The method programmer is responsible to define the resources, the workflow, and the [[processing specification|Scheduler/Definition And Acronyms#Processing_Specification]] of the [[activities|Scheduler/Definition And Acronyms#Activity]] to be scheduled. The activities, an HSL block with an associated processing specification, build the basic scheduling units. An activity may reference zero or more low single steps of the commands involved in the workflow.

---

## Best Practices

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