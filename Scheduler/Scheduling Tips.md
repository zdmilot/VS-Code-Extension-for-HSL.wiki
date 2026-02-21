# Scheduling Tips

![](../../../../HxScheduler.bmp)

* Keep the resource model as simple as possible
* Proceed from a simple resource model to a more refined resource model
* Avoid scheduling high capacity resources that never reach their maximum occupation, e.g., a Cytomat Incubator
* Always compare the schedule results after a modification
* Define as few activities as possible, i.e., remove succeeding activities requiring identical resources
* Whenever possible, insert start-start-dependencies between the tasks
* Try to get a stair of tasks as regular as possible by increasing the delay between succeeding tasks and/or by increasing the duration of some specific activities
* For a cyclic reschedule at runtime, keep the number of tasks that are scheduled but not yet started as minimal as possible
* Write tasks (methods) that perform a complete process for one single entity like one probe, one plate, one batch etc.