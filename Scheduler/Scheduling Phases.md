# Scheduling Phases

![](../../../../HxScheduler.bmp)

Three phases are distinguished during the scheduling of an HSL [[workflow|Scheduler/Definition And Acronyms#Workflow]]. In a first phase, the Scheduler walks over the syntax trees built by the Parser. During the syntax tree walking the Scheduler constructs an [[activity graph|Scheduler/Definition And Acronyms#Activity_Graph]]. The activity graph built during this phase is a non-editable simple graph of plannable nodes. The graph contains only time and precedence constraints specified by the methods in the workflow. The graph contains no resource constraints. In a second phase, the Scheduler arranges the activities of the methods by inserting [[resource|Scheduler/Definition And Acronyms#Resource]] constraints into the graph in a way that fulfils the [[optimality criteria|Scheduler/Definition And Acronyms#Optimality_Criteria]]. In the third phase the Scheduler controls the workflow as described in [[Workflow Control|Scheduler/Workflow Control]].

![](../image/SchedulingPhases.bmp)